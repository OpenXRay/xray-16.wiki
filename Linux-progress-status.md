### !!! Main fork where the Linux port happens: https://github.com/q4a/xray-16/ !!! 
## If you want to participate in the Linux port, please look in the fork above !!!
Current Linux port step:
- [x] ~~_Project is not compileable._~~
- [x] ~~Project is compileable but doesn't run.~~
- [x] **Project runs, but doesn't work properly**.
- [ ] Project runs properly, but slow.
- [ ] Project runs fast and has no bugs, but nobody needs it (Linux gamers is about 1%)

Libraries unbundling status:
- [x] LuaBind (Use custom version for initial port)
- [x] LuaJit [#33](https://github.com/OpenXRay/xray-16/issues/33)
- [ ] TinyXML [#43](https://github.com/OpenXRay/xray-16/issues/43)
- [x] ODE [#44](https://github.com/OpenXRay/xray-16/issues/44) (Use custom version for initial port)
- [x] OpenAL [#45](https://github.com/OpenXRay/xray-16/issues/45)(Now use system library, probably not needed)
- [ ] GameSpy [#46](https://github.com/OpenXRay/xray-16/issues/46) (can be disabled for Linux?)
- [x] Lzo [#47](https://github.com/OpenXRay/xray-16/issues/47)
- [ ] PPM [#48](https://github.com/OpenXRay/xray-16/issues/48)
- [x] OpenSSL

Linux port status:
- [x] Use CMake as build system [#21](https://github.com/OpenXRay/xray-16/issues/21)
  - [ ] Linux build (WIP, now can run game binary)
    - [x] Fix Cryptopp usage
- [ ] Deal with mangled name of loadable procedures (make them pure C functions?) [example](https://github.com/Kaffeine/xray-16/blob/dev/src/xrScriptEngine/script_engine.cpp#L828)
- [x] Remove dll suffix from module names [#78](https://github.com/OpenXRay/xray-16/issues/78)
- [ ] Port command line arguments processing from win32 GetCommandLine() to main(argc,argv).

- [x] xrCore
  - [X] Locator
    - [X] Fix everything being lowered
    - [X] Decide on forward <-> backward slashes. Note, that game resources also have paths.
    - [ ] Introduce DirectoryLookup API (WIP)
    - [ ] Implement the API for posix.
  - [x] VFS
    - [x] Files mapping
  - [x] xrIni
  - [x] Introduce module lookup abstraction
    - [x] ~~Add XRay:: LoadLibrary/UnloadLibrary/GetProcAddress methods~~
    - [x] Add XRay::Module class to automatically load and unload modules
  - [ ] Memory 
    - [x] Alloc/Free (Now we are using crossplatform TBB)
    - [x] Pool
    - [ ] Usage info
  - [x] CPU
    - [x] Detection (via SDL2)
    - [ ] Math
  - [x] Debug
    - [x] Log
    - [x] xrDebug
    - [x] StackTrace (optional, not required for the initial port)
  - [x] Strings
    - [x] xrString
    - [x] xrTrims
  - [x] Animation
  - [x] Containers
  - [x] Crypto
  - [x] Media
  - [x] PostProcess
  - [x] Text
  - [x] Threading
    - [x] Lock
    - [x] Event
    - [x] Trivial Threads API
  - [ ] LZO Wrapper
  - [ ] PPMd (done, except custom locks. Probably can be ported to xrCore/Threading/Lock)
  - [x] xrXMLParser (Should be easy enough)
- [x] xrEngine (see [src/xrEngine/CMakeLists.txt](https://github.com/Kaffeine/xray-16/blob/linux/src/xrEngine/CMakeLists.txt) for per-file build status)
  - [x] SDL backend for Input system
  - [x] SDL backend for Window system
- [x] xr_3da (Actual executable file)

- [ ] xrRender
  - [ ] Replace D3dUtils by glm (https://glm.g-truc.net)
  - [x] Add OpenGL render (Branch at https://github.com/Armada651/xray-16/commits/opengl)
    - [ ] Actual port

- [x] xrAICore
- [x] xrCDB
- [x] xrGame
- [ ] xrGameSpy
- [ ] xrNetServer
  - [ ] Replace outdated DirectPlay
- [x] xrParticles
- [x] xrPhysics
- [x] xrScriptEngine
- [x] xrSound (OpenAL soft seems to fit all requirements, but we need to make EAX an optional dependency [#83](https://github.com/OpenXRay/xray-16/issues/83)