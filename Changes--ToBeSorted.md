## Features
* [`4ac5bb`](../commit/4ac5bb3c00780672f339fbc25aa5d5bb6a54d701)
  OpenGL: fixed tree normals - seems all normals look nice, fixed calculation of sky reflection on water
* [`5098bb`](../commit/5098bb9031ccdbe884ed53566499f0e4986d015e)
  OpenGL: fixed static geometry normals and dynamic model normals, fixed 'waterd' shader when gbuffer optimization is on
* [`ca1b93`](../commit/ca1b93bf06a763f29f57647eb7628c2ab9a1daca)
  ShoC style texture description reading.
* [`adc993`](../commit/adc9937f9c0709107aec87be30df47225d012c9f)
  More user-friendly report of missing keys. Shows the scancode name instead of the scancode value. 
* [`9eca63`](../commit/9eca63e42a0287b681be4edf0cc98ae9d14733ba)
  Linux: replace str*_s defines for system.
* [`ff0d32`](../commit/ff0d32c8bd3b7bf1e82046e09f893f7c849694f9)
  ODE: now can built with -fvisibility=hidden
* [`24fdd2`](../commit/24fdd220421da04013535556b4676d5a74783d45)
  xrGame: add SDL headers for Ansel
* [`24fdd2`](../commit/b1799b89170880702521730a2f65292eca94776c)
  Use xrCore's locks instead of std::mutex
* [`c93673`](../commit/c93673cecf3858e5e0ba06816d222e7e847f446a)
  xrGame: disable Ansel under Linux
* [`5ab97f`](../commit/5ab97f90fc2d41d855259f622e914e260e85e406)
  xrRenderPC_GL: remove forgoten #ifdef.
* [`51c084`](../commit/51c0846d3f121b0029e6a987ed8e84397da4e61c)
  xrRenderPC_GL: fix texture loading
* [`af4959`](../commit/af4959a152f7ec9d9e1856161cd21764d98c8860)
  xrEngine: implement splash on linux
* [`a64b71`](../commit/a64b71feea3709de719fd2e7d2b65808ec64cd6a)
  xrGame: implement linux strncat_s()
* [`da8fdc`](../commit/da8fdceefcc93dfbbfc53ba5fbc414b7eee20e6f)
  xrGame: implement linux _InterlockedCompareExchange()
* [`427946`](../commit/42794614f8402e652885a5418a2c9a13c34d0531)
  xrGame: implement linux GetCurrentProcessId()
* [`db2894`](../commit/db2894d46c4b840bb1ca1d8b153725bee584b0c6)
  xrCore: fixed linux Event implementation according Windows
* [`e9a54c`](../commit/e9a54c6d486b6d905e2d71c848dd6daa83735cd8)
  xrGame: option -nointro now skip intro video
## Improvements
* [`8dea7d`](../commit/8dea7d283866d88c6e6a23fb82026b4dbcbaf7c9)
  Linux, xrCore: now directory creates without change of (const char *) arg.
* [`55738b`](../commit/55738b4be41b078f17a39bc27bb91561511b7d6b)
  Remove force initialize of Fvector.
* [`af2dab`](../commit/af2dab66c268bfa0a5e085614a46ed19371da1e5)
  xrCore: remove unused include.
* [`e81be6`](../commit/e81be6e4b040ed1dbb938c636e8ff24c30e1c63b)
  Small refactor texture loading.
* [`f0fcf9`](../commit/f0fcf992ad42be5a4f7cf4655e0c185d02cb950f)
  Linux: now str*_s functions return error codes according MSDN.
* [`154c83`](../commit/154c836201835ef2162f8d9dfb9a7ee542adb533),
  [`2c6111`](../commit/2c61115ef2cc998675d34804b137bfe70de8b236),
  Code refactoring.
* [`814b9e`](../commit/814b9eca9198fe5776a4bf3cef55e90981aad0b1),
  [`156b28`](../commit/156b2820616a8841057fdd354afbd08f186317d0)
  xrCore: remove cast from (const char*) to (char*) for convert_path_separators()
* [`a7116e`](../commit/a7116e81cb7b2b15c62c9438d955c98df05f548f)
  xrGame: replase std:string to xr_string
* [`e55e46`](../commit/e55e46228e3476b305da6b7657a6560b1002cf6f)
  xrRender: fixed load LOD textures
