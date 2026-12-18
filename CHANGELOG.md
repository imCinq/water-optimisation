# Changelog

All notable changes to Water Optimisation are documented here.

## 1.1.4 — Unreleased

- Add Fabric 26.4.1 build target (`-Ptarget_minecraft=26.4.1`, Java 25, Fabric Loader 0.20.1+, Fabric API 0.170.0+26.4.1, optional Mod Menu 22.0.0-rc.2+). It reuses the `src/26.4` sources; all four mixin target classes are byte-identical between 26.4 and 26.4.1. The 26.4 jar only accepts Minecraft 26.4 exactly, so 26.4.1 needs its own jar.

## 1.1.3

- Add Fabric 26.4 build target (`-Ptarget_minecraft=26.4`, Java 25, Fabric Loader 0.20.1+, Fabric API 0.169.3+26.4, optional Mod Menu 22.0.0-rc.1+). Minecraft 26.4 changed the GUI render API, so the settings screen and HUD registration have 26.4-specific copies under `src/26.4`; the 26.4 build uses Loom 1.19.7 (set in `settings.gradle`).

## 1.1.2

- Move the NeoForge 26.3 build from NeoForge 26.3.0.45-beta to stable NeoForge 26.3.0.86 (Java 25). Other loader builds are unchanged.
- Release validation is tracked in [the NeoForge 26.3 guide](docs/NEOFORGE_26_3.md).

## 1.1.1

- Add Fabric 26.1.2 build target (`-Ptarget_minecraft=26.1.2`, Java 25, Fabric Loader 0.19.5+, Fabric API 0.155.3+26.1.2, optional Mod Menu 18.0.2+).

## 1.1.0

- Redesign the settings screen: one tabbed screen (General, Water, Particles) replaces the main and Advanced screens. Each option has an icon, a plain-language explanation, and a note when it is unavailable or has no effect.
- Change the default "Open settings" key from `O` to `K`, because Minecraft 26.3 binds `O` to its Friends key. Players who already saved a binding keep it and can rebind under Controls.
- Add NeoForge 1.21.11 (NeoForge 21.11.45+, Java 21).
- Add Forge 26.3 (Forge 66.0.2+, Java 25) as a one-time release; no further Forge updates are planned.
- Add NeoForge 26.3 (NeoForge 26.3.0.45-beta+, Java 25), published as an addition to the v1.1.0 release. It is built on NeoForge's 26.3 beta line; v1.1.1 will move it to the first stable NeoForge 26.3 release.
- Fabric 26.3 and Fabric 1.21.11 continue.

## 1.0.0

- Release the v1.0.0 Fabric line for Minecraft 26.3 and 1.21.11; Fabric 26.2, Fabric 1.21.1, and NeoForge 26.2 are retired after the 0.0.10 release. NeoForge 26.3 development is tracked separately as an engineering preview and is not part of this release.
- Add the isolated Fabric 1.21.11 client baseline and migrate its HUD registration to `HudElementRegistry`.
- Unify the native Fabric and NeoForge settings semantics around a derived `Custom` state, an explicit hidden-water skipping toggle, and a capability-aware reduced-inward-faces toggle while preserving Apply/Cancel behavior.
- Add bounded mouse-wheel scrolling and clipped content to the Advanced settings screen while keeping Reset and Done fixed at the bottom.

## NeoForge 26.3 development history

- The NeoForge 26.3 target started as a separate preview based on NeoForge's
  `26.3.x` development branch and a local preview coordinate. It shipped in
  v1.1.0 on NeoForge 26.3.0.45-beta.

## 0.0.10

