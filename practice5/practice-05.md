# 实践课5：Pi Agent 工具调用与会话恢复

## 0. 基本信息

| 项目 | 内容 |
|---|---|
| 姓名 / 拼音 | 喻权 / yuquan |
| 个人作业仓库 | https://github.com/yuquan66611/pi-agent |
| 小组代码仓库 | https://github.com/SAD-OpenStudy/pi-hunnu-2026 |
| 本组随机标识 | `YUQUAN-P4-2F7C`（沿用实践04生成的标识） |
| 代码基线 | `SAD-OpenStudy/pi-hunnu-2026`，main 分支，HEAD `c3cc91632` |
| 运行环境 | Windows 11 25H2，Node v22.23.2，本地构建产物 `packages/coding-agent/dist/cli.js` |
| 使用模型 | `deepseek/deepseek-v4-pro` |
| 采集时间 | 2026-11-29 21:15（本地时间） |

### 关于采集方式的一点说明（不隐瞒偏差）

实践 04 我已经在交互模式（TUI）里跑过“直接问答”和“读文件”两次会话，并用 `[P4]` 日志确认过“一次工具调用 = 2 次模型请求 + 1 次工具执行”，那部分交互证据见 [practice4/practice-04.md](../practice4/practice-04.md)。按实践 05 的说明，这一层证据可以直接复用。

本报告 A、B 阶段针对 `handoff.txt` 的复现，为了让事件记录可核对、可重复，改用同一份本地构建的非交互入口采集：

```
node .\packages\coding-agent\dist\cli.js --offline -ne --no-mcp -ns -np -a -t read -p "<问题>"
```

`-p` 只跳过 TUI 渲染层，从 `AgentSession.prompt()` 往后的调用链与交互模式完全相同。所以**图1 的入口（`interactive-mode.ts` 的 `defaultEditor.onSubmit`）按源码标注**，实测部分从 `session.prompt()` 起与图中一致。这是本报告唯一的采集方式偏差，其余事件数、请求数、工具调用数都是真实记录。

---

## 1. A 阶段：单轮交互与一次工具调用

### 1.1 交接单

在工作目录 `C:\dev\pi-hunnu-2026` 下创建 `handoff.txt`，写两行：

```
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile YUQUAN-P4-2F7C
```

提问（只发这一句，不含命令内容）：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

### 1.2 实际输出（原文）

```
handoff.txt 原文：

待办：补充 README 的启动说明
启动命令：npm run demo -- --profile YUQUAN-P4-2F7C
```

### 1.3 事件记录（来自会话文件，不是事后回忆）

会话文件：`~/.pi/agent/sessions/--C--dev-pi-hunnu-2026--/2026-11-29T13-15-05-236Z_01a22771-....jsonl`

| 序号 | 事件 | 内容 |
|---|---|---|
| 1 | `message` / user | 上面那句提问 |
| 2 | `message` / assistant | `toolCall` → `read {"path":"C:/dev/pi-hunnu-2026/handoff.txt","offset":1,"limit":null}` |
| 3 | `message` / toolResult | 交接单两行原文 |
| 4 | `message` / assistant | 最终回答 |

模型请求次数：**2 次**（首轮推理产出 toolCall；工具结果回到上下文后再请求一次产出回答）。工具执行：**1 次**（`read`）。这一层计数来自本项目自带的 `agent-loop.ts` 埋点 `[P4] Agent 即将请求模型` / `[P4] 工具结果已加入上下文`，stderr 实际是：

