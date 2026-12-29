# LibreTV 自动源列表（GitHub Actions 方案）

每天定时拉取社区点播源目录，逐个实测「真能搜到结果」，合并去重后生成
`sources.json`；同时拉取直播源合并去重生成 `live.m3u`。产物提交回本仓库，
LibreTV 订阅这个 JSON，每 24h 静默刷新。

## 目录结构

```
.
├── build_sources.py                      # 源探测 + 列表构建脚本
├── .github/
│   └── workflows/
│       └── update-sources.yml            # 定时任务（每天 02:00 北京时间）
├── sources.json                           # 产物：点播+直播订阅（Actions 跑完生成）
└── live.m3u                               # 产物：直播频道（Actions 跑完生成）
```

## 部署步骤

1. **GitHub 新建公开仓库**（建议 Public，raw 地址才能被 LibreTV 读到），名字随意，例如 `libretv-sources`。
2. 把本目录文件推上去（目录结构不能错）。
3. **开写权限**：仓库 → `Settings` → `Actions` → `General` → 拉到最下
   `Workflow permissions` → 选 **Read and write permissions** → `Save`
   （不开的话 Actions 跑完无法把产物提交回去，会 403）。
4. **手动跑一次**：仓库 → `Actions` → 左侧选 `update-sources` → 右侧 `Run workflow`，
   等约 1 分钟。跑完根目录会出现 `sources.json`、`live.m3u`。
5. **拿订阅地址**（把下面两处换成你的用户名和仓库名）：

   ```
   https://raw.githubusercontent.com/<你的GitHub用户名>/<仓库名>/main/sources.json
   ```

   国内 raw 时通时不通，拉不到就换 jsDelivr CDN：

   ```
   https://cdn.jsdelivr.net/gh/<你的GitHub用户名>/<仓库名>@main/sources.json
   ```

   （jsDelivr 有缓存，更新后可能要等一会儿才生效。）

6. **接进 LibreTV**：改 `docker-compose.yml` 加环境变量：

   ```yaml
   environment:
     - PASSWORD=${PASSWORD:?请在 .env 中设置 PASSWORD}
     - DEFAULT_SUBSCRIPTIONS=["https://raw.githubusercontent.com/<你的GitHub用户名>/<仓库名>/main/sources.json"]
   ```

   重新部署 `docker compose up -d`。之后首次访问自动导入，超 24h 启动时静默刷新；
   源管理 → 数据源订阅里条目上的 ⟳ 可随时手动同步。

## 常用调整

| 想做什么 | 改哪里 |
|:--|:--|
| 立即更新源列表 | Actions → Run workflow |
| 改筛选关键词 / 超时 / 并发 | `build_sources.py` 顶部 `KEY`、`TIMEOUT`、`WORKERS` |
| 加自己的私有源 | `build_sources.py` 里的 `FALLBACK` 列表 |
| 改执行时间 | `update-sources.yml` 里的 `cron`（UTC 时间） |
| 关闭直播源 | 工作流 env 加 `SKIP_LIVE: "1"`，或脚本环境变量 |
| 成人源改为保留并打标记 | 工作流 env `FILTER_ADULT` 改为 `"0"` |

## 说明

- 脚本只读取第三方公开接口的元数据，不下载、不存储任何视频内容。
- 源列表会随时间漂移，脚本只保证「跑的那一刻是准的」。
- 请自行遵守当地法律法规，不要把实例或源列表公开传播。
