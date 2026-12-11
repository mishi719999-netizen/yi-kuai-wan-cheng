# 一块完成

个人公益协作产品原型：把时间与技能组织成经过核验、使用方反馈和采用的成果。

- [在线体验](https://yi-kuai-wan-cheng-demo.pages.dev/)
- [个人主页](https://mishi719999-netizen.github.io/xiaying-lu-portfolio/)
- [设计说明](dist/方案说明.html)

## 可以体验什么

6 个领域、12 项示范任务，其中 4 条完整协作流程、8 项需求预览。

- 提出需要 → 机构澄清 → 本人确认公开摘要 → 生成任务
- 公众贡献 → 机构核验 → 使用方反馈 → 确认采用
- 草稿、返修、跳过、退出、版本记录与成果下载

所有任务与结果均为模拟数据；当前阶段为可运行原型，用户访谈和真实场景试用尚待开展。

## 运行

直接用浏览器打开 `dist/index.html`，或在仓库目录运行 `python3 -m http.server 8000 --directory dist`，访问 http://localhost:8000 。无需安装依赖。

进度存于当前浏览器的 localStorage，左侧导航可以重置。

## 设计与验证

以使用者参与定义、清晰的交付标准和可追踪的采用结果组织任务。后续通过成果质量、反馈回应情况与单份采用成果总工时检验机制。

## 个人工作与工具

卢夏莹独立完成需求假设、协作机制、交互状态、前端原型与文档；OpenAI Codex 辅助开发、调试与文档整理。HTML / CSS / JavaScript，无构建步骤。

界面使用 [Looseleaf](https://github.com/kevintngo/looseleaf) Ink，引擎和绘制配方遵循随附 [MIT 许可证](dist/Looseleaf-LICENSE.txt)。

## 发布

Cloudflare Pages 的发布目录为 `dist`。修改后可使用 `wrangler pages deploy dist --project-name yi-kuai-wan-cheng-demo --branch main`。
