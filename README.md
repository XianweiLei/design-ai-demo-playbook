# Design × AI Demo Playbook｜设计 × AI 做 Demo 的 11 个提效方法

[![Live Deck](https://img.shields.io/badge/Live_Slides-GitHub_Pages-1A1A1A?style=flat-square)](https://xianweilei.github.io/design-ai-demo-playbook/)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-ai--demo--workflow-D97757?style=flat-square)](./skills/ai-demo-workflow/SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)

一套源自真实大屏 Demo（2026.08–09）实战复盘的 **人机协作方法论**，拆分为 **「给人看」** 和 **「给 Agent 看」** 两个部分：

* **给人看**：原汁原味的 16:9 交互式 HTML 演示稿（含真实案例截图与演讲者备注）+ 结构化文字手册。
* **给 Agent 看**：可直接安装调用的通用 Skill（`SKILL.md` + 4 份实操模板）与开箱即用的 `AGENTS.md` 规则文件。

---

## 一、给人看（Human-Readable）

* **在线交互式 PPT（原版 HTML）**：👉 **[https://xianweilei.github.io/design-ai-demo-playbook/](https://xianweilei.github.io/design-ai-demo-playbook/)**
  * 快捷键：`←` / `→` 翻页 · `N` 打开演讲者备注 · `O` 打开页面总览 · 点击封面条目直达对应方法
* **结构化文字手册**：[docs/playbook.md](./docs/playbook.md)（适合快速浏览、复制或打印）

### 11 条方法速览（点击跳转对应页面）

| 阶段 | # | 方法 | 一句话总结 | 直达演示页 |
| :--- | :-: | :--- | :--- | :---: |
| 开工前 | 01 | 方案先聊透，AI 出需求文档再开工 | 返工最贵的地方，是方向没对齐（必写「不做什么」和「验收标准」） | [Slide #2](https://xianweilei.github.io/design-ai-demo-playbook/#2) |
| 低保真 | 02 | 先做一个典型的，再复制 | 返工只发生在一个柜子上 | [Slide #3](https://xianweilei.github.io/design-ai-demo-playbook/#3) |
| 低保真 | 03 | 手绘规律，让 AI 扩展全量连线 | 把「规律」交给 AI，而不是把「结果」一条条喂给它 | [Slide #4](https://xianweilei.github.io/design-ai-demo-playbook/#4) |
| 低保真 | 04 | 大改动先做小样，再铺开 | 小样几分钟，铺满全屏再推翻就是几轮对话 | [Slide #5](https://xianweilei.github.io/design-ai-demo-playbook/#5) |
| 评审 | 05 | 评审时给 N 种方案，现场切换对比 | 用 AI 做 Demo，出一个方案和出三个方案的成本差不多 | [Slide #6](https://xianweilei.github.io/design-ai-demo-playbook/#6) |
| 每一轮 | 06 | 只改局部：意见编号发，AI 逐条回报 | 省用量，也不会改一处坏一处 | [Slide #7](https://xianweilei.github.io/design-ai-demo-playbook/#7) |
| 查错 | 07 | 让 AI 写检查程序，全量核对 | 要证据，不要结论（先故意改错 1 条验证检查程序本身） | [Slide #8](https://xianweilei.github.io/design-ai-demo-playbook/#8) |
| 高保真 | 08 | 高保真稿转成 HTML，直接喂给 AI | AI 读的是代码，不是图片：参数是准确值，不是估出来的 | [Slide #9](https://xianweilei.github.io/design-ai-demo-playbook/#9) |
| 高保真 | 09 | 先做公共组件，页面直接拼 | 组件改一处，所有页面跟着变；也更省 AI 用量 | [Slide #10](https://xianweilei.github.io/design-ai-demo-playbook/#10) |
| 高保真 | 10 | 动效做成参数，一次定义全局复用 | 告诉 AI「哪个文件第几条」，比描述效果准得多 | [Slide #11](https://xianweilei.github.io/design-ai-demo-playbook/#11) |
| 贯穿全程 | 11 | 交接文档：换对话、换工具都接得上 | 对话一长 AI 就健忘，关键信息要落在文档里 | [Slide #12](https://xianweilei.github.io/design-ai-demo-playbook/#12) |

---

## 二、给 Agent 看（Agent-Callable Skill & Rules）

支持 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 或 `AGENTS.md` 的主流 AI 编程工具。

### 方式 1：使用 `skills` CLI 一键安装（推荐）

```bash
npx skills add XianweiLei/design-ai-demo-playbook
```

### 方式 2：手动复制到项目或全局目录

将本仓库中的 [`skills/ai-demo-workflow/`](./skills/ai-demo-workflow) 目录复制到对应工具的 skills 路径下：

* **Antigravity / Codex（项目级）**：`.agents/skills/ai-demo-workflow/`
* **Claude Code（项目级）**：`.claude/skills/ai-demo-workflow/`
* **Cursor（项目级）**：`.cursor/skills/ai-demo-workflow/`

安装后，当你在对话中提出「帮我做一个大屏/原型 Demo」「先对齐需求再开工」「按交接文档继续」或直接点名 `ai-demo-workflow` 时，Agent 会按阶段自动执行协议并按需加载以下模板：

* [SKILL.md](./skills/ai-demo-workflow/SKILL.md) — 11 条可执行协作规则（按阶段约束 Agent 行为）
* [prd-8-point-template.md](./skills/ai-demo-workflow/references/prd-8-point-template.md) — 开工前 8 件事需求确认单模板
* [verification-checklist.md](./skills/ai-demo-workflow/references/verification-checklist.md) — 全量核对脚本规范与负向自测协议
* [hifi-components-motion.md](./skills/ai-demo-workflow/references/hifi-components-motion.md) — 高保真参数喂入、公共组件库与动效引用规范
* [handoff-template.md](./skills/ai-demo-workflow/references/handoff-template.md) — `HANDOFF.md` 交接文档模板与新对话启动句

### 方式 3：极简接入（直接复制 `AGENTS.md`）

如果不想装 Skill，直接把根目录的 [AGENTS.md](./AGENTS.md) 复制到你的项目根目录（或追加到项目的 `CLAUDE.md`），即可让 Agent 默认遵守这 11 条协作规则。

---

## 三、仓库结构

```text
design-ai-demo-playbook/
├── README.md                              # 给人看 + 给 Agent 看总入口
├── AGENTS.md                              # 精简版规则（可直接贴进任意项目）
├── LICENSE                                # MIT License
├── .claude-plugin/
│   └── plugin.json                        # 插件清单
├── docs/
│   ├── .nojekyll
│   ├── index.html                         # 原版 16:9 交互式演示稿（GitHub Pages 入口）
│   └── playbook.md                        # 11 条方法结构化文字手册
└── skills/
    └── ai-demo-workflow/
        ├── SKILL.md                       # Agent Skill 主指令
        └── references/
            ├── prd-8-point-template.md
            ├── handoff-template.md
            ├── verification-checklist.md
            └── hifi-components-motion.md
```

---

**作者**：先维 · 设计中心（[XianweiLei](https://github.com/XianweiLei)）
