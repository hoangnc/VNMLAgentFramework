# Assistant Message

**Exported:** 17/12/2026 09:53:11
**Entry ID:** e3
**Session:** agent-74abc0a6c6c04787a945c87f74da3efa

---

# ModelManager — High-Level Design (HLD) & Detailed Design (DD)

---

# PART 1 — HIGH-LEVEL DESIGN

## 1. Overview & Purpose

**ModelManager** is a plugin module for **VNMLStudio** that discovers local LLM model folders (GGUF shards), lets users configure `llama.cpp` serve parameters, and starts/stops `llama-server` processes with live runtime status and stdout/stderr log streaming — rendered through a Reactor-based WinUI component framework.

Key capabilities:
1. **Scan** configured folders for `*.gguf` files, group shards into models, validate completeness.
2. **Configure** per-model serve parameters (GPU layers, CPU MoE offload, cache quantization, context size, port, Jinja, reasoning effort, extra args).
3. **Run** — spawn `llama.exe serve` processes, track lifecycle state, stream output.
4. **Observe** — runtime status panel and color-coded output log.

## 2. Architecture Style

**Clean Architecture / Onion**, with strict one-directional dependencies:

```
Presentation ──► Application ──► Domain
                     ▲
Infrastructure ──────┘  (implements Domain interfaces; Application stays pure)
```

| Layer | Project | Responsibility | Depends on |
|---|---|---|---|
| **Domain** | `ModelManager.Domain` | Entities (immutable records), enums, repository/process-manager **interfaces**. Zero external deps. | — |
| **Application** | `ModelManager.Application` | Use cases (`ModelManagementService`), command building, validation, DI composition. | Domain |
| **Infrastructure** | `ModelManager.Infrastructure` | Filesystem scanner, JSON persistence, process management. | Domain, Application (DTOs) |
| **Presentation** | `ModelManager.Presentation` | Reactor components, event bus, DI wiring for the plugin host. | Domain, Application |

## 3. Component View