* [`05ae23`](../commit/05ae233a477464d73770aec2bfd5ecd17e18f996)
  xrGame: fix case-sensitive inklude in IK
* [`ac5185`](../commit/ac5185993295f60843195e821eefefb6eb67a1dd)
  fix auto copy value
* [`7cc760`](../commit/7cc7602ca195a1f18d39570993ecee92e8de3b76)
  xrGame: rename collision with linux define function name
* [`aa15fb`](../commit/aa15fbdb2d418491d79b953d6b0033e88a31251b)
  xrGame: add *.cxx files in cmake
* [`178632`](../commit/1786320fe1fafab8c11c3a517424e6503017b099)
  xrAICore: Fix hash_fixed_vertex_manager::to_u32 in Linux
* [`bb157d`](../commit/bb157df9d0a0a3af2de90efe089593d682453c13)
  xrSound: remove Valgrind warning "Uninitialised value was created by a stack allocation"
* [`9c6829`](../commit/9c6829b3e74462af5b6724211896b2d75a037446)
  xrGame: remove Valgrind warning "Uninitialised value was created by a stack allocation"
* [`c779d4`](../commit/c779d489b7df19bcd6b7641117a9736cbb55650c)
  xrCore: remove unused defines
* [`26bc17`](../commit/26bc17fd1cdcd79ca42b86853e98d6fc9ea06a57)
  Linux: refactor of str*_s functions
* [`9a79f6`](../commit/9a79f6f15092c1edf90bb4a73abf719e7981ad78),
  [`d84426`](../commit/d844267269acb76d6f95c4fc0aa651b659237230),
  [`c220f7`](../commit/c220f76eff4312a162fa6b32457212cb7b990c1f),
  [`a8a386`](../commit/a8a3863c715a03ad572a86625302f9031a491f0a),
  [`75b413`](../commit/75b413aaa7c3c7ba3d3ba513adc9ddfc1d9a1dce)
  Fixes & improvements in Debug-mode.
* [`4e6aa3`](../commit/4e6aa34002e8c762bf831f8ccbbbbc8412a14d6e)
  Fixed GameSpy multithreading issue in linux.
* [`81bc1e`](../commit/81bc1e8d6a877cfc0a5f581a9f646093cae38674)
  Linux: fixed thread detection
* [`484bc0`](../commit/484bc0a43cc5aff0887ba30585dfae2a1d24b9dd)
  xrGame: refactor get process ID on different platforms
* [`284c2a`](../commit/284c2ae419ac6aa326b1fa25fa5fa41ddc81b4d6)
  xrGame: refactor DLL loading code
* [`4a6e56`](../commit/4a6e56a694ba6478d4b52d3feb9b542363e6cd79)
  Common: refactor convertation UNIX <-> WINDOWS file pathes
* [`6f4e19`](../commit/6f4e19b8b895fb283daec9623a08faf1b61da832)
  Refactor: replace assert() to R_ASSERT()
* [`7da1ad`](../commit/7da1ad008988436fdd099b7be6f84151673851a2)
  luabind: now can build with -fvisibility=hidden
* [`a38ba8`](../commit/a38ba88f4ec0b4d126c9668643c96334de393b1b)
  Linux: fix some of Valgrind errors
* [`6fd2c1`](../commit/6fd2c180325fcfe03e3efb39692b6bf9ead300aa)
  xrServerEntities: fix pragma copy-paste
* [`a23a40`](../commit/a23a409fe788359b00283d55f3b1153475a2bf45)
  xrRender: fix field overflow
* [`aad51b`](../commit/aad51bfcc78bdd15362243662241aa139026b728)
  refactor: remove most -Wconversion-null warnings
* [`cdfd42`](../commit/cdfd42ff240056eccc222862649f2cb39c2cdd32)
  xrGame: implement timestamp on linux
* [`33d1ba`](../commit/33d1ba0598f3e2b1615b5d408b5d792e8dde2a4c)
  xrCore: implement getting uesrname and machinename on linux
* [`46ba39`](../commit/46ba3946a4637b4b01e9d146b17489ef9d7f54fe)
  xr_3da: implement try-cath in main binary
