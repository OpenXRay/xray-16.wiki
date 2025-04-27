### Differences from original X-Ray
| |X-Ray|OpenXRay|
|-|-|-|
|OS|Windows-only|Windows, Linux, macOS, *BSDs|
|Architecture|x86 (32-bit) only|x86, x64, ARM, ARM64, E2K (Elbrus 2000), PPC64LE|
|Graphics API|DX9, DX10, DX11|DX11 (and DX11 in DX10 mode), OpenGL|
|Input|Keyboard and mouse only|Keyboard, mouse, and almost finished gamepad support (see [#943](https://github.com/OpenXRay/xray-16/issues/943))|
|Performance|Ok for the original games, not that bad.<br>Not enough for mods requirements and community wishes|Many optimizations and refactorings to speed up the game|
|Multithreading|90-95% singlethreaded|Some parts of the code were optimized and parallelized resulting in higher FPS, but still highly singlethreaded, there's a ton of work to do|
|Modding|Nowadays, engine provides lesser functionality than modern modmakers need|New features for modmakers, some removed functionality was restored. We need to make a documentation, though. Help is appreciated :)|
|Engine Development|C++03<br> Visual Studio 2005, 2008<br> Slow compilation times|C++17<br> Visual Studio 2022<br> Fast compilation times (due to dedicated optimizations in code and due to much of improvements in Visual Studio, MSVC, MSBuild themselves)|
|SDK|Game editor is using VCL for interface and based on really old Borland C++ Builder 6 which makes it more difficult to introduce new features that modern game engines have.|Original SDK is being reimplemented using ImGui library which unleashes developer powers! <br>See [Game Editor](https://github.com/OpenXRay/xray-16/wiki/[EN]-Game-Editor).|
|Games|Three separate engine versions for three games in the series:<br>X-Ray 1.0 – S.T.A.L.K.E.R.: Shadow of Chernobyl<br>X-Ray 1.5 – S.T.A.L.K.E.R.: Clear Sky<br>X-Ray 1.6 – S.T.A.L.K.E.R.: Call of Pripyat|<!-- Ash nazg durbatulûk, ash nazg gimbatul, ash nazg thrakatulûk, agh burzum-ishi krimpatul. -->We aim to make one engine for all three games. Work is in progress...|