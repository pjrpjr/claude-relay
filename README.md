# Relay · Surplus 转售网关

> 把 Surplus 的折价推理，按 OpenAI 兼容接口转卖给中国买家；按买家 key 计费、扣余额、记 usage。

## 0. 落地页

- https://pjrpjr.github.io/claude-relay/ （200，已验标题）
- 自定义域：claude.far31prescan.com（CNAME 已设，证书签发中）

## 1. 产品

- 买家拿到 `sk-desk-...`，把 base URL 改成 `http://<relay>:8800/v1`，其余不变。
- 我们按 Surplus 成本 × markup 扣买家余额；markup 默认 3x。
- 成本（Surplus 实时）与卖价：

| 模型 | Surplus 成本占官价 | ×3 | 可卖 | 毛利 |
|---|---:|---:|---:|---:|
| claude-sonnet-4.6 | 9.17% | 27.5% | **45–55%** | 17.5–27.5 点 |
| gpt-6.2-astra | 12% | 36% | 36–40% | 0–4 点（不主推） |
| deepseek-v4.1-flash-1017 | 9.98% | 30% | 30–38% | 0–8 点 |

- 比中国官 Key（80–97%）便宜一半，买家有动力切。

## 1.1 两个入口

- OpenAI 兼容：`base_url=http://<relay>:8800/v1`，`/v1/chat/completions`。
- Anthropic 兼容：`base_url=http://<relay>:8800`，`/v1/messages`（Claude Code / Anthropic SDK 可直接指过来）。

## 2. 运行

```bash
export SURPLUS_KEY=$(cat ~/.dsh/bin/evm/surplus_key.txt)
python3 relay.py                      # :8800
python3 relay.py add-buyer zheng --markup 3
python3 relay.py topup sk-desk-... 100
python3 relay.py list
```

- 上游：`SURPLUS_UPSTREAM` 默认 `https://api.surplusintelligence.ai/v1/chat/completions`。
- 数据库：`relay.db`（buyers / usage）。

## 3. 计费

- `cost_micro = (prompt_tokens/1e6*in + completion_tokens/1e6*out) * markup * 1e6`。
- 余额不足 → 402；成功后扣款、写 usage、回 `X-Relay-Cost-Micro` / `X-Relay-Balance-Micro`。

## 3.1 已验证（Anthropic 入口）

- mock 上游 1k in / 1k out → 扣 $0.0102（Opus 5.5 ×3），余额 $5 → $4.99。

## 4. 已验证

- **mock 端到端**：买家 $10 → 一次 Opus 5.5（10 万 in/out）→ 扣 $1.024 → 余额 $8.976 → usage 1 行。
- **真实 Surplus**：转发到 `api.surplusintelligence.ai`，返回 `payment_required / insufficient_balance`（402）→ 链路通，只差充值。

## 5. 待办

1. 充值 $50 USDC（Base）→ `0x9aa1…`。
2. 真实 completion → 核对 usage 与扣费。
3. 给 zheng/aiz 发 relay 报价（50–60% of list）。

## 6. 需求证据（2026-12-12）

- X @chuli_ai：「长期收 AI API 正规授权渠道资源…OpenAI/Claude/Gemini/OpenRouter…前期小额测试」——直接买家。
- 12-11 行情：Claude 官 Key 收 80–85%；Azure GPT T5 独享 38–42%；VT 160–200%。
- 结论：**Claude 是主 lane**（我们 55–65% vs 官 Key 80–85%）；GPT relay 打不过 Azure T5，不主推。

## 7. 备选供给

- StackCredits `partnership@stackcredits.com`：询价已发（Resend landed）。
- GetAIPerks `team@getaiperks.com`：Resend 429 / Gmail 550，**待 08:00 后补发**。


Telegram 自助下单：https://t.me/claude_relay_desk_bot
