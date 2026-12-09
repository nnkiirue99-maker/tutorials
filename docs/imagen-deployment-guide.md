# Imagen 模块部署与使用完整手册

一个站内的图像生成工作台。任何 OpenAI-compatible 的图像 endpoint 都能接入,支持多份配置切换、文生图、图生图、异步任务、历史记录。

本文档面向**从零部署**的场景。假设你拿到了两个核心文件:`imagen_api.py`(Flask Blueprint)和 `imagen.html`(单页前端)。本文教你怎么把它们装到一台 Linux 服务器上跑起来,并涵盖配置、使用、运维、排查的所有细节。

为了让文档可以直接 copy 粘贴,本文统一用 `imagen-app` 作为示例项目名。换成你自己的项目名即可:

```
项目名     imagen-app       → 你自己的名字
安装路径   /opt/imagen-app  → 你装的位置
服务名     imagen-app       → 任意
数据库     imagen-app.db    → 任意
```

---

# 第一部分:部署

## 1. 概述

整套系统是一个 Flask 应用,核心代码就两个文件:

- **`imagen_api.py`** — 一个 Flask Blueprint,提供所有 `/api/imagen/...` 路由和 `/imagen` 页面渲染
- **`imagen.html`** — 单页前端,放在 `static/` 下

它依赖一个主 Flask app 来注册这个 Blueprint,但不依赖任何特定的主 app 业务逻辑。

数据持久化用 SQLite,共三张表:`imagen_config`(API 配置)、`imagen_history`(生成历史)、`imagen_tasks`(异步任务)。

## 2. 系统要求

| 项 | 要求 |
|---|---|
| 操作系统 | Linux(Debian/Ubuntu/CentOS/Rocky 都行) |
| Python | **3.7+**,建议 3.10 或 3.11(老版本如 CentOS 自带 3.6 会出问题,务必装新版) |
| Flask | 2.x 或 3.x |
| requests | 任意现代版本 |
| 磁盘 | 至少几百 MB(放图片,看生成量) |
| 网络 | 出站能访问你的上游 API |

## 3. 文件清单

最小可跑的目录结构:

```
/opt/imagen-app/
├── app.py                    # Flask 主入口(参见 §5)
├── imagen_api.py             # imagen 模块(给定)
├── imagen-app.db             # SQLite 数据库(自动创建)
├── requirements.txt          # 依赖清单
├── schema.sql                # 数据库 schema(参见 §4)
└── static/
    ├── imagen.html           # 前端单页(给定)
    └── uploads/
        └── imagen/           # 落盘的图片会按 YYYYMMDD 分目录存这里
```

`requirements.txt`:

```
flask>=2.0
requests>=2.25
```

如果你打算用 systemd 跑而不是 docker,推荐:

```bash
apt install -y python3.11 python3.11-venv python3-pip
```

(CentOS / Rocky 用 `dnf install python3.11`)

## 4. 数据库 schema

把下面这段保存为 `schema.sql`,然后用 `sqlite3 imagen-app.db < schema.sql` 初始化。

```sql
-- API 配置表(imagen 模块独享)
CREATE TABLE IF NOT EXISTS imagen_config (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    label TEXT DEFAULT '',
    upstream_url TEXT DEFAULT '',
    upstream_key TEXT DEFAULT '',
    edit_url TEXT DEFAULT '',
    model TEXT DEFAULT '',
    default_size TEXT DEFAULT '1024x1024',
    default_quality TEXT DEFAULT 'standard',
    is_current INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT (datetime('now','+8 hours'))
);

-- 生成历史
CREATE TABLE IF NOT EXISTS imagen_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    prompt TEXT DEFAULT '',
    image_url TEXT DEFAULT '',
    size TEXT DEFAULT '',
    model TEXT DEFAULT '',
    config_label TEXT DEFAULT '',
    has_reference INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT (datetime('now','+8 hours'))
);
CREATE INDEX IF NOT EXISTS idx_imagen_history_created
    ON imagen_history(created_at DESC);

-- 异步任务表
CREATE TABLE IF NOT EXISTS imagen_tasks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    prompt TEXT DEFAULT '',
    status TEXT DEFAULT 'running',
    image_url TEXT DEFAULT '',
    error TEXT DEFAULT '',
    has_reference INTEGER DEFAULT 0,
    reference_image TEXT DEFAULT '',
    size TEXT DEFAULT '',
    model TEXT DEFAULT '',
    history_id INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT (datetime('now','+8 hours')),
    updated_at DATETIME DEFAULT (datetime('now','+8 hours'))
);
CREATE INDEX IF NOT EXISTS idx_imagen_tasks_created
    ON imagen_tasks(created_at DESC);
```

