# 2026 点播 retry 验播（luna-rule）

- **代码仓库**：`~/lua/projects/luna-rule-2/luna-rule`
- **验播分支**：`5994_2026_testbroadcast`（参考 2025 `5539_251224_support_retry`）
- **需求**：PMS VIDEODEV-5994，Wiki [2026 VRS功能验播](https://iq.feishu.cn/wiki/BxG1w0slmijksvkLPJncKB27nRc) §3.2 点播

## Retry 链路（master 已有 + 验播补丁）

1. 端上首请求带 `sr=1`（允许 retry 提示）。
2. `log.lua` 末尾 `retry_utils.process_retry`：若 `data.st`（或顶层 `code`）落在云配 `retry_code`（默认含 `801/802/803/806/807/1513` 等），且当前 `host` 在 `retry_domain` 列表，则在 JSON 写入 `nr`（机房_code_st）与 `rd`（`retry-` + 原 host）。
3. 端上二请求带 `nr`/`rd`，`Host` 切到 retry 域名（如 `retry-cache.video.iqiyi.com`，与正式域同机，hosts 见 Wiki §环境绑定）。
4. **retry 域成功时**：验播在飞鲨拉数后（`fetch_data_validate`，`fetch_video_data` 之后）对 case101–103 tvid 调用 `apply_retry_resolution_limit`（`must_no_rate`，去掉 **bid ≥ `P.VIDEO_BID_720P`（500）**），仅 **bid &lt; 720p** 档位进入后续选流，便于端上确认走了 retry。
5. **流程降级**：`drm_degrade` / `mus_degrade` 打开时，`mix_process` 内 `retry_utils.flow_degrade` 可触发 drm→mus、mus→stable；`direct_2_stable` 在验播分支还对 **dash-stable case1–9 tvid** 以及 `nr` 第三段 **`1513`**（CPU 限流等）直打 stable。

## 验播 hack 一览（`p911/util/broadcast_verify.lua`）

| 场景 | Wiki 节目 | tvid | 正式域行为 | retry 域行为 |
|------|-----------|------|------------|--------------|
| 环境探测 | 拯救兔王星 | `8795447709518500` | `ERR_APDL`（498） | 同左 |
| HTTP≥400 | 小城良方 ep10 | `6168354560245000` | HTTP **500**（`pre_check` + `5xx.lua`） | 正常 200，**仅 bid&lt;720p** |
| HTTP≥400 | 小公主 ep10 | `5984658580328900` | 同上 | 同上 |
| **case102** 超时 | 小城良方 ep11 | `5063772187966100` | 正式域 **sleep 180s** | 正常请求（不 sleep）+ **仅 480p** |
| **case102** 超时 | 小公主 ep11 | `7665998197127800` | 同左 | 同左 |
| **case103** 业务 retry | 小城良方 ep12 | `4965907954534400` | **`st=801`** | 正常 + **仅 480p** |
| **case103** 业务 retry | 小公主 ep12 | `7288980248718400` | **`st=801`**（与主站同一类错误） | 正常 + **仅 480p** |
| case101–103 端不支持 retry | 上表 ep10–12 六集 | 同上 | 任意 Host，**无 `sr=1`** → **`A00000` + `st=450`** | 同上 |

说明：Wiki §4 **case103** 只验「业务错误码 retry」一条能力；演练统一用 **st=801**（在默认 `retry_code` 内，且可走 mus→stable 降级链路）。**case104** 见 [`2026_点播_case104_会员熔断.md`](2026_点播_case104_会员熔断.md)；**case105** 见 [`2026_点播_case105_707降级.md`](2026_点播_case105_707降级.md)；**case106** 见 [`2026_点播_case106_自动播放预加载.md`](2026_点播_case106_自动播放预加载.md)。

## 自测 curl 要点

- 正式：`Host: cache.video.iqiyi.com`
- Retry：`Host: retry-cache.video.iqiyi.com`（或 Gitv 对应 retry 域）
- 首请求须带 **`sr=1`**（端声明支持 retry）；**不带 `sr=1`** 打 ep10–12 验播 tvid 应得 **`st=450`**，不会进 HTTP 500 / sleep / 801 mock
- 业务 JSON retry：收到带 `nr`/`rd` 后，二请求原 query + `nr` + `rd` 并改 Host
- HTTP 500 场景：首请求可能直接 500，端侧 / 5xx 路径与业务 JSON retry 并存，以 Wiki 用例为准

## 本地 OpenResty

见 `~/ai/agents/lua/AGENTS.md`：`build-nginx-dev.sh`、同步 `luna-rule` 后 `reload-openresty.sh`。

## 与 dash-stable 分工

- **case1–9**：`~/java/workspace/dashstable-workspace/dash-stable` 分支 `5994_2026_testbroadcast`
- **case100+ / §3.2**：本仓库（retry case101–103、case104 会员熔断、case105 707 降级、case106 自动播/预加载 enforce）