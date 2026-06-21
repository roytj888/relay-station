# 🚀 Relay Station · AI API 中转站

> 一个接口，畅连主流大模型。稳定、低延迟、按量计费——为开发者和团队提供高性价比的 AI API 中转服务。

<!-- 下面这些徽章纯装饰，链接和文字按你的实际情况改 -->
![status](https://img.shields.io/badge/status-online-brightgreen)
![models](https://img.shields.io/badge/models-GPT%20%7C%20Claude%20%7C%20Gemini-blue)
![api](https://img.shields.io/badge/API-OpenAI%20%E5%85%BC%E5%AE%B9-orange)

---

## ✨ 这是什么

**Relay Station** 是一个 AI 大模型 API 中转服务。你只需把官方 SDK 的 `base_url` 换成我们的地址，原有代码几乎不用改，就能调用多家厂商的模型，并享受统一计费、稳定线路和更友好的价格。

- 🔌 **OpenAI 接口完全兼容** —— 现有项目零改造接入
- 🌐 **多模型聚合** —— 一个 Key 调用 GPT / Claude / Gemini 等主流模型
- ⚡ **稳定低延迟** —— 优选线路，自动容灾，掉线自动切换
- 💰 **按量计费** —— 用多少付多少，无最低消费，价格透明
- 📊 **用量看板** —— 实时查看消耗、余额与调用日志

> ℹ️ 上面的卖点请按你站点的真实能力增删，别写做不到的，做生意口碑最重要。

---

## 🧩 支持的模型

| 厂商 | 模型示例 | 状态 |
| --- | --- | --- |
| OpenAI | `gpt-4o`、`gpt-4o-mini` 等 | ✅ |
| Anthropic | `claude-*` 系列 | ✅ |
| Google | `gemini-*` 系列 | ✅ |
| 更多 | `<按实际填写>` | ⏳ |

> 具体可用模型与价格以站内为准：**`<你的站点地址>`**

---

## ⚡ 快速开始

### 1. 获取 API Key
注册并在控制台创建你的 API Key：**`<你的站点地址>`**

### 2. 替换 base_url（以 Python OpenAI SDK 为例）

```python
from openai import OpenAI

client = OpenAI(
    api_key="<你的_API_KEY>",
    base_url="<你的站点地址>/v1",   # 只改这一行
)

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "你好！"}],
)
print(resp.choices[0].message.content)
```

### 3. 或者直接用 cURL

```bash
curl <你的站点地址>/v1/chat/completions \
  -H "Authorization: Bearer <你的_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "你好！"}]
  }'
```

---

## 💰 价格

| 方案 | 说明 | 价格 |
| --- | --- | --- |
| 按量付费 | 按 token 实际用量计费 | `<填写>` |
| 充值套餐 | 充值赠送 / 阶梯优惠 | `<填写>` |

> 价格以站内实时为准，如有调整恕不另行通知。

---

## ❓ 常见问题

**Q：需要改我现有的代码吗？**
A：基本不用。只要把 `base_url` 指向本站，其余调用方式与 OpenAI 官方一致。

**Q：支持流式输出（stream）吗？**
A：支持，与官方接口行为一致。

**Q：Key 泄露了怎么办？**
A：立即在控制台禁用并重置。请勿把 Key 写进公开仓库或前端代码。

**Q：稳定性如何？**
A：多线路容灾，单一上游异常时自动切换。

---

## 📬 联系与社群

- 🌐 站点：`<你的站点地址>`
- 💬 联系 / 客服：`<微信 / TG / 邮箱>`
- 📢 频道 / 社群：`<填写>`

> 欢迎 Star ⭐ 关注更新——这也是支持我们持续做下去的最大动力。

---

## ⚠️ 免责声明

- 本服务仅供合法合规用途，请遵守相关法律法规及所调用模型厂商的使用政策。
- 请妥善保管你的 API Key，因泄露导致的损失由使用者自行承担。
- 服务可用性与价格可能随上游政策调整，以站内公告为准。
