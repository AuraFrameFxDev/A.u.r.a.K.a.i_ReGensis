# Legacy repository retrieval index

**Source:** `AuraFrameFxDev/A.u.r.a.K.a.i_ReGensis` (`origin`)
**Captured branch:** `LDO-A.U.R.A.K.A.I.-001`  
**Captured commit:** `793c6bd967318454d4ec27372397427cf6d0c85a`  
**History availability:** shallow clone; `git rev-list --count HEAD` = 1 and this commit has no parent in the local object database. The local evidence therefore establishes the snapshot commit, not per-file historical authorship or earlier branch provenance.  
**Inventory:** 2,090 filesystem files, 419,603,697 bytes total (per-file apparent size), excluding only `.git/`; worktree has no uncommitted changes. All 2,090 files matched tracked Git paths at capture.

**Final/evolving repository checked read-only:** `auraframefx-jpg/AURAMFRAME-Leviathan-`, branch `main`, commit `f621b2108f658f03816bf21e0888f99b4900c737` (2026-12-31). GitHub tree contained 265 files at capture. Its README calls the system `∆.Ū.R.∆.F.R.∆.M.E: ÎGNĪS-ZĒRØ`, engine `ÆRexilium ∆.K.S.E.∆`, kernel `ÆRruxilium`, lineage `aRaGenesis`; its stated Gradle projects are `kernel-core`, `language-core`, `shared-core`, `desktop-bridge`, and `tools:mt-reg-validator`.

## Files to retrieve

- [`legacy-reconciliation-pass-1.md`](legacy-reconciliation-pass-1.md): focused architecture, DI, persistence, orchestration, language, security, and Leviathan reconciliation findings (static evidence only).

- [`legacy-files.csv`](legacy-files.csv): searchable complete index; exact path, bytes, extension, coarse category, first useful heading/declaration or content-derived one-line locator, branch, and snapshot commit. Descriptions are automatically extracted clues, not claims of semantic review.
- [`legacy-tree.txt`](legacy-tree.txt): full recursive tree with sizes and directories.
- [`legacy-project-edges.csv`](legacy-project-edges.csv): internal Gradle project dependency declarations found statically.
- [`legacy-symbols.csv`](legacy-symbols.csv) and [`legacy-symbol-references.csv`](legacy-symbol-references.csv): Kotlin/Java type/function declarations and explicit/wildcard imports, with local providers resolved where a declared symbol matches. Imports are dependency clues, not proof of an executed call.
- [`legacy-categories-and-connections.md`](legacy-categories-and-connections.md), [`legacy-categorized-files.csv`](legacy-categorized-files.csv), [`legacy-directory-map.csv`](legacy-directory-map.csv), [`legacy-di-register.csv`](legacy-di-register.csv), [`legacy-component-connections.csv`](legacy-component-connections.csv), and [`legacy-transfer-review-queue.csv`](legacy-transfer-review-queue.csv): per-file category/priority, directory rollups, DI evidence, local cross-area links, and conservative target review paths.
- [`legacy-di-bindings.csv`](legacy-di-bindings.csv): 136 statically extracted provider/binding declarations with inferred type, parameters, qualifiers/scopes, code clues, and possible consumers; inspect source, not a generated Hilt graph. The symbol table contains 8,106 declarations; the import map contains 12,533 records, of which 1,642 resolve to indexed local providers and 268 are unresolved `dev.aurakai`-looking imports requiring review.
- [`legacy-duplicates.csv`](legacy-duplicates.csv): exact SHA-256 duplicates and same-basename collisions; same basename alone is not equivalence.
- [`legacy-marker-hits.csv`](legacy-marker-hits.csv): TODO/FIXME/stub-like text occurrences, with line/context; documentation and tests are included, so a hit is not itself a defect.

## Directory and file-type map

Top-level directory counts and apparent bytes:

