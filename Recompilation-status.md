# Recompilation status

Generated from [Recompilation](Recompilation): its layers and progress.

## The layers

The work is split by the [PS4 layers](https://github.com/bloodborne-native/bloodborne-mac/blob/main/docs/ROADMAP.md#the-ps4-layers), and a layer counts as native only when nothing in it
is translated any more. This repository owns two:

| Layer | Native | Where it stands | Next |
|---|---|---|---|
| [The game's code](Layer-game-code) | 96% `███████████████████░` | Recompiled and built on the player's device; opt-in, the translator is the default | The runtime's share of the game's main thread (about 11% of its busy time in Iosefka's Clinic: `rc_call` 5%, host calls 3.5%, code left to the translator 2.5%) |
| [x86 memory ordering](Layer-memory-ordering) | 0% `░░░░░░░░░░░░░░░░░░░░` | Kept on every access | Only around the engine's synchronization, with the maintainer's conditions: the generator's analysis, a safety case and a long play session |

Measured with little or no gain ("Where the CPU time goes"): clang already drops the flags nothing
reads, and plain accesses to private frames gain nothing. The order of the work: the app's
[priorities](https://github.com/bloodborne-native/bloodborne-mac/blob/main/docs/ROADMAP.md#priorities).

## Progress

*Updated 2026-11-02.* The game's executable has 179,698 functions, about 10.7 million instructions.

| | Progress | |
|---|---|---|
| Functions recompiled, running in the game | `████████████████████` 99.9% | 181,521 of 181,570, with the modules |
| Instructions recompiled | `███████████████████░` 96.2% | 10,284,725 of 10,691,122 |
| Instructions in plain C (of those recompiled) | `████████████████████` 99% | |
| CPU time recompiled, against the translator | `█████████████████░░░` 86% | 344% of one core against 402% (1st Floor Sickroom), 360% against 397% (Iosefka's Clinic, 2026-10-27) |
| Functions checked call by call (recordings) | `░░░░░░░░░░░░░░░░░░░░` 0.5% | 933 of 179,698 |
| Functions labelled by library (2026-11-02) | `███████████████████░` 95.5% | 171,706 of 179,698 |
| Functions named by hand (2026-11-02) | `░░░░░░░░░░░░░░░░░░░░` 0.2% | 1419 of 179,698, 228 sure and 1191 guesses (libGnm's command buffer methods; the engine's draw methods, state setters, mesh, model, material and lighting code; the synchronization primitives; the busiest functions; texture repositories) |
| Functions placed, of those to understand (2026-11-02) | `████████████████░░░░` 82% | 49,399 of 59,867 longer than five instructions, in FromSoftware's code or not labelled yet |
| Functions identified, of the target (2026-11-02) | `██████████░░░░░░░░░░` 54% | about 31,500 of about 58,000: 2,870 with the game's own name, 28,662 with a known role, much of that compiler and template code |

Every function is generated; the ones left to the translator are the 660 import stubs, the 130
functions that call `setjmp`, and 53 that the game's patches (51) or the runtime's live switches
(2) change. Instructions recompiled count what control flow reaches; the rest is padding and code
nothing reaches. Every recompiled function can run in the game; the call-by-call checks cover the
busiest, and the fuzzing covers every instruction form the generator handles.
