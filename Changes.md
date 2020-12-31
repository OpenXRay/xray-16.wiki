Most recent changes are listed first.

BE AWARE! This is outdated changes list! If you can help with filling this page, please participate.

## New/changed features
* [`ca1b93b`](https://github.com/OpenXRay/xray-16/commit/ca1b93bf06a763f29f57647eb7628c2ab9a1daca)
  ShoC style texture description reading
* [`2a91825`](https://github.com/OpenXRay/xray-16/commit/2a91825eeb30b3cf8af6b91201a25bd4a90cd01e)
  HQ Geometry by Shoker
* [`8ed36ae`](https://github.com/OpenXRay/xray-16/commit/8ed36ae2afe8b9113c9cf9ae1cd1057b149afb4f)
  Exported bit and FFI to script engine
* [`8fa8982`](https://github.com/OpenXRay/xray-16/commit/8fa89822600fcec8a9e816c73e8e24a82cdfb12c)
  New script bindings dumper (run game with `-dump_bindings` parameter to execute dumper)
  * `XXX: add link to feature description`
* [`2acea69`](https://github.com/OpenXRay/xray-16/commit/2acea69bda1bdd91491733ce9b60c5d89d39304a)
  Deleted `lua_help` console command (along with the related script engine function)
* [`b94f18c`](https://github.com/OpenXRay/xray-16/commit/b94f18caf6d065a91b11570c61044dce7dc678b7) `*`
  Luabind updated to v0.9.1 ([OpenXRay/luabind-deboostified](https://github.com/OpenXRay/luabind-deboostified))
* [`84f3b8a`](https://github.com/OpenXRay/xray-16/commit/84f3b8a81a09090891270179b39a8e178f29d495)
  Engine doesn't convert command line to lowercase
* [`5c4770b`](https://github.com/OpenXRay/xray-16/commit/5c4770bbf09b80e742403c16fb9d8374be8ba9ef) `*`
  LuaJIT updated to v2.1.0-beta3 ([OpenXRay/LuaJIT](https://github.com/OpenXRay/LuaJIT))
* [`24130eb`](https://github.com/OpenXRay/xray-16/commit/24130eb470eb075766f562db738fa01db676f555)
  Removed virtual memory size check
* [`ab829e1`](https://github.com/OpenXRay/xray-16/commit/ab829e12e645a4e0c2a5e72d6e07a6cdcb9b0174)
  Deleted parental control check

## Technical changes
Some technical changes that may be interesting.
* [`c8eae93`](https://github.com/OpenXRay/xray-16/commit/c8eae93b2fe0b6303ad2e21d89cf744cddba56a4),
  [`7b87b2c`](https://github.com/OpenXRay/xray-16/commit/7b87b2ca04b6ca5fa2754a53fae2babbe473112d)
  64-bit fixes
  * `XXX: insert more fixes here`
* [`c289fee`](https://github.com/OpenXRay/xray-16/commit/c289feeae57633d0c7d2ef1015ec86eed7db8c36)
  Obtaining CPU information was rewritten to C++ instead of ASM
* [`7de32ef`](https://github.com/OpenXRay/xray-16/commit/7de32ef326f64d8efa08dc559d65d6edec34e530)
  Added support for screenshot feature in DX9 window mode
* [`28261db`](https://github.com/OpenXRay/xray-16/commit/28261dbfc7ec634d158e121d9418de3ff19d9334),
  [`0e56552`](https://github.com/OpenXRay/xray-16/commit/0e5655297675651a9274fa26d43ce7f3ad4bfd2b)
  Desktop cursor is confined by game window client space when game cursor is hidden
* [`a175012`](https://github.com/OpenXRay/xray-16/commit/a175012462bb66fae471ffbf9cd62703e2017495)
  Engine doesn't scan directories with `.xrignore` file
* [`3964dce`](https://github.com/OpenXRay/xray-16/commit/3964dcec4e98ca13a834100fb36a764d389af6f1)
  Switched to GSC GameSpy server (`gamegsc.com`)
* [`ac222fe`](https://github.com/OpenXRay/xray-16/commit/ac222fe06406bf84757743e8bc0177cb504c00fe)
  When running the game in windowed mode, game window appears at the center of screen by default
* [`12cebe5`](https://github.com/OpenXRay/xray-16/commit/12cebe51eb286a2e934df9c527a5ec70de9890eb)
  When running the game in windowed mode, in-game cursor position matches desktop cursor position

## Fixed original engine bugs
Bugs, that were affecting the gameplay.
* [`d243af2`](https://github.com/OpenXRay/xray-16/commit/d243af2234dda3d6f63083be998b981cdd68632f),
  [`42ac33e`](https://github.com/OpenXRay/xray-16/commit/42ac33e1a6d283ac5c12d07e0b6a48c8ffc0c408)
  Fixed quick changing of target slot restarts animation of hiding
* [`8fb4797`](https://github.com/OpenXRay/xray-16/commit/8fb4797aacce2bfc102b1df9d56b9ae5d9d8b344)
  Fixed incorrect zoom after attaching 'custom' scope to the weapon
* [`f2d6cb8`](https://github.com/OpenXRay/xray-16/commit/f2d6cb88beb6cef1557d35228a00a7ba82b788f1)
  Corrected zooming in/out command handler
* [`b4c412f0`](https://github.com/OpenXRay/xray-16/commit/b4c412f0f2fe9b5af5d0b66ad9b3b006d276241b)
  Fixed incorrect ammotype changing
* [`6cebfa2`](https://github.com/OpenXRay/xray-16/commit/6cebfa2934933739a5f0c7a315b67a457199011e)
  Removed flickering after game item usage
* [`5e59f8f`](https://github.com/OpenXRay/xray-16/commit/5e59f8f09754b793f4fe7a28d3cab24c7edd6523)
  Fixed disappearing grenade
* [`e9c867f`](https://github.com/OpenXRay/xray-16/commit/e9c867f48893d6052c0d1f51c367fd7e741b7492)
  Fixed Lookout feature starts working incorrectly if user tries to activate both lookouts simultaneously
* [`705040f`](https://github.com/OpenXRay/xray-16/commit/705040f379317f54bc72b1fb1f683afc5311a13f)
  Fixed detector holds active state after it was dropped
* [`705040f`](https://github.com/OpenXRay/xray-16/commit/705040f379317f54bc72b1fb1f683afc5311a13f),
  [`940bdb2`](https://github.com/OpenXRay/xray-16/commit/940bdb2b8c45aa606ed6dcb749b9a4f7cdb23af1)
  Fixed incorrect weapon weight calculation
* [`449c91a`](https://github.com/OpenXRay/xray-16/commit/449c91a65ebcf5555f81fcfafc7a4c4b26206316)
  Fixed inversion of cartridges' order when switching to grenade mode
* [`2a91825`](https://github.com/OpenXRay/xray-16/commit/33f0521550558e8b7784c4d359635974572f709a)
  Crows fixes by Sin!
* [`f97093b`](https://github.com/OpenXRay/xray-16/commit/f97093b31bc069d7f7c6927a2c7feb99bb4ff6ba)
  Fix incorrect npc's memory loading.
* [`3ba633f`](https://github.com/OpenXRay/xray-16/commit/3ba633fcff67162e154c4f32f62792635b9e7c74),
  [`e270edf`](https://github.com/OpenXRay/xray-16/commit/e270edfd21fdbb201dc43904495a29b4e0236f3f)
  Fix camera glitch when reloading or strafing
* [`b47a3e9`](https://github.com/OpenXRay/xray-16/commit/b47a3e98d76005724ff8c9bf96191175b2efcab4)
  Fix by SkyLoader: reload effector works not every time
* [`0c34678`](https://github.com/OpenXRay/xray-16/commit/0c346781a864809407ceacec3e7d22f7e7135aa2)
  HangingLamp fix by SkyLoader
* [`c5cbc9e`](https://github.com/OpenXRay/xray-16/commit/c5cbc9e18f3c6df87303657923329f97ddfa60c5)
  CDestroyablePhysicsObject: Fix incorrect type passed to GameObject::eDeath callback
* [`2b2a60b`](https://github.com/OpenXRay/xray-16/commit/2b2a60b0010b1fbc5c4bd98e0d0c283813d3daed),
  [`9d13453`](https://github.com/OpenXRay/xray-16/commit/9d13453c879cb852709c7d340fe31a4ccacf826d)
  Memory leak in render resource managers
* [`169b901`](https://github.com/OpenXRay/xray-16/commit/169b901e493a2c1af4c80a5de8ef3cf7cd7ad66a)
  'Ding' sounds caused by Alt+key combinations in window mode
* [`e8f39ef`](https://github.com/OpenXRay/xray-16/commit/e8f39efeb2936b562de1c02246969362e31e3e01)
  Blurred text on R4
* [`34ad8a8`](https://github.com/OpenXRay/xray-16/commit/34ad8a8be76fb110523cef17a123f91debb42088)
  Crash due to null pointer dereference when running `g_kill` command in disconnected state
* [`3373816`](https://github.com/OpenXRay/xray-16/commit/33738168187f27525f2185bd613e957587bfa9cf)
  Crash due to R_ASSERT failure when trying to stop inactive script profile timer
* [`4dc7572`](https://github.com/OpenXRay/xray-16/commit/4dc757295a26b7b3f373b616aa55f8655515d6aa)
  Incorrect name of exported script function
* [`90a9f54`](https://github.com/OpenXRay/xray-16/commit/90a9f544edfcc8ae7dd0a1e8afc102532385dba7)
  Incorrect bullet manager time factor rounding (caused crash when using small time factor)
* [`f0109a3`](https://github.com/OpenXRay/xray-16/commit/f0109a39b1a51a2e9ee49d7f25fbce4dd35370e5)
  Recursive crash in `xrDebug::backend`
* [`5ee7d8b`](https://github.com/OpenXRay/xray-16/commit/5ee7d8bea7538001b65e3e912d2d2583f179d210)
  Crash due to R_ASSERT failure in `CUILines::GetColorFromText` (had been used to crash multiplayer clients)
* [`9097307`](https://github.com/OpenXRay/xray-16/commit/9097307fed4c78066c3ce62a7ffe4e2060383682)
  Crash due to a stack overflow when indexing large directory trees
* [`1ef11cf`](https://github.com/OpenXRay/xray-16/commit/1ef11cfaf60f469231e2c786c949fc43c0881ae2)
  Crash due to a buffer overflow when command line length exceeds 511
* [`99de510`](https://github.com/OpenXRay/xray-16/commit/99de510152c3414de42b3fa07b316835e9095d25)
  Potential buffer overflow in `xrGameSpyServer::OnMessage`
* [`ed73dea`](https://github.com/OpenXRay/xray-16/commit/ed73deaea4fbe39842bddca3c4f18461776305ff)
  Comparing values of different enum types in `dxUIRender::StartPrimitive`
* [`6747a19`](https://github.com/OpenXRay/xray-16/commit/6747a1971ac622ba095908a6c164c1dd41786551)
  VertexCache default constructor doesn't initialize object
* [`fea2c63`](https://github.com/OpenXRay/xray-16/commit/fea2c63213abc2eca8f1f77a8fe9074391824061)
  Potential buffer over-read in `CPHShell::ResetCallbacksRecursive`
* [`e1f1afe`](https://github.com/OpenXRay/xray-16/commit/e1f1afe12cd9d59edda1ee3efb9fe97a6e962ac8)
  Incorrect weather button order in MP voting dialog

## Fixed original engine technical bugs
These bugs could lead to crashes, memory leaks or some other pure technical issues.
* [`08a7396`](https://github.com/OpenXRay/xray-16/commit/08a73960b8c77f011b643b074d7bef4cc1b3ae45 )
  Incorrect argument order in call to `xrSASH::OnConsoleInvalidSyntax`
* [`43536dc`](https://github.com/OpenXRay/xray-16/commit/43536dce6d536855caf133d8b73043edaa373443),
  [`a5525d2`](https://github.com/OpenXRay/xray-16/commit/a5525d26063703cab7b12c0c7723e8c7456bf084),
  [`c611d5f`](https://github.com/OpenXRay/xray-16/commit/c611d5f872113615cdb3d80bbc11374b70670f0d),
  [`2055b8d`](https://github.com/OpenXRay/xray-16/commit/2055b8dfe201eeb1a5ef2bd7a56c4b85368465c3),
  [`976b434`](https://github.com/OpenXRay/xray-16/commit/976b434850bc0723d1887a845aa6a12020d9a99e),
  [`7dc1f10`](https://github.com/OpenXRay/xray-16/commit/7dc1f1053f27bf7b93b8f2105b7b4f10356a05b6),
  [`d00065b`](https://github.com/OpenXRay/xray-16/commit/d00065bdfa28b4ff27c40c9e348e898e0e24f750)
  Potential stack overflow
* [`0f8835f`](https://github.com/OpenXRay/xray-16/commit/0f8835fc28bc2ab42a56ff6473b86626baa5a935)
  Incorrect `SBoneShape` validation
* [`ebcc62b`](https://github.com/OpenXRay/xray-16/commit/ebcc62bff9d33fba29f655533f2ffd2c3bbe2036),
  [`2aa3eb1`](https://github.com/OpenXRay/xray-16/commit/2aa3eb1418fbbb1de4b2b83b093380cfee6a767c)
  Incorrect format string
* [`e8d6c17`](https://github.com/OpenXRay/xray-16/commit/e8d6c17238f07acb87afd7086029731f10b3278f),
  [`3a788d0`](https://github.com/OpenXRay/xray-16/commit/3a788d060033f84e09aca05f3729869d07b9f4a4),
  [`878cec4`](https://github.com/OpenXRay/xray-16/commit/878cec44dabbec055ef42c27a1e2a1b463758762)
  Missing format string argument cast
* [`8b67bb5`](https://github.com/OpenXRay/xray-16/commit/8b67bb51a14dfa8b6fb05f048c8778e4b3b78bd1)
  Missing check in cylinder validation function
* [`7d053dc`](https://github.com/OpenXRay/xray-16/commit/7d053dc96ce2831bbd8a7d82a070b1b420b35571)
  Potential stack frame corruption in `CConsole::ExecuteCommand`
* [`631fadd`](https://github.com/OpenXRay/xray-16/commit/631fadd34191bd16354419c994c016b0d01dc276)
  Inactual `CUIGameCustom` statics could potentially remain unremoved
* [`2d152f8`](https://github.com/OpenXRay/xray-16/commit/2d152f8f2954af7bc78a4544bd641437e1cb8ec9)
  Incorrect depth stencil initialization in `dx10StateUtils::ValidateState`

## Module structure changes
* [`e1fa93f`](https://github.com/OpenXRay/xray-16/commit/94acc9ac7eb3bdde02345ea1c5982b198c28ee09)
  UI core moved to `xrUICore` dynamic library
* [`7f8af89`](https://github.com/OpenXRay/xray-16/commit/7f8af89f0c532271007ea332a5dd1a54b8379f7e)
  `crypto` replaced with `Crypto++`
* [`3f12bb1`](https://github.com/OpenXRay/xray-16/commit/3f12bb177b611d50b7530e06ee4c3749a5c0a038)
  `xrXMLParser` merged into `xrCore`
* [`e1fa93f`](https://github.com/OpenXRay/xray-16/commit/e1fa93f3feaca8fd1ee952bf58b0474b07c39d45)
  AI navigation core moved to `xrAICore` dynamic library
* [`7b18fa2`](https://github.com/OpenXRay/xray-16/commit/7b18fa2035b1bd76bce52309b8b1c0de151fa52d)
  New module `xrRenderGL` for OpenGL renderer
* [`cb4b496`](https://github.com/OpenXRay/xray-16/commit/cb4b4965dc1e492433925ffed1f9c57a1c9a052f),
  [`c6f1ada`](https://github.com/OpenXRay/xray-16/commit/c6f1adaa2aa15ca6030c440fd680876f8d9c3f18),
  [`6e9d982`](https://github.com/OpenXRay/xray-16/commit/6e9d98218f599257f7d9beee60f76b4cb02d1e98 )
  OpenSSL is linked as external dynamic library, `crypto` merged into `xrCore`
* [`7ae37de`](https://github.com/OpenXRay/xray-16/commit/7ae37de4a3e8875fe960b4fdf0e8c30d026d55a6),
  [`c83bc23`](https://github.com/OpenXRay/xray-16/commit/c83bc2382b7ad35c9426e81d029dd98b36527627)
  Script engine code moved to `xrScriptEngine` dynamic library
* [`a4a74e1`](https://github.com/OpenXRay/xray-16/commit/a4a74e185cf4ce3dbb4a8537dd22abd14f61238c )
  Plugins use `xrCore` instead of deleted `xrCoreStatic`
* [`cdd6c53`](https://github.com/OpenXRay/xray-16/commit/cdd6c53d7530b48f9222415409c9f0c352267de4)
  `xrCPU_Pipe` merged into `xrCore`
* [`32a7801`](https://github.com/OpenXRay/xray-16/commit/32a7801c4a7662c12af0a0ae403dfbd6199265cc)
  Common level compiler UI moved to `xrLCUtil` dynamic library
