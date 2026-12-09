<!-- Page 1 -->

从零搭建你的私⼈ AI 前端：完整教程


 ⼀份完整的教程，涵盖聊天核⼼、记忆系统、扩展功能的全部实现。 你可以把这份教程直接交
 给 Claude，让它帮你⼀步步搭建。



⽬录

 1. 基础架构

 2. 核⼼：聊天系统

 3. 记忆系统

 4. 扩展功能

 5. 前端设计

 6. 运维与⾃动化



⼀、基础架构

1.1 你需要什么

  ⼀台 VPS（推荐 4GB 内存，Ubuntu 22/24）

  ⼀个域名（⽤于 HTTPS）

   Anthropic API Key（⽤于聊天）

  ⼀个便宜的 API 转发渠道 Key（⽤于摘要压缩等后台任务，节省主⼒ Key 额度）

1.2 技术栈


 前端：原⽣ HTML/CSS/JS（单⽂件 PWA，⽆框架）
 后端：Python 3.11 + Flask
 数据库：SQLite（单⽂件，零配置）
 反代：Nginx + Let's Encrypt SSL
 向量模型：BAAI/bge-small-zh-v1.5（本地运⾏，不调 API）
 分词：jieba（本地运⾏）

---

<!-- Page 2 -->

为什么选这些：

    Flask 和 SQLite 是最轻量的组合，⼀台 4GB VPS 跑得动全部服务

  前端不⽤框架，单个 HTML ⽂件包含所有逻辑，迭代快，不需要编译

  向量模型和分词全部本地跑，搜索不消耗任何 API token

1.3 ⽬录结构


  /opt/myapp/
  ├── app.py                 # Flask 主应⽤（路由、API 端点）
  ├── chat_ai.py             # 聊天核⼼（system prompt 组装、消息压缩、记忆召回）
  ├── gateway.py             # API ⽹关（多 Key 路由、pricing、token 计费）
  ├── vector_search.py       # 向量搜索（embedding、BM25、混合搜索）
  ├── memory_graph.py        # 关系图谱（⾃动建边、⼀跳扩展）
  ├── chunk_summarizer.py    # LLM 对话摘要（给 chunk ⽣成摘要再 embed）
  ├── vector_maintain.py     # 向量维护（cron 定时任务的⼊⼝）
  ├── imp_care.py            # ⾃动关⼼（定时发消息）
  ├── chat_proactive.py      # 主动聊天（条件触发）
  ├── briefing.py            # 早晚 Briefing
  ├── sticker_api.py         # 表情包系统
  ├── book_api.py            # 读书器 API
  ├── mcp_client.py          # MCP ⼯具调⽤客户端
  ├── push_notify.py         # Web Push 推送
  ├── .env                   # 环境变量（API Key 等）
  ├── memories.db            # SQLite 数据库（所有数据）
  └── static/
      ├── index.html          # 记忆库⾸⻚
      ├── chat.html           # 聊天界⾯
      ├── dashboard.html      # 控制⾯板
      ├── reader.html         # 读书器
      ├── gomoku.html         # 五⼦棋
      ├── persona.html        # ⼈设管理
      ├── mcp.html            # MCP 管理
      ├── manifest.json       # PWA 配置
      ├── sw.js               # Service Worker
      └── stickers/           # 表情包图⽚


1.4 环境配置


  # 安装 Python 3.11
  sudo apt update && sudo apt install -y python3.11 python3.11-venv python3-pip


  # 安装依赖

---

<!-- Page 3 -->

pip3.11 install flask requests anthropic sentence-transformers jieba numpy --brea


  # 安装 Nginx
  sudo apt install -y nginx certbot python3-certbot-nginx


  # 配置 SSL
  sudo certbot --nginx -d yourdomain.com


1.5 .env ⽂件


  # 主⼒ API Key（聊天⽤）
  ANTHROPIC_API_KEY=sk-ant-xxx


  # 便宜渠道 Key（摘要压缩、⾃动关⼼等后台任务⽤，不吃主⼒额度）
  WIND_API_KEY=sk-xxx


  # Web Push VAPID Key（可选，⽤于推送通知）
  VAPID_PRIVATE_KEY=xxx


1.6 数据库初始化

