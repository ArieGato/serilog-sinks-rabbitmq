# Serilog.Sinks.RabbitMQ

![License](https://img.shields.io/github/license/ArieGato/serilog-sinks-rabbitmq)
[![codecov](https://codecov.io/gh/ArieGato/serilog-sinks-rabbitmq/graph/badge.svg?token=4uZ4oaOQUE)](https://codecov.io/gh/ArieGato/serilog-sinks-rabbitmq)
[![Nuget](https://img.shields.io/nuget/dt/Serilog.Sinks.RabbitMQ)](https://www.nuget.org/packages/Serilog.Sinks.RabbitMQ)
[![Nuget](https://img.shields.io/nuget/v/Serilog.Sinks.RabbitMQ)](https://www.nuget.org/packages/Serilog.Sinks.RabbitMQ)

[![GitHub Release Date](https://img.shields.io/github/release-date/ArieGato/serilog-sinks-rabbitmq?label=released)](https://github.com/ArieGato/serilog-sinks-rabbitmq/releases)
[![GitHub commits since latest release (by date)](https://img.shields.io/github/commits-since/ArieGato/serilog-sinks-rabbitmq/latest?label=new+commits&cacheSeconds=1800)](https://github.com/ArieGato/serilog-sinks-rabbitmq/commits/master)
![Size](https://img.shields.io/github/repo-size/ArieGato/serilog-sinks-rabbitmq)

[![GitHub contributors](https://img.shields.io/github/contributors/ArieGato/serilog-sinks-rabbitmq)](https://github.com/ArieGato/serilog-sinks-rabbitmq/graphs/contributors)
![Activity](https://img.shields.io/github/commit-activity/w/ArieGato/serilog-sinks-rabbitmq)
![Activity](https://img.shields.io/github/commit-activity/m/ArieGato/serilog-sinks-rabbitmq)
![Activity](https://img.shields.io/github/commit-activity/y/ArieGato/serilog-sinks-rabbitmq)

[![Run unit tests](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/tests.yml/badge.svg)](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/tests.yml)
[![Publish preview to GitHub registry](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/publish-prerelease.yml/badge.svg)](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/publish-prerelease.yml)
[![Publish release to Nuget registry](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/publish-release.yml/badge.svg)](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/publish-release.yml)
[![CodeQL analysis](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/codeql-analysis.yml)
[![Trivy security scan](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/trivy.yml/badge.svg)](https://github.com/ArieGato/serilog-sinks-rabbitmq/actions/workflows/trivy.yml)

> A [Serilog](https://serilog.net/) sink that publishes log events to RabbitMQ via the
> official [RabbitMQ.Client](https://www.nuget.org/packages/RabbitMQ.Client) library.

The aim of this sink is to expose `RabbitMQ.Client` functionality in an idiomatic Serilog
way without burying it behind extra abstractions. Expect plain RabbitMQ behaviour with a
slightly simpler surface.

## Table of contents

- [Features](#features)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Configuration](#configuration)
  - [Programmatic](#programmatic)
  - [appsettings.json](#appsettingsjson)
  - [App.config](#appconfig)
- [Configuration reference](#configuration-reference)
  - [Connection](#connection)
  - [Exchange and routing](#exchange-and-routing)
  - [TLS / SSL](#tls--ssl)
  - [Channel pool](#channel-pool)
  - [Batching](#batching)
  - [Failure handling](#failure-handling)
- [Audit sink](#audit-sink)
- [Customising message properties and routing keys](#customising-message-properties-and-routing-keys)
- [Multi-host configuration](#multi-host-configuration)
- [Samples](#samples)
- [Compatibility matrix](#compatibility-matrix)
- [Migrating to 10.0.0](#migrating-to-1000)
- [Migrating to 9.0.0](#migrating-to-900)
- [References](#references)
- [License](#license)

## Features

- Publishes log events through `RabbitMQ.Client` v7.
- Supports both `WriteTo` (batched) and `AuditTo` (synchronous, throws on failure) sinks.
- Eagerly opens a fixed pool of channels at startup; broken channels are replaced in the
  background.
- Optional automatic exchange declaration.
- TLS / SSL support, multi-host clusters, dynamic routing keys, custom message properties.
- Pluggable failure sinks for fan-out on emit errors.
- Targets `netstandard2.0`, `net10.0`, and `net11.0`.

## Installation

```bash
dotnet add package Serilog.Sinks.RabbitMQ
```

Or via the Package Manager Console:

```powershell
Install-Package Serilog.Sinks.RabbitMQ
```

## Quick start

```csharp
using Serilog;
using Serilog.Sinks.RabbitMQ;

Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    .WriteTo.RabbitMQ(
        hostnames: ["localhost"],
        username: "guest",
        password: "guest",
        exchange: "logs",
        exchangeType: "topic",
        autoCreateExchange: true)
    .CreateLogger();

Log.Information("Hello RabbitMQ");
Log.CloseAndFlush();
```

The sink eagerly opens 64 channels in the background at startup. See
[Channel pool](#channel-pool) to tune.

## Configuration

The sink can be configured from code, from `appsettings.json` (via
[Serilog.Settings.Configuration](https://github.com/serilog/serilog-settings-configuration)),
or from `App.config` (via
[Serilog.Settings.AppSettings](https://github.com/serilog/serilog-settings-appsettings)).
All approaches accept the same set of options — see [Configuration reference](#configuration-reference).

### Programmatic

The recommended way is the action-based overload, which gives strongly typed access to both
the client and the sink configuration:

```csharp
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    .WriteTo.RabbitMQ((client, sink) =>
    {
        client.Hostnames    = ["localhost"];
        client.Username     = "guest";
        client.Password     = "guest";
        client.Exchange     = "logs";
        client.ExchangeType = "topic";
        client.DeliveryMode = RabbitMQDeliveryMode.Durable;
        client.RoutingKey   = "log";
        client.ChannelCount = 32;

        sink.TextFormatter      = new Serilog.Formatting.Json.JsonFormatter();
        sink.BatchPostingLimit  = 100;
        sink.BufferingTimeLimit = TimeSpan.FromSeconds(2);
    })
    .CreateLogger();
```

A flat-parameter overload is also available for simple setups (see [Quick start](#quick-start)).

### appsettings.json

```json
{
  "Serilog": {
    "Using": [ "Serilog.Sinks.RabbitMQ" ],
    "MinimumLevel": "Information",
    "WriteTo": [
      {
        "Name": "RabbitMQ",
        "Args": {
          "clientConfiguration": {
            "hostnames": [ "localhost" ],
            "username": "guest",
            "password": "guest",
            "exchange": "logs",
            "exchangeType": "topic",
            "deliveryMode": "Durable",
            "routingKey": "log",
            "autoCreateExchange": true,
            "channelCount": 32
          },
          "sinkConfiguration": {
            "batchPostingLimit": 100,
            "bufferingTimeLimit": "00:00:02",
            "textFormatter": "Serilog.Formatting.Json.JsonFormatter, Serilog"
          }
        }
      }
    ]
  }
}
```

Keys are case-insensitive.

### App.config

```xml
<add key="serilog:using:RabbitMQ" value="Serilog.Sinks.RabbitMQ" />
<add key="serilog:write-to:RabbitMQ.hostnames" value="server1,server2" />
<add key="serilog:write-to:RabbitMQ.username" value="guest" />
<add key="serilog:write-to:RabbitMQ.password" value="guest" />
<add key="serilog:write-to:RabbitMQ.exchange" value="logs" />
<add key="serilog:write-to:RabbitMQ.batchPostingLimit" value="100" />
<add key="serilog:write-to:RabbitMQ.bufferingTimeLimit" value="00:00:02" />
```

## Configuration reference

### Connection

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `hostnames` | `string[]` | _required_ | One or more broker hostnames. See [Multi-host configuration](#multi-host-configuration). |
| `username` | `string` | _required_ | Authentication user. |
| `password` | `string` | _required_ | Authentication password. |
| `port` | `int` | `0` | Broker port. `0` defaults to the RabbitMQ.Client default (5672 / 5671). |
| `vHost` | `string` | `""` | Virtual host. |
| `heartbeat` | `ushort` | `0` (broker default) | Heartbeat interval in milliseconds. |
| `clientProvidedName` | `string?` | `null` | Connection name shown in the RabbitMQ Management UI. |

### Exchange and routing

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `exchange` | `string` | `""` | Target exchange name. |
| `exchangeType` | `string` | `"fanout"` | Exchange type (`direct`, `fanout`, `topic`, `headers`). |
| `deliveryMode` | `RabbitMQDeliveryMode` | `NonDurable` | Persistence of published messages. |
| `routingKey` | `string` | `""` | Default routing key. Can be overridden per event via `ISendMessageEvents`. |
| `autoCreateExchange` | `bool` | `false` | Declare the exchange on startup if it does not exist. |

### TLS / SSL

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `sslEnabled` | `bool` | `false` | Enable TLS for broker connections. |
| `sslServerName` | `string?` | first hostname | Server name used for certificate validation. |
| `sslVersion` | `SslProtocols` | `None` | TLS protocol version. |
| `sslAcceptablePolicyErrors` | `SslPolicyErrors` | `None` | Tolerated certificate validation errors. |
| `sslCheckCertificateRevocation` | `bool` | `false` | Check certificate revocation status. |

### Channel pool

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `channelCount` | `int` | `64` | Number of channels held in the pool. Channels are opened eagerly in the background at startup; broken channels are replaced automatically. When all channels are in use, additional publish calls await until one is returned. |
| `warmUpMaxRetries` | `int?` | `10` | Maximum consecutive warm-up failures before the pool enters a broken state. While broken, `GetAsync` throws `InvalidOperationException` immediately so publish failures surface to the `BatchingSink` failure listener (or `WriteTo.FallbackChain(...)` wrapper) instead of blocking waiters. A 60 s cooldown elapses between exhaustion and the next probe attempt; probe success transitions the pool back to warming. Set to `null` for unlimited retries (pre-9.0 behaviour). The exponential backoff schedule between attempts (500 ms → 30 s cap) is not configurable. |

> **Deprecated:** `maxChannels` (parameter) and `MaxChannels` (property) are kept as
> `[Obsolete]` shims that forward to `channelCount` / `ChannelCount`. They will be removed in
> a future major version. See [Migrating to 9.0.0](#migrating-to-900).

### Batching

These options apply to `WriteTo.RabbitMQ` only. Audit sinks write each event synchronously
and ignore them.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `batchPostingLimit` | `int` | `50` | Maximum events written per batch. |
| `bufferingTimeLimit` | `TimeSpan` | `2s` | Flush interval for partial batches. |
| `queueLimit` | `int?` | `null` | Maximum buffered events. `null` = unbounded. |
| `retryTimeLimit` | `TimeSpan?` | `null` → `10m` | How long a failed batch is retried (with exponential back-off) before it is handed to the registered `ILoggingFailureListener` — i.e. the next link in `WriteTo.FallbackChain(...)`. Leave `null` for the 10 minute default. `TimeSpan.Zero` disables retries; failed batches go to the fallback immediately. Lower the value for high-throughput pipelines that should engage the fallback faster than the 10 minute default; raise it for noisy networks where short blips should not produce fallback writes. |

### Other options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `formatter` | `ITextFormatter?` | `CompactJsonFormatter` | Formatter used to render the event into the message body. |
| `levelSwitch` | `LogEventLevel` | `Verbose` | Minimum level for events emitted by the sink. |
| `sendMessageEvents` | `ISendMessageEvents?` | `null` | Hooks for customising message properties and routing keys (see below). |

### Failure handling

`WriteTo.RabbitMQ` runs inside Serilog's `BatchingSink`. Publish failures always
propagate so `BatchingSink`'s `ILoggingFailureListener` can observe them; the
exception is also written to `Serilog.Debugging.SelfLog`. Compose with Serilog
core's `WriteTo.FallbackChain(...)` to route failed batches to one or more
fallback sinks:

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.FallbackChain(
        primary  => primary.RabbitMQ((client, sink) =>
        {
            client.Hostnames = ["localhost"];
            client.Username  = "guest";
            client.Password  = "guest";
            client.Exchange  = "logs";
        }),
        fallback => fallback.Console())
    .CreateLogger();
```

`FallbackChain` accepts two or more configure callbacks: the first is the
primary, every subsequent callback receives the original batch when the
preceding sink in the chain throws. For listener-based reporting (no
fallback sink, just notify a custom `ILoggingFailureListener`), use
`WriteTo.Fallible(configureSink, listener)` instead.

The same composition works in `appsettings.json` by wrapping the `RabbitMQ`
block in a `FallbackChain` entry — the JSON binding ships in
`Serilog.Settings.Configuration` **10.0.1+**
([serilog/serilog-settings-configuration#474](https://github.com/serilog/serilog-settings-configuration/pull/474)).

> **Requires Serilog ≥ 4.4.0.** Setting `RestrictedToMinimumLevel` on the wrapped
> RabbitMQ sink config composes correctly with `FallbackChain`. Serilog wraps the
> sink in an internal `RestrictedSink`, which since 4.4.0 forwards optional
> interfaces — including `ISetLoggingFailureListener` — through an
> `OptionalInterfaceForwardingSink`
> ([serilog/serilog#2234](https://github.com/serilog/serilog/pull/2234)), so the
> listener-propagation chain stays intact and failed batches still reach the
> fallback. Earlier Serilog versions dropped them silently; 9.0.0 depends on 4.4.0,
> so this works out of the box.

## Audit sink

A Serilog audit sink writes events that must succeed and surfaces exceptions to the caller.
Use `AuditTo.RabbitMQ` instead of `WriteTo.RabbitMQ`. Wrap audit logging calls in
`try/catch` to handle failures.

```csharp
Log.Logger = new LoggerConfiguration()
    .AuditTo.RabbitMQ((client, sink) =>
    {
        client.Hostnames    = ["localhost"];
        client.Username     = "guest";
        client.Password     = "guest";
        client.Exchange     = "audit";
        client.DeliveryMode = RabbitMQDeliveryMode.Durable;
    })
    .CreateLogger();
```

The audit sink supports the same options as the regular sink **except** the batching options
(`batchPostingLimit`, `bufferingTimeLimit`, `queueLimit`).

## Customising message properties and routing keys

Implement `ISendMessageEvents` to set per-event message properties or compute a routing key
from the log event.

```csharp
public class CustomMessageEvents : ISendMessageEvents
{
    public void OnSetMessageProperties(LogEvent logEvent, IBasicProperties properties)
    {
        properties.Headers = new Dictionary<string, object?>
        {
            ["log-level"] = logEvent.Level.ToString(),
        };

        if (logEvent.Properties.TryGetValue("CorrelationId", out var correlationId))
        {
            properties.CorrelationId = correlationId.ToString();
        }
    }

    public string OnGetRoutingKey(LogEvent logEvent, string defaultRoutingKey) =>
        logEvent.Level switch
        {
            LogEventLevel.Error => "error",
            _ => defaultRoutingKey,
        };
}
```

Wire it up via `RabbitMQClientConfiguration.SendMessageEvents`:

```csharp
client.SendMessageEvents = new CustomMessageEvents();
```

## Multi-host configuration

Pass multiple hostnames to connect to a RabbitMQ cluster. The client will attempt each in
turn until one succeeds.

```xml
<add key="serilog:using:RabbitMQ" value="Serilog.Sinks.RabbitMQ" />
<add key="serilog:write-to:RabbitMQ.hostnames" value="host1,host2,host3" />
<add key="serilog:write-to:RabbitMQ.username" value="guest" />
<add key="serilog:write-to:RabbitMQ.password" value="guest" />
```

## Samples

Three runnable sample projects live under [`samples/`](samples/):

| Sample | Configuration style | Target |
| --- | --- | --- |
| [`NetFromCodeSample`](samples/NetFromCodeSample/) | Pure code, includes audit sink | `net10.0` |
| [`NetAppsettingsJsonSample`](samples/NetAppsettingsJsonSample/) | `appsettings.json` via `Serilog.Settings.Configuration`, includes a custom `ISendMessageEvents` | `net10.0` |
| [`NetFrameworkAppSettingsConfigSample`](samples/NetFrameworkAppSettingsConfigSample/) | `App.config` via `Serilog.Settings.AppSettings` | `net48` |

A `docker-compose.yml` at the repo root brings up a RabbitMQ broker for running the samples
and integration tests.

## Compatibility matrix

| Serilog.Sinks.RabbitMQ | .NETStandard | .NETFramework | Serilog | RabbitMQ.Client |
| --- | --- | --- | --- | --- |
| 2.0.0 | 1.6.0 | 4.5.1 | 2.3.0 | 4.* |
| 3.0.0 | 1.6.1 | 4.5.1 | 2.8.0 | 5.* |
| 6.0.0 | 2.0.0 | 4.7.2 | 2.8.0 | 6.* |
| 7.0.0 | 2.0.0 | — | 3.1.1 | 6.8.* |
| 8.0.0 | 2.0.0 | — | 4.2.0 | 7.0 |
| 9.0.0 | 2.0.0 | — | 4.4.x | 7.2.x |
| 10.0.0 | 2.0.0 | — | 4.4.x | 7.2.x |

## Migrating to 10.0.0

- **Target frameworks:** `net8.0` was removed (.NET 8 is out of official support) and
  `net11.0` was added. Supported targets are `netstandard2.0`, `net10.0`, and `net11.0`.
  Applications on .NET 8 or .NET 9 now resolve the `netstandard2.0` build. It works, but
  `RabbitMQSink` does not implement `IAsyncDisposable` there: call `Dispose()` instead of
  `DisposeAsync()`, or move to .NET 10 or later. The `netstandard2.0` build brings in
  `Microsoft.Bcl.AsyncInterfaces` (>= 8.0.0) as a dependency.
- **Dependency minimums:** `Microsoft.IO.RecyclableMemoryStream` now requires `>= 4.0.1`
  (9.0.0 required 3.0.1). `RabbitMQ.Client` 7.2.2, `Serilog` 4.4.0 and
  `Serilog.Formatting.Compact` 3.0.0 are unchanged from 9.0.0. The `netstandard2.0` build no longer references `System.Threading.Channels`
  directly; it comes in through `RabbitMQ.Client` and `Serilog`, which both require
  `>= 8.0.0` (9.0.0 required 10.0.11).

## Migrating to 9.0.0

- **`MaxChannels` is now `ChannelCount`.** The property and the `maxChannels` parameter on
  `WriteTo.RabbitMQ` / `AuditTo.RabbitMQ` have been renamed to `ChannelCount` and
  `channelCount`. The property keeps an `[Obsolete]` shim so existing code compiles with a
  warning; the parameter is a hard rename — update `appsettings.json` / `App.config` keys
  from `maxChannels` to `channelCount`.
- **Channel pool semantics changed.** The pool is now fixed-size and pre-opens all channels
  in the background at startup. When all channels are in use, additional publish calls
  await until one is returned (previous behaviour grew the pool on demand). Broken channels
  are replaced automatically in the background.
- **In-sink failure sink and `EmitEventFailureHandling` removed.** Publish failures now
  always propagate so Serilog's `BatchingSink` listener can route the original batch
  through Serilog core's `WriteTo.FallbackChain(...)` (or `WriteTo.Fallible(...)` for
  listener-based reporting). Diagnostics are written to `SelfLog` on every failure (no
  opt-in flag required). The `EmitEventFailureHandling` enum, the
  `RabbitMQSinkConfiguration.EmitEventFailure` property, the `failureSinkConfiguration`
  extension parameter, and the flat-overload `emitEventFailure` parameter are gone.
  `AuditTo.RabbitMQ` notifies any configured `ILoggingFailureListener` before rethrowing.
- **`RabbitMQSink` implements `ISetLoggingFailureListener`.** Direct-construct users
  and the audit path (`AuditTo.RabbitMQ`) can now hook a `Serilog.Core.ILoggingFailureListener`
  on the sink itself via `SetFailureListener(...)`. The batched pipeline (`WriteTo.RabbitMQ`)
  still routes failures via `BatchingSink`'s listener — Serilog does not forward
  `SetFailureListener` to inner sinks by design.
- **`Validate()` on configuration objects.** `RabbitMQClientConfiguration` and
  `RabbitMQSinkConfiguration` now expose public `Validate()` methods and are invoked during
  sink construction. Misconfiguration (missing hostnames, invalid port, zero batch limit,
  etc.) throws at startup instead of failing at first publish.
- **`QueueLimit` validation.** `QueueLimit`, when set, must be greater than zero —
  `QueueLimit = 0` now throws `ArgumentOutOfRangeException` rather than silently creating a
  zero-capacity queue. Leave the property unset (`null`) for an unbounded queue.
- **`ChannelCount` validation.** `ChannelCount` must be greater than zero. `ChannelCount = 0`
  or a negative value now throws `ArgumentOutOfRangeException` at configuration time;
  previously the channel pool silently substituted the default of 64. Omit the property (or
  leave the parameter at its default) to keep the default pool size.
- **Bounded warm-up retry with circuit-breaker recovery.** `RabbitMQChannelPool` now backs
  off exponentially (500 ms → 30 s cap) and gives up after `WarmUpMaxRetries` consecutive
  failures (default `10`). A broken pool fails `GetAsync` fast so events surface to Serilog's
  `BatchingSink` failure listener (or `WriteTo.FallbackChain(...)`) instead of blocking waiters.
  Self-heals via a half-open probe after a 60 s cooldown. Set
  `RabbitMQClientConfiguration.WarmUpMaxRetries = null` for unlimited retries — matches pre-9.0
  behaviour, but prefer `WriteTo.FallbackChain(...)` for resilience instead.
- **`Microsoft.Extensions.ObjectPool` dependency removed.** No action needed unless your
  application referenced it transitively through this package.
- **Serilog 4.4.0 required.** The minimum Serilog version is now `4.4.0` (up from
  `4.3.x`). 4.4.0 forwards optional sink interfaces — including
  `ISetLoggingFailureListener` — through restricted sinks
  ([serilog/serilog#2234](https://github.com/serilog/serilog/pull/2234)), so
  `RestrictedToMinimumLevel` composes correctly with `WriteTo.FallbackChain(...)`.
- **Target frameworks:** `net6.0` and `net9.0` were removed. Supported targets are
  `netstandard2.0`, `net8.0`, and `net10.0`.

### Migrating from `failureSinkConfiguration` to `WriteTo.FallbackChain(...)`

`WriteTo.FallbackChain(...)` ships in **Serilog core** itself (no extra package);
the JSON binding ships in `Serilog.Settings.Configuration` **10.0.1+**. The wrapper
observes the publish exception that the RabbitMQ sink now propagates and re-emits the
**entire failed batch** to the next sink in the chain (the legacy
`failureSinkConfiguration` only ever saw one event at a time).

A companion method, `WriteTo.Fallible(configureSink, listener)`, wraps a single sink
with a custom `ILoggingFailureListener` instead of routing to another sink — useful
when you want to count, alert on, or instrument failures rather than buffer them.

#### Code: delegate-style configuration

Before (8.x):

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.RabbitMQ(
        configure: (client, sink) =>
        {
            client.Hostnames = ["broker"];
            client.Username  = "guest";
            client.Password  = "guest";
            client.Exchange  = "logs";
            sink.EmitEventFailure = EmitEventFailureHandling.WriteToFailureSink
                                  | EmitEventFailureHandling.WriteToSelfLog;
        },
        failureSinkConfiguration: failure => failure.File("./log/failure.txt"))
    .CreateLogger();
```

After (9.0.0+):

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.FallbackChain(
        primary  => primary.RabbitMQ((client, sink) =>
        {
            client.Hostnames = ["broker"];
            client.Username  = "guest";
            client.Password  = "guest";
            client.Exchange  = "logs";
        }),
        fallback => fallback.File("./log/failure.txt"))
    .CreateLogger();
```

Drop `EmitEventFailure` entirely — the sink always rethrows now, which is what triggers
the fallback. The exception is also written to `Serilog.Debugging.SelfLog`, so an
explicit `WriteToSelfLog` flag is no longer needed.

#### Code: multiple fallbacks

`FallbackChain` accepts two or more configure callbacks. Each subsequent sink only
receives the batch when the preceding sink in the chain throws:

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.FallbackChain(
        primary  => primary.RabbitMQ((client, sink) => { /* ... */ }),
        fallback => fallback.Http("https://log-relay.internal/ingest"),
        fallback => fallback.File("./log/failure.txt"))
    .CreateLogger();
```

#### Code: `Fallible` for listener-based reporting

Use `Fallible` when you do not want a fallback sink but do want to be notified of
failures (metrics, alerting, custom logic):

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Fallible(
        configureSink: s => s.RabbitMQ((client, sink) => { /* ... */ }),
        failureListener: new MyMetricsListener())
    .CreateLogger();
```

#### `appsettings.json`

Before:

```json
"WriteTo": [
  {
    "Name": "RabbitMQ",
    "Args": {
      "clientConfiguration": { "hostnames": ["broker"], "username": "guest", "password": "guest", "exchange": "logs" },
      "sinkConfiguration":   { "emitEventFailure": "WriteToFailureSink,WriteToSelfLog" },
      "failureSinkConfiguration": [
        { "Name": "File", "Args": { "path": "./log/failure.txt" } }
      ]
    }
  }
]
```

After (requires `Serilog.Settings.Configuration` 10.0.1+ for `FallbackChain` binding):

```json
"WriteTo": [
  {
    "Name": "FallbackChain",
    "Args": {
      "configureSink":     { "Name": "RabbitMQ", "Args": { "clientConfiguration": { "hostnames": ["broker"], "username": "guest", "password": "guest", "exchange": "logs" } } },
      "configureFallback": { "Name": "File",     "Args": { "path": "./log/failure.txt" } }
    }
  }
]
```

Remove `emitEventFailure` and `failureSinkConfiguration` keys from the `RabbitMQ`
block. The `Using` array does **not** need a `Serilog.Sinks.Fallback` entry —
`FallbackChain` is in `Serilog` itself.

#### Audit sink (`AuditTo.RabbitMQ`)

There is **no** `AuditTo.FallbackChain` / `AuditTo.Fallible` overload — these wrappers
live on `LoggerSinkConfiguration` only, not on `LoggerAuditSinkConfiguration`. The
audit path keeps its existing throw-on-failure semantics; handle failures one of two
ways:

1. **`try/catch`** around the call site:

   ```csharp
   try
   {
       Log.Information("audit event {@Event}", payload);
   }
   catch (Exception ex)
   {
       fallbackLogger.Error(ex, "audit publish failed");
   }
   ```

2. **`ILoggingFailureListener`** on a directly-constructed `RabbitMQSink`:

   ```csharp
   var sink = new RabbitMQSink(clientConfig, sinkConfig);
   sink.SetFailureListener(new MyMetricsListener());
   Log.Logger = new LoggerConfiguration()
       .AuditTo.Sink(sink)
       .CreateLogger();
   ```

   The listener is notified before the rethrow propagates to the caller.

See [`CHANGELOG.md`](CHANGELOG.md) for the full release notes.

## References

- [Serilog](https://serilog.net/)
- [RabbitMQ .NET client](https://github.com/rabbitmq/rabbitmq-dotnet-client)
- [Serilog.Settings.Configuration](https://github.com/serilog/serilog-settings-configuration)
- [Serilog.Settings.AppSettings](https://github.com/serilog/serilog-settings-appsettings)
- [Logging in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging)

## License

Apache-2.0 — see [LICENSE](LICENSE).
