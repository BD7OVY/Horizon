# Horizon · 多主题海外信息差雷达（BD7OVY 自用版）

> 基于 [Thysrael/Horizon](https://github.com/Thysrael/Horizon) 的个人定制部署：四栏中文简报 + 智谱免费模型 + GitHub Pages 归档 + WxPusher 标准推送。

## 现在怎么用

每天北京时间**凌晨约 02:37** 自动生成并发布，**早晨 07:15** 推送通知，确保 8 点前收到、又不至于太早打扰：

1. 采集最近 **72 小时**内的海外 RSS + Bluesky 关键词帖子（约 40 条/天；垂直源多为周更，24 小时窗口抓不到东西）
2. 智谱 **GLM-4.7-Flash**（永久免费）按 4 个 Profile 分别打分、生成中文卡片：
   - **业余无线电雷达** `ham-radio`：ARRL / AMSAT / AMSAT-UK / IARU / RSGB + Bluesky `ham radio`、`SSTV`
   - **航天与深空雷达** `space-flight`：NASA / Spaceflight Now / SpaceNews / ESA Space Science + Bluesky `rocket launch`
   - **芯片与算力雷达** `silicon-gpu`：NVIDIA CUDA Blog / SemiAnalysis / SemiEngineering + Bluesky `CUDA`
   - **AI 创作者雷达** `ai-creator`：Hacker News（top 20、score ≥150）+ Simon Willison
3. 发布到 <https://bd7ovy.github.io/Horizon/>（历史全保留）；随后由 `bd7ovy.github.io` 仓库的 `horizon-blog-sync.yml` 同步到博客 <https://bd7ovy.github.io/blog/index.html>（按日期倒序排列）
4. 北京时间早晨 07:15 由 `daily-push.yml` 把当天中文简报推送到 **WxPusher App**（手机/电脑实时收，附 Pages 链接），并在后台保留消息历史

日常用法：**看 WxPusher 提醒，点链接或去 Pages 站看完整版**。卡片里若有「信息缺口」区块，表示来源为海外协会/技术渠道/社区首发，中文圈暂未见汇总——它只按来源与材料判断，不做联网核验，也不等于断言国内一定没人报道。

## WxPusher 后台留历史（标准推送）

官方限制：**极简推送 SPT 无法管理历史消息**，只在 App 消息列表能看到；要在管理后台「消息管理 → 消息历史」留下记录，必须改用标准推送（应用 + `appToken` + `UID`）。SPT 不能转换成 `appToken` / `UID`，所以需要单独建一次应用：

1. 打开 <https://wxpusher.zjiecode.com/admin/>，微信扫码登录 → 新建一个应用（如「Horizon 海外信息差雷达」），回调地址留空
2. 左侧菜单 **appToken** 复制 `AT_` 开头的密钥
3. 在该应用「关注订阅」里用**同一个微信**扫码/点链接订阅；然后在 WxPusher 客户端「我的」或后台「用户列表」复制 `UID_` 开头的 UID
4. 在本仓库 Settings → Secrets → Actions 新增 `WXPUSHER_APP_TOKEN`、`WXPUSHER_UID`

配齐后 workflow 自动优先走标准推送，日志显示 `WxPusher mode: standard (后台留历史)`；没配齐时自动回退 `WXPUSHER_SPT`，不影响收消息。

注意：WxPusher 官方只保证**约 7 天**的历史消息，之后会不定时清理。要长期归档看 GitHub Pages（历史简报全部保留，`keep_files: true`）。

## Actions Secrets

在 <https://github.com/BD7OVY/Horizon/settings/secrets/actions> 中已全部配置好：

| Secret 名 | 作用 |
|---|---|
| `ZHIPU_API_KEY` | 调用智谱永久免费模型 `glm-4.7-flash` |
| `WXPUSHER_APP_TOKEN` | 标准推送的应用密钥（后台留历史） |
| `WXPUSHER_UID` | 标准推送的收件人 UID |
| `WXPUSHER_SPT` | 极简推送兜底；标准推送配齐后自动让位 |

密钥只存 Actions Secrets，不在仓库代码里。可在 Actions 页面点 **Run workflow** 手动补跑：`daily-summary.yml` 重新生成并发布，`daily-push.yml` 立即推送最新一份简报。

## 关键限制（实测结论）

- **Reddit 接不了**：GitHub Actions 的数据中心 IP 被 Reddit 匿名访问全挡（HTML/JSON 403、RSS 429），6 个板块抓到 0 条；公共 RSSHub 实例也不可用。已从配置移除，避免每次报一堆错。
- **X / Twitter 暂未接**：Horizon 只支持 Apify（付费积分、需 `APIFY_TOKEN`）或 Playwright + 登录 cookie（GitHub Actions 无人值守下 cookie 会过期）。要接 X，最稳是申请 Apify 免费额度后加 `sources.twitter` 配 `mode: "apify"` + `keywords`。
- **Facebook 没有原生源**：需登录，Horizon 不支持，不建议硬接。
- **未来几天的火箭发射计划表**：Horizon 按「发布时间」取 24 小时窗口，不是事件日历；Spaceflight Now / SpaceNews 的发射排期新闻会进「航天与深空雷达」的 `schedule` 区块，但严格意义的「未来 7 天发射时刻表」需要单独抓发射日历（如 Spaceflight Now Launch Schedule / Next Spaceflight）另做一个板块。
- **信息差判定**：`info_gap` 是编辑规则而非联网比对；要严格标注「国内是否已报道」，需再加国内关键词检索做对照。

## 为什么限速这么保守

智谱免费模型 `glm-4.7-flash` 用并发 5 + 1 秒节流时，98 条内容里 90 条分析被 429 打断（1302 账户速率限制 / 1305 模型繁忙），日报只剩 2 条 AI 旧闻。现已按官方建议收紧：

- `throttle_sec: 4.5`（约 13 次/分钟）、`analysis_concurrency: 1`、`enrichment_concurrency: 1`
- `ai.languages: ["zh"]`（只出中文，省一半摘要调用）
- 采集量压到约 25 条/天，关掉 429 频发的 GDELT 与 Google News，HN 提高到 score ≥150

实测 43 条采集、42 条分析成功（1 次 429），四栏配额下选出 10 条，运行约 18 分钟。

## 自定义 Profile 放在哪

四个自定义 Profile 在仓库 `custom_profiles/` 下（各含 `profile.json`、`match.md`、`analysis.md`、`enrichment.md`），运行时由 workflow 复制进 `profiles/`。**不要直接放进 `profiles/`**——上游 CI 测试硬编码了内置 6 个 Profile 的顺序，放进去会让 CI 变红。

调整筛选松紧：编辑 `data/config.github.json` 的 `processing.profile_settings`（当前三个垂直栏 4.5、`ai-creator` 7.0，越高越精）。另在 `digest` 里用 `group_by: "profile"` + `category_groups` 给四栏各设 `limit: 3`，AI 栏再热也只占 3 条，避免「入选清一色 AI」。

## 常用调整

- 加 RSS 源：往 `sources.rss` 加 `{"name","url","category","profile"}`，Profile 填四个 ID 之一。
- 加 Bluesky 关键词：往 `sources.bluesky.keywords` 加 `{"query","profile","min_likes"}`。
- 改生成 / 博客同步 / 推送时间：生成在 `.github/workflows/daily-summary.yml`（UTC `'37 18 * * *'` = 北京时间 02:37），博客同步在 `BD7OVY/bd7ovy.github.io` 仓库的 `.github/workflows/horizon-blog-sync.yml`（UTC `'15 20 * * *'` = 04:15），推送在 `.github/workflows/daily-push.yml`（UTC `'15 23 * * *'` = 北京时间 07:15）。**三个都特意避开整点**：UTC 00:00 / 20:00 是 GitHub 定时任务最拥堵的时段，实测排队延迟约 5 小时（推送曾拖到下午 13 点）。
- 改每栏条数 / 总量上限：`digest.category_groups.*.limit`（当前各 3）、`digest.max_items`（当前 12）。
- 想改回豆包：`ai` 块换成 `provider=doubao / model=doubao-seed-2-1-lite-260915 / base_url=https://ark.cn-beijing.volces.com/api/v3 / api_key_env=DOUBAO_API_KEY`，workflow 的 Secret 同步换成 `DOUBAO_API_KEY`，并添加对应 Secret。豆包按量后付费，新账号「安心体验模式」每模型送 50 万 token、用完自动停。