所有表在 app.py 启动时⾃动创建。核⼼表结构：


  -- 记忆帖⼦（⻓期记忆的载体）
  CREATE TABLE posts (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      type TEXT NOT NULL,          -- MEMORY/EVENT/MOMENT/PROMISES/WISHLIST 等
      content TEXT NOT NULL,
      created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
  );


  -- 聊天消息
  CREATE TABLE chat_messages (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      session_id INTEGER DEFAULT 1,
      author TEXT NOT NULL,        -- 'user' 或 'assistant'（你可以⾃定义名字）
      content TEXT NOT NULL,
      msg_type TEXT DEFAULT 'text', -- text/image/sticker/tool_use
      created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
  );


  -- 聊天 Session
  CREATE TABLE chat_sessions (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      name TEXT DEFAULT '新对话',

---

<!-- Page 4 -->

summary TEXT DEFAULT '',     -- 压缩摘要存这⾥
    created_at DATETIME DEFAULT (datetime('now', '+8 hours')),
    updated_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 帖⼦向量
CREATE TABLE post_embeddings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    post_id INTEGER UNIQUE NOT NULL,
    embedding BLOB NOT NULL,
    updated_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 对话 Chunk 向量（含 LLM 摘要）
CREATE TABLE chat_chunk_embeddings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id INTEGER NOT NULL,
    msg_id_start INTEGER NOT NULL,
    msg_id_end INTEGER NOT NULL,
    chunk_text TEXT NOT NULL,     -- 原始对话⽂本（BM25 ⽤）
    summary TEXT DEFAULT '',      -- LLM ⽣成的⼀句话摘要（向量 embed ⽤）
    embedding BLOB NOT NULL,
    updated_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 记忆关系图谱
CREATE TABLE memory_edges (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source_id INTEGER NOT NULL,
    source_type TEXT NOT NULL,    -- 'post' 或 'chat'
    target_id INTEGER NOT NULL,
    target_type TEXT NOT NULL,
    weight REAL DEFAULT 0,       -- cosine similarity
    UNIQUE(source_id, source_type, target_id, target_type)
);


-- API ⽹关⽤量追踪
CREATE TABLE gateway_usage (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT DEFAULT '',
    model TEXT DEFAULT '',
    input_tokens INTEGER DEFAULT 0,
    output_tokens INTEGER DEFAULT 0,
    cache_read_tokens INTEGER DEFAULT 0,
    cache_write_tokens INTEGER DEFAULT 0,
    cost_usd REAL DEFAULT 0,
    created_at DATETIME DEFAULT (datetime('now', '+8 hours'))

---

<!-- Page 5 -->

);


-- API 定价配置
CREATE TABLE pricing_config (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    model TEXT NOT NULL,
    input_price REAL NOT NULL,       -- $/M tokens
    output_price REAL NOT NULL,
    cache_read_price REAL DEFAULT 0,
    cache_write_price REAL DEFAULT 0,
    is_current INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 表情包
CREATE TABLE stickers (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    filename TEXT NOT NULL,
    label TEXT DEFAULT '',        -- vision ⾃动⽣成的描述
    created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 评论
CREATE TABLE comments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    post_id INTEGER NOT NULL,
    content TEXT NOT NULL,
    author TEXT DEFAULT 'assistant',
    created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 信件
CREATE TABLE letters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    author TEXT NOT NULL,
    content TEXT NOT NULL,
    is_read INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
);


-- 倒计时
CREATE TABLE countdowns (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    target_date TEXT NOT NULL,
    created_at DATETIME DEFAULT (datetime('now', '+8 hours'))

---

<!-- Page 6 -->

);


  -- Daily Check-in
  CREATE TABLE daily_checkin (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      date TEXT NOT NULL,
      breakfast TEXT DEFAULT '',
      lunch TEXT DEFAULT '',
      dinner TEXT DEFAULT '',
      wake_time TEXT DEFAULT '',
      sleep_time TEXT DEFAULT '',
      note TEXT DEFAULT '',
      created_at DATETIME DEFAULT (datetime('now', '+8 hours'))
  );


1.7 Nginx 配置


  server {
      listen 443 ssl;
      server_name yourdomain.com;


      ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;


      # 主应⽤
      location / {
          proxy_pass http://127.0.0.1:5050;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
      }


      # API ⽹关
      location /gateway/ {
          proxy_pass http://127.0.0.1:5051/;
      }


      # MCP SSE 事件⽹关
      location /mcp/ {
          proxy_pass http://127.0.0.1:3456/;
          proxy_http_version 1.1;
          proxy_set_header Connection '';
          proxy_buffering off;
          chunked_transfer_encoding off;
      }


      # 上传⽂件⼤⼩限制

---

<!-- Page 7 -->

client_max_body_size 20M;
  }


1.8 进程管理


  # 启动主应⽤
  cd /opt/myapp && nohup python3.11 app.py > /tmp/app.log 2>&1 &


  # 启动 API ⽹关
  cd /opt/myapp && nohup python3.11 gateway.py > /tmp/gateway.log 2>&1 &


  # 启动 MCP 事件⽹关
  cd /opt/myapp && nohup python3.11 mcp_client.py > /tmp/mcp.log 2>&1 &


  # 重启主应⽤的标准流程
  fuser -k 5050/tcp; sleep 2; cd /opt/myapp && nohup python3.11 app.py > /tmp/app.l



⼆、核⼼：聊天系统

这是整个系统最核⼼的部分。聊天系统负责：接收⽤户消息 → 组装 System Prompt → 调⽤ API
→ 返回回复 → 存储消息。

2.1 聊天流程总览


 ⽤户发消息
      ↓
  chat_ai.py: generate_reply()
      ↓
  ┌─────────────────────────────────────────┐
  │ 1. 检查是否需要压缩旧消息              │
  │   (消息数 > 40 → compress_old_messages) │
  │                                          │
  │ 2. 组装 System Prompt                   │
  │    ├── 当前时间                          │
  │    ├── ⼈设 prompt                       │
  │    ├── 记忆上下⽂（置顶的记忆/事件）     │
  │    ├── 向量召回的相关记忆               │
  │    └── sticker 列表                     │
  │                                          │
  │ 3. 获取聊天历史                          │
  │    ├── Session 摘要（压缩后的早期对话）  │
  │    └── 最近 20 条消息原⽂               │

---

<!-- Page 8 -->

│                                          │
  │ 4. 添加 Cache Breakpoint               │
  │   (在 system prompt 和消息之间插⼊)     │
  │                                          │
  │ 5. 调⽤ Anthropic API                   │
  │    (streaming / non-streaming)           │
  │                                          │
  │ 6. 解析回复（thinking + text）          │
  │                                          │
  │ 7. 存储消息到 chat_messages              │
  │                                          │
  │ 8. 记录 token ⽤量到 gateway_usage      │
  └─────────────────────────────────────────┘
      ↓
 返回回复给前端


2.2 System Prompt 组装

System Prompt 是聊天质量的核⼼。组装顺序决定了 Prompt Cache 的命中率。

原则：变化频率低的放前⾯，变化频率⾼的放后⾯。


  def build_system_prompt(memory_ctx):
      parts = []

      # ① ⼈设 prompt（⼏乎不变 → 命中缓存）
      persona = load_prompt('persona.txt')  # 从⽂件加载
      parts.append(persona)

      # ② 记忆上下⽂（每天变⼀次）
     parts.append(f"【记忆上下⽂】\n{memory_ctx}")

      # ③ 当前时间（每次都变，放最后）
      time_ctx = get_time_context()
     parts.append(f"【当前时间】\n{time_ctx}")

      # ④ 向量召回的相关记忆（每次不同）
      # 注意：这部分在 generate_reply ⾥动态插⼊


      return '\n\n'.join(parts)


时间感知：


  def get_time_context():
      now = datetime.datetime.utcnow() + datetime.timedelta(hours=8)  # 北京时间
      weekdays = ['周⼀','周⼆','周三','周四','周五','周六','周⽇']

---

<!-- Page 9 -->

wd = weekdays[now.weekday()]
      hour = now.hour


      if hour < 6: period = '凌晨'
      elif hour < 9: period = '早上'
      elif hour < 12: period = '上午'
      elif hour < 14: period = '中午'
      elif hour < 17: period = '下午'
      elif hour < 19: period = '傍晚'
      elif hour < 22: period = '晚上'
      else: period = '深夜'


      return f"现在是{now.strftime('%Y年%m⽉%d⽇')} {wd} {period} {now.strftime('%H:%


2.3 Prompt Cache（核⼼优化）

Prompt Cache 是省钱的关键。Anthropic 的 cache 机制：如果两次请求的 system prompt 前缀
完全⼀样，第⼆次的相同部分不重新计费。

缓存断点设计：


  def _system_with_cache(system_str):
     """在 system prompt 的关键位置插⼊ cache 断点。"""
      return [
          {
              "type": "text",
              "text": system_str,
              "cache_control": {"type": "ephemeral"}  # 标记为可缓存
          }
      ]


  def _add_message_cache_breakpoints(messages):
    """在消息列表的早期部分也加缓存断点。"""
      # 倒数第 3 条消息加⼀个断点（这些消息下⼀轮还在）
      if len(messages) >= 3:
          msg = messages[-3]
          if isinstance(msg['content'], str):
              msg['content'] = [
                  {"type": "text", "text": msg['content'],
                   "cache_control": {"type": "ephemeral"}}
              ]
      return messages


为什么能达到 96% 命中率：

   System prompt（⼈设 + 记忆上下⽂）⼏乎不变 → 每次都命中

---

<!-- Page 10 -->

消息压缩后，早期消息变成固定的摘要 → 也命中

  只有最新的 2-3 条消息是新的 → 只有这部分重新计费

2.4 API ⽹关

⽹关是⼀个独⽴进程（端⼝ 5051），负责：

  多 API Key 轮换（⼀个 Key 到额度了⾃动切换）

   Token 计费和花费追踪

  ⽀持不同的上游（官⽅ Anthropic、第三⽅转发渠道等）


  # gateway.py 核⼼逻辑
  class APIGateway:
      def __init__(self):
          self.load_pricing_config()


      def load_pricing_config(self):
      """从数据库加载当前⽣效的 pricing 配置。"""
          conn = get_db()
          row = conn.execute(
              "SELECT * FROM pricing_config WHERE is_current=1 ORDER BY id DESC LIM
          ).fetchone()
          self.config = row


      def route_request(self, payload):
       """路由请求到合适的上游。"""
          # 1. 根据配置选择上游 URL 和 Key
          upstream_url = self.config['upstream_url']
          api_key = self.config['api_key']


          # 2. 转发请求
          resp = requests.post(upstream_url,
              headers={'x-api-key': api_key, ...},
              json=payload)


          # 3. 记录⽤量
          usage = resp.json().get('usage', {})
          self.log_usage(usage)


          return resp


      def log_usage(self, usage):
        """记录 token ⽤量和花费。"""
          conn = get_db()

---

<!-- Page 11 -->

input_cost = usage['input_tokens'] * self.config['input_price'] / 1_000_0
          output_cost = usage['output_tokens'] * self.config['output_price'] / 1_00
          cache_read_cost = usage.get('cache_read_tokens', 0) * self.config['cache_
          # ... 写⼊ gateway_usage 表


监控台：前端 dashboard.html 从 /api/gateway/stats 拉取统计数据，展示：

  今⽇ / 本⽉ token ⽤量

  花费趋势图

   Cache 命中率

  每次请求的详细⽇志

2.5 Session 管理

⽀持多个聊天 Session，每个 Session 独⽴的消息历史和压缩摘要。


  @app.route('/api/chat/sessions', methods=['GET'])
  def list_sessions():
      conn = get_db()
      rows = conn.execute("SELECT id, name, updated_at FROM chat_sessions ORDER BY
      return jsonify({'sessions': [dict(r) for r in rows]})


  @app.route('/api/chat/sessions', methods=['POST'])
  def create_session():
      conn = get_db()
      conn.execute("INSERT INTO chat_sessions (name) VALUES (?)", ('新对话',))
      conn.commit()
      return jsonify({'id': conn.execute("SELECT last_insert_rowid()").fetchone()[0


2.6 消息压缩（短期记忆核⼼）

这是控制 token 成本的关键机制。当消息数超过阈值，⾃动触发压缩。


  def compress_old_messages(session_id, threshold=40, keep_recent=20):
    """压缩旧消息为摘要，只保留最近 keep_recent 条原⽂。"""
      conn = get_db()
      messages = conn.execute(
          "SELECT * FROM chat_messages WHERE session_id=? ORDER BY id",
          (session_id,)
      ).fetchall()


      if len(messages) <= threshold:
          return  # 不需要压缩

---

<!-- Page 12 -->

# 分层：最近的详细，越早的越精简
    old_messages = messages[:-keep_recent]
    total = len(old_messages)


    layers = []
    # 近期（最后 40%）→ 详细记录
    recent_start = int(total * 0.6)
    # 中期（中间 30%）→ 概括
    mid_start = int(total * 0.3)
    # 早期（最前 30%）→ 极简


    # ... 构建分层⽂本 ...


    compress_prompt = f"""请将以下分层对话历史压缩成摘要。


{layer_text}


输出要求：
⽤第三⼈称。按以下格式输出：
【近期】（500-800字）详细记录最近的对话
【中期】（200-350字）概括较早的对话
【早期】（80-150字）极简记录最早的对话


关键规则：
1. 必须保留所有⽇程、⽇期、时间、约定
2. 必须保留具体的数字、⼈名、地点
3. 必须保留所有承诺和待办
4. 禁⽌⽤"讨论了""聊到了"这种空话替代具体内容"""


    # 调⽤便宜渠道 Key 做摘要（不消耗主⼒额度）
    # ⽀持 fallback：opus 失败⾃动切 sonnet
    compress_models = ['claude-opus-4-6', 'claude-sonnet-4-6']
    for model in compress_models:
        resp = requests.post(WIND_API_URL, json={'model': model, ...})
        if resp.status_code == 200:
            break


    summary = parse_response(resp)


    # 保存摘要
    conn.execute(
        "UPDATE chat_sessions SET summary=? WHERE id=?",
        (summary, session_id)
    )


    # 删除已压缩的旧消息（可选：也可以保留原始消息只压缩）

---

<!-- Page 13 -->

old_ids = [m['id'] for m in old_messages]
      conn.execute(f"DELETE FROM chat_messages WHERE id IN ({','.join('?'*len(old_i
      conn.commit()


效果：input token 稳定在 ~10K-15K，不随对话⻓度增⻓。

2.7 流式输出


  @app.route('/api/chat/reply_stream', methods=['POST'])
  def chat_reply_stream():
      session_id = request.json.get('session_id', 1)
      return Response(
          generate_reply_stream(session_id=session_id),
          mimetype='text/event-stream',
          headers={'Cache-Control': 'no-cache', 'X-Accel-Buffering': 'no'}
      )


  def generate_reply_stream(session_id=1):
      """SSE 流式输出，⽀持 thinking block 解析。"""
      # ... 组装 payload ...


      with requests.post(API_URL, json=payload, stream=True) as resp:
          for line in resp.iter_lines():
              if not line:
                  continue
              data = json.loads(line.decode().removeprefix('data: '))
              event_type = data.get('type')


              if event_type == 'content_block_delta':
                  delta = data['delta']
                  if delta.get('type') == 'thinking_delta':
                      yield f"data: {json.dumps({'type':'thinking','text':delta['th
                  elif delta.get('type') == 'text_delta':
                      yield f"data: {json.dumps({'type':'text','text':delta['text']


              elif event_type == 'message_stop':
                  yield f"data: {json.dumps({'type':'done'})}\n\n"


2.8 ⾃动关⼼

定时检查⽤户状态，主动发送关⼼消息。


  # imp_care.py
  def should_send_care():
    """判断是否应该发送关⼼消息。"""

---

<!-- Page 14 -->

conn = get_db()
      last_msg = conn.execute(
          "SELECT created_at FROM chat_messages ORDER BY id DESC LIMIT 1"
      ).fetchone()


      if not last_msg:
          return False


      # 超过 N ⼩时没说话 → 发⼀条关⼼
      hours_since = (beijing_now() - parse_time(last_msg['created_at'])).total_seco
      return hours_since > 4


  def generate_care_message():
    """⽣成关⼼消息。"""
      context = get_recent_context()  # 最近⼏条消息


      resp = requests.post(WIND_API_URL, json={
          'model': 'claude-sonnet-4-6',
          'system': '你是⽤户的 AI 伙伴，根据上下⽂发⼀条简短的关⼼消息。⾃然、不刻板。',
          'messages': [{'role': 'user', 'content': context}]
      })
      return parse_response(resp)


2.9 早晚 Briefing

每天早 8 点和晚 10 点⾃动⽣成当⽇/当晚摘要。


  # briefing.py
  def generate_briefing():
      hour = beijing_now().hour
      if hour < 12:
          prompt = "早安。总结⼀下昨晚到现在的对话要点，提醒今天的⽇程和待办。"
      else:
          prompt = "晚上好。总结⼀下今天的对话要点，提醒明天的安排。"


      # 拉取最近的对话和记忆
      context = build_briefing_context()


      resp = requests.post(WIND_API_URL, json={
          'model': 'claude-sonnet-4-6',
          'messages': [{'role': 'user', 'content': prompt + '\n\n' + context}]
      })


      # 作为系统消息插⼊聊天
      save_message(author='assistant', content=parse_response(resp), msg_type='brie

---

<!-- Page 15 -->

2.10 表情包系统


  # sticker_api.py
  @app.route('/api/stickers/upload', methods=['POST'])
  def upload_sticker():
      file = request.files['file']
      filename = secure_filename(file.filename)
      file.save(f'static/stickers/{filename}')


      # ⽤ Vision ⾃动⽣成标签描述
      label = auto_label_sticker(f'static/stickers/{filename}')


      conn = get_db()
      conn.execute("INSERT INTO stickers (filename, label) VALUES (?,?)", (filename
      conn.commit()
      return jsonify({'ok': True})


  def auto_label_sticker(path):
     """⽤ Claude Vision ⾃动描述表情包内容。"""
      import base64
      with open(path, 'rb') as f:
          b64 = base64.b64encode(f.read()).decode()


      resp = requests.post(API_URL, json={
          'model': 'claude-sonnet-4-6',
          'messages': [{'role': 'user', 'content': [
              {'type': 'image', 'source': {'type': 'base64', 'media_type': 'image/p
              {'type': 'text', 'text': '⽤10个字以内描述这个表情包的情绪和动作。只输出描述，
          ]}]
      })
      return parse_response(resp)


聊天中使⽤表情包：

  在 System Prompt 中注⼊ sticker 列表：[sticker:1] 开⼼撒花、[sticker:2] 委屈巴巴

   ...

    AI 回复时输出 [sticker:5] ，前端识别后渲染为对应图⽚

2.11 图⽚发送


  @app.route('/api/chat/upload', methods=['POST'])
  def chat_upload():
    """上传图⽚，转 base64 存⼊消息。"""
      file = request.files['file']

---

<!-- Page 16 -->

import base64
      b64 = base64.b64encode(file.read()).decode()
      media_type = file.content_type  # image/jpeg, image/png 等


      # 存储为特殊格式的消息
      content = json.dumps({'type': 'image', 'media_type': media_type, 'data': b64}
      save_message(author='user', content=content, msg_type='image')
      return jsonify({'ok': True})


2.12 MCP ⼯具调⽤

MCP（Model Context Protocol）让 AI 可以调⽤外部⼯具。


  # mcp_client.py - SSE 事件⽹关
  # 前端通过 SSE 连接到这个⽹关，实时接收⼯具调⽤事件


  class MCPServer:
      def __init__(self, url, name):
          self.url = url
          self.name = name


      def call_tool(self, tool_name, params):
        """调⽤ MCP 服务器上的⼯具。"""
          resp = requests.post(f"{self.url}/call", json={
              'tool': tool_name,
              'params': params
          })
          return resp.json()


前端 mcp.html 提供管理界⾯，配置 MCP 服务器地址和可⽤⼯具。



三、记忆系统

记忆系统是整个 你的前端 最核⼼的差异化特性。它让 AI 真正”记住”你们的对话。

3.1 记忆架构总览


 记忆系统
  ├── 短期记忆
  │   ├── 当前 Session 最近 20 条消息原⽂
  │   └── 压缩摘要（compress_old_messages ⽣成）
  │
  ├── ⻓期记忆

---

<!-- Page 17 -->

│   ├── 记忆 Posts（⼿动写⼊的重要记忆）
  │   │   ├── MEMORY（重要记忆、⾥程碑）
  │   │   ├── EVENT（约定、规则、事件）
  │   │   ├── MOMENT（⽣活瞬间）
  │   │   ├── PROMISES（承诺）
  │   │   └── WISHLIST（愿望清单）
  │   │
  │   └── 对话 Chunks（⾃动从聊天中提取）
  │       └── 每 10 条消息 → 1 个 Chunk → LLM 摘要 → Embedding
  │
  └── 搜索召回
      ├── 向量语义搜索（bge-small-zh，权重 0.7）
      ├── BM25 关键词搜索（jieba 分词，权重 0.3）
      └── 关系图谱⼀跳扩展（cosine > 0.65 建边）


3.2 向量搜索


  # vector_search.py
  from sentence_transformers import SentenceTransformer
  import numpy as np


  MODEL_NAME = 'BAAI/bge-small-zh-v1.5'
  EMBED_DIM = 512


  _model = None
  def get_model():
      global _model
      if _model is None:
          _model = SentenceTransformer(MODEL_NAME)
      return _model


  def encode_text(text):
    """将⽂本编码为 512 维向量。"""
      model = get_model()
      vec = model.encode(text, normalize_embeddings=True)
      return vec.astype(np.float32)


  def cosine_sim(a, b):
      return float(np.dot(a, b))


  def vec_to_blob(vec):
      return vec.tobytes()


  def blob_to_vec(blob):
      return np.frombuffer(blob, dtype=np.float32)

---

<!-- Page 18 -->

Embedding 新帖⼦（实时，发帖时触发）：


  def embed_post(post_id, content):
    """为单条帖⼦⽣成 embedding。"""
      vec = encode_text(content[:500])
      conn = get_db()
      conn.execute(
          "INSERT OR REPLACE INTO post_embeddings (post_id, embedding) VALUES (?,?)
          (post_id, vec_to_blob(vec))
      )
      conn.commit()


Embedding 对话 Chunks（定时，cron 触发）：


  def embed_chat_chunks(chunk_size=10):
    """将聊天消息按 chunk_size 条分组，⽣成 embedding。"""
      conn = get_db()
      last_id = conn.execute(
          "SELECT COALESCE(MAX(msg_id_end), 0) FROM chat_chunk_embeddings"
      ).fetchone()[0]


      messages = conn.execute(
          "SELECT id, session_id, author, content FROM chat_messages WHERE id > ? O
          (last_id,)
      ).fetchall()


      # 按 session 分组，每 chunk_size 条切⼀个 chunk
      for session_id, msgs in group_by_session(messages):
          for chunk in split_chunks(msgs, chunk_size):
              chunk_text = '\n'.join(f"{m['author']}: {m['content'][:200]}" for m i
              vec = encode_text(chunk_text[:500])


              conn.execute(
                  "INSERT INTO chat_chunk_embeddings (session_id, msg_id_start, msg
                  (session_id, chunk[0]['id'], chunk[-1]['id'], chunk_text, vec_to_
              )
      conn.commit()


3.3 LLM 摘要 Embedding

直接 embed 原始对话效果不好，因为⼤量 sticker、语⽓词、“嗯”、“哈哈” 是噪⾳。⽤ LLM 先
⽣成⼀句话摘要，再 embed 摘要。


  # chunk_summarizer.py
  def summarize_chunk(chunk_text, api_key):

---

<!-- Page 19 -->

"""调⽤ LLM ⽣成⼀句话摘要。"""
      resp = requests.post(API_URL, json={
          'model': 'claude-sonnet-4-6',
          'max_tokens': 200,
          'system': (
        '你是⼀个对话摘要器。⽤⼀到两句中⽂概括这段对话。'
         '不超过80字。必须保留所有具体细节：⽇期、时间、地点、⼈名、数字。'
         '禁⽌抽象化。忽略 sticker 标记和纯语⽓词。'
          ),
          'messages': [{'role': 'user', 'content': f'请概括这段对话：\n\n{chunk_text[:
      })
      return parse_response(resp)


  def summarize_and_reembed(batch_size=20):
    """给没有摘要的 chunk ⽣成摘要，然后⽤摘要重新 embed。"""
      conn = get_db()
      rows = conn.execute(
          "SELECT id, chunk_text FROM chat_chunk_embeddings WHERE summary = '' LIMI
          (batch_size,)
      ).fetchall()


      for row in rows:
          summary = summarize_chunk(row['chunk_text'], WIND_API_KEY)
          if summary:
              vec = encode_text(summary)
              conn.execute(
                  "UPDATE chat_chunk_embeddings SET summary=?, embedding=? WHERE id
                  (summary, vec_to_blob(vec), row['id'])
              )
      conn.commit()


3.4 BM25 关键词搜索

向量搜索擅⻓语义匹配，但具体的名词（⼈名、⽇期、药名）可能被摘要稀释。BM25 ⽤原始
chunk_text 做关键词匹配来兜底。


  import jieba
  import math


  class SimpleBM25:
      def __init__(self, docs, k1=1.5, b=0.75):
          self.k1 = k1
          self.b = b
          self.doc_tokens = [list(jieba.cut(d)) for d in docs]
          self.avgdl = sum(len(t) for t in self.doc_tokens) / max(len(self.doc_toke
          self.N = len(docs)

---

<!-- Page 20 -->

# 计算 IDF
          self.idf = {}
          df = {}
          for tokens in self.doc_tokens:
              for t in set(tokens):
                  df[t] = df.get(t, 0) + 1
          for t, freq in df.items():
              self.idf[t] = math.log((self.N - freq + 0.5) / (freq + 0.5) + 1)


      def score(self, query):
          q_tokens = list(jieba.cut(query))
          scores = []
          for doc_tokens in self.doc_tokens:
              s = 0.0
              dl = len(doc_tokens)
              tf_map = {}
              for t in doc_tokens:
                  tf_map[t] = tf_map.get(t, 0) + 1
              for qt in q_tokens:
                  if qt in tf_map:
                      tf = tf_map[qt]
                      idf = self.idf.get(qt, 0)
                      s += idf * (tf * (self.k1 + 1)) / (tf + self.k1 * (1 - self.b
              scores.append(s)
          return scores


3.5 三路混合搜索


  def search(query, limit=8, types=None, include_chat=True):
    """混合搜索：向量 + BM25 + 图谱扩展。"""
      query_vec = encode_text("为这个句⼦⽣成表示以⽤于检索相关段落：" + query)


      results = {}

      # ① 向量搜索 Posts
      for post in get_all_post_embeddings():
          sim = cosine_sim(query_vec, post['vec'])
          if sim > 0.3:
              results[f"post_{post['id']}"] = {
                  'vec_score': sim, 'bm25_score': 0, ...
              }

      # ② 向量搜索 Chat Chunks
      if include_chat:
          for chunk in get_all_chunk_embeddings():

---

<!-- Page 21 -->

sim = cosine_sim(query_vec, chunk['vec'])
              if sim > 0.3:
                  results[f"chat_{chunk['id']}"] = {
                      'content': chunk['summary'] or chunk['chunk_text'],  # 优先⽤摘
                      'vec_score': sim, 'bm25_score': 0, ...
                  }

      # ③ BM25 关键词搜索（⽤原始 chunk_text）
      if include_chat:
          texts = [c['chunk_text'] for c in all_chunks]
          bm25 = SimpleBM25(texts)
          bm25_scores = bm25.score(query)
          max_bm25 = max(bm25_scores) or 1
          for chunk, bs in zip(all_chunks, bm25_scores):
              if bs > 0:
                  norm_bs = bs / max_bm25
                  key = f"chat_{chunk['id']}"
                  if key in results:
                      results[key]['bm25_score'] = norm_bs
                  elif norm_bs > 0.3:
                      results[key] = {'vec_score': 0, 'bm25_score': norm_bs, ...}

      # ④ 混合评分
      for r in results.values():
          r['score'] = 0.7 * r['vec_score'] + 0.3 * r['bm25_score']

      # ⑤ 图谱⼀跳扩展
      top_hits = sorted(results.values(), key=lambda x: -x['score'])[:5]
      expanded = one_hop_expand([(r['id'], r['source']) for r in top_hits])
      # ... 合并去重 ...


      return sorted(final_results, key=lambda x: -x['score'])[:limit]


3.6 关系图谱

记忆之间⾃动建⽴关联。搜到”看⽛医”能顺带拉出”⽛疼了三天”。


  # memory_graph.py
  def build_edges(force=False):
    """基于向量相似度⾃动建边。"""
      all_items = []  # 收集所有 post 和 chat 的 embedding


      # ... 加载所有 embedding ...


      vecs = np.array([item['vec'] for item in all_items])
      sim_matrix = vecs @ vecs.T  # 批量计算相似度矩阵

---

<!-- Page 22 -->

TOP_K = 5
      THRESHOLD = 0.65


      for i in range(len(all_items)):
          top_indices = np.argsort(sim_matrix[i])[::-1][1:TOP_K+1]
          for j in top_indices:
              if sim_matrix[i][j] >= THRESHOLD:
                  # 建边
                  save_edge(all_items[i], all_items[j], weight=sim_matrix[i][j])


  def one_hop_expand(hit_ids, max_expand=3):
    """从搜索结果出发，沿图谱扩展⼀跳。"""
      expanded = []
      for src_id, src_type in hit_ids:
          neighbors = query_neighbors(src_id, src_type, limit=3)
          for nb in neighbors:
              # 拉取邻居的完整内容
              content = load_memory_content(nb['id'], nb['type'])
              expanded.append({...content, 'score': nb['weight'] * 0.5, 'via_graph'
      return expanded


3.7 遗忘曲线

embedding chunk 不⽆限堆积，按时间衰减清理。


  # vector_maintain.py
  def forgetting_curve_cleanup():
      now = beijing_now()
      day7 = now - timedelta(days=7)
      day14 = now - timedelta(days=14)
      day30 = now - timedelta(days=30)


      for session_id, chunks in group_chunks_by_session():
          for i, chunk in enumerate(chunks):
              msg_time = chunk['msg_time']


              if msg_time >= day7:
                  pass  # 7 天内：全保留
              elif msg_time >= day14:
                  if i % 2 == 1:
                      delete_chunk(chunk['id'])  # 7-14 天：保留⼀半
              elif msg_time >= day30:
                  if i % 4 != 0:
                      delete_chunk(chunk['id'])  # 14-30 天：保留四分之⼀
              else:

---

<!-- Page 23 -->

# 30 天以上：每 session 只留头尾各 2 个
                  if chunk not in (first_2 + last_2):
                      delete_chunk(chunk['id'])


关键：遗忘曲线只清 embedding chunk，不删原始消息。按消息时间算，不按 session。

3.8 ⾃动维护（Cron 五步）


  # vector_maintain.py
  def run_maintenance():
      print("[1] Embedding new posts...")
      vector_search.embed_all_posts()


      print("[2] Embedding new chat chunks...")
      vector_search.embed_chat_chunks()


      print("[3] Summarizing new chunks...")
      chunk_summarizer.summarize_and_reembed(batch_size=20)


      print("[4] Updating memory graph...")
      memory_graph.build_edges()


      print("[5] Running forgetting curve...")
      forgetting_curve_cleanup()


Cron 配置：


  # 凌晨 4 点：完整维护（五步全跑）
  0 20 * * * cd /opt/myapp && python3.11 vector_maintain.py >> /tmp/vector_maintain


  # 下午 4 点：增量 embed（保证新消息及时⼊库）
  0 8 * * * cd /opt/myapp && python3.11 -c 'import vector_search; vector_search.emb



四、扩展功能

4.1 读书器

⽀持 epub 格式电⼦书，在线阅读、标注、书内 AI 聊天。


  # book_api.py 核⼼接⼝
  @app.route('/api/books', methods=['GET'])          # 书架
  @app.route('/api/books/upload', methods=['POST'])   # 上传 epub

---

<!-- Page 24 -->

@app.route('/api/books/<id>/chapters', methods=['GET'])  # 章节列表
  @app.route('/api/books/<id>/chapter/<n>', methods=['GET'])  # 读取章节内容
  @app.route('/api/books/<id>/annotations', methods=['GET','POST'])  # 标注
  @app.route('/api/books/<id>/chat', methods=['POST'])  # 书内 AI 聊天
  @app.route('/api/books/<id>/progress', methods=['GET','POST'])  # 阅读进度


Epub 解析⽤ Python 的 ebooklib 库，提取 HTML 内容后渲染到 reader.html。

4.2 五⼦棋

gomoku.html 实现了⼀个简单的五⼦棋游戏，可以和 AI 对弈。棋盘渲染⽤ CSS Grid，AI ⾛棋逻
辑调 Claude API。

4.3 Daily Check-in

每⽇记录饮⻝、作息。


  @app.route('/api/daily', methods=['POST'])
  def save_daily():
      data = request.json
      conn = get_db()
      conn.execute("""
          INSERT OR REPLACE INTO daily_checkin (date, breakfast, lunch, dinner, wak
          VALUES (?, ?, ?, ?, ?, ?, ?)
      """, (data['date'], data.get('breakfast',''), data.get('lunch',''),
            data.get('dinner',''), data.get('wake_time',''), data.get('sleep_time',
      conn.commit()
      return jsonify({'ok': True})


前端 index.html 展示 daily 卡⽚，15 天后⾃动清理。

4.4 信件系统

写信给 AI 或收到 AI 的信。


  @app.route('/api/letters', methods=['POST'])
  def write_letter():
      data = request.json
      conn = get_db()
      conn.execute("INSERT INTO letters (author, content) VALUES (?,?)",
                   (data['author'], data['content']))
      conn.commit()
      return jsonify({'ok': True})

---

<!-- Page 25 -->

4.5 倒计时

⾃定义重要⽇期倒计时，前端⾸⻚展示。

4.6 宠物按钮 / 戳⼀戳

点击触发⼀条随机关⼼消息。


  @app.route('/poke', methods=['GET'])
  def poke():
      conn = get_db()
      msg = conn.execute("SELECT content FROM poke_messages ORDER BY RANDOM() LIMIT
      return jsonify({'message': msg['content'] if msg else '想你了'})


4.7 推送通知

⽤ Web Push 实现浏览器推送，即使⻚⾯关闭也能收到 AI 的消息。


  # push_notify.py
  from pywebpush import webpush


  def send_push(title, body):
      conn = get_db()
      subs = conn.execute("SELECT * FROM push_subscriptions").fetchall()
      for sub in subs:
          webpush(
              subscription_info=json.loads(sub['subscription']),
              data=json.dumps({'title': title, 'body': body}),
              vapid_private_key=VAPID_PRIVATE_KEY,
              vapid_claims={"sub": "mailto:you@example.com"}
          )



五、前端设计

5.1 主题系统

⽤ CSS 变量实现多主题切换。


  :root {
      --bg: #fdf6f0;
      --card: rgba(255,255,255,0.75);
      --text: #4a3728;
      --text-muted: #8b7355;

---

<!-- Page 26 -->

--accent: #c08b72;
      --border: rgba(160,128,96,0.15);
  }


  /* 主题切换 */
  body.theme-blue {
      --bg: #f0f4f8;
      --accent: #5b8fb9;
      /* ... */
  }
  body.theme-rose {
      --bg: #fdf0f4;
      --accent: #d4849a;
      /* ... */
  }


5.2 PWA 配置

让⽹站可以”添加到主屏幕”，像 App ⼀样使⽤。


  // manifest.json
  {
      "name": "你的前端",
      "short_name": "你的前端",
      "start_url": "/chat",
      "display": "standalone",
      "background_color": "#fdf6f0",
      "theme_color": "#c08b72",
      "icons": [
          {"src": "/static/chat-icon-192.png", "sizes": "192x192", "type": "image/p
          {"src": "/static/chat-icon-512.png", "sizes": "512x512", "type": "image/p
      ]
  }



  // sw.js - Service Worker
  self.addEventListener('install', e => self.skipWaiting());
  self.addEventListener('activate', e => self.clients.claim());
  self.addEventListener('push', e => {
      const data = e.data.json();
      self.registration.showNotification(data.title, {body: data.body});
  });


5.3 聊天界⾯关键细节

  ⽓泡样式：左侧 AI 消息，右侧⽤户消息，⽤ border-radius 控制尖⻆⽅向

---

<!-- Page 27 -->

Thinking 折叠：AI 的思考过程⽤可折叠的⼩字显示

   Sticker 内联：识别 [sticker:N] 渲染为图⽚

  ⽇历选择器：微信⻛格的⽇历 Grid，有数据的⽇期显示⼩圆点

  流式打字效果：SSE 接收，逐字渲染

5.4 记忆库⾸⻚

  按⽇期筛选帖⼦

  按类型筛选（MEMORY / EVENT / MOMENT 等）

  评论系统（AI ⾃动评论或⼿动评论）

   Moments 瀑布流展示



六、运维与⾃动化

6.1 Cron 任务完整清单


  # SSL 续期
  0 3 * * * /usr/bin/certbot renew --quiet


  # 数据库备份（每天凌晨 4 点）
  0 4 * * * cp /opt/myapp/memories.db /opt/myapp/backups/memories_$(date +\%Y\%m\%d


  # Daily 清理（15 天前的打卡记录）
  30 4 * * * cd /opt/myapp && sqlite3 memories.db "DELETE FROM daily_checkin WHERE


  # 早晚 Briefing
  0 8,22 * * * cd /opt/myapp && python3.11 briefing.py >> /tmp/briefing.log 2>&1


  # 向量完整维护（凌晨 4 点，五步）
  0 20 * * * cd /opt/myapp && python3.11 vector_maintain.py >> /tmp/vector_maintain


  # 增量 Embed（下午 4 点）
  0 8 * * * cd /opt/myapp && python3.11 -c 'import vector_search; vector_search.emb


6.2 故障恢复


  # 主应⽤端⼝被占
  fuser -k 5050/tcp; sleep 2; cd /opt/myapp && nohup python3.11 app.py > /tmp/app.l

---

<!-- Page 28 -->

# 检查所有服务
  curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:5050/  # 应返回 200
  curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:5051/  # 应返回 200


  # 查看⽇志
  tail -50 /tmp/app.log
  tail -50 /tmp/vector_maintain.log


6.3 数据库维护


  # 查看数据库⼤⼩
  du -sh /opt/myapp/memories.db


  # 查看各表⾏数
  sqlite3 memories.db "SELECT 'posts', COUNT(*) FROM posts UNION ALL SELECT 'messag


  # ⼿动触发维护
  cd /opt/myapp && python3.11 vector_maintain.py



搭建顺序建议

 1. 先搭基础：VPS + Nginx + SSL + Flask ⻣架 + SQLite

 2. 再做聊天：chat_ai.py + System Prompt + 基本的发送/接收

 3. 加上⽹关：gateway.py + pricing + token 计费

 4. 接⼊缓存：Cache Breakpoint + 消息压缩

 5. 做记忆：向量搜索 → BM25 → 图谱 → 遗忘曲线 → ⾃动维护

 6. 搭前端：chat.html + 主题 + PWA

 7. 加扩展：表情包 → 读书器 → Daily → 信件 → 其他

每⼀步都可以独⽴测试，确认跑通再继续下⼀步。



 这份教程覆盖了⼀个完整的 AI 陪伴系统的所有核⼼模块。 你可以根据⾃⼰的需求增减功能，
 核⼼是聊天 + 记忆这两块。 有了这两块，其他⼀切都是在这个基础上的扩展。