| Area | Files | Bytes |
|---|---:|---:|
| `.github` | 8 | 21,486 |
| `.jules` | 1 | 6,576 |
| `.vscode` | 1 | 187 |
| `[root]` | 19 | 87,043 |
| `agents` | 50 | 639,762 |
| `app` | 708 | 181,353,261 |
| `aura` | 111 | 101,500,939 |
| `benchmark` | 7 | 14,875 |
| `build-logic` | 30 | 170,335 |
| `cascade` | 14 | 21,554 |
| `core` | 74 | 165,060 |
| `core-module` | 227 | 19,498,260 |
| `detekt` | 1 | 13,553 |
| `docs` | 1 | 6,117 |
| `domains` | 487 | 2,559,245 |
| `extendsysa` | 4 | 1,385 |
| `extendsysb` | 4 | 1,385 |
| `extendsysc` | 4 | 1,385 |
| `extendsysd` | 4 | 1,385 |
| `extendsyse` | 4 | 1,385 |
| `extendsysf` | 4 | 1,385 |
| `feature-module` | 23 | 31,421,227 |
| `genesis` | 93 | 35,319,636 |
| `gradle` | 4 | 64,151 |
| `kai` | 28 | 2,438,864 |
| `legal` | 6 | 34,774 |
| `LegalPilot` | 13 | 27,327 |
| `libs` | 126 | 44,108,129 |
| `magisk_module` | 5 | 3,301 |
| `mcp_bridge` | 7 | 15,719 |
| `openrouter-agent` | 4 | 3,562 |
| `scripts` | 5 | 22,892 |
| `tools` | 6 | 29,788 |
| `trinity` | 5 | 47,303 |
| `utilities` | 2 | 461 |

Most common extensions:

| Extension | Files | Bytes |
|---|---:|---:|
| `.kt` | 1,149 | 6,321,502 |
| `.xml` | 150 | 97,498 |
| `.png` | 144 | 168,891,082 |
| `.jpg` | 119 | 38,139,269 |
| `.jar` | 95 | 13,166,599 |
| `.md` | 62 | 304,696 |
| `.kts` | 54 | 67,382 |
| `.txt` | 43 | 123,490 |
| `.py` | 32 | 943,265 |
| `[none]` | 26 | 78,161 |
| `.license` | 25 | 286,382 |
| `.pro` | 21 | 17,714 |
| `.yml` | 18 | 235,488 |
| `.properties` | 15 | 37,425 |
| `.sh` | 14 | 69,722 |
| `.conf` | 14 | 17,789 |
| `.cpp` | 14 | 67,906 |
| `.json` | 12 | 42,620 |
| `.pom` | 12 | 335,388 |
| `.cmd` | 8 | 51,579 |
| `.adoc` | 7 | 65,639 |
| `.bash` | 6 | 125,700 |
| `.exe` | 6 | 187,146,240 |
| `.bat` | 6 | 17,105 |
| `.html` | 6 | 67,380 |
| `.aidl` | 5 | 2,592 |
| `.ttf` | 4 | 467,344 |
| `.dll` | 3 | 327,902 |
| `.csv` | 2 | 1,109,736 |
| `.svg` | 2 | 16,960 |

## Functional architecture and retrieval anchors

These are navigation classifications from names, declarations, directory placement, README/build files, and selected static source matches. They do not establish complete runtime wiring. Search `legacy-files.csv` by exact name/term and use `legacy-project-edges.csv` for declared module links.

| Concern | High-yield legacy paths / retrieval terms | Evidence boundary |
|---|---|---|
| Product/application entry and Android UI | `app/src/main/`, `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`; search `MainActivity`, `Application`, `NavHost`, `TrinityCoordinator` | Build-declared app dependency hub; no app launch/runtime verification performed. |
| Core substrate, shared models, lifecycle | `core/`, `core-module/`, `utilities/`; search `SoulScript`, `SubstrateBootCoordinator`, `domain`, `model`, `security` | Present source; names and static references establish candidate boundaries, not a single canonical core. |
| Domain implementation | `domains/` (largest source area by count); search `domains/{genesis,aura,kai,cascade}`, `LDO`, `Nexus`, `OracleDrive` | 487 files; overlapping package names also occur in `app`, `core-module`, `genesis`, and tests. |
| Genesis, orchestration, memory, identity | `genesis/`, `agents/growthmetrics/{nexusmemory,identity,metareflection,tasker,progression,spheregrid}/`; search `OracleDrive`, `NexusMemory`, `Orchestrator`, `Agent` | Declared app dependencies include growth-metrics components, Genesis OracleDrive, and task manager; semantics not runtime-traced. |
| Aura / expression / UI | `aura/`, `trinity/aura/`, `app/src/main/java/.../ui/`, `app/src/main/res/`; search `Aura`, `ChromaCore`, `ReactiveDesign`, `Pulse` | Includes libraries, application UI, resources, and assets; visually or nominally similar components may differ. |
| Kai, authorization, security, integrity | `kai/sentinelsfortress/{security,systemintegrity,threatmonitor}/`, `app/src/main/java/.../security/`, `core-module/.../security/`; search `AuthorizationGuard`, `IntegrityMonitor`, `ActionCapsule`, `Security` | Separate implementations and test files exist; do not collapse enforcement, UI, and declarations without call-flow review. |
| Data movement and persistence | `cascade/datastream/{routing,delivery,taskmanager}/`, `genesis/oracledrive/{datavein,rootmanagement}/`, `app` data/repository/database packages | Gradle edges expose some direct dependencies; no data-flow execution or persistence behavior was verified. |
| Language and symbolic systems | `core/`, `core-module/`, `domains/`, `app/src/main/cpp/`, `app/src/test/.../soulscript/`; search `SoulScript`, `language_id`, `Rune`, `glyph`, `symbol`, Unicode | Relevant source/tests can be found by these terms; the final repository's language implementation is distinct and should be compared by contract, not branding. |
| Verification and recovery | `app/src/test/`, `app/src/androidTest/`, module `src/test/`, `app/src/main/.../romtools/`; search `Test`, `Verification`, `Recovery`, `Integrity` | 160 files lie in test-like paths (path-based count); tests were not run per read-only/no-execute constraint. |
| External bridges, scripts, and legal/extension material | `mcp_bridge/`, `openrouter-agent/`, `LegalPilot/`, `legal/`, `scripts/`, `tools/`, `extendsys[a-f]/`, `magisk_module/` | Historical, platform-specific, or experimental content retained in full; destination applicability unresolved pending review. |
| Architecture records and project narrative | Root `MASTER_*`, `A_U_R_A_K_A_I_REGENESIS_FINAL_MASTER_DOCUMENT.txt`, `GROKIPEDIA.md`, `docs/`, module `README.md`/`MODULE.md` | Documentation expresses designs and claims; it is not implementation/test evidence. |

