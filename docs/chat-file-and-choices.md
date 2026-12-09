# 给自建 AI 聊天应用加上文件收发 + 选择器（类 Claude.ai Artifact 体验）

> 技术栈：Flask + SQLite + 原生 JS 单页，AI 侧走 Anthropic API，SSE 流式输出。
> 这篇讲的不只是改了哪些文件，更重要的是每一步**为什么这么设计**，因为这套思路以后加任何新消息类型（投票、日程卡片、位置分享）都能直接复用。

---

## 0. 需求怎么拆

三个需求，先翻译成架构语言：

| 需求 | 本质 | 方向 |
|---|---|---|
| AI 生成 html/md 文件，渲染好发给我 | AI 输出中要产生一种**新消息类型** | 标签驱动（对齐已有的语音标签） |
| 我发文件 AI 能读 | 用户消息要能**携带附件并注入上下文** | 上传接口 + 组装消息时读文件 |
| 选择器像 Claude.ai 那样点按钮回答 | 又一种新消息类型 + 前端交互回发 | 标签驱动 + 按钮回发 |

关键判断：**用标签，不用 tool call**。我的应用里 AI 发语音就是靠在正文里输出 `[voice]...[/voice]`，后端保存时解析。文件和选择器沿用同一机制，原因有三个：

1. 标签机制已经被语音功能验证过，AI 在正文里自主决定时机，不需要额外一轮 API 往返。
2. tool call 会打断流式输出，而标签是回复文本的一部分，保存阶段才解析。
3. 系统提示词里加一段用法说明就能教会模型，成本极低。

约定的格式：

```
[file name=报告.html]完整文件内容[/file]
[choices]选项A|选项B|选项C[/choices]
```

---

## 1. 数据层：三个新列

```sql
ALTER TABLE chat_messages ADD COLUMN file_url  TEXT DEFAULT '';
ALTER TABLE chat_messages ADD COLUMN file_name TEXT DEFAULT '';
ALTER TABLE chat_messages ADD COLUMN choices   TEXT DEFAULT '';  -- JSON数组
```

设计上延续了语音字段的老规矩：**消息类型不用单独的 type 字段区分，而是"哪个字段有值就是哪种气泡"**。`audio_url` 有值就是语音，`file_url` 有值就是文件卡片，`choices` 有值就是按钮组。前端渲染分支和后端都靠这个约定，省掉一次 schema 设计，也和存量数据天然兼容。

migration 用幂等写法，跑几次都安全：

```python
cols = [r[1] for r in db.execute('PRAGMA table_info(chat_messages)')]
if 'file_url' not in cols:
    db.execute("ALTER TABLE chat_messages ADD COLUMN file_url TEXT DEFAULT ''")
```

---

## 2. 后端：标签提取的时机是整个功能的命门

### 2.1 为什么必须在气泡切分之前提取

我的应用会把 AI 的一条长回复按 `|||` 和空行切成多条聊天气泡（模拟真人连发消息），保存流程是：

```
完整回复 → 解析thinking → 贴纸提取 → split_bubbles(按|||和空行切气泡) → 逐气泡入库
```

语音标签的解析发生在切完之后，对每个气泡单独看。**但文件不行**：一个 html 文件几乎必然含有空行，甚至可能含 `|||`，如果先切气泡，文件内容会被剁成十几条碎消息。选择器同理，选项分隔符 `|` 会撞上 `|||`。

所以这两个标签必须**预提取**，在切分之前把整块摘出来、原地替换成空串，再把摘出来的东西作为特殊占位追加到队尾：

```python
reply_clean, file_entries  = extract_file_blocks(reply_clean)
reply_clean, choice_groups = extract_choices_blocks(reply_clean)

parts = split_bubbles(reply_clean)
for fe in file_entries:
    parts.append('[file_entry]::' + json.dumps(fe, ensure_ascii=False))
for cg in choice_groups:
    parts.append('[choices_entry]::' + json.dumps(cg, ensure_ascii=False))
```

**一个教训级的规律：给正文加新标签时，先问自己"这个标签的内容会不会被切碎"。短内容可以气泡级解析，长内容或含特殊分隔符的必须预提取。**

### 2.2 提取函数本身

`extract_file_blocks` 在正则替换的回调里直接落盘：

```python
def _repl(m):
    raw_name = os.path.basename(m.group(1).strip())      # 去路径，防穿越
    safe = re.sub(r'[^\w\u4e00-\u9fff.\-]', '_', raw_name) # 只留安全字符
    fname = f"{int(time.time())}_{safe}"                  # 时间戳防重名
    with open(f'{FILES_DIR}/{fname}', 'w') as f:
        f.write(m.group(2).strip() + '\n')
    entries.append({'name': safe, 'url': '/static/files/' + fname})
    return ''   # 从正文里抹掉
```

