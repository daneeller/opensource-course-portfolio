# 自测报告（07）

本目录归档陈思宇（f25015220）对**自己的项目** `fde-handover-collab`（交房缺陷与整改协同 · 90 分钟 MVP）的自测报告与全套原始证据，依据《测试要求与测试报告规范（1210）》**模板一**填写。

- **测试人 / 作者**：陈思宇（f25015220）
- **被测项目**：<https://github.com/daneeller/fde-handover-collab>（提交 `31b1dba`，2026-12-17 修复后重新部署）
- **线上地址**：<https://handover-defect-mvp.app.workbuddy.host/?sharecode=VEA3NDXHCD>
- **测试日期**：2026-12-17
- **结论**：自测结论 **通过**；审核结论 **通过**；作者签名 / 自审签字均已附（本人手写签名扫描件）

## 文件清单

| 文件 | 说明 | SHA256 |
|---|---|---|
| [`evidence/self_test_report_f25015220_20261217.docx`](evidence/self_test_report_f25015220_20261217.docx) | 自测报告正文（17 页、15 张表、14 张实机截图 + 2 张签名图） | `37e7b40433593a6ed68f632d1e9086d25ba7c0bef42529ed412341d71e820037` |
| [`evidence/self_test_report_f25015220_20261217_preview.pdf`](evidence/self_test_report_f25015220_20261217_preview.pdf) | 同一文档的 PDF 预览版 | `58cb19d76c138549aedb7d8d66671a3e8342880c2e333fbf9c3f331e686fc2cc` |
| [`evidence/results_online.json`](evidence/results_online.json) | 线上实例 69 条 HTTP 实测原始响应（含状态码、耗时、响应体） | `ab717527d0343f6dc703dc717e1607413535a852dc1205c8f7fc24add5fa03fa` |
| [`evidence/results_local.json`](evidence/results_local.json) | 本地源码实例 10 条实测（qwen2.5:1.5b 真实调用 + qwen3.5:4b 复测） | `5dc85c4d969bf70fc528cc466a10bcfa93ab28c907d78bba1ba46a26a753b278` |
| [`evidence/llm_calls_selftest.jsonl`](evidence/llm_calls_selftest.jsonl) | 自测期间 `docs/llm_calls.jsonl` 副本（9 条，含降级与护栏拦截记录） | `f394cc5bf84f34d0a9c74c178466edb8bc4179680844b3ba5917495d33e8ff3f` |
| [`shots/`](shots/) | 报告引用的 17 张真实截屏（headless Chrome 1440×900 访问线上 / 本地实例） | 见报告表内逐条引用 |

## 用例与修复闭环

- **用例**：八方面共 36 条（S1 可运行性 / S2 功能符合性 / S3 真实调用核验 / S4 输出质量 / S5 业务闭环 / S6 异常与边界 / S7 性能与稳定性 / S8 文档与部署），每方面 ≥ 2 条。
- **首轮**（2026-12-17 上午，提交 `bfdce97` 部署版本）：通过 30 / 不通过 6，测出 6 项一般或轻微缺陷（D1–D6：定位卡片 `[object Object]`、Harness 面板不显示总分、无权限角色红条误报、qwen3.5:4b 空 content 降级且默认超时偏短、越权请求未拒绝、README 测试数口径不一致）。
- **修复**（提交 `31b1dba`，同日推送并重新部署，链接与 sharecode 不变）：
  1. `app/ui.html`：新增 `suggestionHtml()` 格式化渲染定位建议；Harness 面板按 `gates/total` 判断是否未运行；`api()` 支持 `silent`，无 `harness:read` 权限时面板给中性提示不弹红条；问答标签支持 `guard`。
  2. `app/llm.py`：请求体加 `"think": false`（修复 qwen3.5 空 content）；默认超时 20s → 60s；新增 `guard_privileged_intent()` 越权意图护栏，祈使型关单/改状态/代签请求返回 `backend=guard`、`outcome=blocked`，不调用模型、不执行写操作，正常政策询问不拦截。
  3. `README.md`：测试数统一为 19 项，补充 `think:false`、越权护栏与超时默认 60s 说明。
  4. `tests/test_llm.py`：新增 2 条越权护栏单测（17 → 19 项，全部通过）。
- **复测**（2026-12-17 下午，同一批 36 条用例，对重新部署后的线上实例与本地实例）：**通过 36 / 不通过 0**；6 项缺陷在报告第三章按「已修复（commit 31b1dba）」留痕，附修复后截图与原始响应。
- **关键复测数据**：健康检查 10 次 136.7–200.5ms（均值 172.3ms）；检索 5 次 171.4–232.0ms；Harness 5/5 关 PASS、100 分；线上规则模式与本地 1.5b 的越权请求均返回 `backend=guard`（0.29ms / 1.16ms）；qwen3.5:4b 在 `think:false` 下 `backend=ollama`（API `elapsed_ms=892.37`，浏览器 4358.18ms）；`python -m unittest discover -s tests` → `Ran 19 tests OK`。

## 签名与证据说明

- 报告第五章「自审确认」的作者签名与自审签字，使用陈思宇本人手写签名扫描件（与互测报告同一份 `sign_chensiyu*.png`，仅裁剪与背景白化，未改笔迹）；签名图同时备份在报告构建目录 `signatures/`。
- 全部实测由陈思宇在 2026-12-17 对本机与线上实例执行；报告为修复后复测的最终记录，首轮缺陷记录保留在第三章以便追溯。
- 原始响应中的令牌、时间戳、耗时均来自实测请求；模型调用日志副本为自测期间工作区日志，测试后工作区日志已还原，不污染仓库。

## 复核方式

```bash
# 文件哈希（应与上表一致）
sha256sum 07-self-test-report/evidence/*

# 线上实例（公开）
curl -s -o /dev/null -w "%{http_code}\n" "https://handover-defect-mvp.app.workbuddy.host/?sharecode=VEA3NDXHCD"

# 修复提交与单测
gh api repos/daneeller/fde-handover-collab/commits/31b1dba --jq '.files[].filename'
gh api repos/daneeller/fde-handover-collab/contents/README.md --jq '.content' | base64 -d | grep -n "19 项"
```
