## Скачать
### Cтабильная версия
|December 2021 RC1|||
|---|---|---|
|Версия для игроков:|[Windows 64-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.64-bit.7z)|[Windows 32-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Gold.32-bit.7z)|
|Версия для мододелов:|[Windows 64-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.64-bit.7z)|[Windows 32-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/1144-december-2021-rc1/OpenXRay.Release.32-bit.7z)|
|Другие версии и файлы|[...](https://github.com/OpenXRay/xray-16/releases/tag/1144-december-2021-rc1)||
### Тестовая версия
|Свежайшая сборка|||
|---|---|---|
|Версия для игроков:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.Master.Gold.32-bit.7z)|
|Версия для мододелов:|[Windows 64-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.64-bit.7z)|[Windows 32-bit ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/latest-nightly/OpenXRay.Release.32-bit.7z)|
|Другие версии и файлы|[...](https://github.com/OpenXRay/xray-16/releases/tag/latest-nightly)||

<details>
  <summary>Пояснение версий сборок</summary>

> Архивы именуются следующим образом: `OpenXRay.Release Master Gold 64-bit.7z`, где
>
> Первое слово обозначает содержимое, `Release Master Gold` это конфигурация сборки и `64-bit` это архитектура.
> ***
> Есть три типа содержимого:
> * **OpenXRay – основной архив с движком для игры. Это как раз то, что нужно загружать игрокам.**
> * Utils – содержит инструменты для создания модов, например, компиляторы уровней, упаковщик xdb-архивов и др.
> * _Symbols – символы с отладочной информацией, необходимы только для разработчиков движка._
>
> Есть четыре типа конфигураций:
>
> * _Debug – специальная отладочная сборка, предназначенная только для разработчиков движка._
> * Mixed – неоптимизированная сборка для мододелов и разработчиков движка для проведения тестов. Включает ещё больше возможностей отладки чем Release.
> * Release – оптимизированная сборка для мододелов, включающая расширенные возможности для отладки игры.
> * **Release Master Gold – максимально оптимизированная финальная версия, предназначенная для игроков.**
>
> Архитектура, я думаю, в объяснении не нуждается.
</details>

##### Предыдущие версии можно скачать на странице [Releases](https://github.com/OpenXRay/xray-16/releases).

## Установить на Зов Припяти
1. Скачайте желаемый архив.
2. Переименуйте оригинальную папку `bin` в какое-нибудь другое название, например, `bin_backup`.
3. Распакуйте скачанный архив в корень папки с игрой.
4. Запустите игру через оригинальный лаунчер `Stalker-COP.exe`.
   * Если у возникает ошибка `OpenAL: Can't create sound device.`, то установите OpenAL через `oalinst.exe`, который есть в архиве.
     * В новых тестовых сборках отсутствует `oalinst.exe`, т.к. ошибка больше не возникает.

## Установить на Чистое небо
1. Скачайте желаемый архив.
2. Переименуйте оригинальную папку `bin` в какое-нибудь другое название, например, `bin_backup`.
3. Распакуйте **только(!) папку bin** из скачанного архива в корень папки с игрой.
4. Скачайте геймдату для ЧН и распакуйте архив в корень папки с игрой.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/4348865/gamedata.zip) – если вы используете версию December 2021 RC1.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/12452881/gamedata.zip) – если вы используете свежайшую тестовую сборку.

## Установить на Call of Chernobyl
1. Скачайте последнюю тестовую сборку (только тестовые сборки поддерживают COC).
2. Переименуйте оригинальную папку `bin` в какое-нибудь другое название, например, `bin_backup`.
3. Распакуйте **только(!) папку bin** из скачанного архива в корень папки с игрой.
4. Скачайте геймдату для COC и распакуйте архив в корень папки с игрой.
    * [gamedata.zip ![](download.png)](https://github.com/user-attachments/files/19356418/gamedata.zip)

## Установка вместе с модами
OpenXRay совместим с большинством оригинальных модов для Зова Припяти, но есть некоторые вещи, которые нужно учесть:
- Совместимость с модами, которые используют модифицированный движок не гарантируется (OpenXRay – это итак модифицированный движок, так что нет совместимости с другими движками).
- Движок меньше дружит с багами и ошибками в модах, так что он может вылететь там, где оригинальный X-Ray бы проигнорировал бы ошибку (но это привело бы к странным багам или повреждениям сохранений). Мы планируем вернуть совместимость с оригинальным движком и игнорировать некоторые ошибки в версии движка для игроков.

Шаги по установке:
1. Скачайте желаемый архив.
2. Переименуйте оригинальную папку `bin` в какое-нибудь другое название, например, `bin_backup`.
3. Установите сначала мод.
4. Распакуйте **только(!) папку bin** из скачанного архива OpenXRay в корень папки с игрой.