### Instalacja
1. Zainstaluj OpenXRay zwyczajnie, korzystając z instrukcji: [`Jak zainstalować i grać`](https://github.com/OpenXRay/xray-16/wiki/[EN]-How-to-install-and-play)
2. Otwórz folder gamedata i usuń całą jego zawartość (ale nie sam folder)
3. Pobierz [gamedata.zip](https://github.com/OpenXRay/xray-16/files/3145212/gamedata.zip)
4. Wypakuj zawartość archiwum do folderu gamedata


### Uwagi
- Na tę chwilę wspierane są tylko renderery R1 i OpenGL.

### Wyloty i jak je naprawić
```
[error] Expression    : height > 0
[error] Function      : CUIScrollBar::InitScrollBar
[error] File          : f:\xray-16\src\xruicore\scrollbar\uiscrollbar.cpp
[error] Line          : 47
[error] Description   : assertion failed
```
Musisz uruchomić grę z parametrem `-show_error_window i nacisnąć` "Continue" kiedy pojawi się okno z powyższym komunikatem.