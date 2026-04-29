# TinyMinecraft

**TinyMinecraft** - маленькая Java/OpenGL voxel-песочница в стиле Minecraft: блочный мир, биомы, пещеры, шахты, деревни, мобы, инвентарь, крафт, сундуки, печки и команды для исследования мира.

## Скриншоты

![Деревня, фермы и мобы](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/village-mobs.png)

| Шахта | Пещеры |
| --- | --- |
| ![Шахта с факелами](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/mineshaft-torch.png) | ![Пещерные тоннели](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/cave-tunnels.png) |

| Побережье | Лес | Глубокая пещера |
| --- | --- | --- |
| ![Побережье и вода](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/coast-water.png) | ![Лес и снег](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/forest-snow.png) | ![Глубокая пещера](https://raw.githubusercontent.com/vakisnn-gd/TinyMinecraft/main/docs/screenshots/deep-cave.png) |

## Скачать игру

Главная страница релизов:

[https://github.com/vakisnn-gd/TinyMinecraft/releases](https://github.com/vakisnn-gd/TinyMinecraft/releases)

Для обычной игры скачивайте:

- **TinyMinecraft v0.1**
- файл: `TinyMinecraft-v0.1-windows.zip`

Старые версии `v0.0.0` - `v0.0.8` оставлены как архив истории разработки и помечены как **Pre-release**.

## Как запустить на Windows

1. Установите **Java 17 или новее**.
2. Скачайте `TinyMinecraft-v0.1-windows.zip` из Releases.
3. Распакуйте ZIP в любую папку.
4. Запустите файл `run-game.bat`.

## Полезные ссылки

- [FAQ](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/FAQ.md)
- [CHANGELOG](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/CHANGELOG.md)
- [Известные проблемы](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/KNOWN_ISSUES.md)
- [План разработки](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/ROADMAP.md)
- [MIT License](https://github.com/vakisnn-gd/TinyMinecraft/blob/main/LICENSE)

## Что есть в игре

- Блочный voxel-мир
- Генерация чанков
- Пещеры, руды, вода, биомы
- Деревни и простые структуры
- Инвентарь и хотбар
- Крафт
- Сундуки, печки и верстаки
- Мобы и базовый бой
- Здоровье и голод
- Команды для поиска, телепортации и debug-информации

## Управление

- `WASD` - движение
- `Space` - прыжок
- `Shift` - присесть
- `Ctrl` - бег
- Левая кнопка мыши - ломать / атаковать
- Правая кнопка мыши - поставить блок / взаимодействовать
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
/locate biome <название>
/locate structure <village|mineshaft>
/place structure <name|list> [rotation]
/whereami
/probe <x> <z>
/terrain <x> <z>
/heighttest
/blockinfo
```

## Лицензия

Проект распространяется по MIT License. Код можно использовать, менять, копировать и распространять при сохранении текста лицензии.
