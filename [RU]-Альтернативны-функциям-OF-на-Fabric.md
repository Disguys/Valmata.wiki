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

[cbt]: https://www.curseforge.com/minecraft/mc-mods/connected-block-textures "Connected Block Textures CurseForge page"
[cbt_glass_panes]: https://github.com/Nuclearfarts/connected-block-textures/issues/1 "Connected Block Textures Glass Panes fix resource pack"
[Chime]: https://modrinth.com/mod/chime "Chime Modrinth page"
[colormatic]: https://www.curseforge.com/minecraft/mc-mods/colormatic "Colormatic CurseForge page"
[ldl]: https://modrinth.com/mod/lambdynamiclights "LambDynamicLights Modrinth page"
[LambdaBetterGrass]: https://modrinth.com/mod/lambdabettergrass "LambdaBetterGrass Modrinth page"
[Raised Clouds]: https://www.curseforge.com/minecraft/mc-mods/raised-clouds "Raised Clouds CurseForge page"
[Soaring Clouds]: https://www.curseforge.com/minecraft/mc-mods/soaring-clouds "Soaring Clouds CurseForge page"
[vmt]: https://www.curseforge.com/minecraft/mc-mods/varied-mob-textures "Varied Mob Textures CurseForge page"
[fsb]: https://modrinth.com/mod/fabricskyboxes "FabricSkyboxes Modrinth page"
[CullLeaves]: https://modrinth.com/mod/cull-leaves "CullLeaves Modrinth page"
[Fabrishot]: https://modrinth.com/mod/fabrishot "Fabrishot Modrinth page"
[Custom Splash Screen]: https://www.curseforge.com/minecraft/mc-mods/custom-splash-screen "Custom Splash Screen"
[dls]: https://www.curseforge.com/minecraft/mc-mods/dark-loading-screen "Dark Loading Screen CurseForge page"
[Splash]: https://www.curseforge.com/minecraft/mc-mods/splash "Splash CurseForge page"
[Transparent]: https://www.curseforge.com/minecraft/mc-mods/transparent "Transparent CurseForge page"
[Clear Skies]: https://www.curseforge.com/minecraft/mc-mods/clear-skies "Clear Skies CurseForge page"
[ResolutionControl+]: https://modrinth.com/mod/resolution-control-plus "ResolutionControl+ Modrinth page"
[MoreMcmeta]: https://www.curseforge.com/minecraft/mc-mods/moremcmeta-fabric "MoreMcmeta CurseForge page"

## Performance

### Client