> **时区**:所有 `created_at` 用了 `+8 hours`(UTC+8 即北京/上海时间)。在别的时区跑请相应修改 `+8 hours` 为你的偏移,或者直接去掉用 UTC。`imagen_api.py` 里的 `_now_str()` 也要一起改。

### 字段速查

- **`imagen_config.is_current`** — 互斥单选,只有 1 行是 1。代码里切换时会先 `UPDATE ... SET is_current=0`,再把目标置 1
- **`imagen_history.image_url`** — 可能是本地路径 `/static/uploads/imagen/...` 或上游临时直链。直链会过期,本地路径不会
- **`imagen_history.has_reference`** — 用了参考图(图生图)= 1,否则 0
- **`imagen_tasks.status`** — `running` / `success` / `failed`
- **`imagen_tasks.error`** — 失败时填错误信息(截断到前 500 字符)
- **`imagen_tasks.history_id`** — 成功后回填到 `imagen_history` 的 id

## 5. Flask 主应用最小骨架

`imagen_api.py` 提供了一个 Blueprint 叫 `imagen_bp`,你的主 app 注册它即可。最简骨架:

```python
# app.py
from flask import Flask
from imagen_api import imagen_bp

app = Flask(__name__, static_folder='static', static_url_path='/static')
app.register_blueprint(imagen_bp)

if __name__ == '__main__':
    # dev 模式
    app.run(host='0.0.0.0', port=5050, threaded=True)
```

### 5.1 `imagen_api.py` 里需要改的常量

打开 `imagen_api.py`,顶部有这几行:

```python
DB_PATH = '/opt/ruebase/memories.db'
STATIC_DIR = '/opt/ruebase/static'
UPLOAD_DIR = '/opt/ruebase/static/uploads/imagen'
```

按你的部署路径改成:

```python
DB_PATH = '/opt/imagen-app/imagen-app.db'
STATIC_DIR = '/opt/imagen-app/static'
UPLOAD_DIR = '/opt/imagen-app/static/uploads/imagen'
```

或者更通用一点,让它从环境变量读:

```python
import os
BASE = os.environ.get('IMAGEN_BASE', os.path.dirname(os.path.abspath(__file__)))
DB_PATH = os.path.join(BASE, 'imagen-app.db')
STATIC_DIR = os.path.join(BASE, 'static')
UPLOAD_DIR = os.path.join(BASE, 'static/uploads/imagen')
```

这样不用改代码就能在不同环境跑。

### 5.2 生产环境用 gunicorn

`app.run(...)` 是开发服务器,生产要换:

```bash
pip install gunicorn
gunicorn -w 2 -k gthread --threads 8 -b 127.0.0.1:5050 --timeout 120 app:app
```

`--timeout 120` 不影响 imagen 的 1200s 上游 timeout,因为生成是丢到 daemon thread 异步跑的,gunicorn worker 不会卡住。

但要注意:**daemon thread 在 gunicorn worker 重启时会被砍掉**,正在跑的任务会卡在 `status='running'`。代码里 25 分钟的 safety net 会兜底,所以最坏情况就是用户等 25 分钟后才看到 failed。

## 6. systemd 服务

`/etc/systemd/system/imagen-app.service`:

```ini
[Unit]
Description=Imagen App
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/imagen-app
ExecStart=/usr/bin/python3.11 /opt/imagen-app/app.py
Restart=on-failure
RestartSec=3
Environment="PYTHONUNBUFFERED=1"

[Install]
WantedBy=multi-user.target
```

启用:

```bash
systemctl daemon-reload
systemctl enable imagen-app
systemctl start imagen-app
systemctl status imagen-app
journalctl -u imagen-app -f       # 看日志
```

生产建议建独立用户而不是 root:

