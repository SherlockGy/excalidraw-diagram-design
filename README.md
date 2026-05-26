# excalidraw-diagram-design

`excalidraw-diagram-design` 是一个只包含图表设计规则的 Codex Skill。

它用于规划或审查 Excalidraw 及类 Excalidraw 图表的视觉结构，不负责生成 JSON、调用 MCP、操作浏览器画布或保存文件。

## 文件结构

- `SKILL.md`：Skill 主文档，包含图表目标、结构抽取、版面规划、视觉编码、颜色、字体和审查清单。

## 适用场景

- 设计讲解图、架构图、流程图、示意图
- 在使用任意绘图工具前，先确定图表结构和表达规则
- 审查已有图表是否清晰、可读、语义一致
- 为其他 Excalidraw 生成工具提供设计约束

## 不适用场景

- 不生成 `.excalidraw` JSON
- 不规定 MCP 工具调用方式
- 不操作浏览器画布
- 不保存或导出文件

## 使用方式

将本目录复制或链接到 Codex 的 skills 目录中，使 Codex 能发现该 Skill。

常见位置：

```bash
~/.codex/skills/excalidraw-diagram-design
```

触发示例：

- 帮我设计一张架构图
- 先规划这个流程图怎么画
- 检查这个 Excalidraw 图是否清晰
- 给这个讲解图定一下布局和颜色规则