```
┌────────────────────────────── Presentation ──────────────────────────────┐
│ ModelManagerShell (root)                                                │
│  ├─ ModelToolbar          (Scan command, debounce)                       │
│  ├─ ModelListPanel        (UseResource → GetModelsAsync)                 │
│  ├─ ConfigurationEditor    (UseResource/UseMutation, draft state)         │
│  ├─ RuntimePanel          (EventBoundComponent; Start/Stop commands)      │
│  └─ OutputLogPanel        (EventBoundComponent; log lines)                │
│ ModelEventBus (singleton) ── subscribes IModelProcessManager events,      │
│                    buffers ≤5000 outputs, raises Changed → re-render      │
└──────────────┬─────────────────────────────────────────────────────────────┘
               │ ModelManagementService (singleton)
┌──────────────▼──────────────── Application ────────────────────────────────┐
│ ModelManagementService ── facade over:                                    │
│   IModelScanner, IModelRepository, IModelConfigurationRepository,          │
│   IModelProcessManager                                                     │
│ ModelCommandBuilder (ModelDefinition+Config → ModelCommand)                │
│ CommandFormatter (quoting)                                                  │
│ ModelConfigurationValidator (rule list)                                     │
└──────────────┬─────────────────────────────────────────────────────────────┘
┌──────────────▼─────────────── Infrastructure ──────────────────────────────┐
│ FileSystemModelScanner + ModelShardResolver                                │
│ JsonModelRepository / JsonModelConfigurationRepository / JsonFileStore      │
│ LlamaProcessManager → ModelProcessSession (per model)                       │
└──────────────┬─────────────────────────────────────────────────────────────┘
┌──────────────▼─────────────────────── Domain ──────────────────────────────┐
│ ModelDefinition, ModelShard, ModelConfiguration, ModelRuntime, ModelOutput  │
│ ModelFile, LlamaServeConfig (legacy/alt), ModelStatus enum, interfaces      │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4. Key Design Decisions

| # | Decision | Rationale |
|---|---|---|
| D1 | **Immutable records everywhere** (`sealed record`, `init` setters) | Value-object semantics; safe sharing across threads; easy diffing. |
| D2 | **Interfaces in Domain, implementations in Infrastructure** | Application/Presentation depend only on abstractions; testable via fakes. |
| D3 | **`ModelManagementService` as application facade** | Single injection point for UI; orchestrates scan→persist, validate→start. |
| D4 | **Process-per-model sessions** (`ConcurrentDictionary<modelId, ModelProcessSession>`) | Isolated lifecycle, per-model runtime state, no cross-model interference. |
| D5 | **Pull-based runtime + event-based output**: `GetRuntime()` for state, `RuntimeChanged`/`OutputReceived` events for UI refresh | UI reads consistent snapshots; events only trigger re-render. |
| D6 | **`ModelEventBus` in Presentation** decouples Reactor hooks from `IModelProcessManager` events; bounded output buffer (5,000 lines) prevents memory growth. |
| D7 | **JSON-file persistence** under `%LOCALAPPDATA%\ModelManager` (models.json + configurations/*.json) with atomic write (temp file + move) | No DB dependency; crash-safe writes; human-inspectable. |
| D8 | **Model ID = SHA-256 of canonical path** | Stable, collision-resistant identity independent of file names. |
| D9 | **Validation at two levels**: `ModelConfigurationValidator` (domain rules) + UI form validators | Defense in depth; server-side rules are authoritative. |
| D10 | **Reactor hooks discipline**: `UseResource` for reads, `UseMutation` for writes, `UseMemoCells` for lists, cached COM brushes | Performance and correctness in the Reactor framework. |

## 5. Major Runtime Flows (HLD level)

**Scan flow:** Toolbar → `ScanAsync(folders)` → `FileSystemModelScanner` enumerates `*.gguf` → `ModelShardResolver` groups/validates shards → `IModelRepository.UpsertManyAsync` → UI invalidates `models/list`.

**Start flow:** RuntimePanel → `StartAsync(modelId)` → load `ModelDefinition` + `ModelConfiguration` (default if missing) → validate → `LlamaProcessManager.StartAsync` → `ModelCommandBuilder.Build` → `ModelProcessSession.StartAsync` (spawn `llama.exe serve …`) → `RuntimeChanged` → `ModelEventBus` → panel re-render.

**Stop flow:** `StopAsync` → session kills process tree → status `Stopped` → event → UI update.

**Output flow:** session stdout/stderr readers → `OutputReceived` → bus buffer (cap 5k) → `Changed` → `OutputLogPanel` re-render.

## 6. Cross-cutting Concerns

- **Concurrency:** `SemaphoreSlim` gates in repositories and sessions; `ConcurrentDictionary` for sessions/runtimes; lock for output buffer.
- **Cancellation:** all async APIs accept `CancellationToken`; scanner checks `ThrowIfCancellationRequested`.
- **Security:** model-ID path-injection guard in `JsonModelConfigurationRepository.GetPath`; argument quoting in `CommandFormatter`; `CreateNoWindow`, no shell execute.
- **Disposal:** `LlamaProcessManager : IAsyncDisposable` kills all sessions; `ModelEventBus : IDisposable` unsubscribes.
- **Extensibility:** new persistence (SQLite), new runtime (vLLM), new scanner backends — swap via DI registrations only.

---

# PART 2 — DETAILED DESIGN

## 1. Domain Layer

### 1.1 Entities

**`ModelDefinition`** (record)
- `Id` (SHA-256 hex of canonical first-shard path), `Name`, `FolderPath`, `Shards: IReadOnlyList<ModelShard>`, `MmprojPath?`, `FileSize`, `IsValid`, `ValidationMessage?`.
- Derived: `ModelPath => Shards.OrderBy(x => x.Index).First().FilePath` — the single-file entry point passed to `-m`.
- `ModelShard(int Index, int Total, string FilePath)` — positional record.

**`ModelConfiguration`** (record)
- Persisted per model. Fields with defaults: `SchemaVersion=1`, `ExecutablePath="llama.exe"`, `GpuLayers=99`, `CpuMoe=40`, `ContextSize=50000`, `Port=11434`, `TokenEmbeddingOffload="per_layer_token_embd=CPU"`, `CacheTypeK/V="q8_0"`, `EnableJinja=true`, `ReasoningEffort="high"`, `AutoStart`, `AdditionalArguments=[]`.
- `SchemaVersion` enables forward migration of stored JSON.

**`ModelRuntime`** (record) — `ModelId`, `Status: ModelStatus`, `ProcessId?`, `Port?`, `StartedAt?`, `ErrorMessage?`, `IsApiReady`. Replaced (not mutated) via `with` expressions.

**`ModelOutput`** (record) — `ModelId`, `Message`, `Timestamp`, `IsError`. One per stdout/stderr line.

**`ModelFile`** — helper record (`FilePath`, `Name`, `SizeBytes`) with `Extension`, `IsGguf`, `SizeDisplay`. *(Currently unused by scanner — candidate for removal.)*

**`LlamaServeConfig`** — alternate/legacy value object mirroring serve flags with `WithModel()`. Not referenced by Application/Infrastructure — **dead code; recommend removal or unification with `ModelConfiguration`**.

**`ModelStatus` enum** — `Stopped, Starting, Running, Stopping, Failed`. State machine: `Stopped → Starting → Running → Stopping → Stopped`; failure paths → `Failed`.

### 1.2 Interfaces

```csharp
IModelScanner.ScanAsync(folders, ct) → IReadOnlyList<ModelDefinition>
IModelRepository.GetAllAsync / GetByIdAsync / UpsertManyAsync
IModelConfigurationRepository.GetAsync(modelId) / SaveAsync(config)
IModelProcessManager:
  StartAsync(model, config, ct)
  StopAsync(modelId, ct)
  GetRuntime(modelId) → ModelRuntime?
  GetAllRuntimes() → IReadOnlyCollection<ModelRuntime>
  event RuntimeChanged : Action<ModelRuntime>
  event OutputReceived : Action<ModelOutput>
