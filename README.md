# Whale Mate · 多学科 AI 伴学刷题平台

**A 100% Python (Tkinter/ttk) offline desktop quiz platform** — Duolingo-style daily practice, configurable question banks, a guided AI tutor (Big Whale AI), a gamified AI Battle mode, mistake book & learning history with CSV/PDF export, and a full multi-role account/question-bank management system.

> INT6181 *Applied Programming with Python* 课程项目 · **Core Developer: YUAN YINGCONG ([@s1172963](https://github.com/s1172963))**

## 🎁 最终成品 / Final Deliverable

- **Windows 成品包（开箱即用）**：[Releases · WhaleMate_v1.0_Windows.zip](https://github.com/s1172963/whale-mate/releases/tag/v1.0) — 解压后进入 `WhaleMateEXE` 双击 `WhaleMate.exe` 即可运行（无需安装 Python）。
- **演示视频**：Release 附件 `whale-mate-opening-demo.mp4`。
- **设计汇报 PPT**：[`docs/WhaleMate_Project_Design_Final_EN.pptx`](docs/WhaleMate_Project_Design_Final_EN.pptx)
- **体验账号**：管理员 `admin` / `whaleme123`；普通用户 `demo` / `demo1234`（或直接以游客登录）。
- **AI 功能**：Big Whale AI 助教 / AI 对战需在应用「设置」里填入你自己的大模型 API Key（支持 DeepSeek 兼容接口）；不配置也可以正常刷题、错题本、学习历史与题库管理。

## 📸 界面预览

| 首页 Home | 登录页 Login |
| --- | --- |
| ![home](docs/screenshots/slide03.png) | ![login](docs/screenshots/slide05.png) |
| **答题与 AI 伴学 Quiz & AI Tutor** | **错题本 Mistake Book** |
| ![quiz](docs/screenshots/slide08.png) | ![mistakes](docs/screenshots/slide10.png) |
| **学习历史 Learning History** | **题库管理 Question Bank** |
| ![history](docs/screenshots/slide12.png) | ![bank](docs/screenshots/slide14.png) |
| **AI 对战 AI Battle** | **用户与权限管理 User Management** |
| ![battle](docs/screenshots/slide16.png) | ![users](docs/screenshots/slide18.png) |

## ✨ 核心功能

- **可自由配置的题库**：英语 / 数学 / 科学三科共 60 道示例题 + 程序化生成题图；支持个人题库与公共题库，支持 JSON/CSV 导入与二次校验。
- **每日答题（Duolingo 式）**：连续学习 streak、今日目标、快速开始；答题配置（题库 / 标题 / 难度 / 限时 / 题量）五步可选。
- **Big Whale AI 引导式助教**：首次提问不直接给答案而是分步引导，再次追问才给完整解答；答对 / 答错均给出鼓励反馈。
- **AI 对战（创新点）**：将 AI 从助手升级为对手，可设学科、AI 难度、题量、初始 HP；AI 输出思考过程，模拟同学与你同场答题，以游戏化学习提升趣味性。
- **错题本 & 导出**：错题自动收录，支持重做全部错题、逐题看解析、单题重练；支持导出 CSV / PDF。
- **学习历史 & 导出**：整体统计 + 每条学习记录，可点赞、写学习笔记；页面顶部一键导出学习历史。
- **题库管理与权限体系**：题干 / 选项 CRUD、唯一 ID、模板导入、图片导入；管理员 / 普通用户 / 游客三级权限，PBKDF2 密码哈希，管理员可管理用户与公共题库。
- **界面与本地化**：浅色 / 深色主题、中英文切换、界面尺寸可调。

## 🏗 技术架构

- **100% Python 标准库**：Tkinter/ttk 桌面 GUI + JSON 持久化，无第三方运行依赖。
- **分层设计**：`models`（数据校验 / 计分）· `storage`（`JsonStore` 原子写入）· `repositories`（题库 / 进度仓储）· `services`（抽题 / 判题 / 错题 / 成绩）· `auth`（PBKDF2 账户与 RBAC）· `i18n` · GUI 模块。
- **账户安全**：PBKDF2-HMAC-SHA256（600,000 次迭代 + 随机盐），账户 UUID 隔离学习进度。
- **测试与质量**：`unittest` 测试套件（业务、存储、i18n 及真实 Tk 控件集成测试）+ Ruff 静态检查。
- **国际化**：中文消息键 + `locales/en.json` 语言目录，占位符一致性由自动化测试覆盖。

## 🚀 从源码运行

要求 Python 3.10+（含 Tcl/Tk）。实测 Windows / Python 3.13.9 / Tk 8.6，无需 `pip install`：

```powershell
python main.py
# 或
python -m learning_platform
```

## 🌿 分支说明

| 分支 | 说明 |
| --- | --- |
| `final-modified`（默认 / 推荐） | **最终交付版本**源码（由核心开发者 YUAN YINGCONG 交付） |
| `main` | 小组 v1.2 基础版本（另一位开发者 Scott Wu 搭建） |

## 👥 团队与贡献 / Team & Contributions

- **核心开发者 · 最终版本负责人 — YUAN YINGCONG（GitHub: [@s1172963](https://github.com/s1172963)）**
  - 设计并交付 `final-modified` 最终版本（commit `9433c61`，作者 `s1172963`），是最终交付版本的主要实现者：
  - **UI/UX 全面升级**：界面动效系统（`learning_platform/motion.py`）、设计令牌（`learning_platform/ui_tokens.py`）、可复用控件库（`learning_platform/widgets.py`）；重构主界面 `gui.py`、完善中英文本地化 `i18n.py` / `locales/en.json`、增强 `services.py`。
  - **题库内容与视觉素材**：设计并程序化生成 60 张题目配图与三科主题图（`scripts/generate_question_art.py`、`scripts/make_placeholders.py`），同步更新 `data/questions/*.json`。
  - **设计与开发文档**：撰写 `DESIGN.md`、`docs/IMAGE_MATCHING.md`。
  - **质量保障与验证**：扩展维护 `tests/test_extensions.py`、`tests/test_gui.py`、`tests/test_roles_and_language.py`，编写端到端对战 / 多轮试玩脚本对原始版与修改版做比对验证。
- **联合开发者 — Scott Wu（GitHub: s1176962）**：小组基础版本 v1.2（`main` 分支）。
- 说明：本项目为 INT6181 课程小组作业；原始小组仓库为 `s1176962-ai/INT6181GroupAssessment`，本仓库为其镜像并包含最终交付的 `final-modified` 分支。

## 📁 项目结构（节选）

```text
main.py                       # 应用入口
learning_platform/
  gui.py / motion.py / ui_tokens.py / widgets.py   # 主界面、动效系统、设计令牌、控件库
  auth.py / storage.py / repositories.py / services.py  # 账户权限、原子存储、仓储、业务服务
  ai_assistant.py / battle_ui.py / editor_ui.py / user_ui.py  # AI 助教、对战、题库管理、用户管理
  i18n.py / locales/          # 中英文本地化
data/questions/*.json         # 英语 / 数学 / 科学题库
assets/images/                # 题目配图与学科主题图
scripts/                      # 题图与占位图生成脚本
docs/                         # 设计文档、设计汇报 PPT、界面截图
tests/                        # unittest 测试（业务 / 存储 / i18n / GUI 集成）
```

## 许可与用途

本仓库为课程项目与作品展示用途；AI 形象（Big Whale AI）仅用于课程作业，不用于商业用途，如涉侵权将替换。