```bash
useradd -r -s /usr/sbin/nologin imagen
chown -R imagen:imagen /opt/imagen-app
# 在 service 里改 User=imagen
```

## 7. nginx 反向代理(可选但推荐)

`/etc/nginx/sites-available/imagen-app`:

```nginx
server {
    listen 80;
    server_name imagen.example.com;

    # 大图上传 / b64 图片返回会超过默认 1M
    client_max_body_size 50M;

    # 上游生成可能跑很久(20 分钟硬上限),但因为是异步,nginx 这边只是短请求
    # 真正的"长请求"是前端的 polling,每次只要几百毫秒
    proxy_read_timeout 60s;
    proxy_send_timeout 60s;

    location / {
        proxy_pass http://127.0.0.1:5050;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 静态文件直发(性能更好)
    location /static/ {
        alias /opt/imagen-app/static/;
        expires 1d;
        access_log off;
    }
}
```

启用:

```bash
ln -s /etc/nginx/sites-available/imagen-app /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
```

加 HTTPS 用 certbot:

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d imagen.example.com
```

## 8. 启动验证

部署完后跑一遍这套检查:

```bash
# 1. 服务起来了?
systemctl status imagen-app

# 2. 端口在监听?
ss -tlnp | grep 5050

# 3. 根路由能通?
curl -i http://127.0.0.1:5050/imagen
# 应该返回 200 + HTML

# 4. API 路由能通?
curl -s http://127.0.0.1:5050/api/imagen/config
# 应该返回 {"items": []}(还没配置)

# 5. 数据库表都在?
sqlite3 /opt/imagen-app/imagen-app.db '.tables'
# 应看到 imagen_config / imagen_history / imagen_tasks
```

打开浏览器访问 `https://imagen.example.com/imagen`,应该能看到一个空白的工作台和右上角的 ≡ 设置按钮。

---

# 第二部分:配置上游

## 9. 两种上游模式

代码会自动判断你给的 URL 是哪种,逻辑就一行:

```python
def _is_chat_endpoint(url):
    return '/chat/completions' in (url or '')
```

### 模式 A:OpenAI 原生图像 API

适用于:OpenAI 官方、Azure OpenAI、大多数 OpenAI-compatible 的图像代理。

**URL 模式**:`https://your-proxy.com/v1/images/generations`

**请求格式**(代码自动生成):
```json
{
  "prompt": "a cat in a hat",
  "n": 1,
  "size": "1024x1024",
  "model": "dall-e-3",
  "quality": "standard"
}
```

**期望响应**:
```json
{
  "data": [
    {"url": "https://..."}
  ]
}
```
或:
```json
{
  "data": [
    {"b64_json": "iVBORw0KG..."}
  ]
}
```

b64_json 会被代码自动落盘到 `static/uploads/imagen/<YYYYMMDD>/` 然后返回本地 URL,不会过期。

### 模式 B:chat-completions 套壳

适用于:很多第三方代理把图像生成包装在 chat completions 接口里。

**URL 模式**:`https://your-proxy.com/v1/chat/completions`

**请求格式**(代码自动生成):
```json
{
  "model": "gpt-image-via-chat",
  "stream": false,
  "messages": [{"role": "user", "content": "a cat in a hat"}]
}
```

**期望响应**:
```json
{
  "choices": [{
    "message": {
      "content": "Here you go: ![image](https://image.url.png)"
    }
  }]
}
```

代码会从 `message.content` 里挖 markdown 图链 `![...](URL)` 或任意 `https://...`。也支持 multimodal content(content 是数组,带 `type: "image_url"` 的部分)。

> ⚠️ chat mode 下如果上游回的是 base64 inline data URL,目前**不会**被识别。如果你遇到,需要扩展 `_parse_chat_response`。

## 10. 在 UI 里添加配置

1. 浏览器打开 `/imagen`
2. 点右上角 ≡(三横)打开抽屉
3. 滚到下面的 **New Config** 表单
4. 填字段(见 §13)
5. 点 `save & activate`

### 配置字段速查

| 字段 | 例子 | 必填? |
|---|---|---|
| label | `dalle-via-myproxy` | 是 |
| upstream url | `https://your-proxy.com/v1/images/generations` | 是 |
| api key | `sk-xxx` | 否(但实际跑要有) |
| edit url | `https://your-proxy.com/v1/images/edits` | 否 |
| model | `dall-e-3` | 否 |
| default size | `1024x1024` 或 `auto` | 否 |
| default quality | `standard` / `hd` / `auto` | 否 |

