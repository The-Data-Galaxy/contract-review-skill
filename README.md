# Contract Review Skill Starter

一个面向中文法律场景的开源合同审核 Skill 基础框架。

## 这是什么

这不是一个完整合同审核系统，而是一个**轻量、可运行、可二次开发**的合同审核工作流骨架。

它展示了合同审核 Skill 应该如何组织：
- 读取审查画像（profile）
- 识别合同类型和我方角色
- 做 Scope Check（扫描隐藏的非标准条款）
- 进行风险分级（Critical / High / Medium / Low）
- 用三段式 deal-breaker 推理说明重大风险
- 给出 redline、fallback 或风险接受路径

## 第一版支持范围

- **NDA / 保密协议**
- **服务 / 采购类合同**
- **SaaS / 数据使用基础条款**

## 核心设计

本项目主要借鉴：
- **Anthropic 原版 commercial-legal**：workflow、profile、contract router、Scope Check、风险分级体系
- **CSlawyer1985 中国版**：中国法务语境、格式条款识别、违约金风险、业务后果翻译

核心差异化：**三段式 deal-breaker 推理**——不只是说"这条有风险"，而是说清：
1. 我方审查底线是什么
2. 合同哪一条触发了底线
3. 对业务的实际后果是什么
4. 应该怎么改、怎么让步、升级给谁

## 当前版本已包含

```
contract-review-skill-starter/
├── README.md
├── SKILL.md
├── LICENSE
├── CONTRIBUTING.md
├── ACKNOWLEDGEMENTS.md
├── RELEASE_NOTES.md
├── CHANGELOG.md
├── ROADMAP.md
├── SECURITY.md
├── GITHUB_RELEASE_v0.4-beta.md
├── REPO_DESCRIPTION.md
├── PUBLISHING_CHECKLIST.md
├── profiles/
│   └── sample-company-profile.md
├── playbooks/
│   ├── nda.md
│   ├── services-purchase.md
│   └── saas-data-basic.md
├── references/
│   ├── china-contract-law-basic.md
│   ├── risk-taxonomy.md
│   └── redline-examples.md
├── modules/
│   ├── contract-router.md
│   ├── scope-check.md
│   ├── deal-breaker-reasoner.md
│   └── qa-checker.md
├── examples/
│   ├── sample-nda.md
│   └── sample-output.md
└── evals/
    ├── simple-test-cases.md
    └── runs/
        ├── os-nda-02-run-001.md
        └── os-nda-02-evaluation-001.md
```

## 后续计划

- 更多虚构测试样本（服务采购、SaaS 数据条款）
- 常见 failure modes 记录
- 社区反馈优化

## Acknowledgements

This project is independently developed, but it was inspired by prior open-source explorations in legal AI workflows.

We acknowledge:

- **Anthropic Claude for Legal / commercial legal workflow**, especially its profile-driven review, contract routing, scope check, risk triage, and playbook-based workflow design.
- **CSlawyer1985 Chinese localized legal skill**, especially its exploration of Chinese legal review language, standard terms / format clause awareness, liquidated damages review, and Chinese contract review localization.

This project is not affiliated with, endorsed by, or officially connected to Anthropic, CSlawyer1985, or any upstream project. If you reuse upstream materials, please review and comply with the applicable upstream licenses.

See [ACKNOWLEDGEMENTS.md](ACKNOWLEDGEMENTS.md) for details.

---

## How to Extend This Starter

This starter is intentionally lightweight. We recommend extending it gradually.

### 1. Add fictional test samples first

Before adding new playbooks, create safe, fictional test cases.

Good examples:
- a standard NDA;
- a problematic NDA;
- a simple services agreement;
- a SaaS data-use clause;
- a purchase agreement with delivery and acceptance issues.

Do not submit real client contracts, personal information, confidential business documents, or trade secrets.

### 2. Extend playbooks only after testing

Add or expand a playbook only when you have test cases showing a recurring need.

Recommended sequence:
1. NDA
2. services / purchase
3. SaaS / data-use basics
4. DPA basics
5. software license
6. industry-specific playbooks

Do not make the project too broad too early.

### 3. Keep references practical

References should help the Skill reason better. They should not become long legal articles.

A good reference should include:
- trigger patterns;
- practical review notes;
- common risk signals;
- short examples;
- boundary disclaimers.

### 4. Build redline examples gradually

For each Critical / High risk, try to provide:
- preferred language;
- fallback language;
- risk acceptance path if the clause is not negotiable.

Avoid adding private clause banks or client-specific negotiation positions.

### 5. Add profiles and evals carefully

If you add profiles, keep them fictional and generic.

If you add evals, record:
- input;
- expected risks;
- actual output;
- missed issues;
- over-triggered issues;
- next improvements.

A good contract review Skill improves through test cases and failure-mode records, not by adding long instructions.

---

## 免责声明

- 本项目仅供学习、研究和合同审核辅助
- **不构成法律意见**
- **不替代律师审查**
- 使用者应结合具体事实、适用法律和专业判断
- 涉及重大交易、争议、监管、跨境或敏感数据处理时，应咨询合格律师
