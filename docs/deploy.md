# 🚀 AI 中转站完整部署教程（New API + Epusdt 支付闭环）

网上大多数教程只讲了 New API 怎么装，但**没人讲怎么把 USDT 支付接进去自动加余额**——而那才是中转站赚钱的核心。这篇把两半补成一整套：**用户充 USDT → 自动到账 → 自动加余额 → 调用大模型**。

> 本文基于以下开源项目（仅部署使用，未修改其源码）：
> [New API](https://github.com/QuantumNous/new-api)（AGPLv3）· [Epusdt](https://github.com/GMwalletApp/epusdt) / [BEpusdt](https://github.com/v03413/bepusdt)

---

## 一、它们各干什么

| 组件 | 角色 | 通俗理解 |
| --- | --- | --- |
| **New API** | LLM 网关 + 计费后台 | 聚合 GPT/Claude/Gemini 等渠道，管用户、设倍率、控额度、扣费 |
| **Epusdt** | USDT 收款网关 | 自建、无抽成，链上到账后自动回调通知 New API 加余额 |
| MySQL / Redis | 共享底座 | 存数据 / 做缓存 |

## 二、整体流程

```
用户在 New API 点「充值 USDT」
   │
   ├─① New API 调 Epusdt 创建订单
   ├─② Epusdt 生成唯一收款地址
   ├─③ 用户转账 USDT
   ├─④ Epusdt 监听链上到账
   ├─⑤ 区块确认
   ├─⑥ Epusdt 回调 New API（带签名 token）
   ├─⑦ New API 校验后自动加余额
   └─⑧ 用户开始调用 GPT / Claude / Gemini
```

## 三、准备

- 一台服务器：最低 1核2G，建议 **2核4G**（Ubuntu / Debian / CentOS 均可）
- 一个域名（建议两个子域：`api.你的域名` 给 New API，`pay.你的域名` 给 Epusdt）
- 已安装 **Docker** 和 **Docker Compose**
- 放行端口 / 安全组：`80`、`443`（对外），`3000`、`8000`（调试期）

> 关键提醒：**Epusdt 只支持 MySQL**。所以本教程让 New API 也用 MySQL（而不是官方默认的 PostgreSQL），两者共用一套数据库，最省资源、也方便对账。

## 四、一份 Compose 起全套

新建目录，创建 `docker-compose.yml`：

```yaml
services:
  new-api:
    image: calciumion/new-api:latest
    container_name: new-api
    restart: always
    command: --log-dir /app/logs
    ports:
      - "3000:3000"
    volumes:
      - ./data/new-api:/data
      - ./logs/new-api:/app/logs
    environment:
      - SQL_DSN=root:CHANGE_DB_PASS@tcp(mysql:3306)/new-api
      - REDIS_CONN_STRING=redis://:CHANGE_REDIS_PASS@redis:6379/0
      - TZ=Asia/Shanghai
      - ERROR_LOG_ENABLED=true
      - SESSION_SECRET=CHANGE_RANDOM_HEX     # openssl rand -hex 16
      - CRYPTO_SECRET=CHANGE_RANDOM_HEX
    depends_on:
      mysql: { condition: service_healthy }
      redis: { condition: service_started }
    networks: [relay-net]

  epusdt:
    image: stilleshan/epusdt:latest          # 或 ghcr.io/v03413/bepusdt:latest（更活跃）
    container_name: epusdt
    restart: always
    ports:
      - "8000:8000"                          # 正式环境建议去掉、只走反代
    volumes:
      - ./epusdt.env:/app/.env
    depends_on:
      mysql: { condition: service_healthy }
      redis: { condition: service_started }
    networks: [relay-net]

  mysql:
    image: mysql:8.0
    container_name: mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: CHANGE_DB_PASS
    volumes:
      - ./data/mysql:/var/lib/mysql
      - ./mysql/init:/docker-entrypoint-initdb.d
    networks: [relay-net]
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot -p$$MYSQL_ROOT_PASSWORD || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7
    container_name: redis
    restart: always
    command: ["redis-server", "--requirepass", "CHANGE_REDIS_PASS"]
    volumes:
      - ./data/redis:/data
    networks: [relay-net]

networks:
  relay-net: { driver: bridge }
```

再建 `mysql/init/01-databases.sql`（首次启动自动建两个库）：

```sql
CREATE DATABASE IF NOT EXISTS `new-api` CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE DATABASE IF NOT EXISTS `epusdt`  CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

最后建 `epusdt.env`（Epusdt 自身配置）：

```ini
app_name=Relay Station Pay
app_uri=https://pay.你的域名         # 必须 https、公网可达
http_listen=:8000
token=A_SHARED_SECRET                # ★ 待会要和 New API 填的完全一致
usdt_rate=                           # 留空=实时汇率
forbidden_expiration_time=10
mysql_host=mysql
mysql_port=3306
mysql_user=root
mysql_passwd=CHANGE_DB_PASS
mysql_db=epusdt
redis_host=redis
redis_port=6379
redis_passwd=CHANGE_REDIS_PASS
redis_db=1
tg_bot_token=你的TG机器人Token        # 经典 Epusdt 用 TG 机器人管收款地址
tg_manage=你的TG管理员ID
```

> 把所有 `CHANGE_*` 改成你自己的强密码 / 随机值。`SESSION_SECRET` 用 `openssl rand -hex 16` 生成。

启动：

```bash
docker compose up -d
docker compose ps
docker compose logs -f new-api
```

## 五、初始化 New API 并配渠道（决定你的利润）

1. 浏览器打开 `http://服务器IP:3000`，按提示设置管理员账号密码。
2. 后台 → **渠道**：把你进货的上游 API Key 填进去（可加多个做容灾）。
3. 后台 → **模型倍率 / 分组倍率**：设定加价。这一步直接决定你卖多少、赚多少。
4. 后台 → **令牌**：用户拿到的就是这里的 Key，用 OpenAI 兼容方式调用。

## 六、把支付接进来（最关键的一步）

1. Epusdt 起来后，在 Telegram 给你的机器人发指令，**添加你的 TRC20 收款地址**。
2. New API 后台 → **支付设置**：
   - 支付接口地址：填 Epusdt 的公网地址（`https://pay.你的域名`）
   - 回调 / 通信令牌：填 Epusdt 的 `token` —— **两边必须一字不差**
3. 保存。

## 七、套 HTTPS

用 Nginx 或 Caddy 反代，把 `api.你的域名 → :3000`、`pay.你的域名 → :8000`，并签发证书。
**回调地址必须是 https 且公网可达**，否则到账回调会失败。

Caddy 示例（`Caddyfile`）：

```
api.你的域名 {
    reverse_proxy 127.0.0.1:3000
}
pay.你的域名 {
    reverse_proxy 127.0.0.1:8000
}
```

## 八、联调验收

拿一笔**小额真钱**走完整流程：

1. 用户端点充值 USDT → 出现收款地址
2. 转一笔小额 → 等链上确认
3. 看 `docker compose logs -f epusdt` 是否收到到账、回调成功
4. New API 用户余额是否自动增加

四步全通，说明收银闭环成功，可以正式运营了。

## 九、运维速查

```bash
docker compose ps                 # 看状态
docker compose logs -f new-api    # 看网关日志
docker compose logs -f epusdt     # 看支付日志
docker compose pull && docker compose up -d   # 升级
docker compose down               # 停服
```

## 十、安全红线

- ❌ 不要用默认密码 `123456` 上生产
- ❌ 不要把 `.env` / `epusdt.env` / 真实 Key 提交到任何公开仓库（git 历史删不掉，会被扫号盗刷）
- ✅ Epusdt 端口只走反代，不直接对公网
- ✅ 全站 HTTPS
- ✅ 数据库和 data 目录定期备份
- ✅ 合法合规经营，遵守上游模型厂商的使用政策

---

⭐ 觉得有用就 Star 一下，关注更新。
