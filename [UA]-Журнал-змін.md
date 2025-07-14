> ⚠️ **УВАГА! Це застарілий список змін. Якщо ви можете допомогти з його оновленням — долучайтеся!**

<!--details>
  <summary>Спойлер</summary>

  Тут якийсь текст
</details-->

## Нові/змінені функції
* [`2a91825`](https://github.com/OpenXRay/xray-16/commit/2a91825eeb30b3cf8af6b91201a25bd4a90cd01e)  
  HQ-геометрія від Shoker
* [`8ed36ae`](https://github.com/OpenXRay/xray-16/commit/8ed36ae2afe8b9113c9cf9ae1cd1057b149afb4f)  
  Експорт бітів і FFI до скриптового рушія
* [`8fa8982`](https://github.com/OpenXRay/xray-16/commit/8fa89822600fcec8a9e816c73e8e24a82cdfb12c)  
  Новий дампер скриптових прив’язок (запускайте гру з параметром `-dump_bindings`)
  * `XXX: додати посилання на опис функції`
* [`2acea69`](https://github.com/OpenXRay/xray-16/commit/2acea69bda1bdd91491733ce9b60c5d89d39304a)  
  Видалено консольну команду `lua_help` (разом із відповідною функцією у скриптовому рушії)
* [`b94f18c`](https://github.com/OpenXRay/xray-16/commit/b94f18caf6d065a91b11570c61044dce7dc678b7) `*`  
  Оновлено Luabind до версії v0.9.1 ([OpenXRay/luabind-deboostified](https://github.com/OpenXRay/luabind-deboostified))
* [`84f3b8a`](https://github.com/OpenXRay/xray-16/commit/84f3b8a81a09090891270179b39a8e178f29d495)  
  Рушій більше не перетворює командний рядок на нижній регістр
* [`5c4770b`](https://github.com/OpenXRay/xray-16/commit/5c4770bbf09b80e742403c16fb9d8374be8ba9ef) `*`  
  Оновлено LuaJIT до v2.1.0-beta3 ([OpenXRay/LuaJIT](https://github.com/OpenXRay/LuaJIT))
* [`24130eb`](https://github.com/OpenXRay/xray-16/commit/24130eb470eb075766f562db738fa01db676f555)  
  Видалено перевірку розміру віртуальної пам’яті
* [`ab829e1`](https://github.com/OpenXRay/xray-16/commit/ab829e12e645a4e0c2a5e72d6e07a6cdcb9b0174)  
  Видалено перевірку батьківського контролю

## Технічні зміни
Декілька цікавих технічних змін.
* [`c8eae93`](https://github.com/OpenXRay/xray-16/commit/c8eae93b2fe0b6303ad2e21d89cf744cddba56a4),
  [`7b87b2c`](https://github.com/OpenXRay/xray-16/commit/7b87b2ca04b6ca5fa2754a53fae2babbe473112d)
  виправлення для 64-бітних систем
  * `XXX: вставити більше виправлень тут`
* [`c289fee`](https://github.com/OpenXRay/xray-16/commit/c289feeae57633d0c7d2ef1015ec86eed7db8c36)
  Отримання інформації про процесор переписано на C++ замість ASM
* [`7de32ef`](https://github.com/OpenXRay/xray-16/commit/7de32ef326f64d8efa08dc559d65d6edec34e530)
  Додано підтримку функції скріншоту у режимі DX9 вікна
* [`28261db`](https://github.com/OpenXRay/xray-16/commit/28261dbfc7ec634d158e121d9418de3ff19d9334),
  [`0e56552`](https://github.com/OpenXRay/xray-16/commit/0e5655297675651a9274fa26d43ce7f3ad4bfd2b)
  Курсор робочого столу обмежено в межах клієнтської області вікна гри, коли курсор гри прихований
* [`a175012`](https://github.com/OpenXRay/xray-16/commit/a175012462bb66fae471ffbf9cd62703e2017495)
  Движок ігнорує сканування каталогів з файлом `.xrignore`
* [`3964dce`](https://github.com/OpenXRay/xray-16/commit/3964dcec4e98ca13a834100fb36a764d389af6f1)
  Переключення на сервер GSC GameSpy (`gamegsc.com`)
* [`12cebe5`](https://github.com/OpenXRay/xray-16/commit/12cebe51eb286a2e934df9c527a5ec70de9890eb)
  В режимі вікна позиція курсора в грі співпадає з позицією курсора робочого столу

## Виправлені помилки оригінального движка
Помилки, які впливали на геймплей.
* [`d243af2`](https://github.com/OpenXRay/xray-16/commit/d243af2234dda3d6f63083be998b981cdd68632f),
  [`42ac33e`](https://github.com/OpenXRay/xray-16/commit/42ac33e1a6d283ac5c12d07e0b6a48c8ffc0c408)
  Виправлено: швидка зміна слоту цілі не перезапускає анімацію сховання
* [`8fb4797`](https://github.com/OpenXRay/xray-16/commit/8fb4797aacce2bfc102b1df9d56b9ae5d9d8b344)
  Виправлено неправильний зум після приєднання кастомного прицілу
* [`f2d6cb8`](https://github.com/OpenXRay/xray-16/commit/f2d6cb88beb6cef1557d35228a00a7ba82b788f1)
  Виправлено обробку команд зуму
* [`b4c412f0`](https://github.com/OpenXRay/xray-16/commit/b4c412f0f2fe9b5af5d0b66ad9b3b006d276241b)
  Виправлено неправильну зміну типу патронів
* [`6cebfa2`](https://github.com/OpenXRay/xray-16/commit/6cebfa2934933739a5f0c7a315b67a457199011e)
  Усунено мерехтіння після використання предмета в грі
* [`5e59f8f`](https://github.com/OpenXRay/xray-16/commit/5e59f8f09754b793f4fe7a28d3cab24c7edd6523)
  Виправлено зникнення гранати
* [`e9c867f`](https://github.com/OpenXRay/xray-16/commit/e9c867f48893d6052c0d1f51c367fd7e741b7492)
  Виправлено некоректну роботу функції огляду при одночасній активації двох оглядів
* [`705040f`](https://github.com/OpenXRay/xray-16/commit/705040f379317f54bc72b1fb1f683afc5311a13f)
  Виправлено, щоб детектор не залишався активним після скидання
* [`705040f`](https://github.com/OpenXRay/xray-16/commit/705040f379317f54bc72b1fb1f683afc5311a13f),
  [`940bdb2`](https://github.com/OpenXRay/xray-16/commit/940bdb2b8c45aa606ed6dcb749b9a4f7cdb23af1)
  Виправлено неправильний розрахунок ваги зброї
* [`449c91a`](https://github.com/OpenXRay/xray-16/commit/449c91a65ebcf5555f81fcfafc7a4c4b26206316)
  Виправлено інверсію порядку патронів при переході в режим гранати
* [`2a91825`](https://github.com/OpenXRay/xray-16/commit/33f0521550558e8b7784c4d359635974572f709a)
  Виправлення для воронов від Sin!
* [`f97093b`](https://github.com/OpenXRay/xray-16/commit/f97093b31bc069d7f7c6927a2c7feb99bb4ff6ba)
  Виправлено некоректне завантаження пам’яті NPC
* [`3ba633f`](https://github.com/OpenXRay/xray-16/commit/3ba633fcff67162e154c4f32f62792635b9e7c74),
  [`e270edf`](https://github.com/OpenXRay/xray-16/commit/e270edfd21fdbb201dc43904495a29b4e0236f3f)
  Виправлено збої камери під час перезаряджання або руху вбік
* [`b47a3e9`](https://github.com/OpenXRay/xray-16/commit/b47a3e98d76005724ff8c9bf96191175b2efcab4)
  Виправлення SkyLoader: ефект перезарядження працює не завжди
* [`0c34678`](https://github.com/OpenXRay/xray-16/commit/0c346781a864809407ceacec3e7d22f7e7135aa2)
  Виправлення SkyLoader: лампа не зависає
* [`c5cbc9e`](https://github.com/OpenXRay/xray-16/commit/c5cbc9e18f3c6df87303657923329f97ddfa60c5)
  CDestroyablePhysicsObject: Виправлено неправильний тип, переданий у зворотній виклик `GameObject::eDeath`
* [`2b2a60b`](https://github.com/OpenXRay/xray-16/commit/2b2a60b0010b1fbc5c4bd98e0d0c283813d3daed),
  [`9d13453`](https://github.com/OpenXRay/xray-16/commit/9d13453c879cb852709c7d340fe31a4ccacf826d)
  Виправлено витік пам’яті в менеджерах рендер-ресурсів
* [`169b901`](https://github.com/OpenXRay/xray-16/commit/169b901e493a2c1af4c80a5de8ef3cf7cd7ad66a)
  Виправлено звуки “дзінь” від поєднань Alt+клавіша у віконному режимі
* [`e8f39ef`](https://github.com/OpenXRay/xray-16/commit/e8f39efeb2936b562de1c02246969362e31e3e01)
  Виправлено розмитий текст на R4
* [`34ad8a8`](https://github.com/OpenXRay/xray-16/commit/34ad8a8be76fb110523cef17a123f91debb42088)
  Виправлено краш через звернення до нульового покажчика при виконанні команди `g_kill` у відключеному стані
* [`3373816`](https://github.com/OpenXRay/xray-16/commit/33738168187f27525f2185bd613e957587bfa9cf)
  Виправлено краш через R_ASSERT при зупинці неактивного таймера профілю скриптів
* [`4dc7572`](https://github.com/OpenXRay/xray-16/commit/4dc757295a26b7b3f373b616aa55f8655515d6aa)
  Виправлено неправильну назву експортованої функції скрипта
* [`90a9f54`](https://github.com/OpenXRay/xray-16/commit/90a9f544edfcc8ae7dd0a1e8afc102532385dba7)
  Виправлено некоректне округлення фактору часу менеджера куль (викликало краш при малому значенні фактора)
* [`f0109a3`](https://github.com/OpenXRay/xray-16/commit/f0109a39b1a51a2e9ee49d7f25fbce4dd35370e5)
  Виправлено рекурсивний краш в `xrDebug::backend`
* [`5ee7d8b`](https://github.com/OpenXRay/xray-16/commit/5ee7d8bea7538001b65e3e912d2d2583f179d210)
  Виправлено краш через R_ASSERT в `CUILines::GetColorFromText` (викликало падіння клієнтів мультиплеєра)
* [`9097307`](https://github.com/OpenXRay/xray-16/commit/9097307fed4c78066c3ce62a7ffe4e2060383682)
  Виправлено краш через переповнення стека при індексації великих дерев каталогів
* [`1ef11cf`](https://github.com/OpenXRay/xray-16/commit/1ef11cfaf60f469231e2c786c949fc43c0881ae2)
  Виправлено краш через переповнення буфера при довжині командного рядка понад 511 символів
* [`99de510`](https://github.com/OpenXRay/xray-16/commit/99de510152c3414de42b3fa07b316835e9095d25)
  Усунено потенційне переповнення буфера у `xrGameSpyServer::OnMessage`
* [`ed73dea`](https://github.com/OpenXRay/xray-16/commit/ed73deaea4fbe39842bddca3c4f18461776305ff)
  Порівняння значень різних типів enum у `dxUIRender::StartPrimitive`
* [`6747a19`](https://github.com/OpenXRay/xray-16/commit/6747a1971ac622ba095908a6c164c1dd41786551)
  Конструктор VertexCache за замовчуванням не ініціалізував об’єкт
* [`fea2c63`](https://github.com/OpenXRay/xray-16/commit/fea2c63213abc2eca8f1f77a8fe9074391824061)
  Потенційне перепризначення за межами буфера в `CPHShell::ResetCallbacksRecursive`
* [`e1f1afe`](https://github.com/OpenXRay/xray-16/commit/e1f1afe12cd9d59edda1ee3efb9fe97a6e962ac8)
  Неправильний порядок кнопок погоди у діалозі голосування в мультиплеєрі

## Виправлені технічні помилки оригінального движка
Ці помилки могли призводити до аварій, витоків пам’яті або інших чисто технічних проблем.
* [`08a7396`](https://github.com/OpenXRay/xray-16/commit/08a73960b8c77f011b643b074d7bef4cc1b3ae45)
  Неправильний порядок аргументів у виклику `xrSASH::OnConsoleInvalidSyntax`
* [`43536dc`](https://github.com/OpenXRay/xray-16/commit/43536dce6d536855caf133d8b73043edaa373443),
  [`a5525d2`](https://github.com/OpenXRay/xray-16/commit/a5525d26063703cab7b12c0c7723e8c7456bf084),
  [`c611d5f`](https://github.com/OpenXRay/xray-16/commit/c611d5f872113615cdb3d80bbc11374b70670f0d),
  [`2055b8d`](https://github.com/OpenXRay/xray-16/commit/2055b8dfe201eeb1a5ef2bd7a56c4b85368465c3),
  [`976b434`](https://github.com/OpenXRay/xray-16/commit/976b434850bc0723d1887a845aa6a12020d9a99e),
  [`7dc1f10`](https://github.com/OpenXRay/xray-16/commit/7dc1f1053f27bf7b93b8f2105b7b4f10356a05b6),
  [`d00065b`](https://github.com/OpenXRay/xray-16/commit/d00065bdfa28b4ff27c40c9e348e898e0e24f750)
  Потенційне переповнення стеку
* [`0f8835f`](https://github.com/OpenXRay/xray-16/commit/0f8835fc28bc2ab42a56ff6473b86626baa5a935)
  Некоректна валідація `SBoneShape`
* [`ebcc62b`](https://github.com/OpenXRay/xray-16/commit/ebcc62bff9d33fba29f655533f2ffd2c3bbe2036),
  [`2aa3eb1`](https://github.com/OpenXRay/xray-16/commit/2aa3eb1418fbbb1de4b2b83b093380cfee6a767c)
  Некоректний формат рядка
* [`e8d6c17`](https://github.com/OpenXRay/xray-16/commit/e8d6c17238f07acb87afd7086029731f10b3278f),
  [`3a788d0`](https://github.com/OpenXRay/xray-16/commit/3a788d060033f84e09aca05f3729869d07b9f4a4),
  [`878cec4`](https://github.com/OpenXRay/xray-16/commit/878cec44dabbec055ef42c27a1e2a1b463758762)
  Відсутнє приведення типів аргументів у форматному рядку
* [`8b67bb5`](https://github.com/OpenXRay/xray-16/commit/8b67bb51a14dfa8b6fb05f048c8778e4b3b78bd1)
  Відсутня перевірка у функції валідації циліндра
* [`7d053dc`](https://github.com/OpenXRay/xray-16/commit/7d053dc96ce2831bbd8a7d82a070b1b420b35571)
  Потенційне пошкодження кадру стеку у `CConsole::ExecuteCommand`
* [`631fadd`](https://github.com/OpenXRay/xray-16/commit/631fadd34191bd16354419c994c016b0d01dc276)
  Застарілі статичні змінні `CUIGameCustom` могли потенційно не видалятися
* [`2d152f8`](https://github.com/OpenXRay/xray-16/commit/2d152f8f2954af7bc78a4544bd641437e1cb8ec9)
  Некоректна ініціалізація глибини трафарету у `dx10StateUtils::ValidateState`

## Зміни у структурі модулів
* [`e1fa93f`](https://github.com/OpenXRay/xray-16/commit/94acc9ac7eb3bdde02345ea1c5982b198c28ee09)
  Ядро UI перенесено у динамічну бібліотеку `xrUICore`
* [`7f8af89`](https://github.com/OpenXRay/xray-16/commit/7f8af89f0c532271007ea332a5dd1a54b8379f7e)
  `crypto` замінено на `Crypto++`
* [`3f12bb1`](https://github.com/OpenXRay/xray-16/commit/3f12bb177b611d50b7530e06ee4c3749a5c0a038)
  `xrXMLParser` об’єднано з `xrCore`
* [`e1fa93f`](https://github.com/OpenXRay/xray-16/commit/e1fa93f3feaca8fd1ee952bf58b0474b07c39d45)
  Ядро навігації AI перенесено у динамічну бібліотеку `xrAICore`
* [`7b18fa2`](https://github.com/OpenXRay/xray-16/commit/7b18fa2035b1bd76bce52309b8b1c0de151fa52d)
  Новий модуль `xrRenderGL` для OpenGL рендерера
* [`cb4b496`](https://github.com/OpenXRay/xray-16/commit/cb4b4965dc1e492433925ffed1f9c57a1c9a052f),
  [`c6f1ada`](https://github.com/OpenXRay/xray-16/commit/c6f1adaa2aa15ca6030c440fd680876f8d9c3f18),
  [`6e9d982`](https://github.com/OpenXRay/xray-16/commit/6e9d98218f599257f7d9beee60f76b4cb02d1e98)
  OpenSSL підключено як зовнішню динамічну бібліотеку, `crypto` об’єднано з `xrCore`
* [`7ae37de`](https://github.com/OpenXRay/xray-16/commit/7ae37de4a3e8875fe960b4fdf0e8c30d026d55a6),
  [`c83bc23`](https://github.com/OpenXRay/xray-16/commit/c83bc2382b7ad35c9426e81d029dd98b36527627)
  Код скриптового рушія перенесено у динамічну бібліотеку `xrScriptEngine`
* [`a4a74e1`](https://github.com/OpenXRay/xray-16/commit/a4a74e185cf4ce3dbb4a8537dd22abd14f61238c)
  Плагіни використовують `xrCore` замість видаленого `xrCoreStatic`
* [`cdd6c53`](https://github.com/OpenXRay/xray-16/commit/cdd6c53d7530b48f9222415409c9f0c352267de4)
  `xrCPU_Pipe` об’єднано з `xrCore`
