### Instalace
1. Instalujte OpenXRay běžným způsobem podle následujících instrukcí: [`Pokyny pro instalaci a spuštení hry`](https://github.com/OpenXRay/xray-16/wiki/%5BCZ%5D-Pokyny-pro-instalaci-a-spu%C5%A1t%C4%9Bn%C3%AD-hry)
2. Pokud máte cokoliv ve složce `gamedata`, kde máte nainstalovanou hru, vše vymažte (adresář ponechejte, případně vytvořte)
3. Stáhněte [`gamedata.zip`](https://github.com/OpenXRay/xray-16/files/3145212/gamedata.zip)
4. Rozbalte archiv a překopírujte obsah do složky `gamedata`

### Upozornění
- V současné době funguje pouze R1 a OpenGL renderer. Ostatní zatím nejsou podporovány.

### Pády hry a jak je řešit
```
[error] Expression    : height > 0
[error] Function      : CUIScrollBar::InitScrollBar
[error] File          : f:\xray-16\src\xruicore\scrollbar\uiscrollbar.cpp
[error] Line          : 47
[error] Description   : assertion failed
```
Musíte spustit hru s parametrem `-show_error_window` a kliknout na `Continue` pokud se objeví okno se zprávou.