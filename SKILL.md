---
name: contract-review-starter
description: >
  轻量中文合同审核 Skill。支持 NDA/保密协议、服务采购合同、SaaS/数据使用条款的基础审查。
  读取审查画像，识别合同类型和我方角色，做 Scope Check，逐条检查关键风险，
  对 Critical/High 风险用三段式 deal-breaker 推理给出 redline、fallback 或风险接受路径。
---

# Contract Review Skill Starter

## 工作流

按以下顺序执行，不跳步：

1. **加载审查画像** — 读取 `profiles/sample-company-profile.md`（或用户指定的 profile）。提取我方角色、风险偏好、deal-breaker、责任限制偏好、管辖偏好、数据/AI 底线。
2. **识别合同类型和我方角色** — 调用 `modules/contract-router.md` 判定合同类型、我方在该合同中的角色、适用法域。
3. **Scope Check** — 调用 `modules/scope-check.md` 扫描合同是否包含超出其表面类型范围的隐藏条款。
4. **构建条款地图** — 按合同类型列出关键条款域（如保密信息定义、例外、期限、违约责任、管辖等），标注存在/缺失/异常。
5. **执行风险分级** — 逐条对照适用的 playbook（`playbooks/` 下对应文件），标注偏离程度（Critical / High / Medium / Low）。
6. **三段式 Deal-breaker 推理** — 调用 `modules/deal-breaker-reasoner.md`，对每个 Critical / High 项做完整推理。
7. **给出 Redline / Fallback / 风险接受路径** — 对每个 Critical / High 项，输出至少一个可执行处理方式。
8. **后续步骤 / 上报** — 列出需要上报的事项、缺失的关联文件、建议的下一步。
9. **QA 自检** — 调用 `modules/qa-checker.md` 逐项检查。

## 合同类型路由

| 主协议标题包含 | 路由至 |
|---|---|
| 保密协议、NDA、保密承诺书、Non-Disclosure | `playbooks/nda.md` |
| 采购、供应、服务、开发、委托、质量、售后、Master Supply、Purchase | `playbooks/services-purchase.md` |
| SaaS、云服务、订阅、数据处理、API、平台 | `playbooks/saas-data-basic.md` |

如无法确定，读合同前两页文本再判定。如仍不确定，询问。

## 风险分级

| 级别 | 含义 |
|---|---|
| 🔴 Critical / Hard Stop | 触及我方 deal-breaker，不改不能签 |
| 🟠 High | 重要偏离，须实质性修改或升级审批 |
| 🟡 Medium | 建议关注，可在谈判中用 |
| 🟢 Low | 可接受或仅需表述优化 |

## 输出结构

```markdown
# 合同审核摘要

## 1. 审核上下文
- 我方角色：
- 合同类型：
- 适用法域：
- 使用的 profile：
- 假设 / 缺失信息：

## 2. Scope Check

## 3. 关键风险表
| 严重程度 | 条款 | 问题 | 为何重要 | 修改方向 |

## 4. Deal-breaker 分析
每个 Critical / High 项按照三段式展开：
- 审查底线
- 触发的条款
- 业务后果
- 修改路径

## 5. 修改建议 / Fallback

## 6. 后续步骤 / 上报

## 7. QA 备注
```

## 免责声明

本工具仅供学习、研究和合同审核辅助。**不构成法律意见，不替代律师审查。**
