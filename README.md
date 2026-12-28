# Pokémon Champions Ranked Data (`Tinyyysky/pokemon-champions-data`)

纯数据静态托管仓库：为桌面网页端与 Android 客户端提供《宝可梦冠军》游戏内排位使用率全量 JSON 数据（通过 jsDelivr CDN 高速分发，自动对比北京时间 `UTC+8` 统计截止时间）。

- 自动化抓取与推送脚本已迁移至独立 **Private** 仓库，仅当统计截止时间更新时覆写本仓库 `data/` 并以单提交强推刷新，保持仓库体积最小。
- 本地也可运行 `sync_and_publish.bat` 手动触发更新。

## 客户端访问地址

- `https://cdn.jsdelivr.net/gh/Tinyyysky/pokemon-champions-data@main/data/meta.json`
- `https://cdn.jsdelivr.net/gh/Tinyyysky/pokemon-champions-data@main/data/rankings_double_m-9.json`
- `https://cdn.jsdelivr.net/gh/Tinyyysky/pokemon-champions-data@main/data/rankings_single_m-9.json`