```
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

### 1.4 图1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant I as 交互与会话层
    participant A as Agent 执行层
    participant M as 模型请求层
    participant R as read 工具

    U->>I: 在编辑器输入并回车<br/>defaultEditor.onSubmit(text)<br/>interactive-mode.ts:3325
    Note over I: onSubmit 把文本交给 onInputCallback<br/>或 pendingUserInputs（:3516-3519）
    I->>I: 主循环 while(true)<br/>getUserInput() 取到这句输入<br/>interactive-mode.ts:1293-1294
    I->>I: AgentSession.prompt(userInput)<br/>agent-session.ts:2175
    I->>I: _preparePrompt() 模板展开与鉴权<br/>agent-session.ts:2204
    I->>I: _startRun(trigger)<br/>agent-session.ts:2208
    I->>A: agent.prompt(messages)<br/>agent-session.ts:1982
    A->>A: normalizePromptInput → runPromptMessages<br/>agent.ts:382-389
    A->>A: runAgentLoop(messages, contextSnapshot, ...)<br/>agent.ts:446
    A->>M: streamAssistantResponse(context, config, ...)<br/>agent-loop.ts:391
    M->>M: convertToLlm(messages)<br/>agent-loop.ts:405
    Note over M: 适配器 + 远端模型
    M->>M: streamFn → modelRuntime.streamSimple<br/>sdk.ts:412-422（HTTP 请求 api.deepseek.com）
    M-->>M: SSE 流事件 text_delta / toolcall_delta
    M-->>A: emit message_update<br/>agent-loop.ts:447
    A-->>I: 订阅回调 → case "message_update"<br/>interactive-mode.ts:3649（流式渲染，非最终态）
    A->>R: executeToolCalls → read.execute(toolCallId, {path})<br/>agent-loop.ts:520 / read.ts:245
    R->>R: resolveReadPathAsync → access → 非图片 → 走文本分支<br/>read.ts:267-308
    R->>R: selectLinesFromStream(createReadStream(...))<br/>read.ts:301-307（流式读取）
    R-->>A: toolResult {content:[{type:"text"}]}
    A->>A: emit tool_execution_end，工具结果进入上下文<br/>agent-loop.ts:497 起
    A->>M: 第二次 streamFunction 请求<br/>agent-loop.ts:414（循环下一轮）
    M-->>A: done → assistant 最终消息
    A-->>I: emit message_end<br/>interactive-mode.ts:3685
    I->>U: streamingComponent.updateContent(msg, false)<br/>interactive-mode.ts:3698 → 用户看到回答
```

同一层内的跨文件调用，用注释标在自调用箭头上：`_preparePrompt → _startRun` 是 `agent-session.ts` 内部跨方法；`runPromptMessages → runAgentLoop` 是 `agent.ts` → `agent-loop.ts` 的跨文件调用；`streamAssistantResponse → streamFn` 是 `agent-loop.ts` → `sdk.ts` → `modelRuntime` 的三段跨越。

### 1.5 代码定位表

| 环节 | 文件:行 | 关键语句 |
|---|---|---|
| 输入入口 | `modes/interactive/interactive-mode.ts:3325` | `this.defaultEditor.onSubmit = async (text) => {` |
| 输入转交 | `modes/interactive/interactive-mode.ts:3516-3519` | `if (this.onInputCallback) ... else this.pendingUserInputs.push(text)` |
| 主循环取输入 | `modes/interactive/interactive-mode.ts:1293-1296` | `const userInput = await this.getUserInput(); await this.session.prompt(userInput);` |
| 会话层入口 | `core/agent-session.ts:2175` | `async prompt(text, options?)` |
| 启动循环 | `core/agent-session.ts:1956-1982` | `_startRun(trigger)` → `await this.agent.prompt(messages)` |
| Agent 执行 | `packages/agent/src/agent.ts:382-389` | `prompt()` → `runPromptMessages()` |
| 低层循环 | `packages/agent/src/agent-loop.ts:251` | `streamAssistantResponse(...)` |
| 模型请求 | `packages/agent/src/agent-loop.ts:405-419` | `convertToLlm(messages)` → `streamFunction(model, llmContext, {...})` |
| 适配器与远端 | `core/sdk.ts:412-422` | `streamFn` → `modelRuntime.streamSimple(model, context, requestOptions)` |
| 流式显示 | `modes/interactive/interactive-mode.ts:3649-3681` | `case "message_update": ... updateContent(this.streamingMessage, true)` |
| 最终显示 | `modes/interactive/interactive-mode.ts:3685-3698` | `case "message_end": ... updateContent(..., false)` |
| 工具调度 | `packages/agent/src/agent-loop.ts:520-534` | `executeToolCalls`（并行/串行分支） |
| read 工具实现 | `core/tools/read.ts:236-355` | `createReadToolDefinition(...).execute(...)` |
| 读取方式 | `core/tools/read.ts:301-308` | `ops.createReadStream && isStreamableRange(...) ? selectLinesFromStream(...) : selectLinesFromBuffer(...)` |

**关于“流式读取还是缓冲区读取”的核对结论**：`read` 工具默认走**流式读取**。`defaultReadOperations` 的 `createReadStream = readLocalFileChunks`（`read.ts:70`、`:81`），内部用 `fsOpen` 拿到 `FileHandle` 后 `handle.createReadStream({ end, autoClose: false })`，再由 `selectLinesFromStream`（`:142`）边读边只保留 `truncateHead` 允许展示的行（`:213-217`）。只有两种情况退回 `selectLinesFromBuffer`（整文件进内存）：一是调用方自定义的 `operations` 没有提供 `createReadStream`，二是 `offset/limit` 不是可流式处理的整数范围（`isStreamableRange`，`:122-127`）。本次调用 `offset:1, limit:null` 属于可流式范围，所以实际是流式读取。