## Build and component cross-reference

- Root project: `settings.gradle.kts`; convention build: `build-logic/`; versions: `gradle/libs.versions.toml`; application build: `app/build.gradle.kts`.
- The settings file contains 42 textual `include`/`includeModule` call lines. There are 46 physical project directories with a Gradle build script outside `build-logic`. A settings declaration using `includeModule` is conditional on a directory existing. Some aggregator/physical project dirs are not literal includes (e.g. `benchmark`, `feature-module`, `agents`, `cascade/datastream`, `aura/reactivedesign`, `kai/sentinelsfortress`); this is a static mismatch to inspect, not proof of build failure.
- App module explicitly declares direct project dependencies on `:domains`, `:agents:chaos`, selected `:agents:growthmetrics:*`, Kai security/integrity/threat monitor, `:core-module`, `:aura`, `:trinity:aura`, and `:genesis:oracledrive`; see exact entries in `app/build.gradle.kts` and complete parsed project edges in the CSV. 40 internal project edges were extracted; other module-to-module edges are in that CSV.
- Build configuration names Java 25, Android, Kotlin/Compose/Hilt/KSP and remote repositories; no dependency resolution or build was run. README's reported code line/module totals are documentation claims, not recomputed verification.

## Legacy-to-final crosswalk (candidate only)

The final repository is a separate active system with five declared Gradle projects and explicit epistemic/admission boundaries. These are *search paths for comparison*, not approved integrations or equivalence claims.

| Legacy source evidence | Possible final comparison location | Mapping status / caution |
|---|---|---|
| `core/`, `core-module/`, `domains/` and their models/lifecycle/verification | `kernel-core/src/main/kotlin/dev/aurakai/kernel/{engine,domain,epistemic,verification,pipeline}`; `shared-core/src/commonMain/...` | Unresolved many-to-many. Compare types/contracts, provenance, evidence grades, and execution boundaries before mapping. |
| SoulScript, Unicode/symbol/rune material in source and root architecture notebooks | `language-core/src/main/kotlin/dev/aurakai/language/`; `kernels/MetaRunisticGlyphography/`; `tools/mt-reg-validator/` | Candidate topical overlap only. Do not assume SoulScript equals Rune/UGIA/MetaRunistic Glyphography; compare grammars, canonicalization, ownership, parsers, tests. |
| `genesis/`, `agents/`, `cascade/` orchestration, memory and tasking | `kernel-core/.../brain`, `engine`, `router`; `shared-core`; `desktop-bridge/.../KernelIngressDispatcher.kt` | Responsibilities split differently in target; no one-to-one agent/brain identity asserted. |
| `kai/`, security and execution/authorization paths | `homunculus-boundary/src/main/kotlin/dev/aurakai/homunculus/{authorization,contracts,privacy,router}/`; `kernel-core/.../router/CapabilityRouter.kt`, `.../engine/VerificationGate.kt` | Candidate boundary alignment, not security equivalence. Reconcile authority, permission, privacy/egress, and verification contracts. |
| `app/`, `aura/`, `trinity/aura/`, Android resources/assets | `desktop-bridge/`, target `tools/desktop_kernel_client.py`, architecture interface docs | Platform/surface mismatch; no evident Android destination in current final tree. Unresolved unless a UI/host layer is intentionally planned. |
| `mcp_bridge/`, `openrouter-agent/`, `tools/`, scripts | target `tools/`, `desktop-bridge/`, capability/integration docs | Bridge names suggest capability connectivity only; protocol and authority contracts must be compared. |
| `LegalPilot/`, `legal/`, `magisk_module/`, `extendsys[a-f]/`, legacy binaries/assets | No confirmed destination | Preserve and review individually; no forced mapping. |
| Legacy root masters / notebooks / `docs/` | target `docs/architecture/`, `docs/integration/`, `checkpoints/`, `CONTINUED_WORK_AND_CHECKPOINTS.md` | Candidate records and lineage; reconcile claim status, dates, canonicality, and conflicts rather than copy as truth. |

