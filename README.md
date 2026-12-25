# MineAgent-Templates

> **MineAgent 的社区模板仓库：把一张能跑通的 Agent 编排画布，变成所有人都可以直接加载的起点。**

[MineAgent 主项目](https://github.com/YT-Proteus-bot/MineAgent) · [模板目录](#模板目录) · [在 MineAgent 中加载](#在-mineagent-中加载模板) · [提交模板](#提交模板) · [文件规范](#文件规范)

这里保存 [MineAgent](https://github.com/YT-Proteus-bot/MineAgent) 的公共模板。MineAgent 是一个本地运行的 Agent 编排画布：在浏览器里拖节点、连线、编辑节点代码，再把画布生成可运行的 Agent 项目。本仓库不实现运行时，它只负责**集中存放、版本管理和分发模板**。

每个 `templates/<slug>/` 目录都是一个可以独立加载的模板，通常包含：

- **`meta.json`**：名称、作者、框架、节点数、版本等元数据；
- **`canvas.json`**：可被 MineAgent 直接加载的完整画布，保存节点、连线、参数和节点代码；
- **`project/`**：随画布生成的代码快照，便于在 GitHub 上直接阅读、搜索和比较。

当前 `main` 分支共收录 **35 个模板**，覆盖 **9 种 `framework` 标识**、**43 种节点类型**、**263 个节点**和 **261 条连线**。

---

## 仓库结构

```text
MineAgent-Templates/
├── README.md                         # 本文件：仓库总览、目录与贡献指南
└── templates/
    ├── 生产模板_·_带审批的_RAG_客服/
    │   ├── meta.json                 # 模板元数据
    │   ├── canvas.json               # 可直接加载的画布
    │   └── project/                  # 生成代码快照
    │       ├── agent.py
    │       ├── agent.json
    │       ├── canvas.snapshot.json
    │       ├── config.json
    │       ├── requirements.txt
    │       ├── run.ps1
    │       ├── run.sh
    │       ├── README.md
    │       ├── .env.example
    │       └── skills/
    │           └── .gitkeep
    ├── AutoGen还原/
    ├── react/
    ├── 开源_·_LangGraph_状态图/
    └── ……                            # 其余模板目录
```

模板目录名（`<slug>`）就是模板在仓库里的唯一标识。新增模板时，应保证 **目录名、`meta.json` 的 `slug`、加载请求使用的 slug 三者一致**。应用会根据显示名称自动生成 slug；如果名称冲突，会自动追加 `_2`、`_3` 等后缀。

### 三类文件分别做什么

| 文件 | 内容 | 加载模板时是否读取 | 用途 |
| --- | --- | --- | --- |
| `meta.json` | 模板的元数据 | **是** | 列表展示、排序、版本对比、加载后记录来源 |
| `canvas.json` | 完整画布图数据 | **是** | 安装为 MineAgent 的新画布；这是模板内容的权威来源 |
| `project/` | 发布时的代码和工程文件快照 | **否** | 在仓库中阅读生成结果、搜索实现、做 diff；不参与在线安装 |

> [!IMPORTANT]
> **本仓库里的 `project/` 不是开箱即用的完整运行包。**
>
> MineAgent 上传模板时只保留白名单内的工程文件，`runner.py`、`runtime_sdk.py`、`sandbox.py`、`providers/` 等运行时文件不会进入本仓库。因此，请不要把单个 `templates/<slug>/project/` 当成完整导出包直接部署：其中的 `run.ps1`、`run.sh` 或 `README.md` 可能仍按“完整项目”的口径编写，直接执行会因缺少运行时文件而失败。
>
> 需要实际运行时，请在 MineAgent 中加载模板，让应用在本地重新生成完整项目，再从本地项目运行或打包；`project/` 在本仓库中仅作为可检索的参考快照。

---

## 模板如何工作

```text
  MineAgent 画布（节点、连线、参数、代码）
                  │
                  │ ① 点「上传模板」：脱敏、按白名单收集文件
                  ▼
  meta.json + canvas.json + project/（代码快照）
                  │
                  │ ② 公共模板库：自动建分支并创建 Pull Request
                  ▼
  维护者审核合并 → 本仓库 main 的 templates/<slug>/
                  │
                  │ ③ 使用者点「加载」：只读取 meta.json + canvas.json
                  ▼
  MineAgent 新建画布 → 用当前版本重新生成项目文件 → 在本地运行
```

这里有两点容易混淆，先说清楚：

1. **加载模板不会下载 `project/` 里的代码。** 应用只取 `meta.json` 和 `canvas.json`，然后根据画布重新生成当前版本的项目文件。
2. **`project/agent.py` 是发布时的历史快照。** MineAgent 的代码生成器持续更新，所以“从模板加载后新生成的代码”和仓库中的 `project/agent.py` 可能有细节差异。要研究某个模板当前的生成结果，应以加载后本地生成的目录为准。

---

## 在 MineAgent 中加载模板

### 1. 把本仓库添加为公共模板库

打开 MineAgent →「用户中心」→「GitHub 账户」→ 展开「仓库设置」→ 新增一个**公共**模板库，按下表填写：

| 设置项 | 填写值 |
| --- | --- |
| 类型 | 公共 |
| 仓库 | `YT-Proteus-bot/MineAgent-Templates` |
| 分支 | `main` |
| 目录 | `templates` |
| 名称 | 任意，例如 `MineAgent 社区模板` |

仓库设置保存在本机；同一台 MineAgent 也可以同时添加多个公共库或私人库。

### 2. 浏览并加载

1. 打开「用户中心」→「公共模板」（窗口标题为「模板库」）。
2. 在下拉框里选择刚才添加的 `YT-Proteus-bot/MineAgent-Templates`。
3. 列表会显示每个模板的名称、`framework`、`mode`、作者和节点数；选一个感兴趣的模板，点「加载」。
4. 应用会**新建**一张名为 `<模板 name>（社区）` 的画布，不会覆盖现有画布。
5. 在新画布里配置模型和 API Key，即可运行；也可以继续改节点、改代码后再上传。

列表刷新有短暂缓存；如果刚合并了新模板，点「刷新」即可重新拉取。

### 3. 加载后会发生什么

- 画布里的节点、边、参数、节点代码和内联的 `preview_code` 会一起进入新画布；
- 画布背景会被重置为默认背景，上传时被剥离的本机背景图不会恢复；
- GitHub 登录凭据、模型 API Key、OAuth token 和本地数据**不会**进入模板，也不会被模板带回来；
- 新画布会记录来源模板的 `slug` 和版本号，方便以后比较更新和提交修改（早期缺少 `slug` 或 `rev` 的模板除外）。

---

## 模板目录

下面是当前 `main` 分支的完整目录。`framework` 是加载时选择的框架标识，`mode` 是画布推理模式；`节点 / 连线` 为 `canvas.json` 中的实际数量。分组只是阅读索引，模板的唯一标识仍是各自的目录名。

### 框架标识说明

| `framework` | 含义 | 模板数 |
| --- | --- | ---: |
| `langchain` | LangChain / LangGraph | 16 |
| `autogen` | AutoGen | 3 |
| `crewai` | CrewAI | 4 |
| `metagpt` | MetaGPT | 2 |
| `smolagents` | SmolAgents | 1 |
| `openai_agents` | OpenAI Agents SDK | 1 |
| `dify` | Dify Workflow | 2 |
| `harness` | Harness（零依赖自实现运行时） | 1 |
| `custom` | 自定义 / 第三方平台架构对照 | 5 |

`framework` 决定代码生成方向和依赖提示，不等于模板在任何机器上都能直接运行；例如 MetaGPT 还受上游旧依赖和平台限制，Dify / 第三方平台类模板需要相应的外部平台或自定义实现。

> 目录中的「开源」「闭源」「还原」指对公开项目、产品架构或经典论文思路的**编排级对照与复刻**，用于学习和比较，不代表相应项目的官方版本、官方背书或逐项行为一致。相关名称与商标归各自权利人所有。

### 生产与场景模板（1）

| 模板 | `framework` | `mode` | 节点 / 连线 | 核心链路 |
| --- | --- | --- | ---: | --- |
| [生产模板 · 带审批的 RAG 客服](templates/%E7%94%9F%E4%BA%A7%E6%A8%A1%E6%9D%BF_%C2%B7_%E5%B8%A6%E5%AE%A1%E6%89%B9%E7%9A%84_RAG_%E5%AE%A2%E6%9C%8D/) | `langchain` | — | 11 / 11 | 意图识别 → 查询改写 → 混合检索 → 重排 → 客服 ReAct → 输出护栏 → 发送前人工审批 |

### 开源项目架构对照（10）

| 模板 | `framework` | `mode` | 节点 / 连线 | 核心链路 |
| --- | --- | --- | ---: | --- |
| [开源 · AutoGen 对话驱动](templates/%E5%BC%80%E6%BA%90_%C2%B7_AutoGen_%E5%AF%B9%E8%AF%9D%E9%A9%B1%E5%8A%A8/) | `autogen` | — | 6 / 6 | GroupChat 主持人 + AssistantAgent + UserProxyAgent 对话收敛 |
| [开源 · CrewAI 层级模式](templates/%E5%BC%80%E6%BA%90_%C2%B7_CrewAI_%E5%B1%82%E7%BA%A7%E6%A8%A1%E5%BC%8F/) | `crewai` | — | 6 / 6 | Manager 统筹两名成员并做验收的层级协作 |
| [开源 · CrewAI 角色流水线](templates/%E5%BC%80%E6%BA%90_%C2%B7_CrewAI_%E8%A7%92%E8%89%B2%E6%B5%81%E6%B0%B4%E7%BA%BF/) | `crewai` | — | 6 / 5 | 研究员 → 写手 → 审校的角色流水线 |
| [开源 · Dify Chatflow](templates/%E5%BC%80%E6%BA%90_%C2%B7_Dify_Chatflow/) | `dify` | — | 6 / 5 | 会话变量、意图识别、知识库检索的 Chatflow |
| [开源 · Flowise 可视化 RAG](templates/%E5%BC%80%E6%BA%90_%C2%B7_Flowise_%E5%8F%AF%E8%A7%86%E5%8C%96_RAG/) | `custom` | — | 7 / 6 | 文档加载 → 切分 → 向量入库 → 混合检索 → 生成回答 |
| [开源 · Langflow 线性链](templates/%E5%BC%80%E6%BA%90_%C2%B7_Langflow_%E7%BA%BF%E6%80%A7%E9%93%BE/) | `custom` | — | 5 / 4 | 系统提示词 → LLM → 输出整理 |
| [开源 · LangGraph 状态图](templates/%E5%BC%80%E6%BA%90_%C2%B7_LangGraph_%E7%8A%B6%E6%80%81%E5%9B%BE/) | `langchain` | — | 6 / 6 | 规划 → ReAct → 条件边 → 工具的状态图循环 |
| [开源 · MetaGPT 软件公司](templates/%E5%BC%80%E6%BA%90_%C2%B7_MetaGPT_%E8%BD%AF%E4%BB%B6%E5%85%AC%E5%8F%B8/) | `metagpt` | — | 6 / 5 | 产品经理 → 架构师 → 工程师 → QA 验收 |
| [开源 · SmolAgents 代码行动](templates/%E5%BC%80%E6%BA%90_%C2%B7_SmolAgents_%E4%BB%A3%E7%A0%81%E8%A1%8C%E5%8A%A8/) | `smolagents` | — | 6 / 6 | CodeAgent 写代码 → 沙箱执行 → 观察 → 继续判断 |
| [开源 · n8n 自动化流水线](templates/%E5%BC%80%E6%BA%90_%C2%B7_n8n_%E8%87%AA%E5%8A%A8%E5%8C%96%E6%B5%81%E6%B0%B4%E7%BA%BF/) | `custom` | — | 6 / 6 | Webhook 触发 → 拉取数据 → AI 处理 → 阈值判断 → 通知/记录 |

### 闭源产品架构对照（4）

| 模板 | `framework` | `mode` | 节点 / 连线 | 核心链路 |
| --- | --- | --- | ---: | --- |
| [闭源 · AWS Bedrock Agents](templates/%E9%97%AD%E6%BA%90_%C2%B7_AWS_Bedrock_Agents/) | `custom` | — | 6 / 6 | Bedrock Agent + Action Group + Knowledge Base + Guardrails |
| [闭源 · DeepSeek Super-agent](templates/%E9%97%AD%E6%BA%90_%C2%B7_DeepSeek_Super-agent/) | `langchain` | — | 6 / 6 | 多渠道消息 → Router → 问题复现/代码审查 Worker → 汇总汇报 |
| [闭源 · OpenAI Agent Builder](templates/%E9%97%AD%E6%BA%90_%C2%B7_OpenAI_Agent_Builder/) | `openai_agents` | — | 6 / 5 | 分流 Agent → Guardrails → File search → 回答 Agent |
| [闭源 · 字节 Coze Bot](templates/%E9%97%AD%E6%BA%90_%C2%B7_%E5%AD%97%E8%8A%82_Coze_Bot/) | `custom` | — | 6 / 6 | 意图分流 → 条件判断 → 插件/工作流 → Bot 回复 |

### 经典 Agent 与平台还原（15）

| 模板 | `framework` | `mode` | 节点 / 连线 | 核心链路 |
| --- | --- | --- | ---: | --- |
| [AutoGen还原](templates/AutoGen%E8%BF%98%E5%8E%9F/) | `autogen` | — | 8 / 8 | 任务 → 群聊管理 → 规划者 → 执行者 → 沙箱代码执行 → 终止判断 |
| [AutoGPT还原](templates/AutoGPT%E8%BF%98%E5%8E%9F/) | `langchain` | — | 9 / 9 | 目标 → 任务拆解/队列 → 执行 → 自我批评 → 写回记忆 → 达成判断 |
| [BabyAGI还原](templates/BabyAGI%E8%BF%98%E5%8E%9F/) | `langchain` | — | 10 / 10 | 目标 → 任务池 → 优先级排序 → 执行 → 记忆 → 新任务生成 |
| [CAMEL还原](templates/CAMEL%E8%BF%98%E5%8E%9F/) | `langchain` | — | 7 / 7 | AI User 与 AI Assistant 角色对话 → 收工判断 → 结论 |
| [ChatDev还原](templates/ChatDev%E8%BF%98%E5%8E%9F/) | `crewai` | — | 8 / 8 | CEO → CTO → 程序员 → 测试 → 交付判断 |
| [Coze还原](templates/Coze%E8%BF%98%E5%8E%9F/) | `langchain` | — | 9 / 9 | 人设、知识库、插件调用与对话记忆的 Bot 链路 |
| [CrewAI还原](templates/CrewAI%E8%BF%98%E5%8E%9F/) | `crewai` | — | 6 / 5 | 研究员 → 分析师 → 撰写人 → 汇总 |
| [Dify还原](templates/Dify%E8%BF%98%E5%8E%9F/) | `dify` | — | 6 / 6 | 知识检索 → LLM → 条件分支 → 回答 |
| [Flowise还原](templates/Flowise%E8%BF%98%E5%8E%9F/) | `langchain` | — | 9 / 9 | 文档入库 → 查询索引 → 检索 → 回答 |
| [Langflow还原](templates/Langflow%E8%BF%98%E5%8E%9F/) | `langchain` | — | 5 / 4 | Prompt 模板 → 模型 → 输出解析 |
| [MetaGPT还原](templates/MetaGPT%E8%BF%98%E5%8E%9F/) | `metagpt` | — | 10 / 10 | 产品经理 PRD → 架构师设计 → 工程师实现 → 测试交付 |
| [n8n还原](templates/n8n%E8%BF%98%E5%8E%9F/) | `langchain` | — | 7 / 7 | 触发器 → 接口调用 → 条件判断 → 数据整形 → 通知/写回（含失败处理） |
| [OpenHands还原](templates/OpenHands%E8%BF%98%E5%8E%9F/) | `langchain` | — | 8 / 8 | 上下文 → 思考 → 沙箱命令执行 → 读取输出 → 交付 |
| [Voyager还原](templates/Voyager%E8%BF%98%E5%8E%9F/) | `langchain` | — | 11 / 13 | 自动课程 → 技能检索 → 写/执行代码 → 成功判定 → 技能入库 |
| [还原_flowise](templates/%E8%BF%98%E5%8E%9F_flowise/) | `langchain` | — | 10 / 10 | 任务规划 → ReAct 搜索 → 观察复核 → 收敛判断 → 格式化输出 |

### 专项、自研与实验（5）

| 模板 | `framework` | `mode` | 节点 / 连线 | 核心链路 |
| --- | --- | --- | ---: | --- |
| [deepseek harness](templates/deepseek_harness/) | `harness` | — | 12 / 12 | 技能清单 → 提示词装配 → Agent 循环 → 工具审批 → 沙箱执行 → 上下文压缩与持久化 |
| [react](templates/react/) | `langchain` | `react` | 6 / 7 | Agent（ReAct）→ 工具 → 观察，另含 MCP 工具 |
| [yuantu_foundry](templates/yuantu_foundry/) | `langchain` | — | 12 / 15 | 任务调度 → ReAct → MCP/浏览器/HTTP/文档工具 → 人工审批 → 上下文压缩 |
| [工具搜索验证](templates/%E5%B7%A5%E5%85%B7%E6%90%9C%E7%B4%A2%E9%AA%8C%E8%AF%81/) | `langchain` | — | 10 / 10 | 任务规划 → ReAct 搜索 → 观察复核 → 收敛判断 → 格式化输出 |
| [测试1](templates/%E6%B5%8B%E8%AF%951/) | `autogen` | `reflexion` | 5 / 5 | 输入 → 生成 → 评审 → 修订判断 → 输出（reflexion 模式） |

---

## 文件规范

以下规范以 MineAgent 当前版本的模板库协议为准。新增模板建议直接由 MineAgent 上传生成，避免手工编写 `project/` 和版本字段。

### `meta.json`

`meta.json` 描述模板本身。当前新发布模板包含以下字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `slug` | string | 模板唯一标识、目录名。新增模板必须与目录名一致；早期缺失时列表接口会用目录名临时补齐 |
| `name` | string | 显示名称；加载后新画布命名为 `<name>（社区）` |
| `description` | string | 模板简介，上传时截断到 1000 字符 |
| `tags` | string[] | 标签，上传时最多 8 个、每个最多 30 字符 |
| `author` | string | 作者署名，上传时最多 60 字符 |
| `framework` | string | 框架标识，使用上表中的值之一 |
| `mode` | string | 画布推理模式；当前仓库常见空字符串、`react`、`reflexion` |
| `node_count` | integer | 节点总数，应等于 `canvas.json` 中 `nodes` 的长度 |
| `created_at` | string | ISO 8601 时间（带时区） |
| `canvas_id` | string | 来源画布在本机 MineAgent 中的 ID |
| `canvas_updated_at` | string | 来源画布最后一次修改时间，ISO 8601 |
| `graph_hash` | string | 16 个十六进制字符的画布内容哈希（SHA-256 前缀），用于比较本地和远端是否发生变化 |
| `rev` | integer | 模板版本号。应用管理的新模板从 1 开始，更新已有模板时递增 |
| `updated_at` | string | 本模板的更新时间，ISO 8601 |
| `project_files` | string[] | 本次发布的 `project/` 文件相对路径清单，应与目录内容一致 |

**兼容性：**早期模板可能没有 `canvas_id`、`canvas_updated_at`、`graph_hash`、`rev`、`updated_at` 这些字段；加载时 `rev` 缺省按 `1` 处理。新增或更新模板时不要省略它们，也不要手工修改 `rev`、`graph_hash`，让应用自动维护。

最小可加载的元数据只需要 `slug`、`name`、`framework` 和 `node_count` 等基础展示字段，但完整模板应保留应用生成的全部字段与 `project_files` 清单。

### `canvas.json`

`canvas.json` 是 MineAgent 的完整画布 `Graph`，现有模板均包含 `nodes`、`edges`、`viewport`、`background`、`service` 五个顶层字段。

| 部分 | 关键字段与说明 |
| --- | --- |
| `nodes[]` | React Flow 节点。`id`、`type`（当前统一为 `agent`）、`position`、`width`、`height`、`data` |
| `nodes[].data.kind` | 真正的节点类型，如 `input`、`agent`、`llm`、`router`、`rag_retriever`、`human_approval`、`mcp_tool` 等 |
| `nodes[].data` 的基础信息 | `label`、`name`、`description`、`params`、`language`、`status` |
| `nodes[].data.code` | 节点当前保存的代码块；`code_touched` 标记是否被人工修改，`code_generated` 标记是否由生成器写回 |
| `nodes[].data.preview_code` | 零依赖预览执行使用的 `run(ctx)` 代码；`uses_llm` 标记该节点是否会调用模型 |
| `nodes[].data.org` | 多 Agent 组织关系，如上级、下级、同级；只表达组织与调度，不替代数据连线 |
| `nodes[].data.model` | 节点级模型配置（可选）；密钥不会以明文存入画布 |
| `edges[]` | 节点连线。`id`、`source`、`target`、`sourceHandle`、`targetHandle`、`label`、`data.branch` |
| `viewport` | 画布平移与缩放：`x`、`y`、`zoom` |
| `background` | 画布背景、填充方式、透明度、网格等；`image` 在发布时会被清空 |
| `service` | 画布级服务设置（入口、并发、可观测、安全等）；由 MineAgent 当前版本解释，允许为空对象 |

节点作者可以直接在 `data.code` 中阅读和编辑代码；`project/agent.py` 中带 `═══` 分隔的节点代码块就是从这份数据生成的，生成后也会写回 `data.code`。`project/canvas.snapshot.json` 是导出的画布快照：新格式会额外记录 `framework`、`slug`，旧模板中也可能与 `canvas.json` 完全一致。

### `project/`

当前 35 个模板的 `project/` 都包含以下 10 个文件：

| 文件 | 说明 |
| --- | --- |
| `agent.py` | 生成的项目入口。节点代码按块内联，通常包含框架原生实现、运行事件回传和命令行入口 |
| `agent.json` | 规范化后的可执行规格：名称、`framework`、`framework_label`、节点（含代码）、连线、`max_visits` |
| `config.json` | 模型与运行时提供方的非敏感默认值；只记录 `api_key_env` 环境变量名，不保存密钥 |
| `requirements.txt` | 依赖清单；可能包含框架依赖以及应用生成的服务化依赖 |
| `.env.example` | 环境变量示例，只有占位符；不要在其中写入真实密钥 |
| `run.ps1` | Windows 快捷运行脚本，调用同目录的 `agent.py` 或 `runner.py` |
| `run.sh` | macOS / Linux 快捷运行脚本 |
| `README.md` | 应用为单个模板生成的项目说明；其中“自包含”“服务化”等描述按完整项目导出场景编写，需结合本文件顶部的快照边界说明理解 |
| `canvas.snapshot.json` | 画布快照，用于脱离数据库回溯；可能带 `framework`、`slug` 附加字段 |
| `skills/.gitkeep` | `skills/` 目录占位；具体的 skill 文件会以 `skills/<node-name>.md` 形式加入 |

`project/README.md`、`project/run.ps1`、`project/run.sh` 是**生成物**。如果它们提到的 `runner.py`、`runtime_sdk.py`、`server.py` 或 `providers/` 不在当前目录，这是本仓库按白名单保存快照的正常结果，不代表模板本身损坏；完整项目请在本地 MineAgent 中加载或导出。

---

## 提交模板

### 推荐：在 MineAgent 中上传

1. 在 MineAgent 中打开一张已经跑通的画布，确认节点、连线、参数和代码都符合预期。
2. 点顶部「上传模板」，填写名称、简介、标签和署名，选择目标模板库（公共库或私人库）。
3. 提交后由后端自动处理：
   - **公共库**：没有仓库写权限时自动 fork，然后创建 `template/<slug>-<时间戳>` 分支、提交文件并创建 Pull Request；有写权限时也会走分支 + PR，由维护者合并；
   - **私人库**：直接提交到所配置仓库的分支，不经 Pull Request。
4. 公共模板的 PR 标题形如「新增社区模板：<名称>」，提交信息形如 `feat(template): <slug> · <名称>`。合并前，该模板不会出现在其他人的公共模板列表中。
5. 同一张画布已有未合入的公共 PR 时，应用会阻止重复上传；等原 PR 合并或关闭后再提交。

上传会自动完成脱敏和白名单筛选，但**不会**替你判断模板的业务正确性、描述质量或第三方授权，提交前请自行检查下面的清单。

### 手工提交 Pull Request

不经过 MineAgent 界面也可以直接向本仓库提 PR，但必须遵循相同的目录协议：

```text
templates/<slug>/
├── meta.json          # 必需，字段见上文
├── canvas.json        # 必需，可被 MineAgent 的 Graph 模型加载
└── project/           # 建议与现有仓库保持一致，随模板提供代码快照
```

注意：

- 目录名、`meta.json` 的 `slug` 必须一致；重命名目录会被视为新模板；
- `meta.json` 的 `node_count` 必须与 `canvas.json` 的节点数一致；
- `project_files` 必须与 `project/` 下的实际文件一致；
- 若手工修改了画布，请同时检查 `project/` 快照是否仍具参考价值；`rev`、`graph_hash`、`updated_at` 最好交给 MineAgent 重新上传生成，不建议手写版本字段；
- 不要提交 `.env`、真实 API Key、本机绝对路径、缓存文件（如 `__pycache__`、`*.pyc`）或 `outputs/` 下的私有产物。

### 更新已有模板

对带完整元数据的新模板，从模板加载出来的画布会记住来源 `slug` 与版本号。修改后再次上传到同一公共库时，应用会把它当作**更新已有模板**：递增 `rev`、更新 `graph_hash` 与 `updated_at`，并创建新的 PR。

如果远端模板在你加载之后已经被别人更新，应用会检测到版本差异并提示冲突，而不是静默覆盖。此时请按提示先拉取/合并远端版本，或把修改另存为新模板。不要直接强制覆盖别人的更新。

### 提交前检查清单

- [ ] 模板已在 MineAgent 中成功加载，至少跑通一次主链路或完成一次可复现的冒烟验证；
- [ ] 目录名与 `meta.json` 的 `slug` 一致，名称、简介、标签、作者填写清楚；
- [ ] `canvas.json` 是合法 JSON，节点 ID / 连线端点有效，`node_count` 正确；
- [ ] 没有真实 API Key、OAuth token、密码、私钥、`.env`、个人数据或本机绝对路径；
- [ ] `project/` 中没有 `__pycache__`、`.pyc`、虚拟环境、日志、运行产物或真实 `.env`；
- [ ] 复刻或对照第三方架构时，只提交原创或有权共享的内容，不粘贴闭源产品的专有源码；
- [ ] 如果改了生成物，确知它只是快照，不把“仓库内 `project/` 必须可直接运行”当作验收条件。

---

## 隐私与安全

MineAgent 的模板上传链路包含以下保护：

| 保护 | 具体行为 |
| --- | --- |
| 画布脱敏 | 递归删除画布对象中名为 `api_key`、`apikey`、`api_key_cipher`、`api_key_mask`、`api_key_env`、`client_secret`、`password`、`private_key`、`access_token`、`token`、`secret`、`key_cipher` 的字段 |
| 清除本机图片 | 将 `background.image` 置空，不把本机背景图或其路径带进模板 |
| 重置配置引用 | 对 `project/config.json` 执行脱敏：`api_key_env` 重置为 `MINEAGENT_API_KEY`，并移除 `api_key`、`client_secret`、`token` 字段 |
| 文件白名单 | 只收集 `agent.py`、`agent.json`、`config.json`、`README.md`、`requirements.txt`、`run.ps1`、`run.sh`、`.env.example`、`canvas.snapshot.json`，以及 `skills/` 下的文件 |
| 单文件大小限制 | 每个允许的文件不超过 300 KB；超过上限的文件会被跳过 |

但请务必理解其边界：

- **字段名脱敏不是内容扫描。** 如果你把密钥硬编码进 `agent.py`、节点代码、提示词、README 或 `description`，它不会被字段名规则自动识别，可能随 PR 公开。
- `.env` 不在白名单里，不会被上传；但 `.env.example` 会被上传，必须只放占位符。
- 模板不会携带上传者的 GitHub token、模型 Key 或本地私有数据；加载模板时也不会把这些信息带进你的电脑。
- 本仓库和 MineAgent 主项目都没有在这里提供自动的秘密扫描 CI。维护者合并 PR 前应人工检查 diff；发现泄露请立即联系维护者处理。
- 如果在模板中发现疑似密钥或隐私内容，请不要在公开 Issue 中粘贴原文，先通过私密渠道联系仓库维护者。

---

## 常见问题

### 为什么在 `project/` 里直接运行会提示缺少 `runner.py` 或 `runtime_sdk.py`？

因为本仓库保存的是上传白名单内的**代码快照**，不是完整运行包。请在 MineAgent 中加载模板，让应用在本地重新生成包含运行时文件的项目；或者使用本地 MineAgent 已生成的完整项目目录。参考[仓库结构](#仓库结构)中的说明。

### 为什么加载后的代码和仓库里的 `project/agent.py` 不完全一样？

加载时只使用 `meta.json` 和 `canvas.json`，项目文件由本机当前版本的 MineAgent 重新生成。代码生成器会比模板快照更新，模型默认值、依赖版本、服务化文件等也可能随版本变化。以本地加载后的项目为准。

### 加载模板会覆盖我当前的画布吗？

不会。加载会新建一张名为 `<模板 name>（社区）` 的画布，原画布保持不变。同一张模板可以多次加载，每次都会生成新的画布 ID。

### 模板会携带作者的模型 Key 或 GitHub 登录信息吗？

不会。上传阶段不会把数据库里的密钥和 OAuth token 写入模板，画布对象会删除敏感字段，`config.json` 只保留 `api_key_env` 环境变量名。加载后请配置你自己的模型和 Key。仍请遵守上文的注意项：不要手工把密钥写进代码或描述。

### 为什么加载后的背景和作者截图不一样？

上传时会删除 `background.image`，加载时又会把新画布背景重置为默认值。因此本机背景图和透明背景设置不会随模板传播，需要在新画布里重新设置。

### 如何反馈模板问题或建议？

- 某个模板的编排、描述或元数据有问题：在 [MineAgent-Templates Issues](https://github.com/YT-Proteus-bot/MineAgent-Templates/issues) 中说明模板名称、问题现象和期望结果，或直接提交修复 PR；
- MineAgent 本体的加载、代码生成或运行问题：请到 [MineAgent 主仓库](https://github.com/YT-Proteus-bot/MineAgent/issues) 反馈。

---

## 许可与第三方名称

本仓库当前未附顶层开源许可证文件。除非目录内另有说明，模板内容归各自作者所有；引用、再分发或商用前，请先联系维护者确认授权。

仓库中出现的第三方项目、框架、产品与商标名称仅用于说明架构来源或对照关系，归各自权利人所有。`开源`、`闭源`、`还原` 类模板是编排层面的学习示例，不代表与上游官方有关联、获得其认可，也不保证与上游实现完全一致。

---

**MineAgent 主项目：** <https://github.com/YT-Proteus-bot/MineAgent>

**本仓库 Issues：** <https://github.com/YT-Proteus-bot/MineAgent-Templates/issues>

**本仓库 Pull Requests：** <https://github.com/YT-Proteus-bot/MineAgent-Templates/pulls>
