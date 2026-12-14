# 8-Point Pre-Build Spec Template (开工前 8 件事)

Copy and fill this out with the user **before writing any code** (方法 01). Do not start implementation until `#7 不做什么` and `#8 验收标准` are explicitly confirmed.

```markdown
# Demo 需求确认单

## 1. 背景与使用场景
- 使用场景 / 展示环境：（如：展台大屏，2 米外讲解 / 汇报 PPT 嵌入 / 桌面评审）
- 目标受众：

## 2. 核心目标
- 这个 Demo 要证明或走通的一件核心事情：（如：故障从集群定位到端口）

## 3. 信息层级 / 页面结构
- 层级或页面跳转路径：（如：集群 → 超节点 → 刀片 → 卡 → 端口）

## 4. 交互与图层 / 模式
- 核心交互模式、筛选器或图层：（如：三种图层单选，双击下钻）

## 5. 数据与关系基准（Source of Truth）
- 拓扑、连线、结构以谁为准：（如：以 SE 设备树与接线表为准，编号从 0/1 起）

## 6. 模拟数据策略
- 数据如何生成：（如：纯前端模拟，固定随机种子以保证每次演示一致）

## 7. 不做什么（Out of Scope — 必填，防 AI 擅自加功能）
- 明确排除的功能/页面：（如：不接真实后端接口、不做登录权限、不做移动端适配）

## 8. 验收标准（Acceptance Criteria — 必填）
- 可客观核对的完成标准：（如：全量连线脚本逐条对表 0 报错；高保真关键色值与设计稿一致）
```