```

## 2. Application Layer

### 2.1 `ModelManagementService` (singleton)

Constructor-injected: `IModelScanner`, `IModelRepository`, `IModelConfigurationRepository`, `IModelProcessManager`.

| Method | Behavior |
|---|---|
| `GetModelsAsync` | Delegates to repository. |
| `ScanAsync(folders)` | Scan → `UpsertManyAsync` → return. |
| `GetConfigurationAsync(id)` | Repository lookup; **fallback default** `new ModelConfiguration { ModelId = id }` when none stored. |
| `SaveConfigurationAsync` | `ModelConfigurationValidator.Validate(config, checkExecutable: false)` — save without requiring exe existence; throws `InvalidOperationException` joining errors. |
| `StartAsync(id)` | Load model (throw if missing) → load config → `Validate(config)` (full, incl. exe existence) → `_processManager.StartAsync`. |
| `StopAsync`, `GetRuntime`, `GetAllRuntimes` | Pass-through. |
| `RuntimeChanged` / `OutputReceived` | Event forwarding (add/remove accessors delegate to process manager). |

### 2.2 `ModelCommandBuilder`

- Throws `InvalidOperationException(model.ValidationMessage)` if `!model.IsValid`.
- Argument order: `serve -m <ModelPath> [--mmproj <p>] -ngl <n> --n-cpu-moe <n> -ot <ot> -ctk -ctv -c <ctx> --port <p> [--jinja] [--reasoning-effort] <extra...>`.
- `MmprojPath` precedence: `config.MmprojPath ?? model.MmprojPath`.
- Numbers formatted with `CultureInfo.InvariantCulture` (avoids comma decimals).
- Working directory: `config.WorkingDirectory ?? model.FolderPath`.
- Emits `ModelCommand(Executable, WorkingDirectory, Arguments)` (DTO).

### 2.3 `CommandFormatter`

Joins quoted tokens; quotes when value contains whitespace or `"`, escaping inner quotes. *(Note: `ProcessStartInfo.ArgumentList` in the session bypasses this — formatter is only needed if launching via shell/cmd.)*

### 2.4 `ModelConfigurationValidator`

Rules (returns list of error strings):
- `ModelId` non-empty.
- Executable exists (when `checkExecutable=true`).
- `GpuLayers ≥ 0`, `CpuMoe ≥ 0`, `ContextSize > 0`, `Port ∈ [1024, 65535]`.
- `CacheTypeK/V ∈ {f16, bf16, q8_0, q5_0, q4_0, q5_1, q4_1, iq4_nl}` (case-insensitive).
- Additional args: non-whitespace, no `'\0'`.
- `MmprojPath` (if set) must exist on disk.
- `ReasoningEffort ∈ {low, medium, high}`.

### 2.5 DI (`AddModelManagerApplication`)

Registers `ModelManagementService` as singleton via factory resolving its four dependencies.

## 3. Infrastructure Layer

### 3.1 `FileSystemModelScanner`

