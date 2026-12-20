# 进展记录

## 2026-12-17 合并上游更新

- 目标：将 `cc004/autopcr` 的 6 个普通提交（PR #388、PR #390）合并到本地 `main`。
- 冲突文件：`autopcr/module/modulebase.py`。
- 处理方式：保留 fork 的 `ModuleResult.extra` / `Module.extra` 逻辑，同时合入上游的 `abort_message`、警告状态重置和中止信息记录逻辑。
- 验证：`python -m compileall -q autopcr` 通过；`git diff --check` 通过。
- 状态：合并内容已验证，未推送远端。

## 2026-12-20 合并上游 PR #393

- 目标：合并 `cc004/autopcr` 最新 7 个提交（6 个普通提交 + PR #393 合并提交）。
- 结果：无冲突，包含 JJC 图片与 ONNX 模型、依赖安全更新、资源下载兼容和任务时间修复。
- 验证：`python -m compileall -q autopcr` 通过；合并差异按 CRLF 行尾规则检查通过。
- 状态：已验证，未推送远端。
