# Rhino Architectural Reverse Modeling · 建筑逆向建模

根据照片、图纸、尺寸、口述或文字设计说明，在 Rhino 中建立准确、精细、可继续编辑的建筑模型。默认通过 Rhino MCP 建模，交付原生 `.3dm`。用户指定其他软件时，沿用约定的软件。

Build accurate, detailed, editable architectural models in Rhino from photographs, drawings, dimensions, or a spoken or written brief. The default workflow uses Rhino MCP and delivers a native `.3dm` file. An explicitly requested modeling application takes precedence.

## 开工与核对 · Scope and verification

| 中文 | English |
| --- | --- |
| 开工时确定交付哪些机位、需要哪些正式平面／立面／剖面。已经说明的选择直接沿用。即使只出一个机位，其余资料仍参与建模核对。 | Agree on the delivery views and any formal plans, elevations, or sections at the start. Carry forward choices already made. Even when only one view is requested for delivery, use the other references to check the model. |
| 先从资料判断建筑由哪些几何关系控制。异形曲面以轮廓、截面、开口边缘和真实折痕确定走势与分面；推定的部位注明依据。 | Identify the geometry that controls the building from the sources. For freeform surfaces, use profiles, sections, opening boundaries, and evidenced creases to determine shape and patch boundaries. Identify inferred features and their basis. |
| 设计为光滑的异形曲面，圆顺是基本交付要求。用相邻剖面和反射条纹或曲率分析检查；发现缺乏依据的起伏时，修正母面并复核。有设计依据的折脊和凹凸转换应保留。 | Surface fairness is a basic delivery requirement wherever a freeform surface is designed to be smooth. Check neighboring sections and use reflection stripes or curvature analysis to inspect the surface. Correct unsupported ripples on the parent surface and recheck it. Preserve intentional ridges and changes of concavity. |
| 照片任务保存匹配原照的机位，在主体成形、批量细化前、相关修改后及交付前，用固定机位的实际模型图逐张对照原照。某个机位暴露出有依据可纠正的明显偏差，就修模并复查所有受影响机位。口述任务则用约定尺寸和空间关系核验。 | For photo-based work, save cameras matched to the source photographs. Compare actual model views with their references when the main form is established, before detailing at scale, after relevant edits, and before delivery. Correct significant mismatches that the evidence can resolve and recheck every affected view. For brief-driven work, verify agreed dimensions and spatial relationships. |
| 从最终保存的文件回读模型和命名视图。照片任务按约定机位提供原照、同机位模型基础渲染和写实表现的对照页。选定的正式图纸配可编辑标注、布局和打印 PDF。交接时指出关键编辑入口与剩余推定。 | Reopen the saved native file and verify the model and named views. For each agreed photographic view, deliver a sheet with the source photograph, the matched base render, and the photorealistic presentation. Requested formal drawings include editable dimensions, layouts, and printed PDFs. The handoff identifies the main editing controls and remaining assumptions. |

## 安装与使用 · Installation and use

下载或克隆本仓库，将整个 `rhino-architectural-reverse-modeling-mode-a` 文件夹放入项目的 Skill 目录。Codex 项目使用 `.agents/skills/`，Claude Code 项目使用 `.claude/skills/`。如需供多个项目使用，可选用宿主的用户级 Skill 目录。

Download or clone this repository and copy the entire `rhino-architectural-reverse-modeling-mode-a` folder into your project's skill directory. Use `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. For use across projects, use the host's user-level skill directory.

```sh
git clone https://github.com/frankee0920-rgb/rhino-architectural-reverse-modeling.git
```

在宿主中启用 Rhino MCP 并连接目标 Rhino 文档，然后提供项目资料、已知尺寸及所需成果。可选辅助脚本使用 Python 3；图像工具使用 Pillow，配准工具另需 NumPy。

Enable Rhino MCP in the host and connect it to the intended Rhino document. Supply the project references, known dimensions, and desired deliverables. Optional helpers use Python 3. Image tools use Pillow, and the registration helper also requires NumPy.

## 文件导览 · File guide

| 文件 / File | 中文 | English |
| --- | --- | --- |
| [SKILL.md][skill] | 开工问答、形体控制、逐机位验证及交付条件。 | Intake questions, form controls, per-view verification, and delivery criteria. |
| [references/][refs] | 按项目需要查阅尺度、构造、形体、材质和软件接口。 | Consult as needed for scale, assembly, form, materials, and application interfaces. |
| [REVIEWER.md][review] | 独立复核者的检查方法与证据要求。 | Instructions and evidence requirements for an independent reviewer. |
| [TOOLING.md][tooling] · [tools/][tools] | Rhino 操作说明，以及参考图预处理、视图比较、配准与复核材料整理工具。 | Rhino operating notes and helpers for reference preparation, view comparison, registration, and review packets. |

许可证 / License · MIT

[skill]: rhino-architectural-reverse-modeling-mode-a/SKILL.md
[refs]: rhino-architectural-reverse-modeling-mode-a/references/
[review]: rhino-architectural-reverse-modeling-mode-a/REVIEWER.md
[tooling]: rhino-architectural-reverse-modeling-mode-a/TOOLING.md
[tools]: rhino-architectural-reverse-modeling-mode-a/tools/
