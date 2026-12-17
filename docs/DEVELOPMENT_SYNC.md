# JobHunter 开发协作文档

本文档用于同事和 Agent 在同一个仓库中同步进度。每个 Agent 开始工作前先读本文档、`CLAUDE.md`、`CONTRIBUTING.md` 以及相关模块文档。

## 1. 仓库与运行方式

- 仓库路径：`/Users/quantong/Documents/1_Vibe Coding Project_AI编程项目/20261217-JobHunter-职位猎人`
- Git 远程：`https://github.com/quantong1990/JobHunter.git`
- 后端：Python 3.10+，入口为 `src/bosshunter/`。
- 前端：`src/bosshunter/web/frontend/`，React、TypeScript、Vite。
- Web 页面默认地址：`http://127.0.0.1:8686`。
- 浏览器运行时默认由本机 Node.js 进程连接独立 Chrome 调试窗口。

常用命令：

```bash
cd "/Users/quantong/Documents/1_Vibe Coding Project_AI编程项目/20261217-JobHunter-职位猎人"

# Python 环境
python3 -m venv .venv
source .venv/bin/activate
pip install -e .

# 前端依赖、构建和测试
npm --prefix src/bosshunter/web/frontend ci
npm --prefix src/bosshunter/web/frontend run build
npm --prefix src/bosshunter/web/frontend test

# 后端测试
pytest
```

本机配置、简历、API Key、数据库、运行日志和 `node_modules` 不应提交。先用 `git status --short` 检查。

## 2. 模块边界

| 模块 | 主要位置 | 负责内容 |
| --- | --- | --- |
| CLI | `src/bosshunter/main.py` | 命令行入口、web、connect、run、状态检查 |
| 配置 | `src/bosshunter/config.py`、`src/bosshunter/web/config_schema.json` | 默认配置、校验、凭据分离和配置保存 |
| Web 后端 | `src/bosshunter/web/server.py`、`src/bosshunter/web/tasks.py` | API、页面服务、任务启动和状态查询 |
| 采集 | `src/bosshunter/collection/`、`src/bosshunter/scraper/` | 平台采集、串行编排、去重和采集进度 |
| AI | `src/bosshunter/ai/` | 预筛、评分、招呼语、简历处理和 AI 凭据 |
| 浏览器 | `src/bosshunter/browser/` | CDP、运行时、页面目标、连接诊断和所有权 |
| 发送与监测 | `src/bosshunter/executor/` | BOSS 低频发送、回复监测和失败处理 |
| 前端页面 | `src/bosshunter/web/frontend/src/pages/` | 工作台、岗位池、监测执行、配置 |
| 前端组件 | `src/bosshunter/web/frontend/src/components/` | 采集、评分、任务、简历和配置组件 |
| 测试 | `tests/`、前端各模块 `*.test.tsx` | 后端接口、采集、风险边界和页面行为 |

修改 API 时，同时检查前端调用、类型、错误提示和现有测试。修改配置字段时，同时检查默认值、配置 schema、迁移逻辑、脱敏和文档。

## 3. Agent 开工前同步格式

本仓库的实际记录载体是 [`docs/SYNC_LOG.md`](SYNC_LOG.md)：开工前先读它的最新记录，开工和完工都在其中**追加**条目，不要改写他人记录。

每个任务开始时，在协作平台或任务记录中填写：

```text
任务：一句话说明要完成的行为
范围：要修改的文件或模块
不改：明确排除的模块、平台或数据
当前状态：未开始 / 进行中 / 等待验证 / 已完成 / 阻塞
验证方式：准备执行的测试、命令或手动检查
依赖：需要其他 Agent、用户或外部平台提供的内容
```

不要只写“处理中”。范围和验证方式必须可让下一个 Agent 接手。

## 4. 完成任务时同步格式

```text
任务：
状态：已完成 / 部分完成 / 阻塞
完成内容：列出实际改变的行为
文件：列出修改文件和关键函数或页面
验证：列出已运行的命令及结果
未完成：列出剩余问题和复现方式
风险：是否涉及真实平台、AI 费用、隐私数据或投递发送
下一步：给接手 Agent 的一条明确动作
```

如果测试失败，记录第一个真实错误、触发命令和是否为环境问题。不要用跳过测试代替修复，也不要把失败测试改成通过而不说明行为变化。

## 5. 并行开发规则

- 一个 Agent 负责一个清晰边界，避免同时修改同一个核心函数。
- 修改共享配置、数据库 schema、任务状态协议或浏览器运行时前，先在同步记录中标记“高冲突”。
- 前端和后端需要配合时，先写明 API 请求、响应字段、错误状态和兼容策略。
- Agent 只提交自己负责的文件。发现他人未提交改动时，先保留并在同步记录中说明。
- 不要提交 `config.yaml`、凭据文件、个人简历、数据库、日志、浏览器用户目录或生成的打包产物。
- 不要使用真实招聘平台做未经确认的投递测试。采集测试也应保持低频并使用专用浏览器。

## 6. 提交前检查清单

- [ ] `git diff` 只包含本任务相关改动。
- [ ] 没有 API Key、Cookie、简历正文、真实对话或个人联系方式。
- [ ] 后端改动已运行相关 `pytest`。
- [ ] 前端改动已运行 `npm --prefix src/bosshunter/web/frontend test`，需要时重新 `run build`。
- [ ] 配置或 API 改动已更新对应文档和测试。
- [ ] 真实投递仍需要人工确认，平台安全信号仍会停止任务。
- [ ] 在同步记录中写明验证结果、剩余风险和下一步。

## 7. 推荐的状态标签

- `todo`：已拆分但未开始。
- `doing`：正在修改或验证。
- `review`：代码完成，等待同事检查。
- `blocked`：缺少依赖、权限或明确决策。
- `done`：验证完成并已同步结果。

状态变化要带时间、负责人和下一步。示例：

```text
[2026-12-17 22:30] @agent-a  doing → review
完成 BOSS 采集错误提示，修改 server.py 和 DashboardPage.tsx。
已运行后端相关测试与前端测试，均通过。
下一步：@agent-b 检查验证码停止场景和中文提示。
```
