# Handoff Document Template (`HANDOFF.md`)

Use this template (方法 11) whenever context grows long, after each review round, or before switching between tools/conversations (e.g., Claude ↔ Codex ↔ Antigravity).

```markdown
# 项目交接文档 (HANDOFF.md)

## 一、已确认的信息（Facts）
- 设备/组件数量、结构、连线基准：（写明以哪份文件/哪位 SE 确认为准）
- 当前最新主文件路径与版本号：

## 二、规则（Rules）
> 原则：同类问题出现两次，就固化成这里的一条规则。
- 视觉/状态规则：（如：故障红是稀缺资源，仅用于告警态）
- 数据规则：（如：每层只出自己的数，不跨层混算）
- 编号规则：（如：全部从 0 或从 1 起，注明例外）

## 三、踩过的坑（Pitfalls）
- [坑] 现象 → 原因 → 正确做法（如：直接加宽柜子无效，因为画面按屏高缩放）

## 四、待确认（Open Questions）
- [ ] 待确认事项 1（负责人：___）
- [ ] 待确认事项 2（负责人：___）

## 五、更新记录（Changelog）
- YYYY-MM-DD（第 N 轮评审后）：改动摘要 + 验证结果
```

## 新对话启动第一句（Kickoff Prompt）

> 请先完整阅读 `HANDOFF.md`，用列表复述你理解的「已确认信息」「规则」和「踩过的坑」，确认无误后再开始修改代码。