---

## 2. B 阶段：恢复上次会话，继续写 README

### 2.1 恢复原会话

退出 Pi 后，在同一目录用 `-c`（`--continue`）重新启动，然后输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

实际输出（原文）：

```
## 启动说明

```bash
npm run demo -- --profile YUQUAN-P4-2F7C
```

说明：本命令来自交接单（handoff.txt），用于启动 demo，并通过 `--profile` 指定配置 `YUQUAN-P4-2F7C`。完整的待办事项是"补充 README 的启动说明"，本次会话仅有该命令及其用途，无更多上下文（如 demo 的作用、前置安装步骤、配置文件位置等），因此上述即为可起草的全部内容。
```

事件记录：会话文件被**追加**在同一份 `2026-11-29T13-15-05-236Z_*.jsonl` 里，历史消息 5 条（system、A 的提问、A 的 toolCall、A 的 toolResult、A 的回答）+ 本次提问 + 本次回答 = 7 条 `message`。模型请求 **1 次**，工具调用 **0 次**。回答里出现了完整命令，且没有重新读文件 —— 有证据支持它用的是恢复出来的历史。

### 2.2 新建会话

新建一个历史为空的会话（等价于交互模式里 `/new`），同目录、同模型，输入完全相同的话。实际输出（原文）：

```
我无法起草这条启动说明。

这次会话里没有任何来自"上次待办"或"交接单"的内容，也没有完整的启动命令。会话中唯一可用的信息是项目规则文件（AGENTS.md）里关于通用命令的部分，例如 `npm run check`、`npm run build`、`./test.sh`，但这些不是针对本项目的启动命令，也不等于交接单里写的完整命令。

请把交接单里的启动命令贴给我，我就能据此写出 README 的启动说明。
```

事件记录：新建了独立会话文件 `2026-11-29T13-15-25-382Z_*.jsonl`，只有 3 条消息（system、提问、回答），模型请求 **1 次**，工具调用 **0 次**。

### 2.3 两次对照

| 项目 | 恢复旧会话（`-c`） | 新建会话 |
|---|---|---|
| 会话文件 | 复用 A 阶段的 `...13-15-05...jsonl` | 新建 `...13-15-25...jsonl` |
| 上下文消息数 | 7（含 A 阶段的 5 条） | 3（只有本次提问） |
| 模型请求次数 | 1 | 1 |
| 工具调用次数 | 0 | 0 |
| 是否含完整启动命令 | 是，`npm run demo -- --profile YUQUAN-P4-2F7C` | 否，明确说明缺少命令 |
| 是否重新读文件 | 否 | 否 |

结论：两条分支唯一的差别就是**请求模型时携带的历史消息集合**，不是模型能力差异，也不是工具差异。

### 2.4 图2：恢复旧会话与新建会话的对照图

```mermaid
flowchart TD
    S["A 阶段已结束：Pi 已读到并回答启动命令<br/>（handoff.txt 内容已进入会话历史）"]

    S --> L1["退出 Pi"]
    S --> R1["在会话内输入 /new"]

    subgraph LEFT["左：恢复旧会话（-c / --continue）"]
        L1 --> L2["重新启动：cli.js -c<br/>main.ts:479-481 → SessionManager.continueRecent(cwd, sessionDir)"]
        L2 --> L3["findMostRecentSession(dir)<br/>session-manager.ts:1811-1818<br/>→ SessionManager.open(mostRecent, ...) :1784"]
        L3 --> L4["读会话文件<br/>~/.pi/agent/sessions/&lt;encoded-cwd&gt;/*.jsonl"]
        L4 --> L5["恢复历史消息<br/>sessionManager.buildSessionContext()<br/>sdk.ts:210"]
        L5 --> L6["new Agent({ initialState: { messages: existingSession.messages } })<br/>sdk.ts:403-410"]
        L6 --> L7["用户输入：请起草 README 的启动说明"]
        L7 --> L8["AgentSession.prompt → Agent.prompt(messages)<br/>本次提问追加在历史之后"]
        L8 --> L9["streamAssistantResponse：convertToLlm(全部历史 + 本次提问)<br/>agent-loop.ts:405-414"]
        L9 --> L10["模型看到 A 阶段的 read 结果<br/>→ 回答含完整命令，0 次工具调用"]
    end

    subgraph RIGHT["右：新建会话（/new）"]
        R1 --> R2["handleClearCommand → runtimeHost.newSession()<br/>interactive-mode.ts:3429-3432, 2108-2111"]
        R2 --> R3["新建会话文件，聊天历史为空<br/>SessionManager.create(cwd, ...)（main.ts:495 同路径）"]
        R3 --> R4["用户输入：完全相同的提问"]
        R4 --> R5["AgentSession.prompt → Agent.prompt(messages)<br/>上下文只有 system + 本次提问"]
        R5 --> R6["convertToLlm(system + 本次提问)"]
        R6 --> R7["模型看不到 A 阶段的 read 结果<br/>→ 回答说明缺少命令"]
    end

    L10 --> C["对照结论：差别只在请求模型时携带的历史消息集合"]
    R7 --> C
```

