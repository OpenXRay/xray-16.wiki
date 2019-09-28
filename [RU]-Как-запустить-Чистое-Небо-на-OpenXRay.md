### Установка
1. Установить движок как обычно, согласно данной инструкции: [`Как установить и играть`](https://github.com/OpenXRay/xray-16/wiki/%5BRU%5D-Как-установить-и-играть)
2. Открыть папку `gamedata` и удалить всё её содержимое (но не саму папку)
3. Скачать архив [`gamedata.zip`](https://github.com/OpenXRay/xray-16/files/3145212/gamedata.zip)
4. Распаковать содержимое архива в папку `gamedata`

### Запуск
- На текущий момент, поддерживается работа только рендеров R1 и OpenGL.

Чтобы запустить игру, нужно запускать её с ключом командной строки `-r1` или `-gl`, либо же вы можете вручную заменить значение `renderer renderer_r*` в `user.ltx`

### Примечания
- Не рекомендуется открывать настройки или сетевую игру: произойдёт вылет.

### Вылеты и их решения
```
[error] Expression    : height > 0
[error] Function      : CUIScrollBar::InitScrollBar
[error] File          : f:\xray-16\src\xruicore\scrollbar\uiscrollbar.cpp
[error] Line          : 47
[error] Description   : assertion failed
```
Необходимо запустить игру с ключом командной строки `-show_error_window` и при появлении окна с текстом, указанным выше, нажать `Продолжить`.

```
[error] Expression    : <no expression>
[error] Function      : handler_base 
[error] File          : f:\xray-16\src\xrCore\xrDebug.cpp
[error] Line          : 855
[error] Description   : segmentation fault
```
This crash happens on Linux-build of the engine. Solution is not found.







