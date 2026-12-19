<div align="center">

<sub><b>ARTIFACT HANDOFF</b></sub>

# Arctessel · 研发资产交接

**Arctessel · Cross-agent artifact handoffs**

换一个 Agent，接着同一份证据工作。<br>
*Separate agents. Continuous work.*

[交接 Handoff](#一次交接--one-handoff) · [概览 Overview](#概览--overview) · [功能 Features](#功能规划--planned-features)

</div>

## 一次交接 · One handoff

| 步骤 Step | 复核失败用例 Reviewing a failed test |
|---|---|
| 提交<br><sub>Submit</sub> | 执行方把失败日志、截图和跟踪文件关联到同一次运行和代码提交。<br><sub>The author links the failure log, screenshot and trace to the same run and commit.</sub> |
| 交接<br><sub>Hand off</sub> | 你把指向这批文件的交接提示词发给复核方，无需在设备间搬运压缩包。<br><sub>You send the reviewer a prompt that identifies the files, without moving an archive between devices.</sub> |
| 核验<br><sub>Verify</sub> | 复核方用自己的权限获取原件，逐个核对文件大小和 SHA-256 摘要。<br><sub>The reviewer uses their own access to fetch the originals and checks each file’s size and SHA-256 digest.</sub> |
| 回传<br><sub>Report back</sub> | 复核方引用跟踪文件中出错的那一步，发回复现方法和判断依据。<br><sub>The reviewer points to the failing step in the trace and sends back reproduction steps and supporting evidence.</sub> |

<sub>这是规划中的工作流程。文件校验通过后，复核方仍需判断测试为何失败。<br>This example illustrates the planned workflow. Once the files match, the reviewer still needs to determine why the test failed.</sub>

## 概览 · Overview

**项目正在开发中。** 这个仓库目前只提供项目介绍，尚未发布源码或安装包。

**Arctessel is in development.** This repository currently contains only the project overview. Source code and installers are not yet available.

当一个 Agent 修改代码、另一个 Agent 复核结果时，两边都需要知道日志对应哪次提交。Arctessel 的设计把代码版本、运行记录和原始文件固定在同一份交接清单里。修复后再次运行测试会生成新记录，复核方可以回看上一次失败的证据。

When one agent changes code and another reviews the result, both need to know which commit produced the logs. Arctessel is designed to tie the commit, run and original files together in a fixed handoff manifest. A test run after a fix gets its own record, so the reviewer can revisit the earlier failure.

| **2** | **3** | **4** |
|---|---|---|
| 交接方向<br><sub>Handoff directions</sub> | 接入方式<br><sub>Interfaces</sub> | 独立状态<br><sub>Separate states</sub> |

## 功能规划 · Planned features

| 功能 Feature | 用途 Purpose |
|---|---|
| 双向交接<br><sub>Two-way handoffs</sub> | 执行方交付原始文件，复核方回传结论和修复建议。<br><sub>Authors deliver original files. Reviewers return findings and suggested fixes.</sub> |
| 按需归档<br><sub>Selective archiving</sub> | 指定每次任务要交付的文件，发布前列出缺失项。<br><sub>Specify the files each task requires and see what is missing before publication.</sub> |
| 断点续传<br><sub>Resumable transfers</sub> | 网络中断后继续上传或下载，完成后核对整个文件。<br><sub>Resume an interrupted upload or download and verify the whole file afterward.</sub> |
| 状态追踪<br><sub>Status tracking</sub> | 分别查看发布、传输、完整性核验和独立复核的进度。<br><sub>Track publication, transfer, integrity checks and independent review separately.</sub> |
| 工具接入<br><sub>Tool access</sub> | 通过命令行、REST API 或 MCP 查询交接记录并按权限获取文件。<br><sub>Use the CLI, REST API or MCP to look up handoffs and retrieve authorized files.</sub> |
| 桌面与服务<br><sub>Desktop and service</sub> | 在 macOS 窗口和菜单栏查看交接，核心服务计划支持 macOS 和 Linux。<br><sub>Inspect handoffs in the macOS app and menu bar. The core service targets macOS and Linux.</sub> |

## 数据说明 · Data notes

核对日期为 2026-12-19。概览数字来自上表中的产品规划，统计交接方向、接入方式和独立状态。实际可用功能以未来的发布说明为准。

Reviewed on 2026-12-19. The overview counts the handoff directions, interfaces and separate states in the plan above. Future release notes will identify which features are available.
