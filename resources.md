# 白嫖 LLM 资源账本（2026-12-22）

## GitHub 社区清单（GitHub API，2026-12-22）

| 仓库 | ★ | 最近推送 | 链接 | 用途 |
|---|---|---|---|---|
| mnfst/awesome-free-llm-apis | 15656 | 2026-12-22 | https://github.com/mnfst/awesome-free-llm-apis | 永久免费档 API 分服务商 |
| open-free-llm-api/awesome-freellm-apis | 6952 | 2026-12-22 | https://github.com/open-free-llm-api/awesome-freellm-apis | 134+ 免费 API + Lapwing 429 failover |
| nejib1/Free-LLM | 1421 | 2026-12-22 | https://github.com/nejib1/Free-LLM | 82 家 480+ 免费模型 + Free-LLM Router |
| for-the-zero/Free-LLM-Collection | 762 | 2026-12-22 | https://github.com/for-the-zero/Free-LLM-Collection | 中文合集（含公益站）|
| KhairallahA/awesome-free-ai | 539 | 2026-12-16 | https://github.com/KhairallahA/awesome-free-ai | 142 免费服务 / 94 LLM API |
| kkkunny/free-llm-collect | 505 | 2025-11-11 | https://github.com/kkkunny/free-llm-collect | 较旧的免费 API 合集 |
| mvalentsev/awesome-free-ai-coding | 349 | 2026-12-22 | https://github.com/mvalentsev/awesome-free-ai-coding | 编码向，每周两次探活 |
| mfoud444/ollamafreeapi | 344 | 2026-10-06 | https://github.com/mfoud444/ollamafreeapi | 分布式 Ollama 公共网关 |
| RitOnchain/awesome-uncensored-ai-apis | — | — | https://github.com/RitOnchain/awesome-uncensored-ai-apis | 无限制：28 provider / 7 free / 1636 模型（verified 2026-12-11）|
| FishBottle7/opencode2dsh | 425 | 2026-11-03 | https://github.com/FishBottle7/opencode2dsh | dsh 插件：OpenCode Zen 免费 DeepSeek |
| BerriAI/litellm | 65510 | 2026-12-22 | https://github.com/BerriAI/litellm | 开源 AI Gateway（100+ API）|
| QuantumNous/new-api | 53996 | 2026-12-22 | https://github.com/QuantumNous/new-api | 自托管 LLM 网关（OpenAI/Claude/Gemini 兼容）|
| songquanpeng/one-api | 37603 | 2026-01-09 | https://github.com/songquanpeng/one-api | LLM API 管理与分发 |
| RockChinQ/free-one-api | 972 | 2026-11-21 | https://github.com/RockChinQ/free-one-api | 逆向接口统一 OpenAI API |

> 本机 `github.com` 直连 000，用 `https://api.github.com/repos/<owner>/<repo>/readme` 取 README（base64）。

## 公益导航 / 聚合站（本机 curl，2026-12-22）

| 站 | 实测 | 说明 |
|---|---|---|
| https://wool.softsky.site/free-llm-api | 200 | SoftSky 免费 LLM API 雷达（10 分钟自动测活去重）|
| https://ldoh.105117.xyz/ | 200 | linux.do 社区 HUB，需登录 |
| https://www.apisou.com/ | 522 | 收录 ~370 站（当时 522 不可达）|
| https://linux.do / https://linux.sb / https://i-w-i.com | 000 | 本机网络被拒 |

## 本机 dsh 聚合插件（已安装）

- `@jiesou/dsh-cline-free-provider` 0.1.23
- `@jiesou/dsh-opencode-zen-free-provider` 0.1.28
- `@opencode2dsh/dsh-plugin` 0.3.14
- `dsh-free-models-hub` 0.3.1
- `dsh-our-free-model` 2.8.0（vendor 2.8.0）
- `dsh-providers-hub` 2.43.261203
- `dsh-vision-router` 3.1.5
- `dsh-deepseek-web-adapter`（dsweb）
- 无限制向：`dsh-unrestricted` / `dsh-armorbreak` / `dsh-sovereign` / `dsh-redteam-model`

## 本机网关

| 端口 | 服务 | 备注 |
|---|---|---|
| 3010 | uncensored-hub | 免费+无限制聚合，`/v1/models` 28 条 |
| 7871 | codex-hub | 模型栏统一入口（`unc:*`→3010、`gpt-6.2-*` 回退链、DS 双通道）|
| 8326 | dsh openai-gateway | 708 模型（含 kilo-free 等）|
| 8330 | freellmpool | 40 模型，当前 502 |
| 3080 | dsh web | UI + RPC |

## 已验收车道（2026-12-22）

- Kilo 免费池（经 8326）：`kilo-free/kilo-auto/free`、`kilo-auto/small`、`nvidia/nemotron-3-ultra-550b-a55b:free`、`nvidia/nemotron-3.5-lightning:free` → 200 PONG
- DS 免费池（经 8326）：`cline/deepseek/deepseek-v4-flash`（1M）、`freehub-amd-5/DeepSeek-V4.1-Flash`（1M）→ 200 PONG / DS-OK
- LLM7：`gpt-oss:20b`（Bearer `unused`）→ 首测 200 PONG，之后日均额度 429
- APIsFreeLLM：`free-ai` → 首测 200；随后本机 IP 403
- AI Horde：`koboldcpp/Qwen3.5-35B-A3B-heretic-v2` 等 → 排队后 200
- welfare：`gpt-6-astra`、`gpt-6.1-sol` → 200；`gpt-6.3-astra` 暂停

## 已排除

- OVH kepler（1 年 1 次额度）、Pollinations（alias 失效）、DuckDuckGo（不可达）、1min.ai（无额度）、wb2api gpt-6.2（账号类型不允许）、our-free-model/*（502）、trae（限流）、aggregate/auto（无候选）、deepseek-account（402）、8330 freellmpool（502）、Kilo 其余 9 个模型（502/404）
- 8326 其它 DS/GPT：workbuddy/gpt-* 400 账号类型不支持；qoder|qodercn DS 超时；dsweb 登录失效；bailian-ws 免费额度尽；intern-ai 限流；opencode* deepseek free QUOTA_EXCEEDED
