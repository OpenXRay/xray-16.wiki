Most recent changes are listed first.

BE AWARE! This is outdated changes list! If you can help with filling this page, please participate.

## New/changed features
* [`ca1b93b`](../commit/ca1b93bf06a763f29f57647eb7628c2ab9a1daca)
  ShoC style texture description reading
* [`2a91825`](../commit/2a91825eeb30b3cf8af6b91201a25bd4a90cd01e)
  HQ Geometry by Shoker
* [`8ed36ae`](../commit/8ed36ae2afe8b9113c9cf9ae1cd1057b149afb4f)
  Exported bit and FFI to script engine
* [`c8eae93`](../commit/c8eae93b2fe0b6303ad2e21d89cf744cddba56a4),
  [`7b87b2c`](../commit/7b87b2ca04b6ca5fa2754a53fae2babbe473112d)
  64-bit fixes
  * `XXX: insert more fixes here`
* [`85cf953`](../commit/85cf953969dd094e35ff8f5fa5f2c8730afc67bb)
  LuaJIT uses own allocator
* [`ece7b6f`](../commit/ece7b6f01809452af27d431f299358a2c62f1f21),
  [`892f9ff`](../commit/892f9ffcc33b61887e314340cecfb846b603eff0),
  [`7912112`](../commit/79121121c67a971f9e23b9859b9c4790fa1a25b5)
  `DEFINE_*` macros substitution
* [`fb907f2`](../commit/fb907f29ab0b54f5c085b47f16d4716bf0d87b18)
  `intrusive_ptr` refactoring
* [`b24059e`](../commit/b24059e14cda2a9424a043c03a431fa26ea4ae13)
  `crc32` refactored to be thread safe
