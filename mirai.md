## 自构建

oss:自构建
- What:
  - 自维护 fork：[laaaaaaaaaxxxx/clawgod](https://github.com/laaaaaaaaaxxxx/clawgod)。
- status:
  - 2026-10-19 本地源码已改造；未提交、推送或部署。
  - 2026-10-21 `custom` 已提交并推送，本地与远端一致；未部署。

oss:分支
- What:
  - 镜像分支为 `main`，补丁分支为 `custom`。
- Why:
  - 将上游基线与自维护补丁分开管理。
- Rules:
  - 先建立并切入补丁分支，再修改补丁。
  - 补丁只在 `custom` 上维护，`main` 保留上游基线。
- must never:
  - 禁止执行 `main` 工作树中的 ClawGod 代码，以及从 `main` 导出或构建的脚本、产物——复制、改名、换目录或在 `custom` 下调用均不例外。

ClawGod:运行规范
- Rules:
  - ClawGod 操作前必须先了解 GitHub 仓库项目代码，禁止盲目执行。
  - 每次操作仅使用人类当次授权，授权用完即止。
  - 补丁完成后必须卸载 ClawGod。

---

## 补丁

ClawGod:后台自动运行
- What:
  - 本地 fork 已删除启动更新检查、自动下载/更新/重新修补、配置迁移、内嵌代理自启动及 Actions/自动 hook 安装入口。
- must never:
  - 不允许任何后台自动化
  - 不允许 自动化运行

ClawGod:显式修补目标
- What:
  - 安装、提取、后处理、修补和卸载只接受显式绝对路径目标与独立输出目录，不再自动定位 Claude CLI。

ClawGod:官方 CLI 隔离
- What:
  - 工具入口只接受命名为 `claude-bridge-tests` 或 `claude-bridge-kiro` 的独立 copy 根目录，拒绝官方路径、符号链接/目录重定向及硬链接，无强制绕过入口。
- Rules:
  - 启动、测试、修补和覆盖仅限人类当次显式指定的独立 fork/copy CLI。
  - 官方 Claude CLI 的启动、测试、修补和覆盖必须在代码入口被拒绝。
  - 不允许经自动定位、符号链接、硬链接或回退调用绕过官方 CLI 隔离。

ClawGod:补丁工具移除
- What:
  - 离线修补成功后输出中不保留安装器、提取器、补丁器或重新修补工具；不写全局 launcher、不修改 PATH、不启动目标 CLI。
