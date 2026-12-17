# 开源软件与技术 · 学期证据档案

**作者**：陈思宇（daneeller / csy） · **学号**：f25015220
**归档日期**：2026-11-26 · **评分依据**：课程「五维扣分规则」（表2，总分 100）

本仓库按评分规则的五个维度逐项归档可查证据。每个维度一个目录，包含：

- `README.md` — 该维度的结论、证据清单与查证路径；
- `evidence/` — 对应的原始报告 / 数据文件（真实产物，非事后编造）。

**原则**：所有截图为 GitHub 公开页面的真实 headless 截图；所有提交数、检查数、测试结果均可通过链接或仓库历史复核。文档中的时间口径按**字面日历日期**理解。

---

## 五维得分对照（自评）

| 维度 | 满分 | 扣分规则 | 本档案对应目录 | 自评 | 依据摘要 |
|---|---|---|---|---|---|
| 本周更新 | 25 | 无提交扣25；1-2次扣15；3-5次扣8；6次及以上不扣 | [01-weekly-updates](01-weekly-updates/README.md) | 不扣 | 本周（11/24–11/26）fork `cpython` 3 个 commit + PR/评论/CLA/CI 等活动 |
| 测试工具使用报告 | 20 | 明确报告不扣；仅测试材料扣10；未找到扣20 | [02-testing-tool-report](02-testing-tool-report/README.md) | 不扣 | 多份结构化测试报告（最终测试/跨平台/Sanitizer/GIL 验证），均有命令与数据 |
| PR/Issue 截图 | 15 | 未找到扣15；有图片但文件…扣… | [03-pr-issue-screenshots](03-pr-issue-screenshots/README.md) | 不扣 | 9 张真实 GitHub 页面截图（CPython 4 + Flet 4 + CI 1） |
| 综合项目报告与代码 | 20 | 未填项目仓扣20；有仓但报告/代码缺一项扣10；两者都无扣20 | [04-project-reports-code](04-project-reports-code/README.md) | 不扣 | 3 个公开项目仓，均含 README 报告与可运行代码 |
| 前半学期工作量 | 20 | 截至 11/5 无提交扣20；1-2次扣10；3次及以上不扣 | [05-first-half-workload](05-first-half-workload/README.md) | 不扣 | 11/5 前 5 个仓合计 16 次提交（作者 commit 历史可查） |

> 自评仅为对照说明，最终以任课教师判定为准。

---

## 查证入口速查

| 证据类型 | 直达链接 |
|---|---|
| CPython PR #162594（主补丁） | https://github.com/python/cpython/pull/162594 |
| CPython issue #162414（需求来源） | https://github.com/python/cpython/issues/162414 |
| CPython issue #161868（GIL 饥饿复现） | https://github.com/python/cpython/issues/161868 |
| CPython PR #161930（被验证的修复） | https://github.com/python/cpython/pull/161930 |
| GitHub 主页（个人介绍） | https://github.com/daneeller |
| 个人站点 | https://daneeller.github.io |

**PR 最新动态（2026-11-26 查证）**：PR #162594 已由 CPython bot 指派 reviewer
`erlend-aasland`，标签 `awaiting review`，仍为 Open、非 Draft。详见
[01-weekly-updates](01-weekly-updates/README.md) 与截图 `images/pr162594.png`。

---

## 目录结构

```
opensource-course-portfolio/
├── README.md                      本文件
├── 01-weekly-updates/             维度一：本周更新
├── 02-testing-tool-report/        维度二：测试工具使用报告
├── 03-pr-issue-screenshots/       维度三：PR/Issue 截图
├── 04-project-reports-code/       维度四：综合项目报告与代码
├── 05-first-half-workload/        维度五：前半学期工作量
├── 06-additional-deliverables/    增补交付物：互测重跑版 / 部署设计方案 / Ollama 部署 / v2 UI
├── 07-self-test-report/           自测报告：36 条用例（修复后复测通过 36 / 不通过 0）
└── 08-comprehensive-project-security/ 综合项目安全评估：SBOM / SCA / Scorecard（10 条发现）
```

---

## 增补交付物（06）

[06-additional-deliverables](06-additional-deliverables/README.md) 收录五维之外、与测试报告配套的近期产出：
2026-12-17 的互测报告重跑复核版（23 条用例，通过 19 / 不通过 4，结论与审核结论均为通过）、
FDE 上线部署优化设计方案（设计阶段 v1.0）、Ollama 本地部署实践文档，以及 v2 界面截图。
维度二已归档的 12-11 版互测报告原文件保留不动，两版并存。


---

## 自测报告（07）

[07-self-test-report](07-self-test-report/README.md) 归档本人对自己项目 `fde-handover-collab` 的自测报告（2026-12-17，依据 1210 规范模板一，八个方面共 36 条用例，含作者签名与自审签字）：
首轮测出 6 项一般/轻微缺陷 → 当日修复（`fde-handover-collab` 提交 `31b1dba`）并重新部署 → 对同一批用例复测 **通过 36 / 不通过 0**，缺陷清单按「已修复」留痕。
`evidence/` 同时提供 69 条线上原始 HTTP 响应、10 条本地实测（含 qwen3.5:4b）、9 条模型调用日志与 17 张截屏。

---

## 综合项目安全评估（08）

[08-comprehensive-project-security](08-comprehensive-project-security/README.md) 归档《开源软件安全治理》课后拓展任务：对两个综合项目站点（综合智能体系统选题库、AI 来赛选题库）的只读产物级安全评估（2026-12-17）——
CycloneDX 1.5 SBOM（18 个组件，3 份清单）、SCA（OSV 查询 0 条已知漏洞；vendor SDK 与 npm 0.1.4 tarball 逐字节一致）、OpenSSF Scorecard（两站无公开源码仓库，官方无法评分；按可观测面人工预评 0/10，附有仓后复现命令与 6–8 分路线）。
共 10 条发现（高 2 / 中 5 / 低-中 1 / 低 2），治理十句话对照：完全符合 2 条、部分符合 3 条、不符合 5 条；含 Markdown / HTML / DOCX / PDF 报告与 SBOM、响应头、门禁、OSV、npm 元数据原始证据。
