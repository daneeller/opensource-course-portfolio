# 综合项目安全评估（08）

本目录归档陈思宇（f25015220）完成《开源软件安全治理》课后拓展任务的交付物：
对两个综合项目站点做**只读、产物级**安全评估，产出 SBOM、SCA 与 OpenSSF Scorecard 对照，并给出 10 条发现与修复路线。

- **评估日期**：2026-12-17
- **评估对象**：
  - 目标 A：综合智能体系统 · 选题库 —— <https://multi-agent-cases.app.workbuddy.host/?sharecode=NJ35Z55SX2>（纯静态前端，50 个案例，数据存 `localStorage`）
  - 目标 B：AI 来赛 · 智能体选题库 —— <https://wbapp-9xzmlqnsachfnmbtpkuatc.app.workbuddy.host/?sharecode=2VP7KKPDKQ>（纯静态前端 + WorkBuddy 云 SDK + 离线 Python 参考实现包 `harness-kit.zip`）
- **方法边界**：仅 `GET` 抓取部署产物、查 npm registry / OSV / jsDelivr / GitHub 公开数据；未主动渗透、未尝试口令或爆破分享码、未写入业务数据、未触碰云端后台。两个站点均无公开源码仓库，故 Scorecard 无官方评分，改为按产物可观测项人工预评（7 项可判定检查项全部 0 分，其余 11 项因无仓库不适用，可观测面折算 0/10）。

## 结论摘要

| 项目 | 结果 |
|---|---|
| SBOM | CycloneDX 1.5，合并 18 个组件（第一方 15 / 第三方 2 / 发布包 1），逐件记录 SHA-256、SHA-384、许可与来源；3 份清单随附 |
| SCA | 第三方 `@tencent-ai/workbuddy-analytics@0.1.4`、`@tencent-ai/workbuddy-cloud-sdk@0.1.4`（均 MIT、无传递依赖）；OSV 查询均 0 条已知漏洞；vendor SDK 文件与 npm 0.1.4 tarball 内文件逐字节一致（SHA-256 `fd82877f…`） |
| Scorecard | 无公开仓库，官方工具无法评分；按部署产物可观测项：License / Pinned-Dependencies / Signed-Releases / Security-Policy / Dependency-Update-Tool / SAST / CI-Tests / Code-Review / CII-Best-Practices 均未满足，**可观测面 0/10** |
| 发现 | 10 条：高 2、中 5、低-中 1、低 2（其中 F-05 云侧 RLS / 唯一约束待责任方确认） |
| 治理十句话对照 | 完全符合 2 条（第 6、7），部分符合 3 条（第 1、2、9），不符合 5 条（第 3、4、5、8、10） |
| 总体判断 | 课程演示可用；按“进入真实业务”的标准当前不具备上线条件，先修 P0 三项（锁版本 + SRI、撤客户端管理口令、补安全响应头） |

**P0 三项**：F-01 目标 A 以 CDN `@latest` 引脚本且无 SRI（钉版本 0.1.4 + SRI 或自托管）；F-02 目标 A 管理口令 `admin` 硬编码在 `app.js`、选题名单存 `localStorage`（撤掉前端假鉴权，改由云端 RPC 校验）；F-04 两站均缺 CSP / X-Frame-Options / nosniff / Referrer-Policy / HSTS。

## 文件清单

