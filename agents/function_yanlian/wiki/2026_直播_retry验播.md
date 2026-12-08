# 2026 直播 retry 验播（case200 / 211–213）

> 代码分支：**`5994_2026_testbroadcast`**（`~/lua/projects/live-luna/live-luna-rule`）  
> 集中配置：**`p918/util/broadcast_verify.lua`**  
> 演练机 Wiki：**`111.31.104.143`**，hosts 绑 `live.video.iqiyi.com` / `retry-live.video.iqiyi.com`（及 gitv 域）  
> **电商** case201–203 **本年度暂不验**（节目侧问题）。

---

## Case 与 lp（与飞书 [2026 VRS功能验播](https://iq.feishu.cn/wiki/BxG1w0slmijksvkLPJncKB27nRc) §验证节目 / §case200–213 一致）

| Case | Wiki 节目 | lp | 行为 |
|------|-----------|-----|------|
| **200** | 长期livenet6免费中台节目 | `2460744008784123` | **`before_request`** 直接 **`code=A00789`**（不拉后端） |
| **211** | 2026年VRS验播 | `1320866339318923` | 正式域 **HTTP 500**（`5xx.lua` 勿改成 200+st=1500）；retry 域 **200**，**bid&lt;720p（`bid@gte=500` 滤掉）** |
| **212** | 海外直播后门需求 | `2396570741086123` | **正式域 sleep 180s**；**retry 域** 正常 200 + 720p 以下；端上超时后走 retry |
| **213** | 长期DRM免费测试 | `4173368093621323` | 正式域 **A00003** + **st=800**；retry 成功且 720p 以下 |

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