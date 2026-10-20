# Recompilation status

*Last updated: 2026-10-20 (R5 N5: the frame drawn through Metal, experimental, in bloodborne-runtime).* What the [recompilation](Recompilation) has done so far, and what is
next.

## Milestones

| | Goal | Status |
|---|---|---|
| R0 | Groundwork: function table, library labels, CPU profile, record and replay, native functions in the game | ✅ Done |
| R1 | Recompiler prototype: generated C for the recorded functions, checked by replay | ✅ Done |
| R2 | Coverage: every function generated; the game runs recompiled, the translator as fallback | ✅ Done |
| R3 | Speed: integer, flags and vector instructions in C; memory ordering relaxed where safe | 🟡 In progress |
| R4 | Annotations: names, signatures and structs make the generated C readable | ⬜ |
| R5 | The engine's graphics on each platform's own GPU API: [native renderer](https://github.com/bloodborne-native/bloodborne-runtime/wiki/Native-renderer) (bloodborne-runtime) | 🟡 N1 closed; N5 (Metal backend): the frame draws through Metal behind an experimental renderer option |

## Progress

*2026-10-10.* The game's executable has 241,821 functions, about 11.3 million instructions.

| | Progress | |
|---|---|---|
| Functions recompiled, running in the game | `████████████████████` 99.7% | 240,995 of 241,821 |
| Instructions recompiled | `███████████████████░` 93.0% | 10,484,493 of 11,268,132 |
| Instructions in plain C (of those recompiled) | `████████████████████` 98.8% | 10,353,766 of 10,484,493 |
| Speed recompiled, against the translator | `██████████████████░░` 92% | 55.2 FPS against ~60 |
| Functions checked call by call (recordings) | `░░░░░░░░░░░░░░░░░░░░` 0.4% | 933 of 241,821 |
| Functions labelled by library | `█████████░░░░░░░░░░░` 44.1% | 106,659 of 241,821 |

Every function is generated; the ones left to the translator are the 660 import stubs, the 130
functions that call `setjmp`, and 36 the game's patches changed. Instructions recompiled count
what control flow reaches; the rest is padding and code nothing reaches. Every recompiled function
can run in the game; the call-by-call checks cover the busiest, and the fuzzing covers every
instruction form the generator handles.

## Done so far

- **Function table:** 241,821 functions: 162,959 from the unwind tables, the rest found through
  calls, jumps and code pointers (many small leaf functions have no unwind entry). Every piece of
  code the game ran on a test route lies inside a known function.
- **Imports named:** the game's 660 calls into the PS4 system libraries, by name.
- **Library labels:** a first pass over the whole image (below).
- **Profiles:** CPU time per function from the running game.
- **Record and replay:** calls of up to 16 functions recorded at once, with no visible slowdown;
  the originals replay exactly.
- **Native functions in the game:** a library of native functions is loaded at start and called
  straight from translated code, at no measurable cost; the recompiler's output uses this path.

## The recompiler today

- **Generated C** for every function: 241,031 functions, 10.48 million instructions, 98.8% of them
  in plain C. The whole game builds in 11.5 minutes into a 404 MB library; a change rebuilds only
  the files it touches.
- **In the game:** 240,995 functions run recompiled; the game plays at 55.2 FPS, about 12 million
  recompiled calls a second. With only the functions a short route runs (49,071) it held 59.1 FPS:
  the full library still costs some speed (R3).
- **Imports:** calls of the PS4 libraries the runtime provides go from recompiled code straight to
  them, 2.4 million a second; 1.45 million a second still enter the translator (the PS4 libc's own
  code, and functions that hand their rest back).
- **Correct:** recordings of 40 calls each for the 933 busiest functions: 911 match every call; the
  other 22 also fail when the original runs (they read the time stamp counter, or memory other
  threads change).
- **Fuzzed:** every distinct instruction form in the game the generator handles (4,892 of them, at
  most 30 per mnemonic) runs from 200 random states through the interpreter and through its
  generated C, with no differences.
- **Safe with patches:** a function whose code a game patch changed stays with the translator.

## Found along the way

- **A lock bug in the interpreter:** after a failed `lock cmpxchg` it reported a separately loaded
  value, so a failed exchange could look successful and two threads took the same lock. It was
  the occasional heap panic during save load; fixed for everyone (main).
- **A gap in the recorder:** `vmaskmovdqu` writes to an address it doesn't name (rdi).
- **Speed:** recompiled code first ran at 51 FPS. A shared counter every thread added to, calls
  between recompiled functions going through the runtime, and instructions left to the
  interpreter cost the difference.
- **setjmp and longjmp:** recompiled import stubs left the runtime's own return address where
  `setjmp` saves it, and a later `longjmp` (the game's PNG reader) came back into a frame that was
  gone. Import stubs and the 40 functions that call `setjmp` now stay with the translator, and
  each call the runtime makes into the translator has its own return address.

## The game's code

| Library | Functions | Code |
|---|---:|---:|
| Game (`SPRJ`) | ~31,000 | 6.5 MiB |
| Havok 2014.1 | ~24,700 | 9.2 MiB |
| Dantelion2 (FromSoftware core library) | ~17,400 | 4.7 MiB |
| Scaleform GFx (menus, HUD) | ~12,300 | 3.2 MiB |
| FD4 (FromSoftware engine) | ~9,600 | 2.9 MiB |
| FMOD Ex 4.44.50 | ~6,400 | 1.3 MiB |
| Lua, YEBIS, zlib | ~4,400 | 1.7 MiB |
| Not labelled yet | ~56,300 | 10.4 MiB |
| **Total (unwind tables)** | **162,959** | **~40 MiB** |

The labels cover the functions with unwind entries; the 78,862 found since (241,821 in all, mostly
small leaf functions) are not labelled yet.

In 20 s of play in the Hunter's Dream, 933 functions ran on the main thread and the busiest 145
took half its time: no small set of functions dominates, so every function gets recompiled.

## Next

1. Speed (R3): the wide-character libc calls in native code, jump tables as C `switch`es (fewer
   hand-backs to the translator), hot functions together in the library; then measure CPU time,
   not only frames.
2. Longer and more varied routes (other areas, bosses, travel, cutscenes) to run more of the
   recompiled code in the game.
3. Known library code (zlib, Lua) matched against its sources: real names (R4).
4. Recompile at install time from the player's own copy, in the launcher.

## Updating this page

Update the date, the milestone table, the progress bars (20 blocks, one per 5%) and the numbers: checks come from `tools/recomp/replay.sh`,
calls a second from the game's log.
