# PTDSS 开发环境部署说明

> 适用于开发阶段。记录日期：2026-12-16。本文不包含任何密码，密码只保存在被 git 忽略的本地文件中。

## 1. 环境拓扑

| 组件 | 位置 | 方式 | 地址 |
|---|---|---|---|
| 后端 Spring Boot、前端 Vue 3、算法服务（待加入） | 宿主机 WSL Ubuntu | Docker Compose（`deploy/dev`） | — |
| Redis 7 | 宿主机 WSL Ubuntu | Docker Compose（`deploy/dev`） | `127.0.0.1:6380` |
| Portainer CE | 宿主机 WSL Ubuntu | Docker Compose（`deploy/portainer`） | `https://localhost:9443` |
| MySQL 8.4.11 | 局域网服务器 `10.0.0.9` | 已有容器 `mysql84`，不由本仓库管理 | `10.0.0.9:3306`，库名 `ptdss` |

### 宿主机 WSL 概况

| 项目 | 值 |
|---|---|
| 系统 | Ubuntu 26.04.1 LTS，WSL 3.0.5，systemd 已启用 |
| CPU / 内存 | 10 核（i5-13500H）/ 8 GB + 4 GB swap（见 `C:\Users\17836\.wslconfig`） |
| 磁盘 | 约 1 TB，可用 939 GB |
| 网络 | `networkingMode=mirrored`：WSL 与 Windows **共用端口**，Windows 浏览器用 `localhost:端口` 访问 WSL 服务 |
| 代理 | `http(s)_proxy=127.0.0.1:7890`；`10.0.0.0/8` 在 `no_proxy` 中，访问 `10.0.0.9` 不走代理 |
| 已装工具 | Docker 29.1.3 + Compose 2.40.3、OpenJDK 21、Maven 3.9.12、Node 26、Python 3.14、git、gh |
| 待装 | pnpm（装到用户目录，无需 sudo） |

## 2. 目录结构

```
deploy/
├── README.md                 本文
├── dev/                      PTDSS 开发环境（compose 项目名 ptdss-dev）
│   ├── docker-compose.yml    目前只有 redis；backend / frontend / algo 待加入
│   ├── .env.example          环境变量模板（提交到 git）
│   └── .env                  实际值，含 Redis 密码（git 忽略，权限 600）
└── portainer/                Portainer CE（compose 项目名 portainer）
    ├── docker-compose.yml
    ├── .env                  PORTAINER_HTTPS_PORT=9443（git 忽略）
    └── .admin-password       admin 密码（git 忽略，权限 600）
```

根目录 `.gitignore` 忽略：`.env`、`*.env.local`、`application-local.yaml/yml`、`.admin-password`。

## 3. Redis（deploy/dev）

| 项目 | 值 |
|---|---|
| 镜像 | `redis:7-alpine`（7.4.12） |
| 容器名 | `ptdss-redis` |
| 端口 | `127.0.0.1:6380 → 6379`，只监听本机 |
| 密码 | `.env` 中的 `REDIS_PASSWORD`（首次部署时随机生成） |
| 持久化 | AOF，数据卷 `ptdss-dev_redis-data` |
| 健康检查 | `redis-cli ping`，每 10 秒 |

**为什么是 6380**：Windows 上已有 `redis-server.exe` 服务占用 `127.0.0.1:6379`，mirrored 网络下 WSL 无法再绑定该端口。Windows 上的 Redis 保持不动。

### 首次部署

```bash
cd ~/work/PTDSS/deploy/dev
cp .env.example .env
sed -i "s/^REDIS_PASSWORD=[REDACTED_PASSWORD] rand -hex 16)/" .env
chmod 600 .env
docker compose up -d
docker compose ps
```

### Spring Boot 连接配置

```yaml
spring:
  data:
    redis:
      host: 127.0.0.1
      port: 6380
      password: ${REDIS_PASSWORD}
```

## 4. Portainer（deploy/portainer）

| 项目 | 值 |
|---|---|
| 镜像 | `portainer/portainer-ce:lts`（2.45.5） |
| 容器名 | `portainer` |
| 访问 | `https://localhost:9443`（自签名证书，浏览器提示“不安全”时选择继续） |
| 端口 | 只映射 `127.0.0.1:9443`；8000（Edge Agent）、9000（HTTP）未映射 |
| 管理员 | `admin`，密码见 `deploy/portainer/.admin-password` |
| 会话有效期 | `UserSessionTimeout=8760h`（1 年），登录一次后基本免密 |
| 管理范围 | 挂载 `/var/run/docker.sock`，管理本机全部容器 |
| 数据卷 | `portainer_portainer-data` |

查看密码：

```bash
cat ~/work/PTDSS/deploy/portainer/.admin-password
```

Portainer CE 不支持完全免登录。当前做法：自动创建 admin，浏览器记住密码，会话有效期设为 1 年。

### 从零重建时的初始化

