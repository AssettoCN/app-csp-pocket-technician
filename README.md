# 口袋技师（Pocket Technician）

在离线单人练习中随时微调车辆设置，在维修区外也能载入和保存调校。

这是 Assetto Corsa（神力科莎）Custom Shaders Patch（CSP）Lua 应用的中文独立版。

## 安装方式

可通过 OpenShelf 游戏内伴侣一键热装（[商店详情页](https://openshelf.acmods.cn/apps/csp-pocket-technician)）。如需使用 ZIP 安装，请按以下步骤操作。

1. 从 [Releases](https://github.com/AssettoCN/app-csp-pocket-technician/releases/tag/v0.4.1-cn.1) 下载 `app-csp-pocket-technician-v0.4.1-cn.1.zip`。请使用发布附件中的安装包。
2. 把 ZIP 拖入 Content Manager 确认安装，或将包内的 `apps/` 解压到游戏根目录。安装后，`assettocorsa/apps/lua/csp-pocket-technician/` 下应直接包含 `manifest.ini`、`csp-pocket-technician.lua`、`icon.png` 和 `LICENSE`，其余文件保持原有相对路径。
3. 进入赛道，在右侧应用栏中打开「口袋技师」。独立目录 `csp-pocket-technician` 可避免覆盖 CSP 自带的 `PocketTechnician`。使用 OpenShelf 伴侣时请安装 CSP 0.3.x（基线 0.3.1 build 4302+）。

## 使用说明与设置项

在离线单人练习中打开「口袋技师」，先把车停稳，再切换参数页。可调项目由车辆自身的 setup.ini 决定。

- **调节参数**　使用滑块或下拉列表修改数值。成对的左右轮参数可能联动，参数旁的按钮可以恢复默认值。
- **载入方案**　打开底部文件列表，从通用目录或赛道目录选择已有调校。载入提示提供恢复上一个方案的入口。
- **保存方案**　点击「保存」并填写调校名称。想保留原文件时请使用新名称，默认建议名带有时间戳。

## 上游来源与许可

- 原作者为 x4fab / AC Modders Team，来自 [ac-custom-shaders-patch/app-csp-defaults 的 PocketTechnician 目录](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/PocketTechnician)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。上游版本 `0.4.1`，中文独立版 `0.4.1-cn.1`。
- 沿用 [MIT 许可证](LICENSE)。[改动说明与汉化对照表](NOTICE.md) 列出了界面译文及原样保留的文件。