- Add Fabric 26.3 as a supported target alongside the existing Fabric 26.2, NeoForge 26.2, and Fabric 1.21.1 targets using `-Ptarget_minecraft=26.3`, with isolated output under `build/26.3/libs/` producing `water-optimisation-0.0.10-mc26.3-fabric.jar`.
- Use Java 25, Fabric Loader `0.19.5`, Fabric API `0.160.6+26.3`, and optional Mod Menu `21.0.0-beta.1`. Enforce the Fabric API metadata floor `>=0.160.6+26.3` for the 26.3 target only; older targets retain their metadata behavior.
- Adapt only the keyboard input adapter for 26.3 while sharing the remaining modern client code; Sodium continues to own geometry with a particle-only fallback.
- Pin the Gradle 9.7.1 distribution SHA-256 checksum in the wrapper configuration.
- Make configuration logging privacy-safe in modern Fabric, legacy Fabric 1.21.1, and NeoForge: use a fixed relative configuration label and generic error categories rather than absolute paths, configuration values, or exception payloads.
- Replace modern fluid invocation HEAD/RETURN cleanup with a real MixinExtras `@WrapMethod` try/finally. `TessellationContext` clears eligibility on ordinary returns, cancellation, and exceptions, and restores outer eligibility after nested invocations; fluid diagnostics closure uses the entry-time flag.
- Correct the ceiling-water predicate bug in shared modern Fabric and NeoForge 26.2: require ordinary source water above before skipping tessellation. Solid-rendering neighbors remain allowed below and at the sides, but a solid ceiling alone does not hide the water surface beneath it. The [historical audit follow-up](docs/FABRIC_26_3_CHECKLIST_AUDIT.md) explicitly retracts the earlier dismissal of this visual-review issue.
- Expand the Fabric 26.3 suite to 25 tests: 16 config-model tests, 4 context helper tests, and 5 mocked predicate tests; the local `test` run passed all 25. The earlier forced `test build verifyArtifact --rerun-tasks` pass had 20 tests, not 25, and a separate NeoForge 26.2 build passed 20 tests before the mocked predicate fixture was added. No project-run in-game tests were run for this hardening; CI passed for the current SHA for builds and startup smoke per runs 35237266215 and 35237266249. Recorded user validation dated 2026-09-17 covered Apple M2 hardware, macOS 27, OpenGL, Sodium absent, and Mod Menu present on the Fabric 26.3 artifact (SHA-256 `d50d3074a14a0bd70daa7474e91f4f5d54a8751d6ceb5f4a8f84be6ab0db7d24`); a follow-up pass covered Mod Menu present with most settings, and a further pass covered Sodium present and the Vulkan backend, with no failures observed, though the Sodium version and scenes were unspecified. OIT on/off, the full visual matrix, transformed-hook observation/skips, other backends, unknown-renderer compatibility, mod-off/on benchmark checks, and FPS remain untested; see the [Fabric 26.3 guide](docs/FABRIC_26_3.md) and [release notes](docs/FABRIC_26_3_RELEASE_NOTES.md).

## 0.0.9 — 2026-09-07

- 🧱 Add a standalone Minecraft 26.2 NeoForge target with loader-specific entrypoint, events, metadata, screens, and mixins while reusing version-neutral policy and assets.
- 📦 Verify the exact NeoForge runtime JAR contents and launch that packaged artifact in both client and dedicated-server CI runs.
- 🔎 Require and audit the NeoForge 26.2 renderer mixins so target drift cannot silently disable an advertised optimization.
- 🛠️ Target NeoForge's patched `FluidRenderer.shouldRenderFace` overload so the hidden-water fast path applies in the packaged runtime.
- 📄 Package the MIT license, separate runtime/sources/log artifacts, and document the initial NeoForge 26.2.0.77+ support floor.
- 🛡️ Preserve newer configuration files during a downgrade by using safe defaults and refusing to rewrite the unsupported schema.
- 🧹 Remove the remaining 1.21.1 global text-scrolling hook so both targets use vanilla widget scrolling.
- 🧰 Keep the repository privacy audit from scanning linked-worktree metadata pointers.
- 🧪 Add a tag/manual exact-artifact production-client startup smoke for both Minecraft targets.
- ⚡ Make the 1.21.1 water probe fail fast after each neighbor rejection and avoid fluid-state extraction for non-water neighbors.

## 0.0.8.1 — emergency hotfix

- 🚑 Remove the optional 26.2 text-scrolling mixin that could crash the client during startup.
- ✅ Keep the water-rendering, diagnostics, and 1.21.1 improvements from v0.0.8.
- 📦 Publish replacement runtime JARs for Minecraft 26.2 and 1.21.1.

