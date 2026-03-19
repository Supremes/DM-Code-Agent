# DM-Code-Agent 项目详解文档

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [核心概念：ReAct 模式](#3-核心概念react-模式)
4. [模块详解](#4-模块详解)
   - 4.1 [入口层：main.py](#41-入口层mainpy)
   - 4.2 [核心层：core/](#42-核心层core)
   - 4.3 [LLM 客户端层：clients/](#43-llm-客户端层clients)
   - 4.4 [工具层：tools/](#44-工具层tools)
   - 4.5 [MCP 集成层：mcp/](#45-mcp-集成层mcp)
   - 4.6 [技能系统：skills/](#46-技能系统skills)
   - 4.7 [记忆层：memory/](#47-记忆层memory)
   - 4.8 [提示词层：prompts/](#48-提示词层prompts)
5. [数据流与执行流程](#5-数据流与执行流程)
6. [扩展指南](#6-扩展指南)
7. [配置系统](#7-配置系统)
8. [设计决策与权衡](#8-设计决策与权衡)

---

## 1. 项目概述

**DM-Code-Agent** 是一个面向软件开发场景的 AI Agent 框架，基于 **ReAct（Reasoning + Acting）** 架构构建。它的核心价值在于：

- **低学习门槛**：面向 AI Agent 初学者，代码结构清晰，适合从 0 学习 Agent 开发
- **高可扩展性**：通过 MCP 协议和 Skill 系统，可以无限扩展能力
- **多模型支持**：统一抽象层兼容 DeepSeek、OpenAI、Claude、Gemini

**版本演进路线：**

| 版本 | 核心新增能力 |
|------|------------|
| v1.0 | 基础 ReAct Agent、工具执行、多模型支持 |
| v1.1 | 任务规划器、代码分析工具、上下文压缩 |
| v1.2 | MCP 协议集成（Playwright、Context7 等） |
| v1.4 | Skill 专家技能系统（自动激活领域专家） |

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────┐
│                     main.py (CLI 入口)                │
│   - 命令行参数解析      - 交互式菜单                    │
│   - 配置管理           - 任务分发                      │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│              dm_agent/core/agent.py                  │
│                   ReactAgent                         │
│   - ReAct 主循环        - 技能自动选择                  │
│   - 工具调度            - 对话历史管理                   │
│   - 计划集成            - 上下文压缩集成                  │
└───────┬──────────┬────────────┬───────────┬──────────┘
        │          │            │           │
┌───────▼──┐ ┌─────▼─────┐ ┌──▼──────┐ ┌──▼───────┐
│ clients/ │ │  tools/   │ │  mcp/   │ │ skills/  │
│ LLM抽象层 │ │  工具集    │ │ MCP集成  │ │ 技能系统  │
└───────┬──┘ └───────────┘ └─────────┘ └──────────┘
        │
┌───────▼──────────────────────────────┐
│   DeepSeek / OpenAI / Claude / Gemini │
└──────────────────────────────────────┘
```

各层职责分工：

- **main.py**：用户交互、配置加载、组件组装
- **core/**：Agent 主循环、计划生成与追踪
- **clients/**：屏蔽不同 LLM 的 API 差异
- **tools/**：具体工具实现（文件、代码、执行）
- **mcp/**：通过 MCP 协议动态加载外部工具
- **skills/**：领域专家系统，自动注入专用知识和工具
- **memory/**：对话历史压缩，控制 token 消耗
- **prompts/**：系统提示词构建

---

## 3. 核心概念：ReAct 模式

ReAct（Reasoning + Acting）是本项目的核心执行范式。每一步 Agent 都按照以下循环运行：

```
用户输入任务
     │
     ▼
[规划] TaskPlanner 生成执行计划（3-8步）
     │
     ▼
┌────────────────────────────────────┐
│           ReAct 主循环              │
│                                    │
│  1. 发送消息到 LLM                  │
│  2. LLM 返回 JSON：                 │
│     {                              │
│       "thought": "分析当前情况...", │
│       "action": "工具名称",         │
│       "action_input": {...}        │
│     }                             │
│  3. 解析 action                    │
│  4. 调用对应工具执行                 │
│  5. 将执行结果（observation）追加    │
│     到对话历史                      │
│  6. 重复直到 action == "finish"     │
│     或达到 max_steps               │
└────────────────────────────────────┘
     │
     ▼
返回 final_answer
```

LLM 的每次响应必须是一个 JSON 对象，Agent 通过解析这个 JSON 来决定下一步动作。这种结构化输出方式是整个 Agent 能够自动执行任务的基础。

---

## 4. 模块详解

### 4.1 入口层：main.py

**职责：** 程序唯一入口，负责初始化所有组件并串联起来。

**关键数据结构：**

```python
@dataclass
class Config:
    api_key: str
    provider: str = "deepseek"    # LLM 提供商
    model: str = "deepseek-chat"  # 模型名称
    base_url: str = "..."         # API 地址
    max_steps: int = 100          # Agent 最大步骤数
    temperature: float = 0.7      # LLM 温度参数
    show_steps: bool = False      # 是否打印每步详情
```

**两种运行模式：**

| 模式 | 触发方式 | 适用场景 |
|------|---------|---------|
| 命令行模式 | `python main.py "任务描述"` | 单次任务，脚本化 |
| 交互式菜单 | `python main.py` | 多任务、配置调整、多轮对话 |

**组件组装顺序：**

```
1. load_dotenv()         # 加载 .env 文件中的 API Key
2. load_config_from_file() # 加载 config.json 持久化配置
3. MCPManager.start_all()  # 启动 MCP 服务器
4. SkillManager.load_all() # 加载技能
5. create_llm_client()     # 创建 LLM 客户端
6. ReactAgent(client, tools, skill_manager) # 创建 Agent
7. agent.run(task)         # 执行任务
```

---

### 4.2 核心层：core/

#### agent.py — ReactAgent

这是整个系统的大脑，实现了完整的 ReAct 循环。

**核心属性：**

```python
class ReactAgent:
    client: BaseLLMClient          # LLM 通信客户端
    tools: Dict[str, Tool]         # 可用工具字典（名称 -> Tool）
    system_prompt: str             # 系统提示词（含工具列表）
    conversation_history: List     # 对话历史（多轮对话状态）
    planner: TaskPlanner           # 任务规划器
    compressor: ContextCompressor  # 上下文压缩器
    skill_manager: SkillManager    # 技能管理器
```

**run() 方法执行流程（详细）：**

```
agent.run(task)
│
├─ 1. _apply_skills_for_task(task)
│      └─ 根据关键词匹配选择技能，注入专用 prompt 和工具
│
├─ 2. planner.plan(task)
│      └─ 调用 LLM 生成 3-8 步的结构化执行计划
│
├─ 3. _build_user_prompt(task, steps, plan)
│      └─ 构建包含任务、计划、历史步骤的提示词
│
├─ 4. 主循环（最多 max_steps 次）：
│   │
│   ├─ a. 检查是否需要压缩对话历史
│   │
│   ├─ b. client.respond(messages) → raw JSON string
│   │
│   ├─ c. _parse_agent_response(raw)
│   │      └─ 提取 thought / action / action_input
│   │
│   ├─ d. 如果 action == "finish" → 返回结果
│   │
│   ├─ e. 查找对应 Tool 对象
│   │
│   ├─ f. tool.execute(action_input) → observation
│   │
│   ├─ g. 将 observation 追加到 conversation_history
│   │
│   └─ h. 调用 step_callback 打印进度
│
└─ 5. 返回 {"final_answer": ..., "steps": [...]}
```

**技能应用机制（_apply_skills_for_task）：**

每次调用 `run()` 时，Agent 会：
1. 重置 system_prompt 和 tools 到基础状态（避免上次技能残留）
2. 让 SkillSelector 根据任务文本选择匹配的技能
3. 将技能的 prompt_addition 追加到 system_prompt
4. 将技能的专用工具合并到 tools 字典

#### planner.py — TaskPlanner

**职责：** 在 Agent 开始执行前，通过一次额外的 LLM 调用生成全局执行计划。

**工作原理：**

```python
# 发送给 LLM 的规划请求包含：
# - 任务描述
# - 所有可用工具的名称和描述
# - 要求返回 JSON 格式的步骤列表

# LLM 返回：
{
  "plan": [
    {"step": 1, "action": "read_file", "reason": "了解项目结构"},
    {"step": 2, "action": "edit_file", "reason": "修改目标文件"},
    {"step": 3, "action": "run_tests", "reason": "验证修改正确"},
    {"step": 4, "action": "task_complete", "reason": "完成任务"}
  ]
}
```

**关键数据结构：**

```python
@dataclass
class PlanStep:
    step_number: int      # 步骤编号
    action: str           # 工具名称
    reason: str           # 执行原因
    completed: bool       # 是否已完成
    result: Optional[str] # 执行结果摘要
```

**容错设计：** 若规划失败（LLM 返回非 JSON 或网络错误），自动回退到无计划的逐步执行模式，不影响正常功能。

---

### 4.3 LLM 客户端层：clients/

采用**工厂模式 + 抽象基类**设计，统一屏蔽不同 LLM 的 API 差异。

**类结构：**

```
BaseLLMClient (ABC)
├── complete(messages, **extra) → Dict   # 抽象：发起 API 请求
├── extract_text(data) → str             # 抽象：提取文本
└── respond(messages, **extra) → str     # 模板方法：complete + extract_text

    ├── DeepSeekClient   # 使用 requests 直接调 HTTP API
    ├── OpenAIClient     # 使用 openai SDK
    ├── ClaudeClient     # 使用 anthropic SDK
    └── GeminiClient     # 使用 google-genai SDK
```

**工厂函数：**

```python
# llm_factory.py
def create_llm_client(provider, api_key, model, base_url) -> BaseLLMClient:
    # 根据 provider 字符串实例化对应的客户端类
```

**各提供商默认配置（PROVIDER_DEFAULTS）：**

| 提供商 | 默认模型 | 默认 base_url |
|-------|---------|--------------|
| deepseek | deepseek-chat | https://api.deepseek.com |
| openai | gpt-3.5-turbo | https://api.openai.com |
| claude | claude-3-5-sonnet-20241022 | https://api.anthropic.com |
| gemini | gemini-2.0-flash-exp | （使用官方 SDK，无需 URL） |

**扩展新的 LLM 提供商：**

1. 继承 `BaseLLMClient`
2. 实现 `complete()` 和 `extract_text()` 两个方法
3. 在 `llm_factory.py` 中注册

---

### 4.4 工具层：tools/

**工具基类：**

```python
class Tool:
    name: str           # 工具唯一标识（Agent 在 action 字段中填写此名称）
    description: str    # 工具描述（注入到 system prompt，LLM 据此决定何时使用）
    runner: Callable    # 实际执行函数，接受 Dict，返回 str

    def execute(self, arguments: Dict) -> str:
        return self.runner(arguments)
```

**内置工具清单：**

| 分类 | 工具名 | 功能 |
|------|--------|------|
| 文件操作 | `read_file` | 读取文件（支持行范围） |
| 文件操作 | `create_file` | 创建或覆盖文件 |
| 文件操作 | `edit_file` | 精确编辑指定行（插入/替换/删除） |
| 文件操作 | `list_directory` | 列出目录内容（支持递归、类型过滤） |
| 代码搜索 | `search_in_file` | 正则搜索，带上下文行显示 |
| 代码分析 | `parse_ast` | 解析 Python 文件 AST 结构 |
| 代码分析 | `get_function_signature` | 提取函数完整签名和类型注解 |
| 代码分析 | `find_dependencies` | 分析文件的依赖关系 |
| 代码分析 | `get_code_metrics` | 统计代码度量（行数、函数数等） |
| 代码执行 | `run_python` | 执行 Python 代码片段或文件 |
| 代码执行 | `run_shell` | 执行 Shell 命令 |
| 测试检查 | `run_tests` | 运行 pytest/unittest 测试套件 |
| 测试检查 | `run_linter` | 运行 pylint/flake8/mypy/black |
| 流程控制 | `task_complete` | 标记任务完成，结束 Agent 循环 |

**工具描述的重要性：**

`description` 字段会被拼入 system prompt，LLM 完全依赖这段文字来判断何时调用哪个工具。描述质量直接影响 Agent 决策质量。

---

### 4.5 MCP 集成层：mcp/

MCP（Model Context Protocol）是一个开放标准，允许 AI 应用接入外部工具服务器。

**架构图：**

```
MCPManager
├── MCPConfig (mcp_config.json)
│   └── MCPServerConfig × N
│       ├── command: "npx"
│       ├── args: ["-y", "@playwright/mcp@latest"]
│       └── enabled: true
│
└── MCPClient × N（每个启用的服务器一个）
    ├── start() → 启动子进程（stdio 通信）
    ├── get_tools() → 获取该服务器的工具列表
    ├── call_tool(name, args) → 调用具体工具
    └── stop() → 关闭子进程
```

**工具注册流程：**

```
MCPManager.start_all()
  └─ 对每个启用的服务器：
       MCPClient.start() → 启动子进程
       MCPClient.get_tools() → 获取工具定义列表
       _create_tool_wrapper() → 包装为标准 Tool 对象
         └─ Tool.name = "mcp_{server_name}_{tool_name}"
            Tool.runner = lambda args: client.call_tool(tool_name, args)
       _tools_cache.append(wrapped_tool)

ReactAgent 初始化时：
  default_tools(mcp_tools=mcp_tools) → 合并内置工具 + MCP 工具
```

**生命周期：**

```
程序启动 → MCPManager.start_all() → 子进程启动
程序退出 → MCPManager.stop_all() → 子进程关闭（finally 块保证执行）
```

**mcp_config.json 格式：**

```json
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"],
      "enabled": false
    }
  }
}
```

---

### 4.6 技能系统：skills/

技能系统允许 Agent 根据任务类型自动切换为"领域专家模式"。

**核心类关系：**

```
BaseSkill (ABC)
├── get_metadata() → SkillMetadata   # 技能名称、关键词等元信息
├── get_prompt_addition() → str       # 注入到 system prompt 的专家知识
├── get_tools() → List[Tool]          # 该技能提供的专用工具
├── on_activate()                     # 激活钩子（可选）
└── on_deactivate()                   # 停用钩子（可选）

    ├── PythonExpertSkill  (builtin/python_expert.py)
    ├── DBExpertSkill      (builtin/db_expert.py)
    ├── FrontendDevSkill   (builtin/frontend_dev.py)
    └── ConfigSkill        (从 JSON 文件加载，skills/custom/*.json)
```

**SkillSelector 选择算法：**

```
输入：task 文本
输出：选中的技能名称列表（最多 max_active_skills=3 个）

算法：
1. 将 task 转为小写
2. 对每个技能：
   a. 统计 keywords 中出现在 task 里的个数
   b. score = matching_keywords / total_keywords
3. 过滤 score < min_keyword_score (0.05) 的技能
4. 按 score 降序排列，取前 N 个
5. 同分时按 priority 升序（数值小的优先级高）
```

**技能激活流程（每次 agent.run() 开始时）：**

```
_apply_skills_for_task(task)
│
├─ 重置 system_prompt = self._base_system_prompt
├─ 重置 tools = dict(self._base_tools)
│
├─ selected = skill_manager.select_skills_for_task(task)
│
├─ skill_manager.activate_skills(selected)
│   └─ 对每个选中技能调用 on_activate()
│
├─ prompt_addition = skill_manager.get_active_prompt_additions()
│   └─ system_prompt += prompt_addition
│
└─ skill_tools = skill_manager.get_active_tools()
    └─ tools[tool.name] = tool  （合并专用工具）
```

**自定义技能（JSON 方式）：**

在 `dm_agent/skills/custom/` 创建 JSON 文件：

```json
{
  "name": "devops_expert",
  "display_name": "DevOps 专家",
  "description": "提供 Docker、K8s、CI/CD 最佳实践",
  "keywords": ["docker", "kubernetes", "k8s", "部署", "ci/cd"],
  "priority": 10,
  "version": "1.0.0",
  "prompt_addition": "你现在具备 DevOps 专家能力，擅长容器化部署..."
}
```

**自定义技能（Python 类方式）：**

继承 `BaseSkill`，可以额外提供自定义工具：

```python
class MySkill(BaseSkill):
    def get_metadata(self) -> SkillMetadata:
        return SkillMetadata(name="my_skill", keywords=["..."], ...)

    def get_prompt_addition(self) -> str:
        return "你现在是...专家"

    def get_tools(self) -> List[Tool]:
        return [Tool(name="my_tool", description="...", runner=my_fn)]
```

---

### 4.7 记忆层：memory/

#### context_compressor.py — ContextCompressor

**问题背景：** 多轮对话时，对话历史不断增长，token 消耗随之增加，最终会超出模型的 context window 限制。

**解决方案：** 每 N 轮对话自动触发一次压缩，用 LLM 生成摘要替换旧对话。

**触发策略：**

```python
ContextCompressor(
    client,
    compress_every=5,  # 每 5 轮对话触发一次
    keep_recent=3      # 保留最近 3 轮完整对话不压缩
)
```

**压缩流程：**

```
conversation_history (N 条消息)
│
├─ 保留最近 keep_recent 轮的消息（原样保留）
│
└─ 对历史消息调用 LLM 生成摘要
   └─ 返回单条 {"role": "system", "content": "历史摘要：..."}

压缩结果 = [摘要消息] + [最近 keep_recent 轮消息]
```

**压缩统计：**

```python
stats = compressor.get_compression_stats(original, compressed)
# {
#   "original_count": 20,
#   "compressed_count": 7,
#   "saved_messages": 13,
#   "compression_ratio": 0.65
# }
```

---

### 4.8 提示词层：prompts/

**build_code_agent_prompt(tools)** 函数动态构建 system prompt，其中包含：

1. Agent 的角色定位（Code Agent，专注软件开发）
2. ReAct 格式要求（每次必须输出 JSON：thought + action + action_input）
3. 所有可用工具的名称和描述（动态注入）
4. 输出格式示例

工具列表是动态的，因为 MCP 工具和 Skill 工具会在运行时加入，所以 prompt 需要在组装好工具列表后才能构建。

---

## 5. 数据流与执行流程

以 `python main.py "在 app.py 中添加一个日志功能"` 为例：

```
1. main() 解析参数，加载配置
   Config(provider="deepseek", model="deepseek-chat", ...)

2. MCPManager.start_all() → 0 个 MCP 服务器（未配置）

3. SkillManager.load_all() → 加载 3 个内置技能

4. create_llm_client("deepseek", api_key, ...) → DeepSeekClient

5. default_tools() → 14 个内置工具列表

6. ReactAgent(client, tools, skill_manager=sm)
   - system_prompt = build_code_agent_prompt(tools)

7. agent.run("在 app.py 中添加一个日志功能")

   a. _apply_skills_for_task()
      → 匹配到 "python_expert"（包含 python 关键词）
      → system_prompt += Python 专家 prompt 片段

   b. planner.plan(task)
      → LLM 返回计划：
        [read_file → edit_file → run_tests → task_complete]

   c. 主循环 step 1：
      → messages = [system_prompt, {user: "任务：在 app.py 中添加日志..."}]
      → LLM 返回：{"thought": "先读取 app.py", "action": "read_file", "action_input": {"path": "app.py"}}
      → read_file.execute({"path": "app.py"}) → "文件内容..."
      → conversation_history += [assistant: ..., user: "观察：文件内容..."]

   d. 主循环 step 2：
      → LLM 返回：{"action": "edit_file", "action_input": {"path": "app.py", ...}}
      → edit_file.execute(...) → "成功编辑第 5 行"

   e. 主循环 step 3：
      → LLM 返回：{"action": "task_complete", "action_input": "已添加日志功能"}
      → 返回 {"final_answer": "已添加日志功能", "steps": [...]}

8. 打印 final_answer
```

---

## 6. 扩展指南

### 6.1 添加新工具

```python
# 在 dm_agent/tools/ 下新建文件，或在 file_tools.py 中追加

from .base import Tool

def my_tool_runner(arguments: dict) -> str:
    param = arguments.get("param", "")
    # 实现具体逻辑
    return "执行结果"

my_tool = Tool(
    name="my_tool",             # Agent 在 action 字段填写的名称
    description="工具功能描述，LLM 会根据此描述决定何时调用",
    runner=my_tool_runner
)
```

在 `dm_agent/__init__.py` 的 `default_tools()` 函数中将新工具加入列表。

### 6.2 添加新 LLM 提供商

```python
# dm_agent/clients/my_client.py
from .base_client import BaseLLMClient

class MyLLMClient(BaseLLMClient):
    def complete(self, messages, **extra):
        # 调用 API
        response = requests.post(...)
        return response.json()

    def extract_text(self, data):
        return data["choices"][0]["message"]["content"]
```

在 `llm_factory.py` 中注册，并在 `PROVIDER_DEFAULTS` 中添加默认配置。

### 6.3 添加新 MCP 工具

编辑 `mcp_config.json`，添加新的服务器配置，重启程序即可，无需改代码。

### 6.4 添加新技能

**简单方式（JSON）：** 在 `dm_agent/skills/custom/` 创建 `.json` 文件，见第 4.6 节。

**复杂方式（Python）：** 继承 `BaseSkill`，注册到 `builtin/__init__.py` 的 `get_builtin_skills()` 函数。

---

## 7. 配置系统

系统采用多层配置优先级（后者覆盖前者）：

```
默认值（代码内硬编码）
    ↓
config.json（持久化配置，通过菜单 > 配置设置 生成）
    ↓
.env 文件（API Keys）
    ↓
命令行参数（--provider, --model 等）
```

**config.json 示例：**
```json
{
  "provider": "deepseek",
  "model": "deepseek-chat",
  "base_url": "https://api.deepseek.com",
  "max_steps": 100,
  "temperature": 0.7,
  "show_steps": false
}
```

**mcp_config.json 示例：**
```json
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"],
      "enabled": false,
      "env": {}
    }
  }
}
```

两个配置文件均在 `.gitignore` 中，不会被提交到 Git（只有 `.example` 模板文件会被提交）。

---

## 8. 设计决策与权衡

### 8.1 为什么用 JSON 作为 Agent 输出格式？

Agent 的输出必须被程序解析（提取 action 和 action_input），结构化 JSON 是最简单可靠的方案。代码在 `_parse_agent_response()` 中做了容错处理：优先直接解析，失败时尝试从响应中提取 `{...}` 片段再解析。

### 8.2 为什么 Planner 单独发一次 LLM 请求？

计划生成和任务执行是两种不同的思考模式：规划需要全局视角（temperature=0.3），执行需要即时决策（temperature=0.7）。分离请求使两者可以独立优化参数。

### 8.3 为什么技能系统不使用 LLM 来选择技能？

关键词匹配速度更快、成本更低、结果可预测。在大多数场景下，简单的关键词匹配已经足够准确。对于复杂场景，`SkillSelector` 保留了 `enable_llm_fallback` 选项，可选择用 LLM 来辅助判断。

### 8.4 对话历史的存储策略

对话历史存储在 `ReactAgent.conversation_history` 中，是内存状态，程序退出后丢失。这是有意设计：Agent 的任务通常是短暂的工作会话，不需要跨进程持久化。多轮对话模式下，同一个 `ReactAgent` 实例被复用，历史自然累积；执行新任务模式下，每次创建新的 `ReactAgent` 实例，历史从零开始。

### 8.5 MCP 工具命名规则

MCP 工具的名称格式为 `mcp_{server_name}_{tool_name}`，例如 `mcp_playwright_navigate`。这个命名前缀确保 MCP 工具和内置工具不会发生名称冲突，LLM 也可以通过前缀知道这是一个 MCP 工具。
