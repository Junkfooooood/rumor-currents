# 传闻洋流 · Rumor Currents

一款离线单人城市经营游戏。从潮汐镇的一张收货单开始，跟着街坊的转述，查出消息在哪一站变了样。你可以核实货单、扩音通知、铺路建楼，再开埠望潮港，到晴川洲建立第三座城。

**[下载单机版 v1.0.0](https://github.com/Junkfooooood/rumor-currents/releases/tag/v1.0.0)**　·　[游玩与存档说明](https://github.com/Junkfooooood/rumor-currents/releases/download/v1.0.0/Play-Guide-zh-CN.txt)　·　[SHA-256 校验表](https://github.com/Junkfooooood/rumor-currents/releases/download/v1.0.0/SHA256SUMS.txt)

## 选择一个版本

| 设备 | 下载 | 安装方式 |
| --- | --- | --- |
| macOS 13 及以上，Apple 芯片或 Intel | [Mac 通用版 DMG](https://github.com/Junkfooooood/rumor-currents/releases/download/v1.0.0/RumorCurrents-1.0.0-macOS-universal.dmg) | 打开镜像，把游戏拖进「应用程序」 |
| Windows 10 / 11，64 位 | [Windows 安装程序 EXE](https://github.com/Junkfooooood/rumor-currents/releases/download/v1.0.0/RumorCurrents-1.0.0-Windows-Setup.exe) | 双击安装，自动选择 x64 或 ARM64 |
| Windows，Intel 或 AMD 处理器 | [x64 免安装 ZIP](https://github.com/Junkfooooood/rumor-currents/releases/download/v1.0.0/RumorCurrents-1.0.0-Windows-x64-Portable.zip) | 完整解压后打开「传闻洋流.exe」 |
| Windows，ARM64 处理器 | [ARM64 免安装 ZIP](https://github.com/Junkfooooood/rumor-currents/releases/download/v1.0.0/RumorCurrents-1.0.0-Windows-ARM64-Portable.zip) | 完整解压后打开「传闻洋流.exe」 |

下载完成后即可断网安装和游玩。游戏自带运行环境、地图与 42 篇传闻原稿，无需注册或登录。GitHub 自动生成的 Source code 压缩包仅包含此下载页的文件。

## 第一次进城

- 从「开始经营」进入潮汐镇，跟着阿澄完成第一课。想先看大城市，可在标题页选「试玩望潮港」或「满级潮汐镇」。
- 按 **F** 显示消息路线。打开「城市传播树」，选中一条转述，比较原话、改写和居民的实际行动。
- 在「菜单 → 存档与迁移」保存或导出。进城后正常退出会备份当前市长的城市，合计保留最近 5 份。

网页版进度可从「菜单 → 模拟参数与数据 → 快照与数据」下载。在桌面版标题页选「本机档案 → 存档与迁移 → 导入快照」，选择 `.rysnap` 或 `.rysnap.gz`。导入会建立独立档案，可切换回原有进度。两台电脑之间也能用快照迁移。

## 版本说明

本版基于第五轮三城试玩第 12 版制作。Mac 使用本地签名，尚未经过 Apple 公证。Windows 尚无发行商数字签名，系统可能提示无法验证发行者。

已在 Apple 芯片 Mac 上实测，在 Wine 中验证了 Windows x64 的安装、游玩、存档和卸载。原生 Intel Mac 和 Windows 真机仍待验证。强制使用 Rosetta 转译 Intel 版本时启动较慢，Apple 芯片 Mac 请直接运行通用版。

海岸与地理数据来自 [© OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，采用 ODbL 1.0。地形来自 [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)、USGS 与 NOAA。运行库许可随游戏附带。