## 0.0.8 — superseded

- ⚠️ Superseded by v0.0.8.1 for Minecraft 26.2 because its optional text-scrolling mixin could crash startup.

- ⚡ Remove unconditional fast-path observer writes and avoid resetting the particle-budget atomic when no budget is active.
- 🧭 Keep Sodium ownership and the existing narrow 26.2/1.21.1 water-visibility proofs unchanged while reducing hot-path policy overhead.
- 🧭 Replace separate fast-path observer flags with generation-tagged atomic state so an older observation cannot clear a newer armed generation.
- 📊 Bind fluid visits, face records, fast-path skips, and sampled timing to the counter generation active when each fluid invocation starts.
- 🔄 Reset diagnostics and invalidate cached HUD lines immediately after configuration changes.
- 🔎 Separate configured fast-path state, effective active state, hook observation, and actual skipped fluid blocks in diagnostics.
- 🛡️ Preserve the 1.21.1 center-source and upward-neighbor early rejection before its remaining conservative source-water probe.
- 🧾 Clarify advanced rendering-mode labels and explain hidden-water fallbacks in the in-game tooltips.
- 🛡️ Keep Sodium-owned geometry permanently outside this mod's scope unless the project scope is formally reconsidered.
- 📝 Clarify target-specific renderer behavior and diagnostics guidance in the README and documentation.
- ✅ Automated tests, privacy and client-only audits, packaging checks, and code review completed. Exact-artifact runtime and visual validation with and without Sodium remains outstanding; no universal FPS claim is made.

## 0.0.7 — 2026-09-03

- 🛡️ Fix diagnostics fluid-timing state after toggling the diagnostics HUD during a sampled tessellation.
- 🛡️ Make reduced-face policy target-aware so Minecraft 1.21.1 cannot advertise an unsupported geometry path.
- ⚡ Short-circuit the 1.21.1 source-water probe on visible top faces and reuse its mutable neighbor position.
- 📊 Show whether the optional fast-path hook has actually been observed in diagnostics.
- 🧹 Remove the unused fallback-logging setting and migrate it out of existing client configuration files.
- 🛠️ Reflow the main preset screen after profile changes and remove a source of Advanced-screen footer overlap.

## 0.0.6 — 2026-09-03

- 🛡️ Restore strict 26.2 mixin hook requirements so a missing required hook cannot silently advertise an inactive optimization; only the local-capture hook remains explicitly fail-soft.
- 🧹 Remove the unvalidated 26.2 far-water ownership prototype and its public control after visual correctness failures; normal translucent rendering remains authoritative.
- 🧹 Rewrite older configuration files that contain the retired far-water setting without changing the user's remaining settings.
- ⚡ Reduce 1.21.1 fast-path probe overhead by reusing one mutable neighbor position and deriving fluid states from the fetched block states.
- 🛠️ Keep Sodium fully renderer-owned and preserve conservative vanilla fallbacks for unsupported or ambiguous cases.
- ✅ Remote builds, tests, privacy audits, and client-only audits pass for Minecraft 26.2 and 1.21.1.

## 0.0.5 — 2026-09-01

- Add the opt-in 26.2 far-water pass with a camera-following 320-block hard cutoff and conservative section ownership.
- Carry exact upward still-water faces through compiled section meshes and draw them through Minecraft's translucent pipeline.
- Preserve vanilla fallbacks for flowing, waterlogged, transparent, partial, overlay-adjacent, mixed, and ambiguous scenes.
- Mark reduced water geometry as a red `Experimental: Reduce water geometry?` option with a hover warning that it may cause visual and graphical issues.
- Remove the unsupported flat-surface prototype and its disabled settings control entirely.

## 0.0.4 — 2026-08-31

