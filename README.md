# Project Wrap-Up

一个针对项目收尾阶段（Wrap-Up）的自动化协调工具/指令集，旨在提升仓库质量、确保发布合规并简化收尾流程。

## 🚀 核心功能

- **仓库清理与自检**：自动检查 Git 状态、未跟踪文件、冲突和暂存区。
- **多模式运行**：
  - **审慎模式 (Cautious Mode)**：仅执行低风险检查和清理，在提交、推送或发布前会请求人工确认。
  - **自动模式 (Automatic Mode)**：在校验通过且无风险异常时，自动完成收尾全流程。
- **发布路由 (Release Routing)**：
  - 自动识别项目类型（如 Android/Mobile 等）。
  - 根据项目约定自动生成发布日志（Changelog）或版本号更新建议。
- **合规性校验**：集成项目原生的验证命令（如 lint, test, build），确保交付质量。

## 📂 项目结构

- [SKILL.md](SKILL.md): 核心处理逻辑与策略定义。
- [agents/](agents/): 包含针对不同模型的适配配置（如 [openai.yaml](agents/openai.yaml)）。
- [references/](references/): 
  - [checklists.md](references/checklists.md): 涵盖通用仓库、移动端及 GitHub 公布的收尾检查清单。
  - [release-decision-table.md](references/release-decision-table.md): 针对不同场景的自动化处理决策表。

## 🛠️ 使用方法

当您觉得项目接近尾声，或需要进行结项/收官工作时，可以调用本项目：

1. **初始检查**：工具会首先扫描仓库状态，识别项目类型。
2. **选择模式**：根据风险偏好选择“审慎模式”或“自动模式”。
3. **执行收尾**：
   - 检查文档完整性（README, Changelog）。
   - 运行项目原生的测试及构建脚本。
   - 准备提交信息、PR 摘要或发布说明。

## 📖 适用场景

- **代码结项**：在完成功能开发后的最后整理。
- **发布准备**：在打 Tag 或创建 GitHub Release 之前的质量把关。
- **仓库迁移/归档**：在关闭仓库前的卫生清理。

---

*注意：本项目依赖于 Git 仓库环境，请确保在 Git 初始化后的项目目录中使用。*
