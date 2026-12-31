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
- 状态：已验证并推送远端。

## 2026-12-24 合并上游 PR #394

- 目标：合并 `cc004/autopcr` 的 2 个提交（普通提交 + PR #394 合并提交）。
- 结果：无冲突，在 `autosweep.py` 新增优衣（新年）、日和莉（新年）、怜（新年）的专一 SP 碎片来源。
- 验证：`python -m compileall -q autopcr` 通过；合并差异按 CRLF 行尾规则检查通过。
- 状态：已验证并推送远端。

## 2026-12-28 合并上游 PR #395

- 目标：合并 `cc004/autopcr` 的 2 个提交（普通提交 + PR #395 合并提交）。
- 结果：无冲突，在 `autosweep.py` 新增矛依未（新年）、似似花（新年）的专二纯净碎片备战。
- 验证：`python -m compileall -q autopcr` 通过；合并差异按 CRLF 行尾规则检查通过。
- 状态：已验证并推送远端。

## 2026-12-31 合并上游 PR #400

- 目标：合并 `cc004/autopcr` 的 2 个提交（12.6.1 协议与数据库模型更新 + PR #400 合并提交）。
- 结果：无冲突，更新协议模型、数据库结构、Pydantic 1/2 兼容层，并新增 `tests/test_models.py`。
- 验证：按要求未运行本地测试；已人工审查关键差异，合并差异按 CRLF 行尾规则检查通过。
- 状态：已检查，准备推送远端。
