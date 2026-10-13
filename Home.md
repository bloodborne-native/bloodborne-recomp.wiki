# bloodborne-recomp

A static recompiler for Bloodborne (PS4): it reads **your own** copy of the game's executable and
writes its functions out as C, compiled into a native library the game loads. Only the tool is
published, never the game's code. It also holds bbcpu, the x86-64 interpreter and arm64 translator
the recompiled code stands on.

- [Recompilation](Recompilation): what it is and how it works.
- [Recompilation status](Recompilation-status): milestones and progress.
- [Native arm64](Native-arm64): bbcpu, the translator.

Code and technical plan: [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp) ·
the game side: [bloodborne-runtime](https://github.com/bloodborne-native/bloodborne-runtime) · the macOS
app: [bloodborne-mac](https://github.com/bloodborne-native/bloodborne-mac), which bundles the
independent [bloodborne-launcher](https://github.com/bloodborne-native/bloodborne-launcher).
