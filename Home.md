# TinyMinecraft / TinyCraft

**TinyCraft** - маленькая Java/LWJGL voxel-песочница в стиле Minecraft: блочный мир, биомы, горы, пещеры, шахты, деревни, мобы, инвентарь, крафт, сундуки, печки, жидкости, команды и экспериментальный LAN-мультиплеер.

Актуальная документация Wiki описывает **v0.2 Snapshot 7**.

## Скриншоты Snapshot 7

![LAN multiplayer player model](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/snapshot7-lan-player.png)

![Coast and ocean](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/snapshot7-coast.png)

![Village in forest](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/snapshot7-village.png)

![Mountain biome](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/snapshot7-mountains.png)

![Village house interior](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/snapshot7-interior.png)

## Скачать Игру

Главная страница релизов:

[https://github.com/vakisnn-gd/TinyMinecraft/releases](https://github.com/vakisnn-gd/TinyMinecraft/releases)

Для актуального Snapshot используйте:

- **v0.2 Snapshot 7**
- tag: `v0.2-snapshot7`

Если у релиза есть готовый `.zip`, скачивайте его. `Source code` - это архив исходников от GitHub, он больше подходит для разработки.

## Как Запустить На Windows

Требуется Java 8 или новее.

Из исходников:

```powershell
javac -encoding UTF-8 --release 8 -cp "lib/*" -d out *.java
java -cp "out;lib/*" TinyCraft
```

Если в папке есть запускной файл:

```powershell
.\run-game.bat
```

Предупреждения Java о том, что `source/target 8` устареют в будущем, не являются ошибкой сборки.

## LAN-Мультиплеер Snapshot 7

Snapshot 7 добавляет MVP мультиплеера без внешних аккаунтов. Это прямое TCP-подключение по Direct IP/LAN.

Что работает:

- Хостинг мира на порту `25566`.
- Подключение клиента к `127.0.0.1` на одном ПК.
- Подключение по локальной сети через IP хоста.
- Синхронизация чанков.
- Чат, включая русский текст.
- Ломание и установка блоков.
- Модели удаленных игроков.
- Базовый PvP.

Ограничения:

- Нет dedicated server.
- Нет публичного списка серверов.
- Нет внешних аккаунтов.
- Нет anti-cheat.
- Нет синхронизации сундуков и сложных контейнеров.
- Никнеймы над игроками временно отключены.

## Тест На Одном ПК

### Хост

```powershell
cd "C:\Users\Римидалв\Desktop\MinecraftTest"
java -cp "out;lib/*" TinyCraft
```

В игре создайте или загрузите мир, откройте меню паузы, зайдите в "Мультиплеер" и нажмите "Открыть мир". Должен появиться статус `Hosting on port 25566`.

### Клиент

Для клиента нужен отдельный `profile.properties`, иначе хост отклонит подключение как `Duplicate player uuid`.

```powershell
cd "C:\Users\Римидалв\Desktop\MinecraftTest"
$clientDir="$env:TEMP\TinyCraftClientProfile"
New-Item -ItemType Directory -Force -Path $clientDir, "$clientDir\lib" | Out-Null
Set-Content -Encoding ASCII -Path "$clientDir\profile.properties" -Value @(
  "uuid=$([guid]::NewGuid())",
  "name=ClientTest"
)
Set-Location $clientDir
java -cp "C:\Users\Римидалв\Desktop\MinecraftTest\out;C:\Users\Римидалв\Desktop\MinecraftTest\lib/*" TinyCraft
```

В меню "Мультиплеер" введите:

- IP: `127.0.0.1`
- Port: `25566`
- Nick: `ClientTest`

## Что Есть В Игре

- Блочный voxel-мир.
- Генерация чанков.
- Биомы, горы, пляжи, океаны, реки, пещеры и руды.
- Деревни, дома, фермы и шахты.
- Инвентарь, хотбар, крафт, сундуки, печки и верстаки.
- Выживание, творческий режим и режим наблюдателя.
- Мобы, дроп, яйца спавна и базовый бой.
- Чат, команды и debug overlay.

## Управление

- `WASD` - движение
- `Space` - прыжок
- `Shift` - присесть
- `Ctrl` - бег
- Левая кнопка мыши - ломать / атаковать
- Правая кнопка мыши - поставить блок / взаимодействовать
- `T` - чат
- `E` - инвентарь
- `Esc` - меню паузы
- `F1` - скрыть/показать интерфейс
- `F3` - debug overlay
- `F4` - переключение режима
- `F5` - вид от третьего лица

## Команды

```text
/tp <x> <y> <z>
/time set <day|night>
/gamemode <creative|survival|spectator>
/clear
/say <сообщение>
/give <id> <количество>
/spawnzombie
/seed
/locate village
/locate mineshaft
/locate biome <название>
/place structure list
/place structure <name> [rotation]
/whereami
/probe <x> <z>
/terrain <x> <z>
/heighttest
/blockinfo
```

## Полезные Ссылки

- [README](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/README.md)
- [FAQ](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/FAQ.md)
- [CHANGELOG](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/CHANGELOG.md)
- [Известные проблемы](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/KNOWN_ISSUES.md)
- [План разработки](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/ROADMAP.md)
- [MIT License](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/LICENSE)

## Лицензия

Проект распространяется по MIT License. Код можно использовать, менять, копировать и распространять при сохранении текста лицензии.
