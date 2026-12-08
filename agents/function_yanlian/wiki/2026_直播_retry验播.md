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

## 演练机（当前）

| 项 | 值 |
|----|-----|
| IP | **`10.32.231.174`**（Wiki 示例 **111.31.104.143** 可并存） |
| Lua | **`/opt/soft/nginx/conf/lua/p918/util/broadcast_verify.lua`** |
| 部署 | 跳板 **`ssh -p 443 root@10.63.5.53`** → **`ssh root@10.32.231.174`**；`base64` 写文件后 **`nginx -t` + reload** |
| 对齐提交 | **`live-luna-rule`** **`184710b1f`**（Feishu lp）；验播机 **`broadcast_verify` md5** **`1606a5ab718937d1179d6f0bcdb85094`** |

---

## Venus 回放（case211–213）

1. **拉模板**：`python3 ~/ai/brain/skills/venus-log-query/scripts/fetch-recent-logs.py -k live-access`，`src=02022001010000000000`、`code=A00000` 的 `GET /live?…` 行。
2. **只换 `lp`** 为上表对应 id；**`tm`** 用 **`now+120s`（秒）**（勿设过远未来，否则 **`A00020` Time expired**）。
3. **重算 `vf`**：`MD5(strip_vf(sign_uri) + key)`，`strip_vf` 去掉 `vf`/`_debug`/`_luadebug`/`k_hot_data`（同点播 case106 脚本）。
4. **key**：`~/ai/agents/lua-live/nginx-dev/play-nginx/html/rule-data.json` → **`src_key.src_key_online['/live']['02022001010000000000_v1'].latest`**（例 **`o1cmec973m7qqw5cg93u5k1gsuw1i7uk`**）。
5. **curl 演练机**：`--resolve live.video.iqiyi.com:80:10.32.231.174`；retry 场景 URL 用 **`retry-live.video.iqiyi.com`** 且 **`--resolve`** 同名（勿仅用 Host 改域）。
6. 建议 query 带 **`qa_from=QATEST`**。演练机直连 **`real_live_lp`** 对新 lp 可能 **`A00004`**，仍以带签名的 **`/live` retry** 为准。

**case200**：`before_request` 在签名校验前短路，**可不重算 vf**；`lp=2460744008784123` → **`A00789`**（无 `data`）。

---

## 验收记录（`10.32.231.174`，2026-12-08）

| Case | 记录文件 | 结果 |
|------|----------|------|
| **200** | [`venus-live-case200-drill.json`](venus-live-case200-drill.json) | **PASS** |
| **211** | [`venus-live-case211-drill.json`](venus-live-case211-drill.json) | **PASS**（正式 **HTTP 500** / retry **bid 300** / 无 sr **A00406**） |
| **212** | [`venus-live-case212-drill.json`](venus-live-case212-drill.json) | **PASS**（正式 **curl -m 20 exit 28** / retry 出流 / 无 sr 门控） |
| **213** | [`venus-live-case213-drill.json`](venus-live-case213-drill.json) | **PASS**（正式 **A00003+st=800** / retry 出流） |

---

## 修订

- 初版：从 5538 抽离 `broadcast_verify`；case213 正式域 **A00003 + st=800**。
- **2026-12-08**：lp 对齐飞书；**case200–213** 演练机复验 **PASS**；见上表 JSON。