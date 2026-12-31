# Per-file categories, DI, and connection map

Legacy snapshot: `LDO-A.U.R.A.K.A.I.-001` @ `793c6bd967318454d4ec27372397427cf6d0c85a` (shallow; one commit). This extension is static/read-only. 2,090 files are categorized; source tree unchanged.

## Files

- `legacy-categorized-files.csv`: every file with one functional category, A/B/C review priority, rationale, original description, size, provenance, and static import/provider counts. Priority means order for review only; no file is labeled disposable.
- `legacy-directory-map.csv`: every directory with direct/recursive counts, bytes, categories, and priority totals.
- `legacy-di-register.csv`: DI annotation locations and nearby declarations.
- `legacy-di-bindings.csv`: statically extracted `@Provides`/`@Binds` method return types, implementation parameter types, inputs, qualifiers/scopes and nearby code clues; extraction is heuristic and must be checked against complete source.
- `legacy-component-connections.csv`: local source import links aggregated by top-level area, separated into production and test/fixture source.
- `legacy-transfer-review-queue.csv`: conservative candidate comparison paths for the final repository; no matches are asserted equivalent.

## Categories and review priority

| Category | Files |
|---|---:|
| application UI, resources, and visual assets | 341 |
| core, domain, and subsystem implementation | 315 |
| application UI and interaction surfaces | 264 |
| agents, orchestration, routing, and bridges | 212 |
| tests, benchmarks, and verification fixtures | 192 |
| memory, data, persistence, and storage | 169 |
| schemas, manifests, interfaces, configuration, and data | 117 |
| vendored binaries and packaged artifacts | 90 |
| security, identity, authorization, and integrity | 85 |
| build, CI, dependency, and repository configuration | 68 |
| documentation, architecture, policy, and recovery records | 68 |
| language, symbolic systems, and parsing | 47 |
| scripts, developer tooling, and host/platform integration | 44 |
| dependency injection and component wiring | 40 |
| other / platform-specific / unclassified (retained) | 38 |

| Priority | Files | Meaning |
|---|---:|---|
| A | 936 | First-pass kernel, language, security, wiring, persistence, orchestration, and build-contract review. |
| B | 421 | Tests, documentation, tooling, schemas/configuration, and supporting evidence; retain and reconcile. |
| C | 733 | Platform UI/assets, opaque artifacts, and unclear material; preserve pending disposition. |

## DI evidence

Occurrences are not unique bindings; scopes/qualifiers affect meaning. The register includes test/fixture text and tags each row by source scope; some tests merely mention annotations as strings. It is not a resolved Hilt graph or proof injection succeeds. Production source has 963 DI annotation occurrences across 296 Kotlin/Java files; test/fixture paths have 32 occurrences across 11 files.
- `@Singleton`: 314
- `@Inject`: 260
- `@Provides`: 113
- `@ApplicationContext`: 66
- `@Module`: 54
- `@InstallIn`: 54
- `@HiltViewModel`: 40
- `@Qualifier`: 25
- `@Binds`: 24
- `@AndroidEntryPoint`: 19
- `@Named`: 15
- `@HiltAndroidApp`: 11
- DI annotation evidence occurs in 307 Kotlin/Java files. Binding anchors include `@Provides`, `@Binds`, `@Module`, `@InstallIn`; injection sites include `@Inject`, `@HiltViewModel`, `@AndroidEntryPoint`; qualifiers/scopes require special attention.
- High-yield locations include `app/src/main/java/dev/aurakai/auraframefx/di/`, `app/src/main/java/dev/aurakai/auraframefx/sovereignty/SovereigntyQualifiers.kt`, `agents/growthmetrics/identity/src/main/java/dev/aurakai/auraframefx/agents/growthmetrics/identity/di/`, and `agents/growthmetrics/nexusmemory/src/main/kotlin/dev/aurakai/auraframefx/agents/growthmetrics/nexusmemory/di/`.

### High-signal DI follow-up findings (source-present, not runtime-verified)

- **Explicit null providers:** `app/src/main/java/dev/aurakai/auraframefx/di/KaiModule.kt` returns `KaiController? = null`; `WorkerModule.kt` returns `HiltWorkerFactory? = null`. Corresponding tests explicitly assert the Kai placeholder. These are not functioning services.
- **Generic shim:** `domains/.../kai/AppBindingsModule.kt` binds an interface-shaped contribution as `Any = Any()` under `provideLegacyTaskScheduler`; consumers expecting `TaskScheduler` are not satisfied by this method on type alone. Inspect compile-time Hilt aggregation; likely legacy shim/dead-end, not a task scheduler implementation.
- **Hard-coded model stand-ins:** `AIServiceModule.kt` returns string-only Nemotron/Gemini placeholders, an OracleDrive API whose `awaken`/`hibernate` always succeed and whose sync result is fixed after delay, and Commerce Search that is mock in debug/empty in release. These must not be classified as real connected AI/storage providers.
- **Potential unqualified duplicate outputs:** `app/di/ThemeModule.kt` and `app/ui/theme/di/ThemeModule.kt` each provide a singleton `ThemeService`, but imports show different fully qualified types (`ui.theme.ThemeService` vs `ui.theme.service.ThemeService`). They are not automatically a Hilt collision; determine whether both classes/interfaces exist and which consumers request each. `app/di/AppStateModule.kt` and `DataStoreModule.kt` both return `DataStore<Preferences>` but carry different custom qualifiers (`@AppStateDataStoreAnnotation` and `@AuraSettingsDataStore`), so not the same key. Other same-simple-name types (e.g. `MemoryDao`, `ChatModel`) may be different FQCNs or require qualifiers.
- **Database migration risk:** `app/di/DatabaseModule.kt` configures Room destructive migration with `dropAllTables=true`; core LDO and consciousness databases also enable destructive migration. The NexusMemory module uses `fallbackToDestructiveMigration(false)`, which appears to select the overload with a boolean argument rather than “non-destructive”; inspect Room API semantics/version before relying on the comment. Persistence/recovery is not demonstrated.
- **Resource-qualified config:** `NetworkModule`/CollabCanvas define URL strings with different qualifiers; no conclusion from matching `String` output alone. `ConsciousnessModule` emits four `OllamaChatModel` values and `OpenRouterModule` four `ChatModel` values; inspect exact qualifiers and constructor consumers for graph keys.

## Connections and transfer

`legacy-project-edges.csv` contains 40 declared Gradle project edges. `legacy-symbol-references.csv` contains static import/provider matches; 1,642 symbol-reference rows resolve to indexed local providers and 268 `dev.aurakai`-looking import rows are unresolved in the local declaration index. Wildcard imports may expand into several symbol rows. The reverse `genesis -> app` link present in the initial aggregate is test-only (`RomToolsManagerTest.kt`), not evidence of a production dependency. These are investigation leads, not necessarily broken imports. No import map establishes runtime callers or full data flow.

First-pass destination review: kernel/evidence → `kernel-core`; language candidates → `language-core`, `kernels/MetaRunisticGlyphography`, and `tools/mt-reg-validator`; agent/memory/orchestration → `kernel-core` brain/engine/router and `shared-core`; authorization/security → `homunculus-boundary` and kernel router/gates. These remain unresolved until contracts, tests, provenance, and authority are compared. Android UI/assets and legal/Magisk/extension/binary material have no confirmed direct target location.

## Evidence boundaries

This classifies every path by heuristics, not human semantic review. Documentation is not implementation evidence; source presence is not tested behavior; tests are not passing evidence. The final repository was read-only inspected. No build, test, script, binary, or runtime was executed.
