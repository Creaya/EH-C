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

## 下载与源码 / Downloads and source

**[下载最新正式版 / Download the latest release](https://github.com/Creaya/EH-C/releases/latest)**

请从所选版本的发布页下载 Windows x64 或 Android ARM64 安装包，以及同一版本的 `EH-C-<version>-Source.zip` 对应源码和 `SHA256SUMS.txt` 校验文件。GitHub 自动生成的 Source code ZIP/TAR 不是完整对应源码。升级前备份存档；Android 覆盖升级及旧存档迁移尚未在真机验证，请勿卸载旧版或清除应用数据。

Download the Windows x64 or Android ARM64 package from the selected release, along with its matching `EH-C-<version>-Source.zip` and `SHA256SUMS.txt`. GitHub's automatically generated Source code archives are not the complete corresponding source. Back up saves before upgrading; Android in-place upgrade and old-save migration have not been verified on a real device. Do not uninstall the previous version or clear app data.

[全部历史版本 / All releases](https://github.com/Creaya/EH-C/releases)

## 0.2.1 修复版 / Patch release

[0.2.1 正式发布页 / 0.2.1 release](https://github.com/Creaya/EH-C/releases/tag/v0.2.1)。以下校验值仅对应 0.2.1。The following patch notes and checksums apply to 0.2.1.

- 修复七张矩形组件贴图装配时的拉伸，替换巨型燃料电池和巨型装甲电池的透明四横罐贴图。
- 补齐 DBE 825 个字段和 552 个枚举显示标签的简中、繁中、英文及俄文，并改善常用操作界面的翻译。部分异常诊断仍可能显示中文。
- 保持游戏平衡数据不变；Windows 和 Android 均完成对应源码独立重建。

- Fixed installed rendering of seven rectangular component sprites and replaced the two giant battery illustrations with transparent four-cylinder artwork.
- Added four-language DBE display labels for 825 fields and 552 enum entries, plus common UI messages. Some exceptional diagnostic messages may remain in Chinese.
- Gameplay balance data is unchanged; independent builds from the corresponding source passed for Windows and Android.

| File | SHA-256 |
|---|---|
| EH-C-0.2.1-Windows-x64.zip | `3f0b6706a42f0b0d979dbb12a35877d07134bc241c73fa7beb867e5173e8a57d` |
| EH-C-0.2.1-Android-arm64.apk | `b6628d22d1223e3801d6720ba91a00a496547368e7d30c3948580a14363c8d25` |
| EH-C-0.2.1-Source.zip | `330cbab936b8f7b27219916aec377d6b6fd95df6d4988323f5fd896c9311bb24` |

对应源码为 **EH-C-0.2.1-Source.zip**，而非 GitHub 自动生成的 ZIP。装配拖拽、旋转、跨进程保存重开、Windows 成品冷启动及 Android 真机覆盖升级未实测；升级前备份存档。
The corresponding source is **EH-C-0.2.1-Source.zip**, not GitHub’s automatically generated archive. Manual drag, rotation, cross-process save/reopen, packaged Windows cold startup and on-device Android upgrade remain untested. Back up saves before upgrading.

## 0.2 历史版本 / Archived release

[0.2 历史版本 / Archived 0.2 release](https://github.com/Creaya/EH-C/releases/tag/v0.2)。以下文件仅对应 0.2，不是当前推荐下载。These files identify 0.2 only, not the recommended current download.

以下是 0.2 最终本地交付文件的 SHA-256。The following SHA-256 checksums identify the final 0.2 delivery artifacts:

| File | SHA-256 |
|---|---|
| EH-C-0.2-Windows-x64.zip | `32912b59e29f4abd48168bac9531802f701135ebc76cf52fae710480362cb1f6` |
| EH-C-0.2-Android-arm64.apk | `e7f2b9f1db0112cfe7e241805d2bf26fc03a8be6c1f4ec3e1a6843b5bf611df2` |
| EH-C-0.2-Source.zip | `5f62be442f54828aae1027eb1f33e83e4073f5fc4db74ef19996f2b1c267abbf` |

对应源码为 **EH-C-0.2-Source.zip**，而非 GitHub 自动生成的仓库 ZIP；构建说明及第三方许可随对应源码提供。The corresponding source is **EH-C-0.2-Source.zip**, not GitHub's automatically generated repository ZIP. Build instructions and third-party licenses are provided with it.

已完成隔离 Unity 原生回归及独立构建。Windows 成品冷启动和 Android 真机覆盖升级尚未实测；升级前请备份存档。Isolated Unity regression and independent builds passed. Packaged Windows cold startup and on-device Android upgrade have not been tested; back up saves before upgrading.

基于 [Event Horizon by Pavel Zinchenko](https://github.com/PavelZinchenko/event-horizon-main)（GPLv3）。EH-C 为独立社区项目，并非官方发行版。 EH-C is an independent community project, not an official release.
