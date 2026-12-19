<p align="center">
  <img src="assets/readme/ai-split.png" width="100%" alt="AI Split">
</p>

<h1 align="center">Сплит-маршрутизация для AI на Mac</h1>

<p align="center">
  AI Split направляет через прокси только ваши AI-приложения, IDE, CLI и браузерные нейросети.<br>
  Весь остальной трафик идёт напрямую — без MITM, с управлением из строки меню и лёгким ядром на Rust.
</p>

<p align="center">
  <a href="https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/AI-Split-0.4.0-alpha.1-macos-arm64.dmg"><img src="assets/readme/download-ru.svg" width="238" alt="Скачать AI Split 0.4.0-alpha.1 для Mac (DMG)"></a><br>
  <sub>v0.4.0-alpha.1 (Alpha) · macOS 14+ · Apple Silicon</sub>
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="https://github.com/Xuisuki/ai-split/releases">Релизы</a> · <a href="https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/SHA256SUMS">SHA-256</a>
</p>

## Установка

Откройте [альфа-образ DMG](https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/AI-Split-0.4.0-alpha.1-macos-arm64.dmg) и перетащите **AI Split.app** в папку **Программы (Applications)**. Если приложение уже установлено, откройте **Диагностика → Проверить обновления** — обновление скачается и установится через GitHub Releases автоматически.

> [!IMPORTANT]
> AI Split `v0.4.0-alpha.1` — ранняя альфа-сборка с локальной подписью ad hoc и Hardened Runtime. Подписи Apple Developer ID и нотариального заверения пока нет, поэтому macOS Gatekeeper может предупредить при первом запуске. Проверьте контрольную сумму и ознакомьтесь с [рекомендациями Apple](https://support.apple.com/ru-ru/102445) перед открытием.

<details>
<summary>Как проверить скачанный DMG</summary>

В Терминале перейдите в папку со скачанным образом и выполните:

```sh
shasum -a 256 AI-Split-0.4.0-alpha.1-macos-arm64.dmg
```

Сравните результат со строкой в файле [SHA256SUMS](https://github.com/Xuisuki/ai-split/releases/download/v0.4.0-alpha.1/SHA256SUMS). Если суммы не совпадают, удалите файл.

</details>

<details>
<summary>Как проверить Gatekeeper и целостность бандла?</summary>

После копирования **AI Split.app** в `/Applications` выполните:

```sh
codesign --verify --deep --strict "/Applications/AI Split.app"
syspolicy_check distribution "/Applications/AI Split.app"
```

Для альфа-версии нормальны сообщения `Adhoc Signed App` и `Notary Ticket Missing` от `syspolicy_check`. Команда `codesign --verify --deep --strict` подтверждает целостность `AISplitApp`, `aisplitd` и встроенного `xray`.

</details>

## Быстрый старт

1. **Запустите AI Split.** Откройте **AI Split** из папки «Программы» — иконка появится в строке меню macOS.
2. **Подключите маршрут.** Активируйте ключ, вставьте совместимую ссылку Xray-подписки или укажите собственный SOCKS5 / HTTP(S) прокси во вкладке **Маршруты**.
3. **Выберите AI-экосистемы.** Включите **Claude**, **OpenAI**, **Google AI**, **AI IDE** или **Браузерные AI** и переведите главный тумблер в активное состояние. Весь остальной трафик пойдёт напрямую.

## Возможности

- **Только AI-трафик.** Локальный HTTP CONNECT прокси без MITM (`127.0.0.1:53140`), динамический PAC и опциональный режим SmartDNS/pf для приложений, игнорирующих системный прокси.
- **Совместная работа с VPN.** Привязка к физическому интерфейсу провайдера (`IP_BOUND_IF`) позволяет использовать AI Split параллельно с другими VPN без петель маршрутизации.
- **Гибкие маршруты по сервисам.** Автовыбор самого быстрого узла или отдельные страны/прокси для Claude, ChatGPT, Gemini, Antigravity и AI IDE.
- **Защита от утечек IP.** Fail-closed PAC, фоновый `IpGuard`, обнаружение обрыва VPN и уведомления при смене выходного IP или попадании в ограниченный регион.
- **Адаптация приложений и CLI.** Автопоиск Claude, ChatGPT, Antigravity, Cursor, Windsurf, `claude`, `codex`, `agy` и `gemini` с обратимой настройкой окружения без модификации подписанных `.app`.
- **Честная диагностика.** Раздельная проверка Claude, ChatGPT, Gemini и Antigravity, локальный режим без единого внешнего запроса и обезличенный экспорт отчёта.
- **Автообновления через GitHub.** Встроенный апдейтер проверяет GitHub Releases (включая альфа-канал), сверяет SHA-256 и подпись бандла, после чего обновляет приложение на месте с сохранением всех настроек.

## Приватность и безопасность

AI Split не устанавливает корневой сертификат и не расшифровывает HTTPS-трафик (zero-MITM).

- **Шифрование локальных данных.** Конфигурация, идентификатор устройства и локальная квота защищены ChaCha20-Poly1305 (`0600`) и Связкой ключей macOS.
- **Hardened Runtime и защищённый IPC.** Приложение, Rust-демон (`aisplitd`) и встроенный Xray собраны с Hardened Runtime, а локальный Control API (`127.0.0.1:53141`) защищён 256-битным сессионным Bearer-токеном.
- **Контроль внешних проверок.** Перед внешними замерами в диагностике показывается список хостов, а обезличенный экспорт исключает IP-адреса, URL, ключи и токены.

## Частые вопросы

<details>
<summary>Как работают автообновления в альфа-версии?</summary>

AI Split проверяет GitHub Releases автоматически и по кнопке внутри приложения. Альфа-сборки получают следующие альфа-выпуски и переход на стабильный релиз. Перед установкой проверяются HTTPS-источник, SHA-256, `CFBundleIdentifier`, защита от отката версии (SemVer) и подпись бандла через `codesign --verify --deep --strict`.

</details>

<details>
<summary>Весь ли трафик Mac идёт через AI Split?</summary>

Нет. Через AI Split проходят только домены включённых AI-экосистем и добавленные вами пользовательские AI-домены. Остальные сайты и приложения работают напрямую.

</details>

<details>
<summary>Где хранятся настройки и журнал?</summary>

Настройки, зашифрованное локальное хранилище и история диагностики находятся в `~/Library/Application Support/AI Split/`. Историю можно очистить, а обезличенный отчёт выгрузить одной кнопкой в интерфейсе.

</details>

## Автор

[**@Xuisuki**](https://github.com/Xuisuki) — создатель и мейнтейнер AI Split.

## Лицензия

Бинарные альфа-сборки AI Split предоставляются для личного тестирования. Исходный код и серверная инфраструктура являются закрытыми и хранятся в приватном репозитории.
