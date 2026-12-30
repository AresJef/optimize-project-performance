# Optimize Project Performance

本版为 [v3.0.0](https://github.com/AresJef/optimize-project-performance/releases/tag/v3.0.0)。三个 Skill 使用同一发行版本，可从各自 `SKILL.md` 文件头的 `metadata.version` 读取。

这三个 Skill 可独立调用，也可按调用名联动。主流程负责整体提速、选版与交付，测量专项统一规定测量与成绩判定规则，诊断专项只对选定版本上实测确认的差距排因。切换入口时沿用同一份项目记录、原授权、预算和已确认的答复。

## 选择入口

| 显示名与入口文件 | 使用示例 |
| --- | --- |
| [Optimize Project Performance](skills/optimize-project-performance/SKILL.md) | 使用 `$optimize-project-performance` 为这个项目提速，在同一个最终版本上验证收益、功能和相邻入口。 |
| [Noise-Resilient Benchmarking](skills/noise-resilient-benchmarking/SKILL.md) | 使用 `$noise-resilient-benchmarking` 设计同一负载下的版本对照，或复核这份跑分能否证明退步。 |
| [Diagnose Performance Gaps](skills/diagnose-performance-gaps/SKILL.md) | 使用 `$diagnose-performance-gaps` 排查选定版本经实测确认的性能退步，或分析实测仍未达到已确认目标的原因（包括无旧版对照或已提速的情况），列出值得试的改法和未查范围。 |

只有慢项排名、还没证实差距时，先复核跑分。要从头规划提速或继续试验选版，直接用主流程。跨包按表中的调用名查找同版 Skill，完整流程请从同一标签或提交安装三包。

## 目录结构

```text
optimize-project-performance/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    ├── optimize-project-performance/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    │       ├── exceptions-and-evidence.md
    │       └── worked-examples.md
    ├── noise-resilient-benchmarking/
    │   ├── SKILL.md
    │   ├── agents/openai.yaml
    │   └── references/
    │       ├── calibration-and-collection.md
    │       └── statistics-and-decisions.md
    └── diagnose-performance-gaps/
        ├── SKILL.md
        └── agents/openai.yaml
```

直接从本地使用时，让 Agent 读取上表对应的入口文件。如需其他入口或按需参考资料（`references/`），沿用同一份本地文件树，不要只复制单个 `SKILL.md` 而遗漏 `references/`。

## 安装

把下面这句话发给 Codex（或其他支持 GitHub Skill 安装的宿主）：

> 请用 `$skill-installer` 安装 [AresJef/optimize-project-performance](https://github.com/AresJef/optimize-project-performance) 中 `skills/` 下的三个 Skill：`optimize-project-performance`、`noise-resilient-benchmarking`、`diagnose-performance-gaps`。三个都从标签 `v3.0.0` 安装。

## 适用与验证边界

- 只要求分析或设计测量时，交付判断、方案和停止条件。改动代码、采集数据、采用例外和对外发布沿用任务本身的授权。
- 补测额度与幅度稳定性例外按需确认。正式测量或制定补测配额前，测量专项先查已有额度。只有提速幅度波动是唯一超限项且满足审议前提，或任务要求预先约定策略时，主流程才核对例外选择。已有适用答复就沿用。
- 本仓库仅提供 Skill 规范文档，没有通用 benchmark 实现，也未配置自动化 CI。本地校验覆盖 `agent-instruction-docs` 静态体检、YAML、相对链接、锚点与目录结构。实际性能仍须在目标项目和环境中验证。
- 文档中的参考案例与短例所列的数值、阈值和取舍仅适用于对应案例，不构成其他项目的默认门槛。

[MIT License](LICENSE)
