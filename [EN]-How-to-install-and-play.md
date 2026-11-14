## Download
### Stable
There are currently no supported stable releases, and the old ones are too old — no bugfixes provided for them.  
**It's recommended to use nightly builds which are stable enough.**
<!--
|December 2021 RC1|||
|---|---|---|
|Version for players:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.32-bit.7z)|
|Version for modmakers:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.32-bit.7z)|
|Other versions and files|[...](https://github.com/OpenXRay/xray-16/releases/tag/1144-december-2021-rc1)||

-->

### Nightly
|Latest build|||
|---|---|---|
|Version for players:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.32-bit.7z)|
|Version for modmakers:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.32-bit.7z)|
|Other versions and files|[...](https://github.com/OpenXRay/xray-16/releases/tag/latest-nightly)||

##### Previous releases can be downloaded on the [Releases](https://github.com/OpenXRay/xray-16/releases) page.

## Installation on Call of Pripyat
1. Download the archive that you want.
2. Rename original `bin` folder to some other name (for example, `bin_backup`).
3. Extract the archive to the game root folder.
4. Launch the game using original launcher `Stalker-COP.exe`.
   * If you have `OpenAL: Can't create sound device.` error, then install OpenAL using `oalinst.exe` from the archive.
     * In nightly builds `oalinst.exe` is missing, because the error is fixed.

## Installation on Clear Sky
1. Download the archive that you want.
2. Rename original `bin` folder to some other name (for example, `bin_backup`).
3. Extract `bin` folder (**ONLY!!!**) from the archive to the game root folder.
4. Download gamedata for CS and extract it to the game root folder.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/4348865/gamedata.zip) – if you use the December 2021 RC1 release of OpenXRay.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/12452881/gamedata.zip) – if you use use the latest nightly build of OpenXRay.
5. Launch the game just how you did it before (e.g. using a shortcut or through Steam, etc.).

## Installation on Call of Chernobyl
1. Download the latest nightly build (only nightly builds have support for COC).
2. Rename original `bin` folder to some other name (for example, `bin_backup`).
3. Extract `bin` folder (**ONLY!!!**) from the archive to the game root folder.
4. Download gamedata for COC and extract it to the game root folder.
    * [gamedata.zip ![](download.png)](https://github.com/user-attachments/files/19356418/gamedata.zip)
5. Launch the game using original launcher `Stalker-COC.exe`.

## Installation for mods
OpenXRay is compatible with most original mods for COP, but there are a few things to consider:
- Compatibility with mods that use modified engine is not guaranteed (OpenXRay is a modified engine itself, so no compatibility with other engines).
- Engine is less tolerant to errors in mods, so it may crash or won't even load where original X-Ray would ignore the error (but that might lead to strange bugs or even save corruption). We plan to return compatibility with the original engine and ignore some of the errors in player's version of the engine.

Installation steps per se:
1. Download the archive that you want.
2. Rename original `bin` folder to some other name (for example, `bin_backup`).
3. Install the mod first.
4. Extract **only** the `bin` folder from the OpenXRay archive to the game root folder.

## FAQ – frequently asked questions

- **Q:** Will my old vanilla saves work?  
  **A:** No, new game is required. Vanilla saves compatibility is considered to be added in the future.
