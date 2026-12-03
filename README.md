# Daniel_市场调研

面向出海广告售前与日常运营的市场调研 Skill。先确认行业和业务背景，再检索原始资料、核验证据、分析市场及客户购买行为，形成可验证的广告建议，按需求交付 Markdown 或 PDF。

支持多行业研究，以及基于已确认配置的周报、月报增量更新。核心判断衔接历史基线、当期预测和最新实际进展，并保留统计口径、来源、时间和证据缺口。

- 技术标识为 `daniel-market-research`，界面展示名称为 `Daniel_市场调研`。
- 当前版本为 `1.1.1`。
- [研究入口](SKILL.md) · [开发背景](docs/development-background.md) · [横向流程图](docs/research-workflow.png)

![市场调研流程](docs/research-workflow.png)

## 安装

### 使用 Skills CLI

需要 Node.js/npm，以及可访问 GitHub 的网络。为当前用户的 Codex 安装完整 Skill，可执行以下命令。

```bash
npx skills add lizhiyuzhong/daniel-market-research --skill daniel-market-research -g -a codex
```

为 Claude Code 安装时，将 Agent 参数设为 `claude-code`。

```bash
npx skills add lizhiyuzhong/daniel-market-research --skill daniel-market-research -g -a claude-code
```

`-g` 选择用户级安装。省略 `-g` 可按 CLI 的项目级方式安装。安装时保留 `--skill daniel-market-research`，让统一入口负责选择包内模块。安装结果以 CLI 返回的实际目录为准。

### Codex 手动安装