- Package target-specific artifacts for Minecraft 26.2 and 1.21.1 in the same GitHub Release.
- Add a target-isolated Minecraft 1.21.1 compatibility profile using Java 21, remapping Loom, official Mojang mappings, older client GUI/HUD APIs, and a conservative source-water/particle path.
- Keep Minecraft 1.21.1 Sodium geometry on a particle-only fallback until its older renderer is reviewed independently.
- Start the dedicated far-water GPU track earlier: document the water-owned pass, independent distance/fog policy, and future LOD boundary without adding an unsafe shared-translucency cull or placeholder setting.
- Make selecting any non-Vanilla preset turn the master switch on, while Vanilla still restores the disabled reference state.
- Show the effective water path in the main settings screen so Sodium ownership and unavailable geometry options are explicit.
- Add a fail-closed Sodium 0.9.x/Minecraft 26.2 bridge for the opt-in reduced-inward-face experiment without duplicating Sodium's fluid renderer, hidden-fluid culling, or translucent sorting.
- Keep unknown Sodium builds on the particle-only fallback until a matching renderer hook is reviewed.

## 0.0.3 — 2026-08-30

Small compatibility and settings-clarity release.

- Explain in Advanced settings when Sodium owns fluid rendering and why the overlapping vanilla fluid-geometry controls are unavailable.
- Show the Sodium notice only when Sodium is present and account for its wrapped height in the responsive layout.
- Preserve the existing client-only boundary, vanilla fallbacks, and Sodium renderer ownership behavior.

## 0.0.2 — 2026-08-30

Polish release focused on making the mod identifiable and easier to install.

- Packaged the supplied water-block logo as the Fabric mod icon so compatible mod lists can display it.
- Added the icon path to the generated Fabric metadata.
- Kept the public README logo, installation guidance, compatibility notes, and client-only boundaries aligned with the packaged artifact.

## 0.0.1 — 2026-08-30

The first official release of Water Optimisation for Minecraft 26.2.

- Published the client-only rendering and cosmetic-particle optimization package with Fabric-compatible metadata.
- Added clear Vanilla, Balanced, Performance, and Maximum FPS profiles with native Minecraft settings screens.
- Added the Cinq water-block logo to the public project presentation and refreshed the README for installation, configuration, compatibility, and testing.
- Kept the conservative hidden source-water fast path as the recommended performance option.
- Kept Maximum FPS opt-in because reduced inward water faces can change unusual inside-water or transparent-boundary views.
- Preserved Sodium renderer ownership and vanilla fallbacks for flowing, waterlogged, partial, transparent, overlay, and ambiguous cases.

## 0.1.0-preview.8

- Added a clear Maximum FPS profile that enables the existing reduced-face GPU path together with the hidden-water fast path.
- Kept the normal Performance profile conservative and vanilla-compatible.
- Reordered the hidden-water predicate to reject common open-surface water before checking all six neighbors, reducing avoidable section-compile work.
- Kept flowing, waterlogged, transparent, overlay, and ambiguous cases on vanilla behavior; Sodium remains the fluid-renderer owner when present.

## 0.1.0-preview.7

- Fixed the Advanced settings action row so the lower controls cannot be covered by the bottom buttons, including compact-height layouts.
- Removed the yellow warning copy and the redundant renderer-status line from the in-game screens.
- Reworded settings as plain-language questions, including “Skip hidden water blocks?” and “Reduce water geometry?”.
- Kept the existing conservative fallback behavior and the opt-in reduced-face GPU experiment unchanged.

## 0.1.0-preview.6

- Reorganized the native settings screens into Safe performance, Experimental GPU, and Diagnostics sections, with a compact two-column layout at normal widths and a narrow-screen fallback.
- Added clear Vanilla/Sodium renderer ownership status to the settings screens.
- Expanded the fully hidden source-water fast path to include faces hidden by full solid-rendering blocks while retaining vanilla fallback behavior for flowing, waterlogged, transparent, overlay, and ambiguous cases.
- Limited experimental reverse-face reduction to ordinary full source-water blocks so flowing and waterlogged water stay vanilla.
- Added a diagnostics counter for the reverse faces actually removed, making the GPU experiment measurable.
- Removed redundant thread-local cleanup from the reduced-face fluid path and kept safe/disabled paths free of thread-local work to reduce section-compilation overhead.
- Kept camera-relative water distance fading and global translucent-sort bypasses deferred because the shared translucent layer cannot safely make them water-only.

