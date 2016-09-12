Most recent changes are listed first.

## New/changed features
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
* [`c216ba2`](../commit/c216ba2) `*`
  LuaJIT updated to v2.0.4 ([OpenXRay/LuaJIT](https://github.com/OpenXRay/LuaJIT))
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
* [`c5cbc9e`](../commit/c5cbc9e18f3c6df87303657923329f97ddfa60c5) CDestroyablePhysicsObject: Fix incorrect type passed to GameObject::eDeath callback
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
