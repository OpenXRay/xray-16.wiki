## Завантажити
### Стабільна версія
|December 2021 RC1|||
|---|---|---|
|Версія для гравців:|[Windows 64-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.64-bit.7z)|[Windows 32-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.32-bit.7z)|
|Версія для модмейкерів:|[Windows 64-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.64-bit.7z)|[Windows 32-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.32-bit.7z)|
|Інші версії та файли|[...](https://github.com/OpenXRay/xray-16/releases/tag/1144-december-2021-rc1)||
### Тестова версія (найсвіжіша)
|Найсвіжіша збірка|||
|---|---|---|
|Версія для гравців:|[Windows 64-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.64-bit.7z)|[Windows 32-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.32-bit.7z)|
|Версія для модмейкерів:|[Windows 64-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.64-bit.7z)|[Windows 32-біт ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.32-bit.7z)|
|Інші версії та файли|[...](https://github.com/OpenXRay/xray-16/releases/tag/latest-nightly)||

##### Попередні релізи можна завантажити на сторінці [Releases](https://github.com/OpenXRay/xray-16/releases).

## Встановлення на Поклик Прип'яти
1. Завантажте бажаний архів.
2. Перейменуйте оригінальну папку `bin` на інше ім’я (наприклад, `bin_backup`).
3. Розпакуйте завантажений архів у кореневу папку гри.
4. Запустіть гру через оригінальний лаунчер `Stalker-COP.exe`.
   * Якщо з’являється помилка `OpenAL: Can't create sound device.`, встановіть OpenAL за допомогою `oalinst.exe` з архіву.
     * У нічних збірках `oalinst.exe` відсутній, бо помилка виправлена.

## Встановлення на Чисте небо
1. Завантажте бажаний архів.
2. Перейменуйте оригінальну папку `bin` на інше ім’я (наприклад, `bin_backup`).
3. Розпакуйте **лише(!) папку `bin`** з архіву у кореневу папку гри.
4. Завантажте gamedata для CS та розпакуйте його у кореневу папку гри.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/4348865/gamedata.zip) – для версії December 2021 RC1 OpenXRay.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/12452881/gamedata.zip) – для останньої нічної збірки OpenXRay.
5. Запускайте гру так, як і раніше (наприклад, через ярлик або Steam).

## Встановлення на Call of Chernobyl
1. Завантажте останню нічну збірку (підтримка COC є лише у нічних збірках).
2. Перейменуйте оригінальну папку `bin` на інше ім’я (наприклад, `bin_backup`).
3. Розпакуйте **лише(!) папку `bin`** з архіву у кореневу папку гри.
4. Завантажте gamedata для COC та розпакуйте його у кореневу папку гри.
    * [gamedata.zip ![](download.png)](https://github.com/user-attachments/files/19356418/gamedata.zip)
5. Запустіть гру через оригінальний лаунчер `Stalker-COC.exe`.

## Встановлення разом з модами
OpenXRay сумісний з більшістю оригінальних модів для COP, але є кілька зауважень:
- Сумісність з модами, що використовують модифікований рушій, не гарантована (OpenXRay сам є модифікованим рушієм, тож сумісність з іншими рушіями неможлива).
- Рушій менш терпимий до помилок у модах, тому може аварійно завершувати роботу або навіть не запускатись там, де оригінальний X-Ray ігнорував би помилки (що може спричинити дивні баги або пошкодження збережень). Планується повернути сумісність з оригінальним рушієм ігноруючи деякі помилки у версії рушія для гравця.

Покрокова інструкція:
1. Завантажте потрібний архів.
2. Перейменуйте оригінальну папку `bin` на інше ім’я (наприклад, `bin_backup`).
3. Встановіть мод.
4. Розпакуйте **лише(!) папку `bin`** з архіву OpenXRay у кореневу папку гри.
