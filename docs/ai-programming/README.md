# 🤖 AI 编程知识库

> 全面的 AI 编程与人工智能应用开发学习资源汇总，覆盖 LLM、提示词工程、AI 框架、RAG 等。

---

## 📖 目录

- [AI 编程概览](#ai-编程概览)
- [大语言模型 (LLM) 基础](#大语言模型-llm-基础)
- [提示词工程 (Prompt Engineering)](#提示词工程-prompt-engineering)
- [AI 开发框架](#ai-开发框架)
- [RAG 检索增强生成](#rag-检索增强生成)
- [AI Agent](#ai-agent)
- [模型微调 (Fine-tuning)](#模型微调-fine-tuning)
- [AI 编程助手](#ai-编程助手)
- [推荐资源](#推荐资源)

---

## AI 编程概览

AI 编程正在重塑软件开发方式。从 GitHub Copilot 的代码补全到 Cursor 的 AI-first 编辑器，再到基于 LLM 的智能应用，AI 编程涵盖了从开发效率提升到 AI 应用构建的完整领域。

### AI 编程的四个层次

```
Level 1: AI 辅助编程   → Copilot、CodeBuddy 等代码助手
Level 2: AI 应用开发   → 基于 LLM API 构建 AI 应用
Level 3: AI Agent      → 自主规划与执行任务的 AI 系统
Level 4: 模型开发      → 训练与微调自己的模型
```

---

## 大语言模型 (LLM) 基础

### 主流模型

| 模型 | 厂商 | 特点 |
|------|------|------|
| GPT-4 / GPT-4o | OpenAI | 多模态、强推理能力 |
| Claude 3.5 Sonnet | Anthropic | 长上下文、安全性好 |
| Gemini | Google | 多模态、深度 Google 生态集成 |
| DeepSeek-V3/R1 | 深度求索 | 强大的推理能力，中文优秀 |
| Qwen 系列 | 阿里 | 开源、中文优秀 |
| Llama 系列 | Meta | 开源社区最活跃 |
| GLM 系列 | 智谱 AI | 中英双语、开源 |
| Mistral | Mistral AI | 开源、轻量高效 |

### 核心概念

| 概念 | 说明 |
|------|------|
| Token | 模型处理的最小文本单元（约 0.75 个英文单词或 1.5 个中文字符） |
| Temperature | 控制输出随机性（0-2，越低越确定） |
| Top-p (nucleus sampling) | 控制输出的多样性概率阈值 |
| System Prompt | 系统级指令，定义 AI 的行为和角色 |
| Context Window | 模型能处理的上下文长度上限 |
| Embedding | 文本的向量化表示，用于语义搜索 |

---

## 提示词工程 (Prompt Engineering)

### 核心原则

```markdown
# 优秀的 Prompt 结构
1. ROLE（角色）：你是一位资深 Python 工程师
2. CONTEXT（上下文）：我们正在开发一个 Web API 应用
3. TASK（任务）：请实现用户认证模块
4. FORMAT（格式）：使用 FastAPI + JWT，提供完整代码和注释
5. CONSTRAINTS（约束）：
   - 使用 async/await
   - 包含错误处理
   - 遵循 PEP 8 规范
```

### 常用技巧

| 技巧 | 说明 | 示例 |
|------|------|------|
| Few-shot | 提供输入输出示例 | 给出 2-3 个示例再提问 |
| Chain-of-Thought | 引导逐步推理 | "Let's think step by step" |
| Tree-of-Thought | 探索多条推理路径 | 生成多个方案再评估 |
| ReAct | 推理+行动循环 | 思考→行动→观察→再思考 |
| Role Prompting | 设定角色 | "你是一位资深架构师" |

### Prompt 模板库

- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
- [LangHub Prompts](https://smith.langchain.com/hub)
- [提示词工程指南](https://www.promptingguide.ai/zh)

---

## AI 开发框架

### LangChain

> 最流行的 LLM 应用开发框架

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_template(
    "用{language}解释{concept}给初学者"
)
model = ChatOpenAI(model="gpt-4")
output_parser = StrOutputParser()

chain = prompt | model | output_parser
result = chain.invoke({
    "language": "中文",
    "concept": "什么是 RAG"
})
```

- [LangChain 文档](https://python.langchain.com/)
- **核心组件**: Models、Prompts、Chains、Agents、Memory、Retrieval

### Semantic Kernel

> 微软出品的 .NET AI 编排框架

```csharp
using Microsoft.SemanticKernel;

var builder = Kernel.CreateBuilder();
builder.AddAzureOpenAIChatCompletion(
    deploymentName: "gpt-4",
    endpoint: "https://your-resource.openai.azure.com/",
    apiKey: "your-api-key"
);

var kernel = builder.Build();

var result = await kernel.InvokePromptAsync("用C#实现冒泡排序");
Console.WriteLine(result);
```

- [Semantic Kernel 文档](https://learn.microsoft.com/zh-cn/semantic-kernel/)
- **特点**: 原生 .NET 集成、支持编排模式、Auto Function Calling

### 其他框架

| 框架 | 语言 | 特点 |
|------|------|------|
| LlamaIndex | Python | 数据索引和 RAG 优化 |
| Haystack | Python | 端到端 NLP 管道 |
| Autogen | Python | 多 Agent 对话框架 |
| CrewAI | Python | 多 Agent 协作框架 |
| Dify | — | 可视化 LLM 应用开发平台 |

---

## RAG 检索增强生成

RAG（Retrieval-Augmented Generation）通过**检索外部知识库**来增强 LLM 的回答质量。

### 基本流程

```
用户查询 → 向量化 → 向量数据库检索 → 获取相关文档 → 构建增强 Prompt → LLM 生成回答
```

### 实现架构

```python
# 简易 RAG 实现
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter

# 1. 文档加载与分块
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)
chunks = text_splitter.split_documents(documents)

# 2. 向量化存储
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=OpenAIEmbeddings()
)

# 3. 检索与生成
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})
```

### 优化策略

| 策略 | 说明 |
|------|------|
| 文档分块策略 | 固定大小/语义分块/递归分块 |
| 混合检索 | 向量检索 + 关键词检索 |
| Reranking | 检索后重新排序 |
| HyDE | 通过假设文档增强检索 |
| 多轮检索 | 根据初步结果再次检索 |

---

## AI Agent

AI Agent 能够自主**规划、执行、观察、调整**来完成复杂任务。

### Agent 核心循环

```
用户目标 → LLM 规划 → 工具调用 → 观察结果 → 调整计划 → 完成
```

### 工具定义示例

```python
from langchain.tools import tool

@tool
def search_web(query: str) -> str:
    """搜索网络获取最新信息"""
    # 实现搜索逻辑
    return search_results

@tool
def calculate(expression: str) -> str:
    """执行数学计算"""
    return str(eval(expression))
```

### Agent 框架

| 框架 | 说明 |
|------|------|
| LangChain Agent | 多功能 Agent 框架 |
| AutoGPT | 自主任务执行 Agent |
| MetaGPT | 多角色协作 Agent（产品经理、架构师等） |
| Open Interpreter | 自然语言转代码执行 |
| smol-dev | 小型开发 Agent |

---

## 模型微调 (Fine-tuning)

### 微调方法

| 方法 | 说明 | 适用场景 |
|------|------|---------|
| Full Fine-tuning | 更新所有参数 | 数据充足、有算力 |
| LoRA | 低秩适配 | 资源有限、快速迭代 |
| QLoRA | 量化 LoRA | 单卡即可微调 |
| P-Tuning | 连续提示微调 | 少量数据适配 |
| RLHF | 人类反馈强化学习 | 对齐人类偏好 |

### 微调工具

- [Hugging Face Transformers](https://huggingface.co/docs/transformers/training)
- [Unsloth](https://unsloth.ai/) - 高效的 LoRA/QLoRA 训练
- [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) - 全流程微调框架
- [Axolotl](https://github.com/OpenAccess-AI-Collective/axolotl) - 灵活微调工具

---

## AI 编程助手

### 代码补全类

| 工具 | 说明 | 支持语言 |
|------|------|---------|
| GitHub Copilot | 业界标杆，强上下文理解 | 全语言 |
| CodeBuddy | 深度集成 IDE 的 AI 编程助手 | 全语言 |
| 通义灵码 | 阿里出品，中文支持优秀 | 全语言 |
| Cursor | AI-first 代码编辑器 | 全语言 |
| Codeium | 免费替代方案 | 全语言 |

### AI 开发全流程

| 阶段 | AI 工具辅助 | 说明 |
|------|------------|------|
| 需求分析 | ChatGPT/Claude | 生成 PRD、用户故事 |
| 架构设计 | AI 讨论 | 生成架构图、ER 图 |
| 编码 | Copilot/Cursor | 代码补全、生成、重构 |
| 测试 | AI 生成 | 自动生成单元测试 |
| 代码审查 | AI Review | 自动化 Code Review |
| 部署 | AI 辅助 | 生成 CI/CD 配置 |
| 运维 | AI 诊断 | 日志分析、异常排查 |

---

## 推荐资源

### 学习路线

1. **入门**: 学习 Prompt 工程 → 掌握 LLM API 调用
2. **进阶**: 学习 LangChain → 构建 RAG 应用
3. **高级**: 构建 Agent → 模型微调 → 部署上线

### 书籍

| 书名 | 适合人群 |
|------|---------|
| 《Prompt Engineering 指南》 | 初学者 |
| 《LangChain 实战》 | 进阶开发者 |
| 《Build a Large Language Model From Scratch》 | 高级开发者 |
| 《深度学习入门：基于 Python 的理论与实现》 | AI 原理学习 |

### GitHub 项目

- [openai-cookbook](https://github.com/openai/openai-cookbook) - OpenAI 示例
- [LangChain](https://github.com/langchain-ai/langchain) - LLM 应用框架
- [llama.cpp](https://github.com/ggerganov/llama.cpp) - 本地运行 LLM
- [local-rag-example](https://github.com/pionxzh/local-rag-example) - 本地 RAG 示例
- [ChatGPT-Next-Web](https://github.com/ChatGPTNextWeb/ChatGPT-Next-Web) - ChatGPT 跨平台客户端

### 课程

- [Stanford CS224n: NLP with Deep Learning](https://web.stanford.edu/class/cs224n/)
- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course)
- [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) - 与 LangChain、OpenAI 合作的短课程

---

[← 返回主目录](../../README.md)