## 0.1.0-preview.5

- Added an explicit Experimental reduced-face mode for vanilla fluid rendering.
- Reduced-face mode keeps each outward fluid face but omits vanilla's optional reverse face, cutting translucent water geometry and overdraw at the cost of possible visual differences when viewing water from inside or through unusual transparent arrangements.
- Kept reduced-face mode off in all presets and disabled it automatically when Sodium owns fluid rendering.
- Added diagnostics and UI wording that make the visual trade-off visible before testing.
- Kept water-distance fading out of this preview because the shared translucent section layer cannot safely apply a camera-relative water-only fade without a renderer-specific implementation.

## 0.1.0-preview.4

- Sampled fluid timing in the diagnostics HUD to reduce measurement overhead.
- Made the Performance preset disable cosmetic water particles by default and enable its conservative fog-tightened bound.
- Clarified that diagnostics are for cross-checking and should be disabled for final FPS samples.

## 0.1.0-preview.3

- Added the Fabric 26.2 client-only project scaffold.
- Added native settings screens with Vanilla, Balanced, and Performance profiles.
- Added local JSON configuration with safe defaults, atomic replacement, clamping, profile reset, and invalid-file recovery.
- Added optional Mod Menu integration and a configuration keybind.
- Added a conservative interior full-source-water fast path.
- Added camera-relative water-particle admission filtering with a lifecycle-safe player fallback.
- Added opt-in diagnostics for fluid tessellation, section compilation, translucent resorting, fast-path skips, and particle filtering.
- Added Sodium renderer-ownership detection so the mod does not compete with an active Sodium fluid renderer.
- Added configuration and particle-distance unit tests, privacy audits, and client-only boundary audits.
- Added public documentation, benchmark templates, and the creator logo asset.
- Added public release checklist and exact preview build-profile documentation.
- Removed redundant setup and agent-only repository files from the public tree.
- Replaced the plan-oriented README with an implementation and testing guide.
- Fixed the SectionCompiler mixin target to match vanilla Minecraft 26.2.
- Cached configuration gates in fluid and diagnostics hot paths, reset diagnostics on saved test configuration changes, and exposed active fluid hooks and face-override counters in the diagnostics HUD.
- Added an early return for inactive fluid hook paths so disabled diagnostics and non-fast-path profiles do not perform unnecessary per-fluid policy work.
- Made the conservative interior-water probe fail fast on the open-facing side and reuse ordinary water block state data instead of performing a second fluid-region lookup.
- Made diagnostics resets generation-safe and invalidate compiled water geometry after an effective configuration change, so post-toggle counters exclude in-flight pre-toggle work and newly selected settings are rendered immediately.
- Routed settings-triggered render refreshes through Minecraft 26.2's level-extractor lifecycle to avoid clearing visible terrain directly from the settings callback.
- Removed the redundant same-fluid face override after confirming vanilla already culls those faces, eliminating the per-face policy and diagnostics callbacks.
- Moved the interior fast-path decision to vanilla's first face call so it reuses the six neighbor states already loaded by `FluidRenderer` instead of repeating chunk lookups.
- Combined the fluid-block diagnostic increment with the existing timing counter lookup to reduce diagnostic overhead when profiling is enabled.
- Reduced the Performance profile's cosmetic water-particle admission radius from 48 to 24 blocks to lower particle work while retaining nearby effects.
- Avoided rebuilding every rendered section when only particle or diagnostics settings change.
- Added a no-op fast exit for the particle hook while the mod is disabled or on the Vanilla preset.
- Cached particle-filter settings and the squared distance bound to reduce repeated CPU work for water-particle admission.
- Simplified the in-game settings labels and clarified the Sodium/vanilla fallback behavior.

The 0.1.0-preview entries below are retained as development history. The 0.0.10 package is a historical release for Minecraft 26.3, Minecraft 26.2 Fabric/NeoForge, and Minecraft 1.21.1 Fabric; v1.0.0 is the current release for Fabric 26.3 and Fabric 1.21.11.
