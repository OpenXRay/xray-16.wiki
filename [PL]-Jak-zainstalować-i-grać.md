## Pzeczytaj uważnie instrukcje o systemie nazywania wersji:

## System nazywania wersji
Archiwa silnika są pakowane przy użyciu specjalnego systemu służącego do określania celu i architektury kompilacji

Istnieje sześć konfiguracji: Dx86, Dx64, Mx86, Mx64, Rx86, Rx64;

Są nazwane przy użyciu szablonu **Y**x**ZZ**, gdzie:
* **Y** – litera oznaczająca konfigurację;
* **ZZ** – dwie liczby oznaczają architekturę.

Istnieją trzy konfiguracje:
* _D – Debug; Specjalna wersja do debugowania przeznaczona wyłącznie dla programistów silników._
* M – Mixed; Konstrukcja debugowania gry przeznaczona dla twórców mody. _(zawiera zaawansowane możliwości debugowania procesu gry)_
* **R – Release; Wersja do wydania gry przeznaczona dla graczy.** _(najprawdopodobniej to jest to, czego potrzebujesz)_

I dwie architektury::
* x86 – kompilacja 32-bitowa
* x64 – 64-bitowa kompilacja

**Standardowe archiwa gier są nazywane jako `OpenXRay.YxZZ.7z` i przeznaczone dla graczy.** _(najprawdopodobniej tego właśnie potrzebujesz)_

_Archiwa z symbolami debugowania są nazywane jako `Symbols.YxZZ.7z` (potrzebne tylko programistom)_

## Pobieranie
**Wersje stabilne i wydania są zawarte w zakładce [Releases](https://github.com/OpenXRay/xray-16/releases).**

_Możesz pobrać najnowszą kompilację z ostatniego zatwierdzenia na [AppVeyor](https://ci.appveyor.com/project/OpenXRay/xray-16). (używaj ich tylko w razie potrzeby)_

## Instalacja
**Upewnij się, że masz zainstalowany  Microsoft Visual C++ 2019 Redistributable** (x86 lub x64 w zależności od wybranej wersji)
1. Pobierz archiwum, które chcesz.
2. Usuń oryginalny folder `bin` (kopia zapasowa przed usunięciem)
3. Wyodrębnij archiwum do folderu głównego gry
4. Uruchom grę za pomocą oryginalnego programu uruchamiającego `Stalker-COP.exe`
   * Jeśli masz problemy z OpenAL, zainstaluj go przy pomocy `oalinst.exe`