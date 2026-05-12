# Research - hello-agents 学习笔记

跟随 [hello-agents](https://github.com/datawhalechina/hello-agents)（《从零开始构建智能体》）教程的代码练习仓库。

## 环境

- Python 3.12+
- 依赖管理：[uv](https://github.com/astral-sh/uv)

## 快速开始

```bash
# 1. 创建虚拟环境
uv venv --python 3.12
.venv\Scripts\activate   # Windows

# 2. 配置 API Key
cp .env.example .env
# 编辑 .env 填入你的 LLM_API_KEY 等信息

# 3. 按章节安装依赖（hello-agents 各章节独立管理依赖）
uv pip install -r my-work/chapterX/requirements.txt
```

## 目录结构

```
my-work/
├── chapter4/    # 经典 Agent 范式：ReAct、Plan-and-Solve、Reflection
├── chapter7/    # 自建 Agent 框架 HelloAgents
└── ...          # 按 hello-agents 章节推进
```
