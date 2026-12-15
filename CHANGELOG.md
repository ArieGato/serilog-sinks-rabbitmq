# Release Notes

## 7.0.0

### Added support for Serilog 3.1.1

Upgraded the Serilog package to fix the issue with the missing `RawFormatter`.

### Failure sink support

Failure sink(s) can be configured through appsettings.json or via code.

In this example the Console sink is used as a failure sink. If the RabbitMQ sink fails
to emit an event, it will write to the Console sink.

```json
  "Serilog": {
    "Using": [ "Serilog.Sinks.RabbitMQ", "Serilog.Sinks.Console" ],
    "MinimumLevel": "Debug",
    "WriteTo": [
      {
        "Name": "RabbitMQ",
        "Args": {
          "username": "serilog",
          "password": "serilog",
          "hostnames": [
            "localhost"
          ],
          "emitEventFailure": "WriteToSelfLog,WriteToFailureSink",
          "failureSinkConfiguration": [
            {
              "Name": "Console"
            }
          ]
        }
      }
    ]
  }
```

### Improved SSL support

The SSL support has been improved. Now all properties are used when creating the connection.

### Breaking changes (7.0.0)

- Renamed `LoggerConfigurationRabbitMqExtension` to `LoggerConfigurationRabbitMQExtensions`.
- Renamed `hostname` to `hostnames` in configuration.
- Default text formatter is `CompactJsonFormatter`. The `RawFormatter` was removed from Serilog.
- Requires `Serilog.Sinks.PeriodicBatching` `4.0`. This could break other sinks that inherit from
`PeriodicBatchingSink` from this package. This was obsolete code and it has been removed. See
[release notes](https://github.com/serilog/serilog-sinks-periodicbatching/releases/tag/v4.0.0)
for more information.

## 8.0.0

### Added support for RabbitMQ.Client 7.0.0

Add support for `RabbitMQ.Client` version `7.0.0`. Note that this is a breaking change.
The `RabbitMQ.Client` `7.0.0` is not compatible with the `RabbitMQ.Client` `6.x`.

### Added support for Serilog 4.2.0

Removed reference to `Serilog.Sinks.PeriodicBatching` and use `Serilog.Core.Sinks.Batching.BatchingSink` instead.

### Set message properties

Add support for setting `BasicProperties` before publishing a message. Properties can be set by creating a class implementing `ISendMessageEvents`.

 ```csharp
public void OnSetMessageProperties(LogEvent logEvent, IBasicProperties properties)
{
    // example of setting message headers based on log event properties
    logEvent.Properties.TryGetValue("messageType", out var messageType);
    properties.Headers = new Dictionary<string, object?>
    {
        { "messageType", messageType?.ToString() },
    };

    // example of setting correlation id based on log event properties
    if (logEvent.Properties.TryGetValue(LogProperties.CORRELATION_ID, out var correlationId))
    {
        properties.CorrelationId = correlationId.ToString();
    }
}
```

### Dynamic Routing Key

Moved the logic for determining the routing key logic to the `ISendMessageEvents`.
This allows for more flexibility when setting the routing key.

```csharp
public string OnGetRoutingKey(LogEvent logEvent, string defaultRoutingKey)
{
    // example of routing based on log level
    return logEvent.Level switch
    {
        LogEventLevel.Error => "error",
        _ => _defaultRoutingKey
    };
}
```

### Added support for .net 9

Add `net9.0` to the target frameworks.

### Breaking changes (8.0.0)

- Upgrade RabbitMQ.Client to `7.0.0`.
- Upgrade Serilog to `4.2.0`.
- Renamed `Period` to `BufferingTimeLimit`.
- Renamed `RouteKey` to `RoutingKey`
- Removed `RoutingFunc`
- Removed `.net7.0` target framework

## 9.0.0

### Added `RetryTimeLimit` configuration knob

The sink now exposes Serilog's batched-retry deadline as a first-class option:

- `RabbitMQSinkConfiguration.RetryTimeLimit` (property, defaults to `TimeSpan.FromMinutes(10)`
  to match Serilog's own `BatchingOptions.RetryTimeLimit`).
- `WriteTo.RabbitMQ(..., retryTimeLimit: ...)` (flat-overload parameter, `TimeSpan?`;
  leave `null` — the default — to use the library default of 10 minutes).
- Passed through to `BatchingOptions.RetryTimeLimit`. `TimeSpan.Zero` disables retries
  entirely so a failed batch is handed to the registered `ILoggingFailureListener` (the next
  link in `WriteTo.FallbackChain(...)`) immediately. `Zero` is honored on every path — the
  property, the direct-config overload, and the flat overload — so the fast-fallback trade-off
  is always reachable.

This makes the trade-off between in-memory queueing during an outage and time-to-fallback
explicit. Lower the value (e.g. `TimeSpan.FromMinutes(2)`) for high-throughput pipelines
that should engage the fallback faster; keep the default if matching Serilog core's
behaviour is the priority.

### Added `IAsyncDisposable` to `RabbitMQSink` (net8.0 / net10.0)

`RabbitMQSink` now implements `IAsyncDisposable` on the .NET 8 and .NET 10 builds and
exposes a `DisposeAsync()` that awaits `IRabbitMQClient.DisposeAsync()` directly — no
sync-over-async bridge through `AsyncHelpers.RunSync`. Serilog's `BatchingSink` forwards
async-disposal to inner sinks that implement the interface, so async pipelines now have
a fully async shutdown path. The `netstandard2.0` build keeps `IDisposable` only, which
mirrors Serilog core's `FEATURE_ASYNCDISPOSABLE` gating.

`Dispose()` and `DisposeAsync()` share the same `_disposedValue` guard and are mutually
idempotent: calling either after the other is a no-op.

### Simplified batched-sink registration

`RegisterSink` now calls `LoggerSinkConfiguration.Sink(IBatchedLogEventSink, BatchingOptions, LogEventLevel)`
directly instead of materialising the `BatchingSink` via
`LoggerSinkConfiguration.CreateSink(lc => lc.Sink(...))` and then wrapping it in a second
`Sink(ILogEventSink, LogEventLevel)` call. The resulting sink chain
(`RestrictedSink → BatchingSink → RabbitMQSink`) is identical; this is a private-only
simplification with no public-API impact.

### Breaking change — failure sink removed in favour of `WriteTo.FallbackChain(...)`

The in-sink failure sink and the `EmitEventFailureHandling` enum have been
removed. Publish failures now always propagate so Serilog's `BatchingSink` can
route the original batch to its `ILoggingFailureListener` — this is what enables
`WriteTo.FallbackChain(...)` / `WriteTo.Fallible(...)` to compose with the
RabbitMQ sink. Diagnostics are written to `Serilog.Debugging.SelfLog` on every
failure (no opt-in flag required).

Removed public surface:

- `Serilog.Sinks.RabbitMQ.EmitEventFailureHandling` (enum)
- `RabbitMQSinkConfiguration.EmitEventFailure` (property)
- `WriteTo.RabbitMQ(..., Action<LoggerSinkConfiguration>? failureSinkConfiguration)` overloads
- The flat-overload `emitEventFailure` and `failureSinkConfiguration` parameters

Migration: replace `failureSinkConfiguration` with Serilog core's
`WriteTo.FallbackChain(...)` (or `WriteTo.Fallible(...)` for listener-based
reporting). For appsettings.json, remove the `emitEventFailure` and
`failureSinkConfiguration` keys and wrap the `RabbitMQ` block in `FallbackChain`
(the JSON binding ships with prerelease `Serilog.Settings.Configuration`). The
audit path (`AuditTo.RabbitMQ`) keeps its existing throw-on-failure semantics —
there is no `AuditTo.FallbackChain`/`AuditTo.Fallible` overload; wrap audit calls
in `try/catch` or register an `ILoggingFailureListener` via the new
`RabbitMQSink.SetFailureListener(...)` hook on a directly-constructed sink.

### Cleanup follow-ups from PR #310 architect review

Three issues filed during the PR #310 review, addressed together:

- **#314**: `GetAsync`'s rotation-race ODE handler (now in `ResolveUnhealthyToken`)
  used to throw `InvalidOperationException("Channel pool has been disposed.")`
  when the inner re-read also threw `ObjectDisposedException`, even if the pool
  wasn't actually disposed. The handler now checks `_disposed` first and only
  surfaces the disposal message when the flag is set; the (essentially-unreachable)
  back-to-back rotation case maps to the structured `PoolExhaustedException`
  instead.
- **#316**: The internal `TestingSetState` and `TestingInvokeHandleBrokenStateAsync`
  hooks are now `[Obsolete]`, so any accidental call from production code in
  `src/` fails the build via the project-wide `TreatWarningsAsErrors`. The test
  file suppresses CS0618 with a file-scope `#pragma`. The conditional-compilation
  suggestion from the original review (`[Conditional("DEBUG")]` / `#if DEBUG`)
  did not fit because tests run in `Release` on CI.
- **#317**: New `ProbeRecovery_WithChannelCountOne_RefillCohortOfZeroReachesOpenState`
  test pins the `ChannelCount = 1` edge case after the `_size - 1` refill fix —
  the cohort of zero never enters the `WarmUpAsync` for-loop and must still
  reach `Open` via the post-loop `Warming → Open` CAS.

### Gated cohort-completion `_consecutiveFailures` reset to authoritative cohorts

After moving the consecutive-failure reset from per-channel to per-cohort (#315),
a follow-up review found that opportunistic `Return`-driven refills (single
channel, `markOpenOnCompletion: false`) could still wipe failures another
concurrent cohort was actively accumulating. Two simultaneous broken-channel
returns where one refill succeeded and the other was mid-failure had the
success erase the failure count, delaying or hiding a legitimate breaker
trip. The reset is now gated on `markOpenOnCompletion == true`, so only
initial warm-up and post-probe refill — both authoritative for the state
machine — clear failure history.

### Fixed `_consecutiveFailures` per-channel reset masking sustained flapping

The warm-up loop previously reset `_consecutiveFailures` to zero on every successful
channel addition. A flaky broker that let one channel through per cohort therefore
silently kept clearing the counter mid-cohort and never reached `WarmUpMaxRetries`,
so the breaker never tripped — even with cumulative failures well past the
configured budget. The reset now happens on **cohort completion** (in `WarmUpAsync`,
after the inner loop), so failures accumulate across the cohort while still letting
a clean refill or initial warm-up clear stale failure history from a previous
outage. The previously-skipped reproducer test
`WarmUp_WithFlakyBrokerOneSuccessPerCohort_TripsBrokenAfterMaxRetriesCumulativeFailures`
is now passing. Tracked as [#315](https://github.com/ArieGato/serilog-sinks-rabbitmq/issues/315).

This is a behaviour change for users with `WarmUpMaxRetries` set: a sustained
flapping pattern that previously kept the breaker dormant will now correctly trip
it once the cumulative-failure threshold is reached.

### Wired `warmUpMaxRetries` through the public extension overloads

`WriteTo.RabbitMQ(...)` and `AuditTo.RabbitMQ(...)` now expose a `warmUpMaxRetries`
parameter (default `10`, `null` for unlimited). Previously the option was only
reachable by hand-constructing `RabbitMQClientConfiguration`, so the README and
CHANGELOG documentation of it didn't match the actual surface.

### Fixed misleading `PoolExhaustedException` message when retries are unlimited

When `WarmUpMaxRetries = null` the warm-up loop never trips Broken, but
`HandleBrokenStateAsync` could still surface `InvalidOperationException` on probe
paths (CAS-lost, probe-already-in-flight, or probe-failed). The interpolated
message previously read `"Channel pool exhausted after  consecutive warm-up
failures..."` (empty number). The probe-path message is now distinct and the
counted-retries variant is only emitted when a numeric retry budget exists.

### Fixed channel-pool concurrency bugs in the warm-up / circuit-breaker path

Three latent races in the bounded-warm-up and self-heal logic, surfaced by an
architect-level review of the new state machine:

- **`GetAsync` could leak `ObjectDisposedException`.** The probe-success path in
  `HandleBrokenStateAsync` rotates `_unhealthySignalCts` and disposes the
  previous instance. A concurrent `GetAsync` caller that loaded the old
  reference before the rotation could then call `.Token` on a disposed CTS,
  bypassing the structured `ChannelClosedException` / `OperationCanceledException`
  catch blocks and surfacing an unstructured failure to publish-path callers.
  The field is now `volatile` and `GetAsync` snapshots the reference once and
  tolerates `ObjectDisposedException` from the snapshot's `Token`, mapping the
  race to the structured disposal exception.
- **Probe recovery could leave the pool stuck in `Warming`.** After a successful
  probe, the refill task spawned `WarmUpAsync(_size, ...)` — but the probe had
  already written one channel into the bounded queue. The last `TryWrite`
  therefore overflowed, the orphan was disposed, `WarmUpSingleAsync` returned
  false, and `WarmUpAsync` exited before the `Warming → Open` CAS — leaving the
  pool stuck in `Warming` even though the broker had recovered. Refill now asks
  for `_size - 1` channels.
- **`RabbitMQConnectionFactory` lock-free fast path was racy.** The non-volatile
  read of `_connection` could observe a non-null reference whose construction
  was not yet fully published (release-store reordering), letting a concurrent
  caller invoke methods on a partially-initialised `IConnection`. The field is
  now `volatile`.

### Added support for .net 10

Add `net10.0` to the target frameworks.

### Replaced channel pool implementation

The dependency on `Microsoft.Extensions.ObjectPool` has been removed. The sink now uses an
internal channel pool that opens channels asynchronously and eagerly pre-opens the
configured number of channels in the background at startup.

The pool is fixed-size: when all channels are in use, additional publish calls wait for one
to be returned. Channels that close unexpectedly are disposed and replaced in the background
to keep the pool full.

### Async disposal throughout the sink

The internal `IRabbitMQChannel`, `IRabbitMQChannelPool`, `IRabbitMQClient`, and
`IRabbitMQConnectionFactory` now implement `IAsyncDisposable` so channel close operations
are properly awaited instead of fire-and-forget. `RabbitMQSink` remains `IDisposable`
(Serilog's lifecycle boundary is synchronous) and bridges once via an internal
sync-over-async helper at dispose time.

### Channel pool correctness

Two concurrency bugs in the channel pool were fixed:

- Concurrent warm-up tasks could redundantly declare the exchange. The declare is now
  guarded by a semaphore with a double-check so it runs exactly once across all channel
  creations.
- `GetAsync` could hand back a null reference if `DisposeAsync` ran between its semaphore
  wait and its bag dequeue. The pool now uses `System.Threading.Channels.Channel<T>` where
  dequeue and signalling are atomic by construction.

As a side-effect of the `Channel<T>` migration, `GetAsync` invoked on a disposed pool
throws `InvalidOperationException` instead of `OperationCanceledException`. Both types
are on an internal interface; no public API change.

### Fixed channel leak on exchange declare failure

`RabbitMQChannelPool.CreateChannelAsync` now closes the underlying `IChannel` if
`ExchangeDeclareAsync` throws. Previously, declare failures orphaned the channel against
the broker on each retry; repeated failures could accumulate up to the connection's
`channel_max` limit and then stop opening new channels entirely.

### Aligned failure handling with Serilog's `BatchingSink` model

`RabbitMQSink.EmitBatchAsync` no longer silently swallows publish failures.
Exceptions propagate to Serilog's `BatchingSink`, whose listener plumbing
observes the failure — this is what makes
`WriteTo.FallbackChain(s => s.RabbitMQ(...), s => s.File(...))` route
failed events to the fallback sink. Each failure is also written to
`Serilog.Debugging.SelfLog`.

`RabbitMQSink` also now implements `ISetLoggingFailureListener` — this is only
relevant for the audit path (`AuditTo.RabbitMQ(...)`) and direct-construct users.
`BatchingSink` does not forward `SetFailureListener` to its inner sink by design,
so the batched pipeline still routes via `BatchingSink`'s own listener.

### Fixed SSL `ServerName` leaking across hostnames

When `Hostnames` contained more than one entry and `SslOption` was enabled, every
`AmqpTcpEndpoint` was pointed at the **same** `SslOption` instance and the SNI
`ServerName` was mutated in place. The first hostname's value was baked in and reused
for every subsequent connection, causing SNI mismatches against brokers with
host-specific certificates. The connection factory now shallow-clones the
`SslOption` per endpoint and derives `ServerName` from the caller-provided value or
the endpoint's own hostname — never from a previously-mutated shared object. The
caller's `SslOption` is no longer mutated.

### Public `Validate()` on configuration classes

`RabbitMQClientConfiguration` and `RabbitMQSinkConfiguration` now expose a public
`Validate()` method. Callers who construct a configuration directly (for example to
hand to a custom `RabbitMQSink`) can use it to get the same safety net that
`WriteTo.RabbitMQ(...)` / `AuditTo.RabbitMQ(...)` have always applied internally.

Existing client-configuration checks (non-empty hostnames, non-empty username,
non-null password, valid port range) were moved verbatim — exception types and
messages are preserved. `RabbitMQClientConfiguration.Validate()` additionally
checks:

- `ChannelCount > 0` — **tightened constraint**: a zero or negative
  `ChannelCount` was previously silently substituted with the default of 64
  inside the channel pool; it is now rejected at configuration time. The
  defensive clamp in the pool constructor has been removed.

`RabbitMQSinkConfiguration.Validate()` is new and additionally checks:

- `TextFormatter` is non-null
- `BatchPostingLimit > 0`
- `BufferingTimeLimit >= TimeSpan.Zero`
- `QueueLimit > 0` when set — **tightened constraint**: a zero or negative
  `QueueLimit` previously passed through to Serilog's batching layer silently;
  it is now rejected at configuration time.

### Bounded warm-up retry with exponential backoff and circuit-breaker self-heal

`RabbitMQChannelPool` used to retry warm-up forever on a fixed 500 ms interval. Under a
sustained broker outage that meant constant wake-ups, `SelfLog` flooded with "Failed to
warm up RabbitMQ channel" entries, and callers blocked on `GetAsync` indefinitely because
the pool never filled.

The warm-up path now:

- **Backs off exponentially**: 500 ms → 1 s → 2 s → 4 s → 8 s → 16 s → 30 s (cap). The
  failure counter resets on any successful channel creation, so a single transient blip
  cannot combine with later failures to reach the cap.
- **Gives up after `RabbitMQClientConfiguration.WarmUpMaxRetries` consecutive failures**
  (default **10**). On exhaustion the pool transitions to a `Broken` state.
- **Fails fast from `GetAsync`** while broken — throws
  `InvalidOperationException("Channel pool exhausted after N consecutive warm-up failures; broker is unreachable.")`.
  That propagates through `RabbitMQClient.PublishAsync` → `RabbitMQSink.EmitBatchAsync` →
  Serilog's `BatchingSink`, which invokes its failure listener. If you wrap the sink with
  `WriteTo.FallbackChain(s => s.RabbitMQ(...), s => s.File(...))`, failed
  events automatically route to the fallback instead of piling up in the batching queue.
- **Self-heals after a 60 s cooldown**: the first `GetAsync` after the cooldown elapses
  claims a probe slot via CAS, attempts one warm-up, and on success transitions the pool
  back to `Warming` (with a background refill of the remaining channels). On probe failure
  the pool re-enters `Broken` with a fresh 60 s cooldown. Concurrent `GetAsync` callers
  during the probe see exhaustion — only one probe runs at a time.
- **Wakes in-flight waiters when the breaker trips**: there are two distinct windows
  to think about:
  - **Pre-trip backoff window** (the time spent retrying warm-up before the breaker
    flips to `Broken` — roughly ~2 minutes with the default `WarmUpMaxRetries = 10`).
    A `GetAsync` parked on the empty channel during this window used to stay hung for
    the rest of the outage. It now wakes the moment the breaker trips and throws the
    exhaustion exception, so `BatchingSink`'s flush loop is unblocked.
  - **Post-trip cooldown window** (the 60 s between trip and the next probe). New
    `GetAsync` calls during this window throw the exhaustion exception synchronously
    via the fail-fast path described above; nothing parks.

  Without the wake on trip, `BatchingSink`'s in-memory queue would grow indefinitely
  behind a hung `EmitBatchAsync`. With it, the hung call surfaces the exhaustion
  exception and subsequent batches drain through the failure listener / `Fallback`
  chain.

Set `WarmUpMaxRetries = null` to preserve the pre-9.0 behaviour of retrying indefinitely. The
backoff schedule itself is not configurable.

### Renamed `MaxChannels` to `ChannelCount`

`RabbitMQClientConfiguration.MaxChannels` has been renamed to `ChannelCount` to reflect that
it is the actual number of channels held in the pool, not an upper bound. The old
`MaxChannels` property remains as a `[Obsolete]` shim that forwards to `ChannelCount` and
will be removed in a future major version.

The `maxChannels` parameter on `WriteTo.RabbitMQ(...)` and `AuditTo.RabbitMQ(...)` has been
renamed to `channelCount`. Update appsettings JSON / `App.config` keys from `maxChannels` to
`channelCount`.

### Breaking changes (9.0.0)

- Removed `net6.0` and `.net9.0` target framework
- Removed dependency on `Microsoft.Extensions.ObjectPool`
- `WriteTo.RabbitMQ` / `AuditTo.RabbitMQ` parameter `maxChannels` renamed to `channelCount`
- `RabbitMQClientConfiguration.MaxChannels` is now `[Obsolete]`; use `ChannelCount`
- `RabbitMQSinkConfiguration.QueueLimit` must be greater than zero when set; zero or
  negative values now throw `ArgumentOutOfRangeException` at configuration time
- `RabbitMQClientConfiguration.ChannelCount` must be greater than zero; zero or
  negative values now throw `ArgumentOutOfRangeException` at configuration time
  (previously silently substituted with the default of 64)
- `RabbitMQClientConfiguration.Validate()` and `RabbitMQSinkConfiguration.Validate()` are
  invoked during sink construction. Misconfiguration that was previously tolerated until
  first publish (missing hostnames, blank credentials, etc.) now throws at startup.
- `RabbitMQSink.EmitBatchAsync` propagates publish exceptions so Serilog's
  `BatchingSink` listener observes them — required for `WriteTo.FallbackChain(...)` /
  `WriteTo.Fallible(...)` composition.
- The in-sink failure sink and `EmitEventFailureHandling` enum have been removed:
  `RabbitMQSinkConfiguration.EmitEventFailure`, the `failureSinkConfiguration`
  extension parameter, and the flat-overload `emitEventFailure` parameter are gone.
  Replace with Serilog core's `WriteTo.FallbackChain(...)` (or
  `WriteTo.Fallible(...)` for listener-based reporting).
- Warm-up now stops after `WarmUpMaxRetries` consecutive failures (default `10`) and a
  broken pool fails `GetAsync` fast instead of blocking waiters. Set
  `WarmUpMaxRetries = null` to opt back into unlimited retries.
- Minimum Serilog version raised to `4.4.0` (from `4.3.x`). 4.4.0 routes optional
  sink interfaces — including `ISetLoggingFailureListener` — through an
  `OptionalInterfaceForwardingSink` for restricted sinks
  ([serilog/serilog#2234](https://github.com/serilog/serilog/pull/2234)), so
  `RestrictedToMinimumLevel` composes correctly with `WriteTo.FallbackChain(...)`.
  Earlier versions silently dropped failed batches when a restriction was set on
  the wrapped sink.

### New public surface (9.0.0)

- `RabbitMQClientConfiguration.ChannelCount` (replaces `MaxChannels`)
- `RabbitMQClientConfiguration.WarmUpMaxRetries`
- `RabbitMQClientConfiguration.Validate()`
- `RabbitMQSinkConfiguration.Validate()`
- `RabbitMQSink.SetFailureListener(ILoggingFailureListener)` — `RabbitMQSink` now
  implements `Serilog.Core.ISetLoggingFailureListener`. Relevant for the audit path
  (`AuditTo.RabbitMQ`) and direct-construct users; the batched pipeline still routes
  via `BatchingSink`'s own listener (Serilog does not forward `SetFailureListener`
  to inner sinks).
- `WriteTo.RabbitMQ(client, sink)` and `WriteTo.RabbitMQ(configure)` overloads (the
  failure-sink-free counterparts to the removed `failureSinkConfiguration` overloads).
- `warmUpMaxRetries` parameter on the `WriteTo.RabbitMQ` / `AuditTo.RabbitMQ` flat
  overloads.

## Unreleased

### Breaking: dropped `net8.0`, added `net11.0`

.NET 8 is out of official support. The package now targets `netstandard2.0`, `net10.0`
and `net11.0`; the test projects target `net48`, `net10.0` and `net11.0`. .NET 8 and .NET 9
applications now fall back to the `netstandard2.0` build, which has no `IAsyncDisposable`
on `RabbitMQSink`. That build now declares a direct `Microsoft.Bcl.AsyncInterfaces`
(>= 8.0.0) dependency: its assembly references it, and on .NET 8/9 nothing else brings it
in (`RabbitMQ.Client`'s `net8.0` dependency group does not), so without it the sink failed
at construction with `FileNotFoundException`. `MinVerMinimumMajorMinor` moves to `10.0`,
so untagged builds and prereleases are versioned 10.0.x.

Building the repository now needs the .NET 11 SDK (`global.json` sets
`"sdk": { "version": "11.0.100", "rollForward": "latestFeature" }`); CI workflows install
`10.0.x` + `11.0.x` (tests, Trivy, nightly vulnerability scan) or `11.0.x` (CodeQL,
publish). See [Migrating to 10.0.0](README.md#migrating-to-1000).

### Security: `System.Text.Json` CVE-2026-128145 / CVE-2026-136570

`System.Text.Json` 10.0.0–10.0.15 and 11.0.0 carry two high-severity denial-of-service
advisories ([GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg),
[GHSA-mr7c-36pq-2g89](https://github.com/advisories/GHSA-mr7c-36pq-2g89)), which failed
restore (`NU1903` as error) in both test projects. The central version moves to 11.0.1,
and the unit test project now references `System.Text.Json` directly, because
`Microsoft.Testing.Extensions.CodeCoverage` 18.12.0 still pulls 10.0.10 transitively.
The shipped package does not depend on `System.Text.Json`.

### StyleCop.Analyzers 1.3

`StyleCop.Analyzers` 1.1.118 → 1.3.180 adds new or extended rule coverage: SA1315 is new,
and SA1402, SA1413 and SA1500 now also fire on records, switch expressions and collection
expressions. Fixed: `AsyncHelpers` `Post`/`Send` parameter renamed
to the inherited name `d`; `SizeBucket` moved to its own file in `LoadTestSample`; trailing
commas and collection-expression layout in a sample and a test.

### Removed direct `System.Threading.Channels` dependency (`netstandard2.0`)

The `netstandard2.0` build no longer references `System.Threading.Channels` directly; it
comes in transitively through `RabbitMQ.Client` and `Serilog`, which both require `>= 8.0.0`. Previously the
package required 10.0.11 there, forcing `netstandard2.0` consumers (e.g. .NET Framework)
onto that version. With `net8.0` gone, .NET 8/9 apps also use the `netstandard2.0` build,
so a low floor matters for them too: the 11.x packages would raise "doesn't support
net8.0" warnings in their builds. The `net10.0` / `net11.0` builds are unaffected: the API
is in-box there.

### Dependency updates

Shipped package dependencies: `Microsoft.IO.RecyclableMemoryStream` 3.0.1 → 4.0.1, which
raises the minimum version for consumers. The other shipped dependencies keep their 9.0.0
minimum versions on purpose (`RabbitMQ.Client` 7.2.2, `Serilog` 4.4.0,
`Serilog.Formatting.Compact` 3.0.0), so consumers are not forced to upgrade.
Renovate now holds updates to them for Dependency Dashboard approval; CVEs in them still
fail `scripts/check-vulnerable-packages.sh` (CI gate and nightly scan). New: `Microsoft.Bcl.AsyncInterfaces` 8.0.0 (`netstandard2.0` only, see
above).

Build/test-only dependencies, all on latest stable: `MinVer` 7.0.0 → 8.0.0, `Microsoft.Extensions.Configuration.*` 10.0.11 → 11.0.1,
`System.Text.Json` 10.0.11 → 11.0.1, `Microsoft.Testing.Extensions.CodeCoverage` 18.10.0 →
18.12.0, `Serilog.Settings.AppSettings` 3.0.0 → 3.1.0, `Serilog.Settings.Configuration`
10.0.1 → 11.0.1, `Serilog.Sinks.Console` 6.1.1 → 6.1.2, `Serilog.Sinks.File` 7.0.0 → 8.0.0,
`StyleCop.Analyzers` 1.1.118 → 1.3.180, `Testcontainers.RabbitMq` 4.14.0 → 4.17.0,
`xunit.v3` 4.0.0 → 4.0.4.

### Earlier dependency updates

Shipped package dependencies:

- `RabbitMQ.Client` 7.2.1 → 7.2.2
- `System.Threading.Channels` 10.0.10 → 10.0.11 (`netstandard2.0` build only)

Build/test-only dependencies: `Microsoft.Extensions.Configuration.*` 10.0.11,
`NSubstitute` 6.2.0, `Testcontainers.RabbitMq` 4.14.0, `System.Text.Json` 10.0.11,
`actions/setup-dotnet` v6.

`Testcontainers.RabbitMq` 4.14.0 is a security fix as well: 4.13.0 pulled in
`SSH.NET` 2025.1.0, which carries the high-severity advisory
[GHSA-q939-rpr3-3284](https://github.com/advisories/GHSA-q939-rpr3-3284). 4.14.0
brings `SSH.NET` 2026.0.0 and the vulnerable-package gate passes again.

### Test infrastructure — migrated from VSTest to Microsoft.Testing.Platform

`xunit.v3` 4.0.0 no longer supports VSTest on the .NET 10 SDK, so the test projects
now run on Microsoft.Testing.Platform (MTP). Contributor-facing only — no public API
or runtime behaviour change.

- [global.json](global.json) (new) opts `dotnet test` into MTP via
  `"test": { "runner": "Microsoft.Testing.Platform" }`.
- `Microsoft.NET.Test.Sdk` and `xunit.runner.visualstudio` package references are gone.
- Coverage moved from `coverlet.msbuild` (opencover, `-p:CollectCoverage=true`) to
  `Microsoft.Testing.Extensions.CodeCoverage` (cobertura,
  `--coverage --coverage-output-format cobertura`). Codecov now consumes
  `out/.coverage/*.cobertura.xml`.
- `dotnet test --filter` no longer exists; use `--filter-query` (xunit query filter
  language) or `--filter-class` / `--filter-method`.
- `-p:TestTfmsInParallel=false` is a VSTest-era property that MTP ignores; CI now passes
  `--max-parallel-test-modules 1` to keep test modules running one at a time.
- Test projects now build with `DeterministicSourcePaths=false`.
  `ContinuousIntegrationBuild` (set on CI) rewrites source paths to `/_/...`, and
  Shouldly's `ShouldMatchApproved` locates the `.approved.txt` file from the stack frame's
  source path. Shouldly reverses that mapping through the `SHOULDLY_SOURCE_PATH_MAP`
  environment variable, but the targets that set it only hook the `VSTest` target, which
  MTP never runs — so `ApiApprovalTests` failed on CI with "Unable to resolve source file
  from deterministic build source path". Test assemblies are not shipped, so deterministic
  paths buy nothing there; `src/` is unaffected.

### Fixed a race in the integration test fixture

`RabbitMQConnectionFactoryTests` connects using `RabbitMQFixture`'s shared
`SerilogSinkExchange`, but was not part of the `"Sequential"` xunit collection that the
four fixture-owning test classes share. It therefore ran in parallel with them while
`RabbitMQFixture.CleanupAsync` deletes that exchange on dispose, so the exchange could be
observed mid-teardown. The class now joins the `"Sequential"` collection.

This is a pre-existing fragility unrelated to the MTP migration.

### Test brokers

- `docker-compose.yml` moves to `rabbitmq:4.3.4-management` (latest at time of writing).
- `FallbackChainOutageTests`' Testcontainers broker was pinned to `rabbitmq:4.2.2` while
  compose ran a 4.3.x image; it now tracks the same version (`rabbitmq:4.3.4`, plain tag —
  the management plugin isn't needed there).
- The compose healthcheck is now `rabbitmq-diagnostics -q check_running` with
  `timeout: 10s` / `start_period: 15s`. The previous `rabbitmqctl status` check with
  `timeout: 1s` never went healthy on the 4.3.x images — the Erlang CLI tools take
  ~1–1.5s per invocation, so `docker compose up --wait` failed.
