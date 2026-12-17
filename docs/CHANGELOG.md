# История версий

> Ведение changelog начато с версии **b1.5**. Описания и архивы предыдущих версий доступны на [Playground](https://www.playground.ru/minecraft/file/minecraft_modpak_abandoned_city_2_0_v_b_1_2_l_forge_1_20_1-1856906).

## v0.1.6 — 15.12.2026

Крупное обновление после v0.1.5.fix2: новая карта, переработанный лут и выживание, обновлённые оружейные моды, Visual DLC, шейдеры и главное меню.

### Мир и квесты
- Обновлена карта мира (Amberlight City, `mainmap_vb.1.6`).
- Doomsday Decoration: переработаны таблицы лута для 284 контейнеров и 283 блоков-декораций; контейнеры при поломке дропают только сам блок с сохранением NBT (дублирование лута устранено).
- Добавлен перекрафт 398 декораций Doomsday (кирпичи, бутылки, стекло, посуда и другое) и перекрафт каменных кнопок и пластин в булыжник.
- Из лута Doomsday убраны алмазы и монеты; добавлены медь, модовые предметы, медикаменты, броня и оружие. Количество еды снижено, огнестрел TACZ встречается реже (2%).
- Добавлена возможность пить воду из луж через систему жажды (Thirst was Reclaimed 3.0.5).
- Квест «Сочетания клавиш» обновлён под актуальные бинды; квесты ветки «Кузнечный стол» скрыты до выполнения родительского квеста.

### Оружие и бой
- Superb Warfare обновлён до 0.8.9.2; FCP обновлён до 2.0.0; TACZ остаётся на 1.1.8-hotfix.
- FCP 2.0.0: возвращены использование коробок с патронами и HUD резерва патронов Superb Warfare (убраны конфликтующие `AmmoSupplierItemMixin` и `AmmoCountOverlayMixin`).
- AC20Tweaks: прочность оружия Superb по классам, осечки с ремонтом наковальней, осмотр оружия, HUD-индикаторы и совместимость с новыми версиями Superb.
- AC20Tweaks: совместимость с Gunfire Overhaul — для оружия Superb Warfare обработчик Gunfire пропускается, поэтому выстрелы больше не ломают расход патронов и прочности; для TACZ звуки Gunfire сохранены.
- TACZ: возвращено разбивание стекла; добавлены прострелы через деревянные двери, люки, деревянные блоки и окна Macaw's Windows с потерей 30% урона и ограничением в один блок. Урон проходит по мобам, стоящим вплотную за дверью.
- TACZ Addon обновлён до 1.1.8.3: исправлен краш при синхронизации рюкзаков Sophisticated Backpacks.
- Добавлены Dochi's Warfare 0.2.9, Ragdollified 1.1.1, PickUp Notifier и Item Highlighter (вместо Loot Journal).
- Добавлен Aesthetic Seating 0.6.3 — скамейки, стулья, диваны, кресла, пуфы и ковры (встроенный частичный русский перевод).
- Добавлены аддоны Farmer's Delight: Packed Up 0.5.4-beta (упаковка и хранение продуктов, добавлен русский перевод), Create Slice & Dice 3.6.0 (автоматизация готовки через Create), Brewin' And Chewin' 3.2.1 (ферментация и сыроварение), Display Delight 1.7.0 (3D-еда и тарелки) и Farmer's Delight: Meal Mastery 1.0.2 (мастерство рецептов и кулинарный журнал).
- Добавлен Immersive DLC: форк First-person Model 2.8.0-parcool.6 с анимациями ParCool на теле от первого лица, камерой, следующей за головой персонажа, совместимостью с NEA/Eating Animations и скрытием только рук при удержании TaCZ/Superb Warfare; туловище и ноги остаются видны.
- В Immersive DLC добавлен ресурспак Fast Grass + FPS Boost (оставлены только модели травы/дёрна; удалены несовместимый шрифт `font/default.json`, языковые файлы и титульный экран из редакции OwnVerse, вызывавшие краш `Default font failed to load`).
- Добавлен отдельный мод с двумя слотами Curios — под часы и компас.
- Daffas Arsenal и CAPS Awim's Tactical Equipment удалены; ассортимент оружия перебалансирован.

### Зомби и выживание
- EasyMSC: обычные зомби, хаски и утопленники получают классовые наборы снаряжения из модовых предметов вместо ванильной брони и оружия.
- Новые веса классов:
  - зомби — гражданский 55%, рабочий 22%, бандит 10%, медик 7%, солдат 5.5%, тяжёлый 0.4%, элита 0.1%;
  - хаск — мусорщик 72.2%, рабочий 22%, солдат 5.5%, элита 0.3%;
  - утопленник — моряк 61.3%, водолаз 20%, рейдер 12%, наёмник 6.7%.
- Джаггернауты (классы «тяжёлый» и «элита») теперь редкая встреча — около 0.3% обычных зомби и хасков.
- Водолаз получил медный баллон и медный водолазный шлем Create (без незеритовых версий) в дополнение к химзащите LR Armor, Modern Mayhem и Survival Instinct.
- Снижены шансы спавна: зомби 0.55, хаск 0.35, утопленник 0.30; нетер-зомби 0.002, шахтёр 0.003, плеватель 0.02; днём зомби появляются реже.
- Отключены EnhancedAI Fisher и Sprint — зомби больше не бегают с удочкой наперегонки; убран баг с бронежилетами на голове.
- Переработаны ветки Puffish Skills: проще получать очки в ветке «Бой», у пользовательских веток нет стартовых навыков, паркур-ветка требует 100 блоков + 50 за каждый следующий навык.
- First Aid: панель состояния тела вынесена влево от инвентаря, возвращена иконка книги рецептов, исправлено перекрытие книги интерфейсом.
- Фонарик: рецепт сразу с заряженной батарейкой, убран дублирующий рецепт, исправлены настройки и отображение.

### Графика, звук и интерфейс
- Новое главное меню: сменяющиеся кадры города, тёмные кнопки с янтарными акцентами, слоган, панель «Что нового» и обновлённая ссылка Discord.
- Visual DLC переименован и переоформлен: новые обложки, иконки, баннер и `Visual_DLC_All.zip`; ресурспаки DLC объединены в один пак.
- MoreFolders 1.2.2: единая структура `DLCs/<DLC>/mods` и `DLCs/<DLC>/resourcepacks`, поддержка отключения через `DLCoff`/`DLC_Off`.
- Luxium заменён на Oculus + Embeddium; добавлены шейдеры Complementary Reimagined (баланс), MakeUp UltraFast (FPS), BSL (кинематографично), Photon (максимум), а также хоррор-паки HyShaders Horror и Spooklementary.
- Better Clouds удалён; сброшены лишние настройки тумана, дождь сделан темнее и естественнее, оптимизированы снежные частицы.
- Обновлён русский ресурспак: Malisis Doors Reborn (538 строк), MrCrayfish's Furniture (652 строки), Farmer's Respite (134 строки), а также ранее добавленные Marbled's Arsenal, LR Armor, First Aid, оружие ближнего боя, Superb Warfare, глайдеры и другие.
- Русский ресурспак дополнен переводами для всех активных модов без русской локализации или с неполным переводом (147 неймспейсов, около 14 300 строк): ParCool, MineTraps, Meal Mastery, TaCZ Tweaks, Display Delight, Brewin' And Chewin', FCP, Survival Instinct, Modern Mayhem, Chipped и др.
- HUD: скрыты значки активных эффектов зелий справа, убрана аура частиц вокруг игрока; PickUp Notifier возвращён вниз экрана; Highlighter сохраняет подсветку новых предметов.

### Моды и техническое
- Установлены обновления более 60 модов; ключевые: Forge 47.4.23, GeckoLib 4.8.4, JEI 15.20.0.132, Supplementaries 3.1.45, Sophisticated Backpacks/Storage/Core, Cold Sweat 2.4.5, Medical Remedies 1.3.0.0, Mutants and Zombies 1.4.0, Spark 1.10.53.
- Удалены/отключены: Loot Journal, Better Clouds, Daffas Arsenal, CAPS Awim's Tactical Equipment, Spawn Animations, Smooth Boot, ряд конфликтных и дублирующих модов.
- Удалены дубликаты рецептов и предметов, исправлены рецепты фонарика, лута и перекрафта; устранены ошибки KubeJS.
- Добавлен перевод дверей Malisis Doors Reborn; мод добавлен в сборку.

## v0.1.5.fix2 — 02.12.2026

Второй hotfix: чистка публичной сборки и исправление конфликтов. Файлы — в [Releases](https://github.com/Skeltx/Abandoned-City-2.0/releases/tag/v0.1.5.fix2).

- Убраны FastSuite, NetherPortalFix и EasyNetherite.
- WorldEdit, IBEEditor и Easy Recipes вынесены из публичной сборки.
- Полностью удалены Oculus и шейдеры (BSL, Bliss, Hysteria, BSL VHS).
- Устранён дубль First Aid: оставлен `firstaid-1.20.1-1.1` для совместимости с TACZ.
- Мировой спавн перенесён в стартовую точку; из архива удалены `playerdata`, `stats`, `advancements`, `deaths` и `level.dat_old`.
- `options.txt` оставлен авторский (настроен под сборку).
- Архив: `Abandoned-City-2.0-v0.1.5.fix2.zip`, SHA-256 `154F34FAC50F8478EA2C1BA54B69A02B526850C412D7E111FCA623392A4AE90E`.

## v0.1.5.fix — 02.12.2026

Hotfix-релиз поверх b1.5. Файлы сборки — на [Playground](https://www.playground.ru/minecraft/file/minecraft_modpak_abandoned_city_2_0_v_b_1_2_l_forge_1_20_1-1856906) и в [Releases](https://github.com/Skeltx/Abandoned-City-2.0/releases/tag/v0.1.5.fix).

## b1.5 — 22.11.2026

Базовая публичная версия (на Playground — v0.1.5); актуальный hotfix — v0.1.5.fix2.

**Основа**
- Minecraft 1.20.1, Forge 47.4.20, Java 17.
- 276 модов и библиотек.
- Fabric-моды через Sinytra Connector.

**Мир**
- Карта `mainmap_vb.1.5` — Amberlight City и острова.
- Обновляемый лут в зданиях (раз в ~4 дня).
- Пасхалки от NoodleCoffe и автора сборки.

**Геймплей**
- Прокачка через Puffish Skills и собственное дерево навыков.
- Выживание: жажда, температура, сон, травмы, сезоны.
- TACZ и оружейные паки, Modern Mayhem, Superb Warfare и др.
- Зомби-осады, усиленный ИИ, мутанты.
- Квесты FTB Quests + Extra Quests, NPC на CustomNPCs.
- Техно-ветка: Create, Mekanism, Immersive Engineering, Ad Astra.
- Транспорт: Immersive Aircraft, Small Ships, поезда Create.

**Графика и звук**
- Visual DLC-совместимость.
- Ресурспаки: TZP, Better Leaves, Low On Fire, Citylink, eBees Reimagined и др.
- Шейдеры BSL, Bliss, Hysteria, BSL VHS (отключены).
- Ambient Sounds, Sound Physics Remastered, Presence Footsteps.

**Скрипты**
- Собственные крафты Easy Recipes (`source/kubejs/server_scripts/easyrecipes_generated.js`).

## b1.2

Предыдущая публичная сборка. Архив и описание — на [Playground](https://www.playground.ru/minecraft/file/minecraft_modpak_abandoned_city_2_0_v_b_1_2_l_forge_1_20_1-1856906).