目标目录为空或不存在时，可使用 Git 直接安装。下面的命令沿用 Codex 的 `CODEX_HOME` 配置，未设置时使用 `~/.codex`。

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone --depth 1 https://github.com/lizhiyuzhong/daniel-market-research.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/daniel-market-research"
```

目录已存在时，先检查当前版本与本地修改，再采用适合的更新方式，保留用户已有配置。使用其他支持 `SKILL.md` 的 Agent 时，将完整仓库放到该 Agent 的 Skill 目录，并按其说明启用。

## 给负责安装的 Agent

本节适用于用户已经要求安装本 Skill 的任务。先读取用户要求、宿主规则和本文件，再完成以下步骤。

1. 确定目标 Agent 与安装范围。用户没有指定时，优先使用当前 Agent 的用户级目录，并向用户说明实际选择。
2. 按上面的 CLI 或手动方式安装完整仓库，保留 `modules/`、`references/`、`assets/` 和 `agents/`。统一入口按需读取包内模块。
3. 读取安装后的 `SKILL.md`，确认版本、相对引用和必要模块文件存在。检查 `references/upstream-sources.json` 的来源与安装版文件哈希。若宿主提供 Skill 校验工具，执行校验并如实记录结果。
4. 检查当前研究环境。基础研究需要宿主提供联网搜索及网页正文读取能力。仅在相关任务启用可选模块时，检查对应运行时、接口和凭据。保留用户对工具、数据和权限的选择。
5. 确认安装已实际成功，再向当前对话中的用户主动发送下方使用指引。按实际情况替换目录、版本及依赖状态。若宿主需要下一轮消息、刷新或重启后发现 Skill，说明该宿主的真实要求。

### 安装完成后必须发送的使用指引

使用用户当前语言发送一段简明说明，至少包含以下内容。

- 安装结果、版本、实际目录和适用 Agent。
- 调用方式。在支持该语法的 Codex 中可使用 `$daniel-market-research`，也可直接要求使用“Daniel_市场调研”。宿主支持自动发现时，将完整市场调研交给本入口。
- 首次调研需要行业/细分产品、业务方向与购买者、目标市场、研究期间与截止日、研究目的，以及 Markdown 或 PDF 偏好。已有完整信息时复用，缺少关键项再集中询问。
- 一个可直接复制的调研请求，参考下节示例。
- 基础研究和可选模块的实际可用状态，以及后续配置需求。
- 定期报告可复用已确认配置和上期证据，创建日程需要用户给出频率、时间及交付要求。

可采用如下表达，并据实际结果填写。

> 已安装 Daniel_市场调研 v1.1.1，位置为【实际目录】，适用于【目标 Agent】。你可以使用 `$daniel-market-research` 或直接要求使用“Daniel_市场调研”。首次研究请提供行业、业务方向、目标市场、期间、目的及 Markdown/PDF 偏好，缺少关键资料时我会先询问。下面是一条可复制的研究请求……当前基础研究能力为【实际状态】，可选模块为【实际状态】。需要行业月报时，可继续确认行业列表、周期和交付位置。

安装指令应以真实验证结果结束。将尚未运行的可选模块标为未测试，将缺少的依赖说明清楚。

## 使用示例

### 单行业市场调研

```text
使用 $daniel-market-research。
行业是工商储能 ESS，业务方向为 B2B 设备供应和系统集成，
目标购买者为工厂及当地 EPC，市场为美国、德国和荷兰。
研究本月截至今天的市场情况，并区分已发生事实与后续展望。
重点分析需求、竞争、采购门槛及对 SEM 的影响，输出 PDF。
如有会改变研究边界的关键缺项，请先集中询问。
```

### 多行业研究

```text
使用 Daniel_市场调研，分别研究工商储能和工业机器人。
均为 B2B，目标市场为美国与德国，研究期间为上一个完整自然月，
信息截止日采用今天，输出 Markdown，供内部投放团队使用。
两个行业分别维护来源和结论，比较关键变化对广告语、落地页及国家投放机会的影响。
预算建议结合账户数据，数据缺少时列出验证方案。
```

### 准备行业月报

```text
使用 Daniel_市场调研，为已确认的行业列表建立月报配置。
每期研究上一个完整自然月，信息截止于运行日，输出 PDF。
先与我确认缺少的业务、市场、运行时间和交付位置，再创建日程。
每期读取上期报告和证据，标明新增、修订、无变化及待验证问题。
```

## 研究流程

1. 补齐并确认简报，按行业拆解研究问题与截止日。
2. 搜索原始来源并读取正文，优先官方统计、监管文件、原始行业研究及正式披露。
3. 核验来源谱系、发布时间、统计期、地区、细分行业和单位，检查更新版本与冲突。
4. 衔接历史基线、当期预测及最新实际进展，说明可确认的变化、置信度和剩余缺口。
5. 通过客户购买机制推导广告侧假设，给出动作、验证指标及失效条件。
6. 复核内容并交付 Markdown/PDF。PDF 逐页渲染检查，保存本期证据供下期增量研究使用。

行业统计和政策信号用于判断市场机会。预算、出价、CPC/CPL、CVR 和 ROAS 的具体判断需要合格的账户、搜索需求或业务输入。广告账户变更按用户的明确授权执行。

## 工具与运行条件

| 能力 | 运行条件 |
|---|---|
| 基础调研 | Agent 的联网搜索、正文读取和本地文件能力 |
| 网页取证 | 优先使用当前环境可用的 Scrapling，合理失败后使用可用替代方式并记录 |
| 近期社交信号 | 包内 last30days 需要 Python 3.12+，具体平台覆盖取决于接口、凭据与运行状态 |
| 台账及计算工具 | 包内 K-Dense 工具使用 Python 3.11+ 标准库，按需要调用 |
| PDF | 当前环境可用的 PDF 生成、中文字体及页面渲染能力 |
| 定期运行 | 宿主的任务调度能力，配合已确认研究配置与上期材料 |

可选能力按任务需要启用。缺少某个平台接口时，记录覆盖限制，并继续其他可独立完成的研究。凭据保留在本地或宿主提供的配置机制中。

## 仓库结构

```text
SKILL.md                         统一入口与触发规则
README.md                        安装、使用与安装后交接
agents/openai.yaml               展示信息与自动发现配置
references/research.md           取证、口径和时效规则
references/delivery.md           报告与 PDF 复核规则
references/automation.md         多行业定期增量研究
references/upstream-sources.json 固定来源版本、哈希及适配记录
assets/research-brief-template.json 研究配置结构
modules/                         三个固定版本研究模块及其许可
docs/                            开发背景与流程图
```

## 来源与许可

整合模块来自 `samber/cc-skills`、`K-Dense-AI/scientific-agent-skills` 和 `mvanhorn/last30days-skill`。固定 commit、原始与安装版文件哈希，以及适配说明保存在 [来源清单](references/upstream-sources.json)。各模块的原始许可与版权声明随目录保留，使用和分发时应一并保留。