填 `auto` 时,代码不会把 `size` 字段发上去,让模型自己决定。`quality` 同理。

## 11. 通过 API 添加配置(脚本化)

```bash
curl -X POST http://127.0.0.1:5050/api/imagen/config \
  -H 'Content-Type: application/json' \
  -d '{
    "label": "dalle-via-myproxy",
    "upstream_url": "https://your-proxy.com/v1/images/generations",
    "upstream_key": "sk-xxx",
    "edit_url": "https://your-proxy.com/v1/images/edits",
    "model": "dall-e-3",
    "default_size": "1024x1024",
    "default_quality": "standard",
    "activate": true
  }'
```

返回 `{"ok": true, "id": <int>}`。

---

# 第三部分:API 参考

## 12. endpoint 全集

所有路由都注册在 `imagen_bp` Blueprint 下,prefix 是空(直接挂根域名)。

### 12.1 页面

| Method | 路径 | 说明 |
|---|---|---|
| GET | `/imagen` | 渲染 `imagen.html` |

### 12.2 配置管理

| Method | 路径 | 说明 |
|---|---|---|
| GET | `/api/imagen/config` | 列出所有配置,key 已脱敏 |
| POST | `/api/imagen/config` | 新建或更新(看 body 有没有 `id`) |
| DELETE | `/api/imagen/config/<id>` | 删除 |
| POST | `/api/imagen/config/switch` | 切换激活,body `{"id": N}` |

POST 时 `upstream_key` 留空 = 保留旧 key(配合脱敏 UI)。
POST 时加 `"activate": true` = 保存后立刻激活。
删除当前激活的会自动把"最新一条剩下的"提为激活。

### 12.3 生成 / 编辑(异步)

| Method | 路径 | 说明 |
|---|---|---|
| POST | `/api/imagen/generate` | 文生图,JSON body |
| POST | `/api/imagen/edit` | 图生图,multipart form |
| GET | `/api/imagen/task/<id>` | 查任务状态 |

#### `/api/imagen/generate` 请求

```json
{
  "prompt": "a cat in a hat",
  "size": "1024x1024",           // 可选,默认 config 的 default_size
  "quality": "standard",          // 可选
  "model": "dall-e-3",            // 可选,默认 config 的 model
  "n": 1,                         // 可选,默认 1
  "response_format": "b64_json"   // 可选,强制让上游返回 base64
}
```

返回:
```json
{
  "ok": true,
  "task_id": 42,
  "status": "running"
}
```

#### `/api/imagen/edit` 请求(multipart form)

字段:
- `prompt` (text)
- `image` (file,< 10 MB)
- `size` (text, 可选)
- `model` (text, 可选)
- `n` (text, 可选)

```bash
curl -X POST http://127.0.0.1:5050/api/imagen/edit \
  -F prompt="a cat in a hat" \
  -F image=@reference.png \
  -F size=1024x1024
```

返回同 generate。

#### `/api/imagen/task/<id>` 返回

```json
{
  "id": 42,
  "status": "running" | "success" | "failed",
  "prompt": "...",
  "image_url": "...",          // success 才有
  "error": "...",              // failed 才有
  "history_id": 123,           // success 才有
  "size": "1024x1024",
  "model": "...",
  "has_reference": 0,
  "created_at": "2026-06-29 21:00:00",
  "updated_at": "2026-06-29 21:02:31"
}
```

### 12.4 历史

| Method | 路径 | 说明 |
|---|---|---|
| GET | `/api/imagen/history?limit=30&before_id=N` | 倒序分页 |
| DELETE | `/api/imagen/history/<id>` | 删一条 |
| DELETE | `/api/imagen/history?before_days=N` | 删 N 天前所有 |
| DELETE | `/api/imagen/history?all=1` | 全删 |

GET 返回:
```json
{
  "items": [...],
  "total": 150,
  "next_before_id": 121
}
```

`next_before_id` 是下一页用的 cursor。null 代表没下一页了。

---

# 第四部分:工作原理

## 13. 数据流总览

