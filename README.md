# 小圆圈医研站 MCP · 26 个临床科研工具

[![MCP](https://img.shields.io/badge/MCP-2025--11--25-blue)](https://modelcontextprotocol.io)
[![Transport](https://img.shields.io/badge/transport-streamable__http-green)](https://med.wentangkeji.com/mcp-guide.html)
[![Hosted](https://img.shields.io/badge/ModelScope-Hosted-orange)](https://www.modelscope.cn/mcp)

**一个 URL 接进任意 MCP 客户端，不装任何东西：**

```
https://med.wentangkeji.com/mcp
```

面向临床科研的远程 MCP 服务，26 个工具分 7 个模块：统计检验、生存分析、ROC、样本量估算、PMC 文献检索、期刊档案、个人课题 / 数据集 / 分析结果 / 稿件。

> **数字由统计引擎算，不由模型编。** 每个统计工具返回统计量、置信区间与 P 值（同源推导，不会出现「CI 显著、P 不显著」）；取不到真实计算时直接报错，不给「看起来合理」的估值。

- 接入指南（含全部工具参数说明）：<https://med.wentangkeji.com/mcp-guide.html>
- 机器可读摘要：<https://med.wentangkeji.com/llms.txt>
- 主站：<https://med.wentangkeji.com>

## 快速开始（3 分钟）

### 1. 拿密钥

登录 <https://med.wentangkeji.com> → 打开 `/mcp-access` → 「签发 MCP 密钥」→ 复制 `med_sk_` 开头的字符串（只显示一次）。

不拿密钥也能先看：`initialize` 与 `tools/list` **匿名可达**，智能体能先读到 26 个工具及参数；执行时才要求凭证。

### 2. 填配置

Claude Desktop（`claude_desktop_config.json`）／Cursor（`~/.cursor/mcp.json`）／Cherry Studio（类型选 `streamableHttp`）：

```json
{
  "mcpServers": {
    "xiaoyuanquan-research": {
      "type": "streamable_http",
      "url": "https://med.wentangkeji.com/mcp",
      "headers": { "Authorization": "Bearer med_sk_你的密钥" }
    }
  }
}
```

两个易错点：类型是 `streamable_http`（**不是** `sse`）；`Bearer` 与密钥之间有一个空格。

### 3. 直接说需求

不需要记工具名，智能体自己挑：

- 「这两组基线不均衡，该用 t 检验还是 Mann-Whitney？直接算出来。」
- 「做脓毒症 AKI 早期 CRRT 时机的 28 天死亡多因素分析，要 HR 和 95%CI。」
- 「诊断准确性研究，预估 AUC 0.75、对照组 0.65，α=0.05、power=0.8，样本量要多少？」
- 「找 5 篇 2020 年后脓毒症 AKI 生物标志物的 PMC 全文，要能核对 PMID。」
- 「我的稿子投哪本？IF 3-5、非预警、审稿别超过 3 个月。」

## 工具一览（26）

### 统计计算（11）— 纯计算，不读用户数据

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `recommend_method` | 按变量类型与设计推荐统计方法，并给出应调用的工具名。**不知道用什么检验时先调它** | columns, group_col, value_col, paired |
| `compare_groups` | 两组 t 检验（含配对），报告均数±标准差与 t 值 | group1, group2, paired |
| `mann_whitney` | Mann-Whitney U：偏态／方差不齐／单组 n<30 时替代 t 检验 | group1, group2 |
| `chi_square` | 卡方检验：2×2 或 R×C 列联表（期望频数 ≥5） | observed, project_id |
| `fisher_exact` | Fisher 精确检验：2×2 且任一格期望频数<5 | a, b, c, d, project_id |
| `logistic_regression` | 二分类 Logistic 回归，输出 OR 与 95%CI | X, y, var_names |
| `cox_regression` | Cox 比例风险回归，输出 HR | times, events, X, var_names |
| `kaplan_meier` | 生存曲线与中位生存时间 | times, events, group_ids |
| `roc_analysis` | ROC 曲线、AUC、最佳阈值、敏感度/特异度 | scores, labels |
| `delong_test` | DeLong 检验：两条 ROC 的 AUC 差异 | scores1, scores2, labels |
| `calc_sample_size` | 两组均数／两组率的样本量估算，含脱落率校正 | scenario, mean1, mean2, sd1, sd2, p1, p2, alpha, power, ratio, dropout |

### 文献检索（1）

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `search_literature` | 站内 PMC 全文语料（134,264 篇）检索，返回**带 PMID/PMCID 的真实题录**，可逐条回原文核对 | query, limit |

### 期刊档案（2）— 1011 本期刊，含 IF／分区／审稿周期／录用率／APC／预警标记

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `search_journal` | 按刊名／学科检索，可按 IF 区间、分区、排除预警刊筛选 | keyword, min_if, max_if, quartile, cas_zone, exclude_warning, limit |
| `get_journal` | 单本期刊完整档案：字数与参考文献上限、版面费、审稿周数、国人占比 | name |

### 我的课题（4）— 只读为主，可新建；不提供删除与覆盖

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `list_my_projects` | 列出密钥主人自己的课题及当前阶段（跨用户不可见） | phase, limit |
| `get_my_project` | 课题进度全貌、各阶段产出、关联资产与下一步建议 | project_id |
| `get_my_sap` | 统计分析计划：主要结局、锁定方法、α、本次方法是否判为「偏离计划」 | project_id, method |
| `create_my_project` | 在自己名下新建空白课题 | title, study_design, outcome_type |

### 我的数据集（2）— 只给结构，不给任何一行原始数据

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `list_my_datasets` | 列出自己的数据集及行列数 | project_id, limit |
| `get_my_dataset_schema` | 变量清单与分布摘要（列名／类型／缺失数／极值／均数） | dataset_id |

### 我的分析结果（4）

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `run_dataset_analysis` | 服务端直接读平台内已入库数据，按列名算统计并归档进课题，返回结果编号 | project_id, data_file_id, method, value_col, group_col, outcome_col, title, is_key_result, deviation_reason |
| `save_analysis_result` | 把一次计算连同「工具名＋入参＋数据来源」归档——**稿件数字有出处的唯一入口** | project_id, tool_name, input_args, data_file_id, title, stat_sentence, is_key_result, expected_p, deviation_reason |
| `list_my_analysis_results` | 列出已归档结果，避免重复计算、保证数字一致 | project_id, result_type, limit |
| `get_my_analysis_result` | 取结果详情与可直接引用的标准句式 | result_id |

### 我的稿件（2）

| 工具 | 作用 | 关键参数 |
|---|---|---|
| `list_my_drafts` | 列出稿件标题、字数、状态 | project_id, limit |
| `get_my_draft_outline` | 稿件章节骨架与每节字数，用于查缺补漏 | draft_id, include_content |

## 数据边界

- 密钥绑定**签发它的那个账号**；所有「我的…」工具只返回该账号自己的资产，**他人资产一律拒绝**，没有绕过参数。
- **不含删除／覆盖类工具**；新增能力只有「新建课题」与「归档分析结果」两类。
- 数据集工具只返回**变量结构**，不返回原始数据行——这是刻意边界，不是功能缺失。
- 密钥被吊销／过期／额度用尽时返回原文原因，**不伪装成功**。
- 文献返回带编号的真实题录；统计取不到真实计算时返回错误，不给估值。

## 常见问题

**Q：为什么 `tools/list` 能出来，调用却提示没有密钥？**
A：刻意设计。清单公开（接入前先看清能力），执行才需凭证。

**Q：提示「密钥被上游拒绝（401）」？**
A：确认密钥以 `med_sk_` 开头、未被吊销或过期，且授权域包含你要用的工具。

**Q：大样本计算超时？**
A：Cox 回归等可能超过默认 110 秒，客户端侧超时调到 300 秒后重试。

**Q：和网页端算的结果不一样？**
A：先确认两边是同一个检验与同一个校正选项。工具返回带 `method` 字段，写明实际用的检验（如「Pearson卡方(Yates校正)」）。

**Q：能不能本地跑？**
A：本仓库是**转发壳**源码（工具清单内联，计算全在服务端）。它没有发布到 PyPI，`uvx xiaoyuanquan-mcp` 目前装不上——请直接用上面的远程 URL。自托管需要从本仓库源码构建，仅用于二次开发。

## 相关项目

- 三域医研（临床·基础·转化，含生信）：<https://sanyu.wentangkeji.com>
- 小圆圈医研站（临床科研全流程）：<https://med.wentangkeji.com>

## 许可

本站服务与文档版权归遂宁文堂科技有限责任公司所有；本仓库源码供接入与二次开发参考。
