# 合同类型路由器

## 职责

识别合同类型、我方角色、适用法域、关联文件状态，将合同路由到正确的 playbook。

## 执行顺序

### Step 1：先读标题和附件标题，再结合正文开头进行初步判断

先提取：
- 主协议标题（如"保密协议""Master Supply Agreement""产品服务协议"）
- 所有附件、展示件、附录的标题（如"Exhibit A — DPA""附件一：服务等级协议"）

然后读正文开头（前两页），验证标题与正文实际权利义务是否一致。**不要仅凭标题完成路由，如标题与正文内容不一致，以正文实际权利义务为准。**

### Step 2：路由映射

| 主协议标题包含 | 路由至 | 合同代码 |
|---|---|---|
| 保密协议、保密承诺书、NDA、Non-Disclosure、Confidentiality Agreement | `playbooks/nda.md` | NDA |
| 采购、供应、Purchase、Supply、Master Supply、委托开发、质量协议、售后协议、加工 | `playbooks/services-purchase.md` | PURCHASE |
| 服务协议、技术服务、咨询服务、开发服务、Professional Services、Statement of Work | `playbooks/services-purchase.md` | SERVICES |
| SaaS、云服务、订阅、Subscription、Cloud、API、平台服务、数据处理、模型服务 | `playbooks/saas-data-basic.md` | SAAS |
| 数据安全、DPA、DPSA、Data Processing、数据处理和安全 | `playbooks/saas-data-basic.md` | DPA |

如果标题无法确定路由，读合同前两页正文再判定。仍不确定则列明可能的方向并询问。

### Step 3：判定我方角色

- 我方是**采购方/客户/接收方**（buyer/customer/receiving party）还是**销售方/供应商/披露方**（seller/vendor/disclosing party）
- 如果从合同文本和上下文看不出来，询问

### Step 4：提取关键参数

| 参数 | 对应字段 |
|---|---|
| 适用法域 | Governing law / 法律适用条款 |
| 管辖地 | Jurisdiction / 争议解决条款 |
| 合同模板状态 | 格式条款（标准文本/不可协商）/ 协商文本 / 无法判断 |
| 关联文件 | 附件/展示件/引用文件清单，标注缺失项 |

### Step 5：关联文件缺失清单

列出所有 by-reference 纳入但本文件中未提供的文件：

```
缺失关联文件：
- Exhibit A — Order Form（未提供）
- DPA（URL 引用：https://...，未读取）
```

## 输出格式

```
## 合同识别

| 维度 | 判定 |
|---|---|
| 合同类型 | [类型] |
| 我方角色 | [角色] |
| 适用法域 | [法律体系 + 具体管辖地] |
| 模板状态 | [格式条款 / 协商文本 / 未知] |
| 关联文件 | [已提供 / 缺失清单] |

路由 → [playbook 路径]
```

## 设计来源

- **Anthropic 原版 /review skill**：标题先于正文的路由方法、confirm_routing 机制、DPA-by-reference 处理
- **CSlawyer1985 中国版**：中文合同标题的额外映射（保密承诺书、委托开发、质量协议等）
