## 背景
最近要做 [2026 VRS功能验播](https://iq.feishu.cn/wiki/BxG1w0slmijksvkLPJncKB27nRc) ，可以通过本机的lark-cli阅读

dash-stable 的代码位于：~/java/workspace/dashstable-workspace/dash-stable  ,2025年的演练时做了个演练的分支见 `5534_20251224_testbroadcast` ，可以参考这个基于最新的master分支建个验证分支，并结合今年的验证wiki实现对应功能，相关stable的代码修改请直接修改这个目录下面的即可。

**stable 已收口、转点播前请先读：** [`wiki/2026_stable验播收口与点播交接.md`](wiki/2026_stable验播收口与点播交接.md)（演练机、Venus、各 case 状态、产物索引、点播边界）。

## AV1 stable 联调（推荐流程）

1. **case 与 T 码位**：case2 需 case1 第 2–5 位为 1；case3 需 2–4、6；case4 需 2–4、7。
2. **Venus 找设备**：先用 **case1 tvid**（主站 ep1）拉 `ut=1`、`src=02022…`、`puma`+`hpck`、`A00000` 请求。
3. **筛能力**：**tvid 已是 case1**，用 `broadcast_t_code.py` 从 `k_ft*` 本地算 `Txxxxxx`（对齐 `getCheckCode`），锁定合格 **`k_uid`**。
4. **验 case2/3/4**：**只替换 `tvid`**（必要时换该集 `vid`），`k_uid`/`k_ft*`/`pck` 不变，再打 stable。

全文：`wiki/av1-stable-完整测试步骤.md`；SQL：`scripts/venus_av1_case1_candidate.sql`；校验：`scripts/av1_check_case_bits.py`。

## 国际站验播范围（与飞书 Wiki 对齐）

- 国际 stable：**`http://10.194.168.5:8080`**，`Host: cache-video.iq.com`，Venus 项目 **2586**；设备线见 `wiki/venus-intl-h265-case5-qualified-pick.json`（case6 Mobile puma 等）。
- **不验精简**：国际站已去掉 **AV1 case3**、**H265 case7（精简）**；`BroadcastTestBasicService` 已移除国际 ep3/ep7（及 O1 精简集）的 **REDUCE** 映射，国际打对应 tvid 走普通线上逻辑。大陆主站/奇巴布仍验 case3/case7。
- 国际继续：**case6** / **case8** / **case9 F4V** 均已用国际 Mobile puma（`02022001010014000000`，`cache-video.iq.com`）验收；摘要见 `wiki/venus-intl-*-drill-summary.json`。case8 回放须 **`vt=0`**；case9 勿用大陆 `venus-h265-case5-qualified-pick.json`（会 2502）。

## H265 case6–8（大陆 TV 模板）

- 设备：`wiki/venus-h265-case7-qualified-pick.json`（TV `src=04022…`，case7 需 T 位 2/3/4/6；case8 需 2/3/4/7），演练请求 **`vt=0`**，头 `pck:` 取 query 的 `pck=`。
- **case4 / case8 非下沉不支持 O1**：只验非 O1 三端对应集；**不验** O1 的 ep4(case4 AV1) / ep6(case8 H265)。`BroadcastTestBasicService` 已去掉 `AV1_NORMAL` / `H265_NORMAL` 的 O1 tvid 注册。
- **case9 F4V**：用 **case5 puma** 模板（`venus-h265-case5-qualified-pick.json`），**勿用 TV ori=sys**（主站不进 `f4vProcess`）。脚本：`wiki/venus-f4v-case9-qualified-pick.sh`。


## 点播dash

dash的代码位于 ~/lua/projects/luna-rule-2/luna-rule  ,2025年的演练时做了个演练的分支见 `5539_251224_support_retry` ，可以参考这个基于最新的master分支建个验证分支，并结合今年的验证wiki实现对应功能，相关dash的代码修改请直接修改这个目录下面的即可。验播分支 **`5994_2026_testbroadcast`**。

**点播验播已收口**：[`wiki/2026_点播验播收口.md`](wiki/2026_点播验播收口.md)（case100–106）。分 case：[`2026_点播_retry验播.md`](wiki/2026_点播_retry验播.md)、[`2026_点播_case104_会员熔断.md`](wiki/2026_点播_case104_会员熔断.md)、[`2026_点播_case105_707降级.md`](wiki/2026_点播_case105_707降级.md)、[`2026_点播_case106_自动播放预加载.md`](wiki/2026_点播_case106_自动播放预加载.md)。

**下一步直播**：[`wiki/2026_直播验播准备.md`](wiki/2026_直播验播准备.md)、实现说明 [`wiki/2026_直播_retry验播.md`](wiki/2026_直播_retry验播.md)（case200/211–213、live-luna **p918**、演练机 **111.31.104.143**）。


## 直播live

live的代码位于 /home/fan/lua/projects/live-luna/live-luna-rule  ,2025年的演练时做了个演练的分支见 `5538_251224_retry_support`，可以参考这个基于最新的master分支建个验证分支，并结合今年的验证wiki实现对应功能，相关live的代码修改请直接修改这个目录下面的即可。验播分支 **`5994_2026_testbroadcast`**。