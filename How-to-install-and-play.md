# Build naming system
We have a special build naming system:

**Y**x**ZZ** – Dx86, Dx64, Mx86, Mx64, Rx86, Rx64.

The first letter denotes the configuration:

* _D – Debug; Special debugging build not intended for playing the game and only designed for debugging under the debugger._
* M – Mixed; Game debugging build that includes advanced capabilities for debugging the game process.
* **R – Release; Game release build, designed to play and enjoy the process =) Most likely, this is what you need.**

Next comes the letter x and the numbers denoting the platform:
* x86 – 32-bit build
* x64 – 64-bit build

**Standard game archives named as `OpenXRay.XxYY.7z` (Most likely, this is what you need)**

_Archives with debug symbols named as `Symbols.XxYY.7z` (needed only for developers)_



# Download
**Make sure you read the text about the build naming system carefully.**

Stable releases and release candidates are contained [here](https://github.com/OpenXRay/xray-16/releases).

You can get the lastest build from the latest commit on [AppVeyor](https://ci.appveyor.com/project/OpenXRay/xray-16).


# Installation
**Make sure that you have Microsoft Visual C++ 2017 Redistributable installed** (x86 or x64 depending on what build you have selected)
1. Download archive that you want
1. It's recommended to delete your original `bin` folder (backup before deleting it)
1. Extract it to game root folder
1. Launch the game using original launcher `Stalker-COP.exe`
   1. Launch oalinst.exe if you have problems with OpenAL and install it