```
┌──────────────────────────────────────────────────────────────────┐
│  imagen.html (composer)                                          │
│   └─ POST /api/imagen/generate  ────►  立即返回 {task_id}        │
│                                          │                       │
│                                          ▼                       │
│                                  起 daemon thread                │
│                                          │                       │
│                                          ▼                       │
│                              requests.post(上游)  timeout=1200s  │
│                                          │                       │
│                          ┌───────────────┼──────────────┐        │
│                          ▼               ▼              ▼        │
│                       200 OK         非200         非JSON        │
│                          │               │              │        │
│                  _parse_*_response()     │              │        │
│                          │           标 failed       标 failed   │
│                  _record_history()       │              │        │
│                          │               ▼              ▼        │
│                  _update_task(success)  imagen_tasks.error 字段  │
│                                                                  │
│   前端每 4s GET /api/imagen/task/<id>   │                        │
│                          ▼                                       │
│              success → 替换 pending bubble 为图片                │
│              failed  → 移除 pending + toast 错误                 │
└──────────────────────────────────────────────────────────────────┘
```

## 14. 异步任务化的细节

### 14.1 前端提交流程(`onSend()`)

1. 拿 prompt + (可选)`state.attachedFile`
2. 立刻创建 pending bubble(转圈点 + prompt)
3. POST `/api/imagen/generate` 或 `/edit`
4. 收到 `{task_id}` → 启动 `pollImagenTask(taskId, pending, prompt)`
5. 发送按钮立刻解锁,可以接着提交下一个

### 14.2 后端启动任务

```python
task_id = _create_task(prompt, size, model, has_reference=False)
threading.Thread(
    target=_run_generate_job,
    args=(task_id, dict(cfg), body, chat_mode, prompt, size, model),
    daemon=True
).start()
return jsonify({'ok': True, 'task_id': task_id, 'status': 'running'})
```

daemon thread 在进程退出时被砍掉。重启服务时正在跑的任务会卡在 running,25 分钟后下次 poll 会被 safety net 标 failed。

### 14.3 后台 worker 做什么(`_run_generate_job`)

1. `requests.post(upstream, timeout=1200)` ← 20 分钟硬上限
2. 上游 timeout/连接失败 → 标 failed
3. HTTP 状态 >=400 → 标 failed,error 字段填 `upstream <code>: <body 前 500 字符>`
4. 响应非 JSON → 标 failed
5. 成功 → 按 `chat_mode` 选 `_parse_chat_response` 或 `_parse_image_response`
6. 解析出 image URL → `_record_history(...)` 写 `imagen_history`
7. `_update_task(status='success', image_url, history_id)`

任何阶段抛异常 → 标 failed,error 字段填 `type+message`,worker 不会卡死。

### 14.4 前端 polling(`pollImagenTask`)

```
间隔 4s 一次
elapsed > 60s  → 间隔升到 8s
elapsed > 300s → 间隔升到 15s
没有总时间上限(后端 25min safety net 兜底)
```

收到状态后:
- `running` → 继续等
- `success` → 删 pending,把图渲染到 feed 末尾
- `failed`  → 删 pending,toast 错误信息
- 网络抖动(fetch 异常)→ 不算失败,继续下一次 poll

### 14.5 历史 vs 任务的关系

- 任务成功后才会写一行到 `imagen_history`
- **失败的任务不会出现在历史里**
- 历史的 `id` ≠ 任务的 `task_id`,任务里有 `history_id` 反向关联

## 15. 参考图(图生图)

### 15.1 触发条件

只有当前激活的配置填了 `edit_url`,左下角附件按钮才点得了。否则灰色,点击 toast `当前配置没填 edit url,无法用参考图`。

### 15.2 限制

- 单张图,**最大 10 MB**(前端硬限,改 `imagen.html` 里 `10 * 1024 * 1024`)
- 只在内存中传给上游,不在本地持久化原图
- 生成历史里 `image_url` 是上游返回的新图,不会存原参考图

### 15.3 上游格式

**image-gen 模式**(标准):multipart form
```
image: <file binary>
prompt: <text>
size, model, n
```
代码不发 Content-Type,让 requests 自己生成 multipart boundary。