首次启动后 **5 分钟内**必须创建管理员，且 2.45 起需要 Setup token（在容器日志中）：

```bash
docker logs portainer 2>&1 | grep -o 'setup_token=[A-Za-z0-9_-]*'
```

超时后执行 `docker compose restart`，重新获取 token 再初始化。

## 5. MySQL（10.0.0.9）

| 项目 | 值 |
|---|---|
| 版本 | 8.4.11，认证插件 `caching_sha2_password` |
| 使用端口 | **3306**（`mysql84` 容器）。13306 是 vqms 项目的 `vqms-mysql`，不要使用 |
| 网络 | WSL 直连，延迟约 2 ms |
| 选型依据 | 需求说明书第 415 行、第 8110 行限定 MySQL 8.0；8.0 已于 2026-04 停止支持，开发用 8.4 LTS，需与甲方确认写为“MySQL 8.x” |

### 建库与专用账号（用 root 在 Navicat 中执行一次）

```sql
CREATE DATABASE ptdss DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'ptdss'@'10.0.0.%' IDENTIFIED BY '<强密码>';
GRANT ALL PRIVILEGES ON ptdss.* TO 'ptdss'@'10.0.0.%';
FLUSH PRIVILEGES;
```

应用不要使用 root。密码写入 `deploy/dev/.env` 的 `MYSQL_PASSWORD`。

### JDBC 连接串

```
jdbc:mysql://10.0.0.9:3306/ptdss?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true&characterEncoding=utf8
```

不开 SSL 时必须带 `allowPublicKeyRetrieval=true`，否则报 `Public Key Retrieval is not allowed`。

## 6. 端口规划

| 端口 | 用途 | 状态 |
|---|---|---|
| 6379 | Windows 上的 redis-server.exe | 已占用，不使用 |
| 6380 | PTDSS Redis | 使用中 |
| 9443 | Portainer | 使用中 |
| 48080 / 8080 | 后端（ruoyi-vue-pro / JeecgBoot） | 预留 |
| 5173 / 5666 | Vue 3 开发服务器 | 预留 |
| 8000 以外的端口（如 8001） | Python 算法服务 | 预留 |
| 2222 | WSL 已有监听 | 已占用 |

mirrored 网络下，新增端口前要同时检查 WSL 和 Windows：

```bash
ss -lnt | grep ':<端口>'
/c/Windows/System32/netstat.exe -ano | grep ':<端口> '
```

## 7. 常用命令

```bash
# 启动 / 停止 / 状态
cd ~/work/PTDSS/deploy/dev       && docker compose up -d
cd ~/work/PTDSS/deploy/portainer && docker compose up -d
docker compose ps
docker compose down              # 停止并删除容器，数据卷保留

# 日志
docker compose logs -f redis

# 进入 Redis
docker exec -it ptdss-redis sh -c 'redis-cli -a "$REDIS_PASSWORD" --no-auth-warning'
```

容器设置了 `restart: unless-stopped`，WSL 和 Docker 启动后会自动拉起。

## 8. 排障记录

| 现象 | 原因 | 处理 |
|---|---|---|
| `failed to bind host port 127.0.0.1:6379: address already in use`，但 WSL 内 `ss` 看不到 | mirrored 网络，端口被 Windows 进程占用 | 用 `netstat.exe -ano` 查 Windows 侧，换端口 |
| Portainer 页面提示初始化超时 | 首次启动 5 分钟内未创建管理员 | `docker compose restart` 后重新初始化 |
| `Public Key Retrieval is not allowed` | MySQL 8.4 `caching_sha2_password` + 未开 SSL | JDBC 加 `allowPublicKeyRetrieval=true` |

## 9. 其他环境（备选）

instabox 沙箱（Debian 13，4 核 / 8 GB，位于美国俄勒冈 AWS）：已在 `/data/swapfile` 加 4 GB swap（`vm.swappiness=10`，已写入 fstab）。因境外网络、磁盘仅剩约 12 GB、数据出境合规问题，**不作为主开发环境**，仅用于演示或境外网络测试；需经本机代理访问。

## 10. 安全注意

- 密码只放在 `.env`、`.admin-password`，均被 git 忽略且权限 600。
- Redis、Portainer 只监听 `127.0.0.1`，局域网不可访问。
- `10.0.0.9` 上还运行 vqms、new-api 等项目，大量导入或压测会相互影响；`mysql84` 数据卷需定期备份。
- 开发阶段只使用脱敏或模拟数据，不放真实结算单、合约、机组数据。

## 11. 待办

- [ ] 在 `10.0.0.9:3306` 建 `ptdss` 库和账号，并验证登录
- [ ] 安装 pnpm
- [ ] 确定底座（ruoyi-vue-pro `master-jdk17` 或 JeecgBoot `main`），导入初始化 SQL
- [ ] 在 `deploy/dev/docker-compose.yml` 中加入 backend、frontend、algo 服务