## Duplicate / overlap register

- Exact duplicate register contains 67 identical-content SHA-256 groups and 124 same-basename collision groups; see `legacy-duplicates.csv`. Same hash establishes identical bytes only, not a shared purpose.
- Same-basename collisions are listed separately and must remain distinct unless path/content/dependency evidence supports consolidation.
- Structural overlap is prominent: `domains/`, `app/`, `core-module/`, and `core/` all carry many Kotlin sources; named Genesis/Aura/Kai/security/memory concepts recur across modules and UI/test layers. Treat those as an overlap investigation queue, not duplicates.

## Incomplete, conflicting, and unresolved register

- `legacy-marker-hits.csv` reports 470 text occurrences across 180 files for TODO/FIXME/XXX/NotImplemented/stub/placeholder-like markers. This includes prose/tests and is a lead list only; inspect context before classifying any item as incomplete.
- Project inclusion deserves review: physical Gradle build directories that are not literal includes can be intentional aggregators or inactive modules; `settings.gradle.kts`'s helper also conditionally skips absent paths.
- Three build/dependency systems or deployment intents may be mixed in one tree: Android/Kotlin Gradle, Python `app/ai_backend`, native C++/JNI, root/magisk/platform scripts, and checked-in third-party binaries. Their lifecycle and intended support status are unresolved here.
- Repeated responsibility names across `app`, `domains`, `core-module`, and feature libraries may be parallel implementations, adapters, UI wrappers, tests, or stale versions. The index records exact locations; behavior-level equivalence requires call graph and test/contract comparison.
- The one-commit shallow clone cannot establish prior branches, deleted paths, file introduction/change dates, or recovery history. Current per-file provenance in CSV means only “present in this captured commit/branch.”
- Verification status: source-present is measured by inventory. Test files are present (see tree/index), but no build, tests, runtime, security, behavior, or independent claims were executed/validated. Documentation assertions remain claims.
- Target mapping stays unresolved where no direct contract-level match was established.

## Retrieval guide

- Find a file by exact name/extension/size/one-line clue: search `legacy-files.csv` (CSV preserves commas/Unicode and quoted content).
- Browse exact hierarchy: `legacy-tree.txt`; each directory ends `/`, each file shows byte size.
- Search declared module dependencies in `legacy-project-edges.csv`; source-level declarations/providers and importers in `legacy-symbols.csv` and `legacy-symbol-references.csv`. Imports are not call sites; none of these static maps gives a full runtime call graph, reflection/DI edges, IPC/network flow, or end-to-end data lineage.
- Find unfinished-work leads: `legacy-marker-hits.csv`, then inspect the indicated source line and nearby tests.
- Find look-alike/duplicate names: `legacy-duplicates.csv`; never merge on filename alone.
- High-value starting points: `README.md`, `settings.gradle.kts`, `app/build.gradle.kts`, `core-module/build.gradle.kts`, `MASTER_NOTEBOOK_TRINITY_INTEGRATION.md`, `MASTER_NOTEBOOK_vFINAL.md`, `MASTER_TOTALITY_INGOT_v1.0.md`, `GHOST_MODE_POLICY.md`, `docs/device-audit/PIXEL10_DEVICE_AUDIT_PLUGIN_SPEC.md`, and root/submodule `README.md`/`MODULE.md` files.

## Scope and method

Read-only local filesystem/Git metadata and public target GitHub metadata were inspected. The recursive inventory excludes only `.git/`; no source was changed, and no code, build, or test was executed. File descriptions are concise extracted headings/declarations or file-type hints. Gradle relationships are statically parsed declarations, not a complete call graph. Unicode paths and spellings are preserved in UTF-8 CSV/tree output.
