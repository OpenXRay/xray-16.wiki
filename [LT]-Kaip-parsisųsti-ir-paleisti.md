## Prašome perskaityti tekstą apie laidų vadinimo sistemą:

## Laidų vadinimo sistema
Šio variklio duomenys yra supakuoti naudojant specialią sistemą, pagal kurią nustatoma kam skirta ir kokia architektūra naudojama variklyje.

Yra šešios konfiguracijos: Dx86, Dx64, Mx86, Mx64, Rx86, Rx64;

Jų pavadinimai sudaryti pagal **Y**x**ZZ** schemą, kurioje:
* **Y** – apibrežia konfiguraciją;
* **ZZ** – du skaičiukai nurodantys panaudotą architektūrą.

Yra trys konfiguracijos:

* _D – Debug; Skirta tik variklio kurėjams._
* M – Mixed; Versija skirtas modifikacijų kūrėjams. _(turi pažangius įrankius klaidų taisymui)_
* **R – Release; Versija skirta žaidėjams.** _(Tikriausiai šio pasirinkimo ir ieškote)_

Ir dvi architektūros:
* x86 – 32-bitų 
* x64 – 64-bitų 

**Žaidėjams skirti žaidimo duomenys yra pavadinti `OpenXRay.YxZZ.7z`** _(Vėlgi, tikriausiai šio pasirinkimo ir ieškote)_

_Duomenys su pavadinimu "Symbols.YxZZ.7z" skirti kurėjams._

## Kaip parsiųsti
**Stabilias bei bandomas laidas galima parsisiųsti iš [Releases](https://github.com/OpenXRay/xray-16/releases).**

_Naujausią laidą galima parsisiųsti iš [AppVeyor](https://ci.appveyor.com/project/OpenXRay/xray-16). (Nepatariama šios naudot, nebent turite labai gerą priežastį)_

## Instaliacija
**Įsitikinkite, kad turite iš anksto suinstaliavę `Microsoft Visual C++ 2017 Redistributable`** (x86 arba x64, priklausomai nuo variklio konfiguracijos)
1. Nusikraukite pasirinktus duomenis
2. Ištrinkite aplanką `bin` (patariama sukurti kopiją prieš ištrinant)
3. Įdėkite duomenis į žaidimo aplanką
4. Paleiskite žaidimą naudojant originalų paleidėją `Stalker-COP.exe`
   4.1. Jeigu "OpenAL" kelia problemas, suinstaliuokite naudojant `oalinst.exe`