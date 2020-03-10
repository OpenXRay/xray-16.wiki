### Instalacja
1. Zainstaluj OpenXRay, korzystając z instrukcji: [`Jak zainstalować i grać`](https://github.com/OpenXRay/xray-16/wiki/[EN]-How-to-install-and-play)
2. Otwórz folder gamedata i usuń całą jego zawartość (ale nie sam folder)
3. Pobierz [gamedata.zip](https://github.com/OpenXRay/xray-16/files/4313569/gamedata.zip)
4. Wypakuj zawartość archiwum do folderu gamedata

### Wyloty i jak je naprawić
```
[error] Expression    : height > 0
[error] Function      : CUIScrollBar::InitScrollBar
[error] File          : f:\xray-16\src\xruicore\scrollbar\uiscrollbar.cpp
[error] Line          : 47
[error] Description   : assertion failed
```
Musisz uruchomić grę z parametrem `-show_error_window i nacisnąć` "Continue" kiedy pojawi się okno z powyższym komunikatem.