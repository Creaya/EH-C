# EH-C

EH-C 是基于 Event Horizon v1.13.2 的非官方社区改版，在原版基础上扩展了游戏机制和模组开发能力，而不只是增加船体和组件。

## 主要特色

- **扩展模组接口**：新增大量数据库字段、枚举及可配置机制，涵盖弹头、弹道、组件效果、舰船专属加成和无人机系统，为模组作者提供更多设计空间。
- **竞技场**：新增类似 EHF 的舰队竞技场，支持自定义双方舰队、空间站、驾驶员和舰船配置，供玩家进行对战模拟与平衡测试。
- **统一客户端**：内置 EH Plus 数据库启用完整版与竞技场；选中新建模组或 Mods 文件夹中的外部模组则启用数据库编辑器（DBE）与原版配船编辑流程。模组列表支持新建独立模组。
- **无人机系统**：重新设计普通无人机和拦截机的生产、重建、增幅及回收机制，增加无人机弹射器、防御协议等组件；普通无人机偏向数量，拦截机偏向精英单位。
- **组件与配船**：新增一次性电池、自噬发电机、冲量阻尼器、大型能量波等组件，以及更多舰船和配置选项；优化科技树、自动开火设置、组件分类和列表操作。
- **本地化**：支持简体中文、繁体中文、英语和俄语。

## English

EH-C is an unofficial community modification based on Event Horizon v1.13.2, extending both gameplay and mod development capabilities.

- **Expanded modding interfaces:** New database fields, enums and configurable mechanics for ammunition, projectiles, component effects, hull-specific bonuses and drones.
- **Fleet arena:** An EHF-inspired arena for assembling two fleets, configuring stations, pilots and ships, and running simulated matches or balance tests.
- **Unified client:** The built-in EH Plus database enables Full mode and the arena. Selecting a newly created or external mod enables the database editor (DBE) and native ship fitting workflow. New mods can be created from the mod list.
- **Drone systems:** Revised production, rebuilding, upgrades and salvage, with drone launchers and defense protocols. Standard drones focus on numbers; interceptors fill the elite-unit role.
- **Shipbuilding and components:** New disposable batteries, autophagy generators, impulse dampers, large energy waves, additional configuration options, and improved tech trees, autofire settings, component categories and list controls.
- **Localization:** Simplified Chinese, Traditional Chinese, English and Russian.

## 0.2 下载与源码 / Downloads and source

在 [Releases](https://github.com/Creaya/EH-C/releases) 中查找 0.2 及其对应源码。若尚未显示，则公开发布仍在准备中。Look for 0.2 and its corresponding source on the Releases page; if it is not listed yet, publication is still pending.

以下是 0.2 最终本地交付文件的 SHA-256。The following SHA-256 checksums identify the final 0.2 delivery artifacts:

| File | SHA-256 |
|---|---|
| EH-C-0.2-Windows-x64.zip | `32912b59e29f4abd48168bac9531802f701135ebc76cf52fae710480362cb1f6` |
| EH-C-0.2-Android-arm64.apk | `e7f2b9f1db0112cfe7e241805d2bf26fc03a8be6c1f4ec3e1a6843b5bf611df2` |
| EH-C-0.2-Source.zip | `5f62be442f54828aae1027eb1f33e83e4073f5fc4db74ef19996f2b1c267abbf` |

对应源码为 **EH-C-0.2-Source.zip**，而非 GitHub 自动生成的仓库 ZIP；构建说明及第三方许可随对应源码提供。The corresponding source is **EH-C-0.2-Source.zip**, not GitHub's automatically generated repository ZIP. Build instructions and third-party licenses are provided with it.

已完成隔离 Unity 原生回归及独立构建。Windows 成品冷启动和 Android 真机覆盖升级尚未实测；升级前请备份存档。Isolated Unity regression and independent builds passed. Packaged Windows cold startup and on-device Android upgrade have not been tested; back up saves before upgrading.

基于 [Event Horizon by Pavel Zinchenko](https://github.com/PavelZinchenko/event-horizon-main)（GPLv3）。EH-C 为独立社区项目，并非官方发行版。 EH-C is an independent community project, not an official release.
