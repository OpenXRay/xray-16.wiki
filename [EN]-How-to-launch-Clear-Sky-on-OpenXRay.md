### Installation
1. Install OpenXRay as usual, according to this instruction: : [`How to install and play`](https://github.com/OpenXRay/xray-16/wiki/[EN]-How-to-install-and-play)
2. Open `gamedata` folder and remove all it's contents (but not the folder itself)
3. Download [`gamedata.zip`](https://github.com/OpenXRay/xray-16/files/3145212/gamedata.zip)
4. Unpack archive contents to `gamedata` folder

### Launch
- For now, only static R1 and OpenGL renderers are supported.

You need to launch the game with `-r1` or `-gl` command line keys or manually replace `renderer renderer_r*` value in your `user.ltx`

### Notes
- Don't open settings or network game folder.

### Crashes and how to solve them
```
[error] Expression    : height > 0
[error] Function      : CUIScrollBar::InitScrollBar
[error] File          : f:\xray-16\src\xruicore\scrollbar\uiscrollbar.cpp
[error] Line          : 47
[error] Description   : assertion failed
```
You need to launch the game with `-show_error_window` command line key and press `Continue` when window with this message above appear.

```
[error] Expression    : <no expression>
[error] Function      : handler_base 
[error] File          : f:\xray-16\src\xrCore\xrDebug.cpp
[error] Line          : 855
[error] Description   : segmentation fault
```
This crash happens on Linux-build of the engine. Solution is not found.
