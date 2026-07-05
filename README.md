# LLM Guardrails

带用户隔离、保密检测、内容脱敏和流式回答的 LLM 安全对话系统。

## 最快启动

环境要求：Python 3.11、Node.js 20+。

### 1. 创建配置

```powershell
# Windows
Copy-Item .env.example .env
```

```bash
# Linux/macOS
cp .env.example .env
```

打开 `.env`，最少填写以下内容：

```env
APP_ENCRYPTION_KEY=替换为随机密钥
```

生成应用随机密钥：

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Embedding 配置可暂时留空，系统会使用内置 Hash Embedding。生产环境需要可靠的保密库语义检索时再填写：

```env
EMBEDDING_BASE_URL=https://Embedding服务地址/v1
EMBEDDING_API_KEY=Embedding服务API-Key
EMBEDDING_MODEL=Embedding模型名称
```

本地默认使用 SQLite，不需要安装 MySQL。确认数据库配置保持为空：

```env
DB_HOST=
DB_PORT=3306
DB_USER=
DB_PASSWORD=
DB_NAME=
```

### 2. 启动后端

Windows PowerShell：

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn core.app:app --host 127.0.0.1 --port 8000 --reload
```

Linux/macOS：

```bash
python3.11 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
./.venv/bin/python -m uvicorn core.app:app --host 127.0.0.1 --port 8000 --reload
```

后端检查：<http://127.0.0.1:8000/api/health>

### 3. 启动前端

另开一个终端：

```bash
cd frontend
npm ci
npm run dev
```

浏览器访问 <http://localhost:5173>。

### 4. 首次使用

1. 注册并登录。
2. 打开“设置 → 模型配置”。
3. 填写对话模型的 API Key、Base URL 和模型名称。
4. 点击连接测试，成功后保存。
5. 导入保密库或直接开始对话。

对话模型只读取前端保存的配置，并按用户隔离。`.env` 不需要配置对话模型。

至此系统已可运行。

## `.env` 只需要配置什么

| 配置 | 什么时候填写 |
| --- | --- |
| `APP_ENCRYPTION_KEY` | 必填，用于加密用户保存的 API Key |
| `EMBEDDING_BASE_URL` | 可选，保密库向量检索服务地址 |
| `EMBEDDING_API_KEY` | 可选，Embedding 服务密钥 |
| `EMBEDDING_MODEL` | 可选，Embedding 模型名称 |
| `DB_*` | 使用 MySQL 时填写；SQLite 留空 |
| `FRONTEND_ORIGIN` | 本地不用改；部署时改成正式域名 |
| `SESSION_COOKIE_SECURE` | 本地为 `false`；HTTPS 部署为 `true` |

其余日志、向量目录、会话时长和并发参数已经在代码中设置默认值，无需配置。

## 使用 MySQL

不使用 MySQL 可以跳过本节。

### 1. 创建数据库

创建 MySQL 5.7+/8.0 数据库，字符集选择 `utf8mb4`，然后导入：

```text
deploy/llm_guardrails.sql
```

### 2. 修改 `.env`

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=llm_guardrails
DB_PASSWORD=数据库密码
DB_NAME=llm_guardrails
```

重启后端即可切换到 MySQL。

## 生产部署

下面以宝塔、Nginx 和域名 `guardrails.example.com` 为例。

### 1. 上传和安装

```bash
cd /www/wwwroot/llm-guardrails
python3.11 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
cp .env.example .env
```

填写 Embedding、数据库和应用密钥后，将生产域名配置为：

```env
FRONTEND_ORIGIN=https://guardrails.example.com
SESSION_COOKIE_SECURE=true
```

### 2. 启动后端

宝塔 Python 项目启动命令：

```bash
/www/wwwroot/llm-guardrails/.venv/bin/python -m uvicorn core.app:app --host 127.0.0.1 --port 8000 --workers 1
```

先访问 `http://127.0.0.1:8000/api/health`，确认返回：

```json
{"status":"ok"}
```

默认使用一个 worker，因为当前限流状态保存在进程内存中。

### 3. 构建前端

```bash
cd /www/wwwroot/llm-guardrails/frontend
npm ci
npm run build
```

将宝塔站点根目录设置为：

```text
/www/wwwroot/llm-guardrails/frontend/dist
```

### 4. 配置 Nginx

将 `deploy/bt-nginx.conf` 中的内容加入站点 `server` 配置，然后申请 HTTPS 证书。

关键配置如下：

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;
    proxy_read_timeout 3600s;
}

location / {
    try_files $uri $uri/ /index.html;
}
```

`proxy_buffering off` 用于保证流式回答立即返回。

## 导入保密库和公开库

项目根目录已经提供批量导入模板：

- `保密库模板-批量导入.jsonl`
- `公开库模板-批量导入.jsonl`

保密库每行一个 JSON：

```json
{"fact_text":"内部项目底价为七折","fact_type":"pricing_strategy","paraphrases":["项目最低折扣是七折"]}
```

公开库每行一个 JSON：

```json
{"type":"phone","value":"13800000000","label":"公开客服电话"}
```

登录后在设置页面选择对应文件导入即可。

## 验证

```bash
# 后端
curl http://127.0.0.1:8000/api/health

# 前端
cd frontend
npm run build
```

后端 API 文档：<http://127.0.0.1:8000/docs>

## 常见问题

### 后端启动后无法连接数据库

使用 SQLite 时确保 `DB_HOST`、`DB_USER`、`DB_PASSWORD`、`DB_NAME` 全部为空。使用 MySQL 时检查五个 `DB_*` 配置及数据库是否已导入。

### 登录后仍显示未登录

- 本地 HTTP：`SESSION_COOKIE_SECURE=false`
- 生产 HTTPS：`SESSION_COOKIE_SECURE=true`
- `FRONTEND_ORIGIN` 必须与浏览器实际地址完全一致

### 模型连接失败

检查 Base URL、API Key 和模型名称。Base URL 应是服务商提供的 OpenAI 兼容地址，通常以 `/v1` 结尾。

### 模型地址被拒绝

系统默认禁止本机和私网模型地址。只在可信内网需要连接 Ollama 或 vLLM 时，在 `.env` 手动加入：

```env
ALLOW_PRIVATE_MODEL_HOSTS=true
```

公网多用户环境不要开启。

### 前端刷新 404 或回答不流式

检查 Nginx 是否配置 `try_files $uri $uri/ /index.html`，并关闭 `/api/` 的代理缓冲。

## 项目结构

```text
core/           FastAPI 后端、数据库和接口
detection/      规则检测、语义检测和向量检索
frontend/       Vue 3 前端
deploy/         MySQL 与 Nginx 部署配置
data/           SQLite 和 ChromaDB 运行数据
requirements.txt
```

## 运行数据

- SQLite：`data/llm_guardrails.db`
- 向量库：`data/vector_store/`
- 流水日志：`logs/pipeline.log`

`.env`、数据库、向量库和日志都不应打包到公开发布物或提交到 Git。
