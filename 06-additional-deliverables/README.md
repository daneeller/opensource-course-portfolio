# 增补交付物（06）

本目录归档评分五维之外的配套交付物，均为 **2026-12-03 至 2026-12-17** 期间的真实产出：
互测报告的重跑复核版、FDE 上线部署优化设计方案、Ollama 本地部署实践文档，以及 v2 界面截图。

五个维度目录（`01`–`05`）内容未做任何改动。维度二已归档的 12-11 版互测报告仍在
`02-testing-tool-report/evidence/` 原位置保留，本目录的 12-17 版是**另一份独立文件**，不覆盖旧版。

## 文件清单

| 交付物 | 日期 | 一句话说明 | 原始文件 |
|---|---|---|---|
| 互测报告（重跑复核版） | 2026-12-17 | 对李君豪门诊分诊 FDE 线上实例重跑黑盒互测，23 条用例 | [`evidence/mutual_test_report_f25015220_lijunhao_20261217.docx`](evidence/mutual_test_report_f25015220_lijunhao_20261217.docx) |
| 重跑佐证截图 | 2026-12-17 | 线上链接打开、Swagger 文档 | [`evidence/rerun_S3_valid_link.png`](evidence/rerun_S3_valid_link.png)、[`evidence/rerun_S4_swagger.png`](evidence/rerun_S4_swagger.png) |
| FDE 上线部署优化设计方案 | 2026-12-17 | 设计阶段 v1.0，8 章 7 表 | [`evidence/deployment_optimization_design_v1.0.docx`](evidence/deployment_optimization_design_v1.0.docx) |
| Ollama 本地部署实践 | 2026-12-03 | 本机实机截图的操作记录 | [`evidence/ollama_local_deployment_f25015220.docx`](evidence/ollama_local_deployment_f25015220.docx) |
| v2 界面截图 | 2026-12-17 | 科技蓝主题登录页 / 工作台 / 模型状态灯 | [`images/ui_v2_login.png`](images/ui_v2_login.png) 等 3 张 |

---

## 1. 互测报告（重跑复核版，2026-12-17）

- **测试人**：陈思宇（f25015220）　**被测人**：李君豪（f25011424）
- **被测项目**：东湖门诊中心 · 门诊预约与分诊协作智能体系统（线上实例，2026-12-17 重新部署后的版本）
- **依据**：《测试要求与报告规范（1210）》，八个方面逐项记录，每方面不少于 2 条用例
- **结构**：一 基本信息与测试说明 / 二 八方面测试记录 / 三 问题清单（含修复核对） / 四 结论 / 五 审核确认表
- **用例统计**：共 23 条 —— 通过 19 / 不通过 4
- **结论**：通过；**审核结论**：通过；双方手写签名同页；正文 11 页、15 张表
- **校验**：SHA256 `28587f6f1a0ae5b446a32d35ed4ad682097f10655613d20d770c69629f09c333`

与 12-11 版的差异（两版并存，互不替换）：

| 版本 | 归档位置 | 用例 | 口径 |
|---|---|---|---|
| 12-11 版 | `02-testing-tool-report/evidence/mutual_test_report_f25015220_lijunhao.docx` | 27 条：通过 18 / 有条件通过 5 / 不通过 4 | 2026-12-10 至 12-11 对首版线上实例的测试 |
| 12-17 重跑版 | 本目录 `evidence/…_20261217.docx` | 23 条：通过 19 / 不通过 4 | 2026-12-17 对重新部署后实例的复测 |

## 2. FDE 上线部署优化设计方案（设计阶段 v1.0，2026-12-17）

- **对象**：`fde-handover-collab`（交房缺陷与整改协同 · 90 分钟 MVP）的公开上线部署
- **章节**：一 结论先行 / 二 对标依据 / 三 我方现状盘点 / 四 优化目标与设计原则 / 五 分层优化方案（P0–P3）/ 六 目标页面结构与交互 / 七 实施步骤与验收标准 / 八 投入评估与风险控制
- **要点**：后端 15 个 API 与五角色 RBAC、RAG / 知识图谱能力不动，前端补三层门面（品牌化登录页、侧边栏工作台、模型状态灯与智能问答），并在线上配置真实 Ollama 模型；明确不改变 API 契约与响应字段，避免破坏已归档互测报告的结论
- **落地状态**：主题 v2.0（科技蓝）提交 `bfdce97` 已在 `daneeller/fde-handover-collab` 的 `main`；线上地址 <https://handover-defect-mvp.app.workbuddy.host/?sharecode=VEA3NDXHCD>
- **校验**：SHA256 `c91a8595e519975285664fb84666813ffc66a2cfaf8b9f6ffca8ac8c1e2a82ac`

## 3. Ollama 本地部署实践（2026-12-03）

- 依据菜鸟教程 Ollama 教程完成，全文截图均为本机（Windows，NVIDIA RTX 5060 8GB）真实运行画面
- 本机环境：`OLLAMA_MODELS=D:\OllamaModels`；已部署 4 个模型 `qwen2.5:1.5b`、`qwen3.5:4b`、`qwen2.5-coder:7b`、`deepseek-r1:7b`
- 与 FDE 侧的衔接（2026-12-17 实测）：`POST /api/v1/llm/answer` 返回 `backend=ollama`、`model=qwen2.5:1.5b`、`grounded=true`，答案带知识库 fact 编号引用；无需任何云端 API key，模型不可用时自动降级为 RAG 检索
- **校验**：SHA256 `2658305c69db97e1d305d696d6a85e816ae1311c90a0e99b9393e7010197fa15`

## 4. v2 界面截图（2026-12-17）

| 文件 | 内容 |
|---|---|
| `images/ui_v2_login.png` | 登录页：科技蓝 v2.0，深色品牌区（网格纹理 + 冷光晕）+ 亮色表单区 |
| `images/ui_v2_workbench.png` | 工作台：深色导航 `#1a1a2e` + 亮色工作区 `#f8fafc`，激活项高亮 `#4fc3f7` |
| `images/llm_status_local_ollama.png` | 本地实例的模型状态灯：`模型已就绪 · qwen2.5:1.5b` |

均为 headless Chrome 对真实服务渲染结果的截屏。线上未登录访问 `/ui` 会跳转到 `/login`，属预期行为。

---

## 复核方式

```bash
# 文件哈希
sha256sum 06-additional-deliverables/evidence/*.docx

# 线上实例（公开）
curl -s -o /dev/null -w "%{http_code}\n" "https://handover-defect-mvp.app.workbuddy.host/?sharecode=VEA3NDXHCD"

# 设计方案的落地代码
gh api repos/daneeller/fde-handover-collab/commits/bfdce97 --jq '.files[].filename'
```
