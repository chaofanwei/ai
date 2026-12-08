# 2026 直播 retry 验播（case200 / 211–213）

> 代码分支：**`5994_2026_testbroadcast`**（`~/lua/projects/live-luna/live-luna-rule`）  
> 集中配置：**`p918/util/broadcast_verify.lua`**  
> 演练机 Wiki：**`111.31.104.143`**，hosts 绑 `live.video.iqiyi.com` / `retry-live.video.iqiyi.com`（及 gitv 域）  
> **电商** case201–203 **本年度暂不验**（节目侧问题）。

---

## Case 与 lp（与 2025 分支 `5538_251224_retry_support` 普通直播对齐）

| Case | Wiki 节目 | lp | 行为 |
|------|-----------|-----|------|
| **200** | vrs直播演练节目0 | `4377118218905123` | **`before_request`** 直接 **`code=A00789`**（不拉后端） |
| **211** | vrs直播演练节目2 | `2460744008784123` | 正式域 **HTTP 500**（`5xx.lua` 勿改成 200+st=1500）；retry 域 **200**，**bid&lt;720p（`bid@gte=500` 滤掉）** |
| **212** | vrs直播演练节目4 | `1348139978138523` | **正式域 sleep 180s**；**retry 域** 正常 200（可配合仅 480p）；端上超时后走 retry |
| **213** | vrs直播演练节目6 | `5990273738778223` | 正式域 **A00003** + **st=800**；retry 成功且仅 480p |

（2025 `5538` 曾对 3 个 lp 分别模拟多种业务 **st**；2026 固定 **st=800** 后只保留节目 6 对应 **一个 lp**，若飞书 Wiki 节目表 lp 不同请改 `BIZ_ERR_LPS`。）

若飞书 Wiki 节目表更新了 lp，以 Wiki 为准，改 **`broadcast_verify.lua`** 中常量即可。

---

## 端上约定

- Retry 演练片（211–213）须带 **`sr=1`**，否则 **`code=A00406`**（`data.st=450`）。
- Retry 成功时 **`RETRY_RESOLUTION_FILTER`**：`bid@gte=500` + 两位 bid 的 720p 及以上档位（5/6/10/14–19/22/23/26，与 5538 一致）。

---

## 接线位置

| 阶段 | 文件 | 调用 |
|------|------|------|
| 拉数据前 | `p918/rules/before_process.lua` | `before_request`（含 case200 **A00789**、211–213） |
| 码流过滤 | `p918/rules/stream_filter.lua` | `apply_retry_resolution_limit` |

---

## 本地调试

见 **`~/ai/agents/lua-live/AGENTS.md`**：本机 **9090**，`Host: live.video.iqiyi.com`，`/live?lp=...&sr=1`。

---

## 修订

- 初版：从 5538 抽离 `broadcast_verify`；case213 正式域 **A00003 + st=800**。