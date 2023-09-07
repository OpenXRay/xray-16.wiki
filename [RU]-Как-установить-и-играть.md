## Скачать
### Cтабильная версия
|December 2020 Preview|||
|---|---|---|
|Версия для игроков:|[Windows 64-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Rx64.7z)|[Windows 32-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Rx86.7z)|
|Версия для мододелов:|[Windows 64-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Mx64.7z)|[Windows 32-бит ![](download.png)](https://github.com/OpenXRay/xray-16/releases/download/822-december-preview/OpenXRay.Mx86.7z)|
|Другие версии|[...](https://github.com/OpenXRay/xray-16/releases/tag/822-december-preview)||
### Релиз-кандидат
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
_Самые новые сборки можно скачать через [AppVeyor](https://ci.appveyor.com/project/OpenXRay/xray-16) или [GitHub Actions](https://github.com/OpenXRay/xray-16/actions). (для последнего нужна авторизация)_

## Установить на Зов Припяти
1. Скачайте желаемый архив.
2. Переименуйте оригинальную папку `bin` в какое-нибудь другое название, например, `bin_backup`.
3. Распакуйте скачанный архив в корень папки с игрой.
    1. Если распаковываете поверх какого-либо мода, рекомендуется распаковать только папку bin.
4. Запустите игру через оригинальный лаунчер `Stalker-COP.exe`
   * Если у возникает ошибка `OpenAL: Can't create sound device.`, то установите OpenAL через `oalinst.exe`, который есть в архиве.
     * В новых тестовых сборках отсутствует `oalinst.exe`, т.к. ошибка больше не возникает.

## Установить на Чистое небо
1. Скачайте желаемый архив.
2. Переименуйте оригинальную папку `bin` в какое-нибудь другое название, например, `bin_backup`.
3. Распакуйте **только папку bin** из скачанного архива в корень папки с игрой.
4. Скачайте геймдату для ЧН и распакуйте архив в корень папки с игрой.
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/4348865/gamedata.zip) – если вы используете версии OpenXRay за 2020-2021
    * [gamedata.zip ![](download.png)](https://github.com/OpenXRay/xray-16/files/12452881/gamedata.zip) – если вы используете свежайшую тестовую сборку OpenXRay
