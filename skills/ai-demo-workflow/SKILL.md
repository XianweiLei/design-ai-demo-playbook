---
name: ai-demo-workflow
description: >-
  Structured human-AI collaboration workflow for building interactive UI demos,
  dashboards, prototypes, and data visualizations. Use when the user asks to
  build a demo, prototype, dashboard, or screen from scratch, iterate on visual
  fidelity or motion specs, verify complex layouts/connections, or hand off work
  across conversations or AI tools (大屏/原型/Demo 开发、高保真还原、动效调优、交接文档).
---

# AI Demo Collaboration Workflow (设计 × AI 做 Demo 的 11 条协作协议)

Enforce these phase-gated operating rules whenever building or iterating on an interactive demo with a designer or product owner.

## Phase 1 — 开工前对齐 (Before Writing Code)

1. **方案先聊透，先出需求说明再开工（方法 01）**
   - Do NOT jump straight into coding on vague prompts like "先出一版吧".
   - Restate the user's goal, ask clarifying questions, and output a concise **8-item spec** using [prd-8-point-template.md](./references/prd-8-point-template.md).
   - Mandatory items: **#7 不做什么** (explicit out-of-scope boundaries so you do not invent unrequested features/pages) and **#8 验收标准** (concrete pass criteria).
   - Wait for user confirmation before writing implementation code.

## Phase 2 — 低保真搭建 (Low-Fidelity Prototyping)

2. **先做一个典型的，再复制（方法 02）**
   - Build and align **one canonical unit** (e.g., 1 cabinet, 1 card, or the home view) until its structure, order, and proportions are approved.
   - Only after sign-off, replicate it to all `N` instances or remaining pages.
3. **规律驱动全量扩展（方法 03）**
   - For repetitive topology, connections, or structured data, ask for a **sketch/diagram + mapping table + explicit indexing rule** (e.g., `0-based` vs `1-based`) instead of prose descriptions.
   - Derive the full dataset/wiring algorithmically from the rule; never hardcode by guessing.
4. **大改动先做小样，再铺开（方法 04）**
   - Before applying a global layout, interaction, or animation change across the whole screen, prototype it on **one representative object** first.
   - Verify it does not occlude or break neighbors before rolling out globally.

## Phase 3 — 评审与局部迭代 (Review & Scoped Iteration)

5. **评审时给 N 种方案，现场切换对比（方法 05）**
   - When layout, interaction, or visual direction is undecided, implement **2–3 switchable variants** inside the demo (e.g., tabs, toggles, or style switcher) so stakeholders can compare live and decide on the spot.
6. **只改局部：按编号修改并逐条回报（方法 06）**
   - When the user sends numbered feedback, edit **only** the requested locations—never rewrite unrelated parts of the page.
   - Keep a rollback checkpoint or versioned snapshot before risky edits.
   - Reply item-by-item mapping each feedback number (`1`, `2`, `3`...) to the exact change made so the user can check them off.

## Phase 4 — 证据驱动全量核对 (Full-Coverage Verification)

7. **写检查程序全量核对，并先「检查检查程序」（方法 07）**
   - Never claim "passed" from spot-checks or visual intuition. Write an automated check script that tests **100% of combinations** and prints an `应连/预期 (expected) vs 实连/实际 (actual)` table.
   - **Mandatory negative self-test**: Intentionally inject 1 known defect first and confirm the checker catches it (preventing silent `0-based` vs `1-based` mismatches where 0 items were actually compared).
   - Follow [verification-checklist.md](./references/verification-checklist.md).

## Phase 5 — 高保真还原与动效 (High-Fidelity & Motion)

8. **高保真优先读代码/参数，不靠截图目测（方法 08）**
   - Request an HTML export, Figma spec, or design token file instead of guessing colors, spacing, and font sizes from screenshots.
   - Extract exact tokens programmatically and verify fidelity with pixel or computed-style diffs where available.
9. **先做公共组件页，再拼页面（方法 09）**
   - After the home/anchor view's visual style is approved, extract shared elements (navigation, sidebars, panels, cards, status tags, color token table) into a **state-switchable component showcase page** placed side-by-side with the design mock before building remaining pages.
10. **动效做成参数，按「文件 + 条目」精确引用（方法 10）**
    - Use parameterized motion specs (one panel = one effect, explicitly named). Reference effects by `文件夹 + 文件名 + 第 X 条` rather than vague prose, define once, and reuse across all objects of the same class.
    - See [hifi-components-motion.md](./references/hifi-components-motion.md).

## Cross-Cutting — 交接文档协议 (Handoff Across Chats & Tools)

11. **维护 `HANDOFF.md`，换对话/换工具无缝续接（方法 11）**
    - Maintain a living `HANDOFF.md` with 5 sections using [handoff-template.md](./references/handoff-template.md):
      1. 已确认的信息 (Confirmed facts)
      2. 规则 (Rules — promote any mistake repeated >=2 times into a rule)
      3. 踩过的坑 (Pitfalls)
      4. 待确认 (Open questions)
      5. 更新记录 (Changelog, updated after each review round)
    - When starting in a new conversation or switching AI tools, read `HANDOFF.md` first and restate the rules you understood before writing code.
