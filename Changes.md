Most recent changes are listed first.

<!-- XXX nitrocaster: List all changes compared to vanilla engine -->

## New/changed features
* [a175012](../../commit/a175012)
  Engine doesn't scan directories with `.xrignore` file
* [9097307](../../commit/9097307)
  Optimized directory traversal
* [3964dce](../../commit/3964dce)
  Switched to GSC GameSpy server (`gamegsc.com`)
* [ac222fe](../../commit/ac222fe06406bf84757743e8bc0177cb504c00fe)
  When running the game in windowed mode, game window appears at the center of screen by default
* [12cebe5](../../commit/12cebe51eb286a2e934df9c527a5ec70de9890eb)
  When running the game in windowed mode, in-game cursor position matches desktop cursor position

## Fixed bugs
* [9097307](../../commit/9097307)
  Crash due to a stack overflow when indexing large directory trees
* [1ef11cf](../../commit/1ef11cf)
  Crash due to a buffer overflow when command line length exceeds 511
* [99de510](../../commit/99de510)
  Potential buffer overflow in `xrGameSpyServer::OnMessage`
* [ed73dea](../../commit/ed73dea)
  Comparing values of different enum types in `dxUIRender::StartPrimitive`
* [6747a19](../../commit/6747a19)
  VertexCache default constructor doesn't initialize object
* [fea2c63](../../commit/fea2c63)
  Potential buffer over-read in `CPHShell::ResetCallbacksRecursive`
* [08a7396](../../commit/08a7396)
  Incorrect argument order in call to `xrSASH::OnConsoleInvalidSyntax`
* [43536dc](../../commit/43536dc),
  [a5525d2](../../commit/a5525d2),
  [c611d5f](../../commit/c611d5f),
  [2055b8d](../../commit/2055b8d),
  [976b434](../../commit/976b434),
  [7dc1f10](../../commit/7dc1f10),
  [d00065b](../../commit/d00065b)
  Potential stack overflow
* [0f8835f](../../commit/0f8835f)
  Incorrect `SBoneShape` validation
* [ebcc62b](../../commit/ebcc62bff9d33fba29f655533f2ffd2c3bbe2036),
  [2aa3eb1](../../commit/2aa3eb1418fbbb1de4b2b83b093380cfee6a767c)
  Incorrect format string
* [e8d6c17](../../commit/e8d6c17),
  [3a788d0](../../commit/3a788d060033f84e09aca05f3729869d07b9f4a4),
  [878cec4](../../commit/878cec44dabbec055ef42c27a1e2a1b463758762)
  Missing format string argument cast
* [8b67bb5](../../commit/8b67bb51a14dfa8b6fb05f048c8778e4b3b78bd1)
  Missing check in cylinder validation function
* [7d053dc](../../commit/7d053dc96ce2831bbd8a7d82a070b1b420b35571)
  Potential stack frame corruption in `CConsole::ExecuteCommand`
* [631fadd](../../commit/631fadd34191bd16354419c994c016b0d01dc276)
  Inactual `CUIGameCustom` statics could potentially remain unremoved
* [e1f1afe](../../commit/e1f1afe12cd9d59edda1ee3efb9fe97a6e962ac8)
  Incorrect weather button order in MP voting dialog
* [2d152f8](../../commit/2d152f8)
  Incorrect depth stencil initialization in `dx10StateUtils::ValidateState`