**chat 模式**:base64 + data URL 塞进 messages
```json
{
  "messages": [{
    "role": "user",
    "content": [
      {"type":"text", "text": "prompt"},
      {"type":"image_url", "image_url": {"url": "data:image/png;base64,..."}}
    ]
  }]
}
```

## 16. 响应解析

### 16.1 `_parse_image_response`(标准模式)

按顺序:
1. `payload['data'][0]['url']` 存在 → 直接用,返回 `(url, False)`
2. `payload['data'][0]['b64_json']` 存在 → 用 `_persist_b64_png` 落盘,返回 `(本地 URL, True)`
3. 都没有 → 返回 `(None, False)`,任务标 failed

`_persist_b64_png` 的落盘规则:
- 路径:`<UPLOAD_DIR>/<YYYYMMDD>/<unix_ts>_<md5前10位>.png`
- 公网 URL:`/static/uploads/imagen/<YYYYMMDD>/...`

### 16.2 `_parse_chat_response`(chat-completions 模式)

按顺序:
1. `content` 是 list(multimodal)→ 遍历每个 part:
   - `type=image_url` → 用 `image_url.url`
   - 否则从 `part.text` 字符串里抠 URL
2. `content` 是 string → 直接抠 URL
3. 抠 URL 策略:
   - 先匹配 markdown 图链 `![alt](url)`
   - 退而求其次找任意 `https?://...`
   - 都没有 → 返回 None

> ⚠️ inline data URL(`data:image/png;base64,...`)目前**不识别**。如果你的上游用这种,需要扩展。

---

# 第五部分:UI 使用

## 17. 主页布局

```
┌─────────────────────────────────┐
│ ‹  imagen                  ≡   │  ← topbar(返回 / 设置抽屉)
├─────────────────────────────────┤
│                                 │
│   [image card]                  │  ← feed(历史,上滑加载更多)
│   prompt · 22:31 · 1024x1024   │
│   [⬇][🗑]                       │
│                                 │
│   [image card] ...              │
│                                 │
├─────────────────────────────────┤
│ [📎] describe an image...  [➤] │  ← composer
└─────────────────────────────────┘
```

## 18. 主页交互速查

| 操作 | 效果 |
|---|---|
| 点图片 | 灯箱放大(再点关掉) |
| 点 ⬇ | 下载;同源直接 blob,跨域 CORS 拦了就开新窗口让你长按存 |
| 点 🗑 | 删除该条(确认弹窗) |
| 点 📎 | 选参考图,缩略图显示在按钮上 |
| 点 ✕(参考图右上角) | 清掉参考图 |
| Enter | 发送(Shift+Enter 换行) |
| 上滑 feed | 触发分页 `loadHistory(true)` |

## 19. 设置抽屉(点 ≡)

### 19.1 上半:API Configs 列表

每张卡显示 label / url / edit url / model / size / quality / 脱敏 key。

- `use`(非激活时显示):一键切换
- `edit`:把配置反填到下方表单,可改可保存
- `delete`:删除

### 19.2 中:New Config / Edit Config 表单

字段见 §10。三个按钮:
- `save`:保存,不切换激活
- `save & activate`:保存并立刻激活
- `cancel edit`:仅在编辑模式下出现,放弃改动

### 19.3 下:History Cleanup

四个按钮:
- older than 2 / 10 / 30 days
- delete ALL(双重确认)

---

# 第六部分:运维

## 20. 文件位置一览

| 用途 | 路径 |
|---|---|
| 后端 blueprint | `/opt/imagen-app/imagen_api.py` |
| 前端 | `/opt/imagen-app/static/imagen.html` |
| 数据库 | `/opt/imagen-app/imagen-app.db` |
| 持久化图片 | `/opt/imagen-app/static/uploads/imagen/<YYYYMMDD>/` |
| 公网 URL 前缀 | `/static/uploads/imagen/...` |
| systemd 单元 | `/etc/systemd/system/imagen-app.service` |
| 日志 | `journalctl -u imagen-app` |

## 21. 改完代码

```bash
systemctl restart imagen-app
journalctl -u imagen-app -n 30 --no-pager
```

如果改了 `imagen.html`,浏览器可能缓存,加 `?v=N` 或者强制刷新。

## 22. 备份

### 22.1 数据库

```bash
sqlite3 /opt/imagen-app/imagen-app.db ".backup '/backup/imagen-app-$(date +%Y%m%d).db'"
```

