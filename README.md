# PCB 设计与制板审查

**`pcb-design-review`** 是一项中文 Agent Skill，适用于原理图设计、PCB 布局与走线、替代料核对及打板前审查。规则适用于嘉立创EDA专业版（EasyEDA）及其他 EDA 工具。

## 能做什么

- **原理图**：对照器件手册和实物，逐脚审核符号、封装和接口，核查电源切换、启动状态及通信资源。
- **PCB 布局与走线**：检查安装视角、净空、禁区、去耦和地回流，按负载与工艺确定线宽和过孔。
- **制造文件**：改铜后确认铺铜重建，检查最终版 DRC、Gerber 和钻孔文件，分别记录 CAD 结果与实物验证状态。
- **替代料**：判断器件能否原位替换，识别需要转接、重新布线或调整固件的方案。

## 在 Codex 中安装

在 Codex 中向 `$skill-installer` 提供以下目录链接：

https://github.com/jaddele/pcb-design-review/tree/main/skills/pcb-design-review

也可以克隆本仓库，把 `skills/pcb-design-review` 整个目录复制到用户技能目录（通常是 `~/.codex/skills/`）。复制时保留 `SKILL.md`、`references/` 和 `agents/` 的相对位置。

安装后可直接调用：

> 用 $pcb-design-review 审查这块电机控制板的原理图和走线，检查接线脚序、去耦回路，并列出打板前仍待验证的项目。

需要在嘉立创EDA中读取或修改工程时，可另行安装 `easyeda-api` 技能，并与本技能搭配使用。

## 文件

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](skills/pcb-design-review/SKILL.md) | 技能入口，按任务选择检查范围 |
| [原理图与器件](skills/pcb-design-review/references/schematic.md) | 电源、接口、脚位、上电状态及替代料 |
| [PCB 布局与走线](skills/pcb-design-review/references/layout-routing.md) | 机械、去耦、回流、过孔及制造文件 |
| [嘉立创EDA操作与交付](skills/pcb-design-review/references/easyeda.md) | 工具操作、铺铜重建、DRC 和版本核查 |

线宽、板厚、孔径及高度限制按当次板厂工艺、真实负载和实物尺寸确定。