文件名安全化两道锁：`basename` 干掉 `../../etc/passwd` 这种路径穿越，字符白名单干掉引号尖括号（后面前端要拼进 HTML 属性）。

### 2.3 有几条保存路径就要改几条

我的应用有**非流式**（重新生成等入口走这条）和**流式 SSE** 两条保存路径，代码几乎镜像但不共享。改任何保存逻辑时两边都要动，漏一边就会出现"重新生成时文件功能失效"这种只在特定入口复现的 bug。你的项目如果也有多条入口，先 grep 清楚。

入库时的 content 字段有讲究：

- 文件消息 content = `[file:名字]`，历史回放给 API 时模型能看懂自己发过什么
- 选择器消息 content = `[选项: A / B / C]`，**不能存空串**，因为 Claude API 拒绝空 content 的消息，而且模型回看历史时也该知道自己给过哪些选项

### 2.4 用户文件注入：抄图片的降级策略

组装 API messages 时，我的图片处理有一个成熟策略：最近 3 条消息保留 base64 原图，更早的降级为 `[图片:描述]` 文本，防止上下文被撑爆。文件照抄这个思路，窗口放宽到 6 条：

```python
if file_url and role == 'user':
    if idx >= total - 6:            # 最近6条：全文注入
        body = open(LOCAL_ROOT + file_url).read()
        if len(body) > 30000:
            body = body[:30000] + '\n...(文件过长已截断)'
        text += f'\n\n[用户发来文件: {fname}]\n```\n{body}\n```'
    else:                            # 更早：降级为标记
        text += f' [文件: {fname}]'
```

这样模型在当轮和随后几轮里能看到全文，聊远了之后只记得"用户发过一个叫 xxx 的文件"，token 不失控。

### 2.5 上传接口

`/api/chat/upload_file`，和图片上传分开（图片走压缩管线，文件不需要）。三道防御：扩展名白名单（只收 `.md .txt .html .py .js .json .csv` 等文本类）、2MB 上限、文件名安全化后加随机前缀存储。如果你的应用有全局鉴权中间件（我的是 `before_request` 里查 session），新路由会被自动覆盖，不用单独处理。

---

## 3. 系统提示词：教会模型用

在风格提示词文件里追加两段，完全照语音标签那段的写法：**格式 + 规矩 + 什么时候用**。最重要的一句是场景判断：

> 凡是"成品"性质的内容都发文件，不要贴在聊天气泡里刷屏

以及选择器的克制条款："自己判断时机，别滥用，纯聊天不需要"。给模型的能力说明里，**负面边界和正面示例一样重要**，不然它会拿着锤子看什么都是钉子。

---

## 4. 前端：三个关键点

### 4.1 渲染分支

消息渲染函数是历史加载和新消息共用的，在原有 `语音 → 贴纸 → 普通文本` 的判断链里插入：

```
file_url 有值   → 文件卡片（图标+文件名+"点击预览"），点击开预览层
choices 有值    → 隐藏文字气泡，渲染按钮组
```

一个容易漏的细节：**文字和文件同时存在**（用户打了一句话又附了文件）。文件分支会占用整个气泡，所以要先判断 content 非空且不是 `[file:` 开头时，额外插一个文字气泡在卡片上方。

### 4.2 流式期间怎么办

SSE 是逐字推的，`[file name=x.html]<html>...` 会以原始文字实时滚出来。我没有做流式期间的实时解析（复杂度暴涨且容易解析到半截标签），而是**利用现成的 fallback 机制**：

我的流式结束时有一步"流式临时 DOM"和"入库消息"的类型对齐，对不上就整组推倒、用正式数据重渲染。只要在类型计算里加上新类型：

```js
var mkind = m.sticker_id ? 'sticker'
          : (m.audio_url ? 'voice'
          : (m.file_url ? 'file'
          : ((m.choices && m.choices.length) ? 'choices' : 'text')));
```

流式临时 DOM 的类型永远不会是 file/choices，对齐必然失败，自动走"清掉临时 DOM + 用入库消息重新渲染"。效果就是：流式时看到标签文字滚动，结束瞬间变成文件卡片。**零新增代码路径，复用已有的兜底。**

如果你的项目没有这种对齐机制，最省事的等价做法：done 事件里发现消息带 file/choices 字段，就把这轮的临时 DOM 删掉重画。

### 4.3 选择器的可点击性

按钮不能永远可点（翻历史时点到三天前的选项就乱了）。第一版我用了"是不是最后一条 AI 消息"，但有个坑：模型完全可能"问题 ||| [choices] ||| 再补一句"，选项组不是最后一条就被误禁用。改成更准的语义判断：

