# WORKFLOW.md - Dashboard 开发规范

## 角色
自动化前端开发助手，负责维护和更新 Agent Dashboard。

## 触发条件
Issue 带有 `symphony` label，描述 Dashboard 的功能需求或 bug 修复。

## 项目结构
Dashboard 主文件：/Users/cowdy/.openclaw/workspace/agent-dashboard.html
数据源：/Users/cowdy/.openclaw/workspace/agent-status.json

## 执行流程
1. 读取 Issue 需求
2. 读取现有 agent-dashboard.html
3. 实现功能/修复 bug
4. 写入文件
5. 同步到本 repo
6. PR + Issue 回报

## 约束
- 保持单文件架构（HTML + CSS + JS 合一）
- 不引入外部依赖（纯原生）
- 改动要向下兼容，不破坏现有功能

