# Зачем?

Изначально OptiFine был отличным модом, предлагающим множество улучшений качества жизни для игрока в начале. Однако с годами его преимущества уменьшились и вызвали много проблем у мододелов. Это связано с улучшением кодовой базы Minecraft с годами и агрессивностью OptiFine в отношении замены целых фрагментов кода при закрытом исходном коде, что очень затрудняет понимание того, почему OptiFine сломал мод другого мододела.
Также стоит отметить, что OptiFine изначально не поддерживает Fabric, и поддерживать OptiFabric сложно.

В современную эпоху Minecraft, благодаря усилиям сообщества Fabric, мододелы начали создавать альтернативы большинству функций OptiFine, чтобы игроки могли поддерживать лучшую производительность, лучшую совместимость с модами и лучшую поддержку.

# Альтернативы функциям OptiFine

- [Connected Block Textures (CBT)][cbt] - CTM
  - Чтобы закрепить стеклянные панели снизу/сверху, перейдите [сюда][cbt_glass_panes].
  - Доступен для: 1.16. 1.17 компилируется только из [форка](https://github.com/HyperCubeMC/connected-block-textures).
  - [Требуется Fabric Renderer API].
- [Chime] - Замена CIT на пользовательский формат. Позволяет широко кастомизировать модель на основе различных предикатов.
  - Доступен только для: 1.16
- [Colormatic][colormatic] - Кастомные цвета.
  - Доступен для: 1.14 -> 1.16
- [LambDynamicLights][ldl] - Динамическое освещение.
  - Доступен для: 1.15 -> 1.17
- [LambdaBetterGrass] - Улучшенная трава и снег.
  - Доступен для: 1.16 -> 1.17
  - [Требуется Fabric Renderer API].
- [Raised Clouds] & [Soaring Clouds] - Настраиваемая высота облаков.
- [Varied Mob Textures][vmt] - Текстуры случайных энтити мобов (использует собственный формат, в настоящее время не совместим с форматом OptiFine).
- [FabricSkyboxes][fsb] - Пользовательское небо (в настоящее время не совместим с форматом OptiFine).
  - Доступен для: 1.16 -> 1.17
- [CullLeaves] - Добавляет улучшения к листьявым блокам, аналогично опции OptiFine "Умные листья".
  - Доступен для: 1.16 -> 1.17
- [Fabrishot] - Делает скриншоты с более высоким разрешением.
  - Доступен для: 1.16 -> 1.17
- [Custom Splash Screen] - Измените экран загрузки с помощью пользовательских цветов/логотипа/индикатора выполнения.
- [Dark Loading Screen][dls] - Измените экран загрузки ресурсов на более темный по умолчанию, но поддерживайте пользовательские цвета, как это делает OF.
- [Splash] - Измените экран загрузки ресурсов на более темный по умолчанию, но поддерживайте пользовательские цвета, как это делает OptiFine.
- [Transparent] - Позволяет создавать прозрачные текстуры, полезные для пользовательских картин и других вещей.
- [Clear Skies] - Удаляет полосу на горизонте ванильного Майнкрафта.
  - Доступен для: 1.17
- [ResolutionControl+] - Делает скриншоты с более высоким разрешением.
  - Доступен для: 1.16
- [MoreMcmeta] - Позволяет анимировать практически любую текстуру.
  - Доступен для: 1.16

[cbt]: https://www.curseforge.com/minecraft/mc-mods/connected-block-textures "Подключенные текстуры блоков Страница CurseForge"
[cbt_glass_panes]: https://github.com/Nuclearfarts/connected-block-textures/issues/1 "Подключенные Текстуры блоков Стеклянной панели"
[Chime]: https://modrinth.com/mod/chime "Chime страница Modrinth"
[colormatic]: https://www.curseforge.com/minecraft/mc-mods/colormatic "Colormatic страница CurseForge"
[ldl]: https://modrinth.com/mod/lambdynamiclights "LambDynamicLights страница Modrinth"
[LambdaBetterGrass]: https://modrinth.com/mod/lambdabettergrass "LambdaBetterGrass страница Modrinth"
[Raised Clouds]: https://www.curseforge.com/minecraft/mc-mods/raised-clouds "Raised Clouds страница CurseForge"
[Soaring Clouds]: https://www.curseforge.com/minecraft/mc-mods/soaring-clouds "Soaring Clouds страница CurseForge"
[vmt]: https://www.curseforge.com/minecraft/mc-mods/varied-mob-textures "Varied Mob Textures страница CurseForge"
[fsb]: https://modrinth.com/mod/fabricskyboxes "FabricSkyboxes страница Modrinth"
[CullLeaves]: https://modrinth.com/mod/cull-leaves "CullLeaves страница Modrinth"
[Fabrishot]: https://modrinth.com/mod/fabrishot "Fabrishot страница Modrinth"
[Custom Splash Screen]: https://www.curseforge.com/minecraft/mc-mods/custom-splash-screen "Custom Splash Screen"
[dls]: https://www.curseforge.com/minecraft/mc-mods/dark-loading-screen "Dark Loading Screen страница CurseForge"
[Splash]: https://www.curseforge.com/minecraft/mc-mods/splash "Splash страница CurseForge"
[Transparent]: https://www.curseforge.com/minecraft/mc-mods/transparent "Transparent страница CurseForge"
[Clear Skies]: https://www.curseforge.com/minecraft/mc-mods/clear-skies "Clear Skies страница CurseForge"
[ResolutionControl+]: https://modrinth.com/mod/resolution-control-plus "ResolutionControl+ страница Modrinth"
[MoreMcmeta]: https://www.curseforge.com/minecraft/mc-mods/moremcmeta-fabric "MoreMcmeta страница CurseForge"

## Производительность 

### Клиент

- [Sodium] - повышение производительности [(лучше, чем OptiFine)](https://youtu.be/0fAB6pJK6U4) но никаких "необычных" опций (если вам нужны "необычные" опции, найдите Canvas Render)
  - Доступно для: 1.16 -> 1.17
  - Для Fabric Renderer API, [посмотри здесь](#совместимость).
- [Hydrogen] - Уменьшает использование ОЗУ в игре в более модифицированных сценариях.
  - Доступно для: 1.16 -> 1.17
- [Canvas Renderer][canvas] - шейдеры и повышение производительности
  - 1.16 (заброшен), 1.17 (активен)
- [Cull Particles] - не требуется, если установлен Sodium.
- [Dynamic FPS] - Уменьшает визуализацию при расфокусировке, чтобы уменьшить использование процессора/графического процессора.

[Sodium]: https://modrinth.com/mod/sodium "Sodium страница Modrinth"
[Hydrogen]: https://modrinth.org/mod/hydrogen "Hydrogen страница Modrinth"
[canvas]: https://www.curseforge.com/minecraft/mc-mods/canvas-renderer "Canvas страница CurseForge"
[Cull Particles]: https://www.curseforge.com/minecraft/mc-mods/cull-particles-fabric "Cull Particles страница CurseForge"
[Dynamic FPS]: https://modrinth.com/mod/dynamic-fps "Dynamic FPS страница Modrinth"

### General

- [Lithium] - серверная оптимизация (полезно в одиночной игре).
  - Доступно для: 1.15 -> 1.17
- [Phosphor] - улучшение производительности двигателя освещения (несовместимо с [Starlight]).
  - Доступно для: 1.15 -> 1.16. 1.17 ведется активная работа.
- [Starlight] - переписанный двигатель освещения (несовместимо с [Phosphor]), имеет пользовательский формат для освещения, в настоящее время находится в стадии бета-тестирования.
  - Доступно для: 1.16 -> 1.17

[Lithium]: https://modrinth.com/mod/lithium "Lithium страница Modrinth"
[Phosphor]: https://modrinth.com/mod/phosphor "Phosphor страница Modrinth"
[Starlight]: https://github.com/Spottedleaf/Starlight "Starlight страница GitHub"

## Туман

- [ClearView](https://www.curseforge.com/minecraft/mc-mods/clearview)
- [NoFog](https://www.curseforge.com/minecraft/mc-mods/nofog)
- [CustomFog](https://www.curseforge.com/minecraft/mc-mods/custom-fog)

## Шейдеры

- [Canvas Renderer][canvas] - Новый движок шейдеров. Несовместимо с Sodium.
  - 1.16 (заброшен), 1.17 (активен)
- [Iris] - Новый мод шейдеров для Minecraft, предназначенный для совместимости с существующими шейдерами OptiFine.
Совместим с пользовательской модифицированной версией Sodium.
  - Доступно для: 1.16. 1.17 ведется работа.

[Iris]: https://modrinth.com/mod/iris "Iris страница Modrinth"

## Зум

- [Ok Zoomer](https://modrinth.com/mod/ok-zoomer)
  - Доступно для: 1.14 -> 1.17
- [Logical Zoom](https://www.curseforge.com/minecraft/mc-mods/logical-zoom)
  - Доступно для: 1.15 -> 1.17

# Дополнительно 

Моды, перечисленные ниже, напрямую не являются частью альтернатив OptiFine, но их все равно приятно иметь.

- [Krypton] - Мод для оптимизации сетевого стека Minecraft
  - Доступен для: 1.16 -> 1.17
- [LazyDFU] - Делает инициализацию Data Fixer верхней "ленивой". DataFixerUpper (или сокращенно DFU) - это система, используемая Minecraft для преобразования старых миров в текущую версию, которую вы используете, в Vanilla она инициализируется при запуске и работает медленно (и потребляет много ресурсов). Этот мод задерживает инициализацию DFU, инициализируя его только при необходимости, например, если вы играете только в мультиплеере, он никогда не будет инициализирован.
  - Доступен для: 1.14 -> 1.17
- [DashLoader] - Пытается улучшить время загрузки за счет кэширования содержимого игры. Может быть несовместимо с некоторыми модами из этого списка.
  - Доступен для: 1.16 -> 1.17
- [Overworld Two] предоставляет альтернативный оптимизированный генератор миров для верхнего и нижнего мира. Намного быстрее, чем Ванилла, но не идентична Ванилле.
  - Доступен для: 1.16
- [Sodium Extra] - Добавляет функции, которых не должно быть в Sodium.
  - Доступен для: 1.16 -> 1.17

[Krypton]: https://modrinth.com/mod/krypton "Krypton страница Modrinth"
[LazyDFU]: https://modrinth.com/mod/lazydfu "LazyDFU страница Modrinth"
[DashLoader]: https://modrinth.com/mod/dashloader "DashLoader страница Modrinth"
[Overworld Two]: https://www.curseforge.com/minecraft/mc-mods/overworld-two "Overworld вторая страница CurseForge"
[Sodium Extra]: https://modrinth.com/mod/sodium-extra "Sodium Extra страница Modrinth"

# Совместимость

Sodium и Canvas Render несовместимы.

Для работы некоторых модов требуется Fabric Renderer API, Canvas поддерживает его, но по умолчанию Sodium не поддерживает его, для его поддержки требуется [Indium].

- [Indium] - Добавляет поддержку Fabric Render API для [Sodium].
  - Доступен для: 1.16 -> 1.17

[Requires the Fabric Renderer API]: #совместимость 

[Indium]: https://modrinth.com/mod/indium "Indium Modrinth's Page"

***

[Оригинальная статья от LambdAurora](https://gist.github.com/LambdAurora/1f6a4a99af374ce500f250c6b42e8754).