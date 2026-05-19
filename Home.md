# TinyCraft

**TinyCraft** - маленькая Java/LWJGL voxel-песочница в стиле Minecraft. В игре есть чанковый мир, биомы, горы, пещеры, шахты, деревни, мобы, инвентарь, крафт, печки, сундуки, жидкости, команды, LAN-мультиплеер и dedicated server.

Актуальная и последняя версия проекта: **v0.2 Final**.

`v0.2 Final` - финальная точка проекта. Разработка TinyCraft завершена; репозиторий оставлен как учебный/экспериментальный Minecraft-like проект на Java/LWJGL.

## Скриншоты

![LAN multiplayer player model](https://raw.githubusercontent.com/vakisnn-gd/TinyCraft/main/docs/screenshots/snapshot7-lan-player.png)

![Coast and ocean](https://raw.githubusercontent.com/vakisnn-gd/TinyCraft/main/docs/screenshots/snapshot7-coast.png)

![Village in forest](https://raw.githubusercontent.com/vakisnn-gd/TinyCraft/main/docs/screenshots/snapshot7-village.png)

![Mountain biome](https://raw.githubusercontent.com/vakisnn-gd/TinyCraft/main/docs/screenshots/snapshot7-mountains.png)

![Mineshaft interior](https://raw.githubusercontent.com/vakisnn-gd/TinyCraft/main/docs/screenshots/snapshot7-mineshaft.png)

## Скачать Игру

Главная страница релизов:

[https://github.com/vakisnn-gd/TinyCraft/releases](https://github.com/vakisnn-gd/TinyCraft/releases)

Для Windows используйте последний релиз:

- **TinyCraft v0.2 Final**
- tag: `v0.2`
- файл: `TinyCraft-v0.2-final-windows.zip`

Если нужен только код, используйте зелёную кнопку **Code** на главной странице репозитория. `Source code` в релизах - это архив исходников от GitHub, а не готовая папка игры.

## Как Запустить На Windows

Требуется Java 8 или новее. Проект собирается с `--release 8`, поэтому совместим с Java 8 runtime, но запускать его можно и на более свежем JDK.

Из исходников:

```powershell
javac -encoding UTF-8 --release 8 -cp "lib/*" -d out *.java
java -cp "out;lib/*" TinyCraft
```

Готовый запуск клиента:

```powershell
.\run-game.bat
```

Dedicated server:

```powershell
.\run-server.bat
```

Headless tests:

```powershell
.\run-tests.bat
```

Предупреждения Java о том, что `source/target 8` устареют в будущем, не являются ошибкой сборки.

## Dedicated Server

`v0.2 Final` поддерживает headless dedicated server без OpenGL-окна. Сервер запускает авторитетный `VoxelWorld`, слушает TCP на `0.0.0.0:25566`, принимает обычных клиентов TinyCraft и сохраняет мир в `saves/<world>`.

Основные настройки в `server.properties`:

```properties
port=25566
world=server_world
seed=
terrain=default
maxPlayers=8
motd=TinyCraft v0.2 Final Server
allowPvp=true
allowCheats=false
viewDistance=8
```

Консольные команды сервера:

```text
help
status
list
say <сообщение>
kick <player> [reason]
save
stop
op <player>
deop <player>
whitelist <on|off|add|remove|list>
ban <player> [reason]
pardon <player>
tp <player> <x> <y> <z>
gamemode <player> <survival|creative|spectator>
give <player> <item> [count]
clear <player>
```

## Мультиплеер

Поддерживаются Direct IP, LAN-подключение и подключение к dedicated server. Встроенного публичного server browser, relay, NAT traversal и внешних аккаунтов нет.

Чтобы проверить сервер на одном ПК:

1. Запустите `.\run-server.bat`.
2. Запустите клиент через `.\run-game.bat`.
3. Откройте меню "Мультиплеер".
4. Введите IP `127.0.0.1`.
5. Оставьте порт `25566`, если не меняли настройки.
6. Нажмите подключение.

Если две копии клиента используют один и тот же `profile.properties`, сервер отклонит вторую копию как `Duplicate player uuid`. Для теста двух клиентов используйте отдельную рабочую папку или отдельный `profile.properties`.

## Что Есть В Игре

- Чанковый voxel-мир с потоковой прогрузкой.
- Биомы, горы, пляжи, океаны, реки, пещеры, руды и шахты.
- Деревни, дома, фермы, дороги, жители и простые структуры.
- Вода, лава, прозрачные блоки, туман и базовое освещение.
- Выживание, творческий режим, режим наблюдателя, здоровье и голод.
- Инвентарь, хотбар, крафт, печки, сундуки и верстак.
- Мобы, дроп, яйца спавна, бой и базовый PvP.
- Внутриигровой чат с русским вводом, команды и debug overlay.
- Server-authority MVP для инвентаря, контейнеров, ломания блоков, PvP и состояния игроков.

## Управление

- `WASD` - движение
- `Space` - прыжок
- `Shift` - присесть
- `Ctrl` - бег
- Левая кнопка мыши - ломать / атаковать
- Правая кнопка мыши - поставить блок / взаимодействовать
- `T` - чат
- `Tab` - список игроков в multiplayer
- `E` - инвентарь
- `Esc` - меню паузы
- `F1` - скрыть/показать интерфейс
- `F3` - debug overlay
- `F4` - переключение режима в singleplayer
- `F5` - вид от третьего лица

## Команды Клиента

```text
/list
/ping
/msg <player> <сообщение>
/kick <player> [reason]
/give <id> [количество]
/clear
/gamemode <survival|creative|spectator>
/gm <survival|creative|spectator>
/gmc
/gms
/gmsp
/tp <x> <y> <z>
/time set <day|night>
/say <сообщение>
/seed
/locate village
/locate mineshaft
/locate biome <название>
/whereami
/blockinfo
```

Часть команд в multiplayer зависит от настроек сервера, operator-прав и `allowCheats`.

## Важные Ограничения

TinyCraft `v0.2 Final` - учебный/экспериментальный проект, а не production-ready multiplayer-платформа.

- Нет публичного списка серверов, relay, NAT traversal и matchmaking.
- Нет внешних аккаунтов и полноценной авторизации.
- Нет полноценного anti-cheat.
- Готовый zip рассчитан на Windows, потому что в `lib/` лежат Windows LWJGL natives.
- UX инвентаря, верстака, сундуков и печек рабочий, но простой.
- Многие блоки и предметы используют простые цвета вместо полноценного texture pack.

## Полезные Ссылки

- [README](https://github.com/vakisnn-gd/TinyCraft/blob/main/README.md)
- [FAQ](https://github.com/vakisnn-gd/TinyCraft/blob/main/FAQ.md)
- [CHANGELOG](https://github.com/vakisnn-gd/TinyCraft/blob/main/CHANGELOG.md)
- [Известные проблемы](https://github.com/vakisnn-gd/TinyCraft/blob/main/KNOWN_ISSUES.md)
- [План разработки](https://github.com/vakisnn-gd/TinyCraft/blob/main/ROADMAP.md)
- [Карта кода](https://github.com/vakisnn-gd/TinyCraft/blob/main/docs/CODE_OVERVIEW_RU.md)
- [QA-чеклист](https://github.com/vakisnn-gd/TinyCraft/blob/main/docs/QA_CHECKLIST_RU.md)
- [Хостинг сервера](https://github.com/vakisnn-gd/TinyCraft/blob/main/docs/SERVER_HOSTING_RU.md)
- [MIT License](https://github.com/vakisnn-gd/TinyCraft/blob/main/LICENSE)

## Лицензия

Проект распространяется по MIT License. Код можно использовать, менять, копировать и распространять при сохранении текста лицензии.
