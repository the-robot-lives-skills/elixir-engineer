# Worked Example: Diagnosing & Fixing a GenServer Bottleneck

> A production incident walk-through: p95 timeouts on a report endpoint caused by a single named GenServer serializing external API calls, and the partitioned fix.

> Read when: timeouts cluster behind one endpoint, a hot process shows a growing mailbox, or before turning a GenServer into the load-bearing path of a request. Complements the otp-behaviours and concurrency-and-scalability references with a concrete trace.

## Scenario

`Reportly` is a Phoenix app. Since Tuesday, the `GET /api/reports/exports` endpoint shows p95 latency of ~40s and rising 30s client timeouts under load. CPU is flat. The endpoint calls an external vendor API, and the code funnels every request through one named GenServer.

Symptoms, all first-person observations from triage:

| Observation | Implication |
| :--- | :--- |
| p95 scales with request rate, not payload size | Queuing, not computation |
| CPU idle ~30% even at peak | Not a compute bottleneck |
| Timeouts hit 30s (the client ceiling) exactly | Something is bounded by one serialized lane |
| Errors started after a marketing push increased report volume | More concurrent requests hit the same choke point |

## Step 1 — Triage: confirm it is a mailbox problem

Attach a remote shell to one production node and look at process queues.

```console
$ bin/reportly remote
iex(reportly@10.2.0.4)1> pid = Process.whereis(Reports.Generator)
#PID<0.2841.0>

iex(reportly@10.2.0.4)2> Process.info(pid, [:message_queue_len, :status, :memory, :reductions])
[
  message_queue_len: 4211,
  status: :waiting,
  memory: 18_244_616,
  reductions: 981_552_633
]

iex(reportly@10.2.0.4)3> :recon.proc_count(:message_queue_len, 10)
[
  {#PID<0.2841.0>, 4211, [:gen_server, :proc_lib]},
  {#PID<0.1987.0>, 3, [:httpc_manager]},
  ...
]
```

Reading this:

- `message_queue_len: 4211` — 4211 requests are queued behind the current one. One process holds the entire endpoint.
- `status: :waiting` with huge `reductions` — the process spends its life in the vendor call; everything else waits for the mailbox.
- `:recon.proc_count(:message_queue_len, 10)` ranks all processes; the top entry is off by three orders of magnitude from the rest — this is *the* hot process, not a systemic load problem.

Sample every 2s to confirm it grows under load rather than being a stale snapshot:

```console
iex(reportly@10.2.0.4)4> for _ <- 1..5 do
...>   {_, n} = Process.info(pid, :message_queue_len)
...>   IO.puts(n); Process.sleep(2000)
...> end
4211
4870
5502
6120
6788
```

Growing ~330 msgs/s ≈ current arrival rate. The queue never drains: throughput through the server is one vendor call at a time.

## Step 2 — Root cause: serialization by design

```elixir
defmodule Reports.Generator do
  use GenServer

  def start_link(opts), do: GenServer.start_link(__MODULE__, opts, name: __MODULE__)

  def run(params, timeout \\ 30_000), do: GenServer.call(__MODULE__, {:run, params}, timeout)

  @impl true
  def init(opts), do: {:ok, %{client: opts[:client]}}

  @impl true
  def handle_call({:run, params}, _from, state) do
    resp = Req.get(state.client.base_url <> "/exports", params: params, retry: :transient)
    {:reply, {:ok, resp.body}, state}
  end
end
```

The reasoning chain:

1. `GenServer.call` is synchronous: the caller blocks until a reply. The reply is sent from the server, so the server processes calls strictly one at a time.
2. The expensive work (`Req.get` — hundreds of ms, sometimes seconds) happens **inside** `handle_call`, while the server is technically busy. Every other caller sits in the mailbox.
3. The external API is perfectly capable of concurrent calls. The single process is an artificial constraint — there is no business reason reports for tenant A must wait for tenant B.
4. ❌ Common misdiagnosis: "increase the call timeout." That raises the water level in the pond without adding drains.
5. ✅ Correct framing: the server's *state* (vendor client config) is tiny and read-mostly; what callers need is **parallelism across requests** while keeping **ordering per tenant** (the vendor requires per-tenant requests not to interleave).