或者直接 cp(SQLite 在 WAL 模式下也安全,但推荐用 `.backup` 命令):

```bash
cp /opt/imagen-app/imagen-app.db /backup/imagen-app-$(date +%Y%m%d).db
```

### 22.2 持久化图片

```bash
rsync -av /opt/imagen-app/static/uploads/imagen/ /backup/imagen-images/
```

### 22.3 推荐 crontab

```cron
# 每天 3:00 备份数据库,保留 7 天
0 3 * * * sqlite3 /opt/imagen-app/imagen-app.db ".backup '/backup/imagen-app-$(date +\%Y\%m\%d).db'" && find /backup -name 'imagen-app-*.db' -mtime +7 -delete
```

## 23. 日志

```bash
# 实时
journalctl -u imagen-app -f

# 最近 100 行
journalctl -u imagen-app -n 100 --no-pager

# 过滤 imagen 相关错误
journalctl -u imagen-app | grep -E 'imagen:|ERROR|Traceback'

# 某个时间段
journalctl -u imagen-app --since "2026-06-29 10:00" --until "2026-06-29 12:00"
```

## 24. 改静态文件的标准操作

```bash
# 1. 备份
cp /opt/imagen-app/static/imagen.html \
   /opt/imagen-app/static/imagen.html.bak.$(date +%s)

# 2. 改

# 3. 缓存破坏(如果有版本号系统)
sed -i 's/?v=15\b/?v=16/g' /opt/imagen-app/static/imagen.html

# 4. 重启不需要 — 静态文件直接 nginx 或 Flask 起作用
```

改 Python 代码必须重启服务:

```bash
# 1. 备份
cp /opt/imagen-app/imagen_api.py \
   /opt/imagen-app/imagen_api.py.bak.$(date +%s)

# 2. 改

# 3. 语法检查
python3.11 -c "import ast; ast.parse(open('/opt/imagen-app/imagen_api.py').read())"

# 4. 重启
systemctl restart imagen-app

# 5. 验证
systemctl status imagen-app
journalctl -u imagen-app -n 20
```

---

# 第七部分:故障排查

## 25. 常见错误清单

### 「提交失败」 / save 没反应

检查服务和日志:

```bash
systemctl status imagen-app
journalctl -u imagen-app -n 30 --no-pager
```

### 图片永远转圈

```sql
SELECT id, status, error, created_at, updated_at
FROM imagen_tasks ORDER BY id DESC LIMIT 5;
```

- 25 分钟后仍 `running` → 下次 poll 会自动标 failed
- 任务标 success 但前端没刷新 → 前端 polling 网络一直异常,刷新页面后图会在 history 里

### Toast 错误「upstream 502 / 503」

上游 API 挂了或限流。换个上游或过几分钟重试。

### Toast 错误「no image in response」

上游返回了 JSON 但没图。常见原因:
- 模型名(`model` 字段)上游不认
- 上游被风控,返回了文字拒绝(chat mode 尤其常见)
- chat mode 上游回了 base64(目前不解析,见 §16.2)

查具体错误:

```sql
SELECT error FROM imagen_tasks WHERE id=<task_id>;
```

### 「图片不能超过 10MB」

前端硬限,改 `imagen.html` 里 `10 * 1024 * 1024` 这一行。

### 历史里显示「image expired or unavailable」

```sql
SELECT image_url FROM imagen_history WHERE id=<id>;
```

- 是 `https://...` 上游直链 → 过期了,删了重生
- 是 `/static/uploads/imagen/...` → 检查本地文件还在不在

### 附件按钮一直点不动

当前激活的配置没填 `edit_url`。在抽屉里 `edit` 那个配置,补上 edit url,save。

### 后端日志看到 `imagen: _run_generate_job crashed`

代码 bug,traceback 在前几行 `journalctl` 里找。

### 数据库锁定 `database is locked`

SQLite 在高并发写时会锁。可以启用 WAL:

```bash
sqlite3 /opt/imagen-app/imagen-app.db 'PRAGMA journal_mode=WAL;'
```

## 26. 调试一个失败任务的完整 walkthrough

假设用户报告"刚才那个 prompt 生成失败了":

