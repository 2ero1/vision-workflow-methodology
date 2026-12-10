# vision-workflow-methodology

[![version](https://img.shields.io/badge/version-2026.12.10.2-blue)](../../releases/latest) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![skill format](https://img.shields.io/badge/format-Agent%20Skills-orange)](SKILL.md)

工业 2D 视觉项目的**全生命周期方法论 skill**——把"场景 → 先想什么 → 怎么做"的决策纪律写成 agent 可加载的参考资料，覆盖从图像算法选型到现场交付、软件架构到生产运维的完整链路。

## 这是什么

这不是代码库，是一套经过真实项目全栈验证的**工作纪律与决策规则**，供 AI agent（WorkBuddy / Claude Code / Codex 等支持 skill 机制的助手）在处理工业视觉任务时按需加载：

- **只写方法，不写数字**：所有判据给相对关系与思考顺序，不含可直接照搬的阈值——具体数字必须在目标条件下重新测得；
- **证据分层**：离线回放 < 隔离联调 < 已落盘程序核对 < 现场实机观察，结论只能站到对应证据层级上；
- **案例机制**：公开版不含任何项目案例库；使用方按同构方式为各项目自建案例库，机制见 SKILL.md。

## 它解决什么问题

这类项目反复踩的坑，大多是**流程纪律问题**而非单点算法问题。本 skill 针对的典型症状：

| 症状 | skill 给出的处置方向 |
|---|---|
| 改了算法或配置，现场行为却没变 | 身份核对：以进程内实际加载对象为准，不凭配置文件或版本文件认定 |
| 验收时全 OK，换批次 / 换亮度后误判飙升 | 亮度鲁棒性作为**独立验收维度**，阈值按最不利亮度条件的两类分布取中点 |
| 某次调参成功，搬到新项目就失效 | 案例数值不是规则：绝对量换相对量（相对噪声 σ、相对对象尺度），新系统重新标定 |
| "圆画大了一圈""圆心漂移""分层工件拟合不稳" | 几何拟合前提确认与单峰残差检验，先验前提再调参数 |
| 现场超时，第一反应是加大超时阈值 | 超时先分段定位（采图 / 前向 / 后处理 / 回写），延长阈值不算根因修复 |
| 升级后配置丢失、卸载删数据、想回滚无门 | 覆盖升级契约：拥有清单替换、数据根保留、失败回滚、卸载保护 |
| 结果"发送成功"但 PLC 就是没收到 | 结果送达分五级：本机监听 → 收到请求 → 本地写成功 → 主站实际读到 → 连续生产恢复 |
| 检测图中文乱码、问号、方块 | 区分字符编码损坏与绘图器字体不支持，两种病的药完全不同 |
| 反复"提高超时、降低阈值、重启全部" | TOC 清晰思考：实体含糊、因果存在性、原因充分性、替代原因、反例、预测兑现 |

## 工作机制（agent 怎么用这个 skill）

1. **症状路由**：`SKILL.md` 维护一张"症状 → 参考文件"路由表，agent 按当前任务只加载需要的那一两份参考，而不是全文塞进上下文；路由只定"优先读哪份"，不定"只能读哪份"。
2. **证据优先级**：六层证据链裁决——进程实况 > 部署目录实载 > 源码与产物 > 已验证对话 > 维护文档 > 旧记录；"文件已替换但进程未重启"只能说"已落盘，未生效"。
3. **决策上报三态**：按合同执行 / 给选项让你选 / 自定并汇报；不可逆操作、合同级分叉、歧义未解三种情况**必问**。
4. **完成标准**：任务结果分"已验证 / 部分验证 / 未验证"，用与风险相称的验证门收尾。
5. **通用纪律兜底**：冻结需求合同、先测完整样本集再调参、算法改动必须同时通过目标失败样本和历史正确样本、提速放在全流程闭环之后。

## 内容结构

| 参考文件 | 职责 | 典型触发场景 |
|---|---|---|
| `SKILL.md` | 总路由：症状表、处置顺序、完成标准、证据优先级 | 每次任务的入口 |
| `lifecycle.md` | 项目全生命周期 7 阶段流程与各阶段产物 | 规划或新建产品 |
| `judgement-and-geometry.md` | 几何前提确认、判据设计、单峰残差检验 | 灰度/颜色环带判据、圆拟合异常、亮度鲁棒性、节拍优化 |
| `diagnosis-playbook.md` | 症状 → 根因假设 → 处置的排障手册 | 诊断链路、算法、安装或现场异常 |
| `measurement-timing-and-io.md` | 成像时间轴、IO 时序、物理输出极性 | 成像时刻、定时制动、重复触发、电气极性 |
| `modbus-tcp.md` | Modbus TCP 主从实现与排障规范 | **强制路由**：任何 Modbus TCP 新建/修改/排障，先读它再冻结通信合同 |
| `template-matching-and-ground-truth.md` | 模板匹配、标注语义、真值分层 | 模板取舍、标注粗细不生效、换工件跳变、正确候选被拒 |
| `software-requirements.md` | 视觉软件通用行为要求（界面/通信/验收） | 新建或重构检测软件界面、通信设计、验收工作流 |
| `software-framework.md` | 统一软件构造架构：四层契约、技术选型决策法、生产纪律、绞杀者迁移 | 设计软件代码结构、技术栈决策、配置路径管理、老系统迁移 |
| `project-delivery-layout.md` | 仓库工程组织与落地交付形态 | 新建软件、整理项目、打包或覆盖升级 |
| `contracts-and-gates.md` | 不可破坏契约与质量门 | 设计 PLC、模型、目录、版本、验收或发布规则 |
| `chinese-text-and-encoding.md` | Windows 中文编码实践（UTF-8/GBK/BOM） | 源码、日志、安装脚本或检测图乱码 |
| `templates.md` | 任务模板 | 输出需求书、实验记录、验收报告、现场交接或复盘 |

> 仓库共 13 份方法论文件（`SKILL.md` + 12 个 references）；`agents/openai.yaml` 为 Codex 类 agent 的展示元数据，非必需。

## 快速开始（30 秒版）

```bash
# WorkBuddy（Windows PowerShell）
git clone https://github.com/2ero1/vision-workflow-methodology.git "$env:USERPROFILE\.workbuddy\skills\2d-vision-project-lifecycle"
```

新开一个 agent 会话，`@` 引用该 skill 或直接给它一个视觉任务即可。

## 下载

四种方式任选其一：

| 方式 | 操作 | 适用场景 |
|---|---|---|
| **Release 附件（最省心）** | 到 [Releases](../../releases/latest) 下载 `2d-vision-project-lifecycle-<版本>.zip`，解压即得正确目录名 | 只想要一份，不想碰 git |
| **git clone（推荐）** | 见下方命令 | 可随时 `git pull` 获取更新 |
| **ZIP 包** | 本页右上角 `Code` → `Download ZIP`，解压后需将目录改名为 skill 名 | 机器上没有 git |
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

## FAQ

**Q：为什么所有判据都不给具体数字？**

数字只在特定相机、镜头、光照、工件组合下成立。skill 给的是"相对关系与思考顺序"（例如"阈值按最不利亮度条件下两类分布取中点，并留余量预警"），具体数值必须在目标条件下重新测得。把某个项目成功的绝对像素值直接写进另一个项目，等于用一个个案去约束所有工件。

**Q：可以直接当人读的文档吗？**

可以。它本质是一套工程纪律，人类工程师按同样顺序阅读同样有效；skill 格式只是让 AI agent 能按需自动加载、跨会话保持一致。

**Q：会强制我使用某个技术栈吗？**

不会。软件框架参考只写"决策问题 + 不变量"——例如存储按"要不要被查询"决定、通信按用户合同决定、壳按体积与离线约束决定；具体选型留给项目合同与现场条件，另附语言域级速查帮助快速定路线。

**Q：案例库机制是什么？**

公开仓库只含通用方法论。使用方为每个项目建本地案例库（个案数值、失败样本、诊断实录），按 SKILL.md 声明的同构方式组织；skill 负责机制与裁决规则，案例库负责具体数字。

## 版本历史

| 版本 | 日期 | 变更 |
|---|---|---|
| 2026.12.10.2 | 2026-12-10 | 首个公开发布：13 份方法论文件（SKILL.md + 12 references） |

## License

MIT