- [Sodium] - performance improvements [(even better than OptiFine)](https://youtu.be/0fAB6pJK6U4) but no "fancy" options (if you want "fancy" options look for Canvas Renderer)
  - Available for: 1.16 -> 1.17
  - For Fabric Renderer API, [look here](#compatibility).
- [Canvas Renderer][canvas] - shaders and performance improvements
  - 1.16 (abandonned), 1.17 (active)
- [Cull Particles] - unneeded if Sodium is installed.
- [Dynamic FPS] - Reduces renders when unfocused to decrease CPU/GPU usage.

[Sodium]: https://modrinth.com/mod/sodium "Sodium Modrinth page"
[canvas]: https://www.curseforge.com/minecraft/mc-mods/canvas-renderer "Canvas CurseForge page"
[Cull Particles]: https://www.curseforge.com/minecraft/mc-mods/cull-particles-fabric "Cull Particles CurseForge page"
[Dynamic FPS]: https://modrinth.com/mod/dynamic-fps "Dynamic FPS Modrinth page"

### General

- [Lithium] - server optimizations (useful in singleplayer).
  - Available for: 1.15 -> 1.17
- [Phosphor] - lighting engine performance improvements (incompatible with [Starlight]).
  - Available for: 1.15 -> 1.16. 1.17 is work in progress.
- [Starlight] - rewrite of the lighting engine (incompatible with [Phosphor]), has a custom format for lighting, currently in Beta.
  - Available for: 1.16 -> 1.17

[Lithium]: https://modrinth.com/mod/lithium "Lithium Modrinth page"
[Phosphor]: https://modrinth.com/mod/phosphor "Phosphor Modrinth page"
[Starlight]: https://github.com/Spottedleaf/Starlight "Starlight GitHub page"

## No Dynamic FOV

**As of 1.16.2 and above, this is now a vanilla feature under the accessibility settings. If you are playing in 1.16.2 or above, the mods for this feature are irrelevant.**

Those are client-only mod that prevents Minecraft from changing the FOV in all situations.

- [motioNO] - disables dynamic FOV.
- [FovLock] - adds dynamic FOV lock button.

[motioNO]: https://www.curseforge.com/minecraft/mc-mods/motiono "MotioNo CurseForge page"
[FovLock]: https://github.com/ChloeDawn/FovLock "FovLock GitHub page"

## Fog

- [ClearView](https://www.curseforge.com/minecraft/mc-mods/clearview)
- [NoFog](https://www.curseforge.com/minecraft/mc-mods/nofog)
- [CustomFog](https://www.curseforge.com/minecraft/mc-mods/custom-fog)

## Shaders

- [Canvas Renderer][canvas] - A new rendering engine. Incompatible with Sodium.
  - 1.16 (abandonned), 1.17 (active)
- [Iris] - A new shaders mod for Minecraft intended to be compatible with existing ShadersMod/Optifine shaders. 
  Compatible with a custom modified version of Sodium.
  - Available for: 1.16. 1.17 is work in progress.

[Iris]: https://modrinth.com/mod/iris "Iris Modrinth Page"

## Zoom

- [Ok Zoomer](https://modrinth.com/mod/ok-zoomer)
  - Available for: 1.14 -> 1.17
- [Logical Zoom](https://www.curseforge.com/minecraft/mc-mods/logical-zoom)
  - Available for: 1.15 -> 1.17

# Extras

The mods listed below are not part of the OptiFine alternatives directly but those are still nice to have.

- [Hydrogen] - Reduces the memory usage of the game in more modded scenarios.
  - Available for: 1.16 -> 1.17
- [Krypton] - A mod to optimize the Minecraft networking stack
  - Available for: 1.16 -> 1.17
- [LazyDFU] - Makes the initialization of DataFixerUpper "lazy". DataFixerUpper (or DFU for short) is the system used by Minecraft to convert old worlds to the current version you're running, in Vanilla it's initialized at startup and is slow (and eats a lot of resources). This mod delays the initialization of DFU by initializing only when needed, if you're playing only on multiplayer it'll never get initialized for example.
  - Available for: 1.14 -> 1.17
- [DashLoader] - Attempts to improve loading times by caching the game's content. May be incompatible with some of the mods in this list.
  - Available for: 1.16 -> 1.17
- [Overworld Two] provides an alternative optimized world generator for overworld and nether. Much faster than Vanilla but isn't identical to Vanilla.
  - Available for: 1.16
- [Sodium Extra] - Adds features that should not be in Sodium.
  - Available for: 1.16 -> 1.17

[Hydrogen]: https://modrinth.com/mod/hydrogen "Hydrogen Modrinth page"
[Krypton]: https://modrinth.com/mod/krypton "Krypton Modrinth page"
[LazyDFU]: https://modrinth.com/mod/lazydfu "LazyDFU Modrinth page"
[DashLoader]: https://modrinth.com/mod/dashloader "DashLoader Modrinth page"
[Overworld Two]: https://www.curseforge.com/minecraft/mc-mods/overworld-two "Overworld Two Curseforge Page"
[Sodium Extra]: https://modrinth.com/mod/sodium-extra "Sodium Extra Modrinth page"

# Missing

- overlay textures
- custom entity models (might come in Vanilla 1.18)
- Fishingline and Lead: Custom widths and textures.

# Compatibility

Sodium and Canvas Renderer are incompatible.

Some mods require the Fabric Renderer API to work, Canvas supports it, but Sodium will not support it by default, [Indium] is required to support it.

- [Indium] - Adds support of the Fabric Renderer API to [Sodium].
  - Available for: 1.16 -> 1.17

[Requires the Fabric Renderer API]: #compatibility

# Need help?

If you need help about Sodium, Lithium, Phosphor (any of CaffeineMC's mod to be short), [please check out CaffeineMC's discord server](https://jellysquid.me/discord).

If you need help related to LambDynamicLights, LambdaBetterGrass, or if you don't want to post in the comments a suggestion you can check out [my own discord server](https://discord.gg/abEbzzv)

# Other lists

 - [Useful Fabric server-side mods](https://github.com/comp500/fabric-serverside-mods/blob/main/README.md)
 - [The future of Optifabric and Recommended alternatives](https://gist.github.com/modmuss50/deff1658c4550ca8b16cb5d40ceaa468)
 - [Calloatti's list](https://gist.github.com/calloatti/6220c04e136d329298fd35066dfcc9b0)

[Indium]: https://modrinth.com/mod/indium "Indium Modrinth's Page"