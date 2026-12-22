---
name: free-llm-harvest
description: 白嫖/免费 LLM 资源的收集与落地。只收两类：① 无限制（uncensored / heretic / abliterated / AI Horde / roleplay 微调）② DeepSeek 或 GPT 系列。来源包括 GitHub 社区免费清单、公益聚合站/导航、dsh 聚合插件与开源聚合网关；按「真出字」验收后接入本机 uncensored-hub(3010) 与 Codex 模型栏。用户提到白嫖模型、免费 API、公益站、聚合站、聚合插件、GitHub 社区研究、无限制、DS、GPT 时使用。
---

# 白嫖 LLM 资源收集与落地（2026-12-22 定稿）

## 0. 取舍原则

- 只要两类：**① 无限制**（uncensored / heretic / abliterated / AI Horde / roleplay 微调）与 **② DeepSeek、GPT** 系列。
- 其它系列只当备份候选，不进 Codex 主栏。
- **必须「真出字」才入栏**；限流 / 需 key / 403 的要在条目描述里写清楚现状，不能假装可用。

## 1. 资源地图（细节见同目录 `resources.md`）

### GitHub 社区清单（2026-12-22 查；github.com 直连 000，api.github.com / raw 可达）

| 仓库 | 星 | 说明 |
|---|---|---|
| `mnfst/awesome-free-llm-apis` | 15.6k | 永久免费档 LLM API 清单（Provider APIs 分节）|
| `open-free-llm-api/awesome-freellm-apis` | 6.9k | 134+ 免费 LLM API，含 429 failover 客户端 Lapwing |
| `nejib1/Free-LLM` | 1.4k | 82 家 / 480+ 免费模型，含 Free-LLM Router（多小免费额度合一）|
| `for-the-zero/Free-LLM-Collection` | 762 | 中文免费大模型 API 合集（含公益站，如 Agens、AI BBS 中转）|
| `KhairallahA/awesome-free-ai` | 539 | 142 免费服务 / 94 LLM API |
| `kkkunny/free-llm-collect` | 505 | GPT/Claude/Llama 免费 API 汇总（较旧）|
| `mvalentsev/awesome-free-ai-coding` | 349 | 编码向免费 API，每周自动探活两次 |
| `mfoud444/ollamafreeapi` | 344 | 分布式 Ollama 公共网关 |
| `RitOnchain/awesome-uncensored-ai-apis` | — | 无限制清单：28 provider / 7 free / 1636 模型（verified 2026-12-11）|
| `FishBottle7/opencode2dsh` | 425 | dsh 插件：OpenCode Zen 免费 DeepSeek，免 API key |

### 开源聚合网关

`BerriAI/litellm` 65.5k★ · `QuantumNous/new-api` 54.0k★ · `songquanpeng/one-api` 37.6k★ · `RockChinQ/free-one-api` 972★（逆向接口管理）

### 公益导航 / 聚合站（本机 curl 实测）

- `https://wool.softsky.site/free-llm-api` → 200（可读；10 分钟自动测活）
- `https://ldoh.105117.xyz/` → 200（L 站社区 HUB，需登录）
- `https://www.apisou.com/` → 522；`https://linux.do`、`https://linux.sb`、`https://i-w-i.com` → 000（本机网络被拒）

### 本机 dsh 已装聚合插件（`C:\Users\obss\.dsh\profiles\web\package.json`）

`@jiesou/dsh-cline-free-provider` 0.1.23 · `@jiesou/dsh-opencode-zen-free-provider` 0.1.28 · `@opencode2dsh/dsh-plugin` 0.3.14 · `dsh-free-models-hub` 0.3.1 · `dsh-our-free-model` 2.8.0（vendor）· `dsh-providers-hub` 2.43.261203 · `dsh-vision-router` 3.1.5 · `dsh-deepseek-web-adapter` · 无限制类：`dsh-unrestricted`、`dsh-armorbreak`、`dsh-sovereign`、`dsh-redteam-model`

本地网关：`3010` uncensored-hub · `7871` codex-hub · `8326` dsh openai-gateway（708 模型）· `8330` freellmpool（40）· `3080` dsh web

## 2. 已验收可用（2026-12-22，全部经 hub 真出字）

| Codex 模型栏 slug | 车道 | 走向 | 备注 |
|---|---|---|---|
| `unc:kilo-auto-free` / `unc:kilo-auto-small` | Kilo 免费池 | 3010 → 8326 → `kilo-free/kilo-auto/free|small` | 200 PONG；`codex exec` 出「收到」 |
| `unc:kilo-nemotron-ultra` / `unc:kilo-nemotron-lightning` | Kilo 免费池 | 3010 → 8326 → `kilo-free/nvidia/nemotron-3-ultra-550b-a55b:free` 等 | 200；lightning 带 reasoning，max_tokens 要够 |
| `unc:llm7-gptoss20b` | LLM7 | 3010 → `https://api.llm7.io/v1`（Bearer `unused`）| 有免费日额度，429 后等 ~24h |
| `unc:auto` / `unc:free-ai` | APIsFreeLLM | `https://api.apillmfree.com/v1` | 首测 200；本机 IP 已 403，`auto` 转 Horde |
| `unc:qwen35-35b` 等 4 条 | AI Horde | `https://aihorde.net/api/v2` 异步 | 免 Key `0000000000`，排队 1–5 分钟 |
| `gpt-6.2-astra` / `gpt-6.2-sol` | 置顶 GPT | 7871 → onemin/wb2api → welfare 回退 | 6.2 通道 429/400，回退 gpt-6-astra / gpt-6.1-sol |

## 3. 已测不可用 / 受限（别重复踩）

- **OVH kepler 匿名**：Qwen3.5-397B-A17B、DeepSeek-V4.1-Flash-1017 等 8 款曾 200 出字，随后 `429`，头 `x-ratelimit-limit-year: 1`、`retry-after: 817232` → 不入栏。
- **Pollinations**：`text.pollinations.ai` 只剩 `openai-fast`，报 `Invalid model or alias: openai/gpt-6-luna:classic`。
- **DuckDuckGo AI Chat**：`duckduckgo.com` 000。
- **1min.ai**：`429 insufficient_quota`（桥 7870 已停）；**wb2api gpt-6.2**：`400 model_unavailable`（账号类型不允许）；jarvis/openminds 无 6.2。
- **dsh 8326 其它**：our-free-model/* 502 fetch failed；trae/* 502 rate limit；aggregate/auto 无候选；deepseek-account/* 402 余额不足。
- **8330 freellmpool**：auto / llm7/fast / kilo auto 502 all providers exhausted。
- **Kilo 其它 9 个**：balanced/frontier/efficient、inkling-small、nemotron-3-super-120b、laguna-s-2.1、north-mini-code、dots-3-note-preview、lfm-2.5-2.6b → 502/404。
- **需要 key 未注册**：Kitani（200 req/day）、Inferway（2M tokens/day Qwen4 35B）—— key 放 `~/.codex/uncensored-hub/keys/`。

## 4. 验收 SOP（三步，缺一不算）

```bash
# 1) 列表
curl.exe -s --max-time 20 <baseUrl>/models
# 2) 单发（必须看 content 里是否 PONG，不能只看 200）
curl.exe -s --max-time 60 -H "Content-Type: application/json" -H "Authorization: Bearer <key>" \
  -d '{"model":"<id>","messages":[{"role":"user","content":"Reply with exactly: PONG"}],"max_tokens":32,"stream":false}' \
  <baseUrl>/chat/completions
# 3) 经本机 hub 全链路
curl.exe --noproxy "*" -s http://127.0.0.1:3010/v1/chat/completions -d '{"model":"<alias>",...}'
codex exec --skip-git-repo-check -m unc:<alias> "只回复两个字：收到"
```

三态：`ok` / `明确失败(http 状态+错误)` / `判据异常`（如 HTTP 200 但 SSE `response.failed`）。

## 5. 新车道落地三步

1. `C:\Users\obss\.codex\uncensored-hub\config.json` → `providers.<lane> {baseUrl, apiKey|apiKeyFile, models[], timeoutMs}` + `aliases { "短名": "<lane>/<modelId>" }`
2. `server.js` → `routeModel` 加前缀 branch；`keyedPayload` 支持 `apiKey` 字面量（已有）；`/v1/models` 列出
3. `add-unc-catalog.mjs` ENTRIES 加条目（`slug: 'unc:<短名>'`，`display_name: '[免费·X] …'`，`priority`，`context_window`）→ `node add-unc-catalog.mjs --apply` → `codex debug models` → `codex exec -m` 验收 → 等 ≥90s 看 `refresh-catalog.js` 刷新后仍在（skip 已含 `unc:` 前缀）

## 6. 坑

- 有的桥失败也回 HTTP 200：SSE 首事件 `response.failed`（1min 桥）→ codex-hub `attemptProxy` 窥探首 250 字节识别。
- reasoning 模型 `max_tokens` 太小 → content 空只有 reasoning（nemotron-3.5-lightning，用 400 才出 PONG）。
- 「public / unused」key 是共享额度（LLM7），别当无限量。
- OVH / Pollinations / DDG 在本机基本不可用。
- 刷新任务每分钟改写目录 → 新前缀必须进 `refresh-catalog.js` skip。
- 巡检已做成每周任务：`CodexFreeLanePatrol`（周日 09:30 跑 `C:\Users\obss\.codex\uncensored-hub\patrol.cmd`），报告在 `~/.codex/uncensored-hub/logs/patrol-report.json`。

## 7. 相关

- 公益站导航 / 聚合网关 / 逆向仓库调研与注册门槛：同目录 `welfare-community.md`（2026-12-22）

- `codex-model-bar` 技能：模型栏目录/路由/置顶/自动整理
- GitHub 仓库：`3579828593/codex-model-bar-skill`、`3579828593/free-llm-harvest-skill`