* [`cc6b3e`](../commit/cc6b3e0e3073da3d75248c30cecce27586f4d3a0)
  CMake: now can build Release with -Wl,--no-undeifned
* [`7be9ea`](../commit/7be9ea422c16ea02caaffe7afec9751a33e4cfbc)
  xrCore: refactor counters
* [`07e806`](../commit/07e806ba06ef9e2bde2c05093378613ef8d26354)
  xrGame: remove unvalid cast from __sync_val_compare_and_swap()
* [`68d66a`](../commit/68d66a847c71888434e7a3cf286ae14754c68171)
  xrAICore: remove AI_COMPILER
* [`685055`](../commit/68505558c741c595210364bc54bace431c1201a6)
  Common: big refactor FS loading on linux
* [`e8134d`](../commit/e8134d78845589dc99694169918247407b8ea0a5)
  Use mutex lock to avoid race condition when loading textures
* [`17015f`](../commit/17015f123cf9e5b1ecb849548f6a179bd95f322d)
  xrRender: fix load detail textures
* [`3efd51`](../commit/3efd515b4cdc4b92b0a07aad760bc320e8f184ae)
  Common: fix some comment and printed messages
* [`6c872a`](../commit/6c872a942f78272434da2a284687229e4da2af53)
  xrGame: rename implemented SwitchToThread() calls
* [`a66e44`](../commit/a66e4497aee686ab264eba31a094f84ac8896850)
  cximage: compare size with 0, not NULL
* [`ba7e3d`](../commit/ba7e3d313632ccebd23ecc8eea49bbd252c940da)
  xrServerEntities: Fix warning "PURE_DYNAMIC_CAST" redefined
* [`39b7ad`](../commit/39b7ad66abe71a5af90379c9d775f1477907d8dc)
  xrEngine: fix undefined reference to `CObjectList::o_crow(IGameObject*)'
* [`492329`](../commit/4923295eb581a67749f15a8b2dad1ef304b8fc04)
  xrGame: fix undefined reference to gamespy_profile::stats_submitter...
* [`efc455`](../commit/efc455817b6e1f90fb990e783b51cae0fe7d6beb)
  xrServerEntities: fix undefined reference to `CALifeMonsterBrain::smart_terrain()
* [`472585`](../commit/4725858ebc709ec9088af2a793b33bc03fa39cda)
  xrGame: fix undefined reference to `CScriptGameObject::object() const'
* [`a9fd81`](../commit/a9fd818ee6129dc024d582823a017a5d69c32a69)
  xrGame: fix undefined reference of agent_manager()
* [`b21ca4`](../commit/b21ca47cd88e3f164e422752a089cd5d4d1a973a)
  GameSpy: fixed undefined reference ptCheckForPatchA
* [`6efbc5`](../commit/6efbc5186d5289ca87d1e061f554bd662bcac171)
  xrGame: Resolve mixed_delegate::bind's ambiguous type for luabind
* [`71da06`](../commit/71da06b683b2a6d6b59afe917d864fa1fcb0597d)
  xrCore, xrRender: more linux delimiter replacement
* [`c569c3`](../commit/c569c376009ec7700c671e352af976ab3b507ab7)
  xrRender: fix model loading on linux

## Fixed bugs
* [`9dae70`](../commit/9dae7093554cd24281da7e6f0e83a01ff3503f21)
  Common: Replace GetTickCount() on SDL analogue (fix Actor death)
* [`30d85f`](../commit/30d85f18e91716f7d03a96e9ede62f12442d2c9e)
  xrGame: fix some IK undefined reference
* [`5e12b9`](../commit/5e12b9e4534de09be70a05bb6910f5fec8625e6f)
  Fix CUIMainIngameWnd xml section loading
* [`2a21af`](../commit/2a21afc05f614619c33950bae9731304fcbc1d7f)
  xrGame: fix ALife resource loading
* [`7bb8e6`](../commit/7bb8e6ff605ce09cf8176b1c6ac163b6c84fc2a0)
  xrGame: fix some undefined reference
* [`7500f2`](../commit/7500f222af438abe80e4a146c572b33f502bf49e)
  xrGame: fix undefined symbol: _ZN12SPHBonesDataC1Ev
* [`e47069`](../commit/e470690702713fc120b4b932841a77a303ad6550)
  xrCore: fix load archived config files
## Structure improvements
