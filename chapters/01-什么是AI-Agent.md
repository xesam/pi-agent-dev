## 第 1 章：什么是 AI Agent？

我们从熟悉的一问一答开始：拼一个 `messages` 数组，调用一次 `create()`，拿到一段文字，交互就结束了。

```
messages = [{ role: "user", content: "…" }]
       → create(messages)
       → 一段文字回复，调用结束
```

**Agent 和一次性调用的差别，是多了一个循环。** function calling / tool use 常被用来让模型返回结构化 JSON；放进 Agent Loop 后，它就成了**循环的驱动器**：模型先提出调用 `read` 工具，运行时执行工具、把结果作为新 message 放回 `messages`，**再调一次 API**。模型看到结果后决定下一步：继续调用工具，或给出最终答复。循环就这样一轮轮推进，直到任务结束。

如果想更容易理解 Agent，可以参考：[《从零理解 AI Agent》](https://github.com/xesam/from-chat-to-agent) 这个更基础的教程。


```mermaid
flowchart TD
    Start["用户给出任务"] --> Model["模型根据当前 messages 决定下一步"]
    Model --> NeedTool{"需要调用工具？"}
    NeedTool -->|否| Final["输出最终回复，结束"]
    NeedTool -->|是| Runtime["Pi 执行工具"]
    Runtime --> Result["工具结果加入 messages"]
    Result --> Model
```

这个"决定 → 执行 → 把结果喂回去 → 再决定"的循环，就是 **Agent Loop（智能体循环）**。换句话说，**Agent 不是一种新模型，而是围绕模型写的一段循环代码**。所有 Agent 框架（Pi、Claude Code、Cursor、LangGraph……）的核心其实都是这一件事，区别只在于三个旋钮：

- **配了哪些工具**（读文件？写文件？跑命令？调 API？甚至"再起一个子 Agent"）
- **循环什么时候停**（模型自己判断完成？还是每个工具都要人确认？）
- **怎么管理上下文**——每一轮工具调用结果都会作为新 message 加入 `messages`，因此 **context 会持续增长**，直到压缩或裁剪。运行时间一长，就可能接近模型的 context window；这也是 Agent 设计需要考虑的一部分。Pi 的 `/compact` 命令可以压缩上下文，第 4 章会一起体验。

Pi 是一个把 Agent Loop 做成产品的开源工具，设计上保持克制：**核心极小，许多能力通过扩展添加**。因此本教程会从基础概念逐步走到扩展实践；在 Pi 里，扩展也是日常使用的一部分，并非只有进阶用户才会接触。

### 1.1 一个比喻

可以把直接调用 LLM API 想成**发一条消息、等一条回复**；Agent 则像一位能使用工具的协作者：接到“帮我修这个 bug”后，它可以翻文件、查资料、写代码、跑测试，经过几轮交互再汇报结果。过程中我们也可以补充要求、调整方向。两者的根本区别在于：**Agent 会在循环中根据工具结果继续推进任务**。

### 1.2 常见误解

| 误解 | 事实 |
|------|------|
| ❌ "Agent 是一种特殊的 AI 模型" | ✅ Agent 是围绕**现有模型**写的一段循环代码。换模型不换循环，Agent 还是那个 Agent。 |
| ❌ "Agent 一定比直接调 API 慢/贵" | ✅ Agent 每一轮的 API 调用跟直接调一样快、一样贵。只是它可能调**多轮**，所以总开销取决于循环跑了多少圈。 |
| ❌ "function calling = Agent" | ✅ function calling 是 Agent Loop 里的一个**零件**——模型说"我要调这个函数"，你执行了把结果塞回去。没有循环的 function calling 不是 Agent，只是结构化输出。 |
| ❌ "Agent 能自己思考" | ✅ Agent 没有自主意识。它的"决定下一步"就是模型根据当前 messages 做的一次推理——跟你直接问模型没有本质区别，只是放在了循环里。 |

### 1.3 动手验证（5 分钟）

概念先放在一边，我们一起观察一次 Agent Loop 实际运行：

```bash
# 如果你还没安装 pi，先看第 3 章。装好后：
cd 任意一个 git 项目
pi --tools read,grep,find,ls "这个仓库有哪些文件？package.json 里有什么？"
```

交互界面会展示工具调用。模型可能用 `ls` 列出文件、再用 `read` 读取 `package.json`；具体调用和顺序由模型决定。每次工具结果都会返回给模型，供它决定下一步——这就是 Agent Loop。

> 如果你还不想安装，可以跳到第 3 章装好后再回来做这个练习。

---

← [上一章：目录](../README.md) ｜ [下一章：第 2 章 认识 Pi Agent](02-认识Pi-Agent.md) →
