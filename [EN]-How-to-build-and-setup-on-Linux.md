## How to build and setup OpenXRay on Linux

Make sure you are using S.T.A.L.K.E.R.: Call Of Pripyat 1.6.02 and your system contains the following packages:
git, cmake, GLEW, FreeImage, FreeImagePlus, Lockfile, OpenAL, TBB, Crypto++, Theora, Ogg, SDL2, LZO, Jpeg.

To install software above in **Debian** and **Ubuntu** derivatives just run the command:

```
sudo apt install git cmake libglew-dev libfreeimage-dev libfreeimageplus-dev liblockfile-dev libopenal-dev libtbb-dev libcrypto++-dev libogg-dev libtheora-dev libvorbis-dev libsdl2-dev liblzo2-dev libjpeg-dev libreadline-dev
```

In case you are **Fedora** user:
```
sudo dnf install git cmake glew-devel freeimage-devel freeimage-plus-devel liblockfile-devel openal-devel tbb-devel cryptopp-devel libogg-devel libtheora-devel libvorbis-devel SDL2-devel lzo-devel libjpeg-turbo-devel readline-devel
```
Next clone the repo with its submodules:
```
git clone https://github.com/OpenXRay/xray-16.git --recursive
```
After the cloning is complete, the xray-16 directory should appear in the directory you invoked command above.
Next it is needed to create directory for binary output and navigate there:
```
cd xray-16 && mkdir bin && cd bin
```
Please pay attention to the errors in next stage. Since they can occur in case of absence of any components.
So, prepare your source to be compiled with:
```
cmake ..
```
You can customize build passing arguments to cmake.
To enable debugging:
```
cmake .. -DCMAKE_BUILD_TYPE = RelWithDebInfo # The string with the debug flag is no longer supported
```
To use clang:
```
CC=clang CXX=clang++ cmake ..
```
To include all optimizations for your machine:
```
CFLAGS="-march=native" CXXFLAGS="-march=native" cmake ..
```
Finally
```
make -jX
```
Where X your processor's number of cores
Also, to output the log and errors to different files:
```
make -jX >out.log 2>error.log
```
To use linux binaries with the game we need to create directory `bin-linux` there.
So, once compilation is done in the `xray-16/bin` directory execute the command:
```
make DESTDIR=/path/to/your/SCOP/bin-linux install
```
And the `bin-linux` directory will appear where the game is located.
Yes, `/path/to/your/SCOP` it's the path to your legal copy of  S.T.A.L.K.E.R.: Call of Pripyat,

Backup your `fsgame.ltx` in the original game folder in the form you obtained it by installing the game from Steam, GOG or license disk
Next copy `fsgame.ltx` file and the contents of `res` folder to the `/path/to/your/SCOP`.

To run the game invoke one of the following commands:
You can run the game being in `bin-linux` directory using:
```
./xr_3da.sh -fsltx ../fsgame.ltx
```
Or if you want to debug it using gdb:
```
DEBUGGER="gdb --ex=r --args" ./xr_3da.sh -fsltx ../fsgame.ltx
```

You can also create a "Shortcut" to do this, create a file `S.T.A.L.K.E.R.desktop` with the following content
```
[Desktop Entry]
Type = Application
Terminal = false
Categories = Game
# The icon should be located at ~/.local/share/icons/
Icon = stalker_cop
# Full path to working directory
Path = /path/to/your/SCOP/linux-bin
# Full path to binaries
Exec = /path/to/your/SCOP/linux-bin/xr_3da.sh -fsltx ../fsgame.ltx
Name = S.T.A.L.K.E.R.: Call of Pripyat (Powered by OpenXRay)
Comment=S.T.A.L.K.E.R.: Call of Pripyat (Powered by OpenXRay)
Comment[ru_RU]=S.T.A.L.K.E.R.: Зов Припяти (Powered by OpenXRay)
Comment[uk]=S.T.A.L.K.E.R.: Поклик Прип'яті (Powered by OpenXRay)
GenericName=Unofficial X-Ray Engine Linux port by OpenXRay team (Originally developed by GSC Game World)
GenericName[ru_RU]=Неофициальный порт игрового движка X-Ray Engine от команды OpenXRay (Оригинальный движок разработан компанией GSC Game World)
GenericName[uk]=Неофіційний порт ігрового движка X-Ray Engine від команди OpenXRay (Оригінальний движок розроблений компанією GSC Game World)
```

and place to to `~/.local/share/applications`.

Observe a badge with the name S.T.A.L.K.E.R in the system menu Games section

## Notes

If you are installing S.T.A.L.K.E.R: Call Pripyat using *wine*. For example if you have a CD you can invoke `wine setup.exe` to start the installation. It is recommended not to use the path with spaces, for example, you can use `c:\cop` as installation path (this will be the `~/.wine/drive_c/cop` path on your linux host machine).
If you are using Russian version, don't forget to install patch 1.6.02. You can download it from [the official page](http://cop.stalker-game.ru/?page=patches#2).
In *Steam* you can find the game in folder `{STEAM_DIR}/steamapps/common/STALKER Call of Pripyat` if you didn't override default Steam settings.

another way to install via steam:
`$ steamcmd  "+@sSteamCmdForcePlatformType windows" +login <username> +force_install_dir ~/.local/share/GSC/SCOP/ +app_update 41700 +quit`
