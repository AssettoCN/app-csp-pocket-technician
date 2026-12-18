# 口袋技师的上游来源与改动说明

- 上游仓库为 [ac-custom-shaders-patch/app-csp-defaults](https://github.com/ac-custom-shaders-patch/app-csp-defaults)，取自 [`PocketTechnician/`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/7b9a279919ecc44cf0903dbb30547c53d03a2561/PocketTechnician)。
- 固定提交为 [`7b9a279919ecc44cf0903dbb30547c53d03a2561`](https://github.com/ac-custom-shaders-patch/app-csp-defaults/commit/7b9a279919ecc44cf0903dbb30547c53d03a2561)。
- 原作者为 x4fab / AC Modders Team。原始 [MIT 许可证](LICENSE) 保留 `Copyright (c) 2023 AC Modders Team`。

## 改动清单

1. 将主脚本 `PocketTechnician.lua` 改名为 `csp-pocket-technician.lua`，对应独立安装目录 `apps/lua/csp-pocket-technician/`。
2. 更新应用元数据和窗口名称。保留 `[CORE]`、窗口 ID、入口、尺寸、标志及其他配置。
3. 翻译主脚本中的用户界面文案，保留原有逻辑、参数、格式占位符、存储键、路径和显式 ImGui 标识。车辆定义的调校页签、项目名称和排序使用原车数据，可能显示英文。
4. 增加中文使用说明与本文件。安装包只包含应用文件和上游许可。

## 未改动文件

根目录 `LICENSE` 与上游仓库根目录原文逐字节一致。以下文件与上游 `PocketTechnician/` 中的对应文件逐字节一致。

`icon.png`

## manifest.ini 对照

| 行号 | 字段 | 上游 | 中文独立版 |
| --- | --- | --- | --- |
| 2 | `NAME` | `Pocket Technician` | `口袋技师` |
| 3 | `AUTHOR` | `x4fab` | `x4fab / AssettoCN 汉化` |
| 4 | `VERSION` | `0.4.1` | `0.4.1-cn.1` |
| 5 | `DESCRIPTION` | `Change setup of your car everywhere in offline practice sessions.` | `在离线单人练习中随时微调车辆设置，在维修区外也能载入和保存调校。` |
| 7 | `URL` | `https://github.com/ac-custom-shaders-patch/app-csp-defaults/tree/main/PocketTechnician` | `https://github.com/AssettoCN/app-csp-pocket-technician` |
| 21 | `NAME` | `Pocket Technician` | `口袋技师` |

## csp-pocket-technician.lua 汉化对照

行号对应上述固定提交的主脚本。表中保留换行转义和格式占位符。

| 行号 | 原文 | 译文 |
| --- | --- | --- |
| 18 | `Front` | `前轴` |
| 19 | `Rear` | `后轴` |
| 122 | `Pocket Technician can help you change car setup outside of pits, but only in single-player practice sessions. Have to keep things fair.` | `口袋技师可让你在维修区外调整车辆。为保证公平，仅限单人练习使用。` |
| 124 | `OK` | `确定` |
| 190 | `Reset to default` | `恢复默认值` |
| 216 | `Unsaved` | `未保存` |
| 231 | `Setup “%s” loaded` | `已载入调校「%s」` |
| 248 | `Save` | `保存` |
| 249 | `Save setup?` | `保存调校？` |
| 249 | `Setup name:` | `调校名称` |
| 250 | `Save` | `保存` |
| 250 | `Cancel` | `取消` |
