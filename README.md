# Codebase Learning

An Agent Skill for evidence-backed codebase learning. 面向开发者的架构发现、前后端源码精读、跨仓库追踪和调试实验工具。

## 安装
将整个仓库克隆到 Agent 支持的 Skill 目录（任选一种）：
```bash
# Codex
git clone https://github.com/jyc-work/codebase-learning.git .agents/skills/codebase-learning
# Claude Code
git clone https://github.com/jyc-work/codebase-learning.git .claude/skills/codebase-learning
```
具体目录以宿主版本为准。不支持 Skill 的 Agent 可直接读取 SKILL.md。

## 模式
`overview` 架构；`backend` 后端；`frontend` 前端；`feature` 功能；`cross-stack` 全栈；`debug` 排障；`update` 增量；`quiz` 自测；`full` 完整学习。

示例：使用 codebase-learning cross-stack，追踪列表查询功能，从页面到 API、服务与数据库，提供源码证据、时序图和自测题。

默认只读、对话输出。经授权可写入独立学习目录。无额外脚本、依赖或外部索引服务；宿主 Agent 的模型传输仍须获得授权。不要公开内部源码或学习结果。

## 状态
v1.0.0 初始规则版本，尚未在具体 Agent 或真实企业仓库中运行验证。独立实现，未复制第三方源码。

## License
MIT
