## Download
### Stable version
|December 2020 Preview|||
|---|---|---|
|Version for players:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Rx64.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Rx86.7z)|
|Version for modmakers:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Mx64.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Mx86.7z)|
|Other versions|[...](https://github.com/OpenXRay/xray-16/releases/tag/822-december-preview)||
### Release candidate
|December 2021 RC1|||
|---|---|---|
|Version for players:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.32-bit.7z)|
|Version for modmakers:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.32-bit.7z)|
|Other versions and files|[...](https://github.com/OpenXRay/xray-16/releases/tag/1144-december-2021-rc1)||
### Nightly
|Latest build|||
|---|---|---|
|Version for players:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.32-bit.7z)|
|Version for modmakers:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.32-bit.7z)|
|Other versions and files|[...](https://github.com/OpenXRay/xray-16/releases/tag/latest-nightly)||

<details>
  <summary>Build versions explanations</summary>

> Archives are named like `OpenXRay.Release Master Gold 64-bit.7z`
>
> The first word denotes the content, `Release Master Gold` is a configuration of the build and `64-bit` is an architecture.
> ***
> There are three types of content:
> * **OpenXRay – standard game archive with the engine. This is what players should download.**
> * Utils – archive that contain utilities for modding, like level compilers, build packagers, etc.
> * _Symbols – this is needed only for engine developers. Contains debug symbols._
>
> There are four configurations:
>
> * _Debug – special debugging build intended for engine developers only._
> * Mixed – unoptimized build intended for modmakers and engine developers for testing purposes. Includes even more debug functionality than Release.
> * Release – performance optimized build, which includes advanced capabilities for debugging the game process. Intended for modmakers.
> * **Release Master Gold – final release build with maximum optimizations for performance, intended for players.**
>
> And architectures don't need any explanations I guess.
</details>

##### Previous releases can be downloaded on the [Releases](https://github.com/OpenXRay/xray-16/releases) page.
_You can get the latest builds on [AppVeyor](https://ci.appveyor.com/project/OpenXRay/xray-16) or [GitHub Actions](https://github.com/OpenXRay/xray-16/actions). (the latter requires authorization)_

## Installation on Call of Pripyat
1. Download archive that you want
2. Rename original `bin` folder to some other name. (for example, `bin_backup`)
3. Extract the archive to the game root folder
    1. If you install on top of mods, it's recommended to only extract `bin` folder.
4. Launch the game using original launcher `Stalker-COP.exe`
   * If you have problems with OpenAL install it using `oalinst.exe`

## Installation on Clear Sky
1. Download archive that you want
2. Rename original `bin` folder to some other name. (for example, `bin_backup`)
3. Extract `bin` folder (only) from the archive to the game root folder.
4. Download gamedata for CS and extract it to the game root folder.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/4348865/gamedata.zip) – if you use 2020-2021th releases of OpenXRay 
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/12452881/gamedata.zip) – if you use use latest nightly build of OpenXRay