### 2.5 恢复机制的源码依据

- `main.ts:479-481`：`if (parsed.continue) return SessionManager.continueRecent(cwd, sessionDir);` —— `-c` 只做一件事：找到当前目录最近一份会话文件并打开，不新建。
- `session-manager.ts:1811-1818`：`continueRecent` 用 `findMostRecentSession(dir)` 定位文件，有则 `new SessionManager(cwd, dir, mostRecent, true)`，无则退回空会话。
- `sdk.ts:210`：`const existingSession = sessionManager.buildSessionContext();` 把文件里的条目还原成 `messages`。
- `sdk.ts:403-410`：`new Agent({ initialState: { ..., messages: existingSession.messages } })` —— 历史成为 Agent 的初始消息数组，这也是“接着问”能生效的关键。
- `agent-loop.ts:405`：每次请求前 `convertToLlm(messages)` 把当前 transcript 全部转成 LLM 消息，所以恢复出来的历史会随本次提问一起发给模型。
- 对照 `/new`：`interactive-mode.ts:3429-3432` 命中 `/new` 后调用 `handleClearCommand()`，经 `runtimeHost.newSession()`（同文件 `:2108-2111`）换成一个新会话，`messages` 重新从 system 开始，A 阶段的 read 结果不在其中。

---

## 3. 问题与解决

| 问题 | 现象 | 解决 |
|---|---|---|
| 非交互入口启动后长时间无输出 | 直接 `node dist/cli.js -p "..."` 挂住，超过 10 分钟没有任何输出，也不生成会话文件 | 启动阶段的网络检查与扩展加载在无终端环境下阻塞。加 `--offline -ne --no-mcp -ns -np` 跳过这些启动动作后正常 |
| 进程等待 stdin | 用 `Start-Process` 继承控制台时进程不退出 | 显式给空 stdin：`-RedirectStandardInput <空文件>`，进程正常结束并退出码 0 |
| 中文参数被拆成多句 | 第一次运行，会话里出现 4 条用户消息（“请用”“read”“工具读取当前目录的”“handoff.txt，原样告诉我待办和启动命令。”） | `Start-Process -ArgumentList` 传数组时会丢引号，被 CLI 当成多条消息。改为把整个参数拼成一个字符串并保留内层双引号，一次只产生 1 条用户消息 |
| 课程仓库没有现成的 `handoff.txt` | `read` 报 `EISDIR`（先误读成目录）或找不到文件 | 按实践要求自己在工作目录创建，再重跑；会话里如实保留了这次失败尝试，没有删改 |

`read` 误把目录当文件读的那次返回 `EISDIR: illegal operation on a directory, read`，这是 `ops.access` 通过后 `fsOpen` 在目录上失败的正常报错，不是工具缺陷。

---

## 4. 原理理解

一次用户输入不等于一次模型调用。A 阶段一句话产生了 **2 次模型请求 + 1 次工具执行**：第一次请求模型只输出一个 `toolCall`（它并不知道文件内容），工具结果作为 `toolResult` 消息进入 transcript 后，第二次请求才产出回答。所谓“Agent 循环”，本质就是 `agent-loop.ts` 里 `streamAssistantResponse → 执行工具 → 把结果加回 context → 再请求` 这个循环，直到模型不再产出工具调用。

会话恢复也不涉及任何“记忆”机制：`-c` 只是把磁盘上的 jsonl 读回来，当作 `Agent` 的初始 `messages`。模型每次请求都是无状态的，它之所以“记得”，是因为请求体里真的带上了历史。`/new` 之后同一个问题答不出来，恰好反向证明了这一点。

---

## 5. 提交清单

- [x] 本报告 `practice5/practice-05.md`
- [x] `handoff.txt` 两行交接单（内容见 1.1）
- [x] A 阶段会话文件与 B 阶段两份会话文件（保留在本机，事件数引用自其中）
- [x] 课程作业仓库 Issue：<https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/473>（标题 `实践课5：Pi Agent工具调用与会话恢复 yuquan`，正文附本报告链接与小组仓库链接）
