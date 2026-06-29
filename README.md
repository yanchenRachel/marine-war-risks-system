# 船舶附加战争险（特战险）经纪系统

## 项目概述

本系统服务于保险经纪公司的特战险（Marine War Risks）业务线，覆盖从客户询价到财务结算的全链路。系统以批次（Batch）为业务组织单元，实现邮件智能识别 + API 系统直连的双通道自动化作业。

## 文件说明

| 文件 | 格式 | 内容 |
|------|------|------|
| `特战险系统_业务流程说明.md` | Markdown | 九大业务流程的详细说明，含流程图、步骤详解、条款库解读 |
| `特战险系统_业务流程说明.docx` | Word | 同上，Word 格式可直接用于汇报 |
| `特战险系统_实施路线图.md` | Markdown | 三期 18 个月实施路线图，含里程碑、团队配置、预算对照 |
| `特战险系统_实施路线图.docx` | Word | 同上，Word 格式 |
| `特战险系统_业务流程图.html` | HTML/Canvas | 五张可视化业务流程图，浏览器直接打开 |

## 核心概念

- **Batch（批次）**：业务组织单元，一个 Batch 同时产出客户侧 Schedule 和保险公司侧 Placement
- **Schedule**：给船东的单证 = Confirmation of Cover + Debit Note
- **Placement**：给保险公司的单证 = Closing Advice + Credit Note
- **Endorsement**：给船东的批单（修改 Schedule）
- **Addendum**：给保险公司的批单（修改 Placement）
- **Co-broker**：共同经纪人，参与排分并分享经纪费
- **Service Fee**：支付给第三方合作方的服务费用

## 文档版本

2025 年 6 月 · 初始版本