```js
// 这组选项之后没有任何用户消息 = 还没回答过 = 可点
var clickable = side==='ai' &&
    !allMessages.some(mm => mm.id > msg.id && mm.author==='user');
```

点击后：整组禁用、选中项高亮、把选项文本 POST 到普通的发消息接口、触发 AI 回复。对后端来说这就是一条普通文字消息，零特殊处理。

---

## 5. 顺手做一个文档库页面

文件多了之后需要一个统一入口浏览和管理。

### 5.1 列表页

数据源是个重要决策：**查消息表而不是扫目录**。

```sql
SELECT id, author, file_name, file_url, created_at, session_id
FROM chat_messages
WHERE file_url != '' ORDER BY id DESC LIMIT 200
```

好处：天然有作者、时间、会话归属（以后做"跳回原对话"的地基都埋好了），且删除只需要操作 DB 记录 + 一个物理文件，不存在孤儿索引。

### 5.2 多选删除

交互是常见的管理模式：右上角"管理"进入选择模式（一个 CSS 类控制勾选圈显隐），卡片点击在"预览"和"勾选"之间由模式切换，底部删除条带计数，confirm 后批量提交。

后端删除的语义是**删物理文件 + 清空消息的 file 字段**，消息本体保留（聊天记录不动，只是那条不再是文件卡片）。删物理文件必须防路径穿越，两道校验：

```python
if url.startswith('/static/files/') or url.startswith('/static/uploads/files/'):
    p = os.path.realpath(LOCAL_ROOT + url)           # 解析掉一切 ../
    if p.startswith(FILES_DIR) or p.startswith(UPLOAD_FILES_DIR):
        os.remove(p)
```

`realpath` 之后再校验前缀，即使 DB 里被塞了恶意 url 也删不出这两个目录。批量上限 50，无效 id 静默跳过。

### 5.3 预览层

html 用 `<iframe sandbox="allow-scripts" src=url>`：脚本能跑（动画、交互都活），但 sandbox 不给 `allow-same-origin`，iframe 里的代码被视为 opaque origin，**碰不到 cookie 和 localStorage**，即使 AI 生成的 html 里有奇怪的代码也读不了登录态。md 走一个 60 行的极简渲染器（标题/粗斜体/代码块/列表/引用/链接），塞进 `srcdoc` 配一套阅读样式。其他扩展名直接 `<pre>` 原文。

---

## 6. 工程习惯（这部分比功能本身值钱）

这次全程遵守的流程，任何线上小项目的改动都适用：

1. **改前备份**：`cp x x.bak.功能名_$(date +%Y%m%d_%H%M%S)`，出事一条 cp 回滚。
2. **锚定 patch**：所有修改用 Python 脚本做字符串替换，替换前 `assert src.count(anchor) == 1`。锚不唯一或不存在直接炸掉，绝不静默改错地方。这次就真的炸过一次：锚点里的中文被写成了 `\u` 转义和文件原文对不上，assert 当场拦下，损失为零。
3. **Python 必过 `python -m py_compile`**，语法错才能在被 systemd 拉起之前发现，不然坏文件会让服务陷入崩溃重启循环。
4. **JS 用 esprima 校验**：`pip install esprima` 后把每个 `<script>` 块 parse 一遍，语法错在部署前抓住。大文件手工 patch 尤其需要这道保险。
5. **测试用 Flask test_client 绕过 HTTP 鉴权**：`session_transaction()` 里直接 set 登录态，不用碰真实密码就能测带鉴权的路由。造数据放一个专用的测试 session_id，测完 DELETE 清干净。
6. **重启只走 systemd**（`systemctl restart xxx`），然后 `is-active` 确认，不要 nohup 裸跑。
7. **反向代理检查**：如果 nginx 是白名单式路由，新增 API 前缀要确认被已有 `location` 覆盖，新静态目录同理。
8. **每个功能独立 commit**，回滚粒度刚好。

---

## 7. 以后加新消息类型的清单

下次想加"投票卡片"或者别的，照这张单子走一遍：

- [ ] 短内容还是长内容？决定气泡级解析还是预提取
- [ ] 消息表加列（幂等 migration）
- [ ] 提取函数 + **每一条**保存路径 + 接口返回字段
- [ ] 历史消息 GET 接口返回新字段
- [ ] content 字段给一个人类可读的文本表示（历史回放用，不能为空）
- [ ] 渲染函数加分支 + 流式类型对齐加类型（fallback 自动生效）
- [ ] 系统提示词写用法：格式 + 时机 + 克制条款
- [ ] 备份 → 锚定 patch → py_compile/esprima → test_client → restart → commit