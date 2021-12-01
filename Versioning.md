## What is Fairy Versioning?

To fit the special structure of Fairy, we've designed a **versioning system** for Fairy.

## Core ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/core-platform?label=Core&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square)
The core versioning applies to platform cores and bootstraps. These packages are usually not often being modified.

| Package | Modules |
| ------------- | ------------- |
| io.fairyproject.platforms  | [`core-platform`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.platforms/core-platform) [`bukkit-platform`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.platforms/bukkit-platform) [`mc-platform`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.platforms/mc-platform) [`app-platform`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.platforms/app-platform) |
| io.fairyproject.bootstraps  | [`bootstrap`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.bootstraps/bootstrap) [`bukkit-bootstrap`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.bootstraps/bukkit-bootstrap) [`app-bootstrap`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.bootstraps/app-bootstrap) |

## Modules

Module versioning are separated from core, each module will contain it own versions, as a module could be updated consistently.

### [Universal](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules)
| Module  | Current Version |
| ------------- | ------------- |
| [`command`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/module.command)  | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/core-command?label=Core&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-command?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square)  |
| [`config`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/module.config)  | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/module.config?label=Core&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square)  |
| [`discord`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/module.discord) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/module.discord?label=Core&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`locale`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/module.locale) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/mc-locale?label=MC&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-locale?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`storage`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/module.storage) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/core-storage?label=Core&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-storage?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`jackson`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.core/core-jackson) |  |
| [`legacy`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.core/core-legacy) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/core-legacy?label=Core&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |

### [Bukkit Only](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit)
| Module  | Current Version |
| ------------- | ------------- |
| [`items`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-items) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-items?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`menu`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-menu) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-menu?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`nametag`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-nametag) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-nametag?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`nms`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-nms) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-nms?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`timer`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-timer) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-timer?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`visibility`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-visibility) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-visibility?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`visual`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-visual) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-visual?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`xseries`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.bukkit/bukkit-xseries) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-xseries?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |

### [Minecraft Only](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.mc)
| Module  | Current Version |
| ------------- | ------------- |
| [`bossbar`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.mc/module.bossbar) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-bossbar?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`hologram`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.mc/module.hologram) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-hologram?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`nametag`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.mc/module.nametag) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/module.nametag?label=MC&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`sidebar`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.mc/module.sidebar) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/bukkit-sidebar?label=Bukkit&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |
| [`tablist`](https://github.com/FairyProject/fairy/tree/v5/io.fairyproject.modules/platform.mc/module.tablist) | ![](https://img.shields.io/nexus/imanity-libraries/io.fairyproject/module.tablist?label=MC&server=https%3A%2F%2Fmaven.imanity.dev&style=flat-square) |