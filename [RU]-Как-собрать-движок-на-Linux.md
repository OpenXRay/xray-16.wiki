### статья по сборке движка от 14.09.2019.
я настоятельно рекомедую установить gcc8 и g++ 8
для ос на базе 18.04. ввиду того что программисты перешли на 8 версию.и в официально репозитарий используется именно 8 версия gcc.  
 
## первый 1.
### установка зависимостей для компилятора. установка с терминала 
* `sudo apt install git cmake libglew-dev libfreeimage-dev liblockfile-dev libopenal-dev libtbb-dev libcrypto++-dev libpugixml-dev libogg-dev libtheora-dev libvorbis-dev libsdl2-dev liblzo2-dev libjpeg-dev libncurses5-dev libreadline-dev gcc g++ libfreeimageplus-dev libfreeimageplus3`
* затем клонируем репозиторий в любой папке `git clone https://github.com/OpenXRay/xray-16.git --recurse-submodules`
* далее заходим внутрь локального репозитария и создаем папку `bin` 
в терминале будет проще `cd xray-16 && mkdir bin && cd bin`
* сборка `cmake ..`
* и компиляция `make -jx`  _х обозначает число ядер участвующих в компиляций в моем случае `make -j4`_ в зависимости от вашего процессора.

если у вас все завершилось без ошибок то можно продолжать !

## этап 2
###  дальше выбор зависит от вас . собрать deb пакет и установить. Или установить в ручную.
1.  собрать деб пакет `make package` и его установка `sudo dpkg -i openxray_1.6.02_amd64.deb` и сделать первый запуск для проверки устаноки движка в консоли делаем пробный запуск обязательно !`xr_3da`  и увидите окно с ошибкой движка **переходим к этапу 3**!

2.    Или установить в ручную. в консоли `make DESTDIR=~./openxray_binlinux install` . будет создана папка   `openxray_binlinux ` в ней папка usr .в ней будут еще три папки:` share, games, lib` их надо переместить в папку `/usr/`  .   в консоли делаем пробный запуск обязательно! `xr_3da` и увидите окно с ошибкой движка  **переходим к этапу 3**!

3. ### самый лучший вариант при помощи `sudo make install` **переходим к этапу 3**

4. портативный вариант еще не тестированный лично мною.


## этап 3
ресурсы игры надо положить в папку `~/.local/share/GSC/SCOP/`

запускаем игру консоли `xr_3da` и радумся жизни)

частые ошибки при компиляций . 
* .  ошибка версий gcc kde neon . исправить в файле CMakeLists.txt строку `CMAKE_CXX_COMPILER_VERSION VERSION_LESS 8.0.0` на свой gcc к примеру `CMAKE_CXX_COMPILER_VERSION VERSION_LESS 7.4.0`если вас gcc 7
* ошибка версий cmake тоже самое как с gcc. но исправить на минимум `cmake_minimum_required(VERSION 2.8)`