```bash
# 1. 找最近 10 个 failed 任务
sqlite3 /opt/imagen-app/imagen-app.db <<'SQL'
SELECT id, substr(prompt,1,40), status, substr(error,1,200), created_at
FROM imagen_tasks WHERE status='failed'
ORDER BY id DESC LIMIT 10;
SQL

# 2. 锁定那条,看完整 error
sqlite3 /opt/imagen-app/imagen-app.db \
  "SELECT prompt, error, model, size FROM imagen_tasks WHERE id=<id>;"

# 3. error 字段一般已经够,如果不够看后端日志
journalctl -u imagen-app --since "2026-06-29 14:00" | grep -A 20 "_run_generate_job"

# 4. 复现:同样的 prompt 通过 API 直接发,看上游裸响应
curl -v -X POST https://your-proxy.com/v1/images/generations \
  -H "Authorization: Bearer sk-xxx" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"<复制 prompt>","model":"<复制 model>","size":"1024x1024"}'
```

---

# 第八部分:扩展与限制

## 27. 已知限制

- chat mode 下不识别 base64 inline data URL
- 一次只能传一张参考图
- `imagen_tasks` 表永远累积,需要手动清理(或加 cron)
- daemon thread 在 gunicorn worker 重启时被砍,任务会在 running 状态卡 25 分钟才被标 failed
- 没有任务列表 UI,失败的任务只能通过 SQL 查

## 28. 加新功能的合适位置

| 想做的事 | 改哪 |
|---|---|
| 任务列表页 | 新增路由 `/api/imagen/tasks` 列出 + 在 `imagen.html` 加抽屉 tab |
| 失败重试按钮 | 在 task GET 返回里多带原参数,前端读出来塞回 generate API |
| 多张参考图 | `_run_edit_job` 接收 list,chat mode 的 messages 每张图加一个 part |
| chat mode 识别 base64 | `_parse_chat_response` 加 regex `data:image/[^;]+;base64,([A-Za-z0-9+/=]+)` 然后调 `_persist_b64_png` |
| 任务定期清理 | 加 `/api/imagen/tasks?before_days=N` DELETE 路由,模仿 history 的清理 |
| 接更多上游(stable diffusion 之类) | 新增 `_is_sd_endpoint` + `_parse_sd_response`,在 `_run_*_job` 里 dispatch |

---

# 附录:常用 SQL

```sql
-- 看最近 10 个任务
SELECT id, status, has_reference, substr(prompt,1,40) p, error, created_at
FROM imagen_tasks ORDER BY id DESC LIMIT 10;

-- 看最近 10 条历史
SELECT id, substr(prompt,1,40) p, model, size, has_reference, created_at
FROM imagen_history ORDER BY id DESC LIMIT 10;

-- 当前激活配置
SELECT id, label, upstream_url, edit_url, model
FROM imagen_config WHERE is_current=1;

-- 失败任务统计(最近 100 个)
SELECT status, COUNT(*) FROM imagen_tasks
WHERE id > (SELECT MAX(id)-100 FROM imagen_tasks)
GROUP BY status;

-- 重置卡住的 running 任务(谨慎)
UPDATE imagen_tasks SET status='failed', error='manually reset'
WHERE status='running' AND updated_at < datetime('now','+8 hours','-1 hour');

-- 看某个时段的生成量
SELECT substr(created_at,1,10) day, COUNT(*) n
FROM imagen_history
WHERE created_at > datetime('now','+8 hours','-30 days')
GROUP BY day ORDER BY day DESC;

-- 按 model 统计
SELECT model, COUNT(*) FROM imagen_history GROUP BY model ORDER BY 2 DESC;

-- 找到所有上游直链(可能已过期)的历史
SELECT id, substr(prompt,1,40), image_url FROM imagen_history
WHERE image_url LIKE 'http%' ORDER BY id DESC;

-- 占用磁盘清理:删 30 天前 + 上游直链的历史
DELETE FROM imagen_history
WHERE created_at < datetime('now','+8 hours','-30 days')
   OR image_url LIKE 'http%';

-- 看持久化图片占了多少磁盘(在 shell 里跑)
-- du -sh /opt/imagen-app/static/uploads/imagen/
```

---

文档版本:2026-06-29,对应异步任务化改造后的代码状态。