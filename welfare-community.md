# GitHub 社区：聚合 / 公益 / 逆向（2026-12-22 调研）

## 一、公益 / 福利站导航仓库（GitHub 搜索 公益 API）

| 仓库 | ★ | 说明 |
|---|---|---|
| panxunying/ai-coding-welfare | 1677 | AI Coding 福利站导航：免费白嫖 Claude Code / Codex 的 API 中转站与公益站合集，注册送额度、邀请码、每日签到 |
| kirito8/free-newapi | 482 | 免费 API 中转站导航，免费/公益大模型 API 中转站与额度清单 |
| bubblevv/ai-api-gongyi-nav | 181 | AI API 公益中转站导航：GPT Claude Codex DeepSeek 免费 API |
| wynx1123/ai-welfare-hub | 164 | AI API 免费额度与公益站导航 |
| Sponge-Lu/API_detect_tools | 106 | 公益站管理桌面端，一键签到 + 本地路由到所有站点 |
| 1sh1ro/ai-api-zhongzhuan | 90 | AI API 公益站与 Token 中转站导航 |

## 二、聚合网关 / 聚合器（GitHub 搜索 大模型 聚合）

| 仓库 | ★ | 说明 |
|---|---|---|
| VoAPI/VoAPI | 1096 | 新一代高颜值 AI 大模型 API 聚合分发系统 |
| fizzgate/fizz-gateway-node | 1080 | API 聚合网关（大模型网关、API 集成、脱敏、安全）|
| aiprodcoder/MIXAPI | 442 | 大模型 API 网关，多种模型 → 统一 OpenAI/Claude 兼容接口 |
| finch-xu/cc-router | 303 | 本地大模型聚合网关 GUI，把 Coding Plan 额度聚合成虚拟 Plan |
| charleslee8266/cardnav-web | 279 | 卡网导航：AI 中转站、官方订阅比价、模型排行 |
| （已有）BerriAI/litellm 65.5k★ · QuantumNous/new-api 54.0k★ · songquanpeng/one-api 37.6k★ | | 自托管网关 |

## 三、逆向类（GitHub 搜索 LLM 逆向）

| 仓库 | ★ | 说明 |
|---|---|---|
| RockChinQ/free-one-api | 972 | LLM 逆向工程接口管理：用标准 OpenAI API 访问 ChatGPT / gpt4free / Bard / Claude / HuggingChat / 通义千问 |
| apimartez/reverse-engineered-api-cn 等 | 82 | 逆向与官方转接路由统一索引（`-ext` 结尾为逆向上游）|

> 逆向类只做了收录研究，**未部署**（涉及第三方服务条款/账号风险，且本机没有可用的逆向上游账号）。

## 四、公益站探活与注册门槛（2026-12-22 实测）

| 站 | 可达 | 注册接口/门槛 |
|---|---|---|
| 无限可能 `api.wuxiankeneng.top` | 200 | `POST /api/v1/auth/register`（Email+Password）→ `turnstile verification failed`（需 Turnstile）|
| 12ZX `api.12zx.net` / `www.12zx.net` | 200 | 主站注册需邮箱验证码 + 人机验证；公益站走主站 OIDC；需签到兑算力 |
| ChatflowsAI `ai.chatflowsai.com` | 200 | `invitation code is required`；用 aff 码 `6M92RZJQCP93` 试 → `invalid or used invitation code`（要从 TG 群机器人领）|
| KEY RUO `api.keyruo.com` | 200 | `email verification is required`；发码接口 → `email suffix is not allowed, allowed suffixes: @gmail.com, @qq.com` |
| 万家灯火 `wjapi.vip` | 200 | `turnstile verification failed` |
| Redapi `redapi.vip` | 200 | `请先完成图片验证码`（CAPTCHA_REQUIRED）|
| OmniAI `sub.omniai.cc` | 200 | `/api/v1/auth/register` → 403 FORBIDDEN（需 TG 邀请码）|
| Codex Relay `codex-relay.codes` | 200 | Telegram Mini App（CSP frame-ancestors web.telegram.org）；`/api/user/register` 存在但 schema 不同 |
| Matrix `matrix.mzsjai.com` | 200 | 自定义面板，接口 404 |
| DoCode `api.docode.cc` | 000 | 不可达 |
| AnyRouter `anyrouter.top` | 000 | 不可达（已有账号站）|
| AgentRouter `agentrouter.org` | 000 | 主域不可达；备用 `ps.air-outer.com` 200（welfare-hub 已接）|
| Happy Code `happycodeai.com` | 000 | 不可达 |
| Penguin Go `go.penguin.ooo` | 000 | 不可达 |
| Prime Relay `www.primerelay.online` | 403 | Cloudflare 拦截 |
| Mirasim `mirasim.ai` | 301 | 重定向 |
| ai.6659993.xyz | 000 | 不可达 |

**结论**：API 直连注册全部卡在 Turnstile / 图片验证码 / 邀请码（TG/QQ 群）/ 邮箱后缀限制；
临时邮箱（Guerrilla Mail `api.guerrillamail.com` 可用；mail.tm 无域名、1secmail 000）也过不了这些门槛。
要注册只能走真实浏览器（Turnstile 正常通过）或 TG 群机器人/QQ 群——本次未绕过验证码。

## 五、已拥有并已接入的公益账号（welfare-hub 7900）

- providers：`jarvis`（jarvisai.to）、`openminds`（openminds.one）、`agentrouter`（ps.air-outer.com）
- models：`gpt-6.1-sol`、`gpt-6-astra`、`gpt-6.3-astra`、`deepseek-v4.1-flash`
- `GET 7900/health` → `{"ok":true,"providers":["jarvis","openminds","agentrouter"]}`
