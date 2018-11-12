## Fixes
* [`c23e6ac`](../commit/c23e6ac38ee65cc6168b17bfa96ea54f3c001343)xrRenderGL: added blender FXAA and enabled it.Layers/xrRenderPC_GL/gl_rendertarget_phase_combine.cpp: fixed codepage.(Win1251 -> UTF-8).
* [`aaacdfa`](../commit/aaacdfa9eca1f86984339c52d5b554e11587540e)xrRenderGL: fixed crash when applying postprocess.For example, It happens when anomaly activates.
* [`359ddb8`](../commit/359ddb87941da33b132f7a0647815e454e28af80)OpenGL: fixed unpacking color in 'editor' shader, added fxaa shader and blender.
* [`a4f3a0b`](../commit/a4f3a0bbbaacb758006b36e0a5cd30feb9684186)fix event notifier for Linux build.
* [`55a56d4`](../commit/55a56d42e7ec565daadc41967697b9c9184e5d3e)fix linux build.
* [`fbb86ef`](../commit/fbb86ef8887745e727ee1362573d36884fa267c5)Fix initialization order problem.C++ standart doesn't guarantee the order of initialization for static members in different modules. So, some modules may try to use non-initialized data in the non-initialized module and get an error..Let's fix this problem using nifty-counter technique..
* [`59d9757`](../commit/59d9757177efb84b174fb729202091c721930616)OpenGL: Fixed some blenders. And black fog is better than yellow I think :D.
* [`4ac5bb3`](../commit/4ac5bb3c00780672f339fbc25aa5d5bb6a54d701)OpenGL: fixed tree normals - seems all normals look nice, fixed calculation of sky reflection on water.
* [`b4f778f`](../commit/b4f778f72e1db6ef138094bd0a28685faacc316b)Latest Linux fixes.
* [`5098bb9`](../commit/5098bb9031ccdbe884ed53566499f0e4986d015e)OpenGL: fixed static geometry normals and dynamic model normals, fixed 'waterd' shader when gbuffer optimization is on.
* [`e55e462`](../commit/e55e46228e3476b305da6b7657a6560b1002cf6f)xrRender: fixed load LOD textures.
* [`05ae233`](../commit/05ae233a477464d73770aec2bfd5ecd17e18f996)xrGame: fix case-sensitive inklude in IK.
* [`ac51859`](../commit/ac5185993295f60843195e821eefefb6eb67a1dd)fix auto copy value.
* [`fc630bb`](../commit/fc630bb32c5b8729625574ffa3913e295cc02e15)Revert "xrGame: fix some IK undefined reference".This reverts commit 30d85f18e91716f7d03a96e9ede62f12442d2c9e..
* [`1786320`](../commit/1786320fe1fafab8c11c3a517424e6503017b099)xrAICore: Fix hash_fixed_vertex_manager::to_u32 in Linux.Hopefully this time it doesn't break Windows..
* [`93c51f8`](../commit/93c51f8940d76dddb632c10ecd55b6b38c1232dc)xrGame: fix Windows build.
* [`9a79f6f`](../commit/9a79f6f15092c1edf90bb4a73abf719e7981ad78)xrGame: fix Debug build profile in CMake.
* [`75b413a`](../commit/75b413aaa7c3c7ba3d3ba513adc9ddfc1d9a1dce)Fix debug build issue..There were different predicates with the same names. In linux linker link them in wrong order. Now these predicates are replaced by lambdas..
* [`4e6aa34`](../commit/4e6aa34002e8c762bf831f8ccbbbbc8412a14d6e)Fixed GameSpy multithreading issue in linux..
* [`81bc1e8`](../commit/81bc1e8d6a877cfc0a5f581a9f646093cae38674)Linux: fixed thread detection.
* [`a38ba88`](../commit/a38ba88f4ec0b4d126c9668643c96334de393b1b)Linux: fix some of Valgrind errors.
* [`fbe4a03`](../commit/fbe4a03de1c66fb581405bd80b541df383beb96e)SDL: fix windows build.
* [`6fd2c18`](../commit/6fd2c180325fcfe03e3efb39692b6bf9ead300aa)xrServerEntities: fix pragma copy-paste.
* [`a23a409`](../commit/a23a409fe788359b00283d55f3b1153475a2bf45)xrRender: fix field overflow.
* [`9dae709`](../commit/9dae7093554cd24281da7e6f0e83a01ff3503f21)Common: Replace GetTickCount() on SDL analogue (fix Actor death).
* [`7c813fa`](../commit/7c813fa14a5491367e6d3a4dfbe981c167f84120)xrRenderPC_GL: fix possible crash.
* [`62f86e2`](../commit/62f86e2078325f2fcfd9cb85e604f94b628a871e)xrUICore: fix windows build.
* [`30d85f1`](../commit/30d85f18e91716f7d03a96e9ede62f12442d2c9e)xrGame: fix some IK undefined reference.
* [`5e12b9e`](../commit/5e12b9e4534de09be70a05bb6910f5fec8625e6f)Fix CUIMainIngameWnd xml section loading.From the standard: "If a call to sprintf or snprintf causes copying to.take place between objects that overlap, the behavior is undefined.".
* [`2a21afc`](../commit/2a21afc05f614619c33950bae9731304fcbc1d7f)xrGame: fix ALife resource loading.
* [`7bb8e6f`](../commit/7bb8e6ff605ce09cf8176b1c6ac163b6c84fc2a0)xrGame: fix some undefined reference.
* [`7500f22`](../commit/7500f222af438abe80e4a146c572b33f502bf49e)xrGame: fix undefined symbol: _ZN12SPHBonesDataC1Ev.
* [`e470690`](../commit/e470690702713fc120b4b932841a77a303ad6550)xrCore: fix load archived config files.
* [`37fd556`](../commit/37fd5561f00ed42463486faeb7561e6509140b7a)Revert "xrAICore: Fix hash_fixed_vertex_manager::to_u32 by forward declaring".This reverts commit 87807456d6e6ce229944a3769461816abae8e0bf..
* [`51c0846`](../commit/51c0846d3f121b0029e6a987ed8e84397da4e61c)xrRenderPC_GL: fix texture loading.
* [`a71821b`](../commit/a71821bbc3baa879e1707cdaa8b2f88fefed58b5)xrGame: fix sound loading on Linux.
* [`a84d7a3`](../commit/a84d7a3b0b1ec785feec6a45c25e5979214022e9)xrRenderGL: fix crash at exit from credits video.
* [`55d6591`](../commit/55d6591cfa5ecef6dadcb75ef4924d32e510f32f)xrEngine: fix dirty hack for processing of priority.
* [`425a91c`](../commit/425a91caab7ca29523d242ac6d85722c3751338c)xrAICore: Fix hash_fixed_vertex_manager::to_u32 by forward declaring.
* [`1740de5`](../commit/1740de508dbec5752f55219f37d10439141d495e)xrCore: fix delimiter in ini file loader.
* [`17015f1`](../commit/17015f123cf9e5b1ecb849548f6a179bd95f322d)xrRender: fix load detail textures.
* [`3efd515`](../commit/3efd515b4cdc4b92b0a07aad760bc320e8f184ae)Common: fix some comment and printed messages.
* [`1c77f0b`](../commit/1c77f0b65fed63310a5128f93d287c32f5b134ad)xrGame: fixed 2 more undefined reference on linux.
* [`db2894d`](../commit/db2894d46c4b840bb1ca1d8b153725bee584b0c6)xrCore: fixed linux Event implementation according Windows.
* [`ba7e3d3`](../commit/ba7e3d313632ccebd23ecc8eea49bbd252c940da)Fix warning: "PURE_DYNAMIC_CAST" redefined.
* [`39b7ad6`](../commit/39b7ad66abe71a5af90379c9d775f1477907d8dc)xrEngine: fix undefined reference to `CObjectList::o_crow(IGameObject*)'.
* [`4923295`](../commit/4923295eb581a67749f15a8b2dad1ef304b8fc04)xrGame: fix undefined reference to gamespy_profile::stats_submitter....
* [`efc4558`](../commit/efc455817b6e1f90fb990e783b51cae0fe7d6beb)xrServerEntities: fix undefined reference to `CALifeMonsterBrain::smart_terrain().
* [`4725858`](../commit/4725858ebc709ec9088af2a793b33bc03fa39cda)xrGame: fix undefined reference to `CScriptGameObject::object() const'.
* [`a9fd818`](../commit/a9fd818ee6129dc024d582823a017a5d69c32a69)xrGame: fix undefined reference of agent_manager().
* [`b21ca47`](../commit/b21ca47cd88e3f164e422752a089cd5d4d1a973a)GameSpy: fixed undefined reference ptCheckForPatchA.
* [`c569c37`](../commit/c569c376009ec7700c671e352af976ab3b507ab7)xrRender: fix model loading on linux.
* [`8b2a7fa`](../commit/8b2a7faba88fb3883095d425d1f80cd32b918ebe)xrRenderGL: fix gl texture loading on linux.
* [`42496ef`](../commit/42496ef6d371aa53640989f9a4f8172bd9613143)xrGame: fix dependency of CUIDialogWndEx under Linux.
* [`64341b9`](../commit/64341b9adafdd3f47163a7de918d751763a8908e)common: improve linux snprintf_s implementation (fix wrong processing console text in line_edit_control::add_inserted_text).
* [`cd62f9c`](../commit/cd62f9c0d8d3b649bf1689002854ac12c9c07ad1)xrEngine: Fix integer overflow of Pure classes.Also use std::sort, which is faster than qsort..
* [`31bb00f`](../commit/31bb00f176ac6ac6139e087565276f07f11e9786)Fix _splitpath returning incorrect extension._splitpath is supposed to return the dot before the extension..
* [`bfb7a0b`](../commit/bfb7a0b6d3717e62462a43d332ab5d73c4153092)Reduce the amount of warnings.* Inlined pure virtual functions don't make sense..* Use '= delete' to prohibit operators instead of runtime errors..* Fix mistakes in return values..
* [`ae40a3a`](../commit/ae40a3abc35797118a42418d5f39d6a02265a8dc)Fix fvisibility.
* [`d4e216e`](../commit/d4e216e98b979aa91d4d21a2eb6e9710cbf15875)xrGame: fix compilation after previous commit.
* [`dd8763b`](../commit/dd8763b140f5d0896227027b1c35697a2601c3c5)OpenGL: fixed lights from anomalies, actor torch, campfires.
* [`32d64c1`](../commit/32d64c1f60efa01664a1bf7c5d8532ff469d88e0)OpenGL: Fixed model_distort4glass.gl compilation.
* [`2a217ae`](../commit/2a217ae8b4fc67af7888b74f445a10721d0e45d1)OpenGL: Fixed model_distort4glass.gl compilation.
* [`cbc2bbc`](../commit/cbc2bbc50179fd1a22367721ba7564c396b4e060)Fixed unoverridden console functions.
* [`9ea6ddd`](../commit/9ea6ddda15f42d604e67a39c74e229241d31aecd)xrEngine/EngineAPI: Fixed wrong renderer selection fallback.Thanks @Zegeri.
* [`8a4962c`](../commit/8a4962c6e4395569f99b059dc232a9e1c8ef4d23)Fix corrupted game saves.
* [`9197481`](../commit/919748155041906d1017e36fbec53c7281ab4896)Fix corrupted game saves.After refactoring the registry container the registries are saving and loading in incorrect (reverse) order. It leads to loading game tasks registry before map locations registry. But game tasks registry requires data from the map locations registry (map spots, for example) and the game crashes when it can't find the required data..
* [`7b15fcd`](../commit/7b15fcdda3eed3934cae5364bf8ae80ea3d1bafc)Award system refactoring. Part 1..Get rid of award_system::AccumulatorHelper. It allows to fix bug with undefined symbols in debug mode in linux..
* [`3f1178e`](../commit/3f1178ed2341a2843998a35f13ce94b84503c6fe)Fix pistol fire mode.
* [`4f6ce60`](../commit/4f6ce60f5446ff602cb4be8e0cd61c010a569270)Fixed includes loading with UI Styles.
* [`a25b5c1`](../commit/a25b5c12f382003c848c284b7a0f5dfb1f54ec7f)Remarks fixed..
* [`43ef63a`](../commit/43ef63acb900e2f82e4365bc2fdd3add019a3bdc)Revert "xrGame: fix windows build".This reverts commit ebaee684a46d0d651c18395cf7c9c0570c90428d..
* [`e0b77e6`](../commit/e0b77e61c882a942953ae208e114375054a41cfe)xrGame/ui_export_script.cpp: fixed compilation.xrGameSpy/GameSpy_Browser.cpp: fixed mistake.
* [`b3507ae`](../commit/b3507aeb6f1d8a616cc0e599f9f5c059cf622d8c)xrEngine/xr_input_xinput.cpp: Fixed typo.
* [`7efe754`](../commit/7efe754776127786318e66391335b940ed24575f)Common: fixed _splitpath() linux implementations.
* [`ebaee68`](../commit/ebaee684a46d0d651c18395cf7c9c0570c90428d)xrGame: fix windows build.
* [`7d46fc2`](../commit/7d46fc2c21c564ec31a2eba608fa229479fa4a6f)Add "#undef map_locations" to fix GCC warnings.
* [`3d1e0d8`](../commit/3d1e0d86f381c1906144037b1ef5a1b2a883f492)xrEngine: fixed sound loading.
* [`71b9867`](../commit/71b9867728ed3f1a825a10c8f0facc57cf3e17c9)common: fix some linux file loading.
* [`354bfed`](../commit/354bfed9096df40b3a3dc7571456f434612d39cb)fix linux debug build.
* [`83ed737`](../commit/83ed73771a2d403bcce19990ee54fc2f8d69321f)xrCore: was improoved linux thread creation (fix crash at second thread).
* [`1da5f72`](../commit/1da5f721f88f77fb0356769b6a88e52036526c80)Common: fix some undefined reference.
* [`38435f9`](../commit/38435f95b12292a15798d480689871bfa65d48ec)Fix warning: extra tokens at end of #endif directive.
* [`0de8a60`](../commit/0de8a606e803a873a5dede1259719531349b0820)fix ? symbols.
* [`d78bf9d`](../commit/d78bf9d698bf5026ce752c270d9943046230bc6a)fix Linux build after cherry-pick from upstream.
* [`3aba32d`](../commit/3aba32d76e838f868343aac36bcbf75bd480dfd8)fix building luabind.
* [`ff133f2`](../commit/ff133f2b5602f53d7d88c1e96cd8f59dee11fd10)Probably fixed problems with allocation/deallocation of std::locale.
* [`279c86f`](../commit/279c86f33afd126b54ad2a577f25ba3b7874bbd7)Added new startup command "-force_flushlog". Allows write to log file immediately (Thx alpet, RvP).Environment_misc: fixed formatting.Added USE_LOG_TIMING. When used, log message is written in the following format: '[H:M:S.MS] log msg' (e.g. '[16:09:58.603] Loading DLL: xrRender_R2').
* [`199cc4e`](../commit/199cc4e20699da55ef1d57dfe823dd55f1900eef)Trying to fix GitInfo.
* [`2135e18`](../commit/2135e184afd770171a1172beab24cb8d49366c29)Probably fixed problems with allocation/deallocation of std::locale.
* [`d55dfee`](../commit/d55dfee4385426d5f185b2ca885c3c4f71fc77c4)fix Linux Debug build.
* [`e5d87a1`](../commit/e5d87a1e91292fe66e8c2bcb250a32ecec6af7e4)Added new startup command "-force_flushlog". Allows write to log file immediately (Thx alpet, RvP).Environment_misc: fixed formatting.Added USE_LOG_TIMING. When used, log message is written in the following format: '[H:M:S.MS] log msg' (e.g. '[16:09:58.603] Loading DLL: xrRender_R2').
* [`c66c1b2`](../commit/c66c1b284402ad2c93ea3e150bbabe18f0546c1f)xrRender: fix loading shaders&textures.
* [`b2931c3`](../commit/b2931c331a050a91db23e149a89d4af845c02321)xrEngine: fix executing case-sensitive cmd arguments.
* [`c462859`](../commit/c4628590a5666b3779ce5b2e3fa983548c8da7dc)Trying to fix GitInfo.
* [`dc55bdb`](../commit/dc55bdb5225c9ed8a0f3b93f6011ff3168c70a6f)xrNetServer: fix includes in dumb classes.
* [`21d6519`](../commit/21d6519b3a34e03cc188ffe78bde0e4e458e2719)xrCore: replace Module load file postfix on std:string.
* [`98372be`](../commit/98372beb1c740d700fb33740df7dfe13c3b521d4)xrGame: fix linkage ge_function by @Zegeri.
* [`758808e`](../commit/758808e0fc65d6e108d340d3ffeddbf997e915e1)xrGame: fix linux linkage of le_function.
* [`0e8e009`](../commit/0e8e009f7052c66aaf8119a695f8b871d34f7a59)Fix case-sensitive includes in shader files.
* [`f26a002`](../commit/f26a002b48865ac35d0d8b100976d11c00f87a30)xrGame: fix linux linkage IPureClient and IPureServer (just dumb classes).make running script executable..
* [`84bbe74`](../commit/84bbe745b8a105b6d02f9004f31dc38dc453a1e0)xrGame: fix copy-paste.
* [`985af75`](../commit/985af7569ac18fef490c1d780997ddca5446ad29)Fix R3 compilation.There IS already type named D3D_DRIVER_TYPE!!!.I'll fix this if we would really need this exact type...
* [`5365fe6`](../commit/5365fe66842f32e4409824063f6b375aed703e8b)Add xrUICore to cmake and fix builds.
* [`43f58da`](../commit/43f58da0d12f2212c65eddfe8db8fc6ee155ffc8)Fix doxygen output folder in .gitignore.
* [`b1883eb`](../commit/b1883eb8d305ff09218093867edb78093ab24e13)Fixed return value of profile_timer_script::time.
* [`3b3bab3`](../commit/3b3bab3b0da9494e5433499e76069002ece92b38)Fix linking xrRenderPC_GL with LuaJIT on debug build.
* [`de39a67`](../commit/de39a67df3413586e0e25cbd9f225aab6c79b53c)Fix error (debug build): narrowing conversion of ‘(CBlend::ECurvature)4294967295’ from ‘unsigned int’ to ‘int’ inside { }.
* [`cba90d9`](../commit/cba90d9badb7b568974953ae15ca2892cc48df4c)Fix warning: extra tokens at end of #else or #endif directive.
* [`8e3d1c6`](../commit/8e3d1c67c65f312e73f40bde4b3758bafd4b5b67)Fix warning: #pragma once in main file.
* [`d7bfb4b`](../commit/d7bfb4b1b4913d5f47ade0c71f573728215b84ff)Fix converting a string constant to char*.
* [`59086d0`](../commit/59086d08b6654c54592b953e26c9ec98d725b392)xrRender_GL: add blenders to build, fix linking libglew.
* [`6ac703d`](../commit/6ac703dd1d4190fa8696142e7fa2e81f36de4f88)xrRender: rename linux dll to xrRender_GL, fix windows build, fixed linux error while dll loading.
* [`cb86246`](../commit/cb8624650281b9ed8a9ac3031bc785c122b03476)xrRenderPC_GL: fix linking.
* [`49fd484`](../commit/49fd48423ea04c0583c67be2acfebdc861f21e56)xrRender: portion of fixes linux compile errors, and small refactor.
* [`e108808`](../commit/e108808d9c77822206a1a986f8d07835e1a6872b)xrRender: fix templates typedef. Author: eagleivg.
* [`8205d59`](../commit/8205d592c8768a2e253e6ee2af043cab6bf8bde0)Add "typedef struct _D3DRECT" from wine. Small linux header fix.
* [`d9afc98`](../commit/d9afc98d2dbad9490b0e23f5c1964ba5567868d8)xrRender: fix build r1-r4 renders.
* [`9766763`](../commit/9766763f58d727ff6feea5c105defa862c428c76)Replace std::sinf to sinf. More Linux header fix.
* [`cb65b4e`](../commit/cb65b4e8ca4b86a645489d41e6aec319c6f331a8)Enable xrRenderPC_GL cmake build. Add "typedef enum _D3DTEXTURETRANSFORMFLAGS" from wine. Small linux header fix.
* [`2a49ff9`](../commit/2a49ff957ae90e9d58bc3c47016eee91d4eaae32)xrRender: fix some linux compilation error (templates and typenames).
* [`bd553a0`](../commit/bd553a01c07378218a2a25515ca354c2042f26dc)xrRender: fix includes.
* [`d89c35e`](../commit/d89c35ed0091d508add132c74f1404ce4d74c49c)xrRenderPC_GL: fix some compilation error.
* [`14ad749`](../commit/14ad7492f8db36ae92fe0cca9bde0fa6a494b659)xrRenderPC_GL: fix includes case.
* [`f2771f3`](../commit/f2771f338e1f56a8ced4ea6717fb4208e6796097)Fixed mp connection. Exported mp classes to scripts..
* [`39dd000`](../commit/39dd0008403ca2ca06ae72f7237351e5b92d210d)QPC usage replaced by std::chrono (and fixed timers).
* [`1c05f0a`](../commit/1c05f0a78f47cd5effa7ccb85767906792d30309)Fixed using define XRAY_SCRIPTS_NO_BACKWARDS_COMPATIBILITY. It must be defined in luabind/config.hpp.
* [`3aa80f1`](../commit/3aa80f1efa5c3831d3dbc689a15ea733e61ac5d0)Fixes and changes.
* [`78f104d`](../commit/78f104d8cac6985c91c36a9dfa06a5e81a5bde54)xrEditor: fixed building.
* [`e5783dd`](../commit/e5783ddc8d322c6f3026e29dfa6484ac4fc5f8bb)Add "#undef registry_type_list" to fix GCC warnings.
* [`425ce0a`](../commit/425ce0a2d6465124043777f05a487b4724369afe)do not include ai_object_location.h in xrGame/StdAfx.h. Fixed "xrAICore/Navigation/ai_object_location.h:31:13: warning: inline function ‘void CAI_ObjectLocation::init()’ used but never defined".
* [`d6ee7a1`](../commit/d6ee7a1da64b7df31b963eb1f554d1407fa06b11)Fix some includes, template issues and other stuff when DEBUG is on.
* [`13b0766`](../commit/13b07664dda41d3281d822d067173026f00eb388)Mark some stuff as FIXMEs for a later time.
* [`ef4002a`](../commit/ef4002a984c6b5ec9c5060ccdaec8bf77ca3c877)Fixed crash with volumetric fog.
* [`0dd7254`](../commit/0dd72541befc3dab36337a608b9b30ec407b7205)Fixed level.remove_call.Removed dead code.
* [`dde9380`](../commit/dde93800059acf5f903292ffd5f3470884feea9a)= visual_memory_manager.cpp | Fixed the occasion where the visibility indicator on the HUD was stuck, due to an enemy changing relations..
* [`7ef837b`](../commit/7ef837be57604d5af9b286b2f9888c46b2a59402)Moved weapon script export to WeaponScript.cpp.Fixed inheritance of script weapon classes..
* [`1ca95df`](../commit/1ca95df04ab20d0d10fe0bca700f9fc8c2ede966)Exported class_info to scripts.Fixed lua stack.Fixed dump userdata.
* [`b02dda3`](../commit/b02dda34ae92af9a3c3fc8125650fb8ab915cdb1)Fix clang compilation.
* [`04893d8`](../commit/04893d8b42ff4bc0b34c1d7ce12013b4001fddbc)Fix Clang's more sensitive header order and forward declarations.
* [`6d2f0f9`](../commit/6d2f0f9d0c645cd9620eac2ddace9d05e8d52e52)Fix various minor mistakes that clang doesn't like.
* [`d57d607`](../commit/d57d607fe57ea373961f48b7d59b046085a32d4d)Fix issues with inherited method from templated base classes.
* [`913f619`](../commit/913f619b590a1e3b57272acd32ca08173f7d2ae6)Fix TBB and Clang compiler issue.
* [`b1aaba6`](../commit/b1aaba6aa54348e43f53932bf4d7d694f87b17c0)README should show status of linux branch. Fixed for appveyor.
* [`56647fa`](../commit/56647fa47a9b115c0eae78f79184c3558464f5d8)Fixed utils compilation after 5f332283abf40a0c3815e07fcaa5cb5202e2bf6d.
* [`9efb872`](../commit/9efb8727627407d39c9b26728f0813a3f48638e3)xrCore: fix xr_token size, game now playable!.
* [`5504fe1`](../commit/5504fe1ba68635eb35c1e23767a656a74bfae976)xrCore: fix define conditions.
* [`966a40b`](../commit/966a40b0885e944de330fd916132b2603c86eb4a)LINUX, X86: fix x86 linux building.
* [`a836b3d`](../commit/a836b3d0dabe1a1962e18935f3a5bd90e7269400)DOC: fix libreadline dependency.
* [`42e9926`](../commit/42e9926c9ecc6840835382ac76d3fbcf465a9850)small fix for x86 on linux.
* [`9a56e94`](../commit/9a56e94624cceffc6a28cd111930cee3f1281dfd)Fix luajit lib name when building Debug. Remove set LUA_FOUND 1.
* [`490a139`](../commit/490a13944c9d81bde8cfed77fdba407368e1eae7)xrGame,xrAICore: fix windows linkage. Game not playable yet!!!(wrong.size of xr_token).
* [`90c9087`](../commit/90c908768328e68628e614ff218f8a706ddd3689)xrAICore: try fix linkage for CAI_ObjectLocation members.
* [`46ee695`](../commit/46ee695c795005466cf63236d8574d852251cf29)Fix arguments  that are passed to luabind.
* [`f423725`](../commit/f423725a1cd5f8ee748f8340fcf28a7927ee1abe)xrGame: fix is_interactive_motion and get_moving_objects.
* [`8eec56e`](../commit/8eec56ec46ef964251f302fe5df9b6813de9f025)xrGame: fix get_description and get_loophole.
* [`2b2c30d`](../commit/2b2c30d44e8ca6be4deec0f4a9692348f00ba4a7)xrGame, xrAICore: fix more warnings.
* [`5783492`](../commit/5783492fd8f1a093ed05a7551642d13aac066917)xrGame: fix include path for win build.
* [`6cb41f5`](../commit/6cb41f5223d9f62a8810bed6fdb76b7ffee9884d)Fix Windows build.
* [`71c3a08`](../commit/71c3a08caa580da9d0a9858fafbe5ccc3def4694)xrGame: fix some warnings for cotire build.
* [`d5da513`](../commit/d5da513344a50d6ae23b0f2debf09b1578c9fcd2)Precompile stdafx/pch headers for faster compilation and fix a mistake.
* [`da52591`](../commit/da525910b20f3f22e6b78af0a808380644a3136c)Fix a mistake and simplify LoadItemData as suggested by @ForserX.
* [`e04dd5f`](../commit/e04dd5fd1d5dfa139ed8a34926975be048624aa7)xrGame: More minor fixes.
* [`9770522`](../commit/97705221078c3bc049491c4d0f6d193802b917ad)xrGame: Fix const-less function pointer cast.
* [`d0989ff`](../commit/d0989ff3abdf0985fc702ebcb1db65c1ffad6bef)Fix issue with non-template derived member variables.It must be stated somewhere that these seemingly nondependent names are.in the parent template class..See:.https://isocpp.org/wiki/faq/templates#nondependent-name-lookup-types.
* [`2e5ee9c`](../commit/2e5ee9c7633da868e6549b1753d9480779c4db75)Fix various minor issues.
* [`24697f8`](../commit/24697f896c7a02978b95fca88b0da041b0446555)Fix CIniTable's convert function for ISO C++.Notice that T_CONVERT_ITEM = T_ITEM.
* [`038e76c`](../commit/038e76cda72fa8904d52ebb7e8f0031fa58c8562)xrGame: Fix more case sensitive #includes.
* [`8971a83`](../commit/8971a83dba12acd5533b1f25dc720dcc94978283)xrGame: Other minor fixes for GCC.
* [`918218f`](../commit/918218f0cc247825f004c360f7d92de700667702)xrGame: Fix case sensitive #includes.
* [`326f63b`](../commit/326f63b1806425d745ada2232d9fa8b852ed0153)xrAICore: Fix unknown enum and unnecesary typename.
* [`b6be30b`](../commit/b6be30ba93fdac061eb3948521e028de0b30e2dc)xrScriptEngine: fix luabind's call_member call on GCC.
* [`8506cbc`](../commit/8506cbcc4bd003f687321fb546798f26a0b925c4)Fix invalid pure virtual function declaration.
* [`5836b65`](../commit/5836b651270726f18ba5a3b51cbf68b975aab384)Fix explicit specialization in non-namespace scope.Although MSVC compiles specializations inside non-specialized classes,.this is against C++17 17.8.3/17. Instead we use C++17's "if constexpr"..
* [`23ba42b`](../commit/23ba42b8511c651c3388e3ad8b3c8d26d96f2a0d)Fix crash after GameSpy client query.
* [`aa8207b`](../commit/aa8207b62a3f7f65dc2c3823cb643512c6e23e0a)Fix crash after GameSpy client query.In CGameSpy_QR2::Init we should not pass local object of the caller as userdata because invalid pointer will be received in GameSpy callbacks after the client's query is arrived..
* [`029b5d1`](../commit/029b5d1fcbb9ebc5ceda38efccc9a78f7dd880ff)fix build after update LuaJIT.
* [`ed2082c`](../commit/ed2082c9428223e8b4bffb56d52e56eef9518c15)cmake: fix possible LUA_LIBRARIES variable loss.
* [`b6ebc6f`](../commit/b6ebc6f54e78d081e86b2f8d6c7123d05ebabcf5)cmake: fix possible LUA_LIBRARIES variable loss, when CMAKE_BUILD_TYPE already set(second and next CMake re-runs).
* [`b4d0c20`](../commit/b4d0c20fa9c50be4677976b6aa55351a10b6141f)Fixed option for R3 appears when using R2.
* [`4d6e7be`](../commit/4d6e7be83374d7b1d1933aa9a3c10b5bf179694b)xrRender/r__dsgraph_build.cpp: formatting.Replaced three defines check with one.Fixed misplaced ! in VERIFY.
* [`f69af7d`](../commit/f69af7d40536dd036306ecd5a04ac57113067a7b)xrCore: fix loading archive resourses on windows.
* [`3537efd`](../commit/3537efdcc8fd06ccc02f1e85d3fdd421d529817e)xrEngine: fix crash on linux.
* [`7c54c5d`](../commit/7c54c5dede5bac3a18b90e74a38da439d9dfab05)xrRenderPC_GL: fix case-sensitive includes.
* [`6f16313`](../commit/6f16313743fbeca5e92192bb7a7fe940b21126ed)xrRenderPC_R1: fix case-sensitive includes.
* [`ad96be5`](../commit/ad96be56021329aada93d9dba8d911dfbbdfc0c1)xrGame:fix windows build.
* [`37b7b48`](../commit/37b7b48dae0c60f35986690b067704d09ecea9f3)xrGame: fix some templates for linux build.
* [`1d4e485`](../commit/1d4e485e23ca0bb6c41ea298cc9e76ad0859631e)xrGame, xrServerEntities: fix some temaplate for linux build.
* [`4ea4f93`](../commit/4ea4f931cc098352775416e52b4ab45046fd16a1)Common: fixed all found call xrCore::Initialize().
* [`779c065`](../commit/779c065cdcb22d62cb3e3aba8ab16bacfce4cc8e)lw: fix compile error.
* [`18e012f`](../commit/18e012fc76895c3cbb29bf5de2864d11158ce961)LW_Shader: fix win build.
* [`d4525f7`](../commit/d4525f7b5af4ed9444175177b61e566ca7c991ea)xrCore: fix archive patches at registry.
* [`1281255`](../commit/128125512b766b8ae6f52097b5a19f67433e6291)xrManagedApi: fix windows build.
* [`277dab3`](../commit/277dab32e253f20dbdf81ac992cd7da61ad43fd2)xrCore: fixed linux FS (open/read archives).
* [`773622a`](../commit/773622a311eecc3d4f520ed365bae12ad1bb4070)xrGame: fix windows linkage.
* [`1515086`](../commit/151508610d2051efb274c35caac1b3e5d2a48054)Fixed AppVeyor build cache [skip ci].
* [`1970cc2`](../commit/1970cc258043107d1df6e6540ea74967cd7a6f16)xrGame: fix windows build.
* [`60f3ac0`](../commit/60f3ac0620717f213e97f4aa83500998f4d143ad)Fix crash on surge end...
* [`17443f6`](../commit/17443f610d9941ba75db980e2d6be0d853e677b8)Fixed hud offset when you're looking up or down.Removed BOM from file; formatting..
* [`050c290`](../commit/050c290e40658de09f6bb30e0416ff71a8edaf43)Fixed crash when trying to open options.Increased available shadow map resolution values.
* [`0ad7e6b`](../commit/0ad7e6b22d0db7383596a9c51f4da1a2159ac65a)xrServerEntities: fix case-sensitivite includes.
* [`d43a305`](../commit/d43a30545cacd702f8e8531dfc9fd6a8c9063133)xrGame: fix case-sensitivity includes for Linux build.
* [`7cd6f8f`](../commit/7cd6f8fe2edc0d68ad7215c1aed71e8c90a428e5)Fixed wrong ingame text translation.That was my mistake...
* [`52ebafd`](../commit/52ebafd98b2ac1a5f18a19d770e4e8c0cab00e6c)Fixed trackbars position on 4:3 ratio for settings.Dynamic wet surfaces near / far / shadow map resolution were wrongly.positioned.
* [`bfafcf4`](../commit/bfafcf4eb280a56fe419996e4a58be25bcf4bc6d)Fixed crash on incompatible save click (closes #226).You will see ui_st_error instead of a level name. You still shouldn't.try to load this save..
* [`036e80d`](../commit/036e80df0c6820ef28306c8b1d5f180d85a6e2e5)Fix windows build after update LuaJIT. Part 2.
* [`28325e3`](../commit/28325e3f70ad7aede1fb95e633b7a54602ddcdf6)fix windows build after update LuaJIT.
* [`99fefca`](../commit/99fefca11f7e44962ceb9c9276764e1ed367b411)Couple of fixes for Demo Record.- It won't start if the level is not loaded.- Main menu will be hidden if it's shown.
* [`21daea1`](../commit/21daea111d5fca287450a6813022ef9cb6eb6af9)CMake: fix SDL include for xrPhysics.
* [`9df9a63`](../commit/9df9a6303ff9fca353223a067dc689cd487f5b39)Fixed wrong range-based for usage.We should use reference instead of a copy.
* [`3854ed9`](../commit/3854ed99d106ddc35a49cadd6eacf5f325e5c09f)Linux build: fix misstype in xrCDB CMake.
* [`3e53420`](../commit/3e534207a521df6b8ec222d2e4e81cd1805654dc)fix error "cannot find -lluajit-debug" when typinf "cmake .." twice.
* [`d18ab8b`](../commit/d18ab8bb03bad7f0b210da773cda53d8befc203a)Fixed AppVeyor compilation.
* [`6f3a74a`](../commit/6f3a74aa9c11bb6ff7585610a8ddd1c447d9a90c)Added interion of weapons from SWM 3.0 and fix crash on CPHCall::check.
* [`5037b4b`](../commit/5037b4b12b3ab204b8580fd240893739e0bb5f71)xrCDB,xrCore: fix win build.
* [`d6c3543`](../commit/d6c3543c1101e451f24609654a930822102f124a)Revert "xrCore: fix linux xr_strlwr".This reverts commit 61ce3dfc8c03c4e10445afba4f947f80702c85d1..
* [`61ce3df`](../commit/61ce3dfc8c03c4e10445afba4f947f80702c85d1)xrCore: fix linux xr_strlwr.
* [`8f0a17d`](../commit/8f0a17d11459ed10fab7000d248b8ca2a0e78461)xrCore: fix locating fs patches.
* [`bbf2b50`](../commit/bbf2b50956de17acf0e15801f788179126a47b81)CMake: add Release/Debug swith, fixed luajit linking.
* [`bcb5afd`](../commit/bcb5afdc8a59c5837a8bcf81cac850b12c8e3e04)Fixed crash with the last token that should be nulled.
* [`2e79055`](../commit/2e7905597fb7c701b76b549279b83d0b71edabad)travis: fix compilator version.
* [`cb81c5e`](../commit/cb81c5e0a7325b2c4cf1dbef474de4417920e118)xrEngine: fix linux compile.CMake: remove unnesessary libraries from build.
* [`50ac5b8`](../commit/50ac5b81faf6ae2a15590e7cc6fec1b77bc2f813)Fixed release compilation (sorry).
* [`457fe56`](../commit/457fe56cfcf0a23955ce5e76bbc235f5e75ad1e9)Fixed release compilation (sorry).
* [`0a618fc`](../commit/0a618fc456cc25b52bfe475893a07c74c14057a4)Fixed pause on precache stage.
* [`9652e54`](../commit/9652e54faf6a0b5ca4ee9db34f2ebeadec114bed)Fixed quitting from xrWeatherEditor.Call SDL_PumpEvents() in on_idle() just in case.
* [`76c7873`](../commit/76c78731a72069c87ae157f38ba0906fcd0a5122)Fixed weather editor window creation.
* [`86ca0d1`](../commit/86ca0d10b4cadc5cf0572e63873e448b9af6eef4)Fixed non-english input.
* [`5766234`](../commit/576623434f9ffa5634fc7df72db5ac6a9b50ec14)Revert "xrEngine: fix double layout swith".This reverts commit 10d2ff535a2f9478c779872adaf1b17caf74b746..
* [`f9cac7a`](../commit/f9cac7a34f843d231e1cbbc65bf7db3887a9bed5)Various fixes and improvements:.SDL_SCANCODE_LGUI replaced with SDL_SCANCODE_LALT.xrGame/MainMenu.cpp: fixed mistake in condition.Removed unnecessary casts.Formatting.xrRender/HW.cpp: I'm assuming that there should be check for depth stencil format.
* [`318edfa`](../commit/318edfafc5126ba7bde112b8fc2775e9380e4e17)xrEngine: fix double layout swith.
* [`28ffb6a`](../commit/28ffb6a68914d5fc0d748e3e97cf3da3ef979698)Fixed xrCore compilation.
* [`b6800aa`](../commit/b6800aa8b7dc1b4e46c1b9c5bf5bc3727fd20f33)xrCore: fix linux linkage.
* [`525a775`](../commit/525a7759dbcd4d6f8f43e67b394712dd41996fc8)CMake: fix add_dir macros (now add *.c files).
* [`3a891e9`](../commit/3a891e95083d48a640b97004b49ded6950d4982b)xrPhysycs: fix linux linkage virtual destructor.
* [`2c9d8de`](../commit/2c9d8de33991afd349e0f14ffb519cee0d1b80d5)Point-lights, light virtual size and r2_parallax_h fixes..
* [`1099772`](../commit/10997725fbbaad17bd9bceeb8154a8f94bc0f545)Point-lights flickering and virtual size fix..
* [`f8fe8c4`](../commit/f8fe8c4bc1fce1bf78ac259a8038ff1cd7e52203)Fixed r2_parallax_h console command..
* [`b1b6c26`](../commit/b1b6c2600fe2d4266a301756027b593b2b867ca0)Fixed pause on precache stage.
* [`c24a01d`](../commit/c24a01d7d993ca974774fccd24d3b9b00568ecd1)Fixed quitting from xrWeatherEditor.Call SDL_PumpEvents() in on_idle() just in case.
* [`0351957`](../commit/0351957f02350a9c5bd5bdf78f6fbaaf0038d248)fix some linux compilation errors, hide xrSASH under WINDOWS define (OpenAutomate dont build on linux), remove Device_wndproc.
* [`4ab8854`](../commit/4ab8854db8703447b94749ed1db2c005f4752dcd)Clear target if loading screen is unavailable.This fixes visible precache that you should not see.
* [`afc05bd`](../commit/afc05bd7fb6f7db2ac4eb16861b6347b01928126)Fixed weather editor window creation.
* [`522bea7`](../commit/522bea7968b5aca986d13df6d1527831537f3708)Fix crash in CPHCall::check.
* [`d513f36`](../commit/d513f361b22c2706a64ea71e430973c2cdb10c9a)Fixed non-english input.
* [`538f2a9`](../commit/538f2a955adc5f7449650be733821ee69f456100)Revert "xrEngine: fix double layout swith".This reverts commit 10d2ff535a2f9478c779872adaf1b17caf74b746..
* [`7dec3d7`](../commit/7dec3d7103253a2d3da2f4aaec76f9452226e67f)Various fixes and improvements:.SDL_SCANCODE_LGUI replaced with SDL_SCANCODE_LALT.xrGame/MainMenu.cpp: fixed mistake in condition.Removed unnecessary casts.Formatting.xrRender/HW.cpp: I'm assuming that there should be check for depth stencil format.
* [`10d2ff5`](../commit/10d2ff535a2f9478c779872adaf1b17caf74b746)xrEngine: fix double layout swith.
* [`aed5f01`](../commit/aed5f016c60191968a20ebff4feab4377fa5e3a8)Temporary fix for dedicated server window resolution.Font quality for dedicated server is TrueType now.
* [`5c21a06`](../commit/5c21a06988225720fa7c40e62c25f47e6d6d9222)xrCore: fix linux compilation.
* [`2ec83d2`](../commit/2ec83d29774f0cf3e959cccd785bb1851a99ef71)xrEngine/Device_Initialize.cpp: fixed 'normal' window hit test result to be in a square, not in a cross.xrEngine/Device_create.cpp: supported desktop fullscreen for windowed mode, returned support for bordered window.xrEngine/device.cpp: don't reset device on event if resolution wasn't really changed; returned -center_screen key.xr_ioc_cmd.h: don't crash on token execution if it's null (in other cases such as tips filling it should crash).xrGame/UITalkDialogWnd.cpp: fixed dialog accelerators.
* [`8d8d7ab`](../commit/8d8d7ab7dd27e5c24db6fb5c8efbd745b46884af)xrEngine: fix mouse keys names.
* [`7548af9`](../commit/7548af9a53613216bccf376f3b0ca87832d8d1bb)Fix gitignore.
* [`65a17b2`](../commit/65a17b20b76226393a9f138760346f9db1a728d0)Fixed OnHold keyboard state.SDL2 repeats key events when key is on hold, but the engine was built without this feature in mind.
* [`a1dd12a`](../commit/a1dd12a86c3c67c4e548642dc3ea544c0c43b5ba)Fixed bug with monitor selection when the system has monitors with the same names.
* [`ede90c5`](../commit/ede90c5cedc0d4f6d4a84c995b2fde3092fd9b3e)Fixed right and center (wheel) mouse buttons chaos.Sometimes right was recognized as center buttor and vice versa.
* [`61c01ad`](../commit/61c01ad27b30927396d2be9e4cca1dbf6cd47064)Fixed situation when events was eaten by CInput.Now they work properly and we can safely flush events..
* [`6d72d10`](../commit/6d72d109090f4b22d0b3fa40f36ba7f97c8966d2)xrGame: fix duplicate scancode.
* [`eaab565`](../commit/eaab56563cd412d16ff649f34a2fc31e03535a3b)xrEngine: fix full-screen rendering.xrRenderGL: rewrite get list video modes on SDL.
* [`68c032b`](../commit/68c032bd0eedd35d71d152c8b96116e6703ffb4f)xrRender_GL: fix gl render.
* [`1390342`](../commit/139034290a20d2a007a2366ec6e1ec4925dad2e9)xrRenderDX10: fix r3 and r4 screen resolution.
* [`7b46c3d`](../commit/7b46c3d992287603413ef1ce5cdf499f1dec31be)xrEngine, xrGame: fix cursor in main menu with non-native screen.resolution.
* [`7dcda6f`](../commit/7dcda6fb50306d44ec7701410cd031bb1c85e04e)xrEngine: fix mouse hold butons.
* [`c078088`](../commit/c078088a10d4406582a35dd205741ca64e4103e5)xrEngine: fix multy-key handling completely.
* [`3bce303`](../commit/3bce303ab0f6c078a9b0b0f3252fb0f9683ae930)xrGame, xrEngine: replace DIK_ on SDL_SCANCODE_, fix mouse btn handle,.fix multi-key handle.
* [`91f4d46`](../commit/91f4d4653f35278321bee6e2323a00f1959c1541)xrEditor: fix build.
* [`2968284`](../commit/2968284071ca0f82e18b38eb6476d76661a9cd5a)xrEngine: refactor input handling, fix binding keyboard key and.repeating keys in console.
* [`abd765f`](../commit/abd765ff830e5b20e0d83d74843febb0ed4712f6)xrGame,xrEngine: fix exit from game, fix GUI cursor move.
* [`6b197d4`](../commit/6b197d49904b3816798d45e23c1479635a37b98a)xrEngine: fix inactive render.
* [`acd0b87`](../commit/acd0b8723becd25f7ed53dc9c839e1e08bd9e327)xrEngine: some Linux fix.
* [`7089912`](../commit/7089912292f43906a3ca4fc07a9e0e65ffb4a14f)xrEngine: fix SDL window prop, return back SDL_PeepEvent Loop.
* [`d341b9b`](../commit/d341b9b91c1f07ae47d11b06b26dad4b5318211c)xrEngine: fix build with SDL2.
* [`c83d781`](../commit/c83d781539e59efb810ff22f8a2561418627b731)Temporary fix for dedicated server window resolution.Font quality for dedicated server is TrueType now.
* [`663f9c5`](../commit/663f9c5fcb0ded92195cb6fae512f1420942c4a3)xrCore: fix linux compilation.
* [`cbd1555`](../commit/cbd15556b9e1c9a5399a09db86ead32e67397896)xrEngine/Device_Initialize.cpp: fixed 'normal' window hit test result to be in a square, not in a cross.xrEngine/Device_create.cpp: supported desktop fullscreen for windowed mode, returned support for bordered window.xrEngine/device.cpp: don't reset device on event if resolution wasn't really changed; returned -center_screen key.xr_ioc_cmd.h: don't crash on token execution if it's null (in other cases such as tips filling it should crash).xrGame/UITalkDialogWnd.cpp: fixed dialog accelerators.
* [`786d760`](../commit/786d7609f735a7bf936925e9eabf66f7029ef83b)xrEngine: fix mouse keys names.
* [`81e28a0`](../commit/81e28a0b14a93171453ed3aa1ab467a00c226577)Fix gitignore.
* [`4429129`](../commit/4429129c5951f3f5406292d62232b53cac13dc6a)Fixed OnHold keyboard state.SDL2 repeats key events when key is on hold, but the engine was built without this feature in mind.
* [`091d081`](../commit/091d081f68ec65ec79a693f8738e4e933feb1849)Fixed bug with monitor selection when the system has monitors with the same names.
* [`4412375`](../commit/4412375993aaf0c975dc2f54bea2e49b8434af17)Fixed right and center (wheel) mouse buttons chaos.Sometimes right was recognized as center buttor and vice versa.
* [`cbe6db8`](../commit/cbe6db84b3f1e4d9aa6990d96de850a2e9f3dbb3)Fixed situation when events was eaten by CInput.Now they work properly and we can safely flush events..
* [`9b1aedc`](../commit/9b1aedc2ca52d47e5225eb05b56a51a263f6227e)Fixed sound of a weapon with a silencer.
* [`c299169`](../commit/c299169eb700e3957193288b9d054f22b093a3d7)Fixed sound of a weapon with a silencer.
* [`8f9d286`](../commit/8f9d286917aabaa378010ab0f3e0a2164afcf8e8)xrGame: fix duplicate scancode.
* [`fcb8a95`](../commit/fcb8a95a56e5de0acbe861cfd5ecdb22cfa6b201)xrEngine: fix full-screen rendering.xrRenderGL: rewrite get list video modes on SDL.
* [`d443d20`](../commit/d443d203a29cdce2a1a4794a21ff276e42ec1b5e)xrRender_GL: fix gl render.
* [`eef7590`](../commit/eef75909e0fc5bd7fb43f87ca8c7613070efa2c9)xrRenderDX10: fix r3 and r4 screen resolution.
* [`56c79eb`](../commit/56c79eb11803b2eb74b79d9c206c1800e62055ba)xrEngine, xrGame: fix cursor in main menu with non-native screen.resolution.
* [`99c3826`](../commit/99c3826b98390daf2a0fbd2bbcf5f77ab7f302f4)Fixed bug with unsaved ui style.
* [`3607bdc`](../commit/3607bdc369b5731fc4be624a8d7756ff01d9f6b5)xrGame/GamePersistent.cpp: dedicated server crash fix.xrNetServer/ip_filter.cpp: replaced size() == 0 with empty().
* [`5984659`](../commit/59846594b2fc185d784ae13095a2312ba9733924)AppVeyor: fix nuget solution path.
* [`9fae607`](../commit/9fae6079817eec186f5fbad6751825d4f87e5afd)AppVeyor: nuget fix.
* [`64dc8f1`](../commit/64dc8f162433a43714aa5c9387f9d5780130b374)xrEngine: fix mouse hold butons.
* [`6acc776`](../commit/6acc7768321918153f632f1754e33f3f0b9dee03)xrEngine: fix multy-key handling completely.
* [`e7963eb`](../commit/e7963eba3ff80ad60cb7be63abaef6c0569e53da)xrGame, xrEngine: replace DIK_ on SDL_SCANCODE_, fix mouse btn handle,.fix multi-key handle.
* [`d0e39c8`](../commit/d0e39c8d03c664c7259cd68e85a73e33e26ba3b0)xrEditor: fix build.
* [`c8e26d4`](../commit/c8e26d40b22dafd68f7014a32c9d1b934ff1b24e)xrEngine: refactor input handling, fix binding keyboard key and.repeating keys in console.
* [`31cba02`](../commit/31cba029c4af9e11be843f627b9f4b4e35f3bb3a)xrGame,xrEngine: fix exit from game, fix GUI cursor move.
* [`da41e6e`](../commit/da41e6e747c19ba7be14a63c20f7196eec9fa352)Fix Use DX 10.1 option in the settings.
* [`c2984ce`](../commit/c2984cecc6fc6ad2d8d057460a9345ac549ce11c)xrEngine: fix inactive render.
* [`ba25be8`](../commit/ba25be8894bd58ad8146ae08bd8cf763eea33e90)Fixed details load after reset on r1..
* [`d6e2d6a`](../commit/d6e2d6afdea3443b2a35249c50e8cea18487f649)Fixed detail objects shadow..
* [`dbc99d4`](../commit/dbc99d46e32a1a1c6d05d8ce2bf99316aed175a0)xrEngine: some Linux fix.
* [`0805db3`](../commit/0805db359a8e219ef7d99159ff02cc22deec2bdd)xrEngine: fix SDL window prop, return back SDL_PeepEvent Loop.
* [`ae1a011`](../commit/ae1a0112909f1e380e4b90aac49a78a7d7ff45b2)xrEngine: fix build with SDL2.
* [`40c6065`](../commit/40c606597dbc0d7f1a395fdcf883852184df03fb)xrRender_GL: another portion of shaders fixes...
* [`dcb8fe8`](../commit/dcb8fe89f7e141f8e5c949da6443f2b30850fb0a)xrGame: inherited typedef usage fix.
* [`b67287f`](../commit/b67287f73cfc9383a43388cf0288eca57d0a2393)fix whitespace.
* [`07b981c`](../commit/07b981cad531fde9cfb97d8161d2107bd56e5535)fix build.
* [`a4e9ee4`](../commit/a4e9ee47bdef476a515c6933f88a88b95f548fd0)fix Xr_input.cpp name.
* [`1ff5db9`](../commit/1ff5db94c2985c984e5d8621b2ca916cf9ef80a1)Fixed minor problems with XMLs.
* [`dac3979`](../commit/dac39793115ebe6f8642772af71498e33be9e9bc)xrEngine: fix some Linux compilation errors.
* [`0383b14`](../commit/0383b14a10c6119689729761096edfc27040e8cf)Again fixed physics on x64.infinity != max.
* [`83e98fb`](../commit/83e98fb54ab68380ea55a407173b67f5bdc9440a)Fixed work of dbg_show_ani_info console command.The code for it was partially disabled. Not it's fully functional.disabled by default).I changed the output for it to be more organized.Also I deleted IReceived and ICoincidenced variables that were just.unused.
* [`6ba3e68`](../commit/6ba3e68e08a123206c7ea39923d5f7ee1fe92b17)Fixed crash in MP with mp_buy_menu_16.xml.Maybe there was symbol that breaks parsing? Anyway, I just deleted.commented part of the file...
* [`96d9ad4`](../commit/96d9ad436074ed958d3b89fa0b3246b9230666c1)Fix Debug compilation after previous commit.
* [`f64580e`](../commit/f64580e42688d26c86d435ac2f60adb666915fb0)Fixed timers bugs.Revert "Timer: QPC usage replaced by std::chrono".This reverts commit c345b9e0248266d09a08a575ba325b773f46e4f1..
* [`9096480`](../commit/90964802b59feb7f1f7ae23f11002b3d87929a4a)Fix static renderer lighting (close #201).
* [`5a0d085`](../commit/5a0d08571e03074c7c92f0f304e2d6bb4d1680bf)xrAICore, xrGame: fix windows build.
* [`3e74439`](../commit/3e74439a9be946a85a7b330930a35c7363e30e76)Common: remove ugly fix for object_loader and object_saver.
* [`bc83958`](../commit/bc83958a62fac0dec3f6ecef0afebc20539b6e42)xrCore: fix file_stream_reader.
* [`1ea157e`](../commit/1ea157e96eeb9d2d06b42983e9cef255a7d0d1ef)xrCore: fix file_stream_reader.
* [`2808612`](../commit/280861216bb04a180def27325c109f00f580d352)xrAICore: fix MSVC build.
* [`a386641`](../commit/a386641fd2d36843a5964ee4c43491ab8144da4e)Fix compilation. Sorry....
* [`049d71c`](../commit/049d71ce577c12060eca6ac200250d9a2b961bb1)xrAICore: fix some compilation error on Linux.
* [`fa8cb46`](../commit/fa8cb46dd63447b3c487a624f90c70e7cef199cb)travis: add library instalation.add CMakeLists.txt for xrRenderPC_GL xr_3da, fixed depency in xrAPI, xrCore, xrEngine, xrSound.
* [`e563333`](../commit/e563333fb4addd6f91156a95b8c81fea558e50a8)fix Linux build. Part 2.
* [`f7b9860`](../commit/f7b9860c4bd285c7c63d555c07e098489d2d1545)fix Linux build.
* [`041b737`](../commit/041b737ee0b9a8875fe4e2eb7b26358096d8ca9d)xrPhysics: fix linkage virtal destructors for xrGame on Windows.
* [`6ca8238`](../commit/6ca82381ee747f4834bcb827429e9418f21686a6)xrPhysics: fix linkage internal virtal destructors on Windows.
* [`b9274fc`](../commit/b9274fcc530c33099c4b7c098b40460c53386900)xrSound: fix Windows linkage with eax.lib.
* [`36c6bcb`](../commit/36c6bcb2874360cd792182b4b2d6e68f622033e7)xrAICore: fix case-sensitive header names.xrEngine: fix case-sensitive header names.xrNetServer: fix case-sensitive header names.
* [`5ab613c`](../commit/5ab613cc3e0a0ddb0fc652dba37fadc86bc4cd4e)ugly fix for object_loader.h: using #if defined(WINDOWS).
* [`fffaf21`](../commit/fffaf21f68c3c9727cec18f616b2c21f03df4253)xrLCUtil: fix build.
* [`9307acc`](../commit/9307acc867fe16812d6975cc97e095e8b0cdde18)Release compilation fix.
* [`f9a9e8e`](../commit/f9a9e8ea5738c1529ebf0ec97dfa64519a83f8f0)fix building and LuaJIT name.
* [`33ae25a`](../commit/33ae25a31b94124a41f2810bf8ddd018149a292d)~ Should be float.+ SetTextureEx exported to lua for CUIStatic, which allows setting shader name as second param.= UIDragDropListEx | Fix improper use of std::unique. The idea is to cull cells of same dimensions or less for drawing but this optimization did not work due to this error..
* [`e8c0e94`](../commit/e8c0e94b790653bea90db1875fcc6056455df674)Fixed text disappear on x64 (uninitialized variables).Fixed visibility indicator.OpenAL: fixed sound stopping when game freezes/pauses.
* [`9b8cc35`](../commit/9b8cc352f3fb86ae33b144fe4d03c1f8c72b458a)set LanguageStandard=stdcpp14 for xrGame. Fix building other projects with stdcpp17.
* [`3ba8a45`](../commit/3ba8a4568d608106c08da66d3c11a48fe0ac01e6)fix vcxproj files. Remove WindowsTargetPlatformVersion.
* [`e994c73`](../commit/e994c73765e02de6d287b0bf66e905527affb749)fix building object_saver.h on Windows.
* [`04ed52f`](../commit/04ed52f3bdff2d1ee398151f17dd19de8310db67)xrSound: fix travis-ci build #2.
* [`907e8d8`](../commit/907e8d8a879dd167fce226ee3562dcb6be414ffd)xrSound: fix travis-ci build.
* [`abc6500`](../commit/abc6500f95400fc7699fd5d66013ef59417eab43)Fixed xrRender_GL compilation after glslang removal.Sorry..
* [`cd1aafe`](../commit/cd1aafe65e098df3cffc1b8a67f076a3109b2007)xrCore: fix cmake build.OPCODE: fixed for Linux build, add to cmake.
* [`205fab5`](../commit/205fab54e6201e82e8c51087ccd0ade91bbee9c6)Fixid shader compilation issues for all renderers.
* [`a1dbe79`](../commit/a1dbe79146aef295b4fc41c6286c7f7880e1c8e2)Fix shader compilation for R1.
* [`1580f9b`](../commit/1580f9b51baf83e768541e67cfc6a1fe04e32119)fix building _std_extensions.h with MinGW.
* [`39bcd22`](../commit/39bcd22a4b3252a4b3070177547097ce145631ee)fix building on Linux: luajit -> LuaJIT.
* [`a50382e`](../commit/a50382e563b9b030e6303f34f5fc3d5845c25a6a)Fix code style.
* [`33cf655`](../commit/33cf6552f8e25e57118297804932d7451c8d56ef)Revert "Try to fix "SMAP_size" crash in OpenGL render on AMD video cards".This reverts commit c9a4ff75346dd7d9af838858d6394f61d9305c5e..This reverts commit dbb43422f76853eaaa882a8f6e305a9029a84613..
* [`5187620`](../commit/518762089512bc7b5871bb72c4d3ddedb444d294)Fix xrGame compilation.
* [`af404e3`](../commit/af404e3084bce10b9d042367785ebd2deecc1960)fix building xrCore on Linux. __rdtsc is in <x86intrin.h>.
* [`995fe8f`](../commit/995fe8f902b45d44347bb2306b70efcf0f666077)OpenGL Renderer compilation fix.+ formatting changes and future preparations...
* [`a232aa2`](../commit/a232aa23da37a5bf4f9edbbb3baf9661ac247065)xrCore: fix Linux build.
* [`9bfcd4b`](../commit/9bfcd4bfa79bf8aad66bf858070c7c87377174fb)xrCore/ModuleLookup.cpp: replace Russian С with English C.Probably, you should sleep at night or you will create commits and 3x.more commits to fix previous commits like me :+1:.
* [`23ba4d7`](../commit/23ba4d71c702239b3180b77a706a723053357253)xrCore: fix Linux build.
* [`62858d0`](../commit/62858d002efc6a1e03603a9a341ebdda31143db5)xrCore/ModuleLookup: trying to fix reported compilation problem.fixed incorrect macros usage.
* [`8bb386d`](../commit/8bb386d056b53398d0bcaed3deff24eb91b79b8f)Fix build-linux. Lua51-dev not needed.
* [`a745819`](../commit/a745819b7b555dfa9a4115f3da9a07386a761273)Allow OpenGL only if -gl key is specified.xrEngine/pure.h: made message const.xrGame/console_commands.cpp: fix to g_inv_highlight_equipped.
* [`24c180d`](../commit/24c180d470be7ff366fef5229268abcb0ce6eeeb)mingw: fix nvmath.
* [`f044863`](../commit/f0448633cd0b67ab44d01f765bc9dd172a323a04)try to fix raise(SIGTRAP) in nvcore.
* [`4d135e5`](../commit/4d135e5b1d2f36d1227b0d1da6aef67913295193)xrCore: fix codestyle.
* [`5b5e0f3`](../commit/5b5e0f3c98f4845ae292051083b79837f89a3dc2)xrCore: fix codestyle.
* [`138b803`](../commit/138b803cceb8212f67a518a5d579e8a731b069c7)xrCore: fix code style.
* [`68389c6`](../commit/68389c6196559103489e80b5d155fb771d78c9c1)xrCore: fix wrong defines placement.
* [`bc58018`](../commit/bc580184be83af3369b687b039ebd244b1094406)xrCore: fixed CMakeLists.txt for linking external library.
* [`dfc0480`](../commit/dfc0480fcce9f4ba9b8cfb509006e2c922d90718)fix lua51-dev. Part 8. Using Win32_dll8_lib.zip.
* [`f5a0054`](../commit/f5a0054db06eaf38d7e461c224b5de19e6bac66c)fix lua51-dev. Part 7.
* [`151dd67`](../commit/151dd677f8c2da94ec06d88486374659660542be)fix lua51-dev. Part 6.
* [`ce02cd8`](../commit/ce02cd8fd514122dc75f146a9cd5197ccbe6d81f)fix lua51-dev. Part 5.
* [`bea411f`](../commit/bea411ff4575af1aca4209611933e322bb6514b8)fix lua51-dev. Part 4.
* [`4c28493`](../commit/4c2849334db1807b018bbeb0ee5ddfcb08126137)fix lua51-dev. Part 3.
* [`52f08e3`](../commit/52f08e37c6ec8054be47e0671ccf6fd47cad90c5)fix lua51-dev. Part 2.
* [`daf4dbf`](../commit/daf4dbf0cc5228286d112bffb84db40a52fcd2a5)fix lua51-dev. Part 1.
* [`fef0164`](../commit/fef0164169b481a3a8e518cf42233067fb539a31)test fix appveyor. Part 28.
* [`af512d3`](../commit/af512d3d96c22c6c66eba5ae05a7889fc5b44f13)test fix appveyor. Part 27.
* [`986ffc8`](../commit/986ffc8bae6c19950cc29caf61c0f2acab85aac1)test fix appveyor. Part 26.
* [`4a9c5cf`](../commit/4a9c5cf0f3de12f560860f8d282e41b770e4b5f4)test fix appveyor. Part 25.
* [`dc32f92`](../commit/dc32f9263f1c969d90e0835b7ed254bdbaaffcfa)test fix appveyor. Part 24.
* [`5a41d4a`](../commit/5a41d4a9df378676307dbb6f3ce5423f38b3ebbc)test fix appveyor. Part 23.
* [`2172783`](../commit/21727830d5fe9fe6308415bd6f39bb3cd332f295)test fix appveyor. Part 22.
* [`c65a7cf`](../commit/c65a7cfe8d2359cbe66898be3f7c64a74b0d3243)test fix appveyor. Part 21.
* [`dc96912`](../commit/dc9691291c930ba5fb7794f82157f4cc1e953595)test fix appveyor. Part 20.
* [`c45d926`](../commit/c45d926efde4ad6c4f51607307d209d0422a361e)test fix appveyor. Part 19.
* [`82f2523`](../commit/82f2523702a084509e20ed3ce7e1e8aeccb7b9cc)test fix appveyor. Part 18.
* [`f68fb05`](../commit/f68fb05080e75b50b0d3288b297a6f74feeb7175)test fix appveyor. Part 17.
* [`6e1ffa9`](../commit/6e1ffa9e00567e9345e71e8bbd2af201a8878283)test fix appveyor. Part 16.
* [`e2a4c72`](../commit/e2a4c72e3d4cd5c002ae98aed4d762f0ebf79356)test fix appveyor. Part 15.
* [`d95f3fd`](../commit/d95f3fdaace6a33b582c1171e10d1bf7fef83575)xrPhysics: fix phInfinity to be infinity.
* [`319423a`](../commit/319423ae97bdc04422c8fc346b74864f574d1ca5)Common: update Linux defines.xrCore: some fixes for linix build && file read.
* [`976e17d`](../commit/976e17d7340f4d2adf5c09f968f9f7a291e84efc)test fix appveyor. Part 14.
* [`88db5b3`](../commit/88db5b329b23fbf4741ad94a034b30b7553d0863)test fix appveyor. Part 13.
* [`be5bb75`](../commit/be5bb7586afb8d7e655b335b0b310282a1f9c439)test fix appveyor. Part 12.
* [`8298c7e`](../commit/8298c7ec2bbca8207f6bf4a6b08ddbead9450e8e)test fix appveyor. Part 11.
* [`a48dafd`](../commit/a48dafddd3fca11f16b870165e0fa2fa4e5f77a3)test fix appveyor. Part 10.
* [`5964170`](../commit/59641700615ca0dbc25806c34bf1ddc46fab4d39)test fix appveyor. Part 8.
* [`b830881`](../commit/b830881cb2eeb5aa6db75032566d8b24b59f8861)test fix appveyor. Part 8.
* [`2f0b51b`](../commit/2f0b51be63983f8cdee334b80d2c26e731e8b663)test fix appveyor. Part 7.
* [`7f724ed`](../commit/7f724ed0dc4ab64c9b468fe69fc3b660c3e1ce87)test fix appveyor. Part 6.
* [`39f7985`](../commit/39f7985ed253bee27b55eddcf684ee12628843d3)test fix appveyor. Part 5.
* [`0825006`](../commit/08250060ae18c3c5fd8bd81fc0af36cf180644a6)test fix appveyor. Part 4.
* [`bcb86e3`](../commit/bcb86e3c1e7bf7369b03dd1ac115b7d92a962573)test fix appveyor. Part 3.
* [`e0d78c2`](../commit/e0d78c2f290d476b956b9d8dcb210bc385544c46)test fix appveyor. Part 2.
* [`dbf3177`](../commit/dbf3177cac6fcc67bc313226ec361c3371d47cf0)test fix appveyor. Part 1.
* [`49e06ca`](../commit/49e06ca4013da04add8a0f809e57ce63ee1e21af)fix building luabin with mingw.
* [`ad890be`](../commit/ad890be195db5e1c2158f64df565909ee19ba674)More linux port for LocatorAPI. Part 2. ToDo: fix _findfirst, _findnext, _findclose.
* [`30ebe21`](../commit/30ebe21eb184520deddf46093ebf222bca1162fb)windows build fix. ugly _std_extensions.h.
* [`611b60e`](../commit/611b60e5cf949c9974ea156a81acd5a08d53fc86)Fix vmusic trackbar 2 (close #51).
* [`c1270ad`](../commit/c1270ad941d2d24ff01bf84bc7afc7b58970cc6a)Fix music volume update on trackbar dragging (close #51)..
* [`27b5b46`](../commit/27b5b460d414fbda6a381a56d491295b486b4fdf)remove duplicate Find*.cmake files + small fix code style.
* [`c642597`](../commit/c64259789b63a78f6754f8f2a41c648dd4e82ea4)test fix UTF8 chars part 3.
* [`c868720`](../commit/c868720555458b33fb7bb21d56502d7e767c9c9c)Revert "test fix UTF8 chars part 2".
* [`8f371bb`](../commit/8f371bbcd442fd9c4a604f6ff5627393047111ae)test fix UTF8 chars part 2.
* [`96d70ad`](../commit/96d70ad7d46fcfbd53d705eeced1023e34cfdbfd)small fix to README.md.
* [`f540c2f`](../commit/f540c2f4d37dac7a189a385c1616568351b84a50)test fix UTF8 chars part 1.
* [`072a8ca`](../commit/072a8ca17b513b58e6f3cb9f9ffeb390e609c12d)test fix UTF8 chars.
* [`6bf0b1f`](../commit/6bf0b1f7e250e8c905c0f1b68fd752820dddb9ce)change Externals/luabind to q4a/luabind-deboostified (fixed Linux 82% build), add info about using clang compiller.
* [`bfd1618`](../commit/bfd1618e6324d27ead7eba1641da26beb6d160ea)fix submodule glslang: commit = 82ead04c39c6a4b7fa153d692b26181091c43c15.
* [`f192e80`](../commit/f192e80ee821c826189506d7966497f5466a3e12)fix submodule gli: commit = f8a09079c23818a5006e1a3ecedafc246e79f3ce.
* [`f5d87ac`](../commit/f5d87acbc51838eaf687a455fdf01419fc9eb2ad)fix submodule AGS_SDK: commit = dbeff30568aa1494d6f520232ea79cdaa1a2398f.
* [`95fb208`](../commit/95fb2088f8af9d62744bb2ca3eb2a9d4a83f3967)fix submodule cryptopp: commit = 78a64e37d3ec8aa1fd941a1309b1a2eef43b0bb0.
* [`b5ab42a`](../commit/b5ab42afe98c2ec9f058fadab775187f38b3ccd5)fix submodule glew: branch = build.
* [`5aa1359`](../commit/5aa135941c70bdb15ad2a76d642561f6e26d74cc)fix q4a/luabind branch.
* [`3d597e0`](../commit/3d597e0bbe60a7a662fec2542aaf83255e48753f)fix q4a/luajit branch.
* [`67a503d`](../commit/67a503d768fe14d0192839ff4ebbc84acf407a60)fix windows building.
* [`4af858f`](../commit/4af858f16856ada175897d42a4685df601db4a8e)Fixed CMakeFiles, add cmake directory with Find*.cmake, add Linux build instructions.
* [`a0f27c9`](../commit/a0f27c92823775994c985d2dc4128358293ebe1a)fix vcxproj files. Remove WindowsTargetPlatformVersion.
* [`71e7a0f`](../commit/71e7a0f48243222ff7f3c735714bef5c19f1e49b)fix .gitmodules: luajit.
* [`440cc85`](../commit/440cc8552ada3305cc3ea7b9a1290017340770f1)xrDXT: fix 64-bit pointer issue.
* [`0bce6a2`](../commit/0bce6a24800cf0140e7277940c1d920f04514eeb)Fix ImageIO building on Linux.
* [`85eb522`](../commit/85eb52243aaa15be172d17b8fd714f668cca7a6e)Fixed some PVS-Studio warnings and minor editions.
* [`484ee43`](../commit/484ee432675f404190c56430063d4961bbb3ba7d)Fix memory leak in OpenGL.
* [`afeef72`](../commit/afeef72c146d98a3e7acd3adec4a20ce894162b5)Fix memory leak in OpenGL.
* [`e1e4c06`](../commit/e1e4c0644f8acb451c7bb36e699f60a5ccecd940)Try to fix "SMAP_size" crash in OpenGL render on AMD video cards part #2.
* [`f696716`](../commit/f6967163cd75e1a4feb2bfe312ba646caf3dc39a)Try to fix "SMAP_size" crash in OpenGL render on AMD video cards part #1.
* [`dbb4342`](../commit/dbb43422f76853eaaa882a8f6e305a9029a84613)Try to fix "SMAP_size" crash in OpenGL render on AMD video cards part #2.
* [`c9a4ff7`](../commit/c9a4ff75346dd7d9af838858d6394f61d9305c5e)Try to fix "SMAP_size" crash in OpenGL render on AMD video cards part #1.
* [`1cc859b`](../commit/1cc859b066fb1cfb187547b23ce61cdb51cc1a31)Fix original COP crash with HDAO.When HDAO is not ultra and SSAO Blur is enabled you will got a crash.
* [`0a4b826`](../commit/0a4b8260cd0f3c4d13a29e90d639bc07da7a202b)Fix shader compilation on ultra ssao settings.
* [`e24169e`](../commit/e24169e173e328bcb8912eeee0893905f80e263c)Full fix of cursor clipping in all situations.
* [`3729f31`](../commit/3729f31f92b7112ddb17e92533a0cb61f5ed3d40)Disable render thread.Fix broken xrWeatherEditor and Fullscreen mode switch.
* [`fdd7908`](../commit/fdd7908ffb34680566a21f7c5b8bf72cc1a0055b)Partial revert "Layers/xrRender: code refactoring and cleanup".This partially reverts commit 4038665d08eaea63d59b91979838a1616327a80b..Fix pure virtual function call that appeared after that commit..
* [`412f67f`](../commit/412f67fd66dc0885e835edd821da3668b87b9c7d)Fix particles speed (Thanks @qweasdd).Removed unused function.minor code changes.
* [`8a7d608`](../commit/8a7d6088b06269020505193c1f947e44f65901b2)Fix number of loading stages.New st_loading_lights stage was added previously.
* [`575d30f`](../commit/575d30f085c26f989b08f9738e8a299389baf0b2)Layers/xrRender/dxDebugRender.cpp: remove unused DebugRenderImpl_1.xrEngine/IGame_Level.cpp: fix sleepless dedicated server.xrEngine/EngineAPI.cpp: fix copypaste.xrEngine/xr_object_list.cpp: add forgotten &.
* [`8d7d719`](../commit/8d7d719dd6aa35437678b336eae85bda6c503f06)xrEngine/vis_common.h: Fix conformance.
* [`e52b701`](../commit/e52b70104cf1f8f30e9ca203a3a6c81d9be90b6f)Fix log..
* [`f4b6566`](../commit/f4b6566d794713c3ed847cde0ddf88e24efde31f)Fix debug window..
* [`9abf32b`](../commit/9abf32b8643ad7cd313feba90115de93c7ae377d)xrECore/WindowLog: adjust colours.Autoscroll to newly added text.Fix autoresize.
* [`0626572`](../commit/0626572bf91b4dba7501e8d23b865aa626cd4cfa)xrWeatherEditor: fix STAThread.
* [`10573b1`](../commit/10573b1c1ab83863be3cbd7aaf009f78c1e4559f)xrECore/Props/WindowLog: fixed multithreaded log gathering.Code cleanup.Colours changed.
* [`335dfd1`](../commit/335dfd14e1a04e41cf905149e83096cfa4eeb0ec)Add OpenAL installer.Fix code conformance for NVMeshMender.h.
* [`bd869e1`](../commit/bd869e11691b0a1d941c47e16aef96c02590c0de)xrScriptEngine: improve lua state dumper.Fixed userdata retrieve.Other minor changes.
* [`b7a8955`](../commit/b7a895545e41f02823b2df2e97d08be4075fb95b)Adds more fixes to follow coding convention.
* [`8380d87`](../commit/8380d8730d4879985310a37cbd4b3dcafb7c659d)Adds .editorconfig(formatting and code style settings for VS and other editors). Fixes code indentation and other typos..
* [`fa4fb77`](../commit/fa4fb77bdb45234ed0b95718bdab3ad2d1749188)Fixed bug with wallmarks on R3-R4.
* [`4fa498a`](../commit/4fa498ab35b24a693af069de334631deead5b4b4)Common/FSMacros.hpp: fix typo.xrEProps: update pch.
* [`c90c143`](../commit/c90c143317cfa031083daa42f7366f65c1c7321d)xrEProps: fix compilation.
* [`46ea987`](../commit/46ea987356de5fd381eac1228e49854317b57e1a)xrEProps/EditorChooseEvents.h: range-based for usage, errors fixes.
* [`816b080`](../commit/816b080f45157d9b4e5e9d3a2d2d4658760c43a2)xrEProps: TextEdit update (WIP).Broken, but compilation is fixed now.
* [`0c93fa0`](../commit/0c93fa0435f0ddf16b092b3b4ec382621dafe6c0)Small memory fix in smem_container..
* [`cfabc7f`](../commit/cfabc7f1426248ef8943df86995768a94f867731)Fix memory leak in CGammaControl and CHW. Fix memory problem in NvTriStripObjects..
* [`5693362`](../commit/56933620493403032cf87717b6ed9ab4aade4957)xrGame/xr_level_controller.cpp: format mistake fix.
* [`e3680b7`](../commit/e3680b70147fd9d6441d20fc8b3098643662c127)Fix memory leak in CScriptEngine..
* [`c51814e`](../commit/c51814e521175ee46b2f19ff12ed20aee90d9425)Fix memory leak with pauseMngr..
* [`9677d8a`](../commit/9677d8a75e4f21fa4969a7c16fc8c96b644bfaca)Refactor and fix FPU code..
* [`c17670a`](../commit/c17670a785656a16182cd044e827d8e487ae806b)Fix build for Debug..
* [`c9f8da2`](../commit/c9f8da28e7c4392f3704de18bd82dace45cff120)Fix memory leak in CResourceManager..
* [`2dff3de`](../commit/2dff3dec2e410562d48b2d3727e24ecbb1dd8c65)Fix memory leak for vertex buffers in dx103DFluidGrid..
* [`10efe46`](../commit/10efe46222b6c814065d20da891ff310721163e1)Fix double ShaderResourceView creation for some cases in R3 and R4..
* [`7605f74`](../commit/7605f7447246ff2cfe935fa7fec5e67f506726d6)Fixes to cursor and xrWeatherEditor.When running xrWeatherEditor, in-game cursor position matches desktop.cursor position (real game resolution used instead of rendering.resolution).Fixes to Edit and Pause buttons behaviour in xrWeatherEditor.
* [`cfafdfd`](../commit/cfafdfd4d7d4b22664765286031f4fe20dfbbc02)Allow game to be active when window is inactive (configurable).Also fixed some issues with cursor manipulation.
* [`6b1a747`](../commit/6b1a747e41be3feb01b0718dc436a5b23c4effb3)Add and use helper class for hud rendering. Small cleanup. Fix bug for mapHUDSorted..
* [`9ab3eae`](../commit/9ab3eae49622c8b3912a42f43eba5cd1f2580d08)Fixed display on HUD of transparent surfaces. Untested!.
* [`77cb01c`](../commit/77cb01cb9276e91612c3ef332c3a1a86e7ba2241)Fix R3 failing on FXAA compilation.
* [`77d94c7`](../commit/77d94c714464a9988789a082bb11ffe0e9079359)xrCore/xrDebug.cpp: GetInstructionPtr() refactor.Fixed BugTrap reports path.
* [`1980eba`](../commit/1980eba3e7eed018718461fbe228ada1c8dc5220)Default xrWeatherEditor theme changed to VS2015 Light.Compiler warnings fixes.
* [`43445e5`](../commit/43445e5409351a38b2780255a52cf6e6575c33fc)GLSL shaders fixes.MSAA and HBAO is broken.And level fog is... yellow.
* [`137605d`](../commit/137605d0c8da55f9e8f9609410be290f2da283ab)Fixed to OpenGL Renderer.Fixed memory leak.Added shader source debug output.GLSL version changed from 4.10 to 4.50.
* [`f9b1abe`](../commit/f9b1abe16735b91f5e74a446b70a0a23297e0b65)Fix renderers.
* [`28671b2`](../commit/28671b29a602892c782e445e1049d45e13ad0f38)Fix xrWeatherEditor compilation and compiler warnings.
* [`cc96082`](../commit/cc96082fbb727ce8b567fe9e4223572268f6a20d)Strange fixes for OpenGL render on two max quality levels. Why not use nullptr?.
* [`3b46e4a`](../commit/3b46e4ad87c17c810d8dacb17fa6c7670f53a7ca)Replace FixedMap with xr_vector. Delete FixedMAP. Small fixes..
* [`8e9fe15`](../commit/8e9fe154cd5199d7c97d13c3e30e144ca7811b59)Fix compilation.
* [`9c5303a`](../commit/9c5303acad57b5207bca22b3c63bbbf3ff9ec5bc)Fix plugins.Enable compilation for mp_configs_verifyer and mp_screenshots_info.
* [`ba6010c`](../commit/ba6010c01b654df5231e398c1850d6264a756c62)OpenGL Shaders: HQ Geometry fix by Shoker.
* [`3dd786b`](../commit/3dd786b7e4132e4d5f23a3657369a54a15a5218b)Fix build. And modified updateWindowProps for convenience of debugging and similarity to other renderers..Xottab_DUTY: this commit was squashed with my compilation fix commit..
* [`ef830f9`](../commit/ef830f9244663ae300f465db5f70f5d77b6f5c01)Fix exception when calling OnClient() or OnServer() when game isn't started.
* [`c810d6d`](../commit/c810d6d807252da8f575340622054e5501987ee7)A somewhat noticeable compile-time dependencies run..Xottab_DUTY: fix compilation.
* [`0c0834b`](../commit/0c0834b3c6900448c04e995d4638182d90a93531)More cleaning/decoupling. Some 'override' added. Fixed up stricmp -> _stricmp & co..Replace _stricmp & co. to instead use xr_-prepended function names in the code, and select impl. from a header depending on compiler used..Tagged up CKinematics with 'override' where appropriate..Removed a bunch of compiler warnings (unused function arguments, re-defining variable name in function (sometimes with different type even))..Moved a few Lock instances in a class to be Lock* (compile-time complexity reduction)..Xottab_DUTY: removed some include guards.
* [`557c156`](../commit/557c156433f8e00688fc64fad9ead6a6b3b98bce)New xr_array class instead of deprecated svector.Reverted changes for FixedVector.h from previous commit.
* [`e62cd89`](../commit/e62cd89e204d25b20c1e51031b104cdb8d449ade)Fix one more memory corruption in line_edit_control..
* [`409733a`](../commit/409733ad52f4781afcb55bce4021c3e08fb1da5b)Fix blue textures after build level from scratch..
* [`97ee2ee`](../commit/97ee2eef94f6f2cae8b1934a0685e07cd0ff6485)Fix pure virtual function call.
* [`7875d92`](../commit/7875d929080f39ec0676deed071b80ab30c59596)Fixed crash on CPHCall::Check().
* [`efe3718`](../commit/efe37183110b2075e6d78203fa2dd5eda51d0797)Fix load stage emptying.
* [`b337b1a`](../commit/b337b1a6dfedfe8961b2e59b663aa56126bacc2c)Added FXAA for xrRender_R2(DX9).Renamed console command r3_fxaa to r2_fxaa.Thanks @qweasdd136963 for shaders fix.
* [`f207607`](../commit/f207607ed082cdd7459e7a80ec8d09235fd1f64c)Fix multithreaded textures precaching.Add additional logging.
* [`6753611`](../commit/6753611175ef5a4be823453a4a0d0b3a80248e61)Fix sleep. Finally!.
* [`8a33021`](../commit/8a33021135841d3542515f81f5da0f63b7c103df)Fix build..
* [`d48ff90`](../commit/d48ff90f25637524591105421be9bc092c67d9ee)Fix to cursor being clipped wrong in windowed mode.Xottab_DUTY: uncommented code in Xr_input.cpp.
* [`7b10da4`](../commit/7b10da4e8bc5d0510b0df25961c726c43b146362)Various fixes to crow's class by Sin!.
* [`b2118fe`](../commit/b2118fe80eb52c67a3c5bf8cd77a7fe0ad51d24d)Fix copy-paste problem when checking for R1.
* [`943d499`](../commit/943d499795386e531840b7fa7efb36b72fe3af26)Fix mouse buttons stick on low FPS.Thanks @Giperion.Also remove code dublication when checking mouse hold.
* [`922e892`](../commit/922e892a58eb19aed31854712966beca13e2cdd1)Add OpenGL renderer options strings.Only Russian and English language only for now.Fix unknown charapters in English ui_st_mm.xml.
* [`17b5f8d`](../commit/17b5f8d0a11c7d8d49a9a9e9aa2f3f9532ace947)Fixed last issue with StickyKeyFilter.
* [`6b00181`](../commit/6b00181a799d6a7aadc482093c1394bf96d5f70f)Replace FixedMAP mapLOD with xr_vector..
* [`f28b8a9`](../commit/f28b8a91d4e0d5033ecbe717962cdaa6eb062448)Delete USE_RESOURCE_DEBUGGER. Replace FixedMap with xr_unordered_map. A small decrease in FPS is approximately 1-3% in Release. TODO: use an pool allocator with xr_unordered_map (maybe boost or tbb?) to compensate..
* [`71181ab`](../commit/71181abf3554fc7ee3253f4b0088a8d6ee893ad6)Fix potential issues with StickyKeyFilter.
* [`4e84063`](../commit/4e84063ef054e50e914af387e9e4a732eb609cdc)Fix utils compilation on x64.
* [`9d8ae19`](../commit/9d8ae19565354779d67b29eb8a28ff13b461822b)Fix hung at startup for xrLC. And fix some warnings. Now it works with some reservations..
* [`a644bf5`](../commit/a644bf5ae074a50da40c5e4260ffca9d7615b3c4)A little logging changes.Also fix includes.
* [`65ac56a`](../commit/65ac56a1f67c8adeb890067d5420381c6ab211d9)Fix some warnings..
* [`72eea0e`](../commit/72eea0e2f90806b8fbee7ab2ff27106cf545aed4)Fix build xrLC..
* [`2ac00fb`](../commit/2ac00fbd319e7b7c323fe82457c667c465d0c62b)xrCore/rt_compressor: fixed stack corruption properly.Also removed include guard.Thanks @Im-Dex..
* [`9e56983`](../commit/9e569832e3fd8dc70071bb23d1089101919ec190)xrGame: fixed some compiler warnings.Also added some comments.
* [`dff8844`](../commit/dff8844a513bd20615dd1578029888e6087efd44)Fix codepage (Win-1251 -> UTF-8).
* [`f135e31`](../commit/f135e315ea004538da23c1d80faf7c2b95af1eac)Code cleanup and refactoring. Use range-based for. Save fix for editor_environment_effects_effect.cpp..
* [`f1379ec`](../commit/f1379ecdf9325d803dd2f257cf03f7f385001c29)Fix compiler warnings..
* [`e218d87`](../commit/e218d876b270b7ca6d6a063cb5674d8333d13247)ATTENTION! I fixed an important logical error that occurs when opening the .ltx file when 'readOnly == false. This error occurs, for example, in the weather editor (the 'level weathers' tab remains empty, although it must be filled with the contents of the files 'game_maps_mp.ltx' and 'game_maps_single.ltx')..
* [`9162232`](../commit/9162232afa3391328fce4df6ae14a8c933d55724)Try to fix xrWeatherEditor forms load/save error in Visual Studio..
* [`451d116`](../commit/451d116a77c3eff4a3502f2e44e9c42eb48c20e0)Try to fix xrWeatherEditor forms load/save error in Visual Studio..
* [`ad74c46`](../commit/ad74c465f40f7e42d5339af1840e68eeb50f43f8)Try to fix xrWeatherEditor forms load error in Visual Studio..
* [`4c7131f`](../commit/4c7131fa29f070e59b3099de0c48bbafa3677d1b)Some xrAI and xrSE_Factory x64 fixes and improvements. Remove hack. Small Cleanup..
* [`893cd3f`](../commit/893cd3f45b8482e613f2cd44bd0c67cf980b9de9)WIP of xrAI and xrSE_Factory. Replace magical constants. Small code cleanup. Perhaps I fixed a strange bug (or not bug?) replacing level_graph().clear_mask(m_border) --> level_graph().clear_mask(m_internal)..
* [`68f4212`](../commit/68f4212311b18ca297a5eb2dbfc24681f09bf7c2)WIP of xrAI and xrSE_Factory. Fix some spawn-related crashes..
* [`376e015`](../commit/376e015d89f452920dd96fc513a05efed15fb3ad)WIP of xrAI and xrSE_Factory. Fix Debug crash. Fix some strange things..
* [`d58139f`](../commit/d58139f3ba550655aefe5d8532d3847b031a91c1)Very WIP fix of xrSE_Factory. Maybe something will spoil or break..
* [`365f327`](../commit/365f32766a2a9e1feb1fec45788cfe37abdc7d63)Fix benchmark crash on start.Forgot to call InitializeRenderers().
* [`c12c002`](../commit/c12c002c3fc395299be0d394d097e1bd93b0b2ee)Fixed crash when trying to enter anything into the console in the Debug build..
* [`bcb6a23`](../commit/bcb6a23465ba6339952e67219f94d5addc4555ec)Fix Render_R1 do not load..
* [`adfa5b3`](../commit/adfa5b3d127c625b332552f72afd75b907271825)Fix Debug and Mixed compilation.
* [`0dc29f0`](../commit/0dc29f01a15de7a3e7daa6ae4a0c7fe8d91fd608)Code cleanup.Fix some PVS-Studio warnings.
* [`19aa7c8`](../commit/19aa7c805aa802e2a306d5948202c801a506573d)Fix PVS-Studio warning №V519.V519 The 'MaxT[0]' variable is assigned values twice successively..Perhaps this is a mistake..
* [`c1e0f24`](../commit/c1e0f24061e6ae8ff2274e0d649f8d91d4ee95a4)Fix PVS-Studio warning №V802.V802 On 64-bit platform, structure size can be reduced from 48 to 40.bytes by rearranging the fields according to their sizes in decreasing.order..Also replace one LPCSTR to pcstr.
* [`c22cf4c`](../commit/c22cf4c826be507516f11cdc2cbf35e8d16aceaf)Part 6 of the experiment to remove doug_lea_allocator. Small x64 fixes..
* [`fca4cdc`](../commit/fca4cdce6dbcdca8c2ff000362515e4bae769b64)Fix arena allocator for OPCODE.
* [`87dafb1`](../commit/87dafb183616c58675459708fc95941d50caa0dd)Fix memory leak at exit in xrEngine..
* [`10b6821`](../commit/10b682127e24eb81acacfbfa9cf40004c1d2806f)Fix Memory leak in xrCompress..
* [`1fc8dd7`](../commit/1fc8dd7a3d75beae36da201955e0227119ba504f)Don't use internal lzo library. Use external one. And fix crash in src/utils/xrCompress/main.cpp at application exit..
* [`4c6fc27`](../commit/4c6fc2789522c4412dbd78aafec1ea01e19d943b)= fixed being able to repair consumables with more then 1 usage.~ st_unequip is hardcoded string to display text for unequippable slotted items.
* [`422b48c`](../commit/422b48cbf55c1dd25da3913626854b76d6331f75)+ added decay_rate for detectors when use_condition = true. on animation end this value will be subtracted from the items condition.= fixed issue with non-slot equipment mechanic and stacks.~ added PDA_SLOT and TORCH_SLOT to list.
* [`835f476`](../commit/835f476c432f0ca16c44e2731774364cf0d83615)= fixed stacking issue with non-slot equip feature but equip when item already equipped still not working..
* [`9c43597`](../commit/9c43597fb529bff9a0013c7dc0679cbce6182f27)+ added code to donate item through context menu during trade (Work in progress).= fixed duplicating items caused by CEatableItem::Useful() and the removal of the remaining uses check.+ added code to swap equipment slots, including knife and binoc through context menu (Work In Progress).
* [`7840b0f`](../commit/7840b0fe233cd84f1b3e5d9c9a53293fa73dcb11)+ AxelDominator weight calculations for CEatableItem weight.~ uncommented artefact immunities code to be displayed in tooltip.~ uncommented outfit immunities code to be displayed in tooltip.+ added new lua exported methods, for game_object class:.u8 get_remaining_uses().void set_remaining_uses(u8).u8 get_max_uses().= potential fix for crash when placing item with 0 remaining uses into a container.~ global lua exported method UpdateActorMenu() now updates current item cell.+ added global lua exported method,.game_object CurrentItemAtCell() (**not working apparently).
* [`27885c1`](../commit/27885c1aac05bf4fd6c12aa0abeea2fdeabb84fa)Add workaround to fix Release x64 build..
* [`801239f`](../commit/801239f39af10650306e329c03f40b4ae44726ba)Various fixes plus progress bars are now green.Fixed various issues with the multiple item uses and now the progress.bars are green. Also fixed a few issues with the hotbar and progressbar.background.
* [`218dacf`](../commit/218dacf5c3109722f0fee184103c40d1b7122a2c)= fixed inventory cell items not updating progress bar.= Corrected some issues with Axel's feature.
* [`d52aaea`](../commit/d52aaea8888d28e3430f2e8af8575de0bbc90cb7)Fix crash when trying to kill entity via script method "kill".
* [`6e703b4`](../commit/6e703b4cd33e8e5ba24b4cf7746444ec113d3c74)* restructured many features behind defines (see: Config.hpp).+ added a layered sound system (see: Config.hpp).+ added get_hud():UpdateActorMenu() which refreshes the inventory screen.+ added new spawn_loadout features to character descriptions spawn item system (see: alife_object.cpp).~ made corrections to how ammo_type is drawn on UI (requires static_third_ammo in maingame[_16].xml).+ engine call to _G.CALifeUpdateManager__on_before_change_level (required!).+ engine call to inventory_upgrades.effect_upgrade_item (required!).- removed some unused testing game_object exports (is_explosive, is_script_zone, is_projector, is_missle, is_grenade, is_bottle, is_torch).+ added game_object:set_bone_visible(string bone_name,bool visibility,bool recursive).+ added game_object:bone_visible() bool.+ added game_object:get_luminocity() and game_object:get_luminocity_hemi().- removed game_object:is_actor_indoors() and is_npc_indoors replaced by above.+ added level.get_active_cam() and level.set_active_cam(number).= fixed game_object:has_upgrade(string).+ added game_object:install_upgrade(string).+ m_evaluator_name exposed outside DEBUG for better script logging.+ added FS():rescan_path(string) which toggles the flag to rescan the path when the game reloads which allows you to add new files and see the changes in-game without restarting application.
* [`0fe21c1`](../commit/0fe21c14296eeb2e222f079f2a94d236373625a7)New callbacks and more.* alife_storage_manager.cpp makes direct engine call to script alife_storage_manager.script to pass the save game filename..alife_storage_manager.CALifeStorageManager_save.alife_storage_manager.CALifeStorageManager_load.* smooth crouch fix.+ callback.weapon_zoom_in.+ callback.weapon_zoom_out.+ callback.weapon_jammed.+ game_object:get_artefact_health();.+ game_object:get_artefact_radiation();.+ game_object:get_artefact_satiety();.+ game_object:get_artefact_power();.+ game_object:get_artefact_bleeding();.+ game_object:set_artefact_health(float value);.+ game_object:set_artefact_radiation(float value);.+ game_object:set_artefact_satiety(float value);.+ game_object:set_artefact_power(float value);.+ game_object:set_artefact_bleeding(float value);.+ game_object:attach_vehicle(gameobject veh) *actor only*.+ game_object:detach_vehicle() *actor only*.+ game_object:force_set_position(vector3).
* [`dc0acae`](../commit/dc0acaeea8964b8c4b0ba794be6bf8c1ee40b787)= fix rpm for abakan cycle down.= fix level.get_target_dist to always return range even if there is no object at cursor.+ added level.get_target_element which should return bone id.
* [`d5947e8`](../commit/d5947e80c46467464a7f915f83401b98b135a30c)Add current path to the common include paths.This fixes IntelliSense in renderers code. (thanks @ForserX).Also replace backslashes with slashes..
* [`133af99`](../commit/133af996d0efcd56333afda9c445ea2eb618714c)Fix Lua error log output.Remove autoformatting tool typo. Thanks @ShokerStlk.
* [`396d846`](../commit/396d846bd38e5374e04af780c8765ee7bd40ae43)Fix luabind compilation.
* [`885ac4e`](../commit/885ac4e1c61240a699f7a3384ac2ce430b0538bf)Fix crash on actor death in multiplayer.https://github.com/OpenXRay/xray-16/issues/184.
* [`f1b08e2`](../commit/f1b08e29744d4c356b6f008b4d0d319bba482062)Fix crash when trying to sleep.Thanks @abramcumner, @ShokerStlk.
* [`5e5cf47`](../commit/5e5cf4754e7c993536741cd691a8eb993714b581)Fix crash when NPC trying to open the door.
* [`06d3263`](../commit/06d326327a9ef69c4bcacae5af52956fce42c071)Fixed build script again.Remove dir command usage.
* [`6f704f1`](../commit/6f704f1ab7ac4f3a81931c9e284d9e4517776c59)Fix for actor before death callback.
* [`c19ac81`](../commit/c19ac812f763982fc0e2b8254465f766bf99e687)Fix spamming of: Failed to find compiled list of textures..
* [`0b7065b`](../commit/0b7065b5d39b66b919180d4561ad4b9d5aa425e1)Whoops (Fix build script).platform == debug, configuration == x86.....facepalm...
* [`5f172c9`](../commit/5f172c997873720d844cbe96011cb0219798eb62)Debug runtime fixes.
* [`d690acc`](../commit/d690acc97c8ba882baa64b47d54c146d7c3e61be)Fix incorrect option for x64 Debug in xrEngine.vcxproj file..
* [`6f70821`](../commit/6f708213ef922c1dd7ba66a016951d6fc2b6824e)Memory leak fixes..
* [`b29b6c0`](../commit/b29b6c0ba93239640c395e99c8220cabdd0ecaa2)Project dependency fixes. Some vcxproj files cleanup. Dependency xrEngine.lib did not work..
* [`9e20b3f`](../commit/9e20b3f6cc31507044900e23781450c1596526ce)Don't build some projects.This includes Common, dummy, and plugins for 3DS Max, Maya and.Lightwave..This fixes x86 build on AppVeyor.
* [`038d860`](../commit/038d860f1deb77254e828099cee499e17340adea)Revert "Fix xrGame compilation".This reverts commit 623611f50b1aa269e6dc2020d424c66e7c6fd767..
* [`9c218b4`](../commit/9c218b40812af5e9f45b073a278e22a90eb2c82a)Fix serious issues with XRay::Module.1. Fix handle fills with trash on construction.2. Add new param dontUnload, which used for renderers to prevent RTTI.invalidation.(https://github.com/OpenXRay/xray-16/commit/fe7bc5f0d6aa340556769cc116783f02765448b3).
* [`623611f`](../commit/623611f50b1aa269e6dc2020d424c66e7c6fd767)Fix xrGame compilation.Was broken with 2039fc6c88f80ecb723348965a8d10a863a2365d.
* [`b7fe012`](../commit/b7fe012718c574d5e3d8748dca892a7d2c0969f6)Fix xrManagedApi build.
* [`58e998c`](../commit/58e998ce7a0d736ef9fd613b84101d05738a01e9)Fix xrWeatherEditor compilation.Can't compile because of namespace conflict.
* [`a475495`](../commit/a475495d06187a2e382511d61067fd44066db3a5)Fix submodules projects.Just don't want to create forks of these.
* [`e438703`](../commit/e438703944323fc8f285d607908dd1e1bf7166e3)Fix xrPostprocessEditor compilation.Configure solution and projects.
* [`13d2e01`](../commit/13d2e015e0ba15d1bebcb8f12cb632846c9a4103)Fix particles related crash.Just use lambda instead..
* [`f3e1f34`](../commit/f3e1f34cbf12a99a30970714b0b043be5575a64b)Fix physics bugs on x64.Thanks to Giperion.
* [`252a735`](../commit/252a73584fac154aaa70fba2ccec3aa4ca3be9d8)Refactor particles allocation.Particles crash fix from here:.https://github.com/ForserX/xray-oxygen/commit/d5731d3098b76c58d73f4c8e67bec891210b8bf6.
* [`e1a7760`](../commit/e1a77608f2262b99e55c832c44ea0c5b7a81af30)Fix random tips issue (Thanks to Alundaio).
* [`bfcbc43`](../commit/bfcbc431809936dfb7912c38110a17bcc1c19b83)Fix project files problems.Set BugTrap and xrNetServer target SDK to 10.0.14393.0 because with 8.1.SDK it cannot find winsock2.h.
* [`ff2fd49`](../commit/ff2fd49e5c365226d5b75cc97653a572d200ac69)Fix rtc compressor buffer overrun.Fix, say to me, how you are fixing this?.Thanks to Giperion.
* [`bcb242b`](../commit/bcb242b4f7351acc9a562d284f86c1d893aafefe)Fix compilation issues on VS 15.5 Preview.Several previous commits have been dropped.
* [`41431b5`](../commit/41431b580fa1145008ac983b4dd77bb5fdf3d028)= fix for on_actor_before_death callback to kill actor in the res/gamedata/scripts/bind_stalker.script.
* [`664fda4`](../commit/664fda4700d76db10187dce471123c54dd1ccee9)* fix npcs getting stuck in action_take_cover.* added a return to WeaponMagazined.cpp for when inventory_owner doesn't have active_item.
* [`ae9b838`](../commit/ae9b838f94c5cf4a7e0f1e05e7c86d8a4c179edf)Fix weapon hiding animation.Was wrecked when I merging commits.Also replace FALSE, TRUE and NULL with false, true and nullptr.
* [`513f918`](../commit/513f918766073d5fd2824723fee7490f567669ab)* fixed fast animation switches with GL.
* [`02e4b0f`](../commit/02e4b0f50015cb0819ff5f8652c3fca0f12ed02f)Fix bind_stalker.script codepage (mess to UTF-8).* changed log1 to log.
* [`294d821`](../commit/294d82113215bd9039105449bb8044b78ed7cd14)Fix x64 luabind problem.Just look at this... https://github.com/Xottab-DUTY/luabind-deboostified/commit/b820d7971756aa4eabbad8ed947010591a9eb2b5.
* [`62d44ea`](../commit/62d44ea89157e24121333c605a58b81d7add32db)Fix debug build.Renderers was broken with:.https://github.com/Xottab-DUTY/xray-16/commit/279a29d1493fb1028d6accce4a5e6406385cc52e.xrGame and xrEngine was broken with:.https://github.com/Xottab-DUTY/xray-16/commit/25aac47ba0315f3fa735aa7835da04a12e18066d.
* [`e073223`](../commit/e073223da29b74eb9bc659a5350de3cd878aefc1)* fix teleport_object.- removed jump_to_level; unnecessary.
* [`599df0e`](../commit/599df0efbfba7946639e8796dcfe4126f0a47c98)* Fix: values were not updated (silently skipped) when same key is encountered more than once..This is how std::map is designed..Also used more efficient C++11 std::map::emplace method instead of outdated std::pair::make_pair..Note that xxx.insert(mk_pair(v1,v2)) pattern is used extensively throughout solution so there is a good potential for other bug fixes/improvements.
* [`923466a`](../commit/923466ad462d59220baef48f2e2432dcfe4eec8b)* FIX: (bytes_need<=mSize) && vl_Count.
* [`63868c7`](../commit/63868c76e2ec1cc2fbcf0d7285ae31a531a05343)Fix for the "cannot find rank for" issue.If you can't find the rank, don't crash please.
* [`e270edf`](../commit/e270edfd21fdbb201dc43904495a29b4e0236f3f)[Bugfix] More correct way to fix camera glitching.In commit 0aab576 we have attempts to fix camera glitching when one of effectors finishes working. The root of glitches is effector's deletion in CCameraManager::ProcessCameraEffector. Cycle in CCameraManager::UpdateCamEffectors uses reverse iterator and doesn't expect that entry in the list would be removed. Due to specific behavior of reverse iterator it really points to the next element relative to element which it dereferenced to. So, when ProcessCameraEffector deletes currently dereferenced element, iterator automatically starts point to element before deleted one. But the UpdateCamEffectors doesn't know about it, and cycle changes iterator on next iteration. So, processing of one camera effect would be skipped in this moment..Changes in 0aab576 don't seems to be the best solution, because.1) vector is less suitable for situations where we are often want to add or remove random elements.2) Deletion of current effector in ProcessCameraEffector seems to be not safe. For example, we could have CCameraManager's childs with overridden ProcessCameraEffector method. They could be deadly surprised if pointer to current effector would start pointing to non-existent element..So, this commit:.1) Reverts changes from 0aab576.2) Removes effector's deletion from CCameraManager::ProcessCameraEffector; now the method returns false if it should be deleted, or true otherwise.3) Adds code for removing 'old' effectors to UpdateCamEffectors method..
* [`42ac33e`](../commit/42ac33e1a6d283ac5c12d07e0b6a48c8ffc0c408)Implementing more accurate way for weapon hiding fix.See previous commit for details.
* [`d243af2`](../commit/d243af2234dda3d6f63083be998b981cdd68632f)[Bugfix] quick changing of target slot restarts animation of hiding.Take weapon from automatic slot into hands. Press key to change slot to pistol's one. Then change slot to knife's one without waiting for changing completed. Hiding animation will be restarted. You can never change slot while you repeats such actions..
* [`8fb4797`](../commit/8fb4797aacce2bfc102b1df9d56b9ae5d9d8b344)[Bugfix] Incorrect zoom after attaching 'custom' scope to the weapon.When you attaches 'custom' scope to the weapon which has just been spawned, you could find that initial zoom of the scope is completely incorrect..The problem is that m_fRTZoomFactor field, which defines real currently used zoom, hasn't been updated after attaching scope..
* [`f2d6cb8`](../commit/f2d6cb88beb6cef1557d35228a00a7ba82b788f1)[Bugfix] Corrected zooming in/out command handler.If you bind zoom in/out commands to keys and then try to use zoom, you will find that zooming works incorrectly. Game would switch 2 zoomsteps per 1 keypress. It happens because the handler changes zoomstep twice: when you press the key and when you release it..Fix makes zoomstep changing only when key is pressed, not released..
* [`b4c412f`](../commit/b4c412f0f2fe9b5af5d0b66ad9b3b006d276241b)[Bugfix] incorrect ammotype changing fix.When you try to reload weapon but count of ammos in your inventory is not enought for full magazine, ammo's iconcould instantly change to an icon of next ammotype..Also the bug could lead to another kind of behavior. Take into your hands a weapon with not full mag and without ammo of current ammo type in the inventory. Start reload or changing ammotype and (without waiting until the action is finished) drop the weapon. Then take it back to the hands. The key for ammotype changing won't work..
* [`6cebfa2`](../commit/6cebfa2934933739a5f0c7a315b67a457199011e)[Bugfix] Removed flickering after game item usage.When you use eatable item (such as medkit) with pistol in actor's hands, you can see as used item flickers on the screen. It happens because the game drops used item from actor's inventory before removing it. Such bug seriously affects game experience when hud scheme for usable items (such as 'gwr_eatable.script') is installed..The fix is hiding dropped item, so you will never see it..
* [`5e59f8f`](../commit/5e59f8f09754b793f4fe7a28d3cab24c7edd6523)[Bugfix] Fix disappearing grenade.The way to reproduce:.1) Attach grenade launcher to the weapon.2) Switch to GL mode and reload GL.3) Switch back to bullets.4) Detach GL. GL would be spawned to the inventory, but loaded grenade would stay in the weapon..It happens because weapon has 2 magazines: for current active ammo and for secondary (inactive) ammo. So, you should force game to unload ammos from "GL's" mag..
* [`e9c867f`](../commit/e9c867f48893d6052c0d1f51c367fd7e741b7492)[Bugfix] Lookout feature starts working incorrectly if user tries to activate both lookouts simultaneously.The mstate_real activates both leaft and right lookout flags if user press keys simultaneously. Flags won't be clear until user releases both keys, so lookouts won't work properly..
* [`cc83e24`](../commit/cc83e24d9d540d3d59de5d40285382600adb9df6)[Bugfix] Detector holds active state after it was dropped.Steps to reproduce:.1) Take detector into your hands.2) Go to ruck, drop detector from your inventory.3) Close inventory and take dropped detector back..4) 1st attempt to activate it would be unsuccessful. Hiding sound will be played, but detector won't be shown..Reason - state has not "hidden" value when you drops detector..
* [`705040f`](../commit/705040f379317f54bc72b1fb1f683afc5311a13f)[Bugfix] Incorrect weapon weight calculation.1) Ammos in mag could have different types with different weight (especially for shotguns).2) When grenade is loaded into the weapon, it weight should increase..
* [`449c91a`](../commit/449c91a65ebcf5555f81fcfafc7a4c4b26206316)[Bugfix] Inversion of cartridges' order when switching to grenade mode.Ineffective and potentially buggy code changed to better one..
* [`33f0521`](../commit/33f0521550558e8b7784c4d359635974572f709a)[Bugfix] Crows fix.1) After crow's death (from actor's hit or blowout) it falls to ground. But after game save\load it 'resurrects'. The problem is that it flying in semi-dead state (health is 0, but state is Flying). When you hits it, Die() methot is not called (dead object can't die twice), so physics shell isn't created. Crow freezes  at the last point in the sky..2) Because of unitualized members flight of crows could be incorrect in some conditions..
* [`f97093b`](../commit/f97093b31bc069d7f7c6927a2c7feb99bb4ff6ba)Fix incorrect npc's memory loading..
* [`3ba633f`](../commit/3ba633fcff67162e154c4f32f62792635b9e7c74)Fix camera glitch when reloading or strafing.
* [`b47a3e9`](../commit/b47a3e98d76005724ff8c9bf96191175b2efcab4)Fix by SkyLoader: reload effector works not every time.
* [`0c34678`](../commit/0c346781a864809407ceacec3e7d22f7e7135aa2)HangingLamp fix by SkyLoader.Russian description: Данная проблема была в свое в ЛА еще в 2013 году, и.я очень долго не мог найти причину вылета, так как вылет каждый раз.ссылался на разные некорректные по его мнению объекты. Причем возникал.не всегда и можно было его поймать только при выходе из игры. Спустя.несколько месяцев чудом проблема была найдена. Оказывается, проблема.была в лампочках, которые включались и выключались скриптово. Игра.ловила крэш при 255 и более включении и выключении лампочки..
* [`e786556`](../commit/e78655668881f72f3eb3913b1d88463b55550dfe)Fix xrLC compilation.
* [`c8eae93`](../commit/c8eae93b2fe0b6303ad2e21d89cf744cddba56a4)Fix x64 issues.Thanks to Im-Dex..xrParticles problem:.https://github.com/Im-dex/xray-162/commit/8da28e52c043a98366d909eb18223dd59fd3e443.Collision detection issue:.https://github.com/Im-dex/xray-162/commit/cd40b5692da9ae178e6c35fe78da6c7c5ffc126d.
* [`011430b`](../commit/011430b96989b705afcf337e357e760b3c819cad)Code cleanup and warnings fixes.Thanks to Im-Dex.Something taken from commits.https://github.com/Im-dex/xray-162/commit/6632fece4c6cf56e6d7c679a3099106c61048ff4.https://github.com/Im-dex/xray-162/commit/62639aa6e1fee0b478fe2b523733f42eb3beffea.
* [`cc41976`](../commit/cc419761b307942c1f2bc037e06d0cd3c285ce32)Fix utils compilation.ETools no longer depends on ColorPicker.lib.xrSE_Factory is still broken.
* [`279a29d`](../commit/279a29d1493fb1028d6accce4a5e6406385cc52e)Fix renderers build on x64.
* [`db50007`](../commit/db50007e0617eae590efe5cc1fe109e1c1f00a21)Common compilation fixes.xrGame, xrAICore, xrNetServer, xrSound.
* [`b2dad67`](../commit/b2dad6737cb61ce9f4861bbbcb3c8b696ec4ca0b)xrCore: fix build on x64.
* [`512bed8`](../commit/512bed8a22809cc5337b397bc2223be1ed92d9a0)xrEngine: fix build on x64.
* [`1215cb3`](../commit/1215cb34052db36de5ccb3eda781cf552e4bdbdd)Fixed R3 compilation.Thanks to tamlin for dummy tester.
* [`5e7fd54`](../commit/5e7fd54b907934291dd7fb9f486def54bbbdc52c)The game is working! (Fix xrGame).Occasionally deleted sections broke the game =(.
* [`5e9115a`](../commit/5e9115a43893261ba8844017cc84994bf417c340)Fix R4 compilation!.R3 is still broken.
* [`2a78a45`](../commit/2a78a45251b3c9bf775191927d4d0f99cc624e90)Renderers: formatting fixes.
* [`1a0e3eb`](../commit/1a0e3ebb0694495411fff2fd104417dc3b440abe)Fix Crypto++ link.
* [`89cf211`](../commit/89cf2116832819ab7bd4c7c26c15a83bd9f1effc)The game is starting finally! (Main menu only for now).Fix xrGame compilation..Currently R3 and R4 are broken..
* [`56f23ab`](../commit/56f23ab6912d1f6a3f5f42c61b7b61d53e18b986)Fix incorrect min->vMin, max->vMax replacements.Uncomment bool bSelected because function wont work without it.
* [`2cef17b`](../commit/2cef17bbb4da2bf0985b6a947f88a80909d95691)Some fixes for xrSE_Factory.
* [`290e016`](../commit/290e0163581113cbade9baa714107c9e1cfabf7f)Project files compilation fixes.Forgotten dependency.
* [`81b5c81`](../commit/81b5c812dfdcbc5bf504b545928c7bf28f9627f7)Some project files compilation fixes.Get rid off BOOL in _fbox.h;.Use aliases instead of typedefs in _fbox.h.
* [`5975b4f`](../commit/5975b4f1c548c7f6cd89db58f158569f9be5cc57)Compilation fixes.Speedup xrGameSpy compilation..
* [`6ca6df8`](../commit/6ca6df857f29b74704cef4921509c2fc24955b78)Fix project files.
* [`8943eae`](../commit/8943eae03b61d8f1bddbd83ffe10d6334beebf4b)Fix for smart_cast.h - it can not use pragma once (but a normal include guard works - go figure)..
* [`7f6d671`](../commit/7f6d671db0e45790216268db791459fae2ef3b58)A few nothrow qualifiers added to shared_str helpers. Comments added about future fixes (tagged with "tamlin:").
* [`cd313f0`](../commit/cd313f038f0bf2efa74e1fa85808776a205f686e)Tiny documentation fix ("shift width" -> "indentation")..
* [`1159a06`](../commit/1159a06fb9cf276d934adddfb144062b295f95e3)Fix Max_Export_60 .lib dependency error (VS project only)..
* [`8ffff01`](../commit/8ffff0104eec5ace8523a73b0fe53db8305e8e00)Fix the way cximage is included in xrGame (VS project file only)..
* [`f27c0fb`](../commit/f27c0fbc4d0a8803fe010274af83d6917370ee75)Preprocessor fixes (#if DEBUG -> #ifdef DEBUG)..
* [`7f68ed6`](../commit/7f68ed697639b9815d2d51ebda3834c538751354)Fix a few broken tests for DEBUG preprocessor macro (#if -> #ifdef)..
* [`8dc6fdb`](../commit/8dc6fdb864292fed0bf68646d4e23c86a022101c)Misc header fixes..Add #pragma once, make headers more self-contained, a few ISO/POSIX.fixes (adding leading underscore to function names)..
* [`6e27c40`](../commit/6e27c40f490ab6b6bf8f506ce0f3e22957698b0c)Reduce and clean up compile-time dependencies. Fix lzo include path for xrGame Release build..
* [`e3cc304`](../commit/e3cc304483107be031b5a1e0fd05eb03ad58ea3b)Fix xrLC compilation, a bit tweaked Shader_xrLC.h.
* [`29ad349`](../commit/29ad34913f868e405ce74a500ce70266c09caead)Fix utils compilation (except xrLC), tweaked some files.Based on.https://github.com/Im-dex/xray-162/commit/00d150217ae6fdab6064159a4aa5438bb83de256.
* [`806d119`](../commit/806d119dee90ae800b1cfb4020b294e7fd7c0a36)Fix xrGamespy compilation.
* [`46c5c0d`](../commit/46c5c0d11d22dbd04c0072648319cf69864f972a)Fix CxImage compilation.
* [`af0a042`](../commit/af0a0421fa0f85dda2c88f95f64c26a644e42e2e)Fix VS2017 build.From commit.https://github.com/Im-dex/xray-162/commit/7c6d8f11c830e427760b4fb3280f3b2860200750.
* [`13c2eab`](../commit/13c2eab46416637f8f82228fcaad677104500681)Fix incorrect usage of #pragma warning.
* [`a18cbdf`](../commit/a18cbdfba78d5e0ef4a0876c5e5322c51c4ddbbd)Various PVS warning fixes.
* [`ae32637`](../commit/ae3263791cd832ee49b48dab089da558d8ba7b0f)Externals: Fix zlib project configuration..
* [`143f4c2`](../commit/143f4c28f44e8c18f1dc45e68ad0868929488d67)Fix LuaJIT project references..
* [`2716fcd`](../commit/2716fcd5362c199c4a9089e25848ae1ddf412b18)engine: Don't build editor projects..These are unmaintained, though they should probably be fixed up in the future..
* [`2f71569`](../commit/2f715691380f2259b70fed5ffc0445bd3037c7a9)Fix non-void function not returning a value.
* [`83a8881`](../commit/83a88812144ecb64d10ac882d54b72d5196ff861)Fix incorrect use of #pragma warning.
* [`8211280`](../commit/8211280bab5ecbb0658a849eedad1fc80edd3345)Fix xrSound wont compile on Debug configuration.
* [`de7a634`](../commit/de7a634c595308233606c9bf28700bd0ed0f9ed9)Fix xrSound wont compile on Debug configuration.Unexpected one! Sorry for this..+ Small include path fixes.
* [`3b50a64`](../commit/3b50a6407e43417a59921494d998f459d0012011)Fix xrWeatherEditor compilation and one bug.
* [`87fd7aa`](../commit/87fd7aa720fafc2b992d9fac4443f6d097d88d40)Fix compilation of xrWeatherEditor.Was broken with c96c2e4cc9fadf29c023464ba1885e7351d68943.Corresponding formatting fixes.
* [`2af4148`](../commit/2af4148f6c53acc93ece1fef14c67fe04590c96e)Fix incorrect virtual method overriding..Do not confuse with 52462dc08727e92535635397f5530a6f70c7166d.
* [`b5a4ce4`](../commit/b5a4ce44bcecb2940b7492b09b35646f5b38763a)Fix xrSound casings.
* [`8589126`](../commit/8589126e6047d95b44762f59ba08e59fd6c257fc)Stretched skyboxes and PVS-Studio bugfixes.
* [`b166e17`](../commit/b166e1714c147da1de1e10d1ca8e5f30eea0f4b5)Sky box stretch fix.From commit: avoitishin@84c7bde3d708f90a88912f3c4e45cbdf3b3450db.
* [`fb64ae3`](../commit/fb64ae3b3cc59308a23f8dd17d1d3dc857288cda)Fix some anomalies found with PVS-Studio (#140).
* [`d9e24a5`](../commit/d9e24a58ae3c796e1c650bcc386974f306ba4b42)Fix unknown char breaking compilation..
* [`a6639da`](../commit/a6639da9eae675d24bd536604a82ce8227920c28)Fixed VSync for all renderers. Thnx to avbaula..
* [`707e636`](../commit/707e6364389e5f24c18018ccef4d30180ecb4f50)Fixed incorrect checking for SP, which leads to wrong size of the progress line in the loading screen. Tnx to SkyLoader..
* [`e2f5ad9`](../commit/e2f5ad94594bc9918fd9db7a32bb484a6e71c0ca)Some fixes, mostly related to Lua..
* [`feac16b`](../commit/feac16b534569dda299bcf60305bbf725c784dc3)Fix for raii_guard being unable to print real error message..
* [`741031c`](../commit/741031c1617faf1749e908e201c08ed070a9b3d8)Replaced some broken "inherited::inherited" to direct class name. (fix undefined behavior in compiled code).Close issue https://github.com/OpenXRay/xray-16/issues/148.
* [`5c01f45`](../commit/5c01f453693bafb4af970972f7867a06ef9d398b)Fix lua-error log formation for Release build. It also print lua-stack traceback now..
* [`bbadd41`](../commit/bbadd416fb41fe0bf453daa4fa1f5c30dce1e578)Fix of duplicate lua-export for "set_smart_cover_target_idle function" function..
* [`e65a4bb`](../commit/e65a4bb5533fa4404c912bce70f61491078c8900)Fix access modifier offset.
* [`114458e`](../commit/114458e13c096431a36095bbd241d7b7ff000a55)Fixes only.
* [`c26574b`](../commit/c26574bae4198a76f73b8874269952e78d04abcc)fix path to luabind.lib in *_Dedicated conf.
* [`c5cbc9e`](../commit/c5cbc9e18f3c6df87303657923329f97ddfa60c5)CDestroyablePhysicsObject: Fix incorrect type passed to GameObject::e….
* [`32005e8`](../commit/32005e8e253ff084469ca19e405de2b2a35c4c90)CDestroyablePhysicsObject: Fix incorrect type passed to GameObject::eDeath callback.
* [`16af9bb`](../commit/16af9bb1f420fa676c0287be5c593aaf2c93f8c5)xrCore: Fix lzo include paths for Mixed and Release configurations..
* [`1548fd7`](../commit/1548fd796b5e73c66663d44b8d69eeb9fa990980)smart_cast: Fix Loki defines..
* [`da996ce`](../commit/da996ceb16357bc40af725426c0646584c948a36)Common/Platform: sys/utime.h include moved to Windows inl..Slash symbol fixed by the way..
* [`69c0be6`](../commit/69c0be69b1809a0a4b1156ca54698c9e234ab4cb)xrCore.h: Fixed rt_compressor include..
* [`64ef1d3`](../commit/64ef1d3aa629bb79337baeaa25848f6e86707930)xrServerEntities/smart_cast.h: Fixed case of loki/Typelist include..
* [`63faeba`](../commit/63faebac898fdf1c6224df745958e70307739884)Fix xrAICore compilation on VS2015 Update 2.
* [`a08ec76`](../commit/a08ec76ae82220145f14145c97033f96358e611c)xrWeatherEditor: fix invalid boost reference..
* [`e340e65`](../commit/e340e65b2f2c78f7a4542943320d53372549a5b3)fix xrAICore compilation.
* [`ac8d1ff`](../commit/ac8d1ff578119d7f068ede4b516af619a463ab38)fix path to lzo.
* [`3514203`](../commit/3514203723bba4c93eadcf5804a5907800ef4b2b)fix path to luabind.lib in *_Dedicated conf #129.
* [`92fe76e`](../commit/92fe76e99687a92a7fd68549f4a630cd1c6d5d13)fix path to luabind.lib in Debug_Dedicated conf.
* [`f01371c`](../commit/f01371cae1e094ed7638fac361feade8ac6c3587)lmodel: Fix s_material sampling..
* [`1c7e3a9`](../commit/1c7e3a90123d3602015e694f44bd590dc7cc506c)glHW: Fix incorrect enum being used in ClearDepthStencilView()..
* [`7694fd6`](../commit/7694fd69ecd3a64df0dab538047db13cfcbc5b1a)shaders: Fix typo in v_build iostruct..
* [`a1e13c8`](../commit/a1e13c8651e2af1f9106345e90a9c3a320e577ee)shaders: Fix various oversights in GLSL ports..
* [`c5c3e95`](../commit/c5c3e95f99b7761ff6740b4163cde5e3faa0e3f9)rgl: Fix assert..
* [`a42ae5e`](../commit/a42ae5e61751ad445af8b07c89e16514ae89f522)shaders: Fix shader compilation errors in GLSL ports..
* [`9d13453`](../commit/9d13453c879cb852709c7d340fe31a4ccacf826d)Fix memory leak in OGL render resource manager..
* [`2b2a60b`](../commit/2b2a60b0010b1fbc5c4bd98e0d0c283813d3daed)Fix memory leak in render resource managers..
* [`20c2e9b`](../commit/20c2e9bcab60895579992d0c6d24692b6e9bc0ae)Fix performance alert rendering..
* [`a543940`](../commit/a543940099d062dd4769ed2165cd833b5c2eceac)Fix R3/R4 compile shader name calculation..
* [`289238c`](../commit/289238c7235f3e021a98e95d25f49d79a19e9758)Fix R3/R4 compile shader name calculation..
* [`136963a`](../commit/136963aa55cb3e392a23b073df44ffe648cd6215)xrCore: Fix project file path case (common -> Common)..
* [`e8f39ef`](../commit/e8f39efeb2936b562de1c02246969362e31e3e01)Fix blurred text on r4.
* [`565455d`](../commit/565455dec046f2046257a6b0268789cbe8b712d4)Fix R4 availability misdetection..
* [`ad567b6`](../commit/ad567b6661cd63a8b0412bb6a61f9235d5c52fe1)Fix blurred text on r4.
* [`34df7f3`](../commit/34df7f39e99a9658b2a779020adfc32321eda6ee)Fix incorrect buffer size calculation. Close #111..
* [`b1c88c2`](../commit/b1c88c26b66308fa8ebef2978045360e6b04983f)xrbinprep.cmd: Fix BugTrap installation..
* [`fb0ac21`](../commit/fb0ac21d7e5ff3b3d4e10032d5e67784476ba3da)Fix unintended local hiding..
* [`bcdfc3d`](../commit/bcdfc3dcf11fc09dca7817b51d5b8af2ed8f8bc5)Fix bad mem_fill32 replacement..
* [`2669d99`](../commit/2669d999935d538bf88a370a3926c61b01c9c897)xrDebug: Fix conventions..
* [`e5e7600`](../commit/e5e760073f4776dfdb51d29541d42c31903969a8)Maya_Export_2008: Fix conformance in For loop scope (#104)..
* [`2b9d931`](../commit/2b9d931b1ccb4f1003151724b8b23bba84f458e4)Max_Material_60: Fix conformance in For loop scope (#104)..
* [`5f20a71`](../commit/5f20a71774685aaf8ce0dc851601a8328655e458)Max_Export_60: Fix conformance in For loop scope (#104)..
* [`4b9b4a8`](../commit/4b9b4a8943524fee6bbb462f735727814a537800)xrRender_R4: Fix conformance in For loop scope (#104)..
* [`d9f033d`](../commit/d9f033dd91d438f06a11af23ae97627818f436e8)xrRender_R3: Fix conformance in For loop scope (#104)..
* [`500fd00`](../commit/500fd0040e912aa2d066ec7f5ecc99fca2247f80)xrRender_R2: Fix conformance in For loop scope (#104)..
* [`019969c`](../commit/019969c68aa6996facd495c714513a3769870870)xrRender_GL: Fix conformance in For loop scope (#104)..
* [`bece46e`](../commit/bece46e8e5e4a3508e00276224faffc9f5fdfbd4)xrCore: Fix extra warnings..
* [`77167bb`](../commit/77167bb78be834eb051ee916da619aed0746b849)Fix plugins compilation..
* [`8d0873c`](../commit/8d0873c1b52ed8ffd679fd8eca40bfef15be66b3)xrScriptEngine: Fix C4456 warnings..
* [`80ea6bb`](../commit/80ea6bbb367d145e30de0a5450def58cfd436fc0)Fix signed/unsigned mismatch warnings..
* [`27172eb`](../commit/27172eb068fd4b45846f6a0d94336ddd29bd02ca)Fix loop variable type..
* [`63a4d37`](../commit/63a4d373f5a8a9d3c30ad9dd577b1b27ce30e4ae)Fix conventions..
* [`9855d87`](../commit/9855d871f5031334c54cf91281f10b74f187843a)xrGame: Fix conformance in For loop scope (#104)..
* [`92ef30e`](../commit/92ef30ed87fe315ba2b53c7bb7380b440b2d961e)xrDXT: Fix conformance in For loop scope (#104)..
* [`a934e66`](../commit/a934e66d771e0c4989768b9c5e4ca8e1cf941f75)xrAI: Fix conformance in For loop scope (#104)..
* [`ad729c8`](../commit/ad729c894a670a31e698217a8729e27eddd29ff2)xrLC: Fix conformance in For loop scope (#104)..
* [`e063be5`](../commit/e063be54753d2ce699c4f11c0d26af54b86d2b1b)xrEngine: Fix conformance in For loop scope (#104)..
* [`e61d3e9`](../commit/e61d3e9bbe4c05d02290a23b788760b2c70f1311)xrCore: Fix conformance in For loop scope (#104)..
* [`35bd837`](../commit/35bd837717cd9edc1bdc1dc870778a87a6efa5ab)xrCDB: Fix conformance in For loop scope (#104)..
* [`c1fee67`](../commit/c1fee6775ff60ef7697780b3fd419af01479a83d)Fix StackTraceInfo size constant types..
* [`c12aae9`](../commit/c12aae99ba1057092a16785f06b15a1d1eb030e0)Fix incorrect argument order in calls to xrDebug::error/backend..
* [`34ad8a8`](../commit/34ad8a8be76fb110523cef17a123f91debb42088)Fix null pointer dereference when running g_kill command in disconnected state..
* [`b28ce3b`](../commit/b28ce3b2a78044ca7c24159de0a7892ca2ea88e1)Fix render env setup..
* [`0af6e60`](../commit/0af6e60cfca7774133cb92153058b47f92cd8b7b)Fix release compilation (game only)..
* [`a4b56cd`](../commit/a4b56cdf576315b4fbe3e3cb2cac32ac61edfce6)CResourceManager: Fix vertex shader log prefix..
* [`476f078`](../commit/476f0784f8361ebebc449d27393c8141af58515e)Fix xrAI compilation..
* [`d7380e1`](../commit/d7380e1d1b6ccb46b6b1cae29d9c9e4617b088f8)EngineAPI: Make the OpenGL renderer the fourth renderer..This fixes the issue where the OpenGL renderer doesn't load.if the DX10/11 backends are not available..
* [`d1e50fb`](../commit/d1e50fbdc2b4c8fab6a10742cbfaf47b781b938c)LevelEditor: fixed includes and formatted code.
* [`b6efabb`](../commit/b6efabb3fd9a22f78a8118e1648896a342d03229)ECore: fixed includes and formatted code.
* [`3c91dd5`](../commit/3c91dd5740d443347c3b7bc138c319d0e88a2611)ActorEditor: fixed includes and formatted code.
* [`5b9162d`](../commit/5b9162d2c183376322d36064274ec2dc19742d6e)PPEditor: fixed includes and formatted code.+ add stdafx missing in project file.
* [`2fbddc4`](../commit/2fbddc48a1eec4307f748f6e6ddbfae31bbd59fd)ParticleEditor: fixed includes and formatted code.
* [`8506993`](../commit/85069935326d5c15e47d2ff6591cb50c2314e418)ShaderEditor: fixed includes and formatted code.
* [`a149793`](../commit/a149793f8bb55568f7d5eda51f520605c42020af)xrEProps: fixed includes and formatted code.
* [`7ee425c`](../commit/7ee425c2388479a123bad7141980aeaee6996e68)Some fixes for Borland project files.
* [`24ac9fa`](../commit/24ac9fa75cea5b27be7ceb8498a77bfb94cd745a)Fixed issues with projects for editors.+ deleted empty .todo file.
* [`7efe143`](../commit/7efe143728e86ef9ee72cf0fe5cd5e2e8b37033c)src/Common/object_type_traits.h: Some templates reimplemented via stl..Fixed compilation with gcc..
* [`ca185f4`](../commit/ca185f4c60a23ff584e8f92b4faae6911bac271c)shaders: Fix dumb shader..
* [`c471388`](../commit/c47138885da23ac3609fad63fd2efcdc35c172c3)shaders: Fix iostructs typo..
* [`99a5494`](../commit/99a5494cb2d57b04f089ac61e340ee8214fa5d1c)CRender: Fix stack corruption..
* [`a5e6472`](../commit/a5e6472b4702ae877d40ebc9bf1aa9929429d8fd)CBackend: Fix stackoverflow crash..
* [`b4ea6da`](../commit/b4ea6da1a968a672ee584229bc4dad4444681c71)Fix hierarchy of lua-exported classes..New luabind performs automatic cast to most derived class, which causes crash.when trying to call parent class function from lua..
* [`4bbb6d8`](../commit/4bbb6d88a1a7eb55e5eb3105f4ff4850a7031a83)xrRenderPC_GL: Fix compilation again..
* [`79c6868`](../commit/79c6868e1d2cb2b53163519a05a334c162b3b4b8)QueryHelper: Fix R2 enum..
* [`6ef385f`](../commit/6ef385ff0b4d9741bc78eed99e47699e700c6c4a)xrRenderPC_GL: Fix compilation..
* [`009378b`](../commit/009378b6ecd4edcdb210fe7a306b862be430b63f)xrRenderPC_GL: Fix blender implementation..
* [`d0b9aff`](../commit/d0b9aff2f024080527c8b7b154ed47fe8bc39908)ColorMapManager: Fix OpenGL implementation..
* [`cb308c1`](../commit/cb308c1a83aacac49cd3586b6005627353a0c549)xrCore: g_pauseMngr variable refactored to function..g_pauseMngr constructor calls reserve() on m_timers member, which requires.dynamic memory allocation, which triggers xrMemory initialization..The point is that xrMemory relies on command line arguments, which we.*can not* extract from main argc/argv pair, because g_pauseMngr constructor.executed before main()..With g_pauseMngr being a function, we delay the manager construction to the.first function call, which fixes the issue..
* [`1f9c0ff`](../commit/1f9c0fface39b12e9de899a60299a5cf49335d97)xrCore/Animation/Envelope: Fixed "Behaviors" read..
* [`94d6ba2`](../commit/94d6ba28178398b41a07eac8d61a6e0c158d2ad2)xrCore/xrstring.cpp: Fixed g_pStringContainer definition..The var is not extern here..
* [`c89dadc`](../commit/c89dadce77be1ba05bb68e7bed99bdb394b93c99)xrCore/ModuleLookup.cpp: Fixed LoadLibrary call..Use LoadLibraryA instead of LoadLibrary so we.1) Call an out-of-namespace function instead of calling macro,.2) Use ANSI version of LoadLibrary, as argument is const char *..
* [`56f85cc`](../commit/56f85cc0154856fc27d6d14a75f844143106eea5)Fix missing return in CScriptCallbackEx<void>::operator()..
* [`e3be056`](../commit/e3be056aded60b33feaa13864cb008f4fa4e53a3)Interfaces: Fix implementations..
* [`d62c8e8`](../commit/d62c8e80e8084085d2e5d78c4e147fed4199ecfd)R_DStreams: Fix type casts..
* [`97d304d`](../commit/97d304dbf495511d15decc30a04a4d99b8c78493)R_constant_table: Fix parse() implementation signature..
* [`62600b4`](../commit/62600b4b79ce35460597d7fd9a2aaab494e76281)rgl: Fix texture_load prototype..
* [`afda831`](../commit/afda831f2a1a78a91f1ebe1012387d8f56f65ee5)Configuration fixes.
* [`380336f`](../commit/380336fd09a3a11393057a77e5c39cc7c438e9a7)Fix xrbinup script, adjust directory structure for game binaries..
* [`319cd86`](../commit/319cd867e5a557358859525d755b466df53494a2)Fix plugin compilation..
* [`fcbf437`](../commit/fcbf4376c4a313986fd8e45174232db63f9b5266)xrPhysics: fix last '3rd party' occurance..
* [`15da50a`](../commit/15da50ac84bf3ec347e2eb8bcfe7d83bd2d08ec2)xrPhysics: fix ODE include paths..
* [`b1c35af`](../commit/b1c35afcde722f1486c2e584bc311497b2ae32b0)CRender: Fix shader_compile() error handling..
* [`e7baf08`](../commit/e7baf08c24795ca4e54a260ad69f1cfb4703a0a7)xrCDB: fix inconsistent /GM..
* [`7d8d1ee`](../commit/7d8d1eebd9dd7de483b705bf536aa78a196dd6d8)Fix luabind dll file name casing..
* [`29e38f5`](../commit/29e38f530f0105e8b1efa37df58fe205309674bd)rgl: Fixup header..
* [`7048f0a`](../commit/7048f0ab769fa156ac20c80882736cee605c262c)Small fixes.
* [`4dc7572`](../commit/4dc757295a26b7b3f373b616aa55f8655515d6aa)Fixed invalid name of exported script function (thanks to AVO).From commit:.avoitishin@00e48d5.
* [`c1e7171`](../commit/c1e71715d355a512be31aee7547cde7328ab4eb7)xrServerEntities/smart_cast_impl0: Fixed include.
* [`c6387d7`](../commit/c6387d7272e9b770a6c8ab0e3cb966a6a72a27a6)Remove ".dll" suffix from LoadModule calls. Close #78..
* [`9b789e6`](../commit/9b789e69890afee2944bf6b58a2173fe340b3aff)Remove ".dll" suffix from LoadModule calls. #78.
* [`c9d84c1`](../commit/c9d84c1c76039280b0c532cb3ecc683713357eb7)xrCore/xrString.cpp: Fixed memory allocation on 64 bit archs..
* [`30b64b5`](../commit/30b64b5d32ee11e7fa6262d810c1a4a9916fdfd4)xrCore/Threading/Lock: Fixed code style..Sorry for the noise..
* [`9ea58fc`](../commit/9ea58fc24816a68fb989b0638f6737479e61ba52)xrCore/Threading/Lock: Fixed isLocked()..bool isLocked was been not enough for recursive mutex..We need to use integer, so one Leave() would not make.isLocked() == false, if there was previous unpaired Enter() call..
* [`16dba88`](../commit/16dba8828ff5ee3fc8d54f98db99e8d9b6e73116)Fix conventions..
* [`e6c0300`](../commit/e6c0300d43fda16292755cfd6109af5548b05ff3)Lock: fix incorrect lock flag setup..
* [`7651718`](../commit/76517184db251704f642ac558c48d7e7a986b46f)Fix invalid smart casts..
* [`586a3a1`](../commit/586a3a1326595b7c106daf89bb5ae66d1cee775b)xrCore/LocatorAPI_auth.cpp: Fixed out-of-scope variable usage..
* [`8c7bd75`](../commit/8c7bd752cf6033e5f92f6c972ece3f173f5b9554)xrCore/FS (IReader): Fixed close() compilation..There was a deletion call xr_delete(this) and xr_delete() tries to.set passed argument (this) to NULL, or accept a pointer to const,.which is not the case either..Used the same thing, as in other close() methods:.introduced variable self, which is passed to xr_delete()..
* [`0cd19f0`](../commit/0cd19f0ee64e140802ad23559f61f4d84d2e473a)Fixed include and dependency.Fixed include (missing path to xrCore in xrD3D9-Null) and dependency.(You need build xrLCUtil before building xrLC_Light).
* [`f4b1a84`](../commit/f4b1a84d232f1c65c8bec62ce96a5e7df85e0930)Fix nonstandard type conversion..
* [`51cffa4`](../commit/51cffa4717c1fb04422fcadb9faeae0b82e4b561)xrCore/Containers/AssociativeVector.hpp: Fixed compilation with gcc..Removed default arguments from template specialization..Error: AssociativeVector.hpp:122 default argument given for a template.parameter after previous specification at AssociativeVector.hpp:51..
* [`5a01b05`](../commit/5a01b05f2a75ffbaf4ef6fc6b63d8d442cae0c13)xrCDB: Fixed includes..
* [`7ed68e9`](../commit/7ed68e9e60cf506d39811177472fc26748c2c6f7)Layers: Fixed includes..
* [`a30082a`](../commit/a30082ae646c3474221db1536413afbe93df045f)xrEngine: Fixed includes..
* [`d0238ab`](../commit/d0238ab3b1010ecc5cec3ccd1e7481482e0547dc)xrEngine/Feel_Touch.cpp: Fixed out-of-loop variable usage..
* [`6f21860`](../commit/6f21860159cf5d6c7d49508f4adfa5732195d9dc)xrEngine/CameraManager.cpp: Fixed out-of-loop variable usage..
* [`44f0435`](../commit/44f0435044f3b704ad8322473dbc9fe6dd049e5b)xrEngine/GameFont.cpp: Fixed out-of-loop variable usage..
* [`8560904`](../commit/85609044d6c74a39a1a90b96c2e2fd597109e971)xrCore/Threading/Lock.hpp: Fixed warning on weird symbol..How this happend?.
* [`bfd8375`](../commit/bfd8375a352a7f728f9a1d4be2fa94ae7f051f7e)xrGame/HUDTarget: Fixed compilation..
* [`8150b0d`](../commit/8150b0d872bb8e5840dff9289798ee8b3115f7b8)xrCore/_color.h: Fixed compiler warning about bitwise ops usage..
* [`21eb73a`](../commit/21eb73aff2993a6093c0a932371331ea3a096905)Fix missing D3DXRenderBase.h references..
* [`a0d570a`](../commit/a0d570a310c609c5064ef3c8a04205a5bc29dcfb)IGameFont: Fix non-interface class linkage warning..
* [`32a0bba`](../commit/32a0bbadfc5084ccf7218b31e455c1045f64ff71)Fix incorrect virtual function implementation..
* [`6c88838`](../commit/6c88838acf5532bda435a32ab999aeba5b3e693e)xrServerEntities/xrServer_Objects_Abstract: Fixed include..
* [`23bd8e8`](../commit/23bd8e8d4eea96274b39945750ff0cd5a20ac654)xrEngine/xrSheduler: 1000i64 -> 1000ul (fixed compilation with gcc)..
* [`bf9f3d1`](../commit/bf9f3d116a81604ba834ce041ba4e0bd296fe731)Fix xrCore/Crypto include paths case..
* [`41cc060`](../commit/41cc06088272675550eeac0a4651c003882c5f8c)Fix typo in CLevelGraph debug draw..
* [`2618421`](../commit/261842187eb42e1c567d6d66285f621fc9dab775)Include/xrRender/FactoryPtr.h: Fixed compilation with GCC..
* [`3f65531`](../commit/3f655315e5e55f7803f4fd7254fd73c8e248e1f3)xrCore/_sphere: Fixed compilation..
* [`6f95867`](../commit/6f9586791d81c3163f66860f7e015ef18b351c9f)xrCore/vector: Fixed definitions for Borland..
* [`8838d5a`](../commit/8838d5a0a2623071f7d2ab4065f960b4fad347ee)xrCore/_obb: Fixed compilation..
* [`4a5d60a`](../commit/4a5d60a2efe2ea8734b2645fc9d985709ff162c7)xrCore/xr_trims: Fixed compilation..
* [`752f904`](../commit/752f904eb8919c52a96543192733f094d8e6e65e)xrCore/intrusive_ptr: Fixed compilation with GCC..
* [`1c3900f`](../commit/1c3900f7e0768ad5f18bc2af63c1b88c87742d33)xrCore/xr_resource: Fixed compilation with GCC..
* [`13d9838`](../commit/13d9838ca45d345e68a32df575b2883be74b05a0)utils/ctool/PPMTrain: Fixed printf() usage..
* [`3a73156`](../commit/3a7315662c6cf535df5c55257fc378973b7eaf3d)utils/ctool: Fixed compilation (added missing parenthesis)..
* [`6f3dbc0`](../commit/6f3dbc056a114db6fc392a749c247fbcf48f76f0)xrCore/_rect.h: Fixed compilation..
* [`5c88705`](../commit/5c88705d8de7e710eebce6664dd6183efd58faa6)xrCore/fbox.h: Fixed compilation..
* [`ced76e0`](../commit/ced76e086febeda176436e0e957cbdf6467aef03)xrCore/Model: Fixed cross-initialization..There is "goto RESTART_MODEL" before the Successor allocation..
* [`705dbc5`](../commit/705dbc591781cfa292efa5956e4731d63db57b5e)xrCore/stl_extensions: Fixed ptrdiff_t namespace..
* [`020ca15`](../commit/020ca150d88b4355e30d592823ae1d0fbc1a21cd)xrCore/matrix33: Fixed overlapped argument and type names..
* [`32706b9`](../commit/32706b9ddfe363371428a693484df6ec05a55e96)Fix xrManagedApi target framework version..
* [`09c8acb`](../commit/09c8acb066e3ff2e984bde39e605241846b9b273)Fix inconsistent linkage issue..
* [`d48d4f0`](../commit/d48d4f026633aadb2cef2eaee49ee24705b45fea)Fix CObjectList performance alert..
* [`90a9f54`](../commit/90a9f544edfcc8ae7dd0a1e8afc102532385dba7)Fix bullet manager time factor rounding..
* [`1c83229`](../commit/1c83229639b07193e8012fc4f8698d23813f4b24)Fix performance alert variable argument list formatting..
* [`827a6dc`](../commit/827a6dc5462dd9d15c7cc5e8c5ff033c9c1a6087)Fix primary/secondary thread synchronization..
* [`5defbb4`](../commit/5defbb44c15fe8cd204e88a20aab1060f7328d7c)Various fixes in xrD3D9-Null.
* [`5d81cdd`](../commit/5d81cddff2beaf6461d202ba3970497ec6422eaf)Fixed headers inclusion in xrD3D9-Null (bad header names / non-use of the pch).
* [`e02a849`](../commit/e02a84939110308416f6399c2d7f8a8beaab5fcd)Fix ColorPicker anchors..
* [`e37f743`](../commit/e37f74328b712334a1195cb4a0453991e2243cf8)Fix typo..
* [`d3e7ae1`](../commit/d3e7ae10a53869544cdbd445edd464d37ab1ecdb)Fix missing project files..
* [`52462dc`](../commit/52462dc08727e92535635397f5530a6f70c7166d)Fix incorrect virtual method overriding..
* [`16abad0`](../commit/16abad085766a974d255eb4b0c3986a659234181)Fix missing headers in xrWeatherEditor..
* [`15573dc`](../commit/15573dc3282b8aab8dded516799e139d12098158)Add missing constructor and fix access modifiers..
* [`f1b95cf`](../commit/f1b95cfede09635c9582056ddd51cf07169d3eda)Fix include path..
* [`67d5d8e`](../commit/67d5d8e610f5a9209f52ebee759b75ffd4980233)Fix weather editor DLL root namespace..
* [`d0c105f`](../commit/d0c105f24da591a7fc1f738faeed4e3fb24e54b1)Fix ColorPicker Value setter..
* [`6151bb2`](../commit/6151bb2162047f58cc6b0a9d1cfc404d9e706a07)Fix NumericSlider initializaton..
* [`70691cb`](../commit/70691cbd2633f2a2601210c4a47dd53c6b413854)Fix typo..
* [`42480e4`](../commit/42480e497193cc4e42205a8ffaa2a04fdcaf0406)Fix xrSdkControls intermediate path..
* [`2b2d0a3`](../commit/2b2d0a303fbf4b5555f2e792e4b53e5e62d35f4b)Fix whitespace conventions..
* [`5ee7d8b`](../commit/5ee7d8bea7538001b65e3e912d2d2583f179d210)Fix potential crash in CUILines::GetColorFromText..
* [`1cad4a9`](../commit/1cad4a9f5d08c3cda9693b7698b3b4f86403ee4f)Fix typo in texture loader messages..
* [`1ef11cf`](../commit/1ef11cfaf60f469231e2c786c949fc43c0881ae2)Fix crash (buffer overflow) when command line length exceeds 511..
* [`dba871d`](../commit/dba871d6a931b23cec33f5dee0929a74ccb4a9c7)Fix "! tab named [1] doesnt exist" error..
* [`99de510`](../commit/99de510152c3414de42b3fa07b316835e9095d25)Fix potential buffer overflow in xrGameSpyServer::OnMessage..
* [`43536dc`](../commit/43536dce6d536855caf133d8b73043edaa373443)Fix potential stack overflow in CRender::LoadBuffers (R3)..
* [`a5525d2`](../commit/a5525d26063703cab7b12c0c7723e8c7456bf084)Fix potential stack overflow in CRender::LoadBuffers..
* [`ed73dea`](../commit/ed73deaea4fbe39842bddca3c4f18461776305ff)Fix comparing values of different enum types in dxUIRender::StartPrimitive..
* [`6747a19`](../commit/6747a1971ac622ba095908a6c164c1dd41786551)Fix broken initialization in VertexCache default constructor..
* [`fea2c63`](../commit/fea2c63213abc2eca8f1f77a8fe9074391824061)Fix potential out-of-bounds read in CPHShell::ResetCallbacksRecursive..
* [`ce3ef3b`](../commit/ce3ef3bbc490abc33a419a65a4c17dad7f91923f)Revert bugfix 9f4d1017a70606ec51a6773542f0344ecceb7d0c (false alarm)..
* [`e8d6c17`](../commit/e8d6c17238f07acb87afd7086029731f10b3278f)Fix incorrect format string in INetLog::FlushLog..
* [`9f4d101`](../commit/9f4d1017a70606ec51a6773542f0344ecceb7d0c)Fix bug in compute_build_id function (months is set incorrectly)..
* [`c611d5f`](../commit/c611d5f872113615cdb3d80bbc11374b70670f0d)Fix potential stack overflow in CEnvironment::load_weather_effects..
* [`2055b8d`](../commit/2055b8dfe201eeb1a5ef2bd7a56c4b85368465c3)Fix potential stack overflow in CEnvironment::load_weathers..
* [`976b434`](../commit/976b434850bc0723d1887a845aa6a12020d9a99e)Fix potential stack overflow in CConsole::add_internal_cmds..
* [`7dc1f10`](../commit/7dc1f1053f27bf7b93b8f2105b7b4f10356a05b6)Fix potential stack overflow in CConsole::DrawBackgrounds..
* [`08a7396`](../commit/08a73960b8c77f011b643b074d7bef4cc1b3ae45)Fix mixed up arguments in call to xrSASH::OnConsoleInvalidSyntax..
* [`d00065b`](../commit/d00065bdfa28b4ff27c40c9e348e898e0e24f750)Fix potential stack overflow in editor::environment::weathers::manager::load..
* [`0f8835f`](../commit/0f8835fc28bc2ab42a56ff6473b86626baa5a935)Fix invalid state verification in SBoneShape::Valid (copy-pasted bug)..
* [`3a788d0`](../commit/3a788d060033f84e09aca05f3729869d07b9f4a4)Fix incorrect argument in call to xrDebug::fatal..
* [`ebcc62b`](../commit/ebcc62bff9d33fba29f655533f2ffd2c3bbe2036)Fix incorrect format string in smem_container::dump..
* [`2aa3eb1`](../commit/2aa3eb1418fbbb1de4b2b83b093380cfee6a767c)Fix incorrect format string in str_container_impl::dump..
* [`878cec4`](../commit/878cec44dabbec055ef42c27a1e2a1b463758762)Fix incorrect argument in call to Msg()..
* [`16b05f0`](../commit/16b05f02a49cd3e0c7c8d3b95ec0864d56324515)Fix conventions and cleanup..
* [`7d053dc`](../commit/7d053dc96ce2831bbd8a7d82a070b1b420b35571)Fix potential stack frame corruption in CConsole::ExecuteCommand. Close #11..
* [`6515431`](../commit/6515431b44d0ea3cc75fe19580620a4da2a9b9b7)Fix xrbinup path existance checks..
* [`631fadd`](../commit/631fadd34191bd16354419c994c016b0d01dc276)Fix bug related to removing inactual statics in CUIGameCustom::OnFrame..
* [`144788e`](../commit/144788e2fe8ce8982906e4dd1433d286baab78a1)Fix conventions..
* [`021f1ad`](../commit/021f1ad06b78530cb9aff19fe04ac029c832c229)Fixed dependence of xrDO_Light on xrCDB.In order to build successfully without running building twice, add depedency for xrDO_Light..And for contributors, please, upgrade to VS 2013 Update 3..
* [`e1f1afe`](../commit/e1f1afe12cd9d59edda1ee3efb9fe97a6e962ac8)Fix misplaced weather buttons in MP voting dialog..
* [`aa4df06`](../commit/aa4df067bd58894fdf07627f9d426a374fac27ac)Add title in build.txt, fix formatting..
* [`12cebe5`](../commit/12cebe51eb286a2e934df9c527a5ec70de9890eb)Fix ingame cursor position in windowed mode..
* [`dc3a09a`](../commit/dc3a09aadbea62b86e25a67edd5f4725855410b1)Fix DX11 shader reflection problem. Close #8..
* [`909e261`](../commit/909e2611a14c2c6df9f2c9a25d48f7a28e14df46)Fixed Max_Export_60 Library include directory for BugTrap..
* [`3057e08`](../commit/3057e08df310af5a58a5290a3c1d605527a9bdf5)Fixed formatting in tasks.txt for my tasks..
* [`3957e88`](../commit/3957e883a20353bcbfdc2469941dc7d2059ff74a)Fix typo..
* [`9a05150`](../commit/9a051509531af1a26b2b6e5da0b7d8845b0b68e1)Fix LightWave and 3DS Max exporters compilation issues. Close #7..
* [`8030188`](../commit/803018845935c9ec617c174b99b9712cb375a7c0)Fixed paths and names for compiling. Don't forget to correctly set path var XRAY_16X_LIBS to libs folder(to nitrocaster's zipped libs folder)..If it fails yours installation's compilation proccess, revert it or optimize for it..
* [`4110873`](../commit/41108730d086571131f65460c0df8694daeb622d)Fix DXT output paths..
* [`c05c0a5`](../commit/c05c0a5749aef92d9fca0c498a8fbcf1a3a1960f)Fix conventions and update tasks..
* [`2d152f8`](../commit/2d152f8f2954af7bc78a4544bd641437e1cb8ec9)Fix incorrect depth stencil initialization in dx10StateUtils::ValidateState..
* [`42fbd81`](../commit/42fbd81af6215865aca811b20de04b54bee20c73)Fix lights_hanging_lamp and lights_signal_light class names. Close #4..
* [`b5fa8cd`](../commit/b5fa8cdab0c9e46602eb6df6e4df8c0979bc2eec)Migrate to VS2013 (read extended desc)..+ Update solution, projects and code for VS2013.+ Fix xrMemory::mem_usage (reference impl crashes or falls into infinite loop).+ Remove STLPort and related code.+ Remove original 3rd party libraries.
* [`b6d5aa8`](../commit/b6d5aa82a1645a0bcdc91d31bf906bc169658859)Fix gitignore files..
* [`2aa83a3`](../commit/2aa83a3f62b496aa9313879eb0c4d28379000749)Add task and fix formatting..
* [`f40adea`](../commit/f40adeac3c53d55843d3cee613e4a2acd814a5b0)Add task and fix formatting..

## Features
* [`24fdd22`](../commit/24fdd220421da04013535556b4676d5a74783d45)xrGame: add SDL headers for Ansel.
* [`aa15fbd`](../commit/aa15fbdb2d418491d79b953d6b0033e88a31251b)xrGame: add *.cxx files in cmake.
* [`de56328`](../commit/de563283bb7488ed531184af665c464d4d9345a6)xrCDB,CMake: add forgoten define.
* [`d844267`](../commit/d844267269acb76d6f95c4fc0aa651b659237230)Add file that is needed for debub build..to satisfy linker in xrGame/console_commands.cpp.o: In function `CCC_DebugFonts::Execute(char const*)'.
* [`a8a3863`](../commit/a8a3863c715a03ad572a86625302f9031a491f0a)Add symbol for inlining in debug mode..
* [`2c61115`](../commit/2c61115ef2cc998675d34804b137bfe70de8b236)Refactoring: code simplified, comments added..
* [`b49e03a`](../commit/b49e03ac21e66d5468a81ada1e6f0d716ae55a7b)add asserts.
* [`b4add92`](../commit/b4add92543fa8640dbac79e77034349906b4e092)xrCore: add platform name to log output.
* [`4885545`](../commit/4885545d2f1bb998ec4ebdf708ed9cf1cecf113d)xrGameSpy, GameSpy: added to linux build.
* [`7beea77`](../commit/7beea771c42c7ba366e184cc494bcd1b6cfba1ba)xrScriptEngine: add debug defines under comment.
* [`f574c10`](../commit/f574c10958d0470725080d5cef9036692437832a)add -fvisibility=hidden to CMake.
* [`0df6ce5`](../commit/0df6ce56d0e51a870fa05b0020770ecc743144eb)Add AnselSDK.
* [`378e69f`](../commit/378e69f4663a0b5d9a85b939f0251c7381fabdd5)OpenGL: added shaders: model_env_lq, wmark, base_lplanes, model_def_lplanes. Seems that's all.
* [`cb49699`](../commit/cb4969970c9ac1837bd87f7cc9b934e75f59f8c5)OpenGL: added shaders: water, waterd, lmape, vert, lod, accum_emissivel, model_distort.
* [`7eedf5b`](../commit/7eedf5b0ac4c580185785d123d12edd4cb8be231)added xrDelegate.
* [`3708534`](../commit/3708534e5e29d893c3689d9e4963663f10d93137)added xrDelegate.
* [`89393a9`](../commit/89393a97099c543b8596679e576c0f234c681395)xrRenderDX10/dx10SH_RT.cpp: cleanup.Also I've added a TODO there...
* [`aaf3df8`](../commit/aaf3df8464c08c96036bc215c8f19552ea29f023)Added new console commands: set_weather, r__sunshafts_intensity.
* [`920b85e`](../commit/920b85e047d869bb6ff48db6532e13c6c53653e8)add doxygen by Zegeri and other stuff.
* [`8e95702`](../commit/8e9570204f7382bbc9e30167bbaf6ef9d77198b0)xr_3da: add sample run shell script by a1batross.
* [`7a5a669`](../commit/7a5a669f884354d6ec6871ba0e0faa5ed0600344)Added ReSharper caches to .gitignore.
* [`1ec7971`](../commit/1ec7971423d7ecf55ffd8400cc62ff917e9a2603)add doxygen by Zegeri.
* [`92c55bb`](../commit/92c55bbbd95d2ffca814a280444571c26e474896)xrUICore: Add xr_install in cmake.
* [`cc2203c`](../commit/cc2203c75d0e2872f14ca67596c5eb205f99f142)xrCore: add to CMake getting git branch and revision for log output.
* [`1b5bf40`](../commit/1b5bf403bd1f760bb5bc82570b4a6a837cf77c20)xrGame: add initialize library while dll loading under linux.
* [`c4efd92`](../commit/c4efd920a03b01f6d177349737db1e1234ba2308)xrRenderPC_GL: Add platform-specific delimiter to shader path.
* [`587c66c`](../commit/587c66c14609e6e2419333c2fc7d639f578d808e)Added new console commands: set_weather, r__sunshafts_intensity.
* [`88193f6`](../commit/88193f6994de5c0d1b4432adffc60162514afdc8)xrNetServer: add new project to linux build.
* [`4f57ece`](../commit/4f57ece92c881f4472eedb0469b20023595ccee5)xr_3da: add sample run shell script. Install it with binaries..
* [`a22e204`](../commit/a22e20459e48892d308cd6ce45fb3b00e15ec005)cmake: add xr_install where it's needed.
* [`de200eb`](../commit/de200eba03cfb8b2e177c30dd4e9a06b1ff3967e)cmake: set skip rpath on build stage, add easy install wrapper.
* [`6fa5530`](../commit/6fa5530ca8db255e1311c9e4ebfa47f21530739d)xrRenderDX10/dx10HW.cpp: Added one more format support for backbuffer.Add comments...
* [`822b350`](../commit/822b35027ebbcc850b566acafb18a9d2b54063c8)Added ReSharper caches to .gitignore.
* [`a453e22`](../commit/a453e22cdb8bdc3ad45eec6f27725c1e6391a4e8)add -pipe flag to CXX.
* [`d9988e3`](../commit/d9988e349fcfb462446ebf18470518236d5a02f9)Add doxyfile for the documentation generator doxygen.
* [`be54d04`](../commit/be54d0434933ed29049451e1cde53a4b4bbf9a20)Added ShaderResourceTraits to xrRender_R1-R2 project files.
* [`c653fc4`](../commit/c653fc49669840bb5981d4ebe0a403037f7fda19)add GLEW to build dependencies in cmake and doc.
* [`62e6899`](../commit/62e6899e91951f1c08e9a9a31ae637cd8023b22b)Add libglew-dev to travis config.
* [`42a0784`](../commit/42a07840f905f75c2167d2d3906b02695edf5350)Common: add some DX3D types for render.
* [`fdc6fc5`](../commit/fdc6fc50b7ce292036928ecb0137451b8048e0bb)Revert "Revert "Added xrUICore project. Some ui files moved to xrUICore"".This reverts commit 0b24d96e206ff60739079e0998193fb3c27f7e27..
* [`c35b909`](../commit/c35b90944e5214c88fe57de2e4fa60574c63867f)xrGame.vcxproj: added forgotten file to the project.xrGame/ui/UILoadingScreen.cpp: cosmetic changes.
* [`e05f7bd`](../commit/e05f7bde23a632055e09f1ca7c1bca8c1a750e7c)Avoid conflicting definitions with cximage and add include folder.When DEBUG is on, ximajpg imports some xrCore headers..
* [`373d997`](../commit/373d997f94c1dfac99bc730df9f1e3964cab1b99)Do not pass a pointer to an temporary IReader in CInifile.Address of an rvalue may not be taken..
* [`47ec343`](../commit/47ec343b597d3fc4b19e7508099a7f8279693741)add x86 Linux build to travis.
* [`a66bfbf`](../commit/a66bfbf366837b2c76308e11a69cc769f8c7ee66)DOC: add another make command.
* [`757523c`](../commit/757523c3b309eebad9bbb5130c6d4003260f354e)add more cmake options to build-linux.txt.
* [`0fe4d3e`](../commit/0fe4d3ec741cb5b02d4fb86736d6e56fd0134ac1)Add -Wno-attributes to CXX flags.
* [`d4e58e1`](../commit/d4e58e12943d0f0fa5fdcf41d1a8bc29bfe23f89)Add cotire module to cmake to create precompiled headers.
* [`f058208`](../commit/f058208370be23ff7271210aec10cfe5a2cfedc6)CMAKE: add error message if you are trying to build engine with gcc version less then 7.0.
* [`90d4a1d`](../commit/90d4a1d3a331250e240198758a414f901439753e)Add a 3 arguments overload of strncpy_s.
* [`f1852c8`](../commit/f1852c84bbef0597ac000a2aaa693e78ea18817e)Replace ambiguous include."#include "StdAfx.h"" would include a different file depending on the.target -xrGame and xrPhysics- at that stage of the build. Removing it.must be followed by the addition of some includes in xrCore to make the.compiler happy..
* [`3fdf11d`](../commit/3fdf11d551deb8159cb1f67aa78c316d3c3d2080)xrGame: Add missing external libraries to CMakeLists.
* [`4de9a86`](../commit/4de9a867b85aa233c451f548a33d14b621ff586a)xrAICore: Add missing template keyword.
* [`0b24d96`](../commit/0b24d96e206ff60739079e0998193fb3c27f7e27)Revert "Added xrUICore project. Some ui files moved to xrUICore".This reverts commit 94acc9ac7eb3bdde02345ea1c5982b198c28ee09..
* [`94acc9a`](../commit/94acc9ac7eb3bdde02345ea1c5982b198c28ee09)Added xrUICore project. Some ui files moved to xrUICore.
* [`b77d0a1`](../commit/b77d0a14de47671ad90e7f51f21fb3901ce26dfb)Added Steam COP fsgame.ltx.It has long been clear that it is necessary to change the original.appdata folder. So I'll just use original file from Steam version of the.Game..
* [`a63651a`](../commit/a63651a852f5023e66a419e32585e0c0c12dc68d)Added Codacy badge.
* [`4c4fad6`](../commit/4c4fad62078a69f3418965eba4ada009e8bea890)xrRender_R4: added support for creation with feature level from 9.1 to 11.1.
* [`aa02792`](../commit/aa027929dbff7c4c1c3adf9b8244c4d4e9845d47)xrRenderR1-R2: added USE_DX9 define.
* [`9971980`](../commit/99719804d29e8f90a98316f025706ccfb60118c0)xrCore: add print stack trace in linux.
* [`2152c23`](../commit/2152c230e8a1fad6a8fddc7f9ad2a973518461b4)xrCore: add run-time replacement for linux-specific path separator.
* [`a5eb38d`](../commit/a5eb38d3773ef4eb5a65dbb60c70dbd715c6da11)xrGame: add missing typename for linux build.
* [`d560068`](../commit/d560068c627081823c7885de3c1605c2b7860388)linux build: add MSDN COM __interface replacement.
* [`1dfaaaa`](../commit/1dfaaaa1ec1fe85cd3b6facee407d2ed80e53a1b)Linux build: add SDL2 includes for build on gentoo-based distrs.
* [`33d1643`](../commit/33d164396bfe2f164dbda09c110da17565b65f0b)add dirty hack for linux build in howto build-linux.txt.
* [`3dd448d`](../commit/3dd448d46c01a322408633f71dc182b4bdd4e7cb)Update CMake build config. Add dependencies: FreeImage, LockFile, OpenAL, TBB.
* [`9d9b1e7`](../commit/9d9b1e770f30bf20d591420418ca7668a33d56c7)travis: add dirty hack for linux build.
* [`3233456`](../commit/32334560110c48505ce64e0bc08c1e99a0760fa1)CMake: add CMAKE_BUILD_TYPE for properly linkage.
* [`f1085c2`](../commit/f1085c210adfcd4471896ef6d24894aa55d98a1e)xrCore: remove unused include from CMakeLists.txt.xrEngine: hide network calls under defines.xrPhysics: add nesessary cpp in CMakeLists.txt, add include.
* [`bd7e4dc`](../commit/bd7e4dc668ef34325e03e26e74ba620b6a4175ef)xrMiscMath: add to linux build.
* [`f78a965`](../commit/f78a9659a7b8c67cc04c28c217e8f46a1db200fb)Added shaders..
* [`cce3580`](../commit/cce3580792c7994f3a692c825b007c4c4af2605d)xrCore/_std_extensions.h: added missing va_end().Formatting, placed xr_strcpy and xr_strcat together.
* [`0ef92b0`](../commit/0ef92b083e1e8e98c3a8e3f5dba7b7e2ec257734)xrGame, xrEngine: add mouse key handle.
* [`00f0983`](../commit/00f0983d187d5261cb9bd49480cd04c1511ded15)xrEngine: add initial mouse support via SDL2.
* [`daf3890`](../commit/daf38906fd5e8e55b0810eab9d53f403f8f14cc0)xrCore/_std_extensions.h: added missing va_end().Formatting, placed xr_strcpy and xr_strcat together.
* [`886de2b`](../commit/886de2be7a47629c3624c737fea7c85ca031a9af)Added Steam COP ui_mm_opt_main.script.Added Steam COP rain_patch_normal_new.ps.Plus added newly created *_msaa and *_nomsaa variants.
* [`76e3db6`](../commit/76e3db6a9610ada1ae93bcc6bfdcf13888d6fbaf)xrGame/xrServer.cpp: added XXX and uncommented pragma todo.
* [`b267c2f`](../commit/b267c2f3293a101d68e9babbd263382d908260c2)AppVeyor: add NuGet restore & cache.
* [`d379a0a`](../commit/d379a0ad59ce0cb1d72fa6b9fae0d059b67a2116)xrGame, xrEngine: add mouse key handle.
* [`ddf9da8`](../commit/ddf9da85e400a4efefa38a93d13f1cec27f7e1ef)xrEngine: add initial mouse support via SDL2.
* [`a826f66`](../commit/a826f66876a568582621be1ff44545478d4410ba)Add cmake files for Linux build.
* [`bdd8107`](../commit/bdd8107e76b59bd674d1486ff110d8637d29de9a)Add cmake files from repo q4a/xray-16, branch linux. Authors: Ilya Orlov (eagleivg) and Aleksey Komarov (q4a).
* [`0e906ba`](../commit/0e906baf6c0dc649e67d477c4f287ecb82d0ea79)translate russian comments, addition rename sound.h to Sound.h.
* [`8cdddef`](../commit/8cdddefc52b51c569bd3bad9d6fc145b2d97aee0)Add some original R1 shaders (1.6.0.2).
* [`2aad79a`](../commit/2aad79ae658503f7e08ba84ba82448bf99cc03c9)Add basic config for travis build system.
* [`4fd8b11`](../commit/4fd8b112113119065166f81eb39c2a592cf8395a)add travis build status to readme file.
* [`0b21571`](../commit/0b21571d1b25c31908fee611e2a03c1c16ce9834)add basic config for travis build system.
* [`b6cbf2b`](../commit/b6cbf2b363e3e7f016a6558da487c509e58525df)update linux build instructions, add 2 required Find*.cmake.
* [`ae9eb44`](../commit/ae9eb4435ae8376e19498dbb6a1881ba3d5fdf33)xrAICore: forgot add to cmake.
* [`d739e18`](../commit/d739e1839b2ef101c0c0d180c6480276f15e4e7a)xrQSlim: add forgoten CMakeLists.txt.
* [`ce6164a`](../commit/ce6164accc699a4842a244fb27f1c59423237119)xrGame: Added new features stubs for UIProgressBar.
* [`e56f2e8`](../commit/e56f2e8db3464db92ae4cedb5e5dd42fa9be8d89)xrQSlim: added to linux build.
* [`95c0f3b`](../commit/95c0f3b3fd54fa768402029545b82f19cf229ae7)add ccache to Travis-CI.
* [`f323618`](../commit/f323618c5272a5bd69f3198016a0c5384aefa365)Add using ccache in Linux build if installed.
* [`aad0793`](../commit/aad079330703d5f7fa9bde749fcc05d2f5b2ada1)Added new advanced video and gameplay options:.FXAA, Grass details radius, shadow map size, DX10.1 usage,.Loading stages and Always active.Also added currently commented G-Buffer optimization and A-Test.smoothing (Translation does not fit with the current UI size).
* [`7e4400a`](../commit/7e4400a57addd9780eeb171ffca423522464056d)Added Steam COP video and gameplay settings scripts.
* [`145667f`](../commit/145667fc57eab6cd84c8db0577dc1ec55cdebc0b)Added Steam COP mp_buy_menu.xml.
* [`f75889c`](../commit/f75889cdbc28024f7b72bf78bdfe25a6412ca022)xrCore/xrMemory.h: allocate additional 16 bytes of memory for RELEASE.This will increase memory consumption a bit but I hope this should make.it more stable....Well, will see if that's true..
* [`9f011fd`](../commit/9f011fdc2ed40050338be53d5c0364f86afdcc64)add libcrypto++ to Travis.
* [`ceb58e7`](../commit/ceb58e75e79cbb607b07d9ad6c3d113f96c4cc58)xrParticles: add to Linux build.
* [`fc132b6`](../commit/fc132b66e0ea244315a69e5d46b193f3c2682f75)xrLCUtil: add to Linux build.xrPhysics: remove forgoten debug from cmake.
* [`6c6475a`](../commit/6c6475acd9eefbcba431d21e9cddc8aa12044358)xrPhysics: add to Linux build.
* [`fbf7987`](../commit/fbf7987ab1cfe5b08d5b0c0a120d5f3d8f04e60e)Common: remove warning for Linux build.ODE: replace fpclassify on std:fpclassify.xrCore: add define XRCORE_EXPORTS, copy _fpclass replacement from ODE.
* [`f08461a`](../commit/f08461af7f42478f3a3b6564079fa8fefb280956)add info about status MSVC and MinGW build.
* [`c163d32`](../commit/c163d32926790de0c2cbb9e627e4a0b4f058eb1b)add LanguageStandard=stdcpp17 to all vcxproj, except editors, Externals and plugins.
* [`1cdaa52`](../commit/1cdaa526b666d7c87c1c1279669f8f0152e26425)add LanguageStandard=stdcpp14 to all vcxproj, except editors, Externals and plugins.
* [`17a8575`](../commit/17a85755a0261e6dc8429ebf0961f6fde4a8a1c6)add info about xrCore.so after build.
* [`edfb052`](../commit/edfb052c8dc3422bb4f8b7a81ed12d81198a583e)xrSound: add to Linux build.
* [`84782a2`](../commit/84782a254cbb0c63cbd0aacf57bc0fb40dc55b9d)ODE: add to Linux build.
* [`9a4697b`](../commit/9a4697b24fae5fca72c92ef5112aa859dcfdab89)xrCore: add missed include to CMakeLists.txt.
* [`45aeea4`](../commit/45aeea493023632a3cc558cc4007c67acf2778dd)xrScriptEngine: add linux build.
* [`0d7cdb6`](../commit/0d7cdb64c96fb9407a828c535492ccee624e1393)xrCDB: added to cmake.
* [`f94da38`](../commit/f94da387c0cc69ce8db9f29d4e2feeb9207d5fec)ODE: Added ODE_API from ODE 0.6.
* [`c79e4ed`](../commit/c79e4ed8402b9b3e1df07dc83601db06b1c71fd8)Added documentation from ODE 0.6.
* [`077478d`](../commit/077478d3d38ebd3eaf89162f15fc83a2fd8538f7)xrAPI: added to CMake linux build.
* [`94a7f80`](../commit/94a7f80efac409cf5944a426eecd3062d8841c76)add linux branch to travis.
* [`6189ed7`](../commit/6189ed70f59493c7994fcd8015eac830dff51169)add configuration and platform like in upstream, but build_script is still peculiar. Part 2.
* [`75f1ac2`](../commit/75f1ac285146a02dc1e4d58d421dde88b8bc964e)add configuration and platform like in upstream, but build_script is still peculiar.
* [`fce8af4`](../commit/fce8af4ca319f6dfe6fa78b35440df8021f2b872)add xrbuild.cmd to msvc building. Part 7.
* [`34b44e3`](../commit/34b44e37e449af6407d5c91bc7d036e0203a158f)add xrbuild.cmd to msvc building. Part 6.
* [`e8d57f7`](../commit/e8d57f7d96a385228281cfd76de0957f43840c7e)add xrbuild.cmd to msvc building. Part 5.
* [`32b8128`](../commit/32b81288b8843732adf327925fc2d526ed00b6ff)add xrbuild.cmd to msvc building. Part 4.
* [`2923a35`](../commit/2923a35fc05bf5ca445687cdec6cd150e5322893)add xrbuild.cmd to msvc building. Part 3.
* [`a2cba9f`](../commit/a2cba9f2b5286ad5ca7ee85f9d529121b3935d12)add xrbuild.cmd to msvc building. Part 2.
* [`51e4b92`](../commit/51e4b92a8ff5bcaed1b2df64a892e53bbf06ac70)add xrbuild.cmd to msvc building.
* [`b5b2b75`](../commit/b5b2b756b6f9d604468ea43805f6aaeebf4e74ca)xrEngine/pure.h: optimization.Removed unused flags.Made first Add() method to be constexpr.r-value is used now for second Add() method.
* [`66abe27`](../commit/66abe2751b3b9d9fe3ce0b1a7189e5fcde786cd5)Add lua51-dev (.dll, .lib and include files) for installation with lua51.
* [`e56350a`](../commit/e56350a6a4a304215d82e840dfb2d3dedcc8ee64)Add lua installation .cmd for appveyor.
* [`91064e0`](../commit/91064e00a04020799b2ae9bdcff9eebede71727f)xrCore: add Linux implementation InterlockedExchange to ppmd_compressor.
* [`d7447ef`](../commit/d7447ef853720c117b6f987b1e2d41b91be88998)Common: added defines utime for Linux build.xrCore: hidden under define functions of file dialogs.
* [`01429ea`](../commit/01429ea7cb118326689f03902292170b6d349f3a)add new appveyor config for VC and mingw.
* [`a3a13e3`](../commit/a3a13e3270c42676ed1182cdd09b41d193ebb242)add instructions: Debug/Run from Visual Studio.
* [`4373504`](../commit/43735047f861f7a10d9f3bfe43f719743c9f5ea7)Added new scheduler item type to natvis.
* [`99b1e2b`](../commit/99b1e2b843bf464222a88b83c2e54f8313ee56ab)Added Shader type to natvis.
* [`0165c40`](../commit/0165c40db8258c523c8c1f2a49d192397dba99a1)xrServerEntities\xrServer_Object_Base.cpp: added XXX.
* [`1dbd731`](../commit/1dbd731d2426059a0d41e612458ddd265920ec8c)add linux compatibility level to xrCore/cpuid.cpp. Some parts taken from 0xBADEAFFE/xray-16, some from stackoverflow.com.
* [`f6c9aed`](../commit/f6c9aed400c84dd233725886a22d0e65f3713834)add export CXX="g++-7" to travis.
* [`94a2f70`](../commit/94a2f7046ab9597fd16ab08ec8fa15d94c71b97a)Add Main Menu Options layout (source: xpatch_02).
* [`2b1c947`](../commit/2b1c947c37e6f71b318cd52f7587f48f2669d05d)add 1st .travis.yml file for Linux/GCC-7.
* [`e90204d`](../commit/e90204d9ff63a6129e2e94878f47b54fc2f6c05d)xrRender_R1: Added MT details and HOM processing from R2.+5 FPS when enabled.
* [`6674821`](../commit/6674821f525affdc870918a799093c24b4b5adb2)xrGame/ai/monsters/monster_enemy_memory.cpp: added XXX.
* [`3823d95`](../commit/3823d9569647057c97209bbf1c5f23fc4d44a055)Add Find*.cmake files, update build instructions for Linux, add current Linux status.
* [`6eacc19`](../commit/6eacc19a129b6f754ef127a7318698f646c5eb7c)Added parallelism to computing covers.
* [`9a6a86b`](../commit/9a6a86b702b6e2c29e6ad54c3178742076b8f521)Added parallelism to computing covers.
* [`bc9171d`](../commit/bc9171d979461d6fed8c8f90a24d85d5333df46b)WIP: Added multithreaded scheduler.Not used right now.
* [`ffacfca`](../commit/ffacfca387e3ae1cc8f292d2603b3d3c239abf84)Add original R3/R4 shader: ssao.ps.
* [`ba30686`](../commit/ba30686eaa5d19a27011338dba9b99c157f557ac)xrCore/LocatorAPI.cpp: ignore .pdb, .ipdb and .iobj.Add three more types to natvis.
* [`65a779b`](../commit/65a779b1409190195005e6fc2ae663fb86e5e8ec)Add CAI_Stalker type to natvis.
* [`8e9480a`](../commit/8e9480ac9f2f65f48534336b382cceb5f6aae211)Add CSheduler::Item type to natvis.
* [`614a4ba`](../commit/614a4ba326efbbb647bbc61cc55e9330a642315c)Add types debug helper.Thanks @Giperionn.
* [`e47ed69`](../commit/e47ed695c8623cd1e87cea38522bf6d0bb5d6e82)xrEngine/device.h: renamed ***_saved -> ***Saved.And added new saved objects.Layers/xrRender/DetailManager.cpp: removed unused View_old.
* [`3d65f4a`](../commit/3d65f4ac7f2e66157fcf8284646f8788d0ce7384)Add stub scripts for callbacks.
* [`56e829e`](../commit/56e829e8232ef0d6901a1e0ec02b5e16c534f1a3)xrGame/Level_bullet_manager_firetrace.cpp: Add XXX.
* [`0016360`](../commit/0016360e7b84841562e1044112d2e193cf15db26)Opps, forgot to add files into the commit.
* [`c17c456`](../commit/c17c456d692246ee57a93a4793f6ecea80cdb6ba)Add xrEditor project stub.
* [`fc57908`](../commit/fc579082b9f044bcbfabcffdfe3c77354ec6c0a5)xrECore: new forms added.New forms:.- WindowMain.- WindowView.- WindowSplash.- WindowLog.New files:.ELog.h/cpp.UI_MainCommand.h/cpp.Token.h moved to Core folder.Other minor changes.
* [`f2a6a3d`](../commit/f2a6a3dd1be2d88fa9412c1b4fc061fea7d92867)xrSdkControls: add TreeView control.
* [`5abd566`](../commit/5abd566668f2b092c1775b7f0d8eb0f586be8bec)Add some work on timeBeginPeriod..
* [`a598ee0`](../commit/a598ee076bfa23485402dcea9154def95f4880ef)Adds a synchronization to the stack tracing methods..
* [`1a43dbb`](../commit/1a43dbbb14369dd08aa5d7e25663012ef6daf228)xrScriptEngine: dump lua state only with -luadumpstate cmd key.Added LUA_TNIL case for LogVariable().
* [`7250cdd`](../commit/7250cddcb32d002de69cf17809442f829944646c)Add Steam COP shader effects_wallmarks.s.
* [`e5ac190`](../commit/e5ac190f42b0b86a2e436d0d665001831c95fa44)xrEProps: add PropertiesList, ItemList and SelectItem forms stubs.Set minimal size for TextEdit.
* [`f251384`](../commit/f2513840a6f14a6d803b27f07907ee7335e53ba6)xrEProps: add TextEdit form stub.
* [`899da7b`](../commit/899da7b259a0824bd621121314097c25a8a6bae2)Addition to the previous commit..
* [`f23abf1`](../commit/f23abf1fe4d0b222cb24c68687a209b84340add1)xrEProps: NumericVector seems to be ported. Needs testing.Add C++Builder-specific code ShaderFunction (just as a template).
* [`df2fe9d`](../commit/df2fe9dbbb9a99c43434190873fad7a5d15f56f2)xrEProps: Add ShaderFunction form stub.
* [`68cbfb5`](../commit/68cbfb5fd259a5ec441a8109a7ae93a56ed6e880)Add NumericSpinner to xrSdkControls.
* [`dc9517f`](../commit/dc9517fb0e074d0e9695ca6281b08fa2802bf2e5)Addition for the last commit..
* [`496a8f1`](../commit/496a8f16522d28edd10dc8541729bc973d7deab0)Addition to previous commit.
* [`189cd74`](../commit/189cd7467b934e8f4cd84c557922af0e1f153ef0)Add some more helper functions and use it..
* [`2faae09`](../commit/2faae094daec2c75e8dde365d4089f92a7b8fdf4)Add small debug stuff for DirectX..
* [`4bbf48f`](../commit/4bbf48f5ed435a139aa646d4cc7f8f9a71ffb970)Add Steam CoP _g.script.
* [`7d4dcfc`](../commit/7d4dcfc8e4fdefa2118fecd70e183951520fecf1)Update DockPanel Suite.Add VS2015 theme.
* [`ecf83b1`](../commit/ecf83b1a12068d1dcad216491bce440617902aa1)Part 3 of replacing memory menager. Add and use precompiled tbb..
* [`f8adcd5`](../commit/f8adcd5dccca42b33b4f3cac618eeb20456d16b7)Add glslang submodule.
* [`7a9e2c3`](../commit/7a9e2c3babdd2dee0ca69ef18c9a47d4ea465ca2)A few 'constexpr' and 'noexcept' added to some obvious places..
* [`9409e25`](../commit/9409e2549989109e3a5064c91ebc63b801e53cea)Add files required to play.
* [`6e357bf`](../commit/6e357bf0d6b43613dbb30afc098f5b3b25f72b95)Added alife_storage_manager.script.
* [`f868531`](../commit/f86853109d81bf8b0c6a03b381b4f4856654ab3c)Added ui_st_other.xml from Steam COP.Only Russian and English.
* [`d711d59`](../commit/d711d590f1d257142d7ceb1e31e2db96c887f441)Add XXX.
* [`1bd9349`](../commit/1bd9349807798e2d5f026818d34a7d24a6f53473)Added FXAA for xrRender_R3(DX10).
* [`380b85b`](../commit/380b85b206b376bdd87eceb58346927da6c07664)Added FXAA for xrRender_R4(DX11).Acked-by: Alexey Baula <alexeybaula@gmail.com>.
* [`04b2050`](../commit/04b2050a0f53307835f82eb1c0ce8f6f810708d5)Small refactoring. Comment out unused code. Remove unused files from vcxproj. Add some doc..
* [`03e0948`](../commit/03e094894b1553986ea72d05aa105f704e0749ca)Added new startup keys for engine:.-nosplash - removes the splash screen at engine launch..-splashnotop - allow to hide the splash screen by another window.
* [`a9420a8`](../commit/a9420a836445bcc79091054be9eb9d61b27e41d9)Windowed mode now act like borderless by default. (fullscreen in windowed mode is now possible).Removed startup key from engine: -no_dialog_header.Added new startup key for engine: -draw_borders >>> draw window name\borders and system buttons.
* [`842ba40`](../commit/842ba4069cc0a9d288890cb49558c2fc11369b31)Add Intel TBB.
* [`7a1bb10`](../commit/7a1bb1016175b648d0ff6cd7ac01133c873fbfb6)Add XXX.Set unique pointers to nullptr instead of calling close(). They will.automatically call it..
* [`e99bd9b`](../commit/e99bd9b70e2a768cd3fe12be4a3d2ab427b86f2e)Add gli submodule.
* [`2af3568`](../commit/2af35680e4db626c0d7cfb62bbb35186e91ef891)Add glew from Armada651 repository.
* [`85a35db`](../commit/85a35dbd2f1d95dc2681f4856b7408ea4f9d3852)Add files from OpenGL render by Armada.
* [`1bfc3d2`](../commit/1bfc3d2ad0590abaf7fb12fa45deba601244f677)Add OpenGL shaders by Armada651.
* [`bc09520`](../commit/bc09520b6f526bc6d43659157c604537a2d598a2)Add constructors for xr_token.
* [`c1a83c5`](../commit/c1a83c512069def78702d9c80f6104a002b1f724)Add some projects to build..
* [`917cf8c`](../commit/917cf8cc7dcbd0cdaed8fdf165a977abc8fa7015)Cleanup xrEngine project.Also add describing comment to editor_environment_manager_properties.cpp.
* [`0f83581`](../commit/0f83581892c971f03dd243931a6823afbe157c8a)xr_stack refactoring:.Added XXX.Used size_type for size() instead of u32.Added two new functions.
* [`15d57b5`](../commit/15d57b5f9a72faec604d5afb2826b62a3622b027)Add x64 configurations for editors.
* [`c108f5a`](../commit/c108f5ae9893eab905f1c393f47e53201d4ce492)WIP of xrAI and xrSE_Factory. Added the ability to use an external scripting engine for xrSE_Factory. Need testing..
* [`7a5216c`](../commit/7a5216ce2a7f7c27ea65c363f68183ef9621d6a4)WIP of xrAI and xrSE_Factory. AdditionalIncludeDirectories reorganization and PreprocessorDefinitions cleanup..
* [`b62d302`](../commit/b62d302dcc016e3f0ec4dcffbc5948c1490a8d13)WIP of xrAI and xrSE_Factory. Remove unused options. Add and correct help. Small changes..
* [`810d0ee`](../commit/810d0ee28ef2f610deb19e86db52f2f85a44135e)Delete unused header and add new line for xrAICore..
* [`7d6629b`](../commit/7d6629b52dd6a52d0aeb1f9d7bf6427446ff2af9)Custom AdditionalIncludeDirectories do not needed for xrAICore..
* [`3c95c3f`](../commit/3c95c3f86cad261e109c41bd20517ac7618063e6)+ added set_restrictor_type and get_restrictor_type game_object methods ex..anom:set_restrictor_type(4).anom:get_restrictor_type().--[[.eDefaultRestrictorTypeNone = u8(0),.eDefaultRestrictorTypeOut  = u8(1),.eDefaultRestrictorTypeIn   = u8(2),.eRestrictorTypeNone                = u8(3),.eRestrictorTypeIn                  = u8(4),.eRestrictorTypeOut                 = u8(5),.--]].
* [`e95b567`](../commit/e95b56751346b1bd391ba1182dc70fa51f3e7019)+ added ai_die_in_anomaly via space_restrictor.cpp.
* [`15edbfd`](../commit/15edbfd994be41667d975b6883d8fea9c9e36aef)+ add new game_object exports:.u32 get_spatial_type() -- get alife object flags.set_spatial_type(u32)  -- set alife object flags.iterate_feel_touch(funct) ex. obj:iterate_feel_touch(func)  -- passes ID as param to a given lua function.
* [`986f036`](../commit/986f036a6df87950e4e76294db275b202d5919b3)~ Changed in-game text color for Neutral to yellow.+ Added game_object:set_character_icon(texture_name).
* [`6aa30b9`](../commit/6aa30b9103cbbfed54d0c78602a0cd940e11fae7)Move Platform.hpp inclusion into Common.hpp.Except xrLC_LightStab.h.Add XXX to CommonImportExport.inl.
* [`246fba2`](../commit/246fba225cb091687dbc30f3c10b77c70af92bc8)xrCore: Add GetBuildConfiguration() function.It allows you to get the build configuration.Also show the project name in log instead of 'xrCore'.
* [`8eff473`](../commit/8eff473dc18d0ecdd98ba02fde88a1f0ac7edd64)Replace iterator for cycles with range-based for.Add XXX in xrGame/UIDragDropListEx.cpp.
* [`2748b74`](../commit/2748b7480de1e77cac94317c4eb9096f493d1b64)+ Added cut-content AmebaZone.+ Added ZS_AMEBA and ZS_NGRAV class registrator ids.
* [`afa17f0`](../commit/afa17f083bb6fee56aa0c145fa3e50ff92a7d9fd)+ added new exported game_object methods for weapons:.set_ammo_type(u8 ammo_type).get_ammo_count_for_type(u8 ammo_type).has_ammo_type(u8 ammo_type).get_weapon_substate().get_main_weapon_type()  -- deals with ef_main_weapon_type.set_main_weapon_type(u16 type).get_weapon_type() -- deals with ef_weapon_type.set_weapon_type(u16 type).
* [`9b6a6db`](../commit/9b6a6db05ab795b8b3fe800df6b05fa94267eec4)+ new game object exports.phantom_set_enemy.is_on_belt.item_on_belt.belt_count.get_actor_max_weight.set_actor_max_weight.get_actor_max_walk_weight.set_actor_max_walk_weight.get_additional_max_weight.set_additional_max_weight.get_additional_max_walk_weight.set_additional_max_walk_weight.get_total_weight.weight.get_actor_jump_speed.set_actor_jump_speed.get_actor_sprint_koef.set_actor_sprint_koef.get_actor_run_coef.set_actor_run_coef.get_actor_runback_coef.set_actor_runback_coef.+ ray_pick class export.* console command snd_cache_size upper limit increased to 64.
* [`eba6916`](../commit/eba6916343689388da9dec7a09a11a9ad736daa5)= res/gamedata/configs/misc/items.ltx added the new fields with defaults:.;New fields.use_condition                            = false.max_uses                                 = 1.remove_after_use                         = true.empty_weight                             = 0.1.allow_repair                             = false.
* [`88c0d7d`](../commit/88c0d7d9f60f745962907868a95ff3707bc0717d)Add Steam COP items.ltx.
* [`f64b76a`](../commit/f64b76a0cc1d1e2e535ca9281e725115cd810100)Add Mixed configuration to build script.
* [`afc85df`](../commit/afc85df16d413efd695e5a02880843ad938ba21b)Added functionality for multiple item usage.You can now have items with multiple uses, with proper display using.progress bars and all of the bells and whistles..
* [`f59ae37`](../commit/f59ae374a6112916f2d90687e39e1e6f3309b8ac)Add static_third_ammo to maingame.xml.
* [`2f41f7d`](../commit/2f41f7d9b7e2c604a96502563834a1e0cd09dacd)Add Steam COP maingame.xml.
* [`b7759f7`](../commit/b7759f791add41da1b6f3663be50ef80352f6da5)Add 5 custom slots.
* [`cbdc9a4`](../commit/cbdc9a482d84f30f8f96bcb13e88f94ddd1d90f8)Add Steam COP system.ltx.With proper russian comments!.
* [`99a2538`](../commit/99a25382bc86755061e5e2d94530fee7c79f6254)+ Teleport actor to demo cam when you press Enter while in demo_record.~ activate car PPhysicsShell when it spawns so that it collides with ground properly.+ Added support for a third ammo type static. YOU MUST HAVE <static_third_ammo> in your maingame.xml and maingame_16.xml.+ added:.game_object:get_attached_vehicle() {return game_object}.game_object:add_upgrade(section) {void}.game_object:has_upgrade(section) {return bool}.game_object:iterate_installed_upgrades(lua_function,game_object).game_object:play_hud_motion(anim_section,bMixIn,game_object:get_stat()) {return number} -- animation length.game_object:switch_state(number).game_object:get_state() {return number}.game_object:activate_hud_item().game_object:deactivate_hud_item().game_object:is_actor_indoors() {return bool}.game_object:is_npc_indoors() {return bool}.+ Added 5 custom slots. IMPORTANT YOU MUST set system.ltx [inventory] properly now. There should be 17 slots!.
* [`d0323b3`](../commit/d0323b3a8a8f1858ea34b5947fe9df5d652cdca1)+ Restored method to attach vehicle to actor.+ added many exported car methods by RayTwitty.+ Three new actor callbacks! on_attach_vehicle, on_detach_vehicle and on_use_vehicle.
* [`689954c`](../commit/689954c7c243ed976e6cea63b4fcdccd625b9693)Add batch build script for AppVeyor.
* [`293a7fa`](../commit/293a7fac9299c188f1d7d1180fcd0b40030b1a23)Add original lua_help.script file..
* [`8139105`](../commit/813910578169b9cb8aa49554834d130a92b25865)Revert some changes and add new one..
* [`8dacdb0`](../commit/8dacdb0652b9c31b8bc612d6636bf044d1706a5d)Add XXX.
* [`b7252ea`](../commit/b7252ea691f9ef29bb51543b4cae80ac364bf4be)Add common engine header.
* [`9dd5d4a`](../commit/9dd5d4aa9f7039a684f89c759b63b23111b3156c)Common.props: add xrBuildCxA macro.
* [`b6c7045`](../commit/b6c70455b1a1cd83fba0d6c8cd652b3cbcaecbf0)Add DirectX SDK.
* [`69bc7a1`](../commit/69bc7a165a7c0bbb2a5a00517fe644ccb9c650da)Add AppVeyor badge.
* [`74095a5`](../commit/74095a58f96f00cff7bbb901333b46360f17b8e4)Move entry point into XRay::Editor namespace (https://github.com/Xottab-DUTY/xray-16/issues/1).And some additional macro usages.
* [`8ea3ddb`](../commit/8ea3ddbb5bdb2d9e38af221c9a2e5fae2b0eaa20)Add some stub for future refactoring (https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`4c23540`](../commit/4c23540f267bab498bdf32d0f08dda10069a486d)Add x64 support for xrWeatherEditor.Thanks to ForserX.
* [`0e47874`](../commit/0e4787423cf82761799daa4edfb7ec71d2014703)Add original loadscreen.script.
* [`f14fec6`](../commit/f14fec6daec7934ba5bc678981c6b3034e91971d)Convert LuaLog() and ErrorLog() to pcstr instead of LPCSTR.Add "LUA: " in lua output, so that I can somehow navigate in the log.mess.
* [`7b30bdd`](../commit/7b30bdd9d8cff0be14a977f4818d5a644974834a)+ Added support for rpm_mode_2 and cycle_down variables for weapon configs; used to emulate Abakan/AN-94's 1800 rpm two-shot burst and the cycle down to 600 RPM..
* [`3ee7401`](../commit/3ee7401d8ae4f64d0fd2a92fd00bc06bf11ce9f2)+ added level namespace export level.spawn_item(section, position, level_vertex_id, parent_id, (bool)return_item).
* [`5ae2a72`](../commit/5ae2a7226f9721fbc5b5b2e55b5701c2c04719a3)+ added the ability to define phantom_section in configs for psy_dog to allow the possibility to spawn sections other than phantom_psy_dog.
* [`8f694c7`](../commit/8f694c78d5fb4c518d4ee46d7d6d88ab26ad1f7c)+ added weapon_addon_attach and weapon_addon_detach exports (not working...).* more detailed information on VERIFY in CPlanner::current_action_id() in action_planner_inline.h.
* [`05a48e4`](../commit/05a48e49f3d3bd52a9f4c884b5ff68502610f1bf)+ initial framework for misfire sounds and animations (aka gunslinger).* added ability to check for existence of 3rd person animations.* refactoring.
* [`044d383`](../commit/044d38318cc60c9707af66100e6ccc11878f967e)+Actor shadow added.+SE_NEAR changed from 9 to 20.+zoom_dof enabled.+reload_dof and reload_empty_dof added.
* [`565b39e`](../commit/565b39e5d6a567305b677ad847549e2fee63d12d)+ exported is_* (is_stalker, etc.) methods.+ exported additional methods for ini_file class to allow writing.* changed w_vector2 and w vector to w_fvector2 and w_fvector3.
* [`f32213b`](../commit/f32213b5a75840561c8bf0ccdc3b8372f56d1810)* Function passed by reference instead of value when registering with LUA.minor change to methods added by @revolucas.
* [`546c456`](../commit/546c4560fe0346b0d88cd5293d2c34dc521c78e7)+ added the ability to reload system ini through lua script via the namespace function reload_system_ini().+ added DEBUG Msg for .thm parsing.
* [`c826696`](../commit/c82669625368bb311434819139a028a2f59c27c4)+ added alife().jump_to_level.+ added alife().teleport_object.+ added level.get_target_obj.+ added level.get_target_dist.+ added level.send.+ added several condition checks to stalker_combat_actions.cpp to further the validity of the performed action..
* [`9eb0a68`](../commit/9eb0a68f8b7936db5245b146327292269bc8b596)+ Added sanity checks to a couple actions that should verify if enemy/danger object actually exists before executing since it's possible these can become NULL between the time the evaluator is ran and the action is executed.+ Added a condition check to see if member is visible_now before transfering enemy through CAI_Stalker::process_enemies to prevent omniscient detection.* Changed ERROR to WARNING when an object is transfered to a new inventory owner when it doesn't have a parent.
* [`763e1c5`](../commit/763e1c5844af8c960b1504a612f0dc18d032ca4a)Add bind_stalker.script from 1.6.0.2.
* [`25aac47`](../commit/25aac47ba0315f3fa735aa7835da04a12e18066d)Add x64 configuration.
* [`d2311b8`](../commit/d2311b8f09f8c52847916814fccfbdd30fe965d4)xrCore: XR_NOEXCEPT added.Replaces noexcept by throw() in release configuration due to disabled.exceptions.From commit:.https://github.com/Im-dex/xray-162/commit/ae4b026084d2919a6e2ee4b2d25d7413e036f137.
* [`f4f542b`](../commit/f4f542bc5fdc3ff702cd24a88012a66680db2b1f)Add xmls compatible with new XML parser.
* [`8bed91b`](../commit/8bed91b65860ca62f148ba1b7fc4ddc31712bef6)Add pugixml project file.Also there's x64 platform spawned by Visual Studio.
* [`0dbc011`](../commit/0dbc0111b75ac45b19545129ac863aa4bfd5aeca)Add pugixml submodule.
* [`da3e330`](../commit/da3e330a56b3c82b7980696a77a09d590002df1d)Compile-time refactoring..A few Lock turned into Lock*, to reduce compile time dependencies (many remain)..A bunch of new headers added to split dependencies up..A bunch of compiler warnings removed by commenting out unused function/method formal argument/parameters..xrCore/_stl_extensions.h almost taken out of the equation..
* [`c31426e`](../commit/c31426e103c0f371eafb778e8d6ca35f7d259944)Added a bunch of nothrow declaration in an attempt to reduce the large number of exception handlers generated..
* [`56d8280`](../commit/56d82807a03315e551014b1928163a5d37d14d1b)Added earlier VERIFY checks for texture names to [sic] "uber_deffer"..
* [`09d46a3`](../commit/09d46a3c02b771074d06c393eb3a33171b8b90ed)Our own mk_pair already removed.Also added comment to tamlin's todo.
* [`581908b`](../commit/581908b9e5386c01961e44572fc14376b4db32af)Add safety checks to CPHItemList (+ minor reformatting).
* [`5f5e4f7`](../commit/5f5e4f739df7211b24b90b46df3d82bfb1b4e3e4)Add submodules for 3dsmax, lightwave, maya and nvapi..
* [`5631727`](../commit/5631727d8fdb9e473a5e31cbdc8f2b8d5026e7ac)Add OpenAutomate as a submodule..
* [`37222db`](../commit/37222dbf064b32bac2cf78c62752dc93292a6ee4)Add FreeMagic as a submodule..
* [`f024821`](../commit/f02482134762c9d42e69c443d7a83340c81b89ae)Add FreeImage as a binary submodule..
* [`6d9ea83`](../commit/6d9ea83772270a89fb08ba936a29a2cba64fd03c)Add BugTrap as a submodule.
* [`1db2766`](../commit/1db2766fb921c05efcd92b381dbeae9ec1a0a337)Common.props: Add OutDir for Makefile projects..
* [`48d8d95`](../commit/48d8d95cebfd23ccda9840249d846803b2296652)Add libjpeg as a submodule.
* [`6db3da6`](../commit/6db3da69c4aa0a5bdb98cc6fa8f592eecc0b2b35)Add xiph codecs as submodules..
* [`6b92cf9`](../commit/6b92cf99ec1c789d5196159278098db710869127)Add zlib as a submodule.
* [`223a0d2`](../commit/223a0d2784835e84cdf87ff1b33036633df316a6)Add luajit project to solution..
* [`f4c5d9f`](../commit/f4c5d9f9c5211ea200d682e90ee80d1d479577f0)gamedata: Add pre-compiled R2 shaders..
* [`e2ce5aa`](../commit/e2ce5aabc4997ea4eea6fc50f547010fd4cbf1d3)Add shader compilation Python script..This is still a work-in-progress and should be cleaned up in the future..
* [`9e44a6d`](../commit/9e44a6d576ec18c2dafc71c9ac8286ae5a0ba329)gamedata: Add pre-compiled R2 shaders..
* [`d609d8d`](../commit/d609d8d97c280a4c79545ac6f79763ae4237ef00)Added CMakeLists.txt for Project, Externals, xrCore.
* [`afddd9c`](../commit/afddd9c54185073b4c60337f981810a6e7e15284)Adde stuff for Linux in Common.
* [`8c9220e`](../commit/8c9220e64417474d66268aee0c39753ab839425c)Added missing light sources for DX11 (campfires, anomalies, etc). Thnx to SkyLoader.
* [`7dbf571`](../commit/7dbf571ece89cac3010621df70305f47160a6dd8)Added missing return value to lua-exported "accessible_nearest" function..
* [`4600448`](../commit/460044824230b986ffeb0b88f74c5ce33674d58a)clang-format: Don't sort includes..Add a priority for the pre-compiled header for the future..
* [`c61a25c`](../commit/c61a25c09da38e6df736f08318a4cf1f5b4981da)Added clang-format config.
* [`4edcb44`](../commit/4edcb4429aa428f2b06d490fe048f73ea63a8704)Added clang-format config.
* [`9ea54f9`](../commit/9ea54f942ec2a5a488644d5471d3db2bb3cdf842)CSE_AlifeOnlineOfflineGroup: switch_online/switch_offline. Verify members are offline before adding online and visa versa. If a specific member is already online (from scripting needs) and add_online is called it will cause crash with duplicate ID error since it net_spawns twice..
* [`c3add70`](../commit/c3add704d6142aa6b971b5dc9b4778c7cb3b3146)xrGame: Add missing Loki/Typelist include..
* [`2315534`](../commit/2315534b71e7047dea58e557e7cc94b04acfb560)xrCore: Add missing lzo reference..
* [`0a0c0c3`](../commit/0a0c0c3c897252646f05a17f628be3a4262cfa87)Add project file to build lzo submodule..
* [`96a37e4`](../commit/96a37e47e357977ebdb147f7a2c79dd08beb4c4c)add lzo as submodule.
* [`dfe5389`](../commit/dfe53896ab1498268b456fe43fa8c02a01fa32f6)shaders: Add G-Buffer support to GLSL ports..
* [`64cbf6e`](../commit/64cbf6ed0d2faacae052980fd91e70b1e37a8e24)shaders: Add GLSL port of model_distort4glass..
* [`5ed08c0`](../commit/5ed08c051f8036b40eae7e758c806e7d30157150)shaders: Add GLSL port of accum_emissive..
* [`4bb4295`](../commit/4bb42953d28c33d55ccc91d958d997d0c2ab108f)shaders: Add GLSL port of model_def_lq..
* [`0d17f5f`](../commit/0d17f5fada1203ca64370b83a8040643878bc02f)shaders: Add GLSL port of shadow shaders..
* [`c341434`](../commit/c34143480511b2720c49c6dd7798d936d6d573a4)shaders: Add GLSL port of effects..
* [`b29c2ef`](../commit/b29c2ef5a13ff73bebc4d3e2c1ab5ac43a4d33d3)Add UNUSED macro..
* [`7cb1cbb`](../commit/7cb1cbb8416442cb8de498dd06e34d6e8c5634a8)shaders: Add GLSL port of editor..
* [`069233f`](../commit/069233fb81b1485ad7b96b59e19502a8e6581dcf)shaders: Add GLSL port of simple..
* [`aec32fc`](../commit/aec32fcad2bbe12aecef3414ccb57d775e6fc88e)shaders: Add GLSL port of portal..
* [`36ad95d`](../commit/36ad95d9adb08c703753b5b13bf921631753b163)shaders: Add GLSL port of particle shaders..
* [`e64f1a7`](../commit/e64f1a778acffa28a725e2835f3f184c577f9e93)shaders: Add GLSL port of postprocess..
* [`0340ee4`](../commit/0340ee4f74dc2a4ac73f7700c803e1ee85d13e58)shaders: Add GLSL port of combination shaders..This includes the DOF and SSAO shaders..
* [`060350a`](../commit/060350ad6179014e8d1ff532071cf8d91cd3dd61)shaders: Add GLSL port of bloom shaders..
* [`dabe679`](../commit/dabe6793e891d6a2699d32e5975c757a988ca550)shaders: Add GLSL port of accum_indirect..
* [`a682820`](../commit/a682820a1b8012e241c236b57cc3fcca56a08307)shaders: Add GLSL port of dynamic lighting shaders..
* [`b506f1c`](../commit/b506f1cd2d901617d4675d8f732d3d6e5b2e9932)shaders: Add GLSL port of skybox shaders..
* [`87276b4`](../commit/87276b4c0df6d072fd6cfb883454f639268a3d95)shaders: Add GLSL port of rain shaders..
* [`221062a`](../commit/221062a34b651d24270f1c796b183a2edd777756)shaders: Add GLSL port of accum_volumetric..
* [`11d9066`](../commit/11d9066d6ec4826475da822d9ca4d9881bbe22f4)shaders: Add GLSL port of accum_sun..
* [`acecea9`](../commit/acecea900b2de2468fcd2512349272c7b236879a)shaders: Add GLSL port of copy..
* [`f33a755`](../commit/f33a75574eec1f7f3101d778dfeffd73c40f15fb)shaders: Add GLSL port of accum_mask..
* [`dccc7ae`](../commit/dccc7ae1195bf1af14ba1b14ce8310a93f1b385d)shaders: Add distort.ps..
* [`59ad959`](../commit/59ad959ea517d61184c08bca90890745d3c0be5a)Add AGS SDK as a submodule..
* [`d88ad80`](../commit/d88ad8050767c1c1296541e6e099e4d7d5849dbd)Replace LoadLibrary+GetProcAddress to direct call (HeapSetInformation)..
* [`00da9e6`](../commit/00da9e612d21a5b7120919752aff1fcb6a35aed9)Add GameSpy project to solution..
* [`fdef62f`](../commit/fdef62feecfa2f0d3b7cae75252c0ba2b8799dfa)Add GameSpy as a submodule..
* [`5c24837`](../commit/5c24837161446b9844d574f9fcf6ecadbe79ccf1)xrGameSpy: Add GameSpy headers to PCH..
* [`8b48f4d`](../commit/8b48f4d4d44104a60e9095ed068bebd54f36bd35)Add FATAL_F macro (FATAL with format string + args)..
* [`05e86e6`](../commit/05e86e61df79b7371a69ea9db80fd99cdc264a62)Add link to changelist..
* [`aeda299`](../commit/aeda299b09163637097d518a937da9de69c52e6d)Add XXX..
* [`0772250`](../commit/077225066a002bed8bb416435dfcb2caf58c27aa)Add script for initial testing environment setup..
* [`a45c789`](../commit/a45c78902dbdb4ae898879035b5ab0985ce1100b)Compiler.inl: Add DEBUG_BREAK macro..
* [`5a49463`](../commit/5a4946360ac7375eddce2ab3b5c15653b73126d9)Add header for compiler-specific stuff..
* [`355c8b6`](../commit/355c8b69717a8d5b08dd190bbff690460d6ac9a5)Add XR_X86/XR_X64 macros..
* [`6d41693`](../commit/6d41693fab56f014e025907b291de20f6da1f4c8)Common: Add platform-specific headers..
* [`8c87987`](../commit/8c87987c69d9be3dbff7b889498a24a6ef8ad9e8)Add common engine config header..
* [`19efc1d`](../commit/19efc1daa6406d2cc7a95aea0b6fcf102f8f91b3)Add shared items project for common engine headers..
* [`138d55f`](../commit/138d55f7a113d28c457aa3da223f04482d213197)Platform.h: Add GCC versions of XR_IMPORT/XR_EXPORT..
* [`bdd8343`](../commit/bdd8343f1feea01f49250ee99629e629d17b0bf5)SoundRender_Source.cpp: Add BUG..
* [`e61728d`](../commit/e61728dddf4c7b66cf079471fd14e1d4e42bf95d)Update contributing tips and add copyright info..
* [`1a34390`](../commit/1a34390273e01803ef328aef0b702f4af28499c3)build.txt: Add compiler info..
* [`beb3312`](../commit/beb3312fdf579fcce1cd03872157b91f9b8008b6)Add policies to luabind::functor template parameters..
* [`c4e5dd2`](../commit/c4e5dd22b796e877520130ce469cd4339eaa2dc8)Add XXX..
* [`8ecc516`](../commit/8ecc5164cba31ac5b89adc7b62d2871b65f118df)Add D3DFMT_D24S8 to texture format converter..
* [`74b862f`](../commit/74b862f66a44cd896f913e4d9e2484c44d02b376)Add early version of OpenGL renderer..
* [`77ed999`](../commit/77ed99972fff4b41edd5955665d97028194fe5a9)Add IWriter::VPrintf function..
* [`dae8c68`](../commit/dae8c681711cfab5a74f5bacad323d1960c9724d)Add missing inline specifiers..
* [`87de9e7`](../commit/87de9e7e2b61bec1dc433f9d7093e0cdfeed85f9)gitignore: Add Nvidia NSight user file..
* [`cc13f31`](../commit/cc13f31796567091c9e53faf32ee898d65eb243a)Dump additional xrXRC statistics..
* [`7e5396d`](../commit/7e5396d015e660b0273e1584700510afdb5f2368)shaders: Add yuv2rgb shader..
* [`8c9f0e3`](../commit/8c9f0e375cd5fbae6dd3d4720fe34d622fb8032b)CBlender_Screen_SET: Add OpenGL-specific implementation..
* [`0cbdf6d`](../commit/0cbdf6db31543bace21f6e8767514b79f3879a37)CBlender_Compile: Add OpenGL-specific implementation..
* [`4fb2060`](../commit/4fb206016ff4e97dc8bb87c136c64ac6b8fb4841)Added project files for editors.
* [`4ee1202`](../commit/4ee12029644d17c71ef791565a6676d190dd0e25)shaders: Add samplers..
* [`055ffa5`](../commit/055ffa5f96d257d28229569ed95858c8e1cc838a)shaders: Add LUA scripts for all shaders..
* [`39d2b7c`](../commit/39d2b7c200a8de6aa5cd2bbeb3d87d677f9544aa)Added project files for editors.They are broken currently.
* [`b168e55`](../commit/b168e5527e920e78cd5a98cafe166866ba162213)text: Add a name for the OpenGL renderer..
* [`d70bb4c`](../commit/d70bb4cdf9bd7a24c3b1a60eca472711999cf5f8)shaders: Add OpenGL stub shaders..With a new SV_Target variable for color buffer output..
* [`d2eb042`](../commit/d2eb0423c891ce79cfaf072be1e263228191f72a)xrPhysics: Replace 3rd party include directives by adding include directories..
* [`256b040`](../commit/256b04092f81db418f2ddf7db6297327b68ec869)Add XXX..
* [`33affdb`](../commit/33affdb2d2c75fc6dca6c0b8c92d1634043a6080)xrRender: Add missing OpenGL implementations..
* [`8940276`](../commit/89402766b5a876da1e52e7a1d58f8d8569d3896f)Add vanilla gulag_general script..
* [`6c02878`](../commit/6c02878f1866fa17ac4128b5163eb6c24f396b3c)Remove unimplemented CUIScriptWnd::AddCallback overload..
* [`8dfdf84`](../commit/8dfdf84a09be14d0e294fad9efbab451b4431c3c)Add missing include..
* [`8d52ad8`](../commit/8d52ad839ce2f35856c8d6869b8a79095dd6ab13)Revert "Add script-specific CUIDialogWndEx::AddCallback overload.".No need for this overload since lua function can be implicitly converted to.luabind::functor..This reverts commit 596e2b98c4502c74f612dd71cca8ea420c11559e..
* [`3aeb7cd`](../commit/3aeb7cd8cba11adfb2aec32a88731355c55ef0f1)Add extra luabind::functor converters..
* [`12c051a`](../commit/12c051a51f33345e2dbe3eee90fb3c919c4e2557)Add default_converter and type_to_string specs for functor..
* [`596e2b9`](../commit/596e2b98c4502c74f612dd71cca8ea420c11559e)Add script-specific CUIDialogWndEx::AddCallback overload..
* [`0ef0e08`](../commit/0ef0e089ec6afd74e36c8983f6f8ede461110b87)Visuals: Add OpenGL implementations..
* [`ada231a`](../commit/ada231af6c2a20d711e527a5a0dbc18bc9e12a28)HW: Add context pointer to instance..
* [`4f5c595`](../commit/4f5c59511e9e2e1b2345a91fd2c713d61eabfc1d)xrCore/ModuleLookup: Added missing stdafx include..
* [`eca97a3`](../commit/eca97a3a7323db68234059248311ccf9db9b1c95)xrCore: Added functions for dynamic library loading and function lookup..
* [`7679874`](../commit/7679874ddd58c2d745495fdd995e411580c0edf7)Added dependencies.
* [`4cf4543`](../commit/4cf45430efd589daedaf8d7b2065f387a42ef61a)Added Mixed configuration for some projects without it.Required for successful building.
* [`c216ba2`](../commit/c216ba27aa32835996fedf00891fdd8fe5f364ce)Add luajit as submodule..
* [`f878b6a`](../commit/f878b6a740987c56cad4c95712ec11591a9021b8)Add trailing slash to intermediate path..
* [`eca94e6`](../commit/eca94e62ba5b3ae1fc74ce11906bc2101378c649)xrRender: Add various OpenGL implementations..
* [`dc0cf69`](../commit/dc0cf699ad7606d4535a3ea77e989773d5e3997b)Add $(ProjectDir) to default include directories..
* [`3fe7ebf`](../commit/3fe7ebfba56f0bfc77000eedae2064d1d54d082a)Add missing .vcxproj.filters..
* [`7f8b68d`](../commit/7f8b68df8328a495f186de32e844e5ed10aaaeb0)Add luabind project to solution, update paths..
* [`8dc6dcd`](../commit/8dc6dcd2ff3a7279a046217d7db36d2233c057ae)Add luabind submodule..
* [`18be63b`](../commit/18be63b52c2080e6030471b7a988a14997f1f780)xrEngine: Add OpenGL support..
* [`4b68400`](../commit/4b684008c22fbb86f5ef53dadc2aacbf9b18e65e)glHW: Add glClipControl..
* [`456c702`](../commit/456c7024064393f61e7ef96645bccf224918f326)Externals: Add project file and dependency for glbinding..
* [`55d70bd`](../commit/55d70bd746e74949cf46d7251aabcc8f3744a85c)Externals: Add OpenGL renderer submodules..
* [`7b18fa2`](../commit/7b18fa2035b1bd76bce52309b8b1c0de151fa52d)xrRenderGL: Add OpenGL renderer from X-Ray 1.5..
* [`e65e27b`](../commit/e65e27b5d782aa5980ff64d063bfbd5c07e4fcb6)xrCore/Crypto/xr_dsa_signer: add missing include..
* [`c79a0d7`](../commit/c79a0d7a11713ba8d82e98d926a939a141448e4f)Revert "Add reference configs, scripts and shaders.".
* [`c41368c`](../commit/c41368c9875533dc06d03702049c82726fa0652c)Revert "Add reference configs, scripts and shaders.".This reverts commit 0d00ac86a1cc7f220cc20fd492c2387f145b4beb..Conflicts:.res/gamedata/scripts/lua_help.script.res/gamedata/scripts/ui_sleep_dialog.script.
* [`f978f14`](../commit/f978f1425982204fe66a7bc10e01e58edbf6a470)Add XXX comments..
* [`1ae74ad`](../commit/1ae74ad86c31ea785744a70ed10159d2bc1518ac)xrD3D9-Null: add project dependency and missing include path..
* [`4ad28f0`](../commit/4ad28f05c151ec21b0a50a901322df1c3b3e7632)xrLC_Light: add missing include..
* [`2b4292e`](../commit/2b4292e14d82934532cd23f689ea451834186878)Add *.VC.opendb to gitignore..
* [`cb4b496`](../commit/cb4b4965dc1e492433925ffed1f9c57a1c9a052f)additional crypto files added to xrCore/crypto.
* [`85e68bd`](../commit/85e68bd208dc402a7d36e14ace97b142cd8c37d3)Add virtual destructors to server object interfaces..
* [`20c9616`](../commit/20c9616291d52ac6ccb854ba2628292454ddcbba)Add virtual destructors to object interfaces..
* [`6930117`](../commit/69301179b2410e2d9b50b119d6d6807efdd75cda)Add XXX..
* [`c83bc23`](../commit/c83bc2382b7ad35c9426e81d029dd98b36527627)Add xrScriptEngine project stub..
* [`5c60d00`](../commit/5c60d00b0b6827373cc96fd375608630ac72f12f)Add task_list and task_history links..
* [`4ddede6`](../commit/4ddede6513a3358fbaddd298151886d4b59dc656)Add updated sources to xrCoreStatic..
* [`af552a6`](../commit/af552a6ba150349d1c231bf7075a7ae8e26fb610)Add xrAICore project stub..
* [`3c23c42`](../commit/3c23c429c2df36667a67be4d39e3859ae7eec465)Add FS:exist script function overload..
* [`10c6b47`](../commit/10c6b477b859ebc027ae5413df653b1805cd88eb)Add .aps to .gitignore..
* [`827c9f5`](../commit/827c9f587d3f6df2cf0697f3705a160dbaaa14b5)Add initial support for 'external' filesystem..
* [`f89ae79`](../commit/f89ae796e86658ebd777fbbb21a6d8b5e99dfc21)Add $(SolutionDir) to include paths..
* [`49f544b`](../commit/49f544bccbb4a4184310057cfae76d09f16d7e3c)Add Util.hpp to xrCore projects..
* [`4eecd1d`](../commit/4eecd1d18d48b1334ee143d7ee50cf89715c132f)Add helper macro that defines enum flag operators..
* [`42ede87`](../commit/42ede87dcc29f39ff9e2bfbbd07a4fcd5af7e67a)Add xrManagedApi reference and basic xrCore initialization..
* [`62e6b9c`](../commit/62e6b9c6e9b4d455b1c0ac1dd516c066f0c1c29e)Add new binaries to xrbinup.cmd..
* [`0c64763`](../commit/0c6476390d612b1c26a0388c72446049c04b25ea)Add managed wrappers for post-process classes..
* [`e7529f3`](../commit/e7529f35869d1446e0ed13b5c12e2da6be8f36f4)Add IReader and IWriter managed wrappers..
* [`95e886f`](../commit/95e886f25d5c8f5cee3a34cd449b70d4796bc716)Add xrManagedApi library project and initial xrCore API..
* [`eb293db`](../commit/eb293db02325e23360adca09c60decce2ae2401e)Add weather editor related BUG (AV in CEnvironment::SetGameTime)..
* [`d9a1487`](../commit/d9a14876f4e333f309dcc5e98c24741d7f5140aa)Add UI for xrPostprocessEditor..
* [`15ca8c8`](../commit/15ca8c890c1eb69e77e95aab28f8173342a6948b)Add TextAlign property for ColorPicker control..
* [`99fa180`](../commit/99fa18068d690777e489abfa1ab8282b28bfd377)Add TextAlign property for NumericSlider control..
* [`600181a`](../commit/600181acc5a8d6a2ff83cf3755c80d245c21081b)Add AlphaEnabled property for ColorPicker control..
* [`cb0726f`](../commit/cb0726f6d6ba7b90377ded05ad362b492b2edda0)Add NumericSlider control..
* [`6307cb1`](../commit/6307cb1ad070008327479b60678f42b7eca723bd)Add SpinnerWidth property to IntegerSlider..
* [`abd347c`](../commit/abd347c79c071ec9d844da91a1146430f6acd492)Add IntegerSlider control..
* [`a89b067`](../commit/a89b067a186a74320e700dcee760d1241f4348e2)Add MenuButton control..
* [`145a7ba`](../commit/145a7baeed3044dfd45aa52ed5c1e9e05dd9a418)Add ColorSampleBox and ColorPicker controls..
* [`bc0bd11`](../commit/bc0bd11f8ab8a6a6a411a2767cd067a0c8e0aae8)Add IntegerUpDown control..
* [`88d7797`](../commit/88d77977a8d7a480b79128c613437632435ba680)Add new project for PPE editor..
* [`1f913bf`](../commit/1f913bfd0f07b80d4206b89b5d7ac4c4f586066e)Add new xrSdkControls library that will replace editor_controls..
* [`948a076`](../commit/948a0769396f18f67df49c695148ee2f0130c9a1)Add forward declaration for compatibility with form designer..
* [`12a2fd1`](../commit/12a2fd14e397ffb5bef83c3976f57b70f14ed92f)Update conventions (add rule for virtual function overriding)..
* [`f3362eb`](../commit/f3362eb750adc48877ee517e7e7c21c1238419fc)Add check for null pointer in engine_impl::weather_time_factor..
* [`91bc173`](../commit/91bc1739131c7cd98cfe9fe4e74d6385225fc7db)Add XXX..
* [`8b67bb5`](../commit/8b67bb51a14dfa8b6fb05f048c8778e4b3b78bd1)Add missing check in function for validating _cylinder instance..
* [`0cee18c`](../commit/0cee18c2ba8b806119a159c252e47b868334adf7)Add setup section to build instructions..
* [`dc2c758`](../commit/dc2c758c31577b0e8929f7eaa99f072905101818)Add script for updating game binaries..
* [`0d00ac8`](../commit/0d00ac86a1cc7f220cc20fd492c2387f145b4beb)Add reference configs, scripts and shaders..
* [`47b2b1f`](../commit/47b2b1f66cac7b04c63fbce2ecac1810b6200a4b)Add naming rule for using declarations of primitive types..
* [`a7e05b6`](../commit/a7e05b6cfaa0d488eee33159c9cc9f8f5ebb5485)Add command for creating environment variable..
* [`c71d5f8`](../commit/c71d5f8c84bc99fc288985026a9e5cf5580d35a6)Finally added all depedencies to xrDO_Light..Now all solution(I have not tested editors and plugins) can be built at one builing launch..
* [`1a7264c`](../commit/1a7264c7b14798027448b5cba02a222bb95c7de1)Add reference MP weather config..
* [`630e8ed`](../commit/630e8edb18bdff7383a56f01564ee03bee9294cd)Add reference configs for voting dialogs..
* [`476fe66`](../commit/476fe6675197fe3a69e1ae257ba4cb807aa8a7e7)Add common naming/formatting conventions..
* [`093ccb4`](../commit/093ccb432b7e9deede75d72ab719c33dedbd43aa)Add doc/design/task_history.txt..
* [`db37986`](../commit/db37986c1f1f7975e45d1c8d2692170f551e0dc8)Add C++ comment conventions..
* [`4d21154`](../commit/4d21154fd0bd95b018c7309a8bd4ee8d53b760ae)Add link to build instructions to README.md..
* [`eb942a2`](../commit/eb942a2ec9ac73e83b5b964a25f37b51a5e790b8)Added missing lib dependencies for Debug config..
* [`bddb399`](../commit/bddb399a45f29344645853eb93b2102d5d4a0d1c)Added task to remove macro redefinitions..
* [`673a11b`](../commit/673a11b44c64c41ff55b845357b507aaceec66b4)Added note to change multithreading implementation plan as research comes to completion..
* [`10ed7e9`](../commit/10ed7e92635e9c529e0ff1722e55487cc42f7939)Added in some tasks..
* [`508f8e9`](../commit/508f8e9e0db9d7d3e501827c7037f0a56db55f27)Add missing include paths for xrCoreStatic..
* [`48ea2c4`](../commit/48ea2c4d80631b2566e803a275569985567b43e3)Added a little note about how to set environmental variables (for people like myself)..
* [`c5d82af`](../commit/c5d82af24ff4e21d9e9a5877b81ef37991715db0)Added STALKER_2010 to task list, I'm starting working on Lua stack of engine. Also added one task to list..
* [`38cb253`](../commit/38cb253e424a9327ffd7c8909497a16ed88ba9f2)Add . to make VS detect inclusions correctly..
* [`759ef01`](../commit/759ef017612d741d243a69fe2e9b30b1c9256256)Revert "Actor shadow added" (compilation/conventions)..This reverts commit 049dfcadcc0888ac87b94d5ea08fc997d2f338d0..
* [`049dfca`](../commit/049dfcadcc0888ac87b94d5ea08fc997d2f338d0)Actor shadow added.Implementation by K.D..
* [`c6fcc16`](../commit/c6fcc163d08a174fa5011b57f90d25718d9b8cd6)Add original system.ltx..
* [`2cb8ec7`](../commit/2cb8ec7fb982614f97c7b5d91335564711eb7c05)Add build instructions..
* [`f2dffb1`](../commit/f2dffb18bf22ed8cdedf720dc3f3991ea2ae50ad)Improve readme (update description, add links and instructions)..
* [`a882c94`](../commit/a882c94269ce1447905717f6fad1da8689fe803d)Add nitrocaster to version plan and fill tasks..
* [`d8fff91`](../commit/d8fff91998cec9d3c863bcb261b17594fa2fd619)Add version plan..
* [`db5d0de`](../commit/db5d0debff0e9c431c5ebd76d8a41698b8364f87)Added coding/commiting convention files to doc/procedures/.
* [`154b29a`](../commit/154b29ae43e87e9cbb99a4f14803b59172ceb988)Added BSD-Style license..
* [`bd8d3bc`](../commit/bd8d3bc91148b9a5646e88799fe789537cc51354)Add missing manifest..
* [`4028f00`](../commit/4028f00f27accf81ceab8f9654e59a0c048b7837):boom::camel: Added .gitattributes & .gitignore files.

## Improvements
* [`1bbfb51`](../commit/1bbfb51174be8049cbd953c347e075d7395f25d1)xrRenderGL: implement TGA screenshot for normal mode.
* [`9ed96c5`](../commit/9ed96c5acfc4fe9172cf6852674adabe0f3ad19f)xrGame/MainMenu.cpp: replace std::for_each with range-based for.
* [`9d5e0fc`](../commit/9d5e0fce09c73bf8eca4e16d30d8314ea7ebb678)Preparations for UI restart (Part III).Second part: 685e47dfe57e433b99b5285cd07964a0622b2ca7.
* [`09a5d86`](../commit/09a5d861064e26203369cd55a136ee336256e179)Improve script reset notifying system.
* [`fb67938`](../commit/fb67938d9a269adae2deeb935311cf7839aad3f8)Create docs for event notifier.
* [`ca1b93b`](../commit/ca1b93bf06a763f29f57647eb7628c2ab9a1daca)ShoC style texture description reading.
* [`9396cc2`](../commit/9396cc25a4c5303de4f4bf8838bc511e70e41092)More user-friendly report of missing keys.
* [`8dea7d2`](../commit/8dea7d283866d88c6e6a23fb82026b4dbcbaf7c9)Linux, xrCore: now directory creates without change of (const char *) arg.
* [`e81be6e`](../commit/e81be6e4b040ed1dbb938c636e8ff24c30e1c63b)Small refactor texture loading.
* [`f0fcf99`](../commit/f0fcf992ad42be5a4f7cf4655e0c185d02cb950f)Linux: now str*_s functions return error codes according MSDN.
* [`154c836`](../commit/154c836201835ef2162f8d9dfb9a7ee542adb533)Apply refactoring suggested by @FreeZoneMods.
* [`adc9937`](../commit/adc9937f9c0709107aec87be30df47225d012c9f)More user-friendly report of missing keys.Shows the scancode name instead of the scancode value..
* [`9eca63e`](../commit/9eca63e42a0287b681be4edf0cc98ae9d14733ba)Linux: replace str*_s defines for system.
* [`ff0d32c`](../commit/ff0d32c8bd3b7bf1e82046e09f893f7c849694f9)ODE: now can built with -fvisibility=hidden.
* [`a7116e8`](../commit/a7116e81cb7b2b15c62c9438d955c98df05f548f)xrGame: replase std:string to xr_string.
* [`69912da`](../commit/69912da9c499f0b0d1682ea2cd6892969e8e51e3)Agree.
* [`7cc7602`](../commit/7cc7602ca195a1f18d39570993ecee92e8de3b76)xrGame: rename collision with linux define function name.
* [`024fb27`](../commit/024fb27e3baf0e9ebe9c7815c98f995e550811c8)Revert "xrCore: now Event and Lock common for all platform" due possible performance issues.This reverts commit 7eafbf45548175348f82ee116e825f75b95553e2..
* [`b1799b8`](../commit/b1799b89170880702521730a2f65292eca94776c)Use xrCore's locks instead of std::mutex.I suggest that in the future Lock should become a wrapper of std::mutex.and the current Lock should be renamed to RecursiveLock..
* [`c93673c`](../commit/c93673cecf3858e5e0ba06816d222e7e847f446a)xrGame: disable Ansel under Linux.
* [`26bc17f`](../commit/26bc17fd1cdcd79ca42b86853e98d6fc9ea06a57)PlatformLinux: refactor of str*_s functions.
* [`c220f76`](../commit/c220f76eff4312a162fa6b32457212cb7b990c1f)Disable some debugging code..because linking issue due to `CPS_Instance` belongs to `xrEngine` and is not available to `xrCDB` due to source code organization.
* [`484bc0a`](../commit/484bc0a43cc5aff0887ba30585dfae2a1d24b9dd)xrGame: refactor get process ID on different platforms.
* [`284c2ae`](../commit/284c2ae419ac6aa326b1fa25fa5fa41ddc81b4d6)xrGame: refactor DLL loading code.
* [`4a6e56a`](../commit/4a6e56a694ba6478d4b52d3feb9b542363e6cd79)Common: refactor convertation UNIX <-> WINDOWS file pathes.
* [`6f4e19b`](../commit/6f4e19b8b895fb283daec9623a08faf1b61da832)Refactor: replace assert() to R_ASSERT().
* [`83a67af`](../commit/83a67af5314afa723f401b5cda43c4f1864528a1)Change subscriptions logic for CAI_Space.It's better to create callbacks in the same place where deletion happens. So, let's make template functions to automatically create callbacks and subscribe it..
* [`7da1ad0`](../commit/7da1ad008988436fdd099b7be6f84151673851a2)luabind: now can build with -fvisibility=hidden.
* [`ce3c000`](../commit/ce3c000932f4cc790995aa0be1d9d0e48ec4f04b)CMake: update release-mixed-debug conditions.
* [`57be360`](../commit/57be360131f2e75d34ff3c2348853eeb57181764)Revert "Linux: implement throwing exception from signal handlers".This reverts commit a42318c2e3dc398ec42c0f66d405a71bb237fea1..
* [`f906dfd`](../commit/f906dfd3a988456a6d681a45e4156a613a30e6f3)Linux: implement throwing exception from signal handlers.
* [`cdfd42f`](../commit/cdfd42ff240056eccc222862649f2cb39c2cdd32)xrGame: implement timestamp on linux.
* [`f32fbe2`](../commit/f32fbe2fe20154f7b91f76ce8497883af57bd8e9)Revert "Force 4.5 OpenGL usage".This reverts commit abdf6646afb243b4411522e51fab0205691dad34..
* [`3f99790`](../commit/3f997901a90c1d994f2156fef34c54b310648bf6)Force 4.5 OpenGL usage.
* [`7eafbf4`](../commit/7eafbf45548175348f82ee116e825f75b95553e2)xrCore: now Event and Lock common for all platform.
* [`0469849`](../commit/046984956a05138aa8dad97ac7dcb37d32f3a1a8)xrGame: restore show game version in main menu on linux.
* [`33d1ba0`](../commit/33d1ba0598f3e2b1615b5d408b5d792e8dde2a4c)xrCore: implement getting uesrname and machinename on linux.
* [`46ba394`](../commit/46ba3946a4637b4b01e9d146b17489ef9d7f54fe)xr_3da: implement try-cath in main binary.
* [`cc6b3e0`](../commit/cc6b3e0e3073da3d75248c30cecce27586f4d3a0)CMake: now can build Release with -Wl,--no-undeifned.
* [`7be9ea4`](../commit/7be9ea422c16ea02caaffe7afec9751a33e4cfbc)xrCore: refactor counters.
* [`6850555`](../commit/68505558c741c595210364bc54bace431c1201a6)Common: big refactor FS loading on linux.
* [`e8134d7`](../commit/e8134d78845589dc99694169918247407b8ea0a5)Use mutex lock to avoid race condition when loading textures.
* [`d52cbc4`](../commit/d52cbc4fff116ebdb972bbac3d214d888596fbaf)Revert "COmmon, xrCore: refactor SDL2 includes".This reverts commit 56931f3ccf9479730efab96226fcf7b42bf23e24..
* [`13617b5`](../commit/13617b594bbc9f82909c40e9519d2aae5951c46e)COmmon, xrCore: refactor SDL2 includes.
* [`91d4f0d`](../commit/91d4f0df00350c455ba277941c155ceb08ee0ada)Diagnostic improved..
* [`84a0180`](../commit/84a0180624562e5b9ec2405e7b5aa9b838693f2b)xrGame: remname forgotten virtual methods in child classes.
* [`af4959a`](../commit/af4959a152f7ec9d9e1856161cd21764d98c8860)xrEngine: implement splash on linux.
* [`6b75817`](../commit/6b75817572732f54913c368b801767bb5c2c623b)xrEngine: enable some checking on linux.
* [`9cbcdb2`](../commit/9cbcdb2491831bb571ce1e01463dc81d774ec05c)linux: refactor some delimiter repaces.
* [`6c872a9`](../commit/6c872a942f78272434da2a284687229e4da2af53)xrGame: ename implemented SwitchToThread() calls.
* [`a64b71f`](../commit/a64b71feea3709de719fd2e7d2b65808ec64cd6a)xrGame: implement linux strncat_s().
* [`da8fdce`](../commit/da8fdceefcc93dfbbfc53ba5fbc414b7eee20e6f)xrGame: implement linux _InterlockedCompareExchange().
* [`4279461`](../commit/42794614f8402e652885a5418a2c9a13c34d0531)xrGame: implement linux GetCurrentProcessId().
* [`a66e449`](../commit/a66e4497aee686ab264eba31a094f84ac8896850)Compare size with 0, not NULL.
* [`6efbc51`](../commit/6efbc5186d5289ca87d1e061f554bd662bcac171)xrGame: Resolve mixed_delegate::bind's ambiguous type for luabind.
* [`71da06b`](../commit/71da06b683b2a6d6b59afe917d864fa1fcb0597d)xrCore, xrRender: more linux delimiter replacement.
* [`e9a54c6`](../commit/e9a54c6d486b6d905e2d71c848dd6daa83735cd8)xrGame: option -nointro now skip intro video.
* [`c343424`](../commit/c3434242fdb2517146a5c7ec7c8a416e829196d5)Manage gStringTable creation/destruction in Linux.
* [`6e9c8ff`](../commit/6e9c8ff28a9ca8224a0876239538441de5b5cc23)xrPhysics: Export symbol ph_world.
* [`685e47d`](../commit/685e47dfe57e433b99b5285cd07964a0622b2ca7)Preparations for UI restart (Part II).Thanks @SkyLoaderr.First part: d47af9c7dcb867bfb66c2820f7170d2bdda5a7bb.
* [`f071ced`](../commit/f071cedec1753f81cc88a5d1ca6c1444e507b07b)xrCore: minor project file refactoring.Will correctly copy only needed files now.
* [`3729a95`](../commit/3729a95f53c9b29b45464b38272601ca223ca6f4)Support for Nvidia Ansel.
* [`c7ffff8`](../commit/c7ffff8f66a7340930bd29c50042d9fffef3c2f5)CAI_Space improvement.
* [`1980ecb`](../commit/1980ecb89ccb538609f432c4c595052254798aa5)Replace std::unique_ptr with xr_unique_ptr.
* [`bb5e0eb`](../commit/bb5e0eba55c3cc9faf4a7bfa04b93ddb50eab5f5)Create events system for script engine restarting.
* [`eec4a57`](../commit/eec4a577002bce88177330f90d1e36a1c4d84902)Improve resource management in CAI_Space.Raw pointers are changed to unique_ptr's, init() method becomes private, instance of the class becomes static, prohibited copy construction and assignment..
* [`2599e0d`](../commit/2599e0de7cda0f73770222787983d44e1a22139d)OpenGL: soft water works now.
* [`694127a`](../commit/694127a8649192e73fcc69a312cfde8f919b33e1)Common.props: reformat.
* [`1b16b47`](../commit/1b16b47523e5d0c606ae04606597fffef949d51a)Changed USE_DX10, USE_DX11, USE_OGL checks to ifndef USE_DX9.
* [`7bea5f7`](../commit/7bea5f7c8916a319f256655cdd993a934d76be47)Refactor renderer loading mechanism.Cleanup for GEnv..In future, this will allow us to load renderer libs without hardcoded.names just through iterating files with name starting from xrRender_.Layers/xrRender/HW.cpp: sanity.
* [`02891e5`](../commit/02891e5a7794330e0ce7840c0616bb4c1b9758a5)Award system refactoring.
* [`e7ad3fb`](../commit/e7ad3fb7e390fdb91239308c4b48f056711d0378)xrGame/UIXmlInit.h: cleanup.
* [`b94fc3d`](../commit/b94fc3d15e10ec167245eb3b11bfc141cfc4239f)xrGame: Made third ammo type optional.
* [`20c9be3`](../commit/20c9be3de9cc732abc1f49ebbca234271ec753db)xrGame/UIHelper: don't crash on non-critical element.
* [`b3698c1`](../commit/b3698c16e5bf59171810cc9ad2efbd9df5862829)xrGame/ui/UIHelper.cpp: replaced explicit type names with auto.
* [`7e485a4`](../commit/7e485a445d8e2b2f0d22eab30a35e104e64d414d)xrGame/alife_simulator_script.cpp: reformat.
* [`1efbe09`](../commit/1efbe09caef98dc821c6bae6268d01f96038e9e4)xrGame/alife_simulator_script.cpp: returned old name for set_switch_distance function.
* [`7d57b8d`](../commit/7d57b8d2cda64eecc1d1ff91c191aadf72451d3f)Update build-linux.txt.
* [`392d1b0`](../commit/392d1b01ae85026c1c45ccc850ceb342539cedcb)Update build-linux.txt..
* [`0e88131`](../commit/0e88131d4293c41766ec3eb3d97a2ee805c9d0cc)xrRender_R3-R4: Backwards compatibility for old R1-R2 shader scripting system.Untested and probably undone.xrRender/Light_Package.h: use forward declaration instead of include.
* [`b19d2a4`](../commit/b19d2a4b45ac4efcba5488a9b51890a4552bda0d)Update from linux branch.
* [`0e4314e`](../commit/0e4314efa784a8df47a9466bb932ab28b9e73fd4)xrRender_RX: reduce differences between renderers.
* [`0346ad8`](../commit/0346ad8cd7cf6122c599d24179b5ce7293fe7abe)xrRender/XResourceManager_Scripting.cpp: reformat.
* [`989db28`](../commit/989db280570a5bc52b30d5a4bd9f706c58665cfd)Restore xd_dev secure auth_token for AppVeyor.
* [`e919387`](../commit/e9193874b61c697d892caa1a06839ae07c4639a3)Update README with xd_dev and linux build status.
* [`29348f1`](../commit/29348f199806e211288e6bdeaeb0d170e00684a6)xrRenderGL: Replace '\'->'/' when loading textures.
* [`13d0b2c`](../commit/13d0b2cecec3a5e753459ef31d3de61d09da581b)xrCore: implement linux process naming and signal handling.
* [`1076dbb`](../commit/1076dbb384127186c5a21451ae5c8c03f96a99cb)Correct unpacking color in debug shader on r3/r4.
* [`ad03350`](../commit/ad033508e8ae8848019e4b459c194fb23a5352a0)Correct unpacking color in debug shader on r3/r4.
* [`1d05fb0`](../commit/1d05fb0ef8c1ab7dd02130ccc2293f905c504d86)xrGameSpy/xrGameSpy.cpp: Initialize variable just to be safe.
* [`686f5db`](../commit/686f5db0b70cdbfb9f28786fc7d4e0e145b53085)Continue Linux port.
* [`523f754`](../commit/523f7547480c83fc87e60cb9744909afbefa93e1)Replaced D3DPT_TRIANGLEFAN with D3DPT_TRIANGLELIST in Portal class.
* [`859516b`](../commit/859516b55c77799d056031970f372063fe46f41b)Replaced D3DPT_TRIANGLEFAN with D3DPT_TRIANGLELIST in Portal class.
* [`6357979`](../commit/635797962c3d3a4e05c5d02d69fb8f54374e6e7d)README: Use OpenXRay's Continuous Integration.
* [`a0e9867`](../commit/a0e9867fedacfe009043e25f6c956abb21f3322b)xrGame: Don't build PHNetState.cpp twice, just once in xrPhysics.This reverts commit f1852c84bbef0597ac000a2aaa693e78ea18817e. That workaround is no longer necessary..
* [`557aa5f`](../commit/557aa5fef8159e8a7c6443391c9f1ec5239112d0)Port Externals/ode and other stuff on Linux.
* [`3fab5cc`](../commit/3fab5ccd3adde56217d37e53feb6d2c2a2ed9a1e)Port Externals/ode on Linux by eagleivg.
* [`528e3ae`](../commit/528e3aecfe2b4aae14378d9dd1cd4a9d98b64499)Port src/Common and other stuff on Linux.
* [`6de5f04`](../commit/6de5f042323dad7716b50bbf9544e2380cba5332)Update Externals/cximage for Linux by Zegeri.
* [`3f77e01`](../commit/3f77e015d41f687fd4fc6856d809abb410a2922d)update luabind for Linux.
* [`6c2ab81`](../commit/6c2ab8154e64ec6efce5cb7d4dfc608020c1f77f)Port src/Common on Linux.
* [`725ba29`](../commit/725ba29485f8b17ddad711e063146e966e6fabdf)Game objects testing functions replaced with game object casting (e.g. 'bool is_car' -> 'CCar* cast_Car').
* [`3f2b311`](../commit/3f2b3111ceac4ae7cde8b0ee7d9e0c685d7aabe2)xrCore: implement getting work and app path on linux.
* [`c4eac4b`](../commit/c4eac4bfd6cc3bb005979014c0afa2d4b43866df)Port stuff on Linux.
* [`aa1bf00`](../commit/aa1bf00654512da234bab8fc66bdbec45089e32e)gamedata: rename gl shader to lower-case.
* [`9b21b37`](../commit/9b21b378cfd6716e2db6fcc1c1542b7254dd02c8)port Externals/OPCODE to linux by eagleivg.
* [`a83f1e7`](../commit/a83f1e7b43afde15df868536239f2bdae0fb1bcb)update luabind to lastest state.
* [`e612b8c`](../commit/e612b8c44626faa5b1f77e30d026c007995ae866)use q4a's auth_token for AppVeyor.
* [`5a33028`](../commit/5a330288c363a29d9392243fbf86cb6ad15f3e53)update all CMakeLists.txt, *.cmake and .travis.yml.
* [`08b0286`](../commit/08b0286d13676529fa77eb9ccd439cbc3c1278c0)update all CMakeLists.txt, *.cmake and .travis.yml by eagleivg, a1batross, Zegeri and q4a.
* [`7088efa`](../commit/7088efa3271caecb7c16e7d975f18c3845bf3ddd)Update build instructions on Windows and Linux.
* [`df81e45`](../commit/df81e458c06676aae484e60b7f7bad3ec754c61a)replace spaces with tabs.
* [`23d96af`](../commit/23d96af7b79d7d6e3670500e34b86d0762f08309)xrRender: replace \\ to DELIMITER macro.xrCore: fir wrong replacement to DELIMITER.
* [`76d8518`](../commit/76d85183ee0014baabfeeb8383d05617bd918bf7)xrCore, xrRender, xrEngine, xrNetServer, xrPhysics, xrServerEntities: replace delimiter to macros.
* [`168f1d4`](../commit/168f1d4bf95e4ccb8243a9d8f96a8a26cce3eed0)xrGame: replace \\ to DELIMITER macro.
* [`3721a94`](../commit/3721a9442b282f998aefb35479ca213947877d32)xrRender: refactor compare ShaderElements.
* [`301e2e4`](../commit/301e2e4075b22f5cd148b90fb1d845e3bcebfeef)xrGame: implement reading palyer username from /etc/passwd entry.
* [`d33ddea`](../commit/d33ddea5780716e9692c44d6eb5ec81bc89e75a1)Force a nullptr check when loading the OpenGL shader folder.
* [`233bb1e`](../commit/233bb1e30e9675068471a6c2faf360544681d794)xrRenderPC_GL: Replace '\'->'/' when loading shader includes in non-Windows.
* [`6f881ce`](../commit/6f881cee13cc72ff2dd5454fb115707c81263b74)Replace sprintf_s with xr_sprintf.Our replacement of sprintf_s in Common/PlatformLinux.inl is faulty and.should be avoided. Check it: sprintf_s(x, "Works? %s", "no") and look at.x's value..
* [`c03aa99`](../commit/c03aa99b88cd4c4eaac6f3ad391903d7f6261e2b)LocatorAPI: Register files recursively in Recurse.From the name of the function and the fact that CLocatorAPI::ProcessOne.function is prepared for recursion, I guess CLocatorAPI::Recurse was.supposed to be recursive (except when bNoRecurse is 'true'). On the.other hand, the pattern *.* excludes most folders..
* [`529684f`](../commit/529684f21c63dc921cb26ed33ac13cbdd7477e00)Game objects testing functions replaced with game object casting (e.g. 'bool is_car' -> 'CCar* cast_Car').
* [`310673a`](../commit/310673a79d71be8c11e3b500459e007da3bcda9b)gamedata: rename gl shader to lower-case.
* [`fc530f0`](../commit/fc530f022124c3d208c21ff7b51632b1ef489005)CMake: return LUA_FOUND for properly luajit linkage.
* [`1798bc6`](../commit/1798bc6fa2af608e46c7cb84b25dfc84f57dfd97)xrCore: append .so when loading modules.
* [`44f45a4`](../commit/44f45a446e45d51a64ce41f396e97379cb7b048d)xrRender/HW.h: cleanup.
* [`15ff1d7`](../commit/15ff1d7e03719ad9d008cc0f9f3b3a9523a995f9)xrRenderDX10: select the best available format for depth-stencil buffer.
* [`0d2c68b`](../commit/0d2c68b46aa7d36dcedb2d9e5ebca9f51ba15fd2)xrRenderDX10/dx10SH_RT.cpp: enabled format support check.Renamed bUseAsDepth -> useAsDepth.
* [`3cb7820`](../commit/3cb7820baba9e2771f7e731ee4a8ea277ec56fad)xrRenderDX10/dx10HW.cpp: correct format support check.
* [`e14ec3d`](../commit/e14ec3dab44a98bf9a610b2407bebbec6083f115)xrRender_R1: support for fast geometry.Only for debugging purpose for now. (requires level reload to apply).New console command r1_force_geomx allows you to force render fast.geometry on all renderers.
* [`2d234ac`](../commit/2d234ac1ec57edc77d6e86d299fad55ddec0dde9)xrRender_RX: replaced BOOL with bool.Replaced IDirect3DIndexBuffer9 and IDirect3DVertexBuffer9 with.ID3DVertexBuffer and ID3DIndexBuffer..
* [`84e1800`](../commit/84e1800dcbd7af1e200d24aa3263dec843725b28)xrRender_R1: rename L_DB -> Lights.Also changed the type from pointer to an object to be the same as in.other renderers.
* [`b177189`](../commit/b1771895e896e6223d5da8048b694cb4cf861cd9)xrRender: Clang is more strict with integer narrowing.
* [`1bf9d60`](../commit/1bf9d608da2663305c500b6a5f3b5c0fc3833331)Doxygen.
* [`319918e`](../commit/319918eb5d567148a8a626db244cf2df62e1e644)Comment out pragma messages about platform and compiler in OPCODE.
* [`cd0799e`](../commit/cd0799e816573f062aeac23a8cfed5b83fc6cb41)Rename getStatus to GetStatus.
* [`b148872`](../commit/b148872e9a9ae3f314c13643a81f9e2b2ce36901)Recompile compiled shaders if sources are updated..
* [`6728a54`](../commit/6728a54fa6b81e54692c394b176dce96c9ea5719)xrRender_GL: now dll is loaded without error on linux.
* [`580e0dc`](../commit/580e0dcda6cb26df2eb2791d27743955fdf7298b)xrRenderPC_GL: now can build (not linking) on linux.
* [`0bc733d`](../commit/0bc733dee9dda8b16c28df650c5d207c3a5d5214)CMake: update xrRenderPC_GL build settings.
* [`947db1d`](../commit/947db1dc1b5837ab4c8c862e76efb8e76b733149)xrCore: reformat  _std_extensions.
* [`f6c701e`](../commit/f6c701ef2afcba6d94f00b61474fed1730da301e)Common: update PlatformLinux.inl.
* [`f26518d`](../commit/f26518d562db4e153855a9fc6869587f3c9998b4)Luabind Strict mode for Mixed and Debug configurations.Now it will behave as usual on Mixed and Debug and will punish you for.your script errors..On Release it will behave like old luabind – it will skip the errors..
* [`43b0e7e`](../commit/43b0e7e88572253cd7453b9ed2d6551fc1ea8d1c)Updated luabind.
* [`a09608c`](../commit/a09608c6ad1fe5a699e57f25f6d1e05856da6316)xrGame/ui_defs.h: convert macros to constexpr floats.
* [`39f9f5c`](../commit/39f9f5cc46b4c966e7b8fffa055aed909fca4ce0)Update travis file from linux_debug. Enable GCC Debug build.
* [`e62906c`](../commit/e62906c8f04a89f40b783537a92ecf15ebe4034f)use #pragma once instead of #ifndef-#define in xrPhysics.
* [`cc46ec3`](../commit/cc46ec34784742f66f4381deca67fdcb7e393b5c)xrGame: Use standard try-catch blocks.
* [`635f82a`](../commit/635f82a5c968c44d57625554184036c1fcf624f1)Ignore some unused files in CMake build.
* [`95f97c5`](../commit/95f97c5688b809e36d32076fdd868c3ac103ce8a)Activate DEBUG when CMAKE_BUILD_TYPE=Debug.
* [`b7b3401`](../commit/b7b3401b56138545d04207932e5380c12943e999)xrGame/ui/UILoadingScreen: robust loading screen..It will exist even if there's no XML file for it..
* [`6f26ab8`](../commit/6f26ab8a483d5152e3a154a30dacd11d4b50f673)xrCore/XML/XMLDocument: ability to directly set the XML.
* [`5badae3`](../commit/5badae327f7a1d99bab6cc4fa63173c1f1505ae0)Reduce amount of warnings by moving CAI_ObjectLocation::init.
* [`960761c`](../commit/960761cdb1409080bda2be89ef4896af7593f81f)POSIX's 'open' returns int..Clang doesn't admit an int -> void* cast for this..
* [`2c243df`](../commit/2c243df101c013cc38bc59076fbb0f282de833eb)Do not use shared_str directly on printf.
* [`26f873d`](../commit/26f873d738f5d73f1a98b24c5c02c4e87809b70f)DOC: we don't need to delete cryptopp.
* [`30f6423`](../commit/30f64230151f3ec70f2dc6edfd326234a7592c8b)update to lastest luabind commit.
* [`7c1a02d`](../commit/7c1a02dbd5d77aa6ab7608ae3750c64371e4f807)xrGame: rename ui_core -> UICore.
* [`5f33228`](../commit/5f332283abf40a0c3815e07fcaa5cb5202e2bf6d)xrDebug: use GEnv.isDedicatedServer.
* [`b39957d`](../commit/b39957dd4896103f7a97093d11f896a4f0236242)UI Styles: check current style path and default path when searching xml.
* [`c3ced77`](../commit/c3ced7791d292d6412d9be3b64be4dcada43cede)Extended XML loading process.Now you specify to not to crash when you're trying to load xml.You can also specify two paths to try to load from.Will be used in UI styles system..
* [`d53f0a4`](../commit/d53f0a4e3a0b1ab2011d64b6eec1d51b598dc2e2)The return of original std::unordered_map.
* [`c962d44`](../commit/c962d44461cde3e9075be785456e073be1b5947c)update README with new arch statuses.
* [`eaedc1c`](../commit/eaedc1c619b58f48bc60bf70ef0454fe636d4420)message "CMake build .." now include C/C++ build flags.
* [`c99ec1a`](../commit/c99ec1aace91350998fe1069ae43899fb5de8d15)All "bin*" folders ignoring now. You can use it for bin_debug or bin_clang.
* [`9d0e0e8`](../commit/9d0e0e8357a59de8e1da309f91ad08651bb48f92)Comment out noexcept specifier in functions that are passed to luabind.
* [`9d3109f`](../commit/9d3109f1b1efaad08f84d6e3446373514d79fb25)xrGame: enable C++17 in project settings.
* [`9791c47`](../commit/9791c4757e14f960d07951cee57dd99311455366)Tell MSVC to not look for stdafx.h in PHNetState.cpp.
* [`ed249cc`](../commit/ed249ccc06f81cb02f1c5759073d525af8dc2396)Revert Typelist reimplementation and try a simpler approach.This reverts commit 7119e15f9de7df0f597c3b082cba1daa31da821e..This reverts commit cace3a37092f6d905ad5beff65bfbf35a9e216ca..This reverts commit d5d013defdd819d353352e177ca055c1d2a16145..This reverts commit daf008512e37ad7a1d5b14b0873e5f4c0d6cdf06..This reverts commit d14b08d729f0603b3a8ad661d1cfee70f7e70249..
* [`4c0a5ba`](../commit/4c0a5ba2395fa1045b01cdd75e17f3b09295889a)Configure ccache to work with precompiled headers.
* [`8f721a8`](../commit/8f721a8b8bfa0d000a4017c8d04bb830dce7393d)Partially port xrGame.
* [`b2514bc`](../commit/b2514bcb3c4f41c0bf080ef5a3a7f1fd083e5552)CMake: now compile cximage with -fPIC.
* [`bf1dac9`](../commit/bf1dac965a2962115fd73a44b700fb974212968a)xrGame: replace sscanf_s to sscanf.
* [`5fb4803`](../commit/5fb48035c0b2afa188037456edb833816a1c5ef7)xrGame: hide major version SDL calls.
* [`18066ca`](../commit/18066ca59977054426a6682c8fe24220d7997882)travis: Upgrade g++-5 back to g++-7.This reverts 2e7905597fb7c701..
* [`b8213f7`](../commit/b8213f74681cb38b0e647c3c1ba2c8a7abe42326)Activate xrGame build in CMake.
* [`2cbf6c0`](../commit/2cbf6c088d25887d6919c689b757f6754cef11bf)xrGame: Explicit narrowing u32-int cast (ugly).
* [`7119e15`](../commit/7119e15f9de7df0f597c3b082cba1daa31da821e)xrGame: Adapt game state accumulator to new Typelist.
* [`1a56f03`](../commit/1a56f031b9ba2e0891e240b3dd9ec8ceb65442f5)xrGame: No DLL APIENTRY on Linux.
* [`e5da009`](../commit/e5da009b0c867d00876f58865cfca66b7d3ce09a)xrGame: Use xdg-open to open url links on Linux.
* [`a7e4f40`](../commit/a7e4f40de43e61af23a0cd8b7ed728652901e6d4)xrGame: Don't use the name of a template as its alias (causes warning).
* [`facb9a6`](../commit/facb9a6d6c09041e9e88e67f43857b23b08694d7)Avoid conflicting macros with cximage.
* [`a902b75`](../commit/a902b754d5f5a3ffacbe33284b4cb8c9fd400319)xrGame: Avoid all the remaining issues by "#ifndef LINUX".
* [`ef663de`](../commit/ef663de2cdc8e4238f01f2a53986439ff87e414a)xrGame: Exclude some files from CMake build.
* [`cace3a3`](../commit/cace3a37092f6d905ad5beff65bfbf35a9e216ca)xrGame: Refactor alife_registry_container's helper class.
* [`d5d013d`](../commit/d5d013defdd819d353352e177ca055c1d2a16145)Use Loki::EmptyType instead of Loki::NullType.
* [`4d9a3c2`](../commit/4d9a3c259920912556078bb29a7c159bb9c1a123)xrGame: declare enum forward declarations with u32 for standard compliance.Used simple script which appends type to all forward declarations,.finds their definitions and appends type too: https://pastebin.com/MBKEabaB.
* [`24f6bc3`](../commit/24f6bc39599a4b548b8a800b1f8d663c8cffc56c)"#pragma once" doesn't need semicolon.
* [`800a9a0`](../commit/800a9a081f81eb320becc2cc8a35a9710a9d2029)Updated luabind.
* [`7bd4385`](../commit/7bd43855dc01277ec71d7fad30d51909bfafb3d3)use system crypto++ instead of compiling from source code.
* [`91cec90`](../commit/91cec902a52dc0e23f29432799064376b0b4654f)update lastest luabind state. Again.
* [`d748415`](../commit/d748415e8e91497055961f9fcbc8adeeb4c8873a)update lastest luabind state.
* [`c70d802`](../commit/c70d802db19a9b21fca31cdbbb46c7017fbd2d7b)xrRender/r__dsgraph_build.cpp: revert poor changes.
* [`856b6c4`](../commit/856b6c4708f58ddecbeb552c668dde9e3e7acb4c)update luabind to lastest commit f980d11.
* [`3524eed`](../commit/3524eed5d4687382567cb720aa87ab7db303817e)Use github.com/LuaJIT/LuaJIT.
* [`9ae12ca`](../commit/9ae12ca6b63d3425857091fabf7d3224e4f4637f)use github.com/LuaJIT/LuaJIT with custom luajit.cmake in Externals.
* [`bce8888`](../commit/bce888813f925459d09e80a46ba7e52552ab1aed)change submodule url from q4a/luabind-deboostified to OpenXRay/luabind-deboostified.
* [`a05bb57`](../commit/a05bb5709eb3d650e6af6124d9c84a704a216509)xrRenderR3-R4: Implemented GetDeviceState() for DX10-DX11.
* [`2fe3fb2`](../commit/2fe3fb27de9f8977bb48c8f4f72eb75eb788aff2)xrEngine: reject net auth for Linux build.
* [`a29d838`](../commit/a29d838994d6722adae2f76fb0e2d41948f39908)Linux: rewrite _splitpath implementation.
* [`ac02a1f`](../commit/ac02a1f2f771ff405689356f814775dd4f41f5c6)AppVeyor: output pdb as artifacts.
* [`9e6125f`](../commit/9e6125f7138381e637c18c9fd5cb66eee2dab2ee)Output debug log even on Release.
* [`444d0e1`](../commit/444d0e1b14c62264ac24d0c97f7b43ebc9725f2f)xrEngine: return xr_pure_interface IPhDebugRender in linux build.
* [`6bb419e`](../commit/6bb419e3623383f71ea5e33146c15d7a1e94d5a9)xrEngine: return xr_pure_interface members in linux build.
* [`644408b`](../commit/644408bb773f56f73cf37e497ac15746de58058f)Translate st_unequip.
* [`6abbccc`](../commit/6abbccc712d2d08362442ae7b4b33bf1e1776c25)Original Steam COP ui_st_inventory.xml.
* [`f773297`](../commit/f773297c7896687730e2b9022b83e59835d95820)xrCore/Threading/Lock.cpp: use CRITICAL_SECTION for Windows because it's faster.
* [`489cbd6`](../commit/489cbd6cb6de204ce136855d19fe38f453b47cc4)Updated luabind to the latest version.
* [`5c4770b`](../commit/5c4770bbf09b80e742403c16fb9d8374be8ba9ef)LuaJIT: update to the latest 2.0.5 version.
* [`2e06299`](../commit/2e06299f8e996cb38c1415604897f39c76596362)use github.com/LuaJIT/LuaJIT with custom luajit.cmake in Externals.
* [`e06400e`](../commit/e06400ef027ab1dd623902441470cdc4973fe8f6)xrCore: build information (branch, commit hash, CI, CI build ID, builder).You will see at least branch and commit hash, other info will be shown depending on it's availability.
* [`29bb39f`](../commit/29bb39f74e10f98e86ed1660bd1c93e99d0811c3)CMake: reworked SDL2 lookup & update depended projects.
* [`d16dfa5`](../commit/d16dfa541b202fdc836c90c30648766201875c65)CMake: now using lib & includes, found by CMake.
* [`2e1121f`](../commit/2e1121fdbcff4a422e6be77d2772bf96ad1b4480)update luabind to q4a/luabind-deboostified branch xray_new.
* [`cc2474f`](../commit/cc2474fe492579e61d0b10be9ce1ec9acd30ac79)AppVeyor: new access token.
* [`8a05f88`](../commit/8a05f88ef51c65600edafd31ba1f1dcbfead8b0a)Layers/xrRender/xrRender_console.cpp: renamed r__tf_mipbias -> r1_tf_mipbias.
* [`1fb38b0`](../commit/1fb38b01b1d5881e2d9ab7386eb7b47c79be422e)Always use BugTrap to produce minidump.New command line key -detailed_minidump that produces more detailed bump than usual.
* [`28d317f`](../commit/28d317f6cb3f4a835afd2f751e9d5ee0185fe95f)xrCore: renamed MhHelpers.h|cpp -> StringConversion.hpp|cpp.
* [`3774f79`](../commit/3774f7914cdc8ff6f87f9bd81d48255e27aa6df0)AppVeyor: disable compilation in Previous Visual Studio 2017.Formatting.
* [`b9026bf`](../commit/b9026bf0951cb55674c45ee5d4218ed3d3e82a03)SDL2 support.
* [`c6bbc9c`](../commit/c6bbc9c866a6c4db004f2f34d1446c3bcb9a438e)Now, when you press Alt+Win, the window becomes transparent..
* [`313b87e`](../commit/313b87e487c4e319766328db677a2d07c521d875)Update Linux build dependencies: FreeImage.
* [`e27c4da`](../commit/e27c4da84cf7cf6734ef36fd73a08d9bb7dce777)Proper UTF-8 <--> current system codepage conversion.
* [`50511f1`](../commit/50511f198664a6f7ffddcd50dc2d745012d917d0)xrCore/xrCore.cpp: setup SDL log callback.xrCore/xrDebug.cpp: a bit of formatting.
* [`49bba13`](../commit/49bba13913b5f775fba3b68216c26d2e3f6fd5c6)xrCore/xrDebug.cpp: setup an assertion handler for SDL2.
* [`cf7eea6`](../commit/cf7eea67e67a343bc41a535a837defe2fdc89c80)We don't need to include dinput.h anymore.
* [`30b28c4`](../commit/30b28c42243c74a4a132de3965a709732d5fe5d4)xrGame/xr_level_controller.cpp: reformatting.
* [`1d111bc`](../commit/1d111bc857759ce5df9c8d49ada9ce87dd01dc37)Update Linux build dependencies.
* [`ac669b5`](../commit/ac669b5fb9ebe374440eeb97bfacd472901dbbc6)xrCore,xrCDB: replace cpu features on SDL.
* [`b7f0d7e`](../commit/b7f0d7eb7a399cb224db5558d450833428707c04)Inertia of weapons from SWM 3.0.
* [`a3d92ea`](../commit/a3d92eaff66c6a7fca356466bbfe977d7f9e5c64)luabind: update submodule.
* [`7d819cf`](../commit/7d819cf29b569cfd7f517eff3fb5a5fefb45a0bc)xrEngine: hide include xrSASH under define for linux build.
* [`873b25a`](../commit/873b25afbd7de3e980213c73c5355ee631c413ff)travis: upgrade dist version.
* [`9696985`](../commit/9696985601bdcfbec26f0219f4ad5705a7867b9f)xr_3da: now build on linux.
* [`9054094`](../commit/905409452530caaf27fca157e7b5fb340812654d)IMainMenu::IsActive marked as const.
* [`75e8e0f`](../commit/75e8e0f5af6e7e46763bb7fb651ebfc3c076449f)Support for exclusive input mode.Tweaks for window hit test.
* [`06355bd`](../commit/06355bdd9fb24879b821a38fea968717af270111)Revert some changes by @eagleivg.
* [`d47af9c`](../commit/d47af9c7dcb867bfb66c2820f7170d2bdda5a7bb)Preparations for UI restart command.
* [`fb14703`](../commit/fb14703b785e9e15033af7825a64ca169922076a)IMainMenu::IsActive marked as const.
* [`44657a1`](../commit/44657a1a1e7bef8b9b76d9d50883001afda0d40d)Support for exclusive input mode.Tweaks for window hit test.
* [`dcf2a0e`](../commit/dcf2a0e48b178432178cef85a169edb3a304d80a)Replaced strcpy, strcat and sprintf with xr_* analogs.
* [`6c621a1`](../commit/6c621a1fbd68a1dd998d8ab33f073cf05227e29b)xrCore/os_clipboard.cpp: use SDL2 clipboard functions.
* [`792a4d2`](../commit/792a4d2cc962e052fbbb3a7a3c1dfc53c7b031e5)xrCore/xrDebug.h|cpp: you should use xr_sprintf, not sprintf.
* [`dc31802`](../commit/dc318022915b1274173db869089dae675b40db1b)CMake: refactoring projects dependencies.
* [`29a2ffe`](../commit/29a2ffe73593b51aa4ea31c00d356fc448c5e227)xrEngine: now build on linux. WARNING!!! TextConsole excluded from linux build, dedicated server unusable!!!.
* [`1cc41f2`](../commit/1cc41f2fbb8e1ecb389fd1cdf7c2970ac5d8d952)xrCore/xrDebug: support for SDL2.
* [`d405c89`](../commit/d405c89ff2dc3c51910dbc770e2c2bfe8abe32aa)xrEngine/xr_input.cpp: update input before processing it (it is realtime now).Mouse updates happens much more frequently, so it should be updated after keyboard.This should solve reaction delay problem.xrEngine/Device_initialize.cpp: Init only SDL Video.
* [`bf0a269`](../commit/bf0a2693bccd35e0471da9debbafd5f375083c4d)Support all keyboard keys supported by SDL2.
* [`412b888`](../commit/412b888ab2e9253c754daff4b834d28eb9ea65c2)xrGame: uncommit forgoten mouse dik_to_ptr.
* [`0a1a0a4`](../commit/0a1a0a418eb2913ec36dd45f4ffa74d24a4642b9)Allow window dragging by ALT+WIN combination.Console command center_screen that centers game window on execute.Dropped support for -draw_borders command line key.
* [`569772d`](../commit/569772dcfe23b39778fdcf8cc14f85580553f027)Replaced SDL_Scancode back to int.xrGame/key_binding_registrator_script.cpp: reformat.xrGame/xr_level_controller.cpp: reformat.
* [`96a90c4`](../commit/96a90c461f601778ceb30ef961a774aa6de3ae2a)Support horizontal mouse wheel scroll.
* [`39581cf`](../commit/39581cf672507e43ac3376c00221fd440f658afc)Mouse works as good as it was before.
* [`9d69aaf`](../commit/9d69aaf5852fe6baad1a4cfddcea6beff5dc6ce2)Formatting changes.
* [`c1d8b9d`](../commit/c1d8b9da9b8579f3c8549f892eeb8f81083424bf)xrEngine: refactor event loop.
* [`5c19b76`](../commit/5c19b760091aaf3d635d0ccdfdff4d76c8df84bf)xrRenderPC_GL: replace includes for cross-platform.
* [`d30bf5c`](../commit/d30bf5c02c8806f6a2ca1783bb4e8040d011acf4)xrEngine: restore dummyController.
* [`d82b014`](../commit/d82b014dd79d7e4786f6de676bcac5869e5f3c04)xrEngine, xrGame: replace DIK_ on SDL_SCANCODE_.
* [`b3e56d3`](../commit/b3e56d3a5cb9098be2292900b75ea3dc61757df5)xrEngine: refactor.
* [`264f30a`](../commit/264f30ae14d8e942a89f2770fb4d448e49367814)xrCore, xrRender, xrEngine, xrGame: initial SDL2 porting.
* [`f9b5b5e`](../commit/f9b5b5eba5e4bb1532a5186a238e3f93793fe1f5)Replaced strcpy, strcat and sprintf with xr_* analogs.
* [`896f847`](../commit/896f847cc3e38069a43c941850ce8081efd8362b)xrCore/os_clipboard.cpp: use SDL2 clipboard functions.
* [`ebba48b`](../commit/ebba48b36103ace9117667247e0371481ad66b1d)xrCore/xrDebug.h|cpp: you should use xr_sprintf, not sprintf.
* [`86dd005`](../commit/86dd00594a241900da633ef3de8d89c90ddb0083)CMake: refactoring projects dependencies.
* [`054f7e5`](../commit/054f7e557ad709118e80212fd7ce6271b2064c78)xrEngine: now build on linux. WARNING!!! TextConsole excluded from linux build, dedicated server unusable!!!.
* [`75cc0c8`](../commit/75cc0c8a046024339c332f4670295079bb548bc1)xrCore/xrDebug: support for SDL2.
* [`213c011`](../commit/213c011edb9cd7d6b4cbaba1501fde1dd30027cc)xrEngine/xr_input.cpp: update input before processing it (it is realtime now).Mouse updates happens much more frequently, so it should be updated after keyboard.This should solve reaction delay problem.xrEngine/Device_initialize.cpp: Init only SDL Video.
* [`c33a1af`](../commit/c33a1af65d0199162d70432192f52fd0c1d7013a)Support all keyboard keys supported by SDL2.
* [`76a9398`](../commit/76a93980d4aa31d58bdd6bb28b729b21e1644cce)xrGame: uncommit forgoten mouse dik_to_ptr.
* [`0be004e`](../commit/0be004e8ea42ecf358de396b29e30450f7407d6b)Allow window dragging by ALT+WIN combination.Console command center_screen that centers game window on execute.Dropped support for -draw_borders command line key.
* [`388bd1e`](../commit/388bd1ef8acd3ed47e30dacadb9263a7f14b039b)Replaced SDL_Scancode back to int.xrGame/key_binding_registrator_script.cpp: reformat.xrGame/xr_level_controller.cpp: reformat.
* [`9a8eccb`](../commit/9a8eccb32601c2ecd744db3c7a0405f6db22a3d2)Support horizontal mouse wheel scroll.
* [`be4712d`](../commit/be4712dabed8af76f14e1cabc92c8eb337e8fded)Mouse works as good as it was before.
* [`92be298`](../commit/92be29881512931c07d8b1fa452f7d5ae30031d6)Formatting changes.
* [`727846c`](../commit/727846cbcecb509955a91a3e89b96d716945d56d)AppVeyor builds now will be marked as such in the log.Manually builded engine will be marked as custom build.
* [`d1ff686`](../commit/d1ff686d6cafcb4789cfb879ca2cba7b3aac22eb)xrGame: textures_descr path now uses current UI style path.
* [`d354433`](../commit/d354433c45fa9196dc62844afa644bbd0fec7cca)New options that allow you to configure dynamic wet surfaces.
* [`290d9f2`](../commit/290d9f27b5faad273c579c8a804f1aefc1abeb73)xrEngine: refactor event loop.
* [`77b4b2b`](../commit/77b4b2b0dca86f60499d1812d3bf091c01e407c9)xrRenderPC_GL: replace includes for cross-platform.
* [`83a1132`](../commit/83a1132066d6334f383c02fddd09b18747cb750b)Refactored gameplay settings tab.Now you can change ui style in the settings.
* [`e5113e2`](../commit/e5113e285fc498dd173c36589260d075ab6baea8)Ability to have interface styles.You should place them into gamedata/configs/ui/styles/.Basically, it's just new UI folder in old UI folder.
* [`9bf69e5`](../commit/9bf69e5d456bd151232b46459ac6eb0c5ae43248)xrGame/GamePersistent.cpp: code cleanup.
* [`6ece060`](../commit/6ece06081ec96b20602e6490ae0d9c1038f756e2)xrEngine: restore dummyController.
* [`fe22f63`](../commit/fe22f63676253ded180e40f37a3aec4c3c52d66a)xrEngine, xrGame: replace DIK_ on SDL_SCANCODE_.
* [`ce36942`](../commit/ce369424815dd6ceada85417d03ffe8eaa47bd28)Detail objects shadows..
* [`fc67c11`](../commit/fc67c111510950d97afc5ac598fc703e1e4e913d)xrEngine: refactor.
* [`e1e6db1`](../commit/e1e6db17a18e67477216741285f03fb187c9c65b)Details casts shadow from dynamic lights..Console command r2_sun_details renamed to r2_detail_shadow..
* [`0099d76`](../commit/0099d76eac2f1f2a8218e4df802d45b7c54602a2)xrCore, xrRender, xrEngine, xrGame: initial SDL2 porting.
* [`c978c6b`](../commit/c978c6bb06fd2033189883bceb5387ef01b93dda)Disabled log spam "Invalid vertex for object ...".I had a mistake with expression... But whatever, let's crash like it was.before.
* [`ced80b9`](../commit/ced80b988a36bf495d04c8a3837a4d7a4956fd88)xrRender_GL: allow shadow map size change from settings.
* [`a4b8c36`](../commit/a4b8c367b789c09c3874c0073ad0ba5bbeeaff9d)Corrected precision control for x64 architecture on Windows.
* [`ccb1460`](../commit/ccb1460389196bc99451b86294b4fff470978e46)the case of letters in include strings has been changed.
* [`6755560`](../commit/6755560354c2035e22aa26c10b336fa7c25174cc)Corrected precision control for x64 architecture (#219).
* [`1e5a470`](../commit/1e5a470767ecad16c78d824dec5cf7af4d13ea7a)update gitignore and windows build instructions.
* [`a96b640`](../commit/a96b640b287f88cbf59859f2c786a4db2953d23f)simple rename sound.* to Sound.*.
* [`c31911f`](../commit/c31911ff6197966ab4375fdde0c1af68a36ffbca)The case of letters in include strings has been changed.
* [`2b53d37`](../commit/2b53d37b35dc884057179f2727f2c72a15b1d7b5)simple rename sound.cpp to Sound.cpp.
* [`259e035`](../commit/259e035ff9e5945a690f7563768d477c230b5ae6)src/xrPhysics - the case of letters in include strings has been changed.
* [`65b7a4d`](../commit/65b7a4df769d8868abcf2a1ca91c250cef882ebc)src/xrSound - the case of letters in include strings has been changed.
* [`4fae25f`](../commit/4fae25fb7e55eb1c5a63479da586e9cfc5ef7429)src/xrScriptEngine - the case of letters in include strings has been changed.
* [`22b70d2`](../commit/22b70d2d00601be7e1711a54e2db230872ee8bd2)src/xrNetServer - the case of letters in include strings has been changed.
* [`a1dfcaa`](../commit/a1dfcaadcef81bab5066abf07fdf1ac49033078b)src/xrEngine - the case of letters in include strings has been changed.
* [`03c43e4`](../commit/03c43e4667e3a7f709a1054adc2d279630a1432f)src/xrCDB - the case of letters in include strings has been changed.
* [`4b8bc38`](../commit/4b8bc38f779dc66ae624821998ff7a557fd9b09b)src/xrAICore - the case of letters in include strings has been changed.
* [`6bbba0b`](../commit/6bbba0b381fde7d0326276541fac0b02d973c6dc)src/Include/xrRender - the case of letters in include strings has been changed.
* [`dcaf8a7`](../commit/dcaf8a7b178c0f4e6098f7fdb54c83274083fdd8)The case of letters in include strings has been changed: for Externals/OPCODE.
* [`887a253`](../commit/887a253668314fa53023ea49d1109c103cce8579)update list of Windows SDK packages in build instructions.
* [`90864ad`](../commit/90864ad793a412b007c5e046da5f848c58916e1f)Correct sunlight direction & mipmap bias control for DX10..
* [`4a76ded`](../commit/4a76dede09fe7a4a0b23aa6801543a8beb8f9f1f)Implemented mipmap bias control for R3-R4..
* [`a0c7726`](../commit/a0c77262d7243a04fcb43c46fafac3f7eb585f68)Correct sunlight direction..In all original stalker games it is slightly pointed up for some reason.so light direction wasn't synchronized with actual sun position..
* [`9fd2d99`](../commit/9fd2d991013d9a2c60a951833518d465e464ffaa)R1 improvements..
* [`10ae347`](../commit/10ae347e5d2044b3d0ae012589b94483e4c249c4)R1 lighting improvements..- Dynamic objects are now rendered with detail texture (if they have)..- Detail textures are now affected by dynamic lights..
* [`8e0176b`](../commit/8e0176b327879723b196b73446a00c0c488de317)Detail objects are now affected by fog..
* [`683e54c`](../commit/683e54cb3f221f703a33026bd6d6ac55e0d16afe)Disabled precompiled shaders usage..It isn't the shaders cache..In the patch 1.6.0.2 GSC had put some pre-compiled shaders for r1, r3.and r4 in game resources and without this change game will not load.shaders from gamedata. Unfortunately, level load time increased..
* [`16b97d4`](../commit/16b97d46e63bc532c427286feaaa8c8a9f3e9b8d)translate comment. Update linux build instructions.
* [`8fac2dc`](../commit/8fac2dc15e3308df7cb905e437d439dd51946d05)Rename tri-colliderKNoOPC to tri-colliderknoopc.
* [`2c1400c`](../commit/2c1400c281b0232b35280659230fd2966a5865f2)travis now build all branches.
* [`253526c`](../commit/253526ca9ccca82dd8645456139d8a7dd7ad200f)Change few Externals to upstream xd_dev version.
* [`c1e7579`](../commit/c1e757903683cf248cfd01c3e2bf97f3b6d2cdb9)Corrections for XML files.
* [`9f85c41`](../commit/9f85c41ee11b526b8992df7a14ecdb9c580d8d8f)New CUIProgressBar mode: from center to edges.For example, you can create loading screen like in SoC/CS with this.feature.
* [`80b3c99`](../commit/80b3c99d6c2c285f8dbdbd5e4c4d9feab1f44b4b)xrCore: implement CPU::Detect() (Unfinished!).
* [`eb54dac`](../commit/eb54dac6df48bd70fbb42e5c6e365106d35179eb)New console command: r2_smap_size.You can adjust shadow map size from 1024x1024 up to 16384x16384 pixels with this.command..
* [`5b68e8e`](../commit/5b68e8e1cfb866e929bb3bbacde04525cd725866)Increased mipbias to [-3, 3] from [-1.5, 1.5].
* [`9772aba`](../commit/9772aba3adf2d248471efd8b7f67d522d679adc1)xrCore/XML/XMLDocument.cpp: adjust error logging.Now it's at least easier to find errors...
* [`126161c`](../commit/126161c94c6281f5fd7037f0b6c0da60cbd667a0)Updated build instructions.
* [`28fd68a`](../commit/28fd68a31b350170956eb6c0127a13a51b332580)ODE: replaced pos and R with posr.Syncronised with ODE 0.6 files:.error.cpp.collision_quadtreespace.cpp.timer.cpp.util.cpp.stepfast.cpp.
* [`1b8ecad`](../commit/1b8ecad46e90bf04565f31231e50b5954a8c37cd)xrAICore: now build on Linux.
* [`00b6278`](../commit/00b6278e47ba61dc11709b043ca2d8f8e9237464)xrGame/player_hud.h: changed initialization order in constructor.
* [`756c9c0`](../commit/756c9c0e695d1b1b90c3b2baee1fd7513d164110)commented out broken MinGW building.
* [`6868992`](../commit/686899221fd191f5cddb02d0421326aa112699de)Initialized unitialized variables in the constructor.
* [`b7797f8`](../commit/b7797f8903cdae2f4a66e01b5c4f5060df443d48)xrSound/SoundRender_TargetA.cpp: Refactored update() function.
* [`728c49f`](../commit/728c49f0ec77d2d9826322f14c1bf75bffa3f849)xrPhysics/PHObject.h: NetInterpolationOFF() now really disables net interpolation.Remark: NetInterpolationOFF() is unused.
* [`3e334e4`](../commit/3e334e43c9a12bea4616e52c266bc74a644453d4)The "Sleep" hint will no longer appear on the load screen.
* [`40fc8b4`](../commit/40fc8b473cf273bebfa221b2232cc692d6757b3b)DX10-11: workaround for crash on x64.Thanks @abramcumner.
* [`4b55def`](../commit/4b55def2f307b922f41c19e61d5b9dc3c2c3e0d4)Update WindowsTargetPlatformVersion and LanguageStandard for vcxproj.
* [`2b80c0b`](../commit/2b80c0bb85b3c987818ad023742d703c34c1f63f)set LanguageStandard=stdcpp17 for ETools and xrSound. xrSE_Factory still stdcpp14.
* [`a829026`](../commit/a829026e0ab624c67eb1e9375a8486e7597318e0)change travis image to linux branch.
* [`9864943`](../commit/9864943766f4a9f1ac833e965ed89b5ad8a0487a)ODE: renamed CappedCylinder to Capsule (as in ODE 0.6).
* [`f1a368e`](../commit/f1a368ef6679fab184562c8a6d9a56777367db8e)Updated LuaJIT submodule.
* [`ce61a9b`](../commit/ce61a9b22700854337c8be620f264e1f040daf01)Update CMakeLists and some code for building on Linux.
* [`3e4cf54`](../commit/3e4cf54160ef799f3196f1cf6f8237fd5a9460bc)Just some formatting for r4.h and rgl.h.
* [`b7f5c3c`](../commit/b7f5c3c121ff0cfd3c963b5860de0d58cee121c9)xrRender/ShaderResourceTraits.h: renamed shader variables  (*s -> sh).Plus formatting.
* [`dd342d4`](../commit/dd342d4be45625b970d0d2b0d5a13cd1cae23f5d)Renderers: allow to fallback to stub shader if there's compilation errors.
* [`9c80b2e`](../commit/9c80b2e650d7ddc5c4db77376f8c6085bdc0ce58)more MinGW work. Can't include mingw32\i686-w64-mingw32\include\float.h.
* [`f5a79b2`](../commit/f5a79b28b82ca4f9ee2cb96b74947d8f88d8e869)Update CMakeLists and some code for building on Linux.
* [`37b44a7`](../commit/37b44a76f67bab01874107062cd066a29826c233)Update glslang.
* [`d21e34a`](../commit/d21e34a32378e01d161d4dfbf2e6c0827a2f4cea)RGL: preparations to use ShaderRecourceTraits.Allowed Hull, Domain and Compute shaders for OpenGL Renderer.
* [`41f23c5`](../commit/41f23c5d9c0cc0105107cb839e8c984039c6a76a)R1/R2: shader compilation code cleanup.
* [`d757f8a`](../commit/d757f8a73181ed74f136b444cad65e4067bd7f22)R1/R2/R3/R4: create vertex shader using ShaderResourceTraits.(R3/R4: only partial code replacement).
* [`2c2a2a1`](../commit/2c2a2a1b57adbe2a3bf6b7d50d238d12733609fb)R1/R2: create pixel shader using ShaderResourceTraits.
* [`e9e25dc`](../commit/e9e25dc7f6c050a92b1b860b63dde6ff670ccd1d)xrRender/SH_Atomic.h: vertex shader rename (vs->sh).
* [`5708cd2`](../commit/5708cd26940603dd02c1f8beda35e458cd61dedc)R3/R4: create pixel shader using ShaderTypeTraits.
* [`f55f7ff`](../commit/f55f7ff1a95d90dff8634ab38be176037e5bee63)xrRender/SH_Atomic.h: pixel shader rename (ps -> sh).
* [`d4548cd`](../commit/d4548cd1700aab191f421e5b358c5e87c936099b)xrRender/ShaderResourceTraits: allow searching shader entry point in the shader file.
* [`4cfc50d`](../commit/4cfc50dc6a73b9002fbd881fe0163c86b36f2384)xrEngine/EngineAPI.cpp: optimization.
* [`c5a5899`](../commit/c5a58994b7fc5fd848b64d01900dc3c62cba8369)xrCore/ModuleLookup.cpp: rename methods according to the code style.
* [`65559cd`](../commit/65559cd50bd75aaddab641e5375635c3e3484137)xrCore/ModuleLookup.cpp: Linux implementation.
* [`b1acf0b`](../commit/b1acf0bcdeba3b2febb36f2b2efdd8e1ac4f0730)xrRender/SH_Atomic.h: rename gs -> sh.
* [`91d090e`](../commit/91d090e2245c0fea68ea45d01cc8e84bfee36ce5)xrCore build on Linux.
* [`a0b7490`](../commit/a0b7490d4a93308710fc770d33d7353be57aa1f9)xrCore: translate commentary to EN with accordance guidline reccomedations.
* [`293136e`](../commit/293136e90b0387c6d667d9ae42f24c78d7be9a00)Revert OpenGL hiding.constify mode.
* [`e9baff9`](../commit/e9baff910e34a5fd61dace6f5c6de24d2f9d4b22)AppVeyor: Changed default engine folder to bin.New build package script.
* [`1cd255f`](../commit/1cd255f497c86be874eed82359d4f10a1546ef6e)appveyor: disable installation lua51, enable msvc build.
* [`b879c43`](../commit/b879c431cfb9d3e80e1b567ca7c9dbe6ad289df6)Revert using luabind.cmake. Use luajit for luabind. Part 2.
* [`5d7e0dd`](../commit/5d7e0ddf8be717699421f3c7beec3cc2166ff886)Use luabind.cmake instead of luabind/CMakeLists.txt. luabind now depends on Externals/luajit.
* [`d514aa9`](../commit/d514aa9ac8d70a829b3819852eb87aa5254f34fb)AppVeyor settings update.TODO: insert token!!!.
* [`15b8864`](../commit/15b8864556eeafdc4dbbf7deeb152641b17bb7a6)xrCore: replaced string conversion on std function.
* [`04a3ca4`](../commit/04a3ca47c87e8e4404c46c89b7bce7480aeb839a)prevent CTD with -nosound (close #168).
* [`0ec18b1`](../commit/0ec18b18ab5ab5cbb56da8848f4f826e7ebc5074)prevent CTD with -nosound (close #168).
* [`243b268`](../commit/243b26864101b394a79a9d47078371a739ec4ea0)xrCore: implemented Event for Linux (from LumixEngine under MIT License).
* [`6772c65`](../commit/6772c651543825db21eb5cb3b74db0062be47bf6)xrCore: now build on Linux.
* [`253aca9`](../commit/253aca9539a3e846c406cbb4f899b8922bd51ba2)xrCore: implement Linux xrMemory functions.
* [`1f8ead6`](../commit/1f8ead65730a2ed3f7fa721ec48dbf20de02cca7)xrCore: detect cpuid feature from q4a.
* [`05ddf65`](../commit/05ddf6503b23a34f6de1be59003b934f03dd2597)xrCore: implement control FP calculations for Linux.
* [`865d540`](../commit/865d540f0ab5e2fe71d1475305c276ecfe89be93)xrCore: hidden under define functions of clipboard.
* [`51f9706`](../commit/51f97067534a8fbc365213f216bd306d80b571af)xrCore: replace _fullpath on realpath for Linux.
* [`327ae8c`](../commit/327ae8c61f3d4a52423eab5c7046dda0687bc469)cleanup appveyor. Part 29.
* [`8f2a99e`](../commit/8f2a99edafd7c45ac84d10472d2383df607cc196)xrCore: replaced _findfirst/ _findnext to glob for Linux.
* [`9fa8d23`](../commit/9fa8d23df46ff0e170859da995d447791a6faff0)xrEngine/main.cpp: cleanup RunApplication() a bit.
* [`3291f1a`](../commit/3291f1aacc9ba3540d5ceb632932535a52094cff)xrEngine/pure.h: refactor pure processing.This gives increased debuggability.
* [`e2651d9`](../commit/e2651d921af657b3d6a33acbb46b54e8ce3df580)Common.hpp: include FSMacros.hpp.
* [`e6f98b0`](../commit/e6f98b064a144381902730ea6c6ff2a1ff26bd7b)Plugins: use already defined macros.
* [`b0ceaef`](../commit/b0ceaef194c19632936c32d76f21781538b15fab)xrCDB/ISpatial.h: use uintptr_t instead of intptr_t.
* [`015bfac`](../commit/015bfacf5e3c2ddc50c86289ebd15ff66b853f09)Use explicit type instead of void*.
* [`e75eea6`](../commit/e75eea64367b0538b8da3f069d650fa6634584fd)More linux port for LocatorAPI. Part 1.
* [`4742925`](../commit/4742925ef9b2118c6e216d0ca3129a6794398d43)more linux port. Some files of FileSystem part was disabled in cmake.
* [`5a11dfe`](../commit/5a11dfe5366555d317378dd2427d6d27188385d5)linux: ULONG_PTR is not pointer to unsigned long, it is unsigned long type used for pointer precision.
* [`e6bcf2e`](../commit/e6bcf2eed3c921945bac721f2fda116cb35e86eb)more typedef-s for linux.
* [`ae72922`](../commit/ae729223325b4a95960d3a5aacdb55c82942890e)linux: clsid.cpp builds. _std_extensions.h updated from Kaffeine/xray-16. CXX flag replaced to std=c++17.
* [`45bf650`](../commit/45bf65041aab931a3ab393df40d1b1a6d83f14d4)update appveyor.yml and README.
* [`61ca1fa`](../commit/61ca1faaf8fb1412daa1a1b2280b9584769e4a7c)update appveyor.yml from OpenXRay/xray-16.
* [`c8d390d`](../commit/c8d390d366add7338f01898e301dc648825abb6a)use std=c++14 instead of std=c++11.
* [`9ced874`](../commit/9ced874a1cbb06ebce8b59ec81963fde1eb9efb8)use "#ifdef WINDOWS" instead of "#if _WIN32 || _WIN64" for xrCore.
* [`e7bd549`](../commit/e7bd549f0eef4d696b54623c3d03b68221f49a50)update Windows build instructions.
* [`772a315`](../commit/772a315e5a5940d1c1931ebe8a553db736ec54a5)update .travis.yml part 5.
* [`85142a3`](../commit/85142a38f440f5f8a5eb48b02ea1ceba64499927)update .travis.yml part 4.
* [`1d46ab4`](../commit/1d46ab45a689394b28e4d3fd85cfdebd3d23377d)update .travis.yml part 3.
* [`e72c59a`](../commit/e72c59adc56edf8b102141fbf5799e14060daafa)update .travis.yml part 2.
* [`ad2f9c4`](../commit/ad2f9c468d66c59392a50ee33a9c42d01d9b79ae)update .travis.yml.
* [`038e5c2`](../commit/038e5c23f1015b2d5b73487c8dbf63e6dc54a5d8)luajit: now building without errors both Windows and Linux. Part 2.
* [`591a7c4`](../commit/591a7c4887dcb1aac0e561ecdb73802fc8b95f61)luajit: now building without errors both Windows and Linux.
* [`1bfa25f`](../commit/1bfa25f952dd8f330543bde1ee2aba183ccd7f42)change submodule luajit. Now q4a/luajit contents CMakeLists.txt and *.vcxproj.
* [`bd7a1b4`](../commit/bd7a1b4f6a49ecc715399119a1cecc61154e8865)update appveyor url, svg and config.
* [`0ae638a`](../commit/0ae638a8318589dec855e1a6846f321f13e2a587)create own appveyor.
* [`79130e1`](../commit/79130e162fd14cdd3fd79cfb400767a662bad5bc)more linux porting, but still build failed at 86% in xrCore.
* [`23d25a2`](../commit/23d25a21879a29e3af19b02143828808eedf17cd)Minor cleanup and correction. Nothing important.
* [`07d57d7`](../commit/07d57d7114cdf9d71f086cc1c5a31900e8ce5f5a)Multithreading: use tbb::parallel_for to calculate RASTER-triangles.Changed prefetch log.
* [`e63fb12`](../commit/e63fb125deaab703b7e77e6db2afc9519e158bf5)xrPhysics/Physics.cpp: use std infinity instead of just flt_max.
* [`82c19a1`](../commit/82c19a15185cef8d52627225dd15347086e91e60)xrAI: less memory usage when computing covers.
* [`2363442`](../commit/23634425e3ad630606479825a281371a5f7b2701)xrGame/ai/monsters/monster_enemy_memory.cpp: used range-based for in loops.
* [`ebefabc`](../commit/ebefabc9027d1f348d20bb4902f7f613e0e0e350)Exported YAML from AppVeyor website.
* [`5732c80`](../commit/5732c807bfe57e3fe827d386224f7ad9812ddd09)Allow resolution less than 800x600.
* [`90dec4c`](../commit/90dec4c36209a5a9d1c8cadfc452e12631adefd4)Optimization: don't create unused recources.
* [`60fa0f9`](../commit/60fa0f9f2dd20ee16b36753cad7e7dac93956469)Different rt_ssao_temp creation for HDAO Ultra and SSAO Blur.
* [`287b0a6`](../commit/287b0a687824ee09eb554689b50f60f7d28975a8)xrRender/HW.cpp and dx10HW.cpp: code cleanup and refactoring.
* [`6a86c73`](../commit/6a86c73ceb67c2701473ed36102e75d7a8409683)Synchronize some files with 1.6.0.2.
* [`18ef7a0`](../commit/18ef7a0642e366ec6d10e02259fe78e610c9699b)Refactor available video modes processing mechanism.
* [`3e6922e`](../commit/3e6922e7ca4d61c94ab1a3084d1f83c117709f7b)Eco render only in main menu.
* [`06ce6a6`](../commit/06ce6a6b1831832d320aab7b6186af094cab4b41)xrCore: calculate build id once.
* [`8131106`](../commit/81311062cd575be331a5d453ea567ab96f8692ae)xrCDB: minor cleanup using C++11.
* [`067a10d`](../commit/067a10ddc01892836af30bdcde05bbe7ce2a2571)xrGame/obstacles_query.cpp: cleanup.Thanks @abramcumner.
* [`4038665`](../commit/4038665d08eaea63d59b91979838a1616327a80b)Layers/xrRender: code refactoring and cleanup.Minor cleanup for other files.
* [`705f90a`](../commit/705f90a292d47dfaa8a56be6389bab546e58b4c5)xrEngine/xrSheduler.cpp: Rename T -> Item.
* [`013fbe4`](../commit/013fbe4c7725d26e3e3048672323e65ec24edb02)Cleanup engine sheduler.
* [`992096c`](../commit/992096c97db84de42add6df92a8c219ce9e3cb0d)xrCore/math.h|cpp: cleanup.xrCore/Threading/Event.hpp|cpp: cleanup.
* [`6cee0e7`](../commit/6cee0e7fc3ccebcb225e076886896056e4e5625f)xrEngine/pure.h: renamed CRegistrator to MessageRegistry.Code update and cleanup.
* [`a3bcaec`](../commit/a3bcaecd674d58166a606aa0aae16f30163d163c)Cheap render thread. Almost no affect at all..But this is a place for a possible perfomance enhancement in future..
* [`2269409`](../commit/2269409c23d66d7295930302646cc0d2cfc633b2)Show application windows right before start.Hide splash right before start.
* [`21e6e35`](../commit/21e6e359f15cdfe2bdc76a0630c4c4638cafdf04)SWM: Ported main "Second Viewport" code ("Real" 3D scopes).
* [`fe7cf48`](../commit/fe7cf485d1ec175c20dacd80745b8976b18bd524)SWM: Ported xrPhysics.
* [`dab7351`](../commit/dab73515bcce66f6e5c8010f37ae1e8991375c22)xrECore: work in progress.This is a test and maybe everything will be made in a different way.
* [`7124ea7`](../commit/7124ea7a0de77140c824e8fc0b879e995a29a9e4)SWM: Ported xrEngine.
* [`be8a221`](../commit/be8a2217bada9cb92b9d15d7325c31604cfbd9f2)SWM: Ported xrRender.
* [`a6ccd21`](../commit/a6ccd21365ecb50a7ef6dcf7559f246d568daa18)SWM: Ported Include\xrRender.
* [`abdb242`](../commit/abdb24269d8f76366a0a154585691c5d3339611a)Reimplement stack tracing using DbgHelp library..
* [`35ae230`](../commit/35ae230219626dd4af102903e098202221224898)xrECore/ELog: async invoke in ELogCallback.
* [`131f62d`](../commit/131f62de8f495c47fff797d36f045588138b0989)Replace std::vector with xr_vector..
* [`35752b0`](../commit/35752b0077d9c3487ef2f0373961e4b81411d7d6)In fact, the log is created and destroyed by CLocatorAPI..
* [`bf5ed0d`](../commit/bf5ed0d53078b01baf944f31bc4d2e872aa8827a)Small refactoring and cleaup in xrCore..
* [`b1b2982`](../commit/b1b2982b49a97b79282c9522065d41b65bef2669)xrECore & xrEditor: restructure and cleanup.
* [`e70f89b`](../commit/e70f89b7ed73f2021c581da7d8b37d04de38938a)xrEditor now can save position of it's panels.
* [`10a1478`](../commit/10a1478e1833bbb2a72be526cc2935f75953ab54)In this case, it makes no sense. Resetting to default values and later will be reinstalled by calling _initialize_cpu..
* [`e919282`](../commit/e919282270f79af437b2ef04939ce19b8a35efe7)In the DllMain function, it is not recommended to call CoInitializeEx. Moreover, the call occurs in xrCore::Initialize..
* [`bd50031`](../commit/bd50031c879b136affe9f94b85c64c29a942271a)Use unique_ptr for FS and EFS ptr..
* [`9608825`](../commit/960882555784cfe77214bb61e1452651d268e152)Reformat source 2.
* [`d253625`](../commit/d2536250eee0270d46f2c2abc6b1659b6b95adfd)Reformat sources.
* [`4a0d27b`](../commit/4a0d27b3fdbb7fe949452e263320958b43ac555d)Reimplements the onboard functionality of the stack tracing.
* [`ac52f85`](../commit/ac52f8524a308813a6c5feb04578c300a123a4f4)Update splash sources.Big version almost matches small version now..Deleted unused background in small version (with home on the left).
* [`243c7c7`](../commit/243c7c7178c118a7821bb15dcdef6baab32592e5)Replace std::vector with xr_vector..
* [`f387afe`](../commit/f387afe1d579e82190b8105026fbf6e23a8a3608)xrEProps: ItemList work in progress.
* [`d622b6e`](../commit/d622b6e24f3bbf23329941164accdb460eff7167)xrCore/xr_trims: support xr_string for _GetItems().
* [`2b3140e`](../commit/2b3140e07765eeff2ee1f56ef62cd391f8fdb56a)xrEngine/LightAnimLibrary: use xr_string instead of shared_str.
* [`0b190db`](../commit/0b190db3159f01706e8584ea95484b927df5ce5d)Work of Memory..
* [`96b6690`](../commit/96b6690a05b3949ebd76deaf0557eef34b6ff0f6)xrEProps: work on ItemList.
* [`4fa07eb`](../commit/4fa07eb43e471d65b314dc2611b0193382e317c1)xrEProps: TextEdit – done..
* [`5c028f8`](../commit/5c028f80158d15f0d41cab068a7f298ab09dd532)xrECore project: define XRECORE_EXPORTS macro.
* [`d61cdde`](../commit/d61cddeefa0117673933ebc65c8028c5b61b699e)xrEProps: Wave Form (ShaderFunction) – done..
* [`8ef9f47`](../commit/8ef9f479451594939907a7f33e72aeef5d3d5421)Work of Memory..
* [`5a5f18d`](../commit/5a5f18df4a826f83662645063579e7addc06ab9a)Replace memory functions..
* [`a2cd2b5`](../commit/a2cd2b596ee43063ba3f508fb4ab08ad0b432769)Starting with Windows Vista, the system uses the low-fragmentation heap (LFH) as needed to service memory allocation requests. Applications do not need to enable the LFH for their heaps..
* [`4f1bdda`](../commit/4f1bdda9d66595ef34bbbfe18936de1c12f47286)xrEProps: port GameTypeForm.Some improvements for NumericVector and ShaderFunction.
* [`b186ebf`](../commit/b186ebf160103adb1d480afd0e3241e0782df6f6)xrSdkControls/NumericSpinner: correct cursor accumulation.
* [`226bc9f`](../commit/226bc9fdb8411e8a5f09b7a1cf9a3a2d6e84a14c)xrEProps: ShaderFunction update.New XRay::Token wrapper for xr_token.Put elements into XRay::ECore::Props namespace.
* [`2714f37`](../commit/2714f37cadff7ad7c2e8665a2c9381fad3da5a78)Started to port xrEProps.Ported NumericVector control from VCL to Windows Forms (WIP, not tested).
* [`4dff95b`](../commit/4dff95bafe28b9934c6f60e241fe890e92d2a028)Work on CHW and reduce differences between files..
* [`16987f7`](../commit/16987f7440600c6b69a808204d88daef86f74606)Render R4 requires d3d11.dll and does not work without its presence..
* [`5aa0dde`](../commit/5aa0dde2cf60a491c649ad6a3ce35273d2ce8fa8)Modern tools for debugging Direct3D do not require special actions for initialization..
* [`10f5662`](../commit/10f5662956c8f0cf315d1f56ce95b8460841a6d2)xrRender_GL: prepare for SPIR-V.
* [`f37143d`](../commit/f37143d95370384b4f5de1e2bb3a0ed749fdd504)Reduce some differences between RGL and R3-R4.
* [`1365db7`](../commit/1365db7b3d7eb006ab7ef8bde00740d299c9e0bf)The 'static' modifier is not needed here..
* [`6f32df1`](../commit/6f32df1ddf191e73e6e4b21c9490a9fea4aa23ef)This is strange, but it looks like the 'threads' are not cleaned in the destructor..
* [`3d2060b`](../commit/3d2060b132fabd4e96a064b44c1814d944f15041)Replace shared_str with xr_string for log and fs..
* [`80433fa`](../commit/80433fa8e10d42103959525e8ed54731a5ca531a)It's wrong to allocate memory with 'new' and deallocate with 'free'..
* [`7ee472f`](../commit/7ee472f304eaef18fb67fe6743965ad63142f8a7)From now on use `-weather` command line key to run xrWeatherEditor.Device: Changed WNDCLASS from _XRAY_1.5 to _XRAY_1.6.Renamed weather editor related functions.
* [`433ad1c`](../commit/433ad1c78a7d7c927da7e5cf7f674ea146225dcb)xrEngine/EngineAPI.cpp: replace push_back() with emplace_back().
* [`f2def7c`](../commit/f2def7cf9baa18b2d57c12c573f0cfd796207c1a)xrEngine/EngineAPI.cpp: prevent possible recursion.
* [`5f288ef`](../commit/5f288ef1d14326368110d43e8f7228739c04cc4a)Revert multithreaded .thm loading.
* [`c489122`](../commit/c4891225bd1f92bba448145f7b9ae9cb027c47ba)Highlight equpped items only if option for this is enabled.
* [`dacfb31`](../commit/dacfb31239a8619c06314716b6d5ddbbc45d5906)Show game window after reset.
* [`b3c4ad8`](../commit/b3c4ad8cb80bff3043621a79681d7bc8032c25e3)Small item HUD UI render refactoring..
* [`59088a6`](../commit/59088a6b26d3ec00ace621055ca0ea678cd39824)Multithread .thm files loading.
* [`c101668`](../commit/c101668acad0789d8df37434f2c8107148a5a791)ECore: future proofing WIP.
* [`f810e12`](../commit/f810e128b87eab6543236180c95e823345d29eca)xrRender/ResourceManager.cpp: load textures with TBB.
* [`404d528`](../commit/404d528a6a427919774b8d42a38c3fe9bab0b640)Made loading stages configurable.
* [`fd56bca`](../commit/fd56bca3f163833527b3f39ad42cc89e61db4b3d)Layers: windowed mode refactor.Show game window right before game start.Check if core is initialized and use Core.Params instead of commandLine.in RunApplication().
* [`f8f2ce9`](../commit/f8f2ce98ca4dd5b380e2acb17e8c8bf8a6b3cdbb)xrEngine: splash screen creation refactor.
* [`516d22c`](../commit/516d22c216acbe0373c8f7e9350db1005fa357e9)Change default crash report email.
* [`15c2d4c`](../commit/15c2d4c7879794e17a2cc66452d72c0667438345)Editors files cleanup.
* [`235f697`](../commit/235f697eb65fdf40a6a76c3c434d6411c12375ef)Export engine startup functions.
* [`43116d8`](../commit/43116d88c5a417283ca8153e8a9bdcb3578c3df7)Second hack for broken GLSL shaders.
* [`67d3bcf`](../commit/67d3bcf5fc5ec5a89c37fd6ef88eacf15f80a4ed)Entry point refactoring.
* [`ae05a5e`](../commit/ae05a5e1f98327deb007530963308e63892b5364)xrEngine is a DLL now, xr_3da used as an entry point instead.
* [`e50333c`](../commit/e50333c3b564141d8ce849404566a8d856900de4)Autoformat xrRenderGL via ReSharper.
* [`04489f4`](../commit/04489f44e9c792f946454fd56f8391dabfade0ac)Hack for broken GLSL shaders.
* [`b8cb425`](../commit/b8cb4257538a5d4eb276f7477fe4b74e1a54b57b)Disable multithreaded texture loading for OpenGL renderer.
* [`6e250b2`](../commit/6e250b21cef63bf49ad04c8ee0ce88cf072edaf4)Put make_xrstr(EMonsterState state) in a separate source file..
* [`87e7a0b`](../commit/87e7a0b37584c924417c45910143d0744898e079)throw() -> noexcept.
* [`46df6ba`](../commit/46df6babfc44da1b80b19174e11e005a76987e65)More compile-time distanglement..
* [`28f695d`](../commit/28f695db50f289dc98d911ad61ccd951aecc9026)Lots of header files compile-time distanglement..
* [`158fe40`](../commit/158fe402306a77be0d35b9ba98b212eaba0dc7fe)Dependency reductions of and const-ify xr_token. Reduce compiler warnings..
* [`d7578ee`](../commit/d7578eed4f1e329b6a44865f8f2acbf5a1854b29)Return OpenGL renderer back!.This reverts commit 5f019d8f883625af96a0ead06c5f0c732e456e87..
* [`be39be8`](../commit/be39be8310c79ec08e9861c6e9b05d75f566ada1)Part 2 of replacing memory menager. Delete xrMisc..
* [`d8eb887`](../commit/d8eb88799352cac59d49f36757b694f9403ad407)Part 1 of replacing memory menager. Delete debug stuff and dlmalloc..
* [`7c99022`](../commit/7c99022f47d32a1b6216466815551f1cfe88f700)Code conformance improvement.
* [`c099b90`](../commit/c099b90a2dab1f1c953b3a650e3767c3475c1190)Simplify module handle usage.
* [`eddb4aa`](../commit/eddb4aae320c1722754c423761a18c4e3f41f9bf)Translate last one loading stage.
* [`dad7170`](../commit/dad717066223b65b718b0f483db877bf4aa41294)Set target Windows SDK to 10.0.16299.0.
* [`62bb2af`](../commit/62bb2af95ba8dd84d370219d2bb264c65342cff6)Reduce differences between files..
* [`6177b7e`](../commit/6177b7e2aec6b8ae956d9e261a933a99c136fd1f)Delete unused code and small refactoring. Is it possible that someone started to refactor this library, but threw this job without bringing it to completion? I found traces of at least 2 different libraries for working with DDS files..
* [`303d9bf`](../commit/303d9bf170d20d7859b8f9d6e3358aebe9d5a8e1)Use external ETextureParams..
* [`9d4fba4`](../commit/9d4fba42ffce528f62ecfc8f06483a4b978da235)Work on editors a bit.
* [`df25fe9`](../commit/df25fe9779f034c5cc9ab7afb1b48aa6bd993a73)Work on editors PCH.
* [`9f41ddc`](../commit/9f41ddc5478cc5d50e0058d3faee01135045d6a9)Comment out some strange and unused code..
* [`5d4b21a`](../commit/5d4b21a9d3936b3e2339a463f27c1136d698fbe0)Use one LevelCompilerLogger for all modules..
* [`f92f37b`](../commit/f92f37b5d292d8ab88d7f67b2299120aef11300e)Now part of xrLC_Light..
* [`b1dd5c4`](../commit/b1dd5c446f6771851f9ed849b05044f6fa21c25d)Reformat ODE includes.
* [`ccce5e7`](../commit/ccce5e7e771150bd1276863b6cf3964591e10d2f)Enable xrWeatherEditor on Release.
* [`bc0e083`](../commit/bc0e083a85b5e3327f9c847301ef3299d24b3919)Work on Lua error output.
* [`4236d45`](../commit/4236d45272a1c7f9e570871b4cbbce5abd432b18)for FC 2.5.1.
* [`eb1b637`](../commit/eb1b6371d709f44fc2ec76b502532202817d0248)for Return to Clear Sky.
* [`63d8a0e`](../commit/63d8a0e9853d01b0beaf04ec3170bc9f8eef01f0)Some refactoring of xrAI..
* [`06fe23d`](../commit/06fe23d80be5973e1f972f51c8d514fdbceb7c3f)Update BugTrap.
* [`77bbe3c`](../commit/77bbe3c2245cbffc050e0e76639c29451630ef6a)BugTrap now saves reports in the engine's appdata folder.
* [`98b708c`](../commit/98b708c48ba11f7b20b28ea9a10fa70a7a70be87)Translate untranslated loading stages.Only Russian and English.
* [`748246c`](../commit/748246c17f23f4cc75d82ec5cb581feb7fcbb026)Bind wallmark life time on dynamic objects to r__wallmark_ttl.Increased max wallmark lifetime to 10 minutes.
* [`ccd28c8`](../commit/ccd28c82d793483758ce5dcb6a37fb66d4dfb4ea)Extend details cache max size to prevent its overflow.Overflow happens when you set detail_radius and detail_density to.maximum values.
* [`a84c61a`](../commit/a84c61a43ea072431638f2c488c9acbeeb2b077f)Verbose lua call stack (Thanks @Giperion).Other lua debugging corrections.
* [`bcd33fb`](../commit/bcd33fb222c499585ad62098b27f81dd1951208b)xrScriptEngine/ScriptEngineScript.cpp: reformat script export section.
* [`d752ba2`](../commit/d752ba2959046fd5c473f843aa162568d5efdcea)SWM: Ported Editors\ECore.
* [`d0d7ab3`](../commit/d0d7ab36c5c61ca51d7b46a557b5206f8b8a9704)xrCore/xrMemory: x64 corrections.And other corrections.
* [`0c41571`](../commit/0c415710ef904073974d863c1eb8c20a117b524e)Update xrCore/xrMemory_align.h.
* [`de37d6a`](../commit/de37d6a27875c58edc325bd756067dddb54d4499)Luabind will no more crash the engine on a wrong script.
* [`44049fc`](../commit/44049fc5be49cda79f1fb52363aa74d4f52cb1d1)Don't allow to run dedicated server without R1.
* [`df87e7d`](../commit/df87e7d3cac1e7b666f3227436a1800265f84a65)Don't mask thread for specific processor core.
* [`9380c4f`](../commit/9380c4f65c968a088b977eff889f9513bf24d3a5)Use Noncopyable instead of type-specific stuff..Also some minor formatting cleaning..
* [`67804ad`](../commit/67804ad13fa658a5e7aab691a1cbfbdc2fe41c84)Compile-time refactoring..Replace POSIX function names with ISO C++ conformant underscore-prepended names (strupr, strlwr, stricmp, strcmpi, unlink, itoa)..Xottab_DUTY: This is cherry-pick from commits:.https://github.com/tamlin-mike/xray-16/commit/bcb005160714bdc172fd45958e91e3769da271cc.https://github.com/tamlin-mike/xray-16/commit/86699fe58d81ec214a5ba0def56e2a7cbc7bcc30.
* [`63e2ba5`](../commit/63e2ba57c8679d8d6b467e5e7d668faf67ef8c91)Render availability check refactor.
* [`62055f2`](../commit/62055f2818eaa34479aea5e08960530f0ae49473)New field for GEnv: CurrentRenderer.Used instead of g_current_renderer..Improvements for previous commits.
* [`d533f5b`](../commit/d533f5b0350bddd27602e11a8e2f099e8171c583)Refactor renderers loading system.Engine anyway loads all 4 renderers and hold them in memory...
* [`0263fa4`](../commit/0263fa4491b0ab82a284c3a6d549e883ccfdf122)Print error code when DLL failed to load.
* [`cce18f3`](../commit/cce18f31a61ec74c5e113f4e077437790ca8bb21)Return back loading stages from previous games (SOC, CS).
* [`6840506`](../commit/68405069d52a608320b9a14d6ba3a8bfe2f9c949)Use sizeof and use Windows 7 as platform target..
* [`dd7e5e8`](../commit/dd7e5e83c408ab3708210a50c5b82a64c3dddb60)Reduce differences between files..
* [`9b9526a`](../commit/9b9526ad34b0a4d57184d9d5f1bf035550fd9909)Reduce differences between files..
* [`b274a40`](../commit/b274a40ca2a50304bdd26560ee5646cd41d927b2)Multithread texture loading.Twice faster.Thanks tatarinrafa, @qweasdd136963 for initial code and @jazzvaz for thread pool.
* [`4a92877`](../commit/4a92877021ce956f3340d9988d106459d708a604)Reduce differences between files..
* [`84239fd`](../commit/84239fd6e5cd72ad4e2b3bb07c928a2ca77b92aa)Delete obsolete and unused files in DXSDK. Need testing..
* [`81635ed`](../commit/81635edd5e8bb77fb66a3a6e15fff36f2156c43e)Unhide sound editor functions.
* [`e38762d`](../commit/e38762d495b1c5d61a0455ad1f1db458ffc45cbb)Support x64 for Doug Lea allocator.
* [`f4b8c2d`](../commit/f4b8c2dff2fce377c0018fde377276f903e8a0d3)A bit of xalloc refactor.Also formatting changes.
* [`3043700`](../commit/3043700d0e24838582623f61afb956ce00d267f0)xrGame/visual_memory_params.*: replace LPCSTR with pcstr.
* [`6306bda`](../commit/6306bdac3f7c8c67eaf55eece756eed685d182b8)Upgrade std hash structures.
* [`3cf0474`](../commit/3cf04742ad0495942b76bf11e01e718ed6bbf200)Pointed std namespace explicitly when using swap().
* [`9e1508a`](../commit/9e1508a585d30979c9cc9b383e664d9e0bcdf054)xrCore/xrPool.h: a bit of refactor and reformatting.Used range-based for.
* [`f25a1be`](../commit/f25a1bec75931f941e73f32f845f02df4572892a)Use std::stack for xr_stack.There's no difference basically...
* [`06fa47c`](../commit/06fa47c7f419b22582ca38d2285714a0bc90f3da)Use size_t for xr_alloc().
* [`d4cf071`](../commit/d4cf07173dd2f563b8d1a08be86a38aa33ddb8a3)xrCore/string_concatenations_inline: use size_t for length(xr_string).Also.LPCSTR, const char* -> pcstr.LPSTR, char* -> pstr.
* [`d43de2e`](../commit/d43de2ee68de79ea15d5b97041ec62b32bd6c1fb)Use auto type for particles nWorkers.
* [`847b492`](../commit/847b4928c68c0fd43bd01ef2b20c141234e9fc0e)Rename _flags functions.and, or -> _and, _or.They can conflict with standard (iso646.h).
* [`32e600b`](../commit/32e600badded8396bc96a87673ab1ffc970bc087)Small cleanup. Use range-based for..
* [`846fa30`](../commit/846fa30377c2ecf32c6968bce598f392c08ccdaf)Refactor Lock: solve mutex in CLR problem..
* [`c428193`](../commit/c4281935ad1bde16a26823fd4f0d751349a19882)Delete unused files in xrWeatherEditor..
* [`f97a69d`](../commit/f97a69ddbac1ac4e925b5974a37a24890743afed)Try to upgrade WeifenLuo.WinFormsUI.Docking to latest version..
* [`7c795da`](../commit/7c795dab4cb2301838fcafc62eb02d70ae570c54)Use XR_X64 instead of _WIN64..
* [`0bac650`](../commit/0bac65018df4774db67a427942669e872716f474)Enable xrAI, xrSE_Factory and xrLCUtil to build..
* [`d71c70d`](../commit/d71c70d3f401fcfeb46fb5276a1b44e3572e3379)WIP of xrAI and xrSE_Factory. Replace AIMapExport.h with external..
* [`10d48b0`](../commit/10d48b071c8d4879e6c8e7a9409f0a62120e3762)WIP of xrAI and xrSE_Factory. Headers reorganization and cleanup..
* [`9deb911`](../commit/9deb911dc458e1942131cf8da95bec4123fde9b1)Change particle workers to value from 8384 COP revision.
* [`195a705`](../commit/195a705da9ff9bd2557b259a3255638a1d5673b5)WIP of xrAI and xrSE_Factory. Delete unused files..
* [`86322fd`](../commit/86322fdaf165b764b701248c967596a319b66731)WIP of xrAI and xrSE_Factory. Delete unused file..
* [`511f426`](../commit/511f426a2b81c4e7bb425c906d96f927b88cb2a4)WIP of xrAI and xrSE_Factory. Delete unused files. Small changes..
* [`330d745`](../commit/330d745966b69a1fdf3abeaef8200c8cd404495b)WIP of xrAI and xrSE_Factory. Headers cleanup..
* [`bd3909e`](../commit/bd3909e0c497a2e5caefd9e741ab771d82790c62)WIP of xrAI and xrSE_Factory. Use an external load mechanism for STextureParams..
* [`5aef55f`](../commit/5aef55fa40c9eb1ddc986da26ae0e7e8df7b4638)WIP of xrAI and xrSE_Factory. Replace ETextureParams.h with external..
* [`3dd401c`](../commit/3dd401c3b208d46b0a9973077662ab8a8242724b)WIP of xrAI and xrSE_Factory. Delete unused files..
* [`03a6715`](../commit/03a67154220128e5d2e8f0b1acaab3e78a2e64cb)WIP of xrAI and xrSE_Factory. Delete unused files. Small changes..
* [`47a5386`](../commit/47a53865346dc7c6165025582a9fd5c43952bba5)WIP of xrAI and xrSE_Factory. Delete unused file..
* [`7da3a99`](../commit/7da3a997a7e3ed79b36404a7f55e2f7436dbe6e0)WIP of xrAI and xrSE_Factory. Headers cleanup. Use range-based for..
* [`ecb43e8`](../commit/ecb43e89613a87e1e336160bcfde2f2ea8fb4fb5)WIP of xrAI and xrSE_Factory. Headers cleanup. Use range-based for..
* [`9593f1d`](../commit/9593f1db05a876f815b1d5a10ab35ca7b759d4b5)WIP of xrAI and xrSE_Factory. Load xrSE_Factory only for spawn build. Some headers cleanup..
* [`fc17faa`](../commit/fc17faa3bd0817b849bb99141a88d2b73d279310)Throw away some macro redefinition warnings..
* [`4bd0e3e`](../commit/4bd0e3ee9dd6cf29b5508053573682c7fc2c9dde)WIP of xrAI and xrSE_Factory. Code refactoring. Need more tests..
* [`9c96e16`](../commit/9c96e1603fdc5df5de3453b1b52d4ec061969624)WIP of xrAI and xrSE_Factory. Small code cleanup and refactoring..
* [`594c480`](../commit/594c480b5448dd3508ffb0ab98a44d2042bcdf4e)Replace ttapi with thread pool.
* [`cb29816`](../commit/cb298167fd8b7cdb9d4e5fbd673a73fda3cb0496)Small code and dependency cleaning for xrAI..
* [`36d3497`](../commit/36d3497dca5882b1cc100ffe8eb7200c8afdb723)Definitions _USRDLL and XRGAME_EXPORTS are not needed for the xrAICore project. Is it possible that _USRDLL is also not needed for other projects?.
* [`b8cbf46`](../commit/b8cbf46e9ef20d0a76e044189b06d532a240dd47)Rename PCH.hpp to pch.hpp in xrAICore..
* [`4fa8d8f`](../commit/4fa8d8f753f5a02a6e1be516f0c4f7d820544347)Rename doug_lea_allocator.common -> g_common_allocator.
* [`2ba0a72`](../commit/2ba0a7290c570bf536aa2afabf75d4ef4bcaaa67)Cleanup xrD3D9-Null.vcxproj file..
* [`978c859`](../commit/978c85983893f1f2b7f370be6bbe1e30dfacbe4b)Small work on mp_balancer..
* [`ce688d2`](../commit/ce688d2dfe956069b3a8536a455e2a09e2fd71cd)Work on the dependencies for the utils folder..
* [`16df9ad`](../commit/16df9ad1e9486dae28c4c8ad1ff85840cde2a3ab)Does not affect performance..
* [`3417488`](../commit/3417488f8d63d0ce0379b40b93a900c2c83d2224)Refactor Doug Lea allocator usage for xrRender_R*.
* [`429e640`](../commit/429e640d8309fbc3ac6f6db9763ff8b0ac0c8370)Update immediately when calling sobj:brain():update().
* [`f22f495`](../commit/f22f4950dbcd5731d042bbb60e9c2d9025b55507)CUIDialogWnd::HideDialog(): don't crash if dialog already hidden.
* [`63b9140`](../commit/63b91403e525e931c9f977158ddc78a66bf94a05)Update Doug Lea allocator (dlmalloc).
* [`2d283ec`](../commit/2d283ec96eb19a6c82b261e496873b4ae19eda70)xrPhysics: use range-based for.
* [`ad8c0b0`](../commit/ad8c0b0054e262bae71112d7242c3152ee2fd95f)Common/object_destroyer.h: use range-based for.Change LPCSTR, LPSTR -> pcstr pstr.
* [`dbcfab6`](../commit/dbcfab62a01990c2dba66c8f435ffe543e5a1c37)xrEngine: use range-based for.
* [`4807cad`](../commit/4807cad2e8fbbeb7f272b412727a52f8c773a16e)xrCDB: use range-based for.
* [`ad7c518`](../commit/ad7c518730cb556ec66d16b4321f4b0e89dd89e5)xrParticles: use range-based for.
* [`21686b8`](../commit/21686b866683f93f456560279617d88ba1400296)xrGame/Actor.cpp: use range-based for instead of iterators.* use auto types.* code formatting.
* [`943209f`](../commit/943209f5caca7a0e78a9d0dcdfedb72f7a122751)Use #ifndef is wrong..
* [`0b36aff`](../commit/0b36affb7f4a1d2de238619a01787a388883e8d7)Copy amd_ags dll in xrEngine, not in xrRender..
* [`6bddcc0`](../commit/6bddcc09d21fab6fb467ef2a168e4cad097ed460)Cleanup xrRender_R1-4.vcxproj files..
* [`8ba48be`](../commit/8ba48be6c0576833009b5e56ee957d277a40c7c8)Use range-based for with const modificator..
* [`4ddecbb`](../commit/4ddecbb39c3031368e909f0f8d69199cde9b462d)Simplify code. Use range-based for instead of iterators..
* [`502f51d`](../commit/502f51d4b27e3d9c8a8ec291519b164feab302b5)Workaround for invalid vertex for object.
* [`d25f6bf`](../commit/d25f6bfd4e6e4f48b0219a39debaee3d04700774)xrCore/math_constants.h: use constexpr.
* [`597a34c`](../commit/597a34c86e1f9ba623623363d6742e08672dddd7)~ further improved the new non-slot equip mechanic. slot_persistent = false must be set to enable this feature for a slot. Some minor bugs exist when stacking and a bug where you are unable to equip an item unless you unequip the existing item first. (Still work in progress).
* [`9c726bd`](../commit/9c726bd868ae45c70eecfe45e82fcae316215711)Part 9 of project files refactoring (utils folder). But xrSE_Factory still broken..
* [`56d805d`](../commit/56d805d38656f2cbb97de8ca65838224b59975a9)Update LuaJIT and LuaBind.
* [`9d6b1a5`](../commit/9d6b1a5c32231cc2f1d7c44a35e1aaafe2bf6c44)Don't build some projects on Mixed x64..
* [`8d0b47c`](../commit/8d0b47cb6bf54399b5715cf58b606a6b56856238)Part 8 (Final?) of project files refactoring..
* [`80c1286`](../commit/80c1286c24450ae8696124bf8eced068d56e3a9c)Part 7 of project files refactoring..
* [`a3dfc7a`](../commit/a3dfc7a0f883831663b449dc6add0f4c2d7df229)Part 6 of project files refactoring..
* [`b7fc505`](../commit/b7fc50553dc6fca28f13bde36b053d42d01e75f7)Part 5 of project files refactoring..
* [`949dc05`](../commit/949dc05f20107e615f92a9a01cb75c1cf226f393)Temporary reduce Warning Level to Level 1 for supported projects..
* [`b476f86`](../commit/b476f8620b83f8f745ddb6582d86d4b2276869a7)Part 4 of project files refactoring..
* [`680958d`](../commit/680958d9999486180d0b0f70173d0837c570bdb0)Part 3 of project files refactoring..
* [`00ad3cc`](../commit/00ad3ccbbe202d104973335f45795bccab95fd6d)Part 2 of project files refactoring..
* [`5248b53`](../commit/5248b53fa33e9e262f7abff7f26ddb2a50d68a7a)Part 1 of project files refactoring..
* [`e21a81f`](../commit/e21a81f7446782016f44b665ca5ad5d3816cf395)~ polished some minor quirks with consumables due to new use_condition feature.
* [`4da9bb6`](../commit/4da9bb66d0fa7fd69ce81e9e78d4a2bc8fd3ea89)xrGame/HudSound.cpp: use range-based for instead of iterators.Also code cleanup.
* [`5d5a255`](../commit/5d5a255d280541806327d63d1ea0460447753a00)Allow to capture corpses.
* [`8949dd2`](../commit/8949dd2cd61db6695217d4362cfaac43abc36bab)Tweak CarDamageParticles.cpp.* Correct includes.* Use range-based for.
* [`a31a78b`](../commit/a31a78ba3566b943de856ffb3b30c25cc6e31e5a)= Consumables greater then 1x1 inv_grid_width will no longer crash the game when dragged onto a quick slot because they are ignored.
* [`2a9d686`](../commit/2a9d6868f242c8f7c7c176183de1a76af5023f9c)Update luabind.
* [`952d287`](../commit/952d28743b706ef131bc789f8923132ee7e88cdf)Optimize Entity.cpp.
* [`565ba26`](../commit/565ba26611a3d51fe26bca1557cca2bdc97d34d1)Update LuaJIT and Luabind.
* [`098e579`](../commit/098e579a2c236c3672205abf0c2038d75688a350)To avoid vector end iterator dereference (this is undefined behaviour)..
* [`0c24325`](../commit/0c243258eb3253ae51817959991f19cfb7e06a8d)Small cleanup vcxproj files and its dependencies..
* [`4ee03f8`](../commit/4ee03f87f532a10fd318659dead3214e03bec8b0)Update LuaJIT and LuaBind.
* [`5aebfda`](../commit/5aebfda57c72b339e0ddc702ec2663406c6928e2)* changed cycle down in WeaponMagazined.cpp.* increased the Y distance for the floor/ceiling wall look prevention.
* [`c99361a`](../commit/c99361ad416838f509d6e4802e221e96324b7074)Put Actor before death callback into ifdef block.
* [`e6253a5`](../commit/e6253a55d63a915b7095340bec125f03c160eb27)Include Config.hpp in Common.hpp.
* [`535a9e0`](../commit/535a9e05ca45b8af6ae4073b24aaec90b6d9a28a)Update build script.
* [`c24f212`](../commit/c24f2120758c92d7d95338324f58f0478eb6a284)Simplify the code..
* [`d8b5e5d`](../commit/d8b5e5dad502ca9d824668f5d0b5f12f5c084d4b)Removing an unused variable. Moving a variable to a smaller scope. Simplify the code..
* [`7683eb5`](../commit/7683eb5f89c7e4a69137cd3d92714b179a2ae91c)We do not need this since we are destroying arrays after use..
* [`927d7de`](../commit/927d7de1c84c25e2ef29713da0261ddc5bde3710)Headers cleanup..
* [`e7839b5`](../commit/e7839b553e2d20a3d665ea3db6341ac6bb7319f4)To avoid game crash with some kills. For example some stalker kills..
* [`859c2b3`](../commit/859c2b3439d2797c213cbb40c03ecd4f497a0b93)Adjust xrAICore project file.
* [`e604c3a`](../commit/e604c3a5d91c36eddf1f7a2882535d7848e08dd9)To avoid game crash after inspection of the helicopter Scat-5. And may be some more scenes?.
* [`3761287`](../commit/37612872f5514bdf2b150e6c5aa724c3f98084d1)To avoid potentially memory leak. And avoid use ZeroMemory of this pointer..
* [`f77a2e2`](../commit/f77a2e285c3731c8ca1c6519accc83b561272a8f)Delete unused file..
* [`98e2885`](../commit/98e288574d0408d42b3dd92eb1a36f1d556e07d7)String must be null-terminated..
* [`61120bc`](../commit/61120bcfa510f77ccb5583957141511e8e9863d0)To avoid memory corruption with debug runtime. And code simplification..
* [`d8e0393`](../commit/d8e03931b980a696ace72c24a014cdad5d2391f6)This code is not used and wrong..
* [`e39b886`](../commit/e39b886206b1d4f32ddefc56354cde19362fd3a2)Cleanup some vcxproj files..
* [`ac5d97e`](../commit/ac5d97e3c0383697fd865bd55c68eb29b522cbc2)Cleanup zlib.vcxproj file..
* [`81c93ed`](../commit/81c93ed67add6076e68e20802ab58b4b1fde6831)To avoid vector end iterator dereference (this is undefined behaviour). And code simplification..
* [`34f1b6a`](../commit/34f1b6a26973fd2567cab35c5c20a693cb7bf8d4)Initialization of this variable is successfully performed in the constructor..
* [`56e8db8`](../commit/56e8db8ede34099bcfe4dc5a5747800a5f382d37)Change projects Debug configuration for Runtime Library to MultiThreadedDebugDLL. Some vcxproj files cleanup. All not for lua projects!.
* [`e0b1a67`](../commit/e0b1a677e8dba605d910a5db02f946c43baa73e2)To avoid memory corruption with debug runtime. And code cleanup..
* [`c914177`](../commit/c914177b16692afb0a80b4685c3e448c91c62b3f)GetSlot is not a member of CInventoryItem Error. Maybe dead code?.
* [`7c45ae8`](../commit/7c45ae86e8c4f0072a2cdd6ad752df4e6076aba7)To avoid zero-vector begin iterator dereference (this is undefined behaviour as zero-vector begin==end)..
* [`45f50b9`](../commit/45f50b9cb109a14549a7b0969c00cf3018a2d57c)To avoid vector end iterator dereference (this is undefined behaviour). And code simplification..
* [`fcf0cf0`](../commit/fcf0cf03ea2e21916375ee45393e4eabd82eaa1a)Initialization of this variable is successfully performed in the constructor..
* [`c47e323`](../commit/c47e323a6a2cb5a528ebb5f777b80db2306c42c4)To avoid memory corruption with debug runtime..
* [`1b897a2`](../commit/1b897a2fbc1844fd522d2e3779ee64e0d62a5296)String must be null-terminated..
* [`54ccc73`](../commit/54ccc739010b679512b55257051aa28e00814759)Only unsigned values can be passed to the isspace function..
* [`0394afc`](../commit/0394afca5b0da27abeebc3cec09e895283f617e5)To avoid memory corruption through string manipulation..
* [`87b3d00`](../commit/87b3d0070e91325d8a3897529ff7b13f24e18d3d)Include Common.hpp in the mp_configs_verifyer and mp_screenshot_info.
* [`4f3d0b1`](../commit/4f3d0b1258432ee2e233f99421e8f60f613431cd)Rename solution configuration: Win32 -> x86.Plus update VS version.
* [`e528d45`](../commit/e528d45609dd118fdc27f675bb2774227b639d95)Temporary workaround some Release compilation issues.
* [`11c7ae1`](../commit/11c7ae15a78d86ea7b0cb60c53e9584578abb458)Revert "Replace shared_str operator* by c_str() for renderers".This reverts commit 39b283ba7a0c2b8fcb8ce3d803a37ddd380257be..
* [`2520d2d`](../commit/2520d2d8c5b9a859da92fdba2c8a48683792f720)Revert "Replace shared_str operator* by c_str() for xrEngine, xrNetServer and xrSound".This reverts commit 9fa48aa4ec880784c713c33792a5675b85c73b58..
* [`bfed79c`](../commit/bfed79cadcea7f343bcccd05fe2c8461e1c26a38)Revert "Replace shared_str operator* by c_str() for xrAICore and xrScriptEngine".This reverts commit 54d1508a140ea7b2e667226134e0a7e8a6c39b43..
* [`ab8cca2`](../commit/ab8cca2ee6547ac1c31ab1532cde9f17c9c94e54)Revert "Replace shared_str operator* by c_str() for xrCore".This reverts commit 7b342eec600ae8896a2946faf9674acfbd747e87..
* [`028188f`](../commit/028188f4dcfb9cd8987b04e8271e25b5f6d697db)Revert "Refactor a bit xr_token".This reverts commit 2039fc6c88f80ecb723348965a8d10a863a2365d..
* [`39b283b`](../commit/39b283ba7a0c2b8fcb8ce3d803a37ddd380257be)Replace shared_str operator* by c_str() for renderers.
* [`9fa48aa`](../commit/9fa48aa4ec880784c713c33792a5675b85c73b58)Replace shared_str operator* by c_str() for xrEngine, xrNetServer and xrSound.
* [`54d1508`](../commit/54d1508a140ea7b2e667226134e0a7e8a6c39b43)Replace shared_str operator* by c_str() for xrAICore and xrScriptEngine.
* [`7b342ee`](../commit/7b342eec600ae8896a2946faf9674acfbd747e87)Replace shared_str operator* by c_str() for xrCore.
* [`2039fc6`](../commit/2039fc6c88f80ecb723348965a8d10a863a2365d)Refactor a bit xr_token.Replace typedef by type alias for xr_string.
* [`e05649a`](../commit/e05649ae39b6cf317989b0995eb8876f50772e51)Include xrAPI.h in the common engine header.Cleanup other files.
* [`8fe8c5e`](../commit/8fe8c5e79b4012a25b8de2901017ea7333b108e5)Enable exceptions in xrEngine for all configurations.Was disabled for Release_Dedicated configuration.
* [`e13af6e`](../commit/e13af6e8cfd3f88115883e473d4584597dc453c4)Update the projects:.- Oops, update xrD3D9-Null to VS 2017. It was partially not updated.- Create x64 configurations for editors.
* [`24ec872`](../commit/24ec872cb55b06fd6df4df4f753b3cfddf5bf08c)Cleanup TODO's.
* [`e311ece`](../commit/e311ecea9bc4f69061f9ca7baebe8a8a4afb4da3)Get rid of global namespace polluting silly typedef..
* [`2a44a75`](../commit/2a44a75da97fab71073a693d17eb953f5c7f71a7)Build OPCODE before xrCDB.
* [`361eb82`](../commit/361eb822334487870b114551217aebe9c3481bbe)Configure xrPostprocessEditor project.
* [`bd34802`](../commit/bd348023f7d6d8da35719af6cf9177bc6a5258f4)Code cleanup.
* [`d98408f`](../commit/d98408f80f69acdbd20a9f29622ad13183160eb2)xrEngine: separate xrRender_R* and xrGame initialization.A bit of cleanup.
* [`6d4d007`](../commit/6d4d0078d8f5f5d4c13224969182c4efec8c3ae1)Point renderer names in the top of file globally.
* [`61369f8`](../commit/61369f81763b402989992def46fe053d526b83ee)Always print available renderes.
* [`85a3dde`](../commit/85a3ddec9089f9fc11c3ae1324235ea87cc59348)Common project requires all the game projects to be builded.Push Build on the Common project and all the engine will be builded..
* [`b172ce0`](../commit/b172ce0014c97f73c0a266f27429c164c35c5921)Refactor: dynamic library link via XRay::Module.
* [`ea56b09`](../commit/ea56b09e00b9b55ddc095ab663e2b7208f477635)New Module class for dynamic library linking.
* [`a16f29d`](../commit/a16f29dddb23540dee54b10cef88cf2c1228a76c)Include Common/Common.hpp in the every precompiled header.
* [`0328560`](../commit/03285607dbc271f27f77ccb51be1dcd2d5dd2609)Global: use GEnv.isDedicatedServer instead of g_dedicated_server.
* [`e00be34`](../commit/e00be34b5a85070a6a3c13b01bde216c5ec0f2bb)xrAPI: rename GlobalEnv to GEnv.
* [`fa9c1d6`](../commit/fa9c1d60bfd05efa6c245d2f28447ab3ba05a8f2)Decouple OPCODE.
* [`14004b5`](../commit/14004b5e554c5171b7d76861426b553b84ccd552)Update shaders.
* [`4f4623c`](../commit/4f4623c56a984c10fc34b8de562c4b54e9c3c573)Configure xrRender_* projects.
* [`b66390d`](../commit/b66390d9dd70fda0a8d5b9d735ff44fdb5796ca1)Replace DirectX SDK include paths with local paths.
* [`0abb9ac`](../commit/0abb9acd702c97ecd9f57f8f26ef5bba5312a95e)Include Common/Platform.hpp in to the every precompiled header.Create precompiled header for xrMisc and xrMiscMath.
* [`a07ace1`](../commit/a07ace16f97b32cd59c3f8b49fd48e33dd5c505f)Rename xr_impexp_macros.h -> ImportExportMacros.inl.
* [`b92f0af`](../commit/b92f0af012534954f5b47f2d6777dad49f180fc2)Configure project files.
* [`28c8703`](../commit/28c8703c39b6d1266ae9ca4382a9b31732bc2f5f)Rename editor::engine to editor::engine_base (https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`8ac6831`](../commit/8ac6831cdfd111ab6004d410113b717a12ea5ca4)Rename editor::ide to editor::ide_base (https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`9b2cc69`](../commit/9b2cc6908326cb75e23a8ebcca80008abfe13f2a)Rename editor::property_holder to editor::property_holder_base (https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`f4c16aa`](../commit/f4c16aabf80bf35336b2e5959486a87e2e2a4cd7)Solution: build minilua before BuildVm.
* [`278797e`](../commit/278797e063a36a0365df752c059747d1dbe7a347)Cleanup xrCore.h.- Don't include all the standard headers...- Reorganize warning suppressions ().- Don't use include guards.
* [`2f3d00d`](../commit/2f3d00d9c6e430e83df0d156d0ef5a13f0fe263e)Ignore PVS-Studio files.
* [`a6bbca9`](../commit/a6bbca934bf15eea3cc02960d6097b7eeb50d08e)CryptoPP: Disable optimizations for blake2.cpp.Compilation goes forever with optimizations on VS 15.5 Preview 2.0.
* [`562c93f`](../commit/562c93f591aff454a9e61885d2a8380405b8f651)Update LuaJIT.
* [`f975514`](../commit/f9755142c6017ba6300cb23bd62b423c6167ac16)Export GetBuildDate() and GetBuildId() to xrManagedApi.And marked that xrCore.h is unmanaged.
* [`c8ed61f`](../commit/c8ed61f366825ba0d7f3110a43af2d331da3a77b)Forgot to update xrManagedApi while refactoring xrCore.
* [`e14932a`](../commit/e14932ae7673e1024224decffcc72f3e3a34294c)Revert "Revert "Particles: less load on CPU"".This reverts commit 2ddf908c55ca7c8167e832e89b821ebf34919dac..
* [`906d998`](../commit/906d99846fcd492aad8dca0dd68a563b608674da)Refactor a bit xrParticles.
* [`a266a7a`](../commit/a266a7a24f620b386bc26065003ee08cd8f30040)Update CryptoPP.
* [`ea1eda1`](../commit/ea1eda1a8640b924446726caa30f2f303d960f8c)New LuaJIT build system.
* [`050cd9b`](../commit/050cd9b77fd9b4691aca83d7114064d806a530f6)Update editors projects.
* [`6439eab`](../commit/6439eabeaf2fba39832bd62e74e05153999d9a25)Update LuaJIT.
* [`2ddf908`](../commit/2ddf908c55ca7c8167e832e89b821ebf34919dac)Revert "Particles: less load on CPU".This reverts commit 20032e91a537603e6bafb4a2bf7145d556ce77e7..
* [`674bacf`](../commit/674bacf4593632cdbd00c4862c5a30708c5a9704)Refactor xrNetServer.
* [`faeca71`](../commit/faeca7123be05af89abc8cb66ba27651d7d0944a)Refactor xrParticles.Reformatting and code cleanup.
* [`b266917`](../commit/b266917d67f6aef6ab8de11ba0a2bb5cb4244c96)xrPhysics/dCylinder.cpp: use CONTACT from dTriColliderCommon.h.
* [`ea1b5a6`](../commit/ea1b5a6c239d56182b2ef89b241dab2f1c98f3fe)+ tree amplitude (sway amount) aka LA. For best visuals, set tree_amplitude_intensity, wind_direction, and wind_velocity for each weather config. Can be completely disabled with TREE_WIND_EFFECT define.
* [`a91ff26`](../commit/a91ff26a6036ad42b1477e5e27f9eea41223ac25)+ actor_before_death script call back (set in bind_stalker). This will allow scripts to process actor condition and prevent actor's death or kill him if desired. IMPORTANT: if you wish to kill actor you need to call db.actor:kill(level:object_by_id(whoID), true) in actor_before_death callback, to ensure all objects are properly destroyed..+ set_health_ex script method for game_object. This will directly set entity's health instead of going through health property which operates on delta.
* [`f4319cf`](../commit/f4319cf8827b8f7c042d53dc379b907940bbac6d)= Improved the 'stalker don't stare through ceiling/floor' feature. Instead of sight towards path, now stalkers have sight towards direction of enemy but maintain looking straight ahead instead of looking straight up or down when enemy is on a different elevation..
* [`4e6fee9`](../commit/4e6fee9ffe320d3de6fcc47987d75b6f4827d278)Stalkers will no longer stare at the floor or ceiling when in combat.Updated several combat actions with an "abs(y1-y2) > 3.0f" check for adjusting stalker sight direction to improve the look of indoor combat.
* [`06addea`](../commit/06addea34e3510513e7f874e5803ca2bd8255d5e)+ print_stack is exported to global namespace.Xottab_DUTY: temporary workaround to get lua log output.
* [`47cba24`](../commit/47cba246e997f654c50e3b27d4a22a9d789e8f65)+ new config defines for custom animations and sounds - NEW_ANIMS, NEW_SOUNDS.+ new weapon classes (WeaponCustomPistolAuto and WeaponRevolver).+ new weapon animations (anm_idle_moving_crouch, anm_reload_empty, anm_reload_empty_w_gl, anm_idle_moving_crouch_g, anm_idle_moving_crouch_w_gl).+ new weapon sounds (snd_reload_empty).
* [`4010599`](../commit/40105998d414e9322540b52ed323196dc8deab78)Optimize if checks in CWeapon::OnStateSwitch().
* [`cee6a56`](../commit/cee6a566ebe6b60f0ae5ba97708eac46995748de)Use DEBUG_MEMORY_NAME where it's needed.DEBUG_MEMORY_NAME can be defined when USE_MEMORY_MONITOR or DEBUG is not.
* [`9f22b38`](../commit/9f22b3804da88da2f2977d639da0d420bd6df6be)Forgot to update LuaJIT path in solution file.This isn't necessary, but whatever....
* [`a06ab10`](../commit/a06ab1065b47cb5c240b34bf15f822c98543847c)ECO RENDER.ECO RENDER rip from KD/alpet SOC repo:.https://xp-dev.com/sc/change/204486/122.Caps intro video (200 fps) and main menu (60 fps) FPS to avoid video.card coil noise/overheating..
* [`ab80503`](../commit/ab80503ef1dc890940bd5bda37ce47803f0be385)Refactor xrSound.Code cleanup and formatting.LPCSTR to pcstr.BOOL to bool.and others....
* [`de46442`](../commit/de464427c4aabf4f8ad9211a0b4c14930d139c89)+ detail draw radius console setting (r__detail_radius).* extended detail density (r__detail_density).* extended extended geometry LOD (r__geometry_lod).* extended sun near (r2_sun_near).
* [`37a70ed`](../commit/37a70ed95db0a316e4cb960d80e420da77cbf630)+ Now pass game object of initiator using a door to ph_door:use_callback.
* [`b538813`](../commit/b538813c2488c2dd4177b84e81837a8a4908ae90)+ Actor hit script callback.
* [`940bdb2`](../commit/940bdb2b8c45aa606ed6dcb749b9a4f7cdb23af1)Improve weapon weight calculation code..Get rid of code duplication.
* [`2a91825`](../commit/2a91825eeb30b3cf8af6b91201a25bd4a90cd01e)HQ Geometry by Shoker.
* [`e8ed6f1`](../commit/e8ed6f1e23b4736d0ae7901027ac586a0397f7fb)xrSdkControls: Output x64 binaries into bin folder.
* [`5436c69`](../commit/5436c692f23ed6e8497bf4e1d0ce3b53503c1e82)Update LuaBind.
* [`69f7999`](../commit/69f7999ae66da90994c12a41961e5406a8ee11bb)Update LuaJIT to 2.0.5.
* [`fc16e3d`](../commit/fc16e3de9ba802e9da11e870a442ee014168365e)Correct files to comply with xr_ini.
* [`ef3c96d`](../commit/ef3c96de2f5f16613ff976ed38dfc6f7ee5a5c41)xr_ini refactoring.BOOL to bool.LPCSTR to pcstr.and others...Something taken from commit: https://github.com/Im-dex/xray-162/commit/ceb65185ebf3a8d481903016187746cf6f5b1aed.
* [`7b87b2c`](../commit/7b87b2ca04b6ca5fa2754a53fae2babbe473112d)dTriColliderCommon.h: macro replaced with inline functions.Thanks to Im-Dex. Imported from commit:.https://github.com/Im-dex/xray-162/commit/98f5477abac38b807e22b4a699b6abdf200bd9db.
* [`8ed36ae`](../commit/8ed36ae2afe8b9113c9cf9ae1cd1057b149afb4f)Export bit and FFI to script engine.Thanks to ForserX.
* [`20032e9`](../commit/20032e91a537603e6bafb4a2bf7145d556ce77e7)Particles: less load on CPU.
* [`0fe94e6`](../commit/0fe94e6b2c0f8ec23f96ea3d9c3e3519b1a86b53)line_edit_control: small refactoring and reformatting.
* [`85cf953`](../commit/85cf953969dd094e35ff8f5fa5f2c8730afc67bb)Use own lua allocator.
* [`8719cec`](../commit/8719cec1f72cff02f7253f414bf0757216872de4)Bring back С++ PLC functions.Currently not used, I'm testing if SSE function working on x64.This was deleted with commit https://github.com/OpenXRay/xray-16/commit/cdd6c53d7530b48f9222415409c9f0c352267de4.
* [`f1bbc91`](../commit/f1bbc91d90381e42135096583da84d81e6654325)Bring back C++ SkinXW functions.They was deleted with commit.https://github.com/OpenXRay/xray-16/commit/cdd6c53d7530b48f9222415409c9f0c352267de4.
* [`549d1bc`](../commit/549d1bc670329fe601aafdbc2dff3147ee619602)xrCore refactoring.
* [`be5c51c`](../commit/be5c51ca4d0ebcdcf0d110884b9cf49a6a8a3a4a)xrCore/_flags.h formatting.
* [`b83da98`](../commit/b83da985d10a1c085e30aaa08536aed022b06182)xrCore/LocatorAPI refactoring.BOOL to bool.LPCSTR to pcstr.LPSTR to pstr.NULL to nullptr.And others.....Something taken from:.https://github.com/Im-dex/xray-162/commit/1d8d255b310a29ee2dc87010ae06985df631f34c.
* [`2d8294e`](../commit/2d8294e07a40425386cdf7580f54013e0c48f6bc)xrRender: use C++11 alignas instead of ALIGN macro.
* [`1077e04`](../commit/1077e04e08c4342231970a19641c480e47f701b5)Renderers: sincosf asm replaced by std sinf and cosf calls..From commit:.https://github.com/Im-dex/xray-162/commit/3e2e868c3f396086abfca20c0a942f8b55480d8f.
* [`7912112`](../commit/79121121c67a971f9e23b9859b9c4790fa1a25b5)Replace DEFINE_* macro with inplace type alias (Part 3).Thank to Im-Dex..From commit:.https://github.com/Im-dex/xray-162/commit/9107297c025f788c7912ac82de46af070e68bf1b.
* [`892f9ff`](../commit/892f9ffcc33b61887e314340cecfb846b603eff0)Replace DEFINE_* macro with inplace type alias (Part 2).Thank to Im-Dex..From commit:.https://github.com/Im-dex/xray-162/commit/9107297c025f788c7912ac82de46af070e68bf1b.
* [`ece7b6f`](../commit/ece7b6f01809452af27d431f299358a2c62f1f21)Replace DEFINE_* macro with inplace type alias (Part 1).Thank to Im-Dex..From commit:.https://github.com/Im-dex/xray-162/commit/9107297c025f788c7912ac82de46af070e68bf1b.
* [`9b82b37`](../commit/9b82b375e18f9aff7225cb8d5eae0f9b2d4a4629)xrRender/ResourceManager.cpp: reclaim is now bool.
* [`a756161`](../commit/a75616183af8d3b2fbce25584eaeb349e5548a0a)xrRender/ParticleGroup.h: isPlaying() is now bool const instead of BOOL.
* [`5ba9a32`](../commit/5ba9a323cef9fb8d754bf210bab3f0b4137bf03a)dummy.vcxproj manual cleanup.
* [`37b8cf1`](../commit/37b8cf15cfbc9b8d2ac2f9a3e60f6286913f0727)Change dummy.vcxproj to be DLL instead of EXE.
* [`fb907f2`](../commit/fb907f29ab0b54f5c085b47f16d4716bf0d87b18)xrCore: intrusive_ptr refactoring.Thanks to Im-Dex.From commit:.https://github.com/Im-dex/xray-162/commit/ae4b026084d2919a6e2ee4b2d25d7413e036f137.
* [`1f3d298`](../commit/1f3d29864980e08b6021135fd1ee50dc0c5abbaa)xrCore/_quaternion.h: cleanup code.
* [`b24059e`](../commit/b24059e14cda2a9424a043c03a431fa26ea4ae13)xrCore: thread safe crc32.Thanks to Im-Dex..From commit:.https://github.com/Im-dex/xray-162/commit/1f60c4df4fddaf39f12fea0afe00086945c4b82a.
* [`9e0ca32`](../commit/9e0ca321f94f10ca1c9800fec2ef8c5ed41bb6b3)Renderers: type aliases instead of type defs.#pragma once in correct place.
* [`f02b913`](../commit/f02b91370e67f34bc7aee2df9e7bc6f523a0a95c)_matrix.h: _valid() is now bool instead of BOOL.also formatting and type alias instead of type defs.
* [`72688e8`](../commit/72688e8adea0ab7e74f00b4466a30771c918b9c4)Renderers: BOOLs changed to bools.
* [`6efa117`](../commit/6efa117dac5da867fe3f6def1c7958863b9fd7ed)xrSE_Factory: replace xr_new with new.
* [`3700132`](../commit/3700132231102e5090338484c01ca513eb0a1d3e)xrGame: Compatibility with new XML parser.Thanks to Im-Dex.From commit:.https://github.com/Im-dex/xray-162/commit/05490c84817892a0d37cc0a71834924bac6126f3.
* [`ed8eac4`](../commit/ed8eac410a186d0dcb647ad162bc9ea6732c2136)xrCore: TinyXML replaced by pugixml.Thanks to Im-Dex.From commit:.https://github.com/Im-dex/xray-162/commit/05490c84817892a0d37cc0a71834924bac6126f3.
* [`d1a8921`](../commit/d1a8921d4e90c6087b72d58c653052d9610f9f76)Missed Mixed configuration update to VS2017.
* [`295aade`](../commit/295aadee98357114558a2cb5ae712b28308855d9)device.h: formatting things.
* [`626d306`](../commit/626d306e600f4f29ab5e4d1c7eaee0d082bf7a05)main.cpp: pcstr instead of LPCSTR and const char*.
* [`fc6a52d`](../commit/fc6a52dd287c1f0cc8628a5551b86c0a1cf1f0fc)xrCore and xrGame XML: use own pcstr instead of Microsoft LPCSTR.
* [`62f56d7`](../commit/62f56d7d8e87c39f317f026b2fabc0b94a8f9d33)Replace TRUE, FALSE with true, false.
* [`5a3b1e4`](../commit/5a3b1e4f83a186c904989d22072494d1a3241312)Make xr_vector.h self-contained..
* [`82bfa36`](../commit/82bfa3678a794fdd2db26450fca961ec6cd02f60)Replace POSIX function names with ISO C++ conformant underscore-prepended names (strupr, strlwr, stricmp, strcmpi, unlink, itoa)..
* [`3ea5183`](../commit/3ea5183c0c3c83b560bae7282e0368a080522492)Disable .bsc creation for MAX_Export60..
* [`6f24305`](../commit/6f2430521181a48d58e6197b5511cf4918535b1f)More header cleaning, and a few compiler warnings squashed..
* [`8e1d0b1`](../commit/8e1d0b1378c8d0ecdc01907ee13c94e9b262620e)Final touches on VS project files after moving External..
* [`9998198`](../commit/9998198867ca68927a990a2202146a29c6da89cf)Compile-time dependencies reduction and minor formatting cleanup..
* [`e095aaa`](../commit/e095aaabd0f1f8263a651b335d352c470c96b060)Minor cleaning of xrAI VS project file..
* [`33fdef2`](../commit/33fdef2e6e9092bfe49b8e577271d4f9da066b09)Teach Vlender_Recorder about bool instead of BOOL..
* [`7e21269`](../commit/7e212695003a872948dc942c65ea7e89d9799670)Teach CTextureDescrMngr bool instead of BOOL..
* [`0c055a7`](../commit/0c055a72238118704c94633f405bc1d84dc8643b)[FORMATTING] + compile-time dependencies of object_{destroyer|loader].h.
* [`f6e3fd5`](../commit/f6e3fd5ee8bd3181aab60be4aa2b250cdd71aff1)[POSIX -> ISO C++] strcmpi..
* [`f9c8e21`](../commit/f9c8e21edce2737cefcbf1e7e6b9a04b7b98533f)cxImage/ximacfg.h compile-time dependency tweaking..
* [`b466f3c`](../commit/b466f3c236618dc3d4f4e2db170ca939cc4fa9e2)const-correctness for get_token_name() and get_token_id().
* [`3e1e4e6`](../commit/3e1e4e698263b5391280b0fa07efe3dada876fe0)Make cxImage/ximajpg.cpp compilable in debug build..
* [`a036868`](../commit/a0368683e8edd2ace0bdcd06cca1e3a1d229ae6d)Make _stl_extensions.h more stand-alone capable..
* [`51f3eb4`](../commit/51f3eb439e471e5c7027b4027ef360e060631573)xrGamePersistent.cpp: use alias instead of typedef."my_super" renamed to "super".related to previous commit of tamlin-mike:.f5d67ba805483797d43323212e7e551d87199f3d.
* [`f5d67ba`](../commit/f5d67ba805483797d43323212e7e551d87199f3d)Get rid of Microsoftism '__super' in CGamePersistent..
* [`6a0d250`](../commit/6a0d2509b5b464aff2e2fd113ce76e8af85750a8)Give xrMemory_POOL.h pragma once, and make it more standalone..
* [`0f22237`](../commit/0f2223750b7a117489367c4de23454fad5a48030)Give xrCore a dedicated PCH 'folder' (VS project file filter only)..
* [`7a92351`](../commit/7a92351a3594a4594115a1d13bcc0f5367650bc1)pragma once to a few more header files..
* [`2409db7`](../commit/2409db7814784c77855b2c8fd46112a542bfab08)More PCH work for xrGame..
* [`c64e28c`](../commit/c64e28cba732394f0c25214d475fe8090f0fe238)Cleaned up xrbinup.cmd a little..
* [`563c5a4`](../commit/563c5a4fcf78e6a2ed8de89f2189aa3129bafb33)A few more POSIX -> ISO C++ names (prepending underscore)..
* [`884b4db`](../commit/884b4db5f3eee7e8ea0aea8119aaddb07dd0af58)script_properties_list_helper.cpp: is_class<T>::result replaced by std::is_class_v<T>.Based on.https://github.com/Im-dex/xray-162/commit/00d150217ae6fdab6064159a4aa5438bb83de256.
* [`c345b9e`](../commit/c345b9e0248266d09a08a575ba325b773f46e4f1)Timer: QPC usage replaced by std::chrono.xrGame profiler need to be updated too....From commit.https://github.com/Im-dex/xray-162/commit/4b7c63bdcecd1e05a66e93aeeb5561f9365b7ff8#diff-35623a6ce0c7456fe4f02444978619bbR40.Get rid of some Borland stuff.
* [`dca97fe`](../commit/dca97fe5b2e3d6f7f82fff65b9b153a1417131aa)ttapi: __asm pause replaced by _mm_pause..From commit:.https://github.com/Im-dex/xray-162/commit/e5e71c9526dd95a4f9cadc53aa603a29279914ca.
* [`c289fee`](../commit/c289feeae57633d0c7d2ef1015ec86eed7db8c36)xrCore: obtaining CPU information was rewritten to C++ instead of ASM.From commit.https://github.com/Im-dex/xray-162/commit/ddf25980346eb66b4ffba15cd623f77e718848d6.
* [`6f94e86`](../commit/6f94e86fd5b7c82bc4adc7b6a602bb67d2a17c22)Make xrCore types portable.From commit.https://github.com/Im-dex/xray-162/commit/d57b70e7329c2d3326e7193cdee66e38177abb8a.
* [`4417a1b`](../commit/4417a1bfb7db53cdbf95a46e60f0115014082fb5)How did this happen.Did not see some mk_pair and thus forgot to replace it.
* [`9e3f801`](../commit/9e3f8012ad604a0fd896e59e1c8bb741c1ce846d)Update projects to VS2017.
* [`7eabfa1`](../commit/7eabfa13d4c25e769fbf8113b02bf44bc6fa2a00)Replaced _min and _max with std::min and std::max.
* [`fa081b4`](../commit/fa081b4e160f1aac69fe82ed357bb675db1f6ed8)xrCore mk_pair replaced by std::make_pair.
* [`d6ea761`](../commit/d6ea761dd4428f91a0a87d3aa2b37fe2e9659f39)Few more STATIC_CHECK->static_assert replaces.Is this correct?.
* [`392ee43`](../commit/392ee43ece46e765e41ec8fb1cb872561b114ba4)Replace STATIC_CHECK macro with static_assert.
* [`54f4f68`](../commit/54f4f68d57a955466314ffd5ae179321b932da3c)Improve build system.
* [`480d75e`](../commit/480d75e5f1ea6ee082a7ce1fbd6b661c6e871e7c)Just small text appearance change.Not related to PVS or any bug.
* [`cc2f94a`](../commit/cc2f94ac378faed97d6d9caf5e7b80b092a504dc)engine: Delete Mixed Platforms configuration..It is redundant and broken..
* [`ba55395`](../commit/ba553955c4facf1698687ca8cb9037e0797afa24)Externals: Switch to a static build of Crypto++ 5.6.5..Crypto++ has some FIPS Validation requirements on DLL builds that we don't need..
* [`899639a`](../commit/899639a897c16c493b967ad3c4afa5cd07dfceff)Update luabind submodule..
* [`7f8af89`](../commit/7f8af89f0c532271007ea332a5dd1a54b8379f7e)Crypto: Replace OpenSSL with Crypto++.
* [`9a47507`](../commit/9a47507383f9281e49125a0b9836a821fbaea222)Update luajit submodule..
* [`befe41d`](../commit/befe41d686b3e8f2cb15fd67d94ef91d7b2b39f5)BugTrap: Output the import library to lib..
* [`e427ada`](../commit/e427adafd733aedc66d0a1d33d93b3b2b3523ebf)Externals: Update luajit module..
* [`1b33e20`](../commit/1b33e202407e020b0a9a658fae63c846b3a2f446)Externals: Don't specify debug information properties in projects..
* [`6cbf9e4`](../commit/6cbf9e47b645ae738a4e8b0e1dfd921285e1212c)Externals: Always use Multi-Threaded DLL runtime..
* [`269ddee`](../commit/269ddee02c16564a984f9a307ecff3af0801dc04)It was never used. For what purpose this int did even existed?.
* [`e45334c`](../commit/e45334c078692e3b4b011c4f791b24efcae09757)Expression is always true.
* [`c81bbcf`](../commit/c81bbcfc2c341e6cfd40a658cbeda14b1554b1e2)~NVI_ImageBordered() hides ~NVI_Image().
* [`792fbf7`](../commit/792fbf76db59c1f566e6e908980faff0c34f9bf4)Small xrSound improvements.
* [`7c37f74`](../commit/7c37f741c62570160aef6be9c695534505ad192c)Ported CPU detection to c++.
* [`11278f1`](../commit/11278f108e0ad52264bef469977c88412cb40c45)CxImage Linux port.
* [`a7d1f14`](../commit/a7d1f14f1ed1f66d3446703f7351c7c669b2f022)NVTT Linux port.
* [`333ef6d`](../commit/333ef6d326a75eb28331f87c8dc18e361ce9d9dc)Updated submodules for linux.
* [`1c83786`](../commit/1c837863161dd79bee5e37568ec058c7dbbb9e68)Convert all files to UTF-8 encoding.
* [`a8fa773`](../commit/a8fa7736faf079897b8605b3893a08b3e0f5d69f)Convert all files to UTF-8.
* [`691bcdc`](../commit/691bcdc11cdfb2e5fb8658a386bbb010cdd765a8)Reformat the source..
* [`2b938ea`](../commit/2b938eaa7b258edc038b24a74363e276b2ace262)Reformat the sources..
* [`3cc5410`](../commit/3cc54109db655a15208b9d2d927ce90edba3598c)Update clang-format config..
* [`060ceaa`](../commit/060ceaad7b5eaa7865b5f5f873780b51498e7ffa)Update luabind (switch back to xray branch)..
* [`56551cd`](../commit/56551cda3c6e6d6990810c3a1ba9c4f961b31885)Update luabind..
* [`925dbad`](../commit/925dbad2b4209b3eee94805f17d67a5dcfddcfde)New splash.
* [`2a49eac`](../commit/2a49eac5a3448e3c7071bf05e864047f368bbf9c)Change splash.
* [`1885aa9`](../commit/1885aa90ca81f59b1f19a4d863a5a5b42b39d55f)Updated code style for feac16b534569dda299bcf60305bbf725c784dc3.
* [`b40179b`](../commit/b40179bdfabf78cec8dfdafd574f3a9eb9424b6a)Some rework for 5c01f453693bafb4af970972f7867a06ef9d398b.
* [`92aaa6c`](../commit/92aaa6c0d5fb85de2f28e86b21ee882a017f86b0)Revert back https://github.com/OpenXRay/xray-16/commit/42fbd81af6215865aca811b20de04b54bee20c73.cuz with it they don't spawn ingame in SP. (crash in Pripyat Undeground).
* [`c96c2e4`](../commit/c96c2e4cc9fadf29c023464ba1885e7351d68943)Reformat source code.
* [`ea2a7ce`](../commit/ea2a7ce3b573ce666fc54d88efa4cff9824028f1)clang-format: Adjust AccessModifierOffset for IndentWidth..
* [`d0726ca`](../commit/d0726cad9b442abc6b18144ee22d3c5199835124)Revert "Reformat souce code".
* [`28313d1`](../commit/28313d10aff692f0be5e3d93b21f3e93dc932802)Revert "Reformat souce code".
* [`ef6a5a0`](../commit/ef6a5a016efa5499141b25af8e1bd0f0f23c7c31)Reformat souce code.
* [`34ab0fb`](../commit/34ab0fbfb2dee554cc9e8ee3331efa1c248b5c63)Reformat with new clang-format config.
* [`1f4f6ee`](../commit/1f4f6ee6f435aa88ea6c01c9aeb096cd9672c5b4)Set spaces-before-comments to 1.
* [`716dc03`](../commit/716dc0364691082f5055404f27cd537283be9e9a)Reformat: Common.
* [`5f64707`](../commit/5f6470792b105bdd2a110751f87f88e900fb3e9e)Reformat: Include.
* [`88a3f6a`](../commit/88a3f6a31518542ba956dfa817c04489f6d71350)Reformat: Layers.
* [`3d01d0a`](../commit/3d01d0a3b1a0585dc160f54ba2d6df017d998128)Reformat: utils.
* [`e79bc5e`](../commit/e79bc5e509a63d9e27f3adb5fd35796b7652ee40)Reformat: utils.
* [`be1a18f`](../commit/be1a18fdc523903ef3aace3e39b76973003240b0)Reformat: xrD3D9-Null.
* [`3dbacd3`](../commit/3dbacd39bf0b356e3c5b5aa6fb41b7822a917205)Reformat: xrAICore.
* [`521f856`](../commit/521f85615a07c2684335b492d7e9b9938bf998d1)Reformat: xrCDB.
* [`ef48491`](../commit/ef4849190da23595f2dca1ef276f7c9f98cab740)Reformat: xrCore.
* [`eea17cc`](../commit/eea17cc094f99a7648b07085a558d726f4844cfc)Reformat: xrEngine.
* [`ed510c6`](../commit/ed510c65879da42ce134d989ccb95d32fa687cc1)Reformat: xrGame.
* [`6cf7972`](../commit/6cf79729db2fa6847c41904d30d812c177092cc9)Reformat: xrGameSpy.
* [`32e8f37`](../commit/32e8f37eb640bd6661d5766542189507f8dc9713)Reformat: xrNetServer.
* [`cad7b7c`](../commit/cad7b7c26f6f030af93d2d1be85dc03affdbeb8a)Reformat: xrParticles.
* [`848c60d`](../commit/848c60d22d9b3f902ff8e94be8d78ab5f1f7f5d5)Reformat: xrPhysics.
* [`b2244e6`](../commit/b2244e6b123d8d7f1fa2eb847ef8d656f6731684)Reformat: xrScriptEngine.
* [`00c727d`](../commit/00c727d42bbcc473c66a118dd3500e507d2cba3c)Reformat: xrServerEntities.
* [`6852d9d`](../commit/6852d9d7cfe361217fd614426ff56d8fab031a9b)Reformat: xrSound.
* [`0c4cdb9`](../commit/0c4cdb9092633afbbabbc939ac769d865a3fb9ff)Update clang-format config to fit style guidelines.
* [`2754d42`](../commit/2754d42a1bf2a259eeb9a40af71c6ff5a119e041)= can_trade was erroneously set to the same value as can_take. I'm quite positive this is a mistake since many items, like attachables used for animations are marked can_trade = false but they still show up in trade windows. With this change these items correctly do not show up for trade..
* [`5f019d8`](../commit/5f019d8f883625af96a0ead06c5f0c732e456e87)This reverts commit 74b862f66a44cd896f913e4d9e2484c44d02b376, reversing.changes made to 7efe143728e86ef9ee72cf0fe5cd5e2e8b37033c..
* [`570f74e`](../commit/570f74e8390c313970c4a23bedcfaec6d87b442f)Functor: Make operator() specialization fully specific to functor<void>..
* [`9701519`](../commit/970151945dce451e0afd55b5edc93749d114e8a7)CEntity::KillEntity: Detach Actor from Vehicle or Mounted Weapon upon death to circumvent crash with character_physics_support.
* [`473004e`](../commit/473004e72f72526428c0258945efd8db5cefe167)scripts/ui_sleep_dialog.script: sleep_st_tbl changed to self.sleep_st_tbl. SetAutoDelete used for main dialog and message box dialog..
* [`f59215c`](../commit/f59215cdad58e58d1a0e223aae29e48ca68b8fe5)HudSound.cpp: correct ambiguity with set_volume.
* [`7d5bc28`](../commit/7d5bc2850162ff2eab4cfd37b1f995b57572ca06)LocaterAPI: ignore processing of Thumbs.db, which are hidden files created by Windows which can cause X-Ray to crash on startup..
* [`78cfe2a`](../commit/78cfe2aa1aa1c6649ffe5dab9dc4b3e1fccff3b5)CStalkerAnimationManager: The infamous 'error in stalker with visual' related issues can be averted by resetting.
* [`1bee8ef`](../commit/1bee8efb2f45b973886aabbf2428db2993752faa)xrCore/xrDebug_macros: Ported to XR_ASSUME..
* [`817f2a7`](../commit/817f2a7af5484eee8a47adb9fb6d28584920c602)Common/Compiler: Introduced XR_ASSUME() macro..There is the only one "assume" usage yet, but the macro is useful for.future optimization..
* [`21a7f2e`](../commit/21a7f2ed902ccfc809444ee1399f464e05a0bfe8)xrCore/memory_allocation_stats: MSVC declspec replaced by a macro..
* [`2488da9`](../commit/2488da9ed72acefc9546099194dad21c6949bed4)xrServerEntities/alife_space.h: hit_types_token marked as extern..The variable is defined in the cpp file..
* [`b8b2432`](../commit/b8b243257b42b8dfc3615d8414edf3bd5c6c5562)xrServerEntities/smart_cast: loki typelist now included only if needed..
* [`c8f87ab`](../commit/c8f87abf7cf2548b35dc3cf977ad211d940e0de1)Decouple and update lzo..
* [`c92eb8d`](../commit/c92eb8d956e5035bb909fad13c2b27682b933f1e)xrGame: delete unused code..
* [`abd6f22`](../commit/abd6f229077d2a02aeee322b8893eb608f343bfb)decouple lzo from xrCore.
* [`7f40891`](../commit/7f40891c8be274d059578f5d017248e0b4d7087d)delete cp XMLParser from xrbinup.
* [`795adcd`](../commit/795adcd651f0234164177a25da3f97e4bd10384d)delete cp XMLParser from xrbinup.
* [`66323ad`](../commit/66323ada28021575be648ac6a3000adc0500c1cd)glState: Apply Stencil and Color Write states..
* [`4d51b89`](../commit/4d51b89a9ec59c121525b3ca3f588de3834dfc18)Revert "blender_light_mask: Set the diffuse sampler.".This reverts commit c47e38c19d7f08b8bd57fbfab30a8887e57abaae..
* [`d8119d2`](../commit/d8119d2d71cb2f506d455df9ab0e97cb010799d4)r2_R_sun: Update to CoP version..
* [`45d6808`](../commit/45d6808f30ae09dce34ff7865a98b25c0284fda4)glHW: Don't use a separate clear framebuffer..There were cases where the attachments were not fully cleared when using a separate framebuffer..
* [`63fb1a8`](../commit/63fb1a84058bae7cfad1761422ca44fb2b7e32f9)shaders: Reorder gbuffer render target outputs..
* [`2407c94`](../commit/2407c94762ea7c63b751b2838e228f803a62ede1)gl_rendertarget: Always set all draw buffers..
* [`a854ef6`](../commit/a854ef60a07133eab0eb3d3a406e89e5510410dd)rgl: Implement DX10 shader options..
* [`c47e38c`](../commit/c47e38c19d7f08b8bd57fbfab30a8887e57abaae)blender_light_mask: Set the diffuse sampler..The samples aren't actually used, but we should at least make it valid..
* [`c1edd05`](../commit/c1edd0565aaeb6c88a8db156ae27c92da26a22f8)shaders: Mark screen_res as a uniform..
* [`3d57b07`](../commit/3d57b07e1490cf5834981ccc990f7389051ee6d7)glBufferUtils: Don't normalize the texture coordinates..
* [`63a089c`](../commit/63a089ccefd677d9a9a868ed20d4d2862a9db3da)shaders: Switch to floating point texture coordinates in detail shaders..
* [`a954329`](../commit/a954329ada230bc4213504920c16f8efc3e65af1)dxFontRender: Apply offset to OpenGL renderer..
* [`b54afed`](../commit/b54afedd20f54828fc9b6eb1fd5043af86f6eb62)shaders: Switch to floating point texture coordinates in tree shaders..
* [`daf2abb`](../commit/daf2abbb288caf9c9466f782e0c621ce616c9718)shaders: Update common_iostructs..
* [`eb7dbfc`](../commit/eb7dbfc07fa2c6f50a0194b31631446a538c960f)shaders: Always use floating points for texture coordinates..
* [`5ad54e9`](../commit/5ad54e9f903524ea3184ea114ddd7865923bd98a)glBufferUtils: Use the state cache when switching the vertex format..
* [`76b9cfa`](../commit/76b9cfa1fd5560f8277a5b6c5d1b00b7ffe248bb)R_DStreams: Rebind the buffer before unmapping..
* [`59a054e`](../commit/59a054e051e907396e3032a5a6e78014ffda1a26)shaders: Normalize position in skinning structs..
* [`f3b036b`](../commit/f3b036ba04b81bf7780c9ec42a3a7a92ac1f9361)rgl: Turn off shader optimizations in debug mode..
* [`c47d03f`](../commit/c47d03f2252b2cea8c0e5534d0c9172d1c6cd92c)gl_rendertarget: Create a dummy shadowmap color target..
* [`20eba73`](../commit/20eba73365939d6a8347443936235bac75146197)dxEnviromentRender: Use CTexture constants..
* [`1182401`](../commit/1182401b3cad984178148f131f13b3e899b9c39f)CSkeletonX: Also copy the m_Indices on OGL..
* [`4fe8459`](../commit/4fe8459d314763bd97d875541503b2044addfc99)Externals: Replace glBinding with glew..Unfortunately glBinding is much harder to debug..# Conflicts:.#       .gitmodules.#       src/Externals/glbinding.vcxproj.#       src/Externals/luabind.#       src/Externals/luajit.#       src/Layers/xrRenderPC_GL/xrRender_GL.vcxproj.
* [`751a578`](../commit/751a5783ca93d9bf36fb9ff216a78678855ebf6c)glTexture: Implement 3D texture loading..
* [`1140353`](../commit/11403539b7e01b703e38c38d428f5d6202bfdcef)shaders: Implement deffer shaders..
* [`819331f`](../commit/819331f295745117250566cfb9b3c0ec3c2779c5)gitignore: Exclude *.VC.db files..
* [`be04304`](../commit/be04304fadc97a6b554d8d05c7957da649a3f777)Deployment scripts: use copy when cp is not present..
* [`435918a`](../commit/435918a201bd91fe48a175f1c1860b4d79b9a646)shaders: Port a sampler in common_functions..
* [`2984b64`](../commit/2984b64618086bd599076a481a56a9e5c72cdb17)shaders: Port simple to GLSL..
* [`e82c4b0`](../commit/e82c4b0df42b7747bd6981e205343e54a1ae3a75)Blender_Recorder_GL: Consistently use DX identifiers..
* [`3e02daf`](../commit/3e02dafa48aea834f5a5f11039bbf004afee803a)shaders: Implement hud shaders for OpenGL..
* [`ed77133`](../commit/ed7713370b6612162070dd3cc47245b31b96376a)glState: Also track the scissor test state..
* [`50ae457`](../commit/50ae4572db440abf272a552cddf6d15056befa2f)r_constants: Copy handler function when merging constant tables..
* [`e4b1df8`](../commit/e4b1df85266e9b17319629d4175158bc023837ea)glHW: Update TODO..
* [`9ca7717`](../commit/9ca771755eccba85c1d033df9840df47854f675e)gl_rendertarget_phase_flip: Render the scene up-side down and flip it as a last step..Allows for easier compatibility with DirectX..
* [`a03a90c`](../commit/a03a90c53cbff5da1ac1d4f99e748c338f9e400e)engine: Don't build editor modules..
* [`019c8b5`](../commit/019c8b55054c65d4c97aa9b56a864c5eb2bb12da)Reimplement MSVC DEBUG_BREAK macro using __debugbreak intrinsic..
* [`e13c2c5`](../commit/e13c2c5cb2761ec85c972c943e296905d3826d0f)Replace int 3 to DEBUG_BREAK macro..
* [`c780609`](../commit/c780609fc4b98d14437fc7076031222c493c4bde)Exclude editor projects from build configurations..
* [`6f94409`](../commit/6f9440967ab42058172f5543fc83ab9ed86605d2)gitmodules: Use HTTPS protocol for submodules..
* [`1d29437`](../commit/1d29437a6617f7eaa5278bfd3e63c9c44f47603c)gitmodules: Use HTTPS protocol for submodules..
* [`cf1500e`](../commit/cf1500eab9486a8c946b22f4e620fd2d142efc79)Implement CrossFire detection. Close #41..
* [`8dfdc4d`](../commit/8dfdc4daf646f3d4f0ab48df935d886ea95aea49)Replace xr_new<T> to new T..
* [`b287444`](../commit/b2874445f46d62beca992c1eb5bf22a8cdd67752)Render performance statistics with single OnRender call..
* [`2ee0035`](../commit/2ee00350d1b64974e8ca783e90bc220e2dd46298)Delete copy protection remainings..
* [`32db2cf`](../commit/32db2cf2e63fa147a6af58f63004940b25b5c9de)main.cpp: Cleanup and refactor..
* [`e4e9ce3`](../commit/e4e9ce365366548fbd3165de4f7ac6a78ecfe97b)Reorganize xrGameSpy headers..
* [`37eb0f6`](../commit/37eb0f6b7f9e482d4851a8c138f74608f65fa483)xrGameSpy: Cleanup redundant declarations..
* [`77b7f0d`](../commit/77b7f0d14dc87eeae8db82770005aa950e134aed)xrGameSpy: Delete default readme..
* [`56b8834`](../commit/56b8834027d473564fec16c80c27edda97edab40)Delete unreferenced xrGameSpy sources..
* [`0843b75`](../commit/0843b755b8eeb2538281c6036fde223ad586f681)Prepare GameSpy wrapper for moving to xrGameSpy..
* [`16c9796`](../commit/16c9796eca8ab74c528de452a4ca7a58d1b04671)GameSpy: Prevent assertion failure in GSISocketSelect..
* [`3bca1e2`](../commit/3bca1e2e2487cb1a8ed1c3983c86970be5917d0b)Eliminate C4456 warning..
* [`169b901`](../commit/169b901e493a2c1af4c80a5de8ef3cf7cd7ad66a)Prevent 'ding' sounds caused by Alt+key combinations..
* [`0e56552`](../commit/0e5655297675651a9274fa26d43ce7f3ad4bfd2b)Restore cursor clipping when application window gets focus..
* [`7de32ef`](../commit/7de32ef326f64d8efa08dc559d65d6edec34e530)Implement screenshot feature for DX9 window mode. Close #102..
* [`28261db`](../commit/28261dbfc7ec634d158e121d9418de3ff19d9334)Clip desktop cursor in window mode when game cursor is hidden..
* [`2e5489b`](../commit/2e5489bbc4f485a145e6d10cf748befd4efb8e08)Rename xrXMLParser.cpp/*.h -> XMLDocument.cpp/*.hpp..
* [`b56d7af`](../commit/b56d7af50800704f27b7ba5b58ddbc884e1adfc6)Rename CXml -> XMLDocument..
* [`259afbc`](../commit/259afbcaa43b48dbbf2717cde182669affa111db)Rename xrCore/Xml -> xrCore/XML..
* [`6a7a05e`](../commit/6a7a05e862d25fe30629720fe92da7146db79860)Eliminate C4706 warnings..
* [`7e5ea13`](../commit/7e5ea139fe7d182e71c4f67390aa7d2c59621292)Delete commented vid_quality_token/vid_mode_token initialization code..
* [`fa9db40`](../commit/fa9db40a171850ba80b29ff86b9997c931eb9393)Eliminate MSB8004 warnings..
* [`b205959`](../commit/b2059590bbc6a0baddd94410da8759f26de17960)LW_Server: Eliminate MSB8012 warning..
* [`cf44353`](../commit/cf44353a2117cf147bf80ddb5c3ae469e5b83eeb)Reset WindowsTargetPlatformVersion to its default value..
* [`701fba8`](../commit/701fba8e38b83149be96a61928daed1a5bc407d9)Update build instructions with the VS info..
* [`f77c532`](../commit/f77c532ae24bb2525e279e5e45068fdffc719c67)Update build instructions with the .xrbinup_xxx scripts..
* [`baffa0e`](../commit/baffa0e9167cc54d924d3a422408ec9f28e731f2)Update build instructions..
* [`952b9da`](../commit/952b9daf972e39c2b67f8b702acb0bb0988d9487)Use DEBUG_BREAK instead of DEBUG_INVOKE..
* [`a0eb905`](../commit/a0eb9051054ecfcee35d04e68760b305e40689e5)Common: Convert from Shared items project to Utility project..
* [`3753db3`](../commit/3753db386a831e46a24291a33c35d5741b93522c)Rename missed Platform.h -> Platform.hpp..
* [`47c7cd8`](../commit/47c7cd88c8478067eac5d68c6548b7d15bf57c6a)Rename Platform.h -> Platform.hpp..
* [`b57adb8`](../commit/b57adb8315a6eaa9b1dcc3c333dcd4ac21e74552)Disable 'appname has stopped working' popup dialog..
* [`705f2da`](../commit/705f2dae236d2372057c91abc3199da1a14ac0cf)xrDebug: Refactor Fail/Error/Fatal/Backend functions..
* [`28c2d19`](../commit/28c2d19b187f5a4b9b39fa84f722c17f927d0f78)CScriptEngine: Use dynamic buffer instead of _alloca..
* [`75c43be`](../commit/75c43bed6d1d5ef458ad5896efe83a0af8dd3bcf)Set Zc:forScope+ for Maya_Material_2009 (#104)..
* [`088f1d4`](../commit/088f1d4108b32aa8df81f2a485426348786274e9)Set Zc:forScope+ for Maya_Material_2008 (#104)..
* [`e7da906`](../commit/e7da9064d79cbd7f0d7cfef7e5b67aa542cd8a5c)Set Zc:forScope+ for Maya_Export_2009 (#104)..
* [`b8117c3`](../commit/b8117c372820dfdedcbac1a59782d5ba3f9b560c)Set Zc:forScope+ for Maya_Export_2008 (#104)..
* [`30cad26`](../commit/30cad26443a64e3b62dc02ec9e10f80ed46b4bb5)Set Zc:forScope+ for Max_Material_60 (#104)..
* [`4fff282`](../commit/4fff282990bee6a4f023789dc0c7138ad4038ec4)Set Zc:forScope+ for Max_Export_60 (#104)..
* [`33b6624`](../commit/33b6624ed8438b19c767bb4cdac041409241daa1)Set Zc:forScope+ for LW_Shader_80 (#104)..
* [`f55f99c`](../commit/f55f99cced30c702122e9ac49b5510b47b55ccb2)Set Zc:forScope+ for LW_Server (#104)..
* [`8dd0847`](../commit/8dd08479fa854a38c333023b95da011097e8975c)Set Zc:forScope+ for LW_Export_80 (#104)..
* [`a87a0db`](../commit/a87a0db18e783069a93d94c76e14a4f9aad928db)Set Zc:forScope+ for xrRender_R4 (#104)..
* [`1b68a3f`](../commit/1b68a3f5b4043f9947bfd77bcbc4adf82b72fcab)Set Zc:forScope+ for xrRender_R3 (#104)..
* [`993864c`](../commit/993864cfea0be738f9c7b883f0eab02c7f7f3dda)Set Zc:forScope+ for xrRender_R2 (#104)..
* [`6401806`](../commit/6401806fcb268fbd7c9627e67590495c412bff57)Set Zc:forScope+ for xrRender_R1 (#104)..
* [`00df1ac`](../commit/00df1ace8d1a74e4fc0941e13c54a72a88700ee0)Set Zc:forScope+ for xrRender_GL (#104)..
* [`46cadde`](../commit/46cadde673f04c193a4f47fda9b6d330f664412d)Enable C++ exceptions for all configurations..
* [`e5b215c`](../commit/e5b215c2ad2ad9ebd3bd173aa997cfaf4e2d3220)Ignore C4458 by for entire solution by default..
* [`d9f3f3e`](../commit/d9f3f3e4aeccd0b0b9589ebfd7e8fd0082f51463)xrCore: suppress C4091 in DbgHelp.h..
* [`816fca9`](../commit/816fca973cae3cf0a7df28b45b965f7fd92f6742)Don't deprecate standard C API..
* [`3e5ac56`](../commit/3e5ac567ba592b59a6824552f41388ce5a685f30)xrScriptEngine: Disable warnings (C4127, C4456) for luabind headers..
* [`c14be74`](../commit/c14be74741081fe7658ef5008008b17d286e2782)Set Zc:forScope+ for xrGame (#104)..
* [`9a0b01c`](../commit/9a0b01c76a084712ee290c1140bec7930317c1c6)Set Zc:forScope+ for xrD3D9-Null (#104)..
* [`566aa03`](../commit/566aa03b9f8768416f93b30261a4df08a3b5bfb7)Set Zc:forScope+ for ode (#104)..
* [`37bdbc2`](../commit/37bdbc2af4efcf635772ee79ed9d65ad676283c3)Set Zc:forScope+ for OpenAL32 (#104)..
* [`33822b2`](../commit/33822b200b86f34c9a904161b238f05d34903c18)Set Zc:forScope+ for xrDXT (#104)..
* [`8cd1471`](../commit/8cd1471fd5c2abbcc1b16d32a6ed63e3de1567c2)Set Zc:forScope+ for ETools (#104)..
* [`38bdb26`](../commit/38bdb2693b5b844d80d97cf8c738dead024e9270)Set Zc:forScope+ for xrAI (#104)..
* [`b282c63`](../commit/b282c630696cc26ddd10c9615fa1ba89f9141af4)Set Zc:forScope+ for xrCompress (#104)..
* [`5d729e7`](../commit/5d729e729c99a8e2e4ea30c2563f4c6777c32957)Set Zc:forScope+ for xrDO_Light (#104)..
* [`c9e9c30`](../commit/c9e9c3085e3c2436e76b25604bc2275d9ef00a94)Set Zc:forScope+ for xrLC (#104)..
* [`83440c9`](../commit/83440c9a1a0fd1464d0a9e7bb9fb78457e118e42)Set Zc:forScope+ for xrQSLim (#104)..
* [`bc184e7`](../commit/bc184e771355440829e509547e2c1fd36d5a58af)Set Zc:forScope+ for xrEngine (#104)..
* [`ac741fe`](../commit/ac741fe48cac2e6ff3804f69f190f029126bd1d2)Set Zc:forScope+ for xrCore (#104)..
* [`5dd6518`](../commit/5dd65184c7e28d3832ea697b4926202982eec186)Set Zc:forScope+ for xrCDB (#104)..
* [`b1e139d`](../commit/b1e139d41971247562946fb0019eb6c2011dec6b)Set Zc:forScope+ for xrParticles (#104)..
* [`d98b994`](../commit/d98b9942de62594545d702e0e5c64f8d4e7d2315)Set Zc:forScope+ for xrPhysics (#104)..
* [`156d0e3`](../commit/156d0e3e71fbc46e0701ff50ca92bbb3da295d0d)Set Zc:forScope+ for xrSound (#104)..
* [`a71695f`](../commit/a71695f210da9cbbfcc8c4cf6c2854be410ee657)Set Zc:forScope+ for xrGameSpy (#104)..
* [`cd7b4ae`](../commit/cd7b4ae3c876a07a290bc6b4ff026fd125c3fe8d)Set Zc:forScope+ for xrNetServer (#104)..
* [`048f7ab`](../commit/048f7ab9b5ca7a35d608f75ac37ecfa85a3b2bf9)Set Zc:forScope+ for xrXMLParser (#104)..
* [`b20f623`](../commit/b20f6237ac9fb2cec18f8ebb85479c8bc5c6516c)Set Zc:forScope+ for xrAICore (#104)..
* [`3da7a47`](../commit/3da7a4723418dd8a3490aeede4e10e2b65fc2aef)Refactor memory statistic collector..
* [`2ee6591`](../commit/2ee65919c82212619601cc56792a44244d4b8de6)Refactor xrDebug..
* [`b488e57`](../commit/b488e57da789850269db8b2cac9e94ee42c5b577)Rename xrDebugNew.cpp -> xrDebug.cpp..
* [`752854b`](../commit/752854b9af6285e9b1b63fd4407d41755db08d08)README.md: Non-gameplay features are fine too..
* [`cb04d83`](../commit/cb04d83c8a063a2433e4709756c2eff501f73603)Change build.txt link to point to current branch..
* [`df9ca24`](../commit/df9ca24b7e204dda8164b5b99400c6a1f4bb1261)CDataStorageBucketList: delete redundant code..
* [`26c464d`](../commit/26c464db435b3d47db4c8474727900e37b2a174d)xrScriptEngine: disable Zc:forScope- compiler option (#104)..
* [`a00b89b`](../commit/a00b89b8f81dc16512266eb035c44b87ee497c5f)Use xrCore crc32 instead of boost crc (#96)..
* [`f5fa7eb`](../commit/f5fa7eb41ab958d1dfb89c6b035ddbb464bc80d6)Replace some STATIC_CHECK occurences by static_assert..
* [`56ea0a6`](../commit/56ea0a6387f85c79b9cc09736922d76d05b94d4b)Delete redundant typedefs, rename client/sever base class aliases..
* [`c08c870`](../commit/c08c870c26c3b70539016462f5db6f5b2a4caa40)Use luabind::functor instead of object call and cast..
* [`3da98cd`](../commit/3da98cd73f721cd408182733141e467e7b9344d5)Exclude luabind and luajit from gitignore because they're submodules now..
* [`9cd4bab`](../commit/9cd4bab9d0a31b9b808834601da366c8c1d9da5c)Update luajit optimizer setup..
* [`3373816`](../commit/33738168187f27525f2185bd613e957587bfa9cf)Don't crash when trying to stop inactive script profile timer..
* [`96fc6cf`](../commit/96fc6cf71640e59e2bb0faa7ffda2308b19800d7)Delete '[16-9] get_xml_name for ...' log message..
* [`777b0ad`](../commit/777b0ad00d0caf9313e91a4c544545eb1e2a8916)Delete lua_help.script..Use command line key -dump_bindings to export script bindings to txt file.in $app_data_root$ directory..
* [`8fa8982`](../commit/8fa89822600fcec8a9e816c73e8e24a82cdfb12c)Implement script bingings dumper..
* [`6c589d2`](../commit/6c589d2c8549ba36d41c2c64379934263ed1d703)CHW: Switch to GL_LOWER_LEFT until debugging can show the need for GL_UPPER_LEFT..
* [`fde22e2`](../commit/fde22e22df92b20394e1ef75ffd9cd9707859c46)xrSASH: Implement renderer command-line parameters..
* [`e4c249b`](../commit/e4c249ba3d719c447eb6e6b3a29768e925d50615)# Conflicts:.#       src/xrEngine/x_ray.cpp.
* [`91f03a8`](../commit/91f03a8685edf4939092649b291aa2c8e34ff56b)Update luabind..
* [`2acea69`](../commit/2acea69bda1bdd91491733ce9b60c5d89d39304a)Delete lua_help console command and related script engine function..
* [`d6af040`](../commit/d6af040e923f75be6f177bedb44ad268dc2844b1)Format CGraphEngine sources..
* [`6623674`](../commit/66236746f02a2a407db356e95760ea42d5efa14b)Rearrange CGraphEngine declarations..
* [`458f84a`](../commit/458f84a8e8d0084f0b154822557200582ac7462a)Eliminate some 'unreferenced argument' warnings..
* [`76becc0`](../commit/76becc00bdf2a3694de414e254a405a8b8c35c2e)Reformat code..
* [`98cc544`](../commit/98cc544f0035cf51e7c42459b13896f54ff6d561)Tweak VertexData composition..
* [`822594a`](../commit/822594a81dba413e2623ca75eb8bfadc0d23032c)Eradicate recursive CRTPs..
* [`d78563d`](../commit/d78563dc354c03c9acd4c2c2cdc826914170152a)Inline BuilderAllocatorDataStorage..
* [`f568932`](../commit/f568932745741786d3a89d9a1c0928e9480171ea)Tweak vertex manager templates..
* [`b5904e0`](../commit/b5904e006bed8d3d7e7388dbe5db2ae06b6d104e)Wrap bucket list verification code into disabled preprocessor block..
* [`fa6ddaf`](../commit/fa6ddaf429f31b6215b26d071326524ce4bd40be)Delete old code..
* [`4eca9c6`](../commit/4eca9c62bf2b47803c7b960735ba90131a91d5e0)glbinding: Disable warning C4592..
* [`d0b5e12`](../commit/d0b5e12475ef77dd8f8f48c9b8479bf26efb0577)Disable deprecation warnings for DxErr code..
* [`44a7046`](../commit/44a7046cc713325dfbb6b4b3a520550e298c4a6d)Prevent macro redefinitions..
* [`d663c41`](../commit/d663c418ec40a0f4595aa3d05854668ee7ccba41)Cleanup editors code and update references..
* [`3ed4224`](../commit/3ed4224970a8109048626272c736824463910595)Refactor CScriptEngine::parse_script_namespace function..
* [`e948ea5`](../commit/e948ea5f350db784db41e74cf689605e1a6599ea)Replace "_G" to GlobalNamespace..
* [`2a81def`](../commit/2a81defea55c0a29db336906923a54a2e4129366)Update luabind..
* [`d6fb874`](../commit/d6fb874a849d0f2ffb087c391917cc44f2bef7e5)Generalize args: CGameFont -> IGameFont..
* [`7041019`](../commit/704101949e8e631ee56437feb3f1df10b1dc6bfa)Update luabind..
* [`3b80257`](../commit/3b8025724842b71f4f4520a6b19b48ea2fb4e683)Refactor GameObject class hierarchy..
* [`96b2baa`](../commit/96b2baac5ba68d46018751219a598b5e928071e6)Disable smaller type checks (fails assertions on well-formed code in debug configuration)..
* [`2a22a90`](../commit/2a22a904f25fd5c1cbd4892c5deb535fbb6e83c8)Suppress warnings C4251, C4275 (many false alarms)..
* [`30d1f85`](../commit/30d1f85e768aaca8b60b41f6d11bfd444c8132c4)Eliminate warning C4800..
* [`df49fa4`](../commit/df49fa40f61d3d20329a151d8d825796fd1f1849)Update luabind..
* [`b94f18c`](../commit/b94f18caf6d065a91b11570c61044dce7dc678b7)Switch to luabind-deboostified..
* [`1c421a1`](../commit/1c421a119de3ff205be56abb6f7e57e8430321d1)Delete all_editors_vs folder.Everything was there included in solution.
* [`e6798d5`](../commit/e6798d55e358e74f4bcbd48f0d5d810ef90e2af8)shaders: Edit blender scripts to use OpenGL samplers..
* [`635f365`](../commit/635f3651429421340ccea9707958902d3226f72d)xrRenderPC_GL: Switch to the GL-specific blender code path..
* [`75ce80f`](../commit/75ce80fef1b9198548aa212f122d86a9ea39e22e)shaders: Include the shared common header in common_iostructs.h..
* [`56981b2`](../commit/56981b2073bcf0fa56ca9dbbd829a30b224d4636)R_constants: Set the geometry shader constants..
* [`5e0c02d`](../commit/5e0c02d6086657fcf03be0411863cc88bbabe2ff)CResourceManager: Parse constants after compiling the shader..
* [`b321fd4`](../commit/b321fd40f62c4d36c97ea67b3728cfd47f1ee1e8)rgl: Return error when shader compilation failed..
* [`acd4c37`](../commit/acd4c373f921d6a22b8b9c94464fc0aed0b6c25f)rgl: Reset line counter in every shader include..This directive should be expanded to also identify the string index..
* [`2ed4336`](../commit/2ed4336d79124d4230dc058c966f94a05ce70a26)CHW: Bind the render target when clearing color/depth..
* [`4a9de05`](../commit/4a9de05bb1682c1bdd546693274fdd0a3fd917c8)CRenderTarget: Use the default framebuffer in case HW.pBaseRT is set..
* [`f579ec5`](../commit/f579ec5b0ae6d6b3b74a4934622ceb1b62b71835)CRender: Specify shadowmap texture format..
* [`5c54914`](../commit/5c54914d653ba929a77a30502116ab412f0305ff)CBlender_Compile: Don't support double-sided stencils..
* [`e52288d`](../commit/e52288dcc00943dece6a226e5d58f106537533ef)CResourceManager: Allow pass-through geometry shaders..
* [`c93680d`](../commit/c93680d138bbac4849b839e5891967dfaf0d95f1)CRender: Update shader path to OpenGL subfolder..
* [`0dbd45b`](../commit/0dbd45b36f3c838cfd8294b38354ae2f1480ed60)CHW: Use the current video mode to create the depth render target..
* [`b218be3`](../commit/b218be36f9e3364d1cb77d5c434f40f31de54c63)xr_ioc_cmd: Correctly select the OpenGL renderer..
* [`45697ba`](../commit/45697ba3f19f80586eef2dd9140f46b02b81802d)Update luabind..
* [`799cef6`](../commit/799cef6a7b27322c37a042bad4570851a8afaccd)xrCore/log.cpp: _vsnprintf() replaced by std::vsnprintf()..
* [`d0a7a0a`](../commit/d0a7a0a0dc6402904958977ae5310f5ca6ada23e)Delete redundant comment..
* [`4f6622b`](../commit/4f6622b2b996542c8a18a72087e7c2ea001ba8b1)Update luabind..
* [`1678632`](../commit/16786320eb0343aa16ea35c63209e1a65989fb9d)Allow nil functor call..
* [`e2ad4c2`](../commit/e2ad4c24befca113e2f1a27a17c433de5c844732)DStreams: Only delete buffers that have been allocated..
* [`1feb9f5`](../commit/1feb9f5164c2c81b46fbf8b64c7b27d60a8bea51)CRender: Stub screenshot implementation..
* [`f59ed27`](../commit/f59ed27a6204754070a5e0c7be95f2bb1074e20f)CDetail: Don't use xrStripify for OpenGL..
* [`e19d65f`](../commit/e19d65fa751d0f627e45c7e71d299ae95b03c3c1)CRenderTarget: Implement OpenGL support, including MSAA..Still needs support for MSAA render targets though..
* [`84f3b8a`](../commit/84f3b8a81a09090891270179b39a8e178f29d495)xrCore: Do not lowercase params anymore..Params can contain paths, which are case-sensitive in Linux.(and become invalid after lowercasing)..This commit can break application arguments, thus "-EdiTOr" would not.be considered as "-editor" option anymore, but it's OK, because there.is a number of case-sensitive arguments, which is processed via.GetCommandLine() with case-sensitive matching..
* [`fe7bc5f`](../commit/fe7bc5f0d6aa340556769cc116783f02765448b3)Don't unload render dlls to prevent typeids invalidation..
* [`1f34b32`](../commit/1f34b327dd119d0a09526555150e74b90d8676c3)Update luabind..
* [`9d9d8c1`](../commit/9d9d8c185caa018d50a8eec7b19e08a2334b9ec1)xrRender_console: Enable ultra and extreme quality settings for OpenGL..
* [`3e48415`](../commit/3e4841573ebbd69e0c9b3359cabc23f1daf51e91)glR_Backend_Runtime: Enable geometry shaders..
* [`31375c9`](../commit/31375c9cf858aa4fa1fb28095b90914d0344d39e)QueryHelper: Implement missing ReleaseQuery()..
* [`55f10b5`](../commit/55f10b52aa05459e8bd60e0ef303115d158d435d)dxPixEventWrapper: Provide dummy PIX_EVENT macro for OpenGL..
* [`68d49ab`](../commit/68d49ab4521653ba963cfb8778dbb93b693115b8)gl_R_render: Update implementation..
* [`cb58db3`](../commit/cb58db386bde040489ab1383e6656c016c200ca4)xrRenderPC_GL: Update render targets to R3 generation..
* [`8cbae00`](../commit/8cbae009a5c1510181bb311580979212d11282fa)xrRenderPC_GL: Update blenders to R3 generation..
* [`37182d8`](../commit/37182d8e1ea6d5607c0a506389c7b3cba0b282d6)gl_loader: Update implementation..
* [`6418f7e`](../commit/6418f7ed8b454a58e38335f83b9256f315aa5cc2)r2_types: Update implementation..
* [`1c9b7d9`](../commit/1c9b7d954c316b7c04b2ae505af245f8e982a976)rgl: Uncomment sync point members..
* [`2f5ae7c`](../commit/2f5ae7c1ad65501f2c24771b6102d855b6080a9d)Update luabind..
* [`2641b74`](../commit/2641b74443c1cf64a4fe8d343c7278b453bd0469)Blender_Recorder: Implement R3 recorder for OpenGL..
* [`6392d30`](../commit/6392d3063410e32b4855c14c4c1c20bc86f54961)Shader: Implement geometry shader support..
* [`2b12176`](../commit/2b1217679e8e505f5c3d93e6376e2834459efd42)CRender: Update r2_R_lights implementation..
* [`3f72d7f`](../commit/3f72d7fba7a5b315b59630b8536e9df0f569518b)D3DXRenderBase: Use modern clear functions..
* [`d1678e9`](../commit/d1678e98d3e939680733d0e6a77723ffb22f215b)DrawUtils: Replace GLUtils by D3DUtils..
* [`66c7d5a`](../commit/66c7d5a7859e81ef2de45980cca651817747d670)xrEngine: CApplication extracted from x_ray..
* [`9b16c89`](../commit/9b16c891087aec0142b7b0b0751b30ba54b025ff)Disable luabind super deprecation..
* [`60dc401`](../commit/60dc401b07268383964a6d0569bc10a63e4fb7f9)Wrap dynamic library loading and function lookup..
* [`28acac8`](../commit/28acac809ea6df936dd7c240fe61342d5bb1d477)xrEngine: Ported to xr functions for library loading and function lookup..
* [`eb6e32c`](../commit/eb6e32c1a9218a6bb49eb9338ccbb1ff3696f466)Missing precompiled header in Mixed configuration.
* [`12a53bd`](../commit/12a53bddfb9d46eb9dd49718e1516237628e73c7)xrGame: temporarily turn off compiler warnings to avoid MSVS crashes..
* [`a52f6c1`](../commit/a52f6c1f5c623b3d029881f12044eb4bfd42e82a)Update LuaJIT library path..
* [`66b732d`](../commit/66b732d7773c1e946c74ab83aac6da0838b7ca1a)Common.props: set OutDir=xrLibDir for static library configuration types..
* [`78a3414`](../commit/78a34146835bda28dd07bced008f0940c64432a6)Update luabind..
* [`865dd70`](../commit/865dd70299499c7b6e5edc5e306ab929edd65cb1)Common.props: set default debug info format = /Zi..
* [`6fc370d`](../commit/6fc370db8d6a9e168dccd7fa8bf32a6ef461d534)xrRenderGL: Update various OpenGL implementations..
* [`2cc69fc`](../commit/2cc69fc580d37264c22e4edffeafad510c68d4a1)Update build instructions..
* [`52d50f3`](../commit/52d50f31698b35e6c690ef4fac7fad3c27cfcd61)Define xrPlatform msbuild macro, update build script..
* [`e809f75`](../commit/e809f750153f5403192039f5ea6c4ea7ed926a00)rgl: Reimplement CRender based on R3 renderer..
* [`67d7044`](../commit/67d7044b4e81bbce1dc61143e1218e1d36877892)Unify project settings..
* [`cde0c50`](../commit/cde0c50b29aa4aec9ea9eb2c320b3197bca9640e)Delete redundant 'Mixed platforms' solution configuration..
* [`7de36a3`](../commit/7de36a355e4cd9ea5c00d0ebd4840ead8c03b97f)Update BugTrap header path..
* [`769a401`](../commit/769a401ef15c557aafbc21460be07b4bfd16bb24)xrRender: Implement OpenGL support in various headers..
* [`6ae51b1`](../commit/6ae51b1c2d8ffd74d3c8db207f488b48e1d8a625)Conflicts:.src/Externals/luabind/library_linkage.cpp.src/Externals/luabind/luabind.beta7-devel.rc4.vcxproj.src/Externals/luabind/luabind.beta7-devel.rc4.vcxproj.filters.src/Externals/luabind/luabind/INSTALL.src/Externals/luabind/luabind/Jamfile.src/Externals/luabind/luabind/LICENSE.src/Externals/luabind/luabind/config.src/Externals/luabind/luabind/doc/CVS/Entries.src/Externals/luabind/luabind/doc/CVS/Repository.src/Externals/luabind/luabind/doc/CVS/Root.src/Externals/luabind/luabind/doc/CVS/Tag.src/Externals/luabind/luabind/doc/adopt.rst.src/Externals/luabind/luabind/doc/copy.rst.src/Externals/luabind/luabind/doc/dependency.rst.src/Externals/luabind/luabind/doc/discard_result.rst.src/Externals/luabind/luabind/doc/docs.html.src/Externals/luabind/luabind/doc/docs.rst.src/Externals/luabind/luabind/doc/index.html.src/Externals/luabind/luabind/doc/luabind-logo-label.ps.src/Externals/luabind/luabind/doc/luabind.png.src/Externals/luabind/luabind/doc/out_value.rst.src/Externals/luabind/luabind/doc/pure_out_value.rst.src/Externals/luabind/luabind/doc/raw.rst.src/Externals/luabind/luabind/doc/return_reference_to.rst.src/Externals/luabind/luabind/doc/return_stl_iterator.rst.src/Externals/luabind/luabind/doc/style.css.src/Externals/luabind/luabind/doc/yield.rst.src/Externals/luabind/luabind/examples/any_converter/Jamfile.src/Externals/luabind/luabind/examples/any_converter/any_converter.cpp.src/Externals/luabind/luabind/examples/any_converter/makefile.src/Externals/luabind/luabind/examples/cln/README.src/Externals/luabind/luabind/examples/cln/cln_test.cpp.src/Externals/luabind/luabind/examples/cln/cln_test.lua.src/Externals/luabind/luabind/examples/cln/makefile.src/Externals/luabind/luabind/examples/filesystem/Jamfile.src/Externals/luabind/luabind/examples/filesystem/directory_iterator.hpp.src/Externals/luabind/luabind/examples/filesystem/filesystem.cpp.src/Externals/luabind/luabind/examples/filesystem/inspect.lua.src/Externals/luabind/luabind/examples/filesystem/makefile.src/Externals/luabind/luabind/examples/glut/glut_bind.cpp.src/Externals/luabind/luabind/examples/glut/glut_bindings.lua.src/Externals/luabind/luabind/examples/glut/makefile.src/Externals/luabind/luabind/examples/intrusive_ptr/Jamfile.src/Externals/luabind/luabind/examples/intrusive_ptr/intrusive_ptr.cpp.src/Externals/luabind/luabind/examples/intrusive_ptr/makefile.src/Externals/luabind/luabind/examples/makefile.src/Externals/luabind/luabind/examples/regexp/Jamfile.src/Externals/luabind/luabind/examples/regexp/makefile.src/Externals/luabind/luabind/examples/regexp/regex.lua.src/Externals/luabind/luabind/examples/regexp/regex_wrap.cpp.src/Externals/luabind/luabind/makefile.src/Externals/luabind/luabind/src/Jamfile.src/Externals/luabind/luabind/src/class.cpp.src/Externals/luabind/luabind/src/class_info.cpp.src/Externals/luabind/luabind/src/class_registry.cpp.src/Externals/luabind/luabind/src/class_rep.cpp.src/Externals/luabind/luabind/src/create_class.cpp.src/Externals/luabind/luabind/src/error.cpp.src/Externals/luabind/luabind/src/find_best_match.cpp.src/Externals/luabind/luabind/src/function.cpp.src/Externals/luabind/luabind/src/implicit_cast.cpp.src/Externals/luabind/luabind/src/link_compatibility.cpp.src/Externals/luabind/luabind/src/makefile.src/Externals/luabind/luabind/src/object.cpp.src/Externals/luabind/luabind/src/object_rep.cpp.src/Externals/luabind/luabind/src/open.cpp.src/Externals/luabind/luabind/src/pcall.cpp.src/Externals/luabind/luabind/src/ref.cpp.src/Externals/luabind/luabind/src/scope.cpp.src/Externals/luabind/luabind/src/stack_content_by_name.cpp.src/Externals/luabind/luabind/src/weak_ref.cpp.src/Externals/luabind/luabind/src/wrapper_base.cpp.src/Externals/luabind/luabind_memory.cpp.src/Externals/luabind/pch.cpp.src/Externals/luabind/pch.h.src/Externals/luajit/COPYRIGHT.src/Externals/luajit/Makefile.src/Externals/luajit/README.src/Externals/luajit/doc/amazon.gif.src/Externals/luajit/doc/contents.html.src/Externals/luajit/doc/cover.png.src/Externals/luajit/doc/logo.gif.src/Externals/luajit/doc/lua.1.src/Externals/luajit/doc/lua.css.src/Externals/luajit/doc/lua.html.src/Externals/luajit/doc/luac.1.src/Externals/luajit/doc/luac.html.src/Externals/luajit/doc/manual.css.src/Externals/luajit/doc/manual.html.src/Externals/luajit/doc/readme.html.src/Externals/luajit/dynasm/dasm_proto.h.src/Externals/luajit/dynasm/dasm_x86.h.src/Externals/luajit/dynasm/dasm_x86.lua.src/Externals/luajit/dynasm/dynasm.lua.src/Externals/luajit/etc/README.src/Externals/luajit/etc/lua.hpp.src/Externals/luajit/etc/luajit.ico.src/Externals/luajit/etc/luajit.pc.src/Externals/luajit/etc/luavs.bat.src/Externals/luajit/etc/strict.lua.src/Externals/luajit/jit/dis_x86.lua.src/Externals/luajit/jit/dump.lua.src/Externals/luajit/jit/dumphints.lua.src/Externals/luajit/jit/opt.lua.src/Externals/luajit/jit/opt_inline.lua.src/Externals/luajit/jit/trace.lua.src/Externals/luajit/jitdoc/bluequad-print.css.src/Externals/luajit/jitdoc/bluequad.css.src/Externals/luajit/jitdoc/coco.html.src/Externals/luajit/jitdoc/coco_api.html.src/Externals/luajit/jitdoc/coco_changes.html.src/Externals/luajit/jitdoc/coco_portability.html.src/Externals/luajit/jitdoc/contact.html.src/Externals/luajit/jitdoc/dynasm.html.src/Externals/luajit/jitdoc/dynasm_examples.html.src/Externals/luajit/jitdoc/dynasm_features.html.src/Externals/luajit/jitdoc/img/backbar.png.src/Externals/luajit/jitdoc/img/bluebar.png.src/Externals/luajit/jitdoc/img/contact.png.src/Externals/luajit/jitdoc/img/magentabar.png.src/Externals/luajit/jitdoc/img/spacer.png.src/Externals/luajit/jitdoc/index.html.src/Externals/luajit/jitdoc/luajit.html.src/Externals/luajit/jitdoc/luajit_api.html.src/Externals/luajit/jitdoc/luajit_changes.html.src/Externals/luajit/jitdoc/luajit_debug.html.src/Externals/luajit/jitdoc/luajit_features.html.src/Externals/luajit/jitdoc/luajit_install.html.src/Externals/luajit/jitdoc/luajit_intro.html.src/Externals/luajit/jitdoc/luajit_performance.html.src/Externals/luajit/jitdoc/luajit_run.html.src/Externals/luajit/lua.JIT.1.1.4.icproj.src/Externals/luajit/lua.JIT.1.1.4.vcxproj.src/Externals/luajit/lua.JIT.1.1.4.vcxproj.filters.src/Externals/luajit/src/Makefile.src/Externals/luajit/src/lapi.c.src/Externals/luajit/src/lapi.h.src/Externals/luajit/src/lauxlib.c.src/Externals/luajit/src/lbaselib.c.src/Externals/luajit/src/lcoco.c.src/Externals/luajit/src/lcoco.h.src/Externals/luajit/src/lcode.c.src/Externals/luajit/src/lcode.h.src/Externals/luajit/src/ldblib.c.src/Externals/luajit/src/ldebug.c.src/Externals/luajit/src/ldebug.h.src/Externals/luajit/src/ldo.c.src/Externals/luajit/src/ldo.h.src/Externals/luajit/src/ldump.c.src/Externals/luajit/src/lfunc.c.src/Externals/luajit/src/lfunc.h.src/Externals/luajit/src/lgc.c.src/Externals/luajit/src/lgc.h.src/Externals/luajit/src/linit.c.src/Externals/luajit/src/liolib.c.src/Externals/luajit/src/ljit.h.src/Externals/luajit/src/ljit_backend.c.src/Externals/luajit/src/ljit_core.c.src/Externals/luajit/src/ljit_dasm.c.src/Externals/luajit/src/ljit_dasm.h.src/Externals/luajit/src/ljit_hints.h.src/Externals/luajit/src/ljit_mem.c.src/Externals/luajit/src/ljit_x86.dasc.src/Externals/luajit/src/ljit_x86.dash.src/Externals/luajit/src/ljit_x86.h.src/Externals/luajit/src/ljit_x86_inline.dash.src/Externals/luajit/src/ljitlib.c.src/Externals/luajit/src/llex.c.src/Externals/luajit/src/llex.h.src/Externals/luajit/src/llimits.h.src/Externals/luajit/src/lmathlib.c.src/Externals/luajit/src/lmem.c.src/Externals/luajit/src/lmem.h.src/Externals/luajit/src/loadlib.c.src/Externals/luajit/src/lobject.c.src/Externals/luajit/src/lobject.h.src/Externals/luajit/src/lopcodes.c.src/Externals/luajit/src/lopcodes.h.src/Externals/luajit/src/loslib.c.src/Externals/luajit/src/lparser.c.src/Externals/luajit/src/lparser.h.src/Externals/luajit/src/lstate.c.src/Externals/luajit/src/lstate.h.src/Externals/luajit/src/lstring.c.src/Externals/luajit/src/lstring.h.src/Externals/luajit/src/lstrlib.c.src/Externals/luajit/src/ltable.c.src/Externals/luajit/src/ltable.h.src/Externals/luajit/src/ltablib.c.src/Externals/luajit/src/ltm.c.src/Externals/luajit/src/ltm.h.src/Externals/luajit/src/lua.c.src/Externals/luajit/src/luac.c.src/Externals/luajit/src/luajit.h.src/Externals/luajit/src/lundump.c.src/Externals/luajit/src/lundump.h.src/Externals/luajit/src/lvm.c.src/Externals/luajit/src/lvm.h.src/Externals/luajit/src/lzio.c.src/Externals/luajit/src/lzio.h.src/Externals/luajit/src/print.c.src/Layers/xrRenderPC_R1/xrRender_R1.vcxproj.src/Layers/xrRenderPC_R2/xrRender_R2.vcxproj.src/Layers/xrRenderPC_R3/xrRender_R3.vcxproj.src/Layers/xrRenderPC_R4/xrRender_R4.vcxproj.src/xrEngine/xrEngine.vcxproj.src/xrGame/xrGame.vcxproj.src/xrScriptEngine/xrScriptEngine.vcxproj.
* [`e281e85`](../commit/e281e8507d8b9a5450f11e0677f8190431c327ce)Delete outdated headers..
* [`7fa0353`](../commit/7fa0353cb1d5218d050853f849990af6b41fb32d)Luabind 0.9 adaptation..
* [`64b4fef`](../commit/64b4fefcb5e8147567890509d3e4cbc54e238681)Replace min/max -> std::min/max..
* [`b1b5611`](../commit/b1b561176f3536e548105929607ee9259c4b3693)(WIP) Delete old luajit+luabind..
* [`bf18a31`](../commit/bf18a311d4f8c54bdd0a1dba0dc51dd84da33006)Externals: Downgrade glBinding to stable v1.1.0..
* [`3988037`](../commit/3988037ec66d57626566f8cf50ace2c5024f2c3b)xrRenderPC_GL: Update project file..
* [`e4e7c13`](../commit/e4e7c132162e513c2ad31a9f82874a64819ce506)rgl: Update header includes..
* [`681f4eb`](../commit/681f4ebe1af32ff197e5cb8c2a26c050f3a04dfa)xrRenderPC_GL: Use DX interface implementations..Reduces code duplication..
* [`161f67a`](../commit/161f67aaeb24d8770350d61532142cc5d79fa8f7)xrRenderGL: Implement glHW to replace glRenderDeviceRender..
* [`dd659f9`](../commit/dd659f960cb164aceb6bef4ea3a2eb464f258bea)Delete old boost headers..
* [`2ea745c`](../commit/2ea745cadc67fca49cb0728df1d323d860c1dee0)xrRenderPC_GL: Update project file..
* [`dc6def9`](../commit/dc6def9748eeb845e0a8345f7914c68692d50ae9)Update solution file for new external library locations..
* [`865645c`](../commit/865645cf8c19341c8812d2ca4091347d0a2c0ff4)Make the gitignore more specific for Externals..
* [`4397f41`](../commit/4397f4188f82d664fde4c11cda8a1a67cd6fc255)Update build documentation..
* [`be5f863`](../commit/be5f8630f4863afd74c333d7e1ed79ad1f0b3e41)Rename '3rd party' to 'Externals'..
* [`ea441eb`](../commit/ea441eb902f18307bcd26bbe4451f60c25e31f70)xrEngine/xrLoadSurface: Surface_Detect() reimplemented via stdio..
* [`8ce16d1`](../commit/8ce16d152a005a04fb5c0e24975c7d73082dab73)xrCore/Crypto/xr_dsa_signer: Ported to stdlib..
* [`fbac18e`](../commit/fbac18ec0cb9f6176d311b42cf204dc492c38745)Delete redundant malloc.h inclusion..
* [`82e3f09`](../commit/82e3f094620a83449b5f090c9ae32f31d67ae933)Lock: reset lock flag after mutex unlock..
* [`63d9d93`](../commit/63d9d93dad43675b87045f0efc0ffa67a6c592b7)Render resource manager: delete redundant code..
* [`7e2fb52`](../commit/7e2fb52ca0a5645d09b6b9c3e7eff31465848f91)Disable script engine export logging..
* [`e6a304f`](../commit/e6a304ffce8df02435f752a78270d0f29732e95e)Replace misused xr_sprintf -> vsnprintf..
* [`4898eba`](../commit/4898eba72083eda9659b01bb62864b4c118fbff5)Render and game use separate script engines..
* [`83631d8`](../commit/83631d82e82a21dcb90798be2faac0173eb9d3bb)Revert a941aee (bad rename)..
* [`a941aee`](../commit/a941aee740a0b50674d70249ed6860fab85326fd)Rename CScriptBinderObject->ScriptObjectBinder, CScriptBinderObjectWrapper->ScriptObjectBinderWrapper..
* [`f134dc9`](../commit/f134dc999713fed3c177b661c7520b200f4b4d85)Delete empty function..
* [`5a15544`](../commit/5a15544a7836a0c16ee44a2a6588b2f16177d570)Update coding conventions..
* [`ddfa7fc`](../commit/ddfa7fc6b212bbb73f527ebf67051279e7b8b9a7)Delete redundant header file base_client_classes.h..
* [`5d3320e`](../commit/5d3320e0fdb71d45d69def21df7b2f5ecabac1d6)Revert 8214988 (xrEngine/pure_relcase.h: static_cast -> reinterpret_cast)..
* [`88aa811`](../commit/88aa811233583f89ccb6acca542ee2397d80d348)CGameFont: replace misused xr_sprintf to vsnprintf..
* [`6027cb1`](../commit/6027cb1906082a3d3bca7fe018643c73c31455ca)Delete no_single.h and NO_SINGLE macro..
* [`77ba564`](../commit/77ba5646f54bbeb8ea256cc2baf25b9c2102b687)Delete xrEngine/dedicated_server_only.h..
* [`ab829e1`](../commit/ab829e12e645a4e0c2a5e72d6e07a6cdcb9b0174)Delete parental control check..
* [`8214988`](../commit/8214988d47f2218c51a16184a5b35d7c8559ff01)xrEngine/pure_relcase.h: static_cast -> reinterpret_cast..The obj of cast inherits privately. Force reinterpretation for now..
* [`3595697`](../commit/3595697ef5e003e8086119f5b748b44e2fd8a8ea)xrEngine/LightAnimLibrary: Abstract declspec behind XR_EXPORT..
* [`8efd655`](../commit/8efd6550d1c158ffe50ab5a31da49319dfbeb2ab)xrEngine/GameFont: vsprintf() -> xr_sprintf()..
* [`f11fd37`](../commit/f11fd37326c581f06eaea7a3277a21bbb0986e29)xrEngine/IGame_Persistent.h: strlwr -> xr_strlwr..
* [`a8f5a35`](../commit/a8f5a3588fe1a31b1bda331dfada6df64ba9c1ac)xrCore/Threading/Lock.hpp: The lock allows recursion now..
* [`f6b56db`](../commit/f6b56db01c1e2c4bb8fccd3f59a8c27205638b4e)Update conventions..
* [`eaad5fb`](../commit/eaad5fb2c8f6311d8a2f6bd94b094744e6a7ec21)Convert ICollidable into interface, introduce CollidableBase class..
* [`ac3b38d`](../commit/ac3b38d4bc7a327af50b4b13ec6965a7cd6b1465)xrCDB: rename CObjectSpace::Lock -> CObjectSpace::lock..
* [`a9477d6`](../commit/a9477d6eca7ff541982223e363a0145a752eec29)xrGame: cameralook.{cpp,h} renamed to CameraLook.{cpp,h}.This is how the class referenced in includes..
* [`a962994`](../commit/a962994f3a7e8bd6ec89efc33db44480ac007e55)xrGame/DamageSource.h: delete deprecated header..
* [`1709867`](../commit/17098678814e26e4152cd00dd96b7e67f9093225)xrGame/damage_manager_inline.h: delete empty header..
* [`1c13715`](../commit/1c13715dc624df228189b9f38eab572bb084ff8e)xrCore/Threading/Lock: Made inline and reimplemented via std::mutex..
* [`86c8675`](../commit/86c8675220fc0a9fa4069ff0ef1837b6f2d77036)xrGame: D3DCOLOR_RGBA() replaced by color_rgba()..
* [`79c9582`](../commit/79c9582ea822b50e33fa525444f41a0fb07cebea)Most of D3DCOLOR_ARGB() calls replaced by color_argb()..Author: Jules Blok <jules.blok@gmail.com>.Author: Alexandr Akulich <akulichalexander@gmail.com>.Based on commit 46c36e6 from Armada651/xray repository..
* [`9531878`](../commit/95318780c4d25ed786d0c1fb27c5aa1ac1b28a77)Massive D3DCOLOR_XRGB() -> color_xrgb() change..Author: Jules Blok <jules.blok@gmail.com>.Author: Alexandr Akulich <akulichalexander@gmail.com>.Based on commit 46c36e6 from Armada651/xray repository..
* [`be47ce0`](../commit/be47ce0876fb800f2219b0f5ae85cfbaa95a7e61)Project: PROFILE_CRITICAL_SECTIONS -> CONFIG_PROFILE_LOCKS..
* [`91bfa91`](../commit/91bfa910b308292002b17355b3baa79247536edc)Rename light::export -> light::Export..
* [`3942eea`](../commit/3942eeae36f3ab83eb30be5e8d076b207b77ee53)Hide MultipackerSender/MultipacketReceiver methods..
* [`2e9ece1`](../commit/2e9ece17f6836fba98e629811f557b0d25ad7aa7)Ignore compiler warning C4250..
* [`f4d3160`](../commit/f4d3160d46e145271450764af065d3b4ed9105c1)Introduce new server and game state interfaces..
* [`de23f87`](../commit/de23f8731c602afb348e04b9b9527fda0af0b719)Rename NET_Event::export -> NET_Event::Export (export is a reserved keyword)..
* [`2759d26`](../commit/2759d26afc0d2d41035efa364ca1a476ac7a4351)Rename ISE_AbstractLEOwner -> IServerEntityLEOwner..
* [`c34b27f`](../commit/c34b27f434fbb1ed2c6240f22f1214dc900c51a5)Rename ISE_Shape -> IServerEntityShape..
* [`eb9ac7a`](../commit/eb9ac7ac3d95bf67eb79c6ce7ef472b0047dd4ab)Rename ISE_Abstract -> IServerEntity..
* [`7a5a194`](../commit/7a5a194c086477b1a4499adb0299efdaa905a794)xrCore/crypto: CRYPTO_API -> XRCORE_API..
* [`f0f58d1`](../commit/f0f58d16367b27b520acd641546bfb79a587807c)src/xrCore: stream_reader.h -> Stream_Reader.h.
* [`60d256e`](../commit/60d256e4d562292d267a386296514cfe468cef42)rename xrCore/crypto -> xrCore/Crypto.
* [`7dce40d`](../commit/7dce40d25a2cfb55ce7a4ac01d0675e7d111fe93)Close sleep dialog with ESC key.
* [`94002ef`](../commit/94002ef87c5d4168c79017c616cac00b84e8524e)Convert ISE_Abstract to interface class..
* [`33bfd25`](../commit/33bfd2510439afeb72d10bb001067c02098982f9)Turn structs into classes..
* [`29889aa`](../commit/29889aab5a8ef952b0678f3ed6490ed69e5cdd3e)Rename xrCore/crypto -> xrCore/Crypto..
* [`36b3107`](../commit/36b31073ae06bc37a70fb6f5bc4c7068c857b8b7)Delete '3rd party/crypto'..
* [`5a9cf98`](../commit/5a9cf98d6083273b875fb2d26053ca6646226fbd)Delete unreferenced code..
* [`293de86`](../commit/293de86ea421750cddf525a3fa40cf6eda71620e)Substitute SERVER_ENTITY_DECLARE_XXX macros..
* [`738eb50`](../commit/738eb50a8fc98e8533efe8c6ea69562caeed85b0)Delete duplicated code..
* [`4f5f564`](../commit/4f5f564c3384cb00cf28970e5c4c34cdeb178720)Update dependency package download link..
* [`ac02cd1`](../commit/ac02cd181b616dd2608c1474952eb8446387ab1c)xrCore/Xr_ini: Now uses EFS_Utils abstraction..
* [`8880327`](../commit/8880327b0bf09408cf1dd6427aa99e2b11454c5a)xrCore/FileSystem: Mark static methods as static..
* [`f4ae18e`](../commit/f4ae18ec82c0e31fc956df9cebb1006d07f7b1e3)xrCore/vector4: platform header used to abstract from compiler..
* [`c46883f`](../commit/c46883f7d15f1dbd269ddabf605abebba9db337b)xrCore/Xr_ini: strncpy_s() -> xr_strcpy()..
* [`f8d73f8`](../commit/f8d73f86dc061021635ab1c61831c36a998031c5)xrCore/_std_extensions: Introduced xr_strupr()..
* [`c15ff65`](../commit/c15ff65861eb7a6847527010c4a086201e469ee1)xrCore/Math/PLC_SSE: __forceinline -> ICF..
* [`4079519`](../commit/407951967cf68c7204b24ce1010a1375796073c5)xrCore/FileSystem: strlwr() -> xr_strlwr()..
* [`f518d9e`](../commit/f518d9e0dc4a285e546d9a19b42a792a7452bd46)xrCore/Animation: _strlwr() -> xr_strlwr()..
* [`1a0d2ff`](../commit/1a0d2ff5e69a74e92b32e38aedcb8b45f6fff56f)xrCore/Media/Image: Reimplemented via stdio..
* [`57468c4`](../commit/57468c431db86a39e434387d3c8b13516560f668)xrCore/Xr_ini: strlwr() -> xr_strlwr()..
* [`e8f6029`](../commit/e8f602927877bce93a153039c7e63decc519309f)xrCore/xrstring: _vsnprintf -> xr_sprintf..
* [`13d7972`](../commit/13d7972ba6cdc52554f9460177131f96323a1051)xrCore/vector3d: Used platform header, rather than own definitions..
* [`b94e8b9`](../commit/b94e8b97f4c4b76436c5add3c086232fef154d27)xrCore: errno_t -> int..
* [`3aa8aca`](../commit/3aa8acaee8975c68f3a368c191a2678988fe2c3d)xrCore/Platform: Simplified inline control..
* [`5066e3e`](../commit/5066e3e0d27a83dd7f17c11a32f88cc78d1bcbc9)Project (mostly) abstracted from dllimport/dllexport declarations..xrCore/Platform: Introduced XR_IMPORT/EXPORT macros..
* [`9c99195`](../commit/9c99195c09f0f63e74fc910b80a35dc003924344)src/common -> to src/Common..
* [`d957c79`](../commit/d957c79464c32c54ec6cb00f2c8f5c799a8f4cd7)xrCore: xrCore_platform.h -> Platform.h..
* [`e175d97`](../commit/e175d978dcda64542844885c9f689b4255811d91)xrCore: xrMEMORY_POOL.h -> xrMemory_POOL.h.
* [`2832c1d`](../commit/2832c1d3c668690102dbc86eb0a8bbe738373334)Update build instructions..
* [`0a1afc7`](../commit/0a1afc73446dfe6f48fc71762e4caba41338623f)xrCore/xr_ini.h: Comments translated to English..
* [`d9e6913`](../commit/d9e69137fb621bf5a14a22539605a7614fc5b9f1)Delete unused code..
* [`bff0dc5`](../commit/bff0dc54aa234e3c373ab35c4d86e2098e1f2c1a)Updated task_list.txt with more tasks.
* [`9d51bc3`](../commit/9d51bc30494a07151b2ed3417f87512e9b4d339d)Delete obsolete initializers..
* [`7c55eda`](../commit/7c55eda236f2f61bb4eee207b5499fed18be7e0a)Upated task list for myself in task_list.txt.
* [`3524fdf`](../commit/3524fdf0681d01548d1e11d6471a7d9256bfaa9d)Updated task list for Swartz27 in task_list.txt.
* [`6303f14`](../commit/6303f14af8b793fa289d881f3642f9262597eed0)Updated task list for Swartz27 in task_list.txt.
* [`fbf062a`](../commit/fbf062aa5c7e4a887da6a35c9daabec3b039540d)Update tasks..
* [`8500fbc`](../commit/8500fbcd63c17bdc9a73ed28a110deeac073cf28)Assigned tasks for Swartz27 in task_list.txt.
* [`dbb05c0`](../commit/dbb05c087d9b2a37725d91ac23bb02d5363ccf4c)Use final specifier instead of make_final, update type_traits..
* [`000895d`](../commit/000895dfb831ce640a0962d0ca885c2839a25abe)Tweak xrGame project filters..
* [`fa5d14c`](../commit/fa5d14c2ca3be83ec500534d819fb30e6270543a)Delete atimgpu library..
* [`b0de5a6`](../commit/b0de5a68bf621d40d771a6d77b0cb9b3f1b8492d)Allow .s files in gamedata/shaders..
* [`d36f902`](../commit/d36f902a02b5c6008a4af299cc192dfe21026613)Update mp verifier initialization procedures..
* [`a4a74e1`](../commit/a4a74e185cf4ce3dbb4a8537dd22abd14f61238c)Delete xrCoreStatic..
* [`5d63a89`](../commit/5d63a89d91e443b0f3ee8c556d68676395621e35)Clean GameMtlLib sources..
* [`5c8df69`](../commit/5c8df692776fcc9e6c3b6fe89094a75920684b4c)Update tasks..
* [`65393cb`](../commit/65393cb71e8483b8733d52b29b75e5dff4f30a35)Tweak performance stats formatting..
* [`9827707`](../commit/982770719ea21d9c21aec4cb0d55a5d0bd7dc385)Tweak stats font..
* [`0cadab9`](../commit/0cadab9f264857b74bdd8598db22ece5de7e761f)Delete unused code..
* [`260833c`](../commit/260833cdd87c940658b9a2e2fb6f12690364aa1a)Delete duplicated code..
* [`b6d698a`](../commit/b6d698afe4b67dd99ce2fdc7bde9f808f56a042c)Delete redundant stats output..
* [`690bc7d`](../commit/690bc7d86dda61c78578f7f866dc12dc87c64b69)Tweak particle statistics formatting..
* [`a62e83a`](../commit/a62e83a26887d48be3bb4914838ee97754f37ee0)Adjust performance alert formatting..
* [`a1461ce`](../commit/a1461ce73af0006413258c7affed0a94398f0820)Refactor and update sync primitives..
* [`f0109a3`](../commit/f0109a39b1a51a2e9ee49d7f25fbce4dd35370e5)Prevent recursive failure in xrDebug::backend..
* [`0695376`](../commit/069537648f95a26e68ad449372a1b604a43e375a)Delete unused sources..
* [`a6e432f`](../commit/a6e432fa483ef52d28f7a91a1f22cfd4b3500445)Delete unused cpp file..
* [`d5bc9ce`](../commit/d5bc9ceaf12cb16af431bf5c0de13d4ec60478b5)Include missing header..
* [`1256d62`](../commit/1256d629b87576adfe0039d370c199894384cad5)Hide LZO implementation details..
* [`fd2f57b`](../commit/fd2f57bc2a82cb2922643b09ce3c628677f3dba3)Delete unused/duplicated sources..
* [`024883f`](../commit/024883f403858068c27d733fd80691d1dc6b5d90)Delete duplicated header..
* [`f4127ad`](../commit/f4127ad2c17af72a62bd944fe76c474e549dc6d9)Delete duplicate header..
* [`f853be2`](../commit/f853be2bac458bdc90f7398f35b491ffb84d98e8)Delete LWO duplicated sources..
* [`cfb118a`](../commit/cfb118a1222fc988b2337a8e71db4929cff67421)Delete DetailFormat.h duplicates, update refs..
* [`17425d2`](../commit/17425d2a4bdaf757e8f7a16abe57c580f70e3e2d)Delete duplicated xrCDB sources..
* [`d545781`](../commit/d5457819bf17e7b4618af6142ad8c5f51c7cfe9a)Delete unused/duplicated sources..
* [`789f9d6`](../commit/789f9d66515406ced64007cf2541ecca47a41ed2)Delete duplicated sources..
* [`758d22b`](../commit/758d22b97c1d3d94a44dbdf605b8c7e0e00bc65c)Clean includes..
* [`9511121`](../commit/951112140f904cc7b8f663c4fcb1bb052fded731)Clean includes..
* [`28cd255`](../commit/28cd2555aff743814d086bfbe37c8c1489d5b7f8)Clean includes, delete unused sources..
* [`def053c`](../commit/def053c4c5142178d75b9e33093f6e5dfc7ba0c8)Delete unused and deprecated sources..
* [`3f13f79`](../commit/3f13f79a89f47043c254ebe1a2b4b4b9e73dcb26)Delete precompiled resources..
* [`e699503`](../commit/e69950317602bf293e337334baa8c9c686d7574f)xrIDirect3DDevice9::GetSoftwareVertexProcessing was returning a HRESULT instead of a BOOL.
* [`fdc90c6`](../commit/fdc90c6105673e7d085231e2d40e5f7515f978bb)pCaps->VertexTextureFilterCaps was assigned to itself.
* [`025816a`](../commit/025816ad96076ca5bcf37151db60996537ec9c72)fputs does the same job as fprintf except that the last one is designed for formatted strings.
* [`efeef87`](../commit/efeef8738563021a506f1061f02196896dbb7297)Hide Alpha-channel slider when AlphaEnabled is false..
* [`50f3f8e`](../commit/50f3f8e73b7982ad2b501cebc9b4637987a1bace)Implement loading, displaying, 'copy from' and saving..
* [`9b78189`](../commit/9b78189a76b440ffe1ff3267a3cd0a68a150fd7d)Use stack semantics for marshal_context..
* [`f60f1a0`](../commit/f60f1a0f12e6b95d98c6c7d789f5333dc1351f61)Use proper allocator..
* [`e039675`](../commit/e03967573fe5c18e6169169934a7e7d2f1151b8a)Tweak includes..
* [`539eb58`](../commit/539eb58b72ee03fd1cf3db7c60347ea197e88cc0)Change runtime library to MTD (for xrLC_Light)..
* [`b212bdb`](../commit/b212bdbf4fca5c10b7ed7e8dea132deb1146b41e)Change runtime library to MTD (for NVTT and xrDXT)..
* [`6a0df1b`](../commit/6a0df1b96a6e7e070d439a23311d176ffc8aff82)Change runtime library to MTD..
* [`45c337d`](../commit/45c337df54e947cf136ec433a2c3ae3a5709bb8a)Make Core class abstract sealed..
* [`d8d0c78`](../commit/d8d0c789426a9b5467bd7b16a3fa371235257922)Rename /wrappers/ -> /core/..
* [`058bbd3`](../commit/058bbd3060833e751727db778a121a9c16467edb)Override OnLoad instead of subsribing to Load event in ColorPicker control..
* [`ca40ee4`](../commit/ca40ee4ba10e3825c9aa8a81337fb33979ccb2e4)Use NumericSlider instead of IntegerSlider in ColorPicker control..
* [`51e640a`](../commit/51e640a5c89f03de1077f381e4f0912b7401586e)Update ColorPicker layout..
* [`e13fb6f`](../commit/e13fb6fc47be37d7d845be2f17af48f97079a44f)Tweak IntegerSlider layout..
* [`a294fcd`](../commit/a294fcdac6b4a7b96cec490299b95f57cde4ceb1)Use IntegerSlider in ColorPicker..
* [`4dc8290`](../commit/4dc8290f1d2ae317a17712796a3ac5b1a23a34bb)Tweak ColorPicker background color..
* [`c4a7c11`](../commit/c4a7c111eb77979b769fb69b1e8c7b07d7cc4277)Update tasks..
* [`8277a19`](../commit/8277a19a8b510afe2b3e707ced84f50d624188c9)Rename editor -> editors/xrWeatherEditor..
* [`d4128a2`](../commit/d4128a2055d64feed2d90fc08e85dc3b9c44b9de)Delete editor_controls and use xrSdkControls instead..
* [`c3d3707`](../commit/c3d3707cec366704a90803a093d10fdb5df6abdc)Delete ElPack demos, BPLs and uninstall tool..
* [`7e59c1a`](../commit/7e59c1ab345ded7816f3402fec65dc6d1dd3879d)Update tasks..
* [`135a531`](../commit/135a531159b00eb89401071b2dee83f335d668fd)Revert "Clip cursor in windowed mode with enabled input capture.".Found side effect related to float rounding, need to provide better solution.or leave it as is..This reverts commit 9cb35b48548603b779f8b51074081c2f076599ed..
* [`b0d13ca`](../commit/b0d13ca228c9855ac633f45e279f28b06c9623db)Format xrCore sources..
* [`4aa9cd1`](../commit/4aa9cd1d3a7a1fac665222845080b2349109d033)Format xrEngine sources..
* [`7f03b30`](../commit/7f03b3040b8130579cd8e9546ed73165c1f02760)Update tasks..
* [`29d37ea`](../commit/29d37ea0d6973406c15612667c415dc8cbf39887)Don't log invalid paths in CLocatorAPI::Recurse..
* [`a175012`](../commit/a175012462bb66fae471ffbf9cd62703e2017495)Don't scan directory if it contains .xrignore file..
* [`9097307`](../commit/9097307fed4c78066c3ce62a7ffe4e2060383682)Optimize directory traversal & cleanup..
* [`3aa65f4`](../commit/3aa65f4d8f3b9b5ae5aa50ece56172902ce0e05c)Update tasks..
* [`9cb35b4`](../commit/9cb35b48548603b779f8b51074081c2f076599ed)Clip cursor in windowed mode with enabled input capture..
* [`91ae69c`](../commit/91ae69c04fbe01af1ba9794284ae19a12141a783)Update tasks..
* [`3964dce`](../commit/3964dcec4e98ca13a834100fb36a764d389af6f1)Switch to GSC GameSpy server (gamegsc.com)..
* [`e9ef1ed`](../commit/e9ef1ed0b1756d10dace70afbbf36a93b098611c)Update tasks..
* [`9bef2c2`](../commit/9bef2c2008785a45fa84c4b2f9493575d3e119db)Update lua_help (vector::clamp signature changed)..
* [`e1cca82`](../commit/e1cca82fbd1f94e93f0651e676cdcbbd70a04655)Redefine second argument of _vector3::clamp as reference..
* [`458b2e0`](../commit/458b2e0a5e472afb010180c216ecf3754800e179)Revert 623052622d21112ec9c04caf11cfee484be4cbd2 (script binding problem found)..
* [`7202f23`](../commit/7202f2355cbbb4a2fca1286386df1ffae7a7ad0e)Redefine xr_string arguments of FS_File functions as reference..
* [`6230526`](../commit/623052622d21112ec9c04caf11cfee484be4cbd2)Redefine second argument of _vector3::clamp as reference..
* [`6f0cac6`](../commit/6f0cac6cdacf4818e8e7dd665ced988530d830aa)Replace BOOL -> bool, LPCSTR -> const char*..
* [`bfcbc41`](../commit/bfcbc41815f4308afa8dc06c1159229daa8ea614)Update Proposed engine changes.txt.
* [`82048ae`](../commit/82048aed5bd6e9c688a1c05beeb43bd689f66245)Update tasks..
* [`95ec973`](../commit/95ec973f16a8e0b75eea5e5d38b85075dae89fcc)Update tasks..
* [`314a82e`](../commit/314a82e27ecb2411e3c9d36e7c2a7d23909d3874)Revert workaround for xrGame CTD..Because it has some issues..
* [`1ac8fce`](../commit/1ac8fce1d480bfe2b6e07a51647563a31c40b46d)Cleaned up luabind project..Next, I am starting to update Lua in X-Ray, so, I'm creating a new branch..
* [`5233a55`](../commit/5233a55df3c376394038f719ecbab0455c52a156)Made workaround for xrGame CTD better..
* [`7309acb`](../commit/7309acb96a2d06e82a0720aa4fcbaae33111651e)Trying to make workaround for xrGame CTD..Also enabled autosave..
* [`f517280`](../commit/f5172804a5ad994c33a2b084edb0e5d6464539ca)Rename SGameTypeMaps::SMapItm -> MPLevelDesc, SGameWeathers -> MPWeatherDesc..
* [`e86bd60`](../commit/e86bd6026fb90c5a2a39aa9eb4509fe3a99d0989)Rename SDrawStaticStruct -> StaticDrawableWrapper..
* [`464529f`](../commit/464529f6da8a6e2592e874e495c326465c3c0446)Update tasks..
* [`9b7945d`](../commit/9b7945da3ee723998b25c296a5067f89d076b9b6)Enable multiprocessor compilation for xrGame..
* [`3d82f83`](../commit/3d82f83d44f4682a8988301051da28b2f91aacff)Update casing styles..
* [`6f8bb70`](../commit/6f8bb7085c9f2af0afb4eb29bf48e2c14d7be9c7)Rename weatherItems -> weathers, gameTypeItems -> gameTypes..
* [`66f2121`](../commit/66f2121239f944dcce22b914c81447435eca3282)Rename UIChangeWeather -> ChangeWeatherDialog, (etc...).UIChangeGameType -> ChangeGameTypeDialog..
* [`623132b`](../commit/623132bd29449930ae6745f50b90607e9bcc6920)Refactor CUIChangeWeather and CUIChangeGameType classes..
* [`c54d934`](../commit/c54d93415e82c8b72e5b2964e65da58538dd9d18)Use link to /doc/procedure/ unstead of links to exact documents..
* [`6445f3a`](../commit/6445f3ae2597d4b770cf52b602d91c14e9446c76)Update tasks..
* [`ac222fe`](../commit/ac222fe06406bf84757743e8bc0177cb504c00fe)Always center screen in windowed mode..
* [`e762d26`](../commit/e762d26042b9b3ecabe34115551683d8a4b83285)Update tasks..
* [`b3971c3`](../commit/b3971c3498e41d5e36caf13de2964d3635b3169f)Update tasks..
* [`20bec4d`](../commit/20bec4db93bdd9b611fe176a18974512a1b1bf88)Update Proposed engine changes.txt.
* [`d1913be`](../commit/d1913be861bc7c6dd3a595e47742a65d45c91f88)Rename doc/procedures -> doc/procedure..
* [`37ee73d`](../commit/37ee73d28f96bd84e4eccc9185dd8ec1a4b33b4f)Updated xrGame and xrLC dependencies to include xrLC_Light..
* [`9b515d6`](../commit/9b515d6c9662d9e34705afc41dd9fd83569f0440)Renamed "project general" section to "cleanup" in tasks.txt.
* [`a6977d6`](../commit/a6977d612f15069aafb6e5ec81c6fdd6429414e9)Update tasks.txt.
* [`91ef264`](../commit/91ef264e5b8ddd31177e8ebad7ae2667a51d0707)Update tasks..
* [`df49a84`](../commit/df49a847f91d302d4f88edf237253e5cacdcefe6)Cleaned up tasks to include heirarchy.  Divided multithreading into research and implementation sections..
* [`a80faa7`](../commit/a80faa7972bc8d0cc9c1782e7bfb0f76231b88e1)Update tasks..
* [`3fceb1e`](../commit/3fceb1e20c391ab3a1477223e351ab66e1fb489c)Update coding conventions..
* [`1fd6ffc`](../commit/1fd6ffc2cccde208ee72da573c094712cbdf9d68)Update tasks..
* [`9c20dcb`](../commit/9c20dcbd8ed5888eaa8f698ce1ae2d93e516cbcc)Rename version_plan.txt -> tasks.txt..
* [`5462f09`](../commit/5462f09e9edb66e882ef6c05a741af046580cad9)Update tasks..
* [`7f0a45f`](../commit/7f0a45f5cb78581ed985ff0e82c13bad68d839a4)Minor commit.  Making sure gitconfig is set up properly..
* [`7adbafe`](../commit/7adbafe16f334a30f64082df45038be54d6872a7)Updated Readme.me to redirect to new Git location..
* [`ce3c373`](../commit/ce3c373c4efd324c83012ff3fddd06761348d53f)Restore original sources state (almost unmodified leaked version)..
* [`379a56f`](../commit/379a56f0a8bb41f2b5a351bb68542f99e17cce1f)ignore this.
* [`f3f3cf1`](../commit/f3f3cf13f14c72a00c678638509451f8aa62a0bc)Revert "Grass shadows restored".This reverts commit a5f29f142307d9a190ee33150f849db711b7a252..
* [`da3ff9d`](../commit/da3ff9d269efdba0ecacce2f9d8e4c2b87ba5a63)Delete cop changelog.txt.
* [`a5f29f1`](../commit/a5f29f142307d9a190ee33150f849db711b7a252)Grass shadows restored.Grass shadows implementation by K.D., ported to COP from SOC..
* [`b2472ee`](../commit/b2472eebca06974449b6c3cdce4ead6fc1434a15)Create cop changelog.txt.
* [`81b1477`](../commit/81b1477a3f923072ebd73438a3bcc81dc97b1d6d)VS2008 Part 2.
* [`a9d8eef`](../commit/a9d8eef4e8938c51bf5555f1ae81310cb3e54f40)VS2008 part 1.
* [`f83e332`](../commit/f83e3322f098512e1ef346267798b5870e4f0e7e)Update Proposed engine changes.txt.
* [`ecbfed4`](../commit/ecbfed4f8e1835da3a09ed7acb3cb4a4bff704d6)Update Proposed engine changes.txt.
* [`dc74fce`](../commit/dc74fce394233ac09229a23a293bb007af513a3d)Update README.md.
* [`c9469e9`](../commit/c9469e941bfdf98aaee5ef32aeb574de6f7f3ea2)Delete Engine Changes.txt.
* [`39c7348`](../commit/39c7348e42ff94b45c0924d093100af588664268)Source upload part 2.
* [`ecac069`](../commit/ecac0697e4577b36b4f5fd9a0f154c0d1fba0ef2)Source upload part 1.
* [`30b83a1`](../commit/30b83a176b9fd2ffd1362754dd5921d1959e2a9e)Update and rename Engine Changes.txt to Proposed engine changes.txt.
* [`b97fbde`](../commit/b97fbde07025ac3c18b0050ce3f2f8f346280cfb)Enabled grass shadows in DX9&10 :D.
* [`1cb612d`](../commit/1cb612d437372afc14734ba9143a75c71f2ee089)Updated Engine_Changes.txt again..
* [`fe6c358`](../commit/fe6c3580472e38e53ac04fcef33849f3655fb456)Update Engine Changes.txt.
* [`d37335f`](../commit/d37335f24dfc3c7af7939eca8b9f20fbdd7dece4)Update Engine Changes.txt.
* [`d11609e`](../commit/d11609e7a12acd29eb62753bbf9502ce52265805)Engine Changes.
* [`5754196`](../commit/57541963d738deb3fb5dddbed48c8202cfacbfa8)Readme.

## Modules
* [`55738b4`](../commit/55738b4be41b078f17a39bc27bb91561511b7d6b)Remove force initialize of Fvector.
* [`af2dab6`](../commit/af2dab66c268bfa0a5e085614a46ed19371da1e5)xrCore: remove unused include.
* [`5ab97f9`](../commit/5ab97f90fc2d41d855259f622e914e260e85e406)xrRenderPC_GL: remove forgoten #ifdef.
* [`814b9ec`](../commit/814b9eca9198fe5776a4bf3cef55e90981aad0b1)xrCore: remove cast from (const char*) to (char*) for restore_path_separators().
* [`156b282`](../commit/156b2820616a8841057fdd354afbd08f186317d0)xrCore: remove cast from (const char*) to (char*) for convert_path_separators().
* [`bb157df`](../commit/bb157df9d0a0a3af2de90efe089593d682453c13)xrSound: remove Valgrind warning "Uninitialised value was created by a stack allocation".
* [`9c6829b`](../commit/9c6829b3e74462af5b6724211896b2d75a037446)xrGame: remove Valgrind warning "Uninitialised value was created by a stack allocation".
* [`c779d48`](../commit/c779d489b7df19bcd6b7641117a9736cbb55650c)xrCore: remove unused defines.
* [`e8fbd3b`](../commit/e8fbd3b6d39ae09426e7bd35b31e52264ccaa932)Remove some asserts..Dunno how but XRay works with null Details..
* [`aad51bf`](../commit/aad51bfcc78bdd15362243662241aa139026b728)refactor: remove most -Wconversion-null warnings.
* [`07e806b`](../commit/07e806ba06ef9e2bde2c05093378613ef8d26354)xrGame: remove unvalid cast from __sync_val_compare_and_swap().
* [`aef0032`](../commit/aef00326d32f5b66e9290b416b78d2d8409453dc)CMake: remove _SECURE_SCL define from build.
* [`68d66a8`](../commit/68d66a847c71888434e7a3cf286ae14754c68171)xrAICore: remove AI_COMPILER.
* [`b78e70c`](../commit/b78e70c2251a15335e65e8b027b990627195ba84)xrEngine/device.h: removed duplicate.How did this happen? :D.
* [`8132471`](../commit/8132471127140a5576bba29628bfb21324c312be)Moved g_fov to xrEngine.
* [`bc123e4`](../commit/bc123e4aef0b601ce7334ed33cc11dc5a44c18b3)xrGame/UIZoneMap.cpp: removed excessive static member access through instance.
* [`2af9583`](../commit/2af9583637f0f8fb5e8a834a65110069f9ce2a1f)Move CEventNotifier class to xrCore and slightly refactoring it.This class can be useful in the other places of the engine. After the refactoring the callback is allowed to unsubscribe himself frm ProcessEvent - it won't cause immediate deleting the callback's instance. Callback will be deleted only after ProcessEvent is completed..
* [`7ea7d33`](../commit/7ea7d3342e3abf65b504f034b5b340ae799b68f8)Award system refactoring. Part 2..Dead code removed. Get rid of one Loki using (see #240)..
* [`690ffbf`](../commit/690ffbfd149a2d5dd5f70d2850e6fad9cc7f474c)Move UI_PATH back to XMLDocument.hpp.Sorry.....
* [`e8200c8`](../commit/e8200c8be4f906f334d55a434a0713e377783f8b)xrUICore: Removed explicit SDK version.
* [`fcea4a1`](../commit/fcea4a1529eb99fd4c65c02c14c3749b3e48a4a6)xrRender_R3-R4: removed code duplication from shaders creation code.
* [`d8819b0`](../commit/d8819b03da67c1942bd83d703ba33da4c4f346ad)Revert "Luabind: Force correct order of loading of CUIScriptWnd dependencies and remove wrapper that doesn't do anything".This reverts commit 331b08470f2f4e0515c0dbbee699cb8a0c5110b7..
* [`5eceeed`](../commit/5eceeed19142176e31255c6c938d6edefcaaedf1)xr_input_xinput.h|cpp: reformatting.Also I removed one #ifdef COC_KICK.
* [`e51ed07`](../commit/e51ed07336bab0b013c0a2fce069545c5afcf89e)xrGame: remove undefined reference of GameSpy.
* [`7f1e812`](../commit/7f1e8122d8a8d99749c60326f0b5f135d34b1cce)xrUICore: remove cmake version.
* [`331b084`](../commit/331b08470f2f4e0515c0dbbee699cb8a0c5110b7)Luabind: Force correct order of loading of CUIScriptWnd dependencies and remove wrapper that doesn't do anything.
* [`adc3448`](../commit/adc3448ee0071b632f6adbae35c9b03df6be260f)xrRender/D3DUtils.cpp: replaced D3DPT_TRIANGLEFAN with D3DPT_TRIANGLESTRIP.xrRender/r__sector.cpp: removed unnecessary macro usage, it's better to.directly use xr_vector..
* [`c0e260c`](../commit/c0e260c0b959ec0b382932890b66aebfbddffbfb)remove #if !defined (_MSC_VER).
* [`622357d`](../commit/622357da5314e4df02f231c2935b3adbd9082680)xrRender_RX: removed software processor from details manager.It was only used when your GPU doesn't support the vertex shaders.....
* [`a472cb2`](../commit/a472cb2003049fe85a019bfedf54a01816d4a62b)remove unneded stuff.
* [`7a6e4aa`](../commit/7a6e4aabcf149ba9a6d293c23822505b8519445c)remove linux stuff from commented-out code.
* [`2905393`](../commit/2905393615dfdc0bf77bb4a9a9e282183e24e70f)remove autosaved file Actor_Network.cpp.autosave.
* [`94e0a7a`](../commit/94e0a7a8fa4b00249772fb6fce7f0e9d8e3a9318)xrRender/D3DUtils.cpp: replaced D3DPT_TRIANGLEFAN with D3DPT_TRIANGLESTRIP.xrRender/r__sector.cpp: removed unnecessary macro usage, it's better to.directly use xr_vector..
* [`6e9dcd0`](../commit/6e9dcd0946981335381595a93a7802fd6450536a)xrGame: remove DELIMITER from newline operations.
* [`71b5db5`](../commit/71b5db579bb6c7bb6e684cb5adf22d086c259532)xrRender_RX: removed software processor from details manager.It was only used when your GPU doesn't support the vertex shaders.....
* [`f3b5bd6`](../commit/f3b5bd61ace91b4aaad26024a7ead71155d21e4c)Layers/xrRenderDX10/dx10HW.cpp: HW refactor.Implementation for format support check.Moved device creation code to be earlier.In future we can support more formats..
* [`fc3f219`](../commit/fc3f2191af6b87419e33e182eff76b1f1352ecdb)Revert "xrRender/ShaderResourceTraits.h: removed excessive string duplication".This reverts commit bba87445a724d1d786152a091c8b8ae95f14603e..
* [`46bc819`](../commit/46bc819ca9ad65d01751f5644b01904ff64d7533)xrRenderDX10/dx10ResourceManager_Resources.cpp: removed code duplication.
* [`bba8744`](../commit/bba87445a724d1d786152a091c8b8ae95f14603e)xrRender/ShaderResourceTraits.h: removed excessive string duplication.
* [`1864b71`](../commit/1864b71684e5a902c5d8ca971a24e83e749557d4)Shaders compilation code moved to separate files..
* [`7f7f96a`](../commit/7f7f96a855cf1711fe19ceef4e10a108a077116c)luabind: removed tag_function.hpp.
* [`aabef29`](../commit/aabef293e376fdab0b7f24c2d6e1edaa938132cf)luabind: removed tag_function.hpp.
* [`b70691f`](../commit/b70691fb56e92cccb5276a5f00a6d980314f353d)xrGame/ui/UIProgressBar.cpp: remove XXX.
* [`5a5e0cc`](../commit/5a5e0cca6233b8869329a28535d22b2bda0b552a)Remove unused ill-formed constructor that Clang complains about.
* [`107f78b`](../commit/107f78ba7328e3e6742ba18a4ac96cf5c84fac09)Remove keyword 'register', which is obsolete and ignored.
* [`9b8d3cb`](../commit/9b8d3cbbaffd14424ed8b99159d0cb2d0d8776a3)Remove non defined and obsolete CXML_IdToIndex parameters.
* [`0802796`](../commit/08027964c892dfa2ddf8c29930fa0585a99def8e)Remove unused files after returning original std::unordered_map.
* [`b91372a`](../commit/b91372ae8470d63b64517bce018e6b625b8928a1)xrGame: move UICore to GEnv.
* [`cd1463b`](../commit/cd1463bd7fd923fdb3d834267fc11441480e6e2a)remove 2nd #define _finddata_t.
* [`9169e3e`](../commit/9169e3e408f26e13110271931a32868ed30d7222)Remove "noexcept" in the type when passing a function to luabind.
* [`8fd3b87`](../commit/8fd3b87ad346bffb111861777a85e24614fb5bf9)Remove macros inside of SCRIPT_EXPORT macro.
* [`68da2f3`](../commit/68da2f39bb48e5cc32ed74b2410d551b1b31c310)Comment out _strlwr_l and _strupr_l (create lots of warnings).Also remove inline specifier in a non-inline function..
* [`b122b5b`](../commit/b122b5b8eeb4ec642370599e8f2c05890afe245f)xrGame: Adapt sscanf_s for ISO C++ (dangerous).This removes the size checks on Windows too..
* [`4b4e63b`](../commit/4b4e63b6993fe3800394419bbd9445080adbe16a)Remove unnamed struct.
* [`daf0085`](../commit/daf008512e37ad7a1d5b14b0873e5f4c0d6cdf06)Loki: Implement simpler HierarchyGenerators (move later).
* [`d14b08d`](../commit/d14b08d729f0603b3a8ad661d1cfee70f7e70249)Loki: Implement simpler Typelist (move later to a better location).
* [`9c84cce`](../commit/9c84cce43a3b1edc894aeda4c88dadb732adfe74)Remove unnecesary typenames GCC doesn't like.
* [`8e45e6a`](../commit/8e45e6ac67f26cedccae3d31d5195bf940c5474f)Enabled SSE2 for everything in x86 build.Removed some options in xr_3da.vcxproj.
* [`a311a0d`](../commit/a311a0d0a0c02f4da83f2f5c7c2ac9e72a588047)remove temporary for cryptopp.
* [`04806c9`](../commit/04806c98eae0f677b3cc35e330173474f04fb3f6)remove an erroneous binary file.
* [`aabde60`](../commit/aabde603d058b663ac56a6532881e86099a834b2)remove dirty hack. Don't delete cryptopp.
* [`6cfd99f`](../commit/6cfd99fbdc2b0acee2854c23fe265d076418189e)xrCore: remove some xr_strlwr for properly use of case-sensitive filenames.
* [`eeeb1e7`](../commit/eeeb1e7f8873fe0fb454033d10623fd85d9281b7)xrAICore: remove deprecated function.
* [`f5e1f6c`](../commit/f5e1f6c33650d3208ee9aeeb6095c09b960aaaf4)CMake, SDL2: remove unnesesary SDL.h includes.
* [`4d73bb3`](../commit/4d73bb3dfb210bbecf92bbc32c15b3f8918f00eb)xrEngine/xr_input.h|cpp: cleanup.Removed xr_input_xinput.h|cpp, they are not needed anymore.
* [`c4d4dd1`](../commit/c4d4dd12a2d512f9d28ed10c664c6e4d590143a4)Moved SDL includes to Common.hpp.xrEngine/Device_Initialize.cpp: resource.h is not used anymore.
* [`dab1976`](../commit/dab1976057c2db343ab740aed9b88edea57addd7)xrEngine/Device_Initialize.cpp: removed SDL_WINDOW_ALWAYS_ON_TOP flag.
* [`a862762`](../commit/a86276235f3b73e5537758593532f1439fbb0cbd)xrEngine/Device_Initialize.cpp: removed SDL_WINDOW_ALWAYS_ON_TOP flag.
* [`aa3a28b`](../commit/aa3a28b39a15999caecfbf2b08db9e9baeca5489)CMake: remove xrEngine from build.
* [`a7a567a`](../commit/a7a567a57ba9df15636ddc3ced80260fe0b3b846)Layers/xrRender/HW.cpp: removed uniqueRenderingMode struct (unused).
* [`7e1f218`](../commit/7e1f21805dcd0e49f4da78bb36fb1835978c0b03)xrEngine/xr_input.h|cpp: cleanup.Renamed timeStamp -> mouseTImeStamp.Renamed KBState -> keyboardState.Removed timeSave (unused).Layers/xrRenderDX10/dx10HW.cpp: removed redundant %s.
* [`bc7cca0`](../commit/bc7cca081bf25af3f0297f70f6791b505712a6ec)Ported all DIK_* keys to SDL2 (backwards compatible).xrEngine/xr_input.cpp: moved keyboard update to KeyUpdate().
* [`8b1de04`](../commit/8b1de04b89654fe5cfc33dc47f28012c82648731)Video modes token processing moved to xrEngine.Refresh rate processing moved to xrEngine.Resolution safety check moved to xrEngine.Untested multiple monitors handling.xr_input.cpp: now cursor will be clipped in the window like before.xr_ioc_cmd.cpp: use GetToken() instead of direct tokens usage.
* [`aa6dbbb`](../commit/aa6dbbb797595d8983389057ea0bfccfa57d4fdb)Moved SDL_Quit() to appropriate place.
* [`d52f88d`](../commit/d52f88d07837f6391e10d5df4d5e8259e55a9a99)Moved part of the window management code from renderers to xrEngine.
* [`8fade87`](../commit/8fade87ddda25fbbc1fb8ba09749a79497aaee48)xrGame,xrEngine,xrCore,xrEditor: remove dinput defines & linkage.
* [`e591b9b`](../commit/e591b9b45021eaf5fa1491f315473462b6e2621c)xrGame: remove dinput from includes.
* [`a792d1c`](../commit/a792d1ca70bd429c719fabcd06052f972ea4ed2f)CMake: remove xrEngine from build.
* [`a3b80d2`](../commit/a3b80d22874b0996ee4c45b53b5f66fdb2abccea)Layers/xrRender/HW.cpp: removed uniqueRenderingMode struct (unused).
* [`330a32c`](../commit/330a32cf491fb2ce60429df6ed1d1c43d6fbca86)xrEngine/xr_input.h|cpp: cleanup.Renamed timeStamp -> mouseTImeStamp.Renamed KBState -> keyboardState.Removed timeSave (unused).Layers/xrRenderDX10/dx10HW.cpp: removed redundant %s.
* [`10af65b`](../commit/10af65b1e808b73717262b52a87e8390a7691112)Ported all DIK_* keys to SDL2 (backwards compatible).xrEngine/xr_input.cpp: moved keyboard update to KeyUpdate().
* [`dda98b1`](../commit/dda98b1d705c7dc2c240828d1adc2f32dedccd6c)Video modes token processing moved to xrEngine.Refresh rate processing moved to xrEngine.Resolution safety check moved to xrEngine.Untested multiple monitors handling.xr_input.cpp: now cursor will be clipped in the window like before.xr_ioc_cmd.cpp: use GetToken() instead of direct tokens usage.
* [`715f1c0`](../commit/715f1c0b88dca96610b3aae295176f19ea966bf1)Moved SDL_Quit() to appropriate place.
* [`5529556`](../commit/5529556f934ead15a3bbe25e2c50b15da602d0a7)Moved part of the window management code from renderers to xrEngine.
* [`7a34b9c`](../commit/7a34b9cd9ce6b808638a49b469f82e259555a75e)xrGame,xrEngine,xrCore,xrEditor: remove dinput defines & linkage.
* [`50c2977`](../commit/50c29777e579be2519fb3e7a8dbab3ed8b13fc9a)xrGame: remove dinput from includes.
* [`9341e45`](../commit/9341e45c02a575c8a92f46d78fff554436b1cf95)xrCore: move PPMd compressor to Compression folder.
* [`067b9bc`](../commit/067b9bc571bffcadcf4af7de26833d979497c216)remove wrong LanguageStandard.
* [`df3311b`](../commit/df3311bd736a7ade4fbd4fde8bf0756c1867711c)move src/xrPhysics/dCylinder to src/xrPhysics/dcylinder.
* [`dae188f`](../commit/dae188f2b212cd95042f9dc1297aa98905d0b150)Loading screen is now in XML, finally!.Removed dxApplicationRender and cleaned up CApplication.Moved rs_loadingstages from xrRender to xrEngine.
* [`86fefe3`](../commit/86fefe33ffcf98110be273c829ab98988d07899f)TREE_WIND_EFFECT is enabled by default.Removed always enabled define...
* [`030ab7c`](../commit/030ab7c8aa44bc2ef8d1f8f51706c9613651d1ef)Allow fov and hud_fov on MASTER_GOLD.Removed #if 1, not needed..
* [`664ddca`](../commit/664ddcac89ecba594a2668fb51b76e47ee61666a)ODE: dInfinity is real infinity on x64 now.Removed previous code.
* [`2556c5a`](../commit/2556c5a8cc72b9ecfe12877d0cfc0f6bb234eb7c)xrGame: removed uialloc (unused).
* [`cebc6c2`](../commit/cebc6c27f31453269c92a9cfd86fdcca37ba4cfd)move to upstream LuaJIT was bad idea.
* [`f0a2f29`](../commit/f0a2f29f73a997d9f681f6cfcd9a0301d9203a5e)move submodules to upstream state. Part 1.
* [`f2b42b9`](../commit/f2b42b97960f226c137d528956bb47f785b3f536)remove unused files.
* [`8363a98`](../commit/8363a98b3ff15c4d53c1193a60175bc84de7f89c)Removed glew.vcxproj (unused).
* [`78afd93`](../commit/78afd93ed61a2969cb97628ecebba526fdf77732)Removed glslang.Maybe it will be returned back in future.
* [`e061f14`](../commit/e061f14d4ccc56a96808fdb605c352a74e0ed398)RGL: Use precompiled glew.Removed glew submodule.
* [`8855679`](../commit/8855679b09ff3fd9bf5813a6525ce14040ef3bfc)R3/R4: create geometry shader using ShaderTypeTraits.This removes code dublication.New command line key -lack_of_shaders.If it is enabled, engine won't crash when some shaders are missing.
* [`614c467`](../commit/614c46794115f7c0263c61b3ce711a1fb1be6aec)Allowed to launch the game without Nvidia and AMD graphic adapter (there's Intel, you know).Removed constant double GPU rendering.GetATIGpuNum() will return 0 if initialization failed.
* [`1d753eb`](../commit/1d753eb61de21358cb9ddd35d271ad1d3789ae2a)xrCore: remove unnecessary include.
* [`58d586b`](../commit/58d586b3dd65f0ed620d524e8c6aefa78ebdca4b)xrCore: remove dublicate lzo_compressor, hide under define borland file dialog.
* [`d38614b`](../commit/d38614bada85256e41f9dfcae288f3db9b82a433)xrEngine.vcxproj: move main.h to General folder.
* [`52117f3`](../commit/52117f3f0009be3b45ed2deb8ca5c93efe6feea8)remove unnecessary build targets in appveyor.
* [`b7aff60`](../commit/b7aff609ede7b44ee4de7b3b03c2be59af806e7a)xrGame/ai/monsters/monster_enemy_memory.cpp: monsters now calculating distance to enemy that created sound they hear.Calculating distance to actor is wrong.Also, I moved actor presence check to be earlier, so we don't do.unneeded calculations.
* [`8cab4ad`](../commit/8cab4ad4987a61e0250fa2c3beba7a871949f928)xrRender/ParticleEffect.cpp: removed unnecessary casts.
* [`cdff2d8`](../commit/cdff2d86d6f4640bbbf3187f56c682b919ccda65)Forgot to remove the comments. They're outdated..
* [`1097892`](../commit/1097892cfba6afafe74618a5999565e0b18c66b6)Move FXAA stage to be earlier.
* [`70f130c`](../commit/70f130c6fc719293c3b6abb1ccacbb084eaee6d1)xrEngine/xrSheduler.h|cpp: Cleanup.I used std::move and emplace_back() to be conformant with the modern C++.
* [`21a9e92`](../commit/21a9e92f0a73f6201523cb6b5573b84b02e90918)Move render stats to render thread.Refactor ECO_RENDER.
* [`18e998d`](../commit/18e998d8b056329c83e476f8912c71f729d60bd9)xrEngine/xr_ioc_cmd: move InvalidSyntax() impl to cpp.Needed to prevent inclusion of xrSASH, which tries to include.OpenAutomate.h and fails when path to it is not set in the project file.
* [`1ad302d`](../commit/1ad302d330729e789061cff57c8b8da1296e495b)xrCore: move ScopeLock impl to .cpp.xrDebug: autoformat via resharper.
* [`d39c7f0`](../commit/d39c7f0ba74599ac4534e79a577c9305635e806a)ECore: removed some files, edited others.
* [`5a5226b`](../commit/5a5226b4a86c107cf439b2f58668d6dbce661153)Move call to Core._destroy() to appropriate place..
* [`a633e89`](../commit/a633e89e41934b3d341be8292ad79257c3128b73)Remove dublicated WaveForm.h.
* [`1cb97b1`](../commit/1cb97b137c6bd41f797e037a5e934bb7bf6efeee)xrGame/UIProgressBar.h: Removed m_bNoLerp. This variable wasn't needed..
* [`76ff57a`](../commit/76ff57abc37faf676db64d4213c8f16982ad3de7)Remove obsolete code. Now in r_dsgraph_render_hud_ui.
* [`3bbec52`](../commit/3bbec52c30c25e9b04c45b014c849903bb4561f7)Remove hack..
* [`121fe21`](../commit/121fe21937ed03b256adb5a786020048ae079694)Move manifest from xrEngine to xr_3da.Change some references paths to relative ones.
* [`c520f41`](../commit/c520f4194ec0d87534f4f84e300a5bf81943f8ed)Move lua math random seed initialization.Remove loadscreen.script (no differences from original CoP).
* [`65488ad`](../commit/65488ad0b1e53329f18b8f494bb3864b9448e87b)xrWeatherEditor: change PRODUCT_NAME to CoP instead of CS.Remove unneeded windows.h include.Solution: build xrEngine after xrWeatherEditor.
* [`23df844`](../commit/23df844eba855e0e531f88bf653c8d882247048f)Remove Externals/tbb.
* [`6393ae6`](../commit/6393ae663c3dbd874a99c67c598617fafba57f35)More cleaning, compiler warnings etc..Xottab_DUTY: Remove some include guards.
* [`b9a6593`](../commit/b9a6593357fd13b74ecd79e85a520c00d22f869f)Move code from xrMisc to related modules. No new runtime dependences. Some code reorganizations and small cleanup..
* [`ff4b7c0`](../commit/ff4b7c02b84fc69a39ab8deac89e139b2ac33c4f)Move NUM_THREADS to stdafx..
* [`cf1c617`](../commit/cf1c61773176f17bdebde68e5b504ca428ee8129)Moved all log-related stuff to stdafx..
* [`eb8de3a`](../commit/eb8de3a67a50cb97c360dece84faa80201c3ba2f)Move ODE project files to Externals folder.
* [`ec379b7`](../commit/ec379b71028829d8ec87cd6aac0cd1521536a3ae)Remove memory monitor remainings.Change hud_fov and fov commands to be available not only in debug.
* [`36e2a00`](../commit/36e2a0087756a51b0368f099089844dafc45b5e5)Remove memory monitor from xrCore project.
* [`f8e507b`](../commit/f8e507bf82e03f1ebbdb68f797ec14706f94deb8)Remove memory monitor.
* [`508755e`](../commit/508755ed2631d1e928be424dc01a65338677ea37)Remove DEBUG_MEMORY_NAME and xrMemory_subst_borland.*.
* [`276eb24`](../commit/276eb24ad500f847b8040270ac38454c8cce2943)Compiler warnings removed..
* [`685bd0a`](../commit/685bd0a2e6a271bbb51196ec40efc6258296ae33)Updated LuaJIT and luabind.Moved luabind project files into Externals folder.Refactored a bit build system and cleaned up LuaJIT project files.
* [`08a3d68`](../commit/08a3d68eceb4c57100fc386f7e3a758c797b48a2)Remove workaround for IID_ID3D11ShaderReflection..
* [`2d37233`](../commit/2d372330d2cf0e378dafcbcb29977a35dab129bd)Move dedicated server out *_DEDICATED configuration.Now you can run dedicated server with -dedicated command line key.Enabled xrD3D9-Null build on x64 platform.
* [`d4c02af`](../commit/d4c02af8c6c3b17e4f2a6443bc791965041b0f89)Move sound manager to xrAPI.Renamed CSound_manager_interface -> ISoundManager and moved it into GEnv.
* [`a1d4c52`](../commit/a1d4c52a2a5bc27a18c92c22119d9587ae4964cb)Move XR_NOEXCEPT macro to Compiler.inl.
* [`a25e635`](../commit/a25e635d766517369248219ddf62c1e424869bee)Remove CAI_Space::script_engine() method.
* [`82b415c`](../commit/82b415cf9bc15bfb4c638860c4f96eefd9c5b1c4)Move xr_hash_map into separate file.
* [`838eb61`](../commit/838eb61093c89dabcf1346066288a1d197b575ab)xrCore/_stl_extensions.h: removed unused code.Also removed include guard.
* [`4c332f6`](../commit/4c332f67978514742bf1b12c3c63ff7570085790)xrCommon: alias templates instead of class inherited from std::class.Remove xalloc.h from common project (it is in xrCore project).
* [`3ffff30`](../commit/3ffff302661dd26c8c55697fb6e381b7f058bb9e)Remove some unneeded files in xrAICore and dependencies in xrEngine and xrPhysics..
* [`e86e49e`](../commit/e86e49e62289dc84d02b108668bad8b1ea656c16)Refactor allocators.New XRay::xray_allocator and XRay::xray_allocator_wrapper aliases.Not deleted Doug Lea allocator but disabled it since it's unused.Remove throw() specifiers from new/delete operators.
* [`a3f30e7`](../commit/a3f30e752a32b489458034033e620514f36fea82)Part 5 of the experiment to remove doug_lea_allocator..
* [`7fa1862`](../commit/7fa186245e97a20a0e8cd4418b61849dde9fbb0d)Part 4 of the experiment to remove doug_lea_allocator..
* [`7ceaaf0`](../commit/7ceaaf09fdf3c7f44f82be5122021b53949ba320)Part 2 of the experiment to remove doug_lea_allocator..
* [`a9eb04f`](../commit/a9eb04fec454c0d031590b0e083881444e443dc3)Part 1 of the experiment to remove doug_lea_allocator..
* [`156b48b`](../commit/156b48be0bdbe75f65c8d6e2701dce775cdafde3)Allocators cleanup.Move xalloc.h to xrCore/Memory folder.Remove unused doug_lea_memory_allocator.* from xrRender and xrServerEntities.Remove unused ptmalloc3 allocator.Move dlmalloc to xrCore/Memory folder.xrCore project file:.- Move Memory manager and Memory monitor folders to Memory folder.
* [`13faa50`](../commit/13faa5094d81cb7a7e708bde1d68ee97170c950c)Remove R2 precompiled shaders.When they exist, engine doesn't create shaders_cache folder and we must manually update precompiled shaders...But anyway, Python script by Armada651 is still available and we can compile them again if we need.
* [`8a423ed`](../commit/8a423ed362c3f571c5203ae273157601470aa49b)+ exports for game_objects: set_weight, use, start_trade, start_upgrade.- remove distance check when opening inventory boxes.
* [`5f1d47e`](../commit/5f1d47e19e8cd08122364b17c8fa0949bb76702c)~ moved some consumables code out of eatable_item.cpp UseBy into inventory.cpp Eat().
* [`204b8ad`](../commit/204b8ad8cc9aa41e0d5d182699a89abca2d0b5b6)Remove lua_help.script.
* [`a55d45b`](../commit/a55d45b57deed4f758b7c69e3281223b00a95499)Disable common Lua log (remove my workaround).
* [`a09f2eb`](../commit/a09f2eb6d89d34bc4b83d7a239fac798092c56dd)Move variables to smaller scope. Code simplification. And some more code refactoring..
* [`27cc76e`](../commit/27cc76e2fd12de00651d21e88dc3e5be5e836565)Remove old and unused variables and code..
* [`e647fab`](../commit/e647fab611476caaa157f1248260fdfa90a720ba)Restrictions on cursor movement are controlled by another mechanism. We do not need this code..
* [`61dfab1`](../commit/61dfab1b72d647613aa0f2acf4899a24eadc14dc)Move ENGINE_API defines to CommonImportExport.inl.
* [`7be8e73`](../commit/7be8e73226729efed1e1e752683b9f2ce7ade7be)Move ImportExportMacros.inl into Compiler.inl.Remove include guard for inlining_macros.h.
* [`dd2616a`](../commit/dd2616a363f02a423cba37939cbd55313e328e1e)Remove some include guards.
* [`4b0e518`](../commit/4b0e518c428a603aca7eb292bbf7829d5bca4935)xrEngine: move renderers initialization into separate function.
* [`bbbb037`](../commit/bbbb037d1d6b564e3b101294dc323d7b146fe9b2)xrCore: remove old module lookup functions.
* [`f802a73`](../commit/f802a735ae1df5361d3b24e1899173382d765b7c)Move some import export defines to common engine header.
* [`7d24a01`](../commit/7d24a01f2b6cd1b8985b165a5c6280b82dbd36f4)Move res/compile.py to res/gamedata/shaders.
* [`94334df`](../commit/94334df125e99f6842dee0ab84be87a7155643a4)Remove unnecessary Platform.hpp includes.
* [`b8aa409`](../commit/b8aa4098df17c4579e54f1c5a0170a58080ff54a)Move types from FS.hpp to Types.hpp.
* [`7252c9a`](../commit/7252c9a00971f3864c37ce496eea63a3bf91b84e)Move ide_impl into XRay::Editor namespace (https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`c761fed`](../commit/c761fed865db8b42e771560ce0e43edba50755b9)move ide_base and engine_base to XRay::Editor namespace(https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`55b9260`](../commit/55b9260520f00901e2004b50f41edf961fe50845)Move property_container_base into XRay::Editor namespace (https://github.com/Xottab-DUTY/xray-16/issues/1).
* [`8f27f2d`](../commit/8f27f2d150de3ffb6e467e4a9f025f4a0c82b076)xrCore: Always calculate build id.Moved log message to be right after log initialization.
* [`797eacf`](../commit/797eacff0c900e5448894fd558005d2cc316c55d)+ restored config defined sun movement (toggle with define CONFIG_SUN_MOVEMENT) (http://www.gameru.net/forum/index.php?s=60035caee507a30d0e288dd9d04bb20f&showtopic=55777&view=findpost&p=1499977).+ restored collision with dead bodies (toggle with define DEAD_BODY_COLLISION). Thanks to malandrinus.
* [`713a513`](../commit/713a513e9ee45ea0230f00ef5f89f61b05b8fd26)Script callbacks (examples in bind_stalker.script).+ key_press.+ key_release (disabled in Common/Config.hpp).+ key_hold (disabled in Common/Config.hpp).+ mouse_move (disabled in Common/Config.hpp).+ move_wheel.+ item_to_ruck.+ item_to_belt.+ item_to_slot.Misc:.+ first person death (disabled in Common/Config.hpp).
* [`e3b1bf5`](../commit/e3b1bf5b576309b22611e638847300b3b2a7854b)Forgot to remove TinyXML.
* [`9b93956`](../commit/9b93956ff409898823793adfe68e9e33469635fb)Solution file: move xrMisc and xrMiscMath to libs folder.
* [`10c60c2`](../commit/10c60c2b8d07f023dcf354bfe1eab3fb37f927a2)NULL and 0 replaced by nullptr.IC, inline and etc removed where they're not needed.
* [`a3b0375`](../commit/a3b0375916b402def28c5c7454bf70912ca37d9a)Remove old outdated plugins solution file.
* [`2136d98`](../commit/2136d9885754f48b32aec7d0b8ed0d4875c4bce9)Move src/Externals to Externals..
* [`53b0f96`](../commit/53b0f96847dbb6fd072eb8faa4b6634876715ab3)Moved Externals from src.Preparation for merging tamlin's commit.
* [`7d29e2f`](../commit/7d29e2fdd2438f0165feda1e951257d1342e8056)xrCore/_flags.h - pragma once, make possible to compile stand-alone, remove pointless IC macro..
* [`bd31055`](../commit/bd3105504c3fe05dad2659e56e05f262bf637875)ALife hit-stuff const-correctness. Moved bloating function g_tfString2HitType() to source file..
* [`2fc32b2`](../commit/2fc32b2c59bc5f683e03b61a423f1d89667973b1)Moved a bunch of CALifeSimulatorBase member functions to not-inline for DEBUG builds to reduce macro-expansion bloat..
* [`8399442`](../commit/83994423f7cdb36236e9ad02f72f7cee13792f9f)Remove dependency on the removed XRAY_15X_LIBS env. var. from MAX_Export60 project for 'Mixed' build..
* [`18066a6`](../commit/18066a6169cdcc8c0779f5080965fbdcf85dc8b0)Remove erroneous dependency from Visual Studio solution..
* [`afa9869`](../commit/afa98698c59f50cbf022e3ccc28aa44df29395b0)Removed xrCore mk_pair.
* [`8bc6bf8`](../commit/8bc6bf8bf02c91d488ccaef4df323ef47dd8f196)Remove STATIC_CHECK macro.
* [`82212e4`](../commit/82212e4ffa85946e52a406ac3655633d8cd912fa)Remove references to library directories that no longer exist..These are now automatically compiled into the lib and bin directories..
* [`1b5ce50`](../commit/1b5ce50c1701a108a26a67ed5fee159ca3ebd9ea)Move xrSound library inputs to project file..Except Borland ones.
* [`e36edf4`](../commit/e36edf4ae6a2b908f8fc3bf4c9f734baa835bf08)Break code moved back to raii_guard().
* [`b9da0e9`](../commit/b9da0e9207c845a2fc286700894247d325f754b0)Returned type changed from LPCSTR to void since these lua-functions does not return any value. + it now crash since i removed dangerous [nil to char*] conversion in luabind..
* [`3724022`](../commit/372402291f6fe00b86a0d03005a6ae3f1d9378f6)CBulletManager::test_callback: move object verification to much earlier in method.
* [`4145d6c`](../commit/4145d6c74d24cad32a733db0aaad3ee671500994)CDestroyablePhysicsObject::OnChangeVisual: remove redundant check.
* [`eb35269`](../commit/eb35269e9ecee82dc08106c900f4fac168dd3b6c)ActorAnimation.cpp: Remove duplicate mstate_r1&mcLanding in condition.
* [`266f6bb`](../commit/266f6bbd2bf876d4406f392a073f6c352c71d5cb)xrRenderPC_RC1\FStaticRender_Loader.cpp: Moved vertex buffer_size declaration outside of loop.
* [`d4ff5d5`](../commit/d4ff5d5b1de9d425565c10ef6c2e3d68e20b5522)xrWeatherEditor: Remove boost::noncopyable dependency..Can be done with C++11 without depending on boost..
* [`727c8b9`](../commit/727c8b91d85e635f296ccbb23be4081e1ef4e9be)xrServerEntities/alife_space.h: Removed unneeded comment..The comment said the same thing as code..
* [`49d16a9`](../commit/49d16a95bd05f23c4c616b439c684425742c6f52)old lzo files remove.
* [`0ef9dd0`](../commit/0ef9dd08768c2a59e93bc052063b565f71b853ea)Remove glbinding dependency. #126.
* [`8868b30`](../commit/8868b304c3d82499a7808acd98981219ed4285b5)CRender: Remove automatic line debugging directive..
* [`a82eb1c`](../commit/a82eb1c869da29a032345edf31d5290aa8b13aa1)shaders: Remove line directives..Leftovers from debugging..
* [`e5125da`](../commit/e5125da5ce681510a7e9405b2d61cb4c5e119f80)Update link to precompiled libraries (moved to Google Drive)..
* [`c0926af`](../commit/c0926af9ef7d9e3a3ba7b1e59878997b9420150f)Remove xr_new templates..
* [`9a02223`](../commit/9a022238502e55c22dffd71f148502ddbcecc249)Move build id calculation to xrCore..
* [`0c84242`](../commit/0c8424209a5457947148859082fc7fe4163ddf75)Remove commented/disabled/unused code..
* [`f4df0c9`](../commit/f4df0c998c9cbd947258c5dfc6cb4cb05b90ce66)Remove GameSpy code from xrGameSpy, link GameSpy library. Close #46..
* [`4391c9f`](../commit/4391c9f76ad5472959656acc4d19e84d7b984385)Move GameSpy wrappers to xrGameSpy..
* [`7820c59`](../commit/7820c5971eee826cdcf41d0ee9c1325404f119a3)Move xrGame/gamespy/CdkeyDecode -> xrGame/CdkeyDecode..
* [`14ef214`](../commit/14ef2146a5727e75a792dd685c38fae39624d770)Move cursor clipping function to CInput..
* [`92c5bb8`](../commit/92c5bb8f5d53be1d7535940c65221b82f6b2f3ea)Clean preprocessor defs, move common defs to props..
* [`82fe59f`](../commit/82fe59f62cbf24707954ee557330218e59672187)Move compiler-specific definitions to Compiler.inl..
* [`0c54b40`](../commit/0c54b4085102cc97cf61d61494d10e5bc3350486)Move Windows-specific stuff to PlatformWindows.inl..
* [`a351b08`](../commit/a351b084bb7abf739d9c4ec623c8b310acff2d74)Move xrCore/Platform.hpp -> Common/Platform.hpp..
* [`8e21f59`](../commit/8e21f59ce47eed91e8561ab40c370b589db23171)Platform.h: Remove Borland-specific stuff..
* [`b69be81`](../commit/b69be816706f4e5e6db21beefa90bfa32591bac8)Remove deprecated memcpy/memset implementations and wrappers..
* [`86bf661`](../commit/86bf66154e298cda737a2a19958bef1995fdda9e)Remove unused strreplaceall function..
* [`4723afe`](../commit/4723afe13818fa7eb3a265e345c809a5aeacf8c1)Remove references to boost type traits. Close #96..
* [`8440c41`](../commit/8440c418553d27c4b7f01248b48612fd9741ac0f)Remove boost::noncopyable references (#96)..
* [`969544a`](../commit/969544a2988a9b81232f9b49eafe88a2674be501)Conflicts:..gitmodules.src/xrEngine/EngineAPI.cpp.src/xrEngine/x_ray.cpp.src/xrGame/xrGame.vcxproj.src/xrPhysics/ExtendedGeom.h.src/xrPhysics/MathUtils.cpp.src/xrPhysics/MathUtilsOde.h.src/xrPhysics/PHActivationShape.cpp.src/xrPhysics/PHBaseBodyEffector.h.src/xrPhysics/PHCapture.h.src/xrPhysics/PHCharacter.cpp.src/xrPhysics/PHContactBodyEffector.h.src/xrPhysics/PHDisabling.h.src/xrPhysics/PHElement.cpp.src/xrPhysics/PHFracture.cpp.src/xrPhysics/PHFracture.h.src/xrPhysics/PHInterpolation.h.src/xrPhysics/PHIsland.h.src/xrPhysics/PHJoint.h.src/xrPhysics/PHJointDestroyInfo.h.src/xrPhysics/PHMoveStorage.cpp.src/xrPhysics/Physics.cpp.src/xrPhysics/SpaceUtils.h.src/xrPhysics/dRayMotions.cpp.src/xrPhysics/dcylinder/dCylinder.h.src/xrPhysics/ode_include.h.src/xrPhysics/ph_valid_ode.h.src/xrPhysics/tri-colliderknoopc/dTriColliderCommon.h.src/xrPhysics/tri-colliderknoopc/dTriColliderMath.h.src/xrPhysics/tri-colliderknoopc/dTriList.h.src/xrPhysics/tri-colliderknoopc/dxTriList.h.src/xrPhysics/xrPhysics.cpp.src/xrPhysics/xrPhysics.vcxproj.
* [`b54aca7`](../commit/b54aca7cabdbb83db289590123a34d4408ffb8e6)Remove ManagerBuilderAllocatorConstructor..
* [`1bd9621`](../commit/1bd9621dcf9717849970e61c7fc82d9c79db0180)Remove redundant _vertex_index template parameter..
* [`d7b940d`](../commit/d7b940ddb99ae0cd668a906a76385d88b5d63879)Move ManagerBuilderAllocatorConstructor into DataStorageConstructor header..
* [`5c12997`](../commit/5c12997ac0434b494f28751790d52c2a805c3e31)Move function implementations to class definitions..
* [`c40622a`](../commit/c40622adf917dac3f77f0b6e86bbd2a551090ea7)Remove excess AStar/Dijkstra template parameters..
* [`e1fa93f`](../commit/e1fa93f3feaca8fd1ee952bf58b0474b07c39d45)Move AI navigation to xrAICore..
* [`594a0f3`](../commit/594a0f3ee0ea6eb31e314b18bb2a72813e2363c4)Move inline implementations to main hpp/cpp..
* [`1aae106`](../commit/1aae10697da39fffe990669974d69ed6609f772c)Remove redundant out_value policy..
* [`5376a2f`](../commit/5376a2f21c2987865ef791bfee99dfb3c26775b4)gulag_general.script: remove mistyped backslash..New luajit treats it as invalid escape sequence and causes crash..
* [`c7c3cbb`](../commit/c7c3cbbdcc142bd228765b7cbe7767f682d83819)Remove redundant includes..
* [`bdfdf1a`](../commit/bdfdf1ab3a18623a1b076222a857f450effd4186)xrRenderDX10: Move dx10MinMaxSMBlender to xrRenderDX10..
* [`a6f34da`](../commit/a6f34dac5d6028e2af3fcb39dc5d2f49454fab18)xrCore: Removed unused lzo sources..
* [`16a2e39`](../commit/16a2e39e598c7dbff50550cc71f8ff29cc76e36f)xrRenderPC_GL: Remove missing files..
* [`b6e34b1`](../commit/b6e34b11efed0649efa6dffa9160767d8f40a53a)g_appLoaded removed in favor of pApp->IsLoaded()..
* [`13d875c`](../commit/13d875cad8af44f563afd4cb62e0e5459244dfe9)glR_Backend_Runtime: Move framebuffer and program pipeline to HW..Also provide more modern clear functions..
* [`e1013f4`](../commit/e1013f466e7efba466726fad48dfdf1fcc3e3f90)Move luajit and luabind include paths to Common.props..
* [`6927faa`](../commit/6927faaca31d8c9128cca928090660e652519ca8)xrPhysics: remove redundant linker dependencies..
* [`60c4c19`](../commit/60c4c191b40dad8d5e893433a495ed8813019e4a)xrXMLParser: remove redundant references..
* [`188dc25`](../commit/188dc25974a05fa9dbc6c91521754d049978a7d8)xrCore: remove redundant xrAPI dependency..
* [`bc75e4d`](../commit/bc75e4d9b0ab7ba67fd958324572b1033a69275b)Remove luabind and luajit projects from solution..
* [`9c0fb6d`](../commit/9c0fb6d06570dba16411a79c061f2e4cdf8d5f21)xrRender: Move Light_Render_Direct to a common folder..Implementations are identical between generations..
* [`23fd8da`](../commit/23fd8da0d2c96e5b1f98d667bc856d8fb8884f3e)Move all dependencies to the Externals folder..
* [`11bf6f1`](../commit/11bf6f1a0e22ec33c5b6235def660878765fb21e)Move all dependencies to the 3rd party folder..
* [`d7aff22`](../commit/d7aff220edd6b1956d10a553991f2c724b4ca43c)xrScriptEngine: remove GlobalEnv.ScriptEngine dependency..
* [`d33f8d2`](../commit/d33f8d2670b1d3cf5bda4175e2a560ecf2b9e5f4)Remove redundant malloc.h inclusion..
* [`4410adb`](../commit/4410adba1261c225933207a12b38b60cf72e1c5a)CGameObject: move CScriptBinder from inherited classes to protected members..
* [`4bac13b`](../commit/4bac13b190d3e6039d3394e74c970d45315d083f)xrCore/FMesh.cpp: Removed commented-out code and unused include..
* [`2ad0218`](../commit/2ad02185eb5ddcfcde8e48a2bbc3d32c3695bed5)xrCore/LocatorAPI.cpp: Removed useless comment in Russian..
* [`c955da6`](../commit/c955da6527b066905d1e544938adbd112da59910)Remove DLL_Pure type alias..
* [`676b645`](../commit/676b645d35148085d5c73170881d8d25dbf5e9f9)DLL_Pure: move data to FactoryObjectBase, introduce interface IFactoryObject..
* [`1238327`](../commit/1238327338f788b750e1139d67fbfd741738b171)Remove launcher related code..
* [`24130eb`](../commit/24130eb470eb075766f562db738fa01db676f555)Remove virtual memory size check..
* [`706fce4`](../commit/706fce443a587cad7ee5728f372af6e4d4729a7f)Remove securom stuff..
* [`e08653c`](../commit/e08653c4cf0f17fb14c3eb146ba7cd382451bb3f)IRenderable: move data to RenderableBase..
* [`0993c10`](../commit/0993c102c9594eff68d6b44a0d40ef862a390179)utils/mp_screenshots_info/pch.h: Removed unneeded includes..
* [`41cb04a`](../commit/41cb04adcbfba473311517cf70e61b169ba4624a)xrEngine/Environment.cpp: Removed unneeded include..
* [`4ba953d`](../commit/4ba953da162fdb9b1cd615e177cbd92ee8b2f9f3)ISheduled: move data to ScheduledBase..
* [`8e77ee9`](../commit/8e77ee9efb013a7b9ef642f13f5d761da18dd903)ISpatial: move data to SpatialBase..
* [`0a8247b`](../commit/0a8247bfd0bfc6e29a89971f455f4143a0fc699f)xrEngine/IGame_Level.h: Removed unused templates..
* [`e87cb0d`](../commit/e87cb0d687ed9c57bbd1128451a2521eb1e33418)xrEngine: Removed d3d9.h dependency..Author: Jules Blok <jules.blok@gmail.com>.Author: Alexandr Akulich <akulichalexander@gmail.com>.Based on commit 46c36e6 from Armada651/xray repository..
* [`cc3644d`](../commit/cc3644d64c294de03157b8ff453b13d37cfd2573)xrEngine/CRenderDevice: Removed D3DXMatrixInverse dependency..
* [`c738d70`](../commit/c738d70b33781400a69f07193fd918529edca56f)xrEngine/Environment: Removed unused get_ref_count() function..Based on commit 46c36e6 from Armada651/xray repository..
* [`ae1c952`](../commit/ae1c95202715af52cdd0a6d0b951ed6bde8fadeb)Remove redundant MultipacketSender constructor..
* [`cb5f91b`](../commit/cb5f91b3768f42972fb536f7d46059a5296d7fb7)xrGame: remove nonexistent files from project..
* [`5f87b29`](../commit/5f87b298e74251eab6d87f30d31275dd9db65cb6)_quaternion: Remove linkage attribute..
* [`d3dc452`](../commit/d3dc4527f74acab67ea6d09a12eb5179a6870790)xrCore/Xr_ini: Removed an outdated comment in Russian..
* [`60ae9dd`](../commit/60ae9ddea2033161e37deb3fceb2ee34801e6742)xrCore/Xr_ini: Removed unneeded include..
* [`d942558`](../commit/d942558a8cee206f1d38f63ad27d273e6de8ff3f)xrCore/Core: More compiler-dependent code moved to platform header..xrCDB/xrCDB.h: Removed own ALIGN definition..
* [`e05b5fd`](../commit/e05b5fd356b6554fe8850ff1859768db771ddf2f)xrCore: Inline control moved to platform-dependent code..
* [`2411c63`](../commit/2411c63c6a61656dded05899d5318b3558d12e37)Remove crypto.dll from xrbinup..
* [`6ff0720`](../commit/6ff0720400c0ee1a33d3c5dc0dd1c4cd693970f0)Move level structure definitions to common headers..
* [`68ccea9`](../commit/68ccea9a3b91e096aff7f36dce7582e7c6655ce8)Delete removed sources from xrGame project..
* [`27d88d9`](../commit/27d88d9b97f273eed2bd29deb74493c1dd378292)Remove obsolete linker dependencies. Close #32..
* [`7ae37de`](../commit/7ae37de4a3e8875fe960b4fdf0e8c30d026d55a6)Move script engine code to xrScriptEngine..
* [`8bfcc3b`](../commit/8bfcc3b7bedda15747eea4d3c117c02820d15ec4)Remove obsolete comments..
* [`c1b1eac`](../commit/c1b1eac14d4eb0e5be5dbee6a7d08099bf2cff28)Remove xrCPU_Pipe from xrbinup script..
* [`c55786c`](../commit/c55786c02a3386382034d9741dffa3ec8a90e2f3)Move associative_vector and MbHelpers to xrCore..
* [`27abe17`](../commit/27abe172556928ee4327239ab22cf442df3fdd8b)Move cdecl_cast.hpp to xrCore..
* [`1507443`](../commit/15074435f03b9b3262f43be91e6d2a67b9809703)Move _d3d_extensions.h to Common..
* [`7cbbd13`](../commit/7cbbd13570e030c13fb14e2f345038a6fa1e3a60)Refactor and move TGA saver to xrCore..
* [`79cdea1`](../commit/79cdea19a0e745c5b8d3e45702f31bec458dfa93)Remove commented includes..
* [`32a7801`](../commit/32a7801c4a7662c12af0a0ae403dfbd6199265cc)Move common LC UI to xrUtil (xrLCUtil)..
* [`7a05d41`](../commit/7a05d41b76d5b3965b188bae1aa5052ef5c0ec6a)Move CThread and CThreadManager to new xrUtil library..
* [`ec1c19a`](../commit/ec1c19a5de2d19678aee6a0806806a2bf3e71171)Removed *really* useless functions from xD3D9-Null.
* [`98aef2a`](../commit/98aef2a7ee630b33ecdb2395f3631db22e112f37)Remove deprecated field..
* [`72423af`](../commit/72423af4130f9ed9610da5878f25f036d7f8d68b)Remove duplicated code..
* [`98f570b`](../commit/98f570b7ad01b818558ed7194763f47943d30fe2)Remove 'Mixed platforms' and 'Any CPU' platforms..
* [`f6c7adb`](../commit/f6c7adba5ed9b1a2a38d4069c9f5dba646d8763f)Move Core class into XRay::ManagedApi::Core namespace..
* [`9574fe8`](../commit/9574fe8178516c17f40fa49f8b9307d8655c1037)Remove PPEditor .ddp files..
* [`be10273`](../commit/be102732b1d6933c4d0f272b5d25a9bc7505b1fc)Remove deprecated logging..
* [`7dbd091`](../commit/7dbd0915b56fc9de8faf63020d8c40353fc27436)Move done tasks to task_history.txt.
* [`5b955c1`](../commit/5b955c1cbd1e6d490bdfceae9592c6a7d9b93cf2)Move doc/design/tasks.txt -> doc/design/task_list.txt, update related files..
* [`089a5f2`](../commit/089a5f2507c7c33722971daf570248697f4914fa)Remove old readme..
* [`1067c29`](../commit/1067c2947bf7e2889f164df5fff592dcf98004e6)Remove mercurial stuff..
* [`6eadb57`](../commit/6eadb57c2b59c0b1d8ba4f4c396bab1eca39eaaf)Remove _GPA_ENABLED define (should be in project settings)..
* [`680b83a`](../commit/680b83a5d4f96ecb19faae107b5d094e215f0837)Move sources to /src/engine..
* [`96044f5`](../commit/96044f5c1a5fd65e9bab423bc834b5c218d83428)Grass shadows removed for clean code.
