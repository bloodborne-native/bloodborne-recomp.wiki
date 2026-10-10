# Recompilation

The long-term goal of the project: the game's own code running as native arm64 code, compiled
ahead of time, and in the end the engine's graphics drawing with Metal directly instead of going
through PS4 command buffers, shadPS4 and MoltenVK.

**Progress:** [Recompilation status](Recompilation-status) · **Technical plan:**
[docs/RECOMPILATION.md](https://github.com/PabloVSouza/bloodborne_mac/blob/main/docs/RECOMPILATION.md) ·
**Code:** the [`decomp`](https://github.com/PabloVSouza/bloodborne_mac/tree/decomp) branch

## A recompiler, run on your own copy

The project builds a **recompiler**: a tool that runs on the player's Mac, reads *their own*
`eboot.bin` and writes the game's functions out as C, which is compiled into a native library the
game loads. The project publishes the recompiler, never the game's code. *Unleashed Recompiled*
(Sonic Unleashed) and N64Recomp work this way.

Why not publish a decompilation, as was done for Mario 64? Decompiled code is a translation of the
game's copyrighted code; publishing it publishes a derivative of Sony's code, and Sony acts
against Bloodborne projects. The Mario 64 decompilation has been tolerated by Nintendo, never
cleared by a court. A recompiler keeps everything this project publishes its own work.

| Public | Never published |
|---|---|
| The recompiler, its runtime, the translator | The game's code, decompiled or generated |
| Record and replay, profiling and analysis tools | Hand-written native versions of game functions |
| Annotations: function names, signatures, struct layouts | |

## How it works

1. **Find the functions.** The executable's unwind tables give every one of its 162,959 functions,
   with exact boundaries. Source paths in its messages tell which library each belongs to: the
   game, FromSoftware's engine (FD4, Dantelion2), or licensed middleware (Havok, FMOD, Scaleform,
   YEBIS, Lua).
2. **Record.** While the game runs, calls of chosen functions are recorded: the memory they read,
   the memory they write, and the calls they make.
3. **Generate.** The recompiler writes C for each function. Anything it cannot express yet runs in
   the interpreter, one instruction at a time, so its output is always complete.
4. **Check.** The generated code is replayed against the recordings and must produce the same
   results, writes and calls.
5. **Replace.** The game runs the generated functions instead of translating them, behind a
   switch; the translator remains the fallback.

Contributions that make the output better are recompiler improvements and annotations, both
publishable.
