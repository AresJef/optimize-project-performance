# Optimize Project Performance

当前发行：[v2.2.1](https://github.com/AresJef/optimize-project-performance/releases/tag/v2.2.1)。三个 Skill 使用同一发行版本，可从各自 `SKILL.md` 文件头的 `metadata.version` 读取。

这套工具提供三个可按任务独立或联动调用的 AI Agent Skill。要交付一个经过实测的优化版本，从主入口开始：需要设计或复核测量时转入测量专项，选定版本仍有已证实的退步或未达已确认目标时转入差距诊断。同一任务在入口之间切换时，沿用原项目记录、预算口径与选版答复。

## 选择入口

| 显示名与入口文件 | 使用示例 |
| --- | --- |
| [Optimize Project Performance](skills/optimize-project-performance/SKILL.md) | 使用 `$optimize-project-performance` 为这个项目提速，在同一个最终版本上验证收益、功能和相邻入口。 |
| [Noise-Resilient Benchmarking](skills/noise-resilient-benchmarking/SKILL.md) | 使用 `$noise-resilient-benchmarking` 比较 A、B 两版在同一负载下的耗时，并说明机器波动会怎样影响结论。 |
| [Diagnose Performance Gaps](skills/diagnose-performance-gaps/SKILL.md) | 使用 `$diagnose-performance-gaps` 分析这份最终版本的慢项表，指出哪些方案值得试、哪些可以停止，以及理由。 |

「可独立调用」指可以直接从任一入口开始，不必先运行主 Skill。例如，只需要设计或复核跑分，就直接调用测量入口；已有实测差距，只需要查原因，就直接调用诊断入口。若诊断还需要补测或进入选版，它会用到对应的专项或主入口。要跑完整优化流程，请从同一标签或提交安装三个 Skill，不要混用版本。

## 目录结构

```text
optimize-project-performance/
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
    │       ├── calibration-and-quality.md
    │       ├── collection-and-recovery.md
    │       ├── statistics-and-remeasurement.md
    │       └── source-examples.md
    └── diagnose-performance-gaps/
        ├── SKILL.md
        └── agents/openai.yaml
```

直接从本地使用时，让 Agent 读取上表对应的入口文件；如需其他入口或按需参考资料（`references/`），沿用同一份本地文件树，不要只复制单个 `SKILL.md` 而遗漏 `references/`。

## 安装

把下面这句话发给 Codex（或其他支持 GitHub Skill 安装的宿主）：

> 请用 `$skill-installer` 安装 [AresJef/optimize-project-performance](https://github.com/AresJef/optimize-project-performance) 中 `skills/` 下的三个 Skill：`optimize-project-performance`、`noise-resilient-benchmarking`、`diagnose-performance-gaps`。三个都从标签 `v2.2.1` 安装。

## 适用与验证边界

- 只要求分析或设计测量时，交付判断、方案和停止条件；改动代码、采集数据、采用例外和对外发布沿用任务本身的授权。
- 本仓库仅包含 Skill 规范文档，未配置自动化 CI，也不提供通用 benchmark 实现；本地校验覆盖 YAML 元数据、相对链接与锚点及文档结构，不等同于真实平台性能测量验证。
- 历史案例中的数值、阈值和取舍仅适用于对应案例，不构成其他项目的默认门槛。

[MIT License](LICENSE)