⚠️ Any `handle_call` doing network I/O or anything slower than microseconds is a design smell. A GenServer is a serialization point; use one where serialization is the goal (e.g., owning a resource), not as a "manager" for arbitrary work.

## Step 3 — Fix options

| Option | Mechanism | Trade-off | Pick when |
| :--- | :--- | :--- | :--- |
| PartitionSupervisor + Registry partitioning | Run N instances; route by key (tenant id) through a partitioned Registry, `{:via, Registry, {name, key}}` | Bounded parallelism (≈ schedulers); keeps ordering per key; near-drop-in | Default for "one named server, many independent keys" — chosen here |
| DynamicSupervisor + per-request Task | Each request spawns a supervised worker | True per-request parallelism; unbounded unless a pool caps it; loses per-key ordering | Bursty one-shot jobs where ordering does not matter |
| Batching in the GenServer | `handle_continue` drains the queue, issues one batched vendor call | Highest vendor-side efficiency; batch/timer complexity; higher latency for individual items | Vendor API supports batch endpoints and arrival rate is high |
| `:persistent_term` hot config | Move read-only config out of process state; callers skip the server entirely for config reads | Removes a hop, not the serialization of work | The "server" was only ever a config lookup on the hot path |

The vendor contract requires per-tenant ordering, so partitioning by tenant id satisfies the constraint while multiplying throughput. Batching is a later optimization layered on the same shape.

## Step 4 — Implement: partitioned GenServer

Supervision tree:

```elixir
# application.ex
children = [
  Reports.Repo,
  {Phoenix.PubSub, name: Reports.PubSub},
  # Partitioned registry: partitions must match PartitionSupervisor's `partitions`
  {Registry, keys: :unique, name: Reports.GeneratorRegistry,
   partitions: System.schedulers_online()},
  {PartitionSupervisor,
   child_spec: Reports.Generator,
   name: Reports.GeneratorSupervisor,
   partitions: System.schedulers_online()},
  ReportsWeb.Endpoint
]
```

Module changes — same behaviour, addressed by key:

```elixir
defmodule Reports.Generator do
  use GenServer

  @timeout 30_000

  def start_link(opts) do
    # started by PartitionSupervisor; the key arrives via :name as {:via, ...}
    GenServer.start_link(__MODULE__, opts, name: Keyword.fetch!(opts, :name))
  end

  def run(%{tenant_id: tenant} = params, timeout \\ @timeout) do
    GenServer.call(via(tenant), {:run, params}, timeout)
  end

  defp via(tenant), do: {:via, Registry, {Reports.GeneratorRegistry, tenant}}

  @impl true
  def init(opts), do: {:ok, %{client: opts[:client]}}

  @impl true
  def handle_call({:run, params}, _from, state) do
    resp = Req.get(state.client.base_url <> "/exports", params: params, retry: :transient)
    {:reply, {:ok, resp.body}, state}
  end
end
```

Design notes:

- ✅ Per-tenant ordering preserved: all calls for tenant `42` land on the same partition process, in arrival order.
- ✅ Parallelism ≈ `System.schedulers_online()` — vendor concurrency scales with the machine, and each partition still bounds its own queue.
- ⚠️ Partitions are not workers-in-a-pool: a tenant that issues 10k concurrent calls can still back up *its* partition. If per-tenant burst control is needed, add a queue cap: return `{:error, :overloaded}` when `message_queue_len` exceeds a threshold instead of accepting unbounded work.
- ⚠️ `Registry` and `PartitionSupervisor` must use the same partition count, or routing and addressing diverge.

