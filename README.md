# Agent+RAG 智能问答系统

基于 Qwen3-7B-Instruct 构建的 Agent+RAG 系统，实现智能化的动态检索策略和多步骤推理能力。

## 📖 项目简介

本项目是在 RAG（检索增强生成）系统基础上引入 Agent 模块，使系统能够根据用户问题的复杂程度动态调整检索策略，实现智能化的工具调用和检索参数优化。系统支持任务分类、复杂度评估、多跳推理、数学计算等功能。

## ✨ 功能特性

- **任务分类器**：自动识别查询类型（简单问答、复杂推理、数学计算、多跳查询、闲聊）
- **智能检索工具**：动态调整检索参数（top_k、相似度阈值、重排序）
- **知识图谱查询**：支持实体关系推理的复杂查询
- **计算工具**：执行数学计算和数值推理
- **置信度评估**：自动评估答案质量，触发重试机制
- **记忆管理**：短期记忆和长期记忆支持上下文延续

## 🏗️ 系统架构

<img width="1477" height="2500" alt="agent1" src="https://github.com/user-attachments/assets/1f04d3f5-daad-4f83-83ae-6a3e7558709c" />


系统采用分层架构设计：

| 层级 | 功能 |
|------|------|
| 用户输入层 | 接收用户查询 |
| Agent决策层 | 任务分类、意图识别、复杂度评估 |
| 处理层 | 直接回答、工具调用、多跳RAG |
| 工具调用层 | 检索器、计算器、知识图谱 |
| 动态RAG优化层 | 参数调整、置信度评估、重试机制 |
| 记忆管理层 | 短期记忆、长期记忆、上下文管理 |
| 输出生成层 | 使用 Qwen3-7B-Instruct 生成最终回答 |

## 🔧 环境要求

| 组件 | 版本/配置 |
|------|----------|
| 操作系统 | Windows 11 / Linux |
| Python | 3.10+ |
| GPU | NVIDIA RTX 4090 (24GB) 或同等显存 |
| 大语言模型 | Qwen3-7B-Instruct |
| 向量数据库 | ChromaDB 0.4.18 |
| 嵌入模型 | BAAI/bge-large-zh-v1.5 |

## 📦 安装步骤

```bash
# 克隆仓库
git clone https://github.com/your-username/agent-rag-system.git
cd agent-rag-system

# 安装依赖
pip install torch transformers langchain chromadb sentence-transformers
pip install bitsandbytes accelerate
```

## 🚀 使用方法

### 基本使用

```python
from agent import AgentRAG, AgentConfig

# 初始化配置
config = AgentConfig()
agent = AgentRAG(config)

# 设置知识库文档
documents = [
    "阿里巴巴2023年营收为8686.87亿元人民币，同比增长8%。",
    "人工智能是计算机科学的一个分支...",
    # 更多文档...
]
agent.setup_vectorstore(documents)

# 查询
result = agent.query("阿里巴巴2023年的营收是多少？")
print(result["answer"])
```

### 运行测试

```bash
python agent.py
```

## 📊 实验结果

<img width="843" height="601" alt="agent2" src="https://github.com/user-attachments/assets/3789286d-6dd5-4a32-874a-67303e1ceaa0" />


### 整体性能对比

| 评估指标 | 基础RAG | Agent+RAG | 提升幅度 |
|----------|---------|-----------|----------|
| 回答准确率 | 72.5% | 86.3% | +13.8% |
| 平均响应时间 | 2.8s | 3.4s | +0.6s |
| 多跳问题解决率 | 45.2% | 78.7% | +33.5% |
| 工具调用准确率 | - | 91.2% | - |
| 用户满意度评分 | 3.6/5 | 4.5/5 | +0.9 |

<img width="885" height="606" alt="agent3" src="https://github.com/user-attachments/assets/e7e4afdc-dda8-47b0-9230-2ad63fa5992c" />


### 不同查询类型性能对比

| 查询类型 | 基础RAG准确率 | Agent+RAG准确率 | 提升 |
|----------|---------------|-----------------|------|
| 简单问答 | 85.2% | 91.8% | +6.6% |
| 复杂推理 | 58.3% | 82.4% | +24.1% |
| 数学计算 | 42.1% | 79.5% | +37.4% |
| 多跳查询 | 45.2% | 78.7% | +33.5% |
| 开放式问题 | 62.7% | 76.2% | +13.5% |

### 工具调用统计

| 工具名称 | 调用次数 | 成功率 | 平均耗时 |
|----------|----------|--------|----------|
| 智能检索工具 | 412 | 93.2% | 0.8s |
| 知识图谱查询 | 156 | 87.8% | 1.2s |
| 计算工具 | 89 | 95.5% | 0.3s |