1. Deduplicate folders (case-insensitive), skip non-existent.
2. `Directory.EnumerateFiles(folder, "*.gguf", recurse, ignore inaccessible, skip reparse points)`.
3. Partition: `IsMmproj` = filename contains "mmproj" (case-insensitive).
4. `ModelShardResolver.Resolve(modelFiles)` → shard groups.
5. `FindMmproj`: mmproj in same directory as shard[0]; if exactly 1 → use it; else require filename contains model name; else `null`.
6. `CreateModelAsync`: ID = `SHA256(upper(canonicalPath))` hex; sum shard sizes; `IsValid = group.IsComplete`.
7. Results keyed by ID (`TryAdd` — first folder wins).

### 3.2 `ModelShardResolver`

- Regex `^(?<name>.+)-(?<index>\d{5})-of-(?<total>\d{5})$` (compiled, ignore case).
- Non-matching files → single shard `(1,1,fullPath)`.
- Invalid shard (total<2, index<1, index>total) → `InvalidDataException`.
- Group by name (case-insensitive), sort by index.
- `IsComplete`: all totals equal, count == total, indices distinct, indices cover `1..total`.

### 3.3 Persistence

**`JsonFileStore`** (internal):
- Read: `FileStream` async, `JsonSerializer.DeserializeAsync`, case-insensitive props, missing file → `default`.
- Write: serialize to `path + ".<guid>.tmp"` (`CreateNew`, exclusive), flush, then `File.Move(temp, path, overwrite: true)` — **atomic-ish replace**; temp deleted in `finally`.

**`JsonModelRepository`**: `%LOCALAPPDATA%\ModelManager\models.json`; `SemaphoreSlim(1,1)` gate; `GetByIdAsync` = linear scan (fine for hundreds of models); `UpsertManyAsync` = read-modify-write merge by ID (case-insensitive).

