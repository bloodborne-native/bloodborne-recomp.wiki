# Recompilation status

*Last updated: 2026-10-10 (R2: the 933 busiest functions run recompiled).* What the [recompilation](Recompilation) has done so far, and what is
next.

## Milestones

| | Goal | Status |
|---|---|---|
| R0 | Groundwork: function table, library labels, CPU profile, record and replay, native functions in the game | ✅ Done |
| R1 | Recompiler prototype: generated C for the recorded functions, checked by replay | ✅ Done |
| R2 | Coverage: every function generated; the game runs recompiled, the translator as fallback | 🟡 In progress |
| R3 | Speed: integer, flags and vector instructions in C; memory ordering relaxed where safe | ⬜ |
| R4 | Annotations: names, signatures and structs make the generated C readable | ⬜ |
| R5 | The engine's graphics on Metal, at the libGnm boundary | ⬜ |

## Done so far

- **Function table:** 162,959 functions from the unwind tables, with their calls and strings.
- **Library labels:** a first pass over the whole image (below).
- **Profiles:** CPU time per function from the running game.
- **Record and replay:** calls of up to 16 functions recorded at once, with no visible slowdown;
  the originals replay exactly.
- **Native functions in the game:** a library of native functions is loaded at start and called
  straight from translated code, at no measurable cost; the recompiler's output uses this path.

## The recompiler today

- **Generated C** for the 933 busiest functions: 222,285 instructions, 99.4% of them in plain C,
  the rest one at a time in the interpreter.
- **In the game:** all 933 run recompiled on every thread (8 that game patches changed stay with
  the translator), at the translator's speed: 62.1 FPS against 61.9.
- **Correct:** recordings of 40 calls per function: 911 of 933 functions match every call; the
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
| **Total** | **162,959** | **~40 MiB** |

In 20 s of play in the Hunter's Dream, 933 functions ran on the main thread and the busiest 145
took half its time: no small set of functions dominates, so every function gets recompiled.

## Next

1. Generate every function of the game's and engine's code (162,959; 933 so far), and run the
   game recompiled with the translator as the fallback.
2. Recompile at install time from the player's own copy, in the launcher.
3. Speed: keep more in C, relax memory ordering where it is safe, measure the CPU time saved.

## Updating this page

Update the date, the milestone table, and the numbers: checks come from `tools/recomp/replay.sh`,
calls a second from the game's log.
