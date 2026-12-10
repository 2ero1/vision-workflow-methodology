# vision-workflow-methodology

工业 2D 视觉项目的**全生命周期方法论 skill**——把"场景 → 先想什么 → 怎么做"的决策纪律写成 agent 可加载的参考资料，覆盖从图像算法选型到现场交付、软件架构到生产运维的完整链路。

## 这是什么

这不是代码库，是一套经过真实项目全栈验证的**工作纪律与决策规则**，供 AI agent（WorkBuddy / Claude / Codex 等支持 skill 机制的助手）在处理工业视觉任务时按需加载：

- **只写方法，不写数字**：所有判据给相对关系与思考顺序，不含可直接照搬的阈值——具体数字必须在目标条件下重新测得；
- **证据分层**：离线回放 < 隔离联调 < 已落盘程序核对 < 现场实机观察，结论只能站到对应证据层级上；
- **案例机制**：公开版不含任何项目案例库；使用方按同构方式为各项目自建案例库，机制见 SKILL.md。

## 内容结构

| 参考文件 | 覆盖场景 |
|---|---|
| `SKILL.md` | 总路由：症状表、处置顺序、完成标准、证据优先级 |
| `lifecycle.md` | 项目全生命周期 7 阶段流程与各阶段产物 |
| `judgement-and-geometry.md` | 几何前提确认、判据设计、单峰残差检验 |
| `diagnosis-playbook.md` | 症状 → 根因假设 → 处置的排障手册 |
| `measurement-timing-and-io.md` | 成像时间轴、IO 时序、物理输出极性 |
| `modbus-tcp.md` | Modbus TCP 主从实现与排障规范 |
| `template-matching-and-ground-truth.md` | 模板匹配、标注语义、真值分层 |
| `software-requirements.md` | 视觉软件通用行为要求（界面/通信/验收） |
| `software-framework.md` | 统一软件构造架构：四层契约、选型决策法、生产纪律、绞杀者迁移 |
| `project-delivery-layout.md` | 仓库工程组织与落地交付形态 |
| `contracts-and-gates.md` | 不可破坏契约与质量门 |
| `chinese-text-and-encoding.md` | Windows 中文编码实践（UTF-8/GBK/BOM） |
| `templates.md` | 任务模板 |

## 下载

三种方式任选其一：

| 方式 | 操作 | 适用场景 |
|---|---|---|
| **git clone（推荐）** | 见下方命令 | 可随时 `git pull` 获取更新 |
| **ZIP 包** | 本页右上角 `Code` → `Download ZIP`，解压后使用 | 机器上没有 git |
| **gh CLI** | `gh repo clone 2ero1/vision-workflow-methodology` | 已登录 GitHub CLI |

```bash
# WorkBuddy（Windows PowerShell）
git clone https://github.com/2ero1/vision-workflow-methodology.git "$env:USERPROFILE\.workbuddy\skills\2d-vision-project-lifecycle"

# WorkBuddy（macOS / Linux）
git clone https://github.com/2ero1/vision-workflow-methodology.git ~/.workbuddy/skills/2d-vision-project-lifecycle

# Claude Code / 其他 Anthropic Agent Skills 格式的 agent
git clone https://github.com/2ero1/vision-workflow-methodology.git ~/.claude/skills/2d-vision-project-lifecycle
```

> 克隆目标目录名建议与 skill 名（`2d-vision-project-lifecycle`，见 `SKILL.md` frontmatter）保持一致；目录名本身不影响识别，一致只是为了不混淆。

## 部署

纯 Markdown，零依赖，无需安装任何组件。唯一硬性要求：**`SKILL.md` 必须直接位于 skill 目录根部，`references/` 与它同层**——agent 只会从 `SKILL.md` 的 frontmatter（`name`/`description`）识别这个 skill，`references/` 按 `SKILL.md` 内的路由按需加载。

部署后的目录结构：

```text
<skills 目录>/
└── 2d-vision-project-lifecycle/
    ├── SKILL.md               # 入口：路由表、证据优先级、完成标准
    ├── agents/
    │   └── openai.yaml        # Codex 类 agent 的展示元数据（可选）
    └── references/            # 12 个参考文件，按需加载
```

**WorkBuddy** 两个落位任选：

| 级别 | 路径 | 适用 |
|---|---|---|
| 用户级（推荐） | `C:\Users\<用户名>\.workbuddy\skills\2d-vision-project-lifecycle\`（macOS/Linux 为 `~/.workbuddy/skills/…`） | 所有项目可用 |
| 项目级 | `<你的工作区>\.workbuddy\skills\2d-vision-project-lifecycle\` | 仅当前工作区可用 |

**其他 agent**（支持 Anthropic Agent Skills 格式，即读取 `SKILL.md` frontmatter 的均可）：放入该 agent 的 skills 目录即可，如 Claude Code 为 `~/.claude/skills/`。

**部署验证**：新开一个 agent 会话，让 agent 列出当前可用 skill（或直接在消息中 `@` 引用该 skill）——能看到 `2d-vision-project-lifecycle` 即部署成功；再给一个真实视觉任务，观察它是否按 `SKILL.md` 要求先复述目标、列证据再动手。

**更新**：git 方式进入目录执行 `git pull`；ZIP 方式重新下载覆盖（建议先删旧目录再解压）。版本号见 `SKILL.md` frontmatter 的 `metadata.version`。

**卸载**：直接删除 skill 目录，无残留、无注册表项。

## 设计原则

1. **可复用**：所有条目经真实项目（工业现场、多工位采集、算法迭代）验证，但只沉淀机制性规则；
2. **不绑项目**：不含任何项目的文件名、端口、版本号或实测数值；
3. **冲突可裁决**：参考文件之间、与用户冻结合同之间的优先级在 SKILL.md 中显式声明；
4. **可回流**：项目实战产生的机制性教训按固定流程回写，个案数值留在各项目本地。

## License

MIT
