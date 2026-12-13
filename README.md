# NotificationPlayer · Android 8+

Слушайте уведомления, диктуйте сообщения и превращайте текст с экрана в аудиозапись. Например, можно начать слушать длинный пост, открыть его в истории и отправить другу, пока телефон продолжает читать.

[**↓ Скачать APK 2.1**](https://github.com/dictovod/NotificationPlayer/releases/download/v2.1/NotificationPlayer_v2.1.apk)　·　[**Открыть демо**](https://dictovod.github.io/NotificationPlayer/)　·　[**▶ Видео на YouTube · 1:25**](https://youtu.be/2gUjvkKkXgc)

[![Видео о NotificationPlayer 2.1 — как превратить текст с экрана в аудио](media/cover.jpg)](https://youtu.be/2gUjvkKkXgc)

[Установка](#установка) · [Чтение с экрана](#чтение-с-экрана) · [Уведомления](#уведомления) · [iPhone](#iphone) · [English](#english)

## Установка

1. Откройте [релиз 2.1](https://github.com/dictovod/NotificationPlayer/releases/tag/v2.1) и скачайте APK. Нужен **Android 8.0 (API 26) или новее**. Сам файл занимает около 542 МБ. Оставьте дополнительное место для установки и голосовых моделей.
2. Если Android запросит разрешение на установку, выдайте его браузеру или файловому менеджеру, которым открыли APK. После установки разрешение можно отозвать.
3. При первом запуске дождитесь подготовки голосовых моделей. Выберите нужные функции и включите соответствующие разрешения.

| Что хотите сделать | Что включить |
| --- | --- |
| Слышать новые уведомления | Доступ к уведомлениям в настройках Android |
| Выбирать текст касанием | Службу «NotificationPlayer Голос» в специальных возможностях и отображение поверх других приложений для плавающей кнопки |
| Диктовать сообщения | Доступ к микрофону |
| Применять серверные правила | Интернет и API-ключ в настройках приложения |

> Доступ к уведомлениям и специальным возможностям позволяет приложению получать содержимое сообщений и экрана. Учитывайте это при работе с личной перепиской. В релизе 2.1 опубликована debug-сборка.

## Чтение с экрана

[**Посмотреть 7 экранов приложения и послушать голоса**](https://dictovod.github.io/NotificationPlayer/) · [Видео с момента выбора голоса](https://youtu.be/2gUjvkKkXgc?t=19)

| 1. Читать | 2. Голос | 3. Поделиться |
| :---: | :---: | :---: |
| [![Выбор голоса и скорости](media/3.webp)](media/3.webp) | [![История с отметками «С экрана»](media/8.webp)](media/8.webp) | [![Копирование текста и отправка аудио](media/9.webp)](media/9.webp) |

1. Во вкладке **«Читать»** включите кнопку чтения. Выберите Руслана, Ирину, свой голос или системный голос Android. По умолчанию выбран **Руслан**. Скорость регулируется от **0,5× до 2×**.
2. Откройте пост или сообщение. Нажмите на **плавающий микрофон → «Читать» → нужный текст**. Текст должен быть доступен службе специальных возможностей Android.
3. Нажмите **«К записи»** на плашке. Откроется соответствующая запись во вкладке **«Голос»**, а чтение продолжится в фоне. Записи с экрана отмечены бирюзовой кнопкой и подписью «С экрана».
4. Удерживайте запись, чтобы скопировать текст или отправить его. Когда аудио готово, им можно поделиться в **WAV** или **OGG**.

**Если кнопки «К записи» нет**, проверьте во вкладке «Читать» сначала «Сохранять во вкладке „Голос“», затем «Показывать кнопку „К записи“». Запись сохраняется в обычном темпе. Для автоскрытия плашки выберите задержку **0 секунд**, чтобы она исчезала сразу после чтения.

**Голоса выбираются отдельно.** Например, уведомления можно слушать своим голосом, посты — голосом Руслана, а продиктованные фразы — голосом Ирины. Голос для диктовки и озвучивание распознанного текста настраиваются во вкладке «Клавиатура».

## Уведомления

В **«Настройках»** выберите MP3-мелодию или голос. Отрегулируйте громкость и скорость речи, нажмите **«Тест звука»**. Задайте тихие часы, чтобы телефон молчал ночью.

| Режим | Как обрабатывается текст |
| --- | --- |
| Без сервера | Отключите «Использовать сервер». Встроенные голоса Piper работают на телефоне без интернета. |
| С сервером | Укажите API-ключ и сохраните настройки. Приложение отправляет текст уведомления на сервер. Сервер применяет ваши правила фильтрации (regex) и возвращает текст для озвучивания на телефоне. |

Для нескольких устройств можно задать отдельные ключи и правила. Например, на рабочем телефоне озвучивать только сумму оплаты, а на складском — номер нового заказа.

<details>
<summary><b>Где пригодится озвучивание — 8 примеров</b></summary>

| Сфера | Что услышите |
| --- | --- |
| Банки и платежи | Сумму перевода и отправителя из уведомления банка, СБП или ЮMoney |
| Торговля | Оплату от клиента или изменение статуса отгрузки |
| Курьеры и доставка | Адрес заказа или изменение маршрута |
| Производство и склад | Сигнал оборудования или поступление товара |
| Умный дом | Срабатывание датчика движения или изменение температуры |
| Здоровье | Напоминание о приёме лекарства |
| Маркетплейсы | Новый заказ на Ozon, Wildberries или сообщение на Авито |
| Мессенджеры | Сообщения от выбранных отправителей или с ключевыми словами |

Состав сообщения зависит от текста, который исходное приложение показывает в уведомлении.

</details>

<details>
<summary><b>Если кнопка пропала или уведомления перестали звучать</b></summary>

- Проверьте доступ к уведомлениям, громкость и тихие часы. На MIUI и HyperOS проверьте разрешение на автозапуск и ограничения фоновой работы.
- Для плавающего микрофона проверьте разрешение поверх других окон и перезапустите службу «NotificationPlayer Голос» в специальных возможностях.
- Перед переустановкой сохраните API-ключ отдельно. Если настройки восстановились из папки Downloads, проверьте их и заново выдайте системные разрешения.

</details>

## iPhone

**Версии для iOS пока нет.** APK устанавливается только на Android. В браузере iPhone можно [посмотреть интерфейс и послушать голоса](https://dictovod.github.io/NotificationPlayer/).

Обычное приложение iOS не получает общий доступ к уведомлениям других приложений. Apple предлагает [Accessory Notifications](https://developer.apple.com/documentation/accessorynotifications) для пересылки уведомлений на подключённый аксессуар, например часы. Пользователь выбирает приложения, от которых разрешает пересылку. Для обычных пользователей Apple ограничивает эту возможность территорией ЕС и учётными записями Apple с регионом ЕС. Такой механизм не даёт NotificationPlayer общего доступа к сообщениям для серверной фильтрации.

<details>
<summary>Что потребовалось бы для разработки под iOS</summary>

Для отдельного клиента понадобились бы Mac, Xcode и реализация функций средствами iOS, например на Swift. При бесплатном тестировании на личном устройстве профиль действует 7 дней. Для распространения через TestFlight нужна [Apple Developer Program](https://developer.apple.com/programs/) — обычно 99 долларов США в год. [Сравнение вариантов у Apple](https://developer.apple.com/support/compare-memberships/).

</details>

## English

**NotificationPlayer** reads Android notifications and on-screen text aloud. You can also dictate a message and hear it played back. Choose voices separately for notifications, dictation and screen reading.

[Download for Android 8+](https://github.com/dictovod/NotificationPlayer/releases/latest) · [Explore the actual screens](https://dictovod.github.io/NotificationPlayer/) · [Watch the video in Russian](https://youtu.be/2gUjvkKkXgc)

<details>
<summary><b>Setup, use cases and privacy</b></summary>

1. Download the APK (about 542 MB for v2.1, debug build). Allow installation from the app opening the file and leave extra storage for voice models.
2. Grant notification access for alerts. Choose a melody or speech, set the volume and speed, and configure quiet hours. On MIUI or HyperOS check background restrictions if alerts stop.
3. For screen reading, enable the accessibility service and floating overlay. Tap the microphone, select **Читать** (Read), then tap accessible text. Choose Ruslan, Irina, your own voice or Android speech at 0.5–2× speed.
4. Enable history to open the saved item under **Голос** (Voice) during playback. Long-press it to copy text or share WAV or OGG audio. Dictation requires microphone access.

Built-in Piper voices work offline. Optional server processing sends notification text to your server for regex filtering, then reads the returned text on the phone. Each device can have its own API key and rules. Keep a backup of your key before reinstalling.

Use alerts for payments, orders, deliveries, equipment, smart home events, medication reminders, marketplaces and messages. The available details depend on the source notification. There is no iOS build.

</details>

---

**Денис Сочи** · [Telegram @lp85d](https://t.me/lp85d) · [Все релизы](https://github.com/dictovod/NotificationPlayer/releases) · [Презентация PDF](NotificationPlayer_Presentation.pdf)
