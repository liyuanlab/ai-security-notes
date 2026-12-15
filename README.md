# 历元AI实验室 · AI安全笔记 · AI Security Notes

历元AI实验室（LiYuanLab）的安全与 AI 工具笔记：**安全技术科普（密码学、漏洞、攻防与行业）**，以及 **AI 工具与智能体的评测和拆解**。只写我们亲手看过、做过的东西，看不清的地方直接写「不确定」。

> 2026-12-14 起仓库由 `tech-notes` 更名为 `ai-security-notes`；原先 4 篇 AI 投资相关文章已迁至 [AI投资笔记](https://github.com/LiYuanLab/ai-invest-notes)，原链接保留迁移说明。

## 安全

| 日期 | 标题 | 一句话 |
|---|---|---|
| 2026-12-15 | [斯诺登事件：来龙去脉与十几年后的持续影响](articles/2026-12-15-snowden-affair-and-legacy.md) | 斯诺登事件系列①：从 CIA/NSA 外包商到香港出逃、莫斯科流亡，主要曝光项目，美国改革的成与不成，以及加密普及、数据主权、AI 时代的回响 |
| 2026-12-15 | [PRISM 与 Upstream 技术细节，及斯诺登事件对中国网络安全政策的影响](articles/2026-12-15-prism-upstream-china-policy.md) | 系列②：702 条下的服务商取数与骨干网截取、XKEYSCORE 与 QUANTUM 注入；以及网信体制、网安法与数据三法、信创与反向归因的来龙去脉 |
| 2026-12-15 | [什么叫"技术归因"？以及中美普通人怎么看本国政府的网络监控](articles/2026-12-15-cyber-attribution-surveillance-views.md) | 系列③：归因的三个层次、常用证据与伪旗难点（APT1 与西工大两例）；两国不同人群对本国监控的主流看法与民调局限 |
| 2026-12-15 | [国密算法与国际算法的技术对比](articles/2026-12-15-sm-crypto-vs-international.md) | 系列④：SM2/SM3/SM4/SM9/ZUC 对 RSA、ECC、SHA-256、AES 的结构、强度与生态差距，以及后量子时代的"密码主权" |
| 2026-12-14 | [从 CTF 到 Pwn2Own：黑客比赛与安全峰会这三十年](articles/2026-12-14-ctf-hacker-conferences.md) | CTF 赛制沿革与 AI 冲击，Black Hat/DEF CON 近十年变化，Pwn2Own、天府杯、GeekPwn(GEEKCON) 三个真实产品破解赛对比 |
| 2026-12-12 | [RFC 是谁定的？读懂 IETF、IRTF、IAB 和互联网标准的来历](articles/2026-12-12-rfc-ietf-how-internet-standards-made.md) | 从 RFC 1(1969) 到 rfc-editor.org 的权威来源, 以及 IETF(工程)/IRTF(研究)/IAB(架构) 三机构分工与互联网标准制定全流程 |
| 2026-12-11 | [后量子密码到底是什么？2027 是"全都要换"的大限吗？](articles/2026-12-11-post-quantum-migration.md) | 讲清后量子(PQC)是什么、与量子通信的区别，澄清"2027 全行业强制"的误解，梳理全球(2030–2035)与中国(国标 2027–2028、金融团体标准)的真实迁移时间表 |
| 2026-12-11 | [从 SSH 密钥到比特币：椭圆曲线、离散对数，和这次"沉睡比特币被唤醒"](articles/2026-12-11-ssh-keys-ecc-quantum-scare.md) | 从 SSH 密钥算法讲起，厘清 RSA(大质数) 与 Ed25519/ECDSA(椭圆曲线离散对数) 的区别、比特币选 secp256k1 的原因，以及这次量子传言下沉睡地址被唤醒的真实机制 |
| 2026-12-11 | [彩虹表为什么过时了：从 rti2 到 hashcat](articles/2026-12-11-rainbow-tables-hashcat.md) | 从防御角度讲清彩虹表原理、为何被加盐与 GPU 淘汰，以及口令存储该用 Argon2id 加随机盐 |
| 2026-12-08 | [为什么搜 A 点进去是 B：SEO 伪装（Cloaking）的原理与检测](articles/2026-12-08-seo-cloaking-detection.md) | 从防御角度讲清伪装怎么区分爬虫与真人，附本机无害实验靶机与两个检测器 |
| 2026-12-07 | [关于 GPG 与 OpenPGP：下载页上的签名到底在验什么？](articles/2026-12-07-gpg-openpgp.md) | 从下载包验签讲起，区分 OpenPGP、SSH 密钥认证和 HTTPS 证书信任 |
| 2026-12-07 | [关于 OWASP：Top 10 之外，开发团队该看什么？](articles/2026-12-07-owasp.md) | 用后台导出示例区分 OWASP 的几类资料，并回顾 SecTools.org 工具目录的沿革 |
| 2026-12-07 | [MD5 算法的前世今生](articles/2026-12-07-md5-past-and-present.md) | 从文件校验到证书碰撞，厘清 MD5 何时还能用、何时该换成 SHA-256 或数字签名 |
| 2026-12-05 | [量子计算离破解比特币还有多远？](articles/2026-12-05-quantum-risk-bitcoin.md) | 区分量子计算的商用门槛与比特币的签名风险，解读后量子迁移与市场为何提前反应 |

## AI 工具与智能体

| 日期 | 标题 | 一句话 |
|---|---|---|
| 2026-11-26 | [智能体框架（Harness）盲测集：10 道“考框架、不考模型”的题](articles/2026-11-26-harness-blind-test.md) | 配合 11-23 那篇评判维度使用的实测题，附评分模板 |
| 2026-11-26 | [本地 PC 操作智能体盲测集：五个维度 11 道题，外加 2 道安全红线](articles/2026-11-26-pc-agent-blind-test.md) | 代码、文件、GUI、浏览器、长链路五维实测，附评分模板 |
| 2026-11-23 | [怎么比较 AI 智能体框架（harness）的强弱](articles/2026-11-23-harness-benchmark.md) | 同一个智能体框架（harness）换一个底层模型，表现可能差很多。所以框架的“强弱”要在控制… |
| 2026-11-23 | [一次理清 Model、Harness、Agent、Skill、MCP 是什么关系](articles/2026-11-23-skill-agent-mcp-harness.md) | 用 AI 工具时，Model、Harness、Agent、Skill、MCP（再加上 Too… |
| 2026-11-23 | [从 SD WebUI 到 ComfyUI：节点式 AI 绘图工具是怎么走红的](articles/2026-11-23-comfyui-history.md) | 很多人用 AI 绘图时，会把 Stable Diffusion、SD WebUI 和 Com… |
| 2026-11-23 | [Codex 直接用还是接进智能体框架？两种用法的区别](articles/2026-11-23-codex-scenarios.md) | 用 Codex 写代码，常见的有两种方式：一种是在电脑上直接用，另一种是接进 Hermes … |
| 2026-11-23 | [DeepSeek Harness（DSH）分析：原理、第三方模型支持，与 Codex / Claude Code / Hermes Agent 对比](articles/2026-11-23-deepseek-harness-analysis.md) | DeepSeek 开源的「一切皆插件」智能体框架；能接第三方模型，用官方 API 时默认上传会话日志 |
| 2026-11-22 | [微信「做个小工具」安装包观察：它是怎么让一句话变成小程序的](articles/2026-11-22-wechat-minitool-teardown.md) | 微信开发者工具定制版 + opencode 改造的 AI 编程助手，产物是小程序 + 云后台 |

## 写作原则

- 只基于公开可得的信息和自己的实测；推断的地方标明是推断。
- 不公开第三方产品的内部接口地址、密钥或未公开的数据。
- 产品会更新，文章注明观察时的版本和日期。

## 关于历元AI实验室

历元AI实验室（LiYuanLab）用 AI 做三件事，各有一个笔记仓库：

- [AI投资笔记](https://github.com/LiYuanLab/ai-invest-notes)：AI 与量化 × 基本面研究的方法论；
- **AI安全笔记**（本仓库）：安全技术科普、AI 工具与智能体的评测；
- [AI游戏开发笔记](https://github.com/LiYuanLab/ai-gamedev-notes)：用 AI 做游戏的技术取舍与美术流程。

实验室官网 [liyuanlab.ai](https://liyuanlab.ai)；产品「历元智能投研系统」见 [invest.liyuanlab.ai](https://invest.liyuanlab.ai)，「历元网络安全威胁情报系统」见 [vul.liyuanlab.ai](https://vul.liyuanlab.ai)。

## 许可

文章与配图采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)：可以转载、引用，请注明出处「历元AI实验室（LiYuanLab）」，不得用于商业用途。

<sub>本仓库内容为技术观察，与投资无关，不构成任何投资建议。文中提及的第三方产品名称及商标归各自所有者所有。</sub>
