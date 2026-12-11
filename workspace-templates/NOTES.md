# NOTES

## 1. Metric & Terminology Definitions（统一指标口径）
- **CPA / ROAS / LTV 口径**: <!-- 写明是否含税、是否扣退款、统计时区与归因口径 -->
- **Funnel Stage Definitions**: <!-- 例：曝光 -> 点击 -> 有效访问 -> 关键转化 -> 有效成交 -->
- **Campaign Role Definitions**: <!-- 例：探索/测试组 vs. 稳态/放量组 vs. 召回/收割组的划分标准 -->

## 2. Technical, Tracking & Compliance Rules（技术与合规约束）
- **Tracking & Privacy Notes**: <!-- 例：跨端归因限制、事件上报延迟、合规脱敏或抽样规则 -->
- **Operational Guardrails**: <!-- 例：单次调价/扩量幅度上限、学习期保护规则、回滚条件 -->

## 3. Past Lessons & Recurring Biases（历史教训与易踩盲区）
- <!-- 例：曾出现只看总 ROI 忽略老客占比上升，导致误判扩量效果；复盘时需先拆新老客与自然/品牌重叠 -->
- <!-- 例：曾出现急于改出价导致学习期重置，后续调整前先确认样本量与观察窗口 -->

## 4. Output & Collaboration Preferences（输出与记录偏好）
- **Preferred Detail Level**: <!-- 例：结论与反证条件先行，附关键切片与下一步验证动作 -->
- **Artifact Directories**:
  - 漏斗与切片诊断：`diagnostics/`
  - 增量与归因审计：`audits/`
  - 二阶后果与环境推演：`simulations/`
  - 反证与复盘校准：`reviews/`
  - 预算组合与质量平衡：`portfolios/`