| 文件 | 说明 | SHA-256 |
|---|---|---|
| [`综合项目安全评估报告_f25015220_陈思宇.docx`](综合项目安全评估报告_f25015220_陈思宇.docx) | 报告正文（17 页、18 张表） | `9450aec50e35d98313da6415d25e00e6ed59d7f99c3b8774eec7e2282e272e74` |
| [`综合项目安全评估报告_f25015220_陈思宇_预览.pdf`](综合项目安全评估报告_f25015220_陈思宇_预览.pdf) | 同一文档的 PDF 预览版 | `30afc68d5cab603d085f82b65aad8c84a1dc844f9f31701f6286d5c48c7f1660` |
| [`综合项目安全评估报告_f25015220_陈思宇.md`](综合项目安全评估报告_f25015220_陈思宇.md) | Markdown 源稿（含全部哈希表与复现命令） | `44686aecf7f039e66e26ee75a39220d483233e62f9415a81299341b3056a424d` |
| [`综合项目安全评估报告_f25015220_陈思宇.html`](综合项目安全评估报告_f25015220_陈思宇.html) | Markdown 渲染的静态 HTML | `b2d9b777dfc28eec7aeae97a97639005e2e103bf0ce336d3a9fa53cc9d6493aa` |
| [`attachments/sbom/cyclonedx_merged.json`](attachments/sbom/cyclonedx_merged.json) | 18 组件合并 SBOM（CycloneDX 1.5） | `b47540f0c30dea28927627a3b54c46c326be6b7d01b32239f6fef90c4b43d0f7` |
| [`attachments/sbom/cyclonedx_targetA.json`](attachments/sbom/cyclonedx_targetA.json) | 目标 A SBOM（6 组件） | `da904634a0714d359382d282308ea37d36c0d681466f493fbe91582c37a4565b` |
| [`attachments/sbom/cyclonedx_targetB.json`](attachments/sbom/cyclonedx_targetB.json) | 目标 B SBOM（12 组件） | `f8d3586759558cd3c8db06fbd42d02b4a2d8b7e901a91934b680104cdec84480` |
| [`attachments/evidence/headers_site1.txt`](attachments/evidence/headers_site1.txt) | 目标 A 原始响应头（证明无 CSP/XFO/nosniff/HSTS） | `eb4110d56cb62d318fecd03e43dc1aca15c707315b0bee274ebdb762f48dc1eb` |
| [`attachments/evidence/headers_site2.txt`](attachments/evidence/headers_site2.txt) | 目标 B 原始响应头 | `8b310253e0459ec653ea12ab697937b2d8a45c12eee1a6ff311d52812b19c8b8` |
| [`attachments/evidence/gate_check.txt`](attachments/evidence/gate_check.txt) | 无分享码访问两站均 403 的门禁核验 | `35e71e879438086af35e53cedb27569198ace50664ad4d24eb37998d371561c9` |
| [`attachments/evidence/osv_query_results.json`](attachments/evidence/osv_query_results.json) | 两次 OSV 查询原始返回（均 0 条） | `69570e06e22d6da64bc730e51812a08bcebf98fa90d490a1fe5fd1d62000aa8c` |
| [`attachments/evidence/npm_metadata_summary.json`](attachments/evidence/npm_metadata_summary.json) | 两包 npm 元数据摘要（dist-tags、许可、`repository: null`、版本列表） | `8b302dd71a0ea327a9b0eeb17bac2d6a81c3d7c209dcd69fef2975c8bb9a607d` |

## 正面控制（已具备）

- 分享码网关：不带 `sharecode` 访问入口返回 403；会话 Cookie 带 `HttpOnly` / `Secure`。
- 输出转义：两站渲染用户登记内容均走文本转义，未发现 `eval` / `innerHTML` 拼接不可信输入。
- 发布包：`harness-kit.zip`（391,426 B，116 项，11 个 Python 文件共 1,032 行）为纯标准库，无第三方依赖；仅有的 `subprocess` 调用（`run.py`、`switch.py`）为固定参数拉起自身，无安装脚本。
- 第三方 SDK：vendor 版本与 npm 0.1.4 官方 tarball 文件一致，许可 MIT、无传递依赖。

## 复核方式

```bash
# 1) 核对文件哈希（应与上表一致）
sha256sum 08-comprehensive-project-security/**/* 08-comprehensive-project-security/*

# 2) 复核 SBOM 组件数与许可
python -c "import json;d=json.load(open('08-comprehensive-project-security/attachments/sbom/cyclonedx_merged.json'));print(len(d['components']))"

# 3) 复核 OSV 结果
cat 08-comprehensive-project-security/attachments/evidence/osv_query_results.json

# 4) 线上门禁（不带分享码应为 403）
curl -s -o /dev/null -w '%{http_code}\n' "https://multi-agent-cases.app.workbuddy.host/"
```

> 声明：本评估为只读产物级评估；F-05（`selections` 表 RLS 与唯一约束）无法从外部验证，已标注“待云侧确认”；“0 条已知漏洞”仅代表 2026-12-17 当日 OSV 数据源查询结果。