* [`6e27c40`](../commit/6e27c40f490ab6b6bf8f506ce0f3e22957698b0c),
  [`563c5a4`](../commit/563c5a4fcf78e6a2ed8de89f2189aa3129bafb33),
  [`c64e28c`](../commit/c64e28cba732394f0c25214d475fe8090f0fe238),
  [`2409db7`](../commit/2409db7814784c77855b2c8fd46112a542bfab08),
  [`581908b`](../commit/581908b9e5386c01961e44572fc14376b4db32af),
  [`8dc6fdb`](../commit/8dc6fdb864292fed0bf68646d4e23c86a022101c),
  [`18066a6`](../commit/18066a6169cdcc8c0779f5080965fbdcf85dc8b0),
  [`7f68ed6`](../commit/7f68ed697639b9815d2d51ebda3834c538751354),
  [`f27c0fb`](../commit/f27c0fbc4d0a8803fe010274af83d6917370ee75),
  [`8ffff01`](../commit/8ffff0104eec5ace8523a73b0fe53db8305e8e00),
  [`7a92351`](../commit/7a92351a3594a4594115a1d13bcc0f5367650bc1),
  [`0f22237`](../commit/0f2223750b7a117489367c4de23454fad5a48030),
  [`6a0d250`](../commit/6a0d2509b5b464aff2e2fd113ce76e8af85750a8),
  [`f5d67ba`](../commit/f5d67ba805483797d43323212e7e551d87199f3d),
  [`b466f3c`](../commit/b466f3c236618dc3d4f4e2db170ca939cc4fa9e2),
  [`f6e3fd5`](../commit/f6e3fd5ee8bd3181aab60be4aa2b250cdd71aff1),
  [`7f6d671`](../commit/7f6d671db0e45790216268db791459fae2ef3b58),
  [`0c055a7`](../commit/0c055a72238118704c94633f405bc1d84dc8643b),
  [`56d8280`](../commit/56d82807a03315e551014b1928163a5d37d14d1b),
  [`2fc32b2`](../commit/2fc32b2c59bc5f683e03b61a423f1d89667973b1),
  [`bd31055`](../commit/bd3105504c3fe05dad2659e56e05f262bf637875),
  [`7e21269`](../commit/7e212695003a872948dc942c65ea7e89d9799670),
  [`33fdef2`](../commit/33fdef2e6e9092bfe49b8e577271d4f9da066b09),
  [`7d29e2f`](../commit/7d29e2fdd2438f0165feda1e951257d1342e8056),
  [`9998198`](../commit/9998198867ca68927a990a2202146a29c6da89cf),
  [`8943eae`](../commit/8943eae03b61d8f1bddbd83ffe10d6334beebf4b),
  [`6f24305`](../commit/6f2430521181a48d58e6197b5511cf4918535b1f),
  [`82bfa36`](../commit/82bfa3678a794fdd2db26450fca961ec6cd02f60),
  [`c31426e`](../commit/c31426e103c0f371eafb778e8d6ca35f7d259944),
  [`5a3b1e4`](../commit/5a3b1e4f83a186c904989d22072494d1a3241312),
  [`da3e330`](../commit/da3e330a56b3c82b7980696a77a09d590002df1d)

  Compile-time refactoring and other improvements by [@tamlin-mike](https://github.com/tamlin-mike/)
* [`c289fee`](../commit/c289feeae57633d0c7d2ef1015ec86eed7db8c36)
  Obtaining CPU information was rewritten to C++ instead of ASM
* [`7de32ef`](../commit/7de32ef326f64d8efa08dc559d65d6edec34e530)
  Added support for screenshot feature in DX9 window mode
* [`28261db`](../commit/28261dbfc7ec634d158e121d9418de3ff19d9334),
  [`0e56552`](../commit/0e5655297675651a9274fa26d43ce7f3ad4bfd2b)
  Desktop cursor is confined by game window client space when game cursor is hidden
* [`8fa8982`](../commit/8fa8982)
  New script bindings dumper (run game with `-dump_bindings` parameter to execute dumper)
  * `XXX: add link to feature description`
* [`2acea69`](../commit/2acea69)
  Deleted `lua_help` console command (along with the related script engine function)
* [`b94f18c`](../commit/b94f18c) `*`
  Luabind updated to v0.9.1 ([OpenXRay/luabind-deboostified](https://github.com/OpenXRay/luabind-deboostified))
* [`84f3b8a`](../commit/84f3b8a)
  Engine doesn't convert command line to lowercase
* [`fe7bc5f`](../commit/fe7bc5f)
  Engine doesn't unload render dynamic libraries (to prevent RTTI invalidation)
* [`5c4770b`](../commit/5c4770bbf09b80e742403c16fb9d8374be8ba9ef) `*`
  LuaJIT updated to v2.0.5 ([OpenXRay/LuaJIT](https://github.com/OpenXRay/LuaJIT))
* [`24130eb`](../commit/24130eb)
  Removed virtual memory size check
* [`ab829e1`](../commit/ab829e1)
  Deleted parental control check
* [`7dce40d`](../commit/7dce40d)
  Sleep dialog can be closed with ESC
* [`a175012`](../commit/a175012)
  Engine doesn't scan directories with `.xrignore` file
* [`9097307`](../commit/9097307)
  Optimized directory traversal
* [`3964dce`](../commit/3964dce)
  Switched to GSC GameSpy server (`gamegsc.com`)
* [`ac222fe`](../commit/ac222fe06406bf84757743e8bc0177cb504c00fe)
  When running the game in windowed mode, game window appears at the center of screen by default
* [`12cebe5`](../commit/12cebe51eb286a2e934df9c527a5ec70de9890eb)
  When running the game in windowed mode, in-game cursor position matches desktop cursor position

## Fixed bugs
* [`d243af2`](../commit/d243af2234dda3d6f63083be998b981cdd68632f),
  [`42ac33e`](../commit/42ac33e1a6d283ac5c12d07e0b6a48c8ffc0c408)
  Fixed quick changing of target slot restarts animation of hiding
* [`8fb4797`](../commit/8fb4797aacce2bfc102b1df9d56b9ae5d9d8b344)
  Fixed incorrect zoom after attaching 'custom' scope to the weapon
* [`f2d6cb8`](../commit/f2d6cb88beb6cef1557d35228a00a7ba82b788f1)
  Corrected zooming in/out command handler
* [`b4c412f0`](../commit/b4c412f0f2fe9b5af5d0b66ad9b3b006d276241b)
  Fixed incorrect ammotype changing
* [`6cebfa2`](../commit/6cebfa2934933739a5f0c7a315b67a457199011e)
  Removed flickering after game item usage
* [`5e59f8f`](../commit/5e59f8f09754b793f4fe7a28d3cab24c7edd6523)
  Fixed disappearing grenade
* [`e9c867f`](../commit/e9c867f48893d6052c0d1f51c367fd7e741b7492)
  Fixed Lookout feature starts working incorrectly if user tries to activate both lookouts simultaneously
* [`705040f`](../commit/705040f379317f54bc72b1fb1f683afc5311a13f)
  Fixed detector holds active state after it was dropped
* [`705040f`](../commit/705040f379317f54bc72b1fb1f683afc5311a13f),
  [`940bdb2`](../commit/940bdb2b8c45aa606ed6dcb749b9a4f7cdb23af1)
  Fixed incorrect weapon weight calculation
* [`449c91a`](../commit/449c91a65ebcf5555f81fcfafc7a4c4b26206316)
  Fixed inversion of cartridges' order when switching to grenade mode
* [`2a91825`](../commit/33f0521550558e8b7784c4d359635974572f709a)
  Crows fixes by Sin!
* [`f97093b`](../commit/f97093b31bc069d7f7c6927a2c7feb99bb4ff6ba)
  Fix incorrect npc's memory loading.
* [`3ba633f`](../commit/3ba633fcff67162e154c4f32f62792635b9e7c74),
  [`e270edf`](../commit/e270edfd21fdbb201dc43904495a29b4e0236f3f)
  Fix camera glitch when reloading or strafing
* [`b47a3e9`](../commit/b47a3e98d76005724ff8c9bf96191175b2efcab4)
  Fix by SkyLoader: reload effector works not every time
* [`0c34678`](../commit/0c346781a864809407ceacec3e7d22f7e7135aa2)
  HangingLamp fix by SkyLoader
* [`c5cbc9e`](../commit/c5cbc9e18f3c6df87303657923329f97ddfa60c5)
  CDestroyablePhysicsObject: Fix incorrect type passed to GameObject::eDeath callback
* [`2b2a60b`](../commit/2b2a60b0010b1fbc5c4bd98e0d0c283813d3daed),
  [`9d13453`](../commit/9d13453c879cb852709c7d340fe31a4ccacf826d)
  Memory leak in render resource managers
* [`169b901`](../commit/169b901e493a2c1af4c80a5de8ef3cf7cd7ad66a)
  'Ding' sounds caused by Alt+key combinations in window mode
* [`e8f39ef`](../commit/e8f39efeb2936b562de1c02246969362e31e3e01)
  Blurred text on R4
* [`34ad8a8`](../commit/34ad8a8)
  Crash due to null pointer dereference when running `g_kill` command in disconnected state
* [`3373816`](../commit/3373816)
  Crash due to R_ASSERT failure when trying to stop inactive script profile timer
* [`4dc7572`](../commit/4dc7572)
  Incorrect name of exported script function
* [`90a9f54`](../commit/90a9f54)
  Incorrect bullet manager time factor rounding (caused crash when using small time factor)
* [`f0109a3`](../commit/f0109a3)
  Recursive crash in `xrDebug::backend`
* [`e699503`](../commit/e699503)
  `xrIDirect3DDevice9::GetSoftwareVertexProcessing` returns `HRESULT` instead of `BOOL`
* [`fdc90c6`](../commit/fdc90c6)
  Self assignment of `pCaps->VertexTextureFilterCaps`
* [`5ee7d8b`](../commit/5ee7d8b)
  Crash due to R_ASSERT failure in `CUILines::GetColorFromText` (had been used to crash multiplayer clients)
* [`9097307`](../commit/9097307)
  Crash due to a stack overflow when indexing large directory trees
* [`1ef11cf`](../commit/1ef11cf)
  Crash due to a buffer overflow when command line length exceeds 511
* [`99de510`](../commit/99de510)
  Potential buffer overflow in `xrGameSpyServer::OnMessage`
* [`ed73dea`](../commit/ed73dea)
  Comparing values of different enum types in `dxUIRender::StartPrimitive`
* [`6747a19`](../commit/6747a19)
  VertexCache default constructor doesn't initialize object
* [`fea2c63`](../commit/fea2c63)
  Potential buffer over-read in `CPHShell::ResetCallbacksRecursive`
* [`08a7396`](../commit/08a7396)
  Incorrect argument order in call to `xrSASH::OnConsoleInvalidSyntax`
* [`43536dc`](../commit/43536dc),
  [`a5525d2`](../commit/a5525d2),
  [`c611d5f`](../commit/c611d5f),
  [`2055b8d`](../commit/2055b8d),
  [`976b434`](../commit/976b434),
  [`7dc1f10`](../commit/7dc1f10),
  [`d00065b`](../commit/d00065b)
  Potential stack overflow
* [`0f8835f`](../commit/0f8835f)
  Incorrect `SBoneShape` validation
* [`ebcc62b`](../commit/ebcc62bff9d33fba29f655533f2ffd2c3bbe2036),
  [`2aa3eb1`](../commit/2aa3eb1418fbbb1de4b2b83b093380cfee6a767c)
  Incorrect format string
* [`e8d6c17`](../commit/e8d6c17),
  [`3a788d0`](../commit/3a788d060033f84e09aca05f3729869d07b9f4a4),
  [`878cec4`](../commit/878cec44dabbec055ef42c27a1e2a1b463758762)
  Missing format string argument cast
* [`8b67bb5`](../commit/8b67bb51a14dfa8b6fb05f048c8778e4b3b78bd1)
  Missing check in cylinder validation function
* [`7d053dc`](../commit/7d053dc96ce2831bbd8a7d82a070b1b420b35571)
  Potential stack frame corruption in `CConsole::ExecuteCommand`
* [`631fadd`](../commit/631fadd34191bd16354419c994c016b0d01dc276)
  Inactual `CUIGameCustom` statics could potentially remain unremoved
* [`e1f1afe`](../commit/e1f1afe12cd9d59edda1ee3efb9fe97a6e962ac8)
  Incorrect weather button order in MP voting dialog
* [`2d152f8`](../commit/2d152f8)
  Incorrect depth stencil initialization in `dx10StateUtils::ValidateState`

## Module structure changes
* [`e1fa93f`](../commit/94acc9ac7eb3bdde02345ea1c5982b198c28ee09)
  UI core moved to `xrUICore` dynamic library
* [`0dbc011`](../commit/0dbc0111b75ac45b19545129ac863aa4bfd5aeca),
  [`8bed91b`](../commit/8bed91b65860ca62f148ba1b7fc4ddc31712bef6),
  [`ed8eac4`](../commit/ed8eac410a186d0dcb647ad162bc9ea6732c2136),
  [`3700132`](../commit/3700132231102e5090338484c01ca513eb0a1d3e),
  [`f4f542b`](../commit/f4f542bc5fdc3ff702cd24a88012a66680db2b1f),
  [`e3b1bf5`](../commit/e3b1bf5b576309b22611e638847300b3b2a7854b)
  `TinyXML` replaced by `pugixml`
* [`7f8af89`](../commit/7f8af89f0c532271007ea332a5dd1a54b8379f7e)
  `crypto` replaced with `Crypto++`
* [`3f12bb1`](../commit/3f12bb177b611d50b7530e06ee4c3749a5c0a038)
  `xrXMLParser` merged into `xrCore`
* [`e1fa93f`](../commit/e1fa93f)
  AI navigation core moved to `xrAICore` dynamic library
* [`7b18fa2`](../commit/7b18fa2)
  New module `xrRenderGL` for OpenGL renderer
* [`cb4b496`](../commit/cb4b496),
  [`c6f1ada`](../commit/c6f1ada),
  [`6e9d982`](../commit/6e9d982)
  OpenSSL is linked as external dynamic library, `crypto` merged into `xrCore`
* [`7ae37de`](../commit/7ae37de),
  [`c83bc23`](../commit/c83bc23)
  Script engine code moved to `xrScriptEngine` dynamic library
* [`a4a74e1`](../commit/a4a74e1)
  Plugins use `xrCore` instead of deleted `xrCoreStatic`
* [`cdd6c53`](../commit/cdd6c53)
  `xrCPU_Pipe` merged into `xrCore`
* [`32a7801`](../commit/32a7801)
  Common level compiler UI moved to `xrLCUtil` dynamic library
