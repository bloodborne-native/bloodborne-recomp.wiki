# Recompilation status

*Last updated: 2026-10-10.* What the [recompilation](Recompilation) has done so far, and what is
next.

## Milestones

| | Goal | Status |
|---|---|---|
| M0 | Function table, library labels, CPU profile, Ghidra, record and replay | ✅ Done |
| M1 | Hand-written pilot: native functions in the game, checked by replay | ✅ Done (3 functions); stopped for the recompiler |
| R1 | Recompiler prototype: generated C for the recorded functions, checked by replay | 🟡 In progress |
| R2 | Coverage: every function generated; the game runs recompiled, the translator as fallback | ⬜ |
| R3 | Speed: integer, flags and vector instructions in C; memory ordering relaxed where safe | ⬜ |
| R4 | Annotations: names, signatures and structs make the generated C readable | ⬜ |
| R5 | The engine's graphics on Metal, at the libGnm boundary | ⬜ |

## Done so far

- **Function table:** 162,959 functions from the unwind tables, with their calls and strings.
- **Library labels:** a first pass over the whole image (below).
- **Profiles:** CPU time per function from the running game.
- **Record and replay:** calls of up to 16 functions recorded at once, with no visible slowdown;
  the originals replay exactly.
- **Native functions in the game:** a library of native functions is loaded at start
  (`BB_NATIVE_LIB`) and called straight from translated code, at no measurable cost. The
  recompiler's output uses the same path.
- **Hand-written pilot (private):** three functions (a bit field, a box-against-frustum test, a
  mutex release) match all 150 of their recorded calls and run in the game, about 250,000 calls a
  second. They stay private, as references for the generated code.

## Recorded functions

24 functions have recordings, 50 to 63 calls each. 22 replay exactly on every call. The job loop
(`0x21b8710`) waits on other threads, which a recording of one thread cannot reproduce. One
(`0x1d37400`) replays on 8 of 60 calls and is being looked into.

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
took half its time: no small set of functions dominates, so every function gets generated rather
than a few written by hand.

## Next

1. The recompiler prototype (`bbrecomp`): C for the recorded functions, checked by replay,
   measured against the translator and the hand-written versions.
2. Integer instructions and flags in C, then vector instructions.
3. Every function generated, and the game running recompiled.

## Updating this page

Update the date, the milestone table, and the numbers: checks come from `tools/recomp/replay.sh`,
calls a second from the game's log.
