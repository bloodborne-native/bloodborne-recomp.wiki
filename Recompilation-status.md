# Recompilation status

Generated from [Recompilation](Recompilation): its milestones and progress.

## Milestones

| | Goal | Status |
|---|---|---|
| R0 | Groundwork: function table, library labels, CPU profile, record and replay, native functions loaded into the game and called from translated code | Done |
| R1 | Recompiler prototype: generated C for the recorded functions, checked by replay | Done |
| R2 | Coverage: every function generated; the game runs recompiled, the translator as fallback | Done |
| R3 | Speed: integer, flags and vector instructions in C; memory ordering relaxed where safe | Done: 99.1% of instructions in C; the library takes 14% less CPU time than the translator at the same frame rate |
| R4 | Annotations: names, signatures and structs make the generated C readable; the engine's render functions first, for the native renderer's N6 | Done `████████████████████` (by its steps, below): 204 functions named and the engine's draw state, shaders, models, meshes, materials and shader programs described (`annotations/`); the draw paths counted in the game (mesh draw, deferred lighting, upload-ring draw); the synchronization primitives named and counted; the 20 busiest functions named with their signatures |
| R5 | The engine's graphics on each platform's own GPU API: [native renderer](https://github.com/bloodborne-native/bloodborne-runtime/blob/main/docs/NATIVE_RENDERER.md) (bloodborne-runtime) | N0, N1 and N4 done; N5 (the Metal backend) the default on macOS, its acceptance pending; N6 (the engine's render boundary, from R4) next |

**Now and next.** The recompiler's milestones are done; the game runs on the recompiled library,
which the launcher builds on the player's device. Next, in the app's
[roadmap](https://github.com/bloodborne-native/bloodborne-mac/blob/main/docs/ROADMAP.md) order:
the CPU work here. Its first plan is measured ("Where the CPU time goes"): clang already drops the
flags nothing reads, and plain accesses to private frames gain nothing. Next: the runtime's share
of the game's main thread (about 11% of its busy time in Iosefka's Clinic: `rc_call` 5%, host calls
3.5%, code left to the translator 2.5%); then, with the maintainer's conditions (the generator's
analysis, a safety case and a long play session), memory ordering kept only around the engine's
synchronization.

## Progress

*Updated 2026-10-28.* The game's executable has 241,821 functions, about 11.3 million instructions.

| | Progress | |
|---|---|---|
| Functions recompiled, running in the game | `████████████████████` 99.7% | 240,978 of 241,821 |
| Instructions recompiled | `███████████████████░` 96.4% | 10,861,735 of 11,268,132 |
| Instructions in plain C (of those recompiled) | `████████████████████` 99.1% | 10,761,111 of 10,861,735 |
| CPU time recompiled, against the translator | `█████████████████░░░` 86% | 344% of one core against 402% (1st Floor Sickroom), 360% against 397% (Iosefka's Clinic, 2026-10-27) |
| Functions checked call by call (recordings) | `░░░░░░░░░░░░░░░░░░░░` 0.4% | 933 of 241,821 |
| Functions labelled by library (2026-10-24) | `█████████████░░░░░░░` 62.7% | 151,562 of 241,821 |
| R4 (annotations), by its steps | `████████████████████` 100% | R4.1 to R4.5 done |
| Functions named (R4, 2026-10-28) | `░░░░░░░░░░░░░░░░░░░░` 0.05% | 204 of 241,821 (libGnm's command buffer methods; the engine's draw methods, state setters, mesh, model, material and lighting code; the synchronization primitives; the busiest functions) |

Every function is generated; the ones left to the translator are the 660 import stubs, the 130
functions that call `setjmp`, and 53 that the game's patches (51) or the runtime's live switches
(2) change. Instructions recompiled count what control flow reaches; the rest is padding and code
nothing reaches. Every recompiled function can run in the game; the call-by-call checks cover the
busiest, and the fuzzing covers every instruction form the generator handles.
