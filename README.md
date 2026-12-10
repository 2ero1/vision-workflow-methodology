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

## 安装（WorkBuddy）

将本仓库克隆到 `~/.workbuddy/skills/vision-workflow-methodology/` 即可被自动发现；其他支持 Anthropic skill 格式的 agent 同理（读取 `SKILL.md` 的 frontmatter 与正文，`references/` 按需加载）。

## 设计原则

1. **可复用**：所有条目经真实项目（工业现场、多工位采集、算法迭代）验证，但只沉淀机制性规则；
2. **不绑项目**：不含任何项目的文件名、端口、版本号或实测数值；
3. **冲突可裁决**：参考文件之间、与用户冻结合同之间的优先级在 SKILL.md 中显式声明；
4. **可回流**：项目实战产生的机制性教训按固定流程回写，个案数值留在各项目本地。

## License

MIT
