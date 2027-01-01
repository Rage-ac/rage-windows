# RAGE VPN for Windows

Releases of RAGE VPN for Windows 10/11 (x64).

> **RAGE VPN is in beta.** It is still being tested: there may be bugs, and some things may not work as they should.

**[Download the latest release](https://github.com/Rage-ac/rage-windows/releases)** — the file `RAGE-Setup-<version>.exe`.

- The installer sets up the service, the app and the `rage` console; after that RAGE updates itself.
- The extensions for Firefox and Chromium browsers come with every release as separate files, and are also in the installed program's folder (`extensions`).
- SHA-256 hashes of all files of a release are in `SHA256SUMS.txt`.

## Features

- **Two ways to use it**: a simple window with one button, and an expert mode with every setting; a tray icon that shows the tunnel's state.
- **Whole-system VPN or a local proxy**: a TUN interface for all traffic, or SOCKS5/HTTP on this computer only.
- **Protocols**: VLESS (REALITY, XHTTP), Hysteria2, TUIC, Trojan, Shadowsocks, VMess.
- **Routing rules**: by program, domain, address or list — through the VPN, directly, through a chosen server, or blocked; a speed limit per rule; a test that shows which rule a connection falls under.
- **Kill switch** (Windows Filtering Platform): nothing leaves past the tunnel; protection from DNS leaks, WebRTC STUN and IPv6 leaks; the local network can stay reachable.
- **Servers**: from your RAGE account, from subscription links or added by hand; a check of which servers work on your network; groups that pick the best server.
- **Profiles and triggers**: connect or disconnect by network (Wi-Fi name, wired) or when a program starts.
- **Monitor**: live connections by program with their route and country, connections that stall, a journal of past connections, traffic, a count of recent errors.
- **Browser extensions** for Firefox and Chromium browsers: the route per site, right in the browser.
- **Console `rage`**: the whole configuration as commands, with `commit`, `rollback` and a commit that undoes itself if it cut the connection.
- **Updates by themselves**: signed releases, a copy of the settings before each, and a return to the previous release if the new one does not start.
- **Control of RAGE on another device** from the same app.
- Interface in English and Russian.

This repository holds releases only, no source code.

---

# RAGE VPN для Windows

Выпуски RAGE VPN для Windows 10/11 (x64).

> **RAGE VPN — бета-версия.** Она ещё проверяется: в работе возможны ошибки, что-то может работать не так, как должно.

**[Скачать последний выпуск](https://github.com/Rage-ac/rage-windows/releases)** — файл `RAGE-Setup-<версия>.exe`.

- Установщик ставит службу, приложение и консоль `rage`; дальше RAGE обновляется сам.
- Расширения для Firefox и Chromium-браузеров приложены к каждому выпуску отдельными файлами и лежат в папке установленной программы (`extensions`).
- Хэши SHA-256 всех файлов выпуска — в `SHA256SUMS.txt`.

## Возможности

- **Два режима**: простое окно с одной кнопкой и экспертный режим со всеми настройками; значок в трее показывает состояние туннеля.
- **VPN для всей системы или локальный прокси**: интерфейс TUN для всего трафика либо SOCKS5/HTTP только на этом компьютере.
- **Протоколы**: VLESS (REALITY, XHTTP), Hysteria2, TUIC, Trojan, Shadowsocks, VMess.
- **Правила маршрутизации**: по программе, домену, адресу или списку — через VPN, напрямую, через выбранный сервер или с блокировкой; ограничение скорости на правило; проверка, под какое правило попадает соединение.
- **Kill switch** (Windows Filtering Platform): ничего не уходит мимо туннеля; защита от утечек DNS, WebRTC STUN и IPv6; локальная сеть может оставаться доступной.
- **Серверы**: из учётной записи RAGE, по ссылкам-подпискам или добавленные вручную; проверка, какие серверы работают в вашей сети; группы, выбирающие лучший сервер.
- **Профили и триггеры**: подключение и отключение по сети (имя Wi-Fi, проводная) или по запуску программы.
- **Монитор**: живые соединения по программам с маршрутом и страной, зависающие соединения, журнал прошлых соединений, трафик, счётчик недавних ошибок.
- **Расширения для браузеров** Firefox и Chromium: маршрут для каждого сайта прямо в браузере.
- **Консоль `rage`**: вся конфигурация командами, с `commit`, `rollback` и подтверждаемым применением, которое откатывается само, если оборвало связь.
- **Обновление само**: подписанные выпуски, копия настроек перед каждым и возврат к прежнему выпуску, если новый не запустился.
- **Управление RAGE на другом устройстве** из того же приложения.
- Интерфейс на английском и русском.

Исходного кода в этом репозитории нет: только выпуски.