**`JsonModelConfigurationRepository`**: `%LOCALAPPDATA%\ModelManager\configurations\<modelId>.json`; `GetPath` rejects empty IDs, invalid filename chars, `/`, `\` — path-injection defense.

### 3.4 Process Management

**`LlamaProcessManager`** (singleton, `IAsyncDisposable`):
- `ConcurrentDictionary<modelId, ModelProcessSession>`; `GetOrAdd` wires session events to manager events.
- `StartAsync`: build command → `session.StartAsync(command, port, ct)`.
- `StopAsync`: no-op if session unknown.
- `DisposeAsync`: unsubscribe, dispose all sessions, clear.

**`ModelProcessSession`** (internal, `IAsyncDisposable`):
- Fields: gate `SemaphoreSlim(1,1)`, `Process?`, `ModelRuntime`, stdout/stderr reader tasks, `_disposed`.
- `StartAsync` (under gate):
  - Reject if `_process` alive ("already running").
  - `DisposeProcessAsync()` (only disposes exited processes; awaits reader tasks).
  - Status `Starting`; `ProcessStartInfo` with redirected stdout/stderr, `CreateNoWindow`, `UseShellExecute=false`, args via `ArgumentList`.
  - On success: runtime `Running` + PID + port + `StartedAt`; raise `RuntimeChanged`; start `ReadOutputAsync` for both streams; fire-and-forget `ObserveExitAsync`.
  - On failure: dispose process, status `Failed` + message, rethrow.
- `StopAsync`: kill `entireProcessTree`, `WaitForExitAsync`, status `Stopped`.
- `ReadOutputAsync`: line loop → `OutputReceived(new ModelOutput(...))`; swallows `ObjectDisposedException`/`IOException`.
- `ObserveExitAsync`: after exit, under gate, only if still current process; exit 0 → `Stopped`, else `Failed` with code message.
- `SetStatus`: `_runtime with { Status, Port, ErrorMessage }` then raise `RuntimeChanged`.
- `DisposeAsync`: kill if alive, dispose, dispose gate.

### 3.5 DI (`AddModelManagerInfrastructure`)

Singletons: `ModelCommandBuilder`, `ModelShardResolver`, `FileSystemModelScanner→IModelScanner`, `JsonModelRepository→IModelRepository`, `JsonModelConfigurationRepository→IModelConfigurationRepository`, `LlamaProcessManager→IModelProcessManager`.

## 4. Presentation Layer

### 4.1 `ModelEventBus` (singleton, `IDisposable`)

- Subscribes `IModelProcessManager` events in ctor.
- `_runtimes: ConcurrentDictionary<modelId, ModelRuntime>`; `_outputs: List<ModelOutput>` guarded by lock, capped at 5,000 (drop-oldest).
- `Changed` event raised on every runtime/output change → drives `EventBoundComponent` re-render.

### 4.2 `EventBoundComponent<TProps>` (abstract base)

- `UseRuntime(bus, modelId)`: version counter state; `UseMemo` subscribes `bus.Changed` once (deps = bus); returns `bus.GetRuntime(modelId)`.
- `UseOutputLog(bus, modelId?)`: same pattern; returns `bus.GetOutputs(modelId)`.

### 4.3 Components

| Component | Data source | Notes |
|---|---|---|
| `ModelManagerShell` | `selectedModelId` state | Composes Toolbar, ListPanel, Editor (keyed remount per modelId), RuntimePanel, OutputLogPanel. |
| `ModelToolbar` | `UseMutation(_service.ScanAsync)` | Hardcoded `DefaultFolders = ["E:\Models"]`; Scan command with 1s debounce, `CanExecute = !scan.IsPending`; invalidates `models/list` on success only. |
| `ModelListPanel` | `UseResource(GetModelsAsync)`, stale time 2 min | `UseMemoCells` keyed on `SelectedModelId` + `OnSelect`; invalid rows red + disabled, tooltip = validation message or size. |
| `ConfigurationEditor` | `UseResource(GetConfigurationAsync)` + draft state | Form fields with Reactor validators; Save = `UseMutation(SaveConfigurationAsync)` invalidating `config/{modelId}`; splits extra args on spaces. |
| `RuntimePanel` | `UseRuntime` | Start (Ctrl+S) / Stop (Shift+S) commands gated by status; status text green when `IsApiReady`. |
| `OutputLogPanel` | `UseOutputLog` | Grid of `TextBlockElement`s, mono font, red=error / green=info, direct record init for hot loop. |
| `CachedResources` | static lazy | Singletons for brushes/fonts (COM-backed, avoid per-cell allocation). |

### 4.4 DI (`AddModelManager`)

`AddModelManagerInfrastructure()` → `AddModelManagerApplication()` → register `ModelEventBus` singleton. Host calls `services.AddModelManager()` and resolves components via `ServiceLocator`.

## 5. Error Handling Summary

| Scenario | Behavior |
|---|---|
| Invalid model (incomplete shards) | `IsValid=false`, message shown in tooltip; `ModelCommandBuilder` throws on start. |
| Invalid config | Validator error list joined into `InvalidOperationException`. |
| Executable missing | Full validation at start; save allows it (checkExecutable=false). |
| Process start failure | Status `Failed` + "Unable to start model process." |
| Non-zero exit | Status `Failed` + exit code message. |
| Corrupt/missing JSON | `ReadAsync` returns `default` → treated as "no data". |
| Path injection via modelId | `ArgumentException` in config repository. |

## 6. Identified Gaps / Recommendations

1. **`IsApiReady` is never set** — no HTTP health probe against `http://localhost:{port}/health`; RuntimePanel's "API ready" indicator is dead. Add a readiness poller in `ModelProcessSession` or a new `IApiReadinessProbe`.
2. **`AutoStart` config flag is stored but never honored** — nothing triggers auto-start on app launch.
3. **`LlamaServeConfig` and `ModelFile` are unused** — remove or consolidate.
4. **`Changed` storm**: `ModelEventBus` raises `Changed` per output line; consider batching/throttling (e.g., 100 ms coalesce) for high-throughput logs.
5. **`ModelToolbar.DefaultFolders` hardcoded** (`E:\Models`) — should come from settings/configuration.
6. **`ConfigurationEditor` port validator** allows 65–65535 while domain requires 1024–65535 — align ranges.
7. **`ModelProcessSession.DisposeProcessAsync` only disposes exited processes** — running-process cleanup relies solely on `DisposeAsync`; verify ordering.
8. **`ModelListPanel` never refreshes after scan unless stale-time expires** — mutation should invalidate `models/list` resource key (it does via `InvalidateKeys`, good) — confirm Reactor wiring.
9. **Concurrency**: `JsonModelRepository` gate is per-instance; fine for singleton, but multi-process apps could race on `models.json` — consider file locks.
10. **`ModelCommandBuilder` emits `--reasoning-effort`** — verify the target `llama.exe` build supports this flag; otherwise it's passed through to extra args.

---

### Suggested next steps
- Add a `ModelManager.Host` composition root calling `AddModelManager()` and wiring `ServiceLocator`.
- Add unit tests: `ModelShardResolver` (grouping/completeness), `ModelConfigurationValidator` (rule matrix), `ModelCommandBuilder` (argument order/invariant culture), `JsonFileStore` (atomic replace).
- Implement API-readiness probe to activate `IsApiReady`.
