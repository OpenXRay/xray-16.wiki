### Installation
1. Install OpenXRay as usual, according to this instruction: : [`How to install and play`](https://github.com/OpenXRay/xray-16/wiki/[EN]-How-to-install-and-play)
2. Open `gamedata` folder and remove all it's contents (but not the folder itself)
3. Download [`gamedata.zip`](https://github.com/OpenXRay/xray-16/files/3145212/gamedata.zip)
4. Unpack archive contents to `gamedata` folder

### Launch
- For now, R2 is not supported.

You need to launch the game with `-r1`, `-r3`, `-r4` or `-gl` command line keys or manually replace `renderer renderer_r*` value in your `user.ltx`

### Crashes and how to solve them
```
[error] Expression    : <no expression>
[error] Function      : handler_base 
[error] File          : f:\xray-16\src\xrCore\xrDebug.cpp
[error] Line          : 855
[error] Description   : segmentation fault
```
This crash happens on Linux-build of the engine. Solution is not found.