## Step 5 — Telemetry + mailbox alarm

Instrument both the work and the queue:

```elixir
@impl true
def handle_call({:run, params}, from, state) do
  start = System.monotonic_time()
  {:reply, do_run(params, start, state), state}
end

defp do_run(params, start, state) do
  resp = Req.get(state.client.base_url <> "/exports", params: params, retry: :transient)
  :telemetry.execute([:reports, :generator, :run], %{
    duration: System.monotonic_time() - start,
    queue_len: Process.info(self(), :message_queue_len) |> elem(1)
  }, %{tenant_id: params.tenant_id})
  {:ok, resp.body}
end
```

Mailbox alarm — a lightweight watchdog per partition (child in the same `PartitionSupervisor`-style tree or a single named checker):

```elixir
defmodule Reports.MailboxAlarm do
  use GenServer

  @threshold 200
  @interval :timer.seconds(5)

  def start_link(opts), do: GenServer.start_link(__MODULE__, opts, name: __MODULE__)

  @impl true
  def init(_), do: {:ok, %{}, {:continue, :schedule}}

  @impl true
  def handle_continue(:schedule, state) do
    Process.send_after(self(), :check, @interval)
    {:noreply, state}
  end

  @impl true
  def handle_info(:check, state) do
    for name <- Registry.select(Reports.GeneratorRegistry, [{{:"$1", :_, :_}, [], [:"$1"]}]) do
      case GenServer.whereis({:via, Registry, {Reports.GeneratorRegistry, name}}) do
        nil -> :ok
        pid ->
          {:message_queue_len, n} = Process.info(pid, :message_queue_len)
          if n > @threshold do
            Logger.error("reports generator mailbox alarm: partition #{inspect(name)} queue=#{n}")
            :telemetry.execute([:reports, :generator, :mailbox_alarm], %{queue_len: n}, %{})
          end
      end
    end
    Process.send_after(self(), :check, @interval)
    {:noreply, state}
  end
end
```

Wire the telemetry to metrics (Prometheus etc.) so `queue_len` becomes a graph, and the alarm pages before the 30s timeout does.

## Step 6 — Verify under load

Reproduce the original load shape with vegeta:

```console
$ echo "GET http://localhost:4000/api/reports/exports" | \
    vegeta attack -duration=60s -rate=50/s -header "Authorization: Bearer $TOKEN" | \
    vegeta report
```

| Metric | Before | After |
| :--- | :--- | :--- |
| p50 | 6.1 s | 0.21 s |
| p95 | 41.8 s | 0.34 s |
| 30s timeouts (60s window) | 1 214 | 0 |
| max `message_queue_len` | 6 788 | 2 |
| vendor concurrency (observed) | 1 | 24 (≈ schedulers) |

Then re-run the Step 1 checks: `:recon.proc_count(:message_queue_len, 10)` shows no process above single digits; mailbox telemetry stays flat as rate doubles.

## Step 7 — House style

The code above was written after the house-style chain was resolved at bootstrap: repo conventions were read once, the governing source recorded, and the style applied uniformly (naming, tagged-tuple contracts at the boundary, `@impl` on every callback). No further style arbitration happened mid-task — per the house-style reference, resolve the chain first, then just follow it.

## What this exercised

| Step | Reference area (by bare name) |
| :--- | :--- |
| Step 1 — remote shell, `process_info`, `:recon` | debugging-troubleshooting |
| Step 2 — call semantics, mailbox growth | otp-behaviours |
| Step 3 — partitioning vs pooling vs batching | concurrency-and-scalability |
| Steps 4-5 — supervised partitions, registry routing | otp-behaviours, concurrency-and-scalability |
| Step 5 — queue metrics, alarm thresholds | debugging-troubleshooting |
| Step 6 — load reproduction, mailbox assertions | testing |
| Alternative: `:persistent_term` hot config | ets-and-persistent-term |
