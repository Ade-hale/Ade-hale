<div align="center">

# Hi, I'm Jingbo Xu <img align="absmiddle" src="./assets/icons/sparkles.svg" width="26" height="26" alt="">

**简体中文** · [English](./README.en.md)

**先复现，再修复，用证据说话。** 把复杂问题，拆成可以验证的小步。

<img align="absmiddle" src="./assets/icons/map-pin.svg" width="20" height="20" alt=""> China · <img align="absmiddle" src="./assets/tech/java-badge.svg" width="22" height="22" alt=""> Java · <img align="absmiddle" src="./assets/tech/python-badge.svg" width="22" height="22" alt=""> Python · <img align="absmiddle" src="./assets/tech/go-badge.svg" width="22" height="22" alt=""> Go · <img align="absmiddle" src="./assets/tech/typescript-badge.svg" width="22" height="22" alt=""> TypeScript · <img align="absmiddle" src="./assets/tech/javascript-badge.svg" width="22" height="22" alt=""> JavaScript

<img align="absmiddle" src="./assets/icons/globe.svg" width="20" height="20" alt=""> **[个人网站 →](https://ade-hale.github.io)** · [开源贡献 ↓](#open-source)

</div>

---

### <img align="absmiddle" src="./assets/icons/compass.svg" width="20" height="20" alt=""> 我在做什么

我关注 AI 助手生态、消息平台集成与 Agent 工具链，主要用 Java / Python / Go，也用 TypeScript / JavaScript 参与 OpenClaw 等项目。

公开贡献包括 OpenClaw、Spring AI 等项目：定位根因、做范围小而完整的修复、补回归测试，并尽量用真实环境验证，而不只是让单元测试变绿。

我喜欢从具体问题出发：复现、拆解、做出一个能验证的小版本，再继续改进。

### <img align="absmiddle" src="./assets/icons/rocket.svg" width="20" height="20" alt=""> 我的项目

#### <img align="absmiddle" src="./assets/icons/puzzle.svg" width="18" height="18" alt=""> [dsh-skill-conflicts](https://github.com/Ade-hale/dsh-skill-conflicts)

**按能力把已装 skill 分组，标出功能重叠项。** 一个 DeepSeek Harness 工具：读取当前 skill 目录，按能力（联网搜索、深度研究、代码评审、浏览器、Git、记忆等）分组，列出每组成员；同组 ≥2 个即标为疑似冗余。

每条都带来源标记（bundled / user / project / custom），方便在删除前定位它到底来自哪里。分组是启发式判断，标出的只是「疑似」，不是确证冲突。

[查看用法 →](https://github.com/Ade-hale/dsh-skill-conflicts#用法)

#### [Pawlish · 一把过](https://github.com/Ade-hale/pawlish)

**提交 PR 前，先把关口验一遍。** 按目标仓库的规矩做确定性预检（19 个内置 preset），证明绑定当前 HEAD，过期自动标 stale，未验证项如实写明。v0.1.0 已发布，GitHub Marketplace 以 [Pawlish PR Check](https://github.com/marketplace/actions/pawlish-pr-check) 上架。

#### [Cinnagraph · 朱砂](https://github.com/Ade-hale/cinnagraph)

**把 Spring 项目画成一张能追的图。** 接口一路追到实现、表和 Topic，改动前先看影响面，架构规矩写成 check 守着。切面和字符串反射静态连边；想更准可以打开可选的运行时 Agent，冲突时以运行时为准。v1.0.0 已发布。

#### [triggercheck](https://github.com/Ade-hale/triggercheck)

**技能越装越多，别让它们抢同一句话。** 检查多个 skill 的触发描述是否互相抢占：硬冲突可信，疑似项给候选清单。

#### [Tongwen · 同文](https://github.com/Ade-hale/tongwen)

**One script for every agent.** 跨 Agent 配置体检与同步：先只读 doctor，同步默认 dry-run，冲突永不覆盖，密钥永不自动同步。

### <img align="absmiddle" src="./assets/icons/git-pull-request.svg" width="20" height="20" alt=""> <a name="open-source"></a>开源协作

以下是我提交的公开工作，链接可直接查看具体改动：

**已合并**

| 项目 | 我参与的改进 |
| :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | Learn from conversations 遇到完整空历史时跳过该源，不再合成 checkpoint 或导致整轮 run 失败 [PR #217731](https://github.com/openclaw/openclaw/pull/217731)（修复 [issue #217582](https://github.com/openclaw/openclaw/issues/217582)，2026-12-11 合并） |
| [Spring AI](https://github.com/spring-projects/spring-ai) | 修复零 chunk 流完成时 SessionMemoryAdvisor 找不到 session ID 的问题 [PR #7513](https://github.com/spring-projects/spring-ai/pull/7513)（2026-12-02 合并） |

**评审中**

| 项目 | 我参与的改进 |
| :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | 修复飞书渠道发送附件时文件名丢失的问题 [PR #205415](https://github.com/openclaw/openclaw/pull/205415)；浏览器 open 带 label 失败时显式报错 [PR #206542](https://github.com/openclaw/openclaw/pull/206542)；隔离定时任务里显式引用的 $skill 正常展开 [PR #229990](https://github.com/openclaw/openclaw/pull/229990) |
| [Liquibase](https://github.com/liquibase/liquibase) | releaseLock 失败不再被吞掉 [PR #8101](https://github.com/liquibase/liquibase/pull/8101) |
| [HikariCP](https://github.com/brettwooldridge/HikariCP) | 并发 double-close 不再把同一物理连接归还连接池两次 [PR #2445](https://github.com/brettwooldridge/HikariCP/pull/2445) |
| [gRPC Java](https://github.com/grpc/grpc-java) | RLS 缓存刷新失败不再提前丢弃仍有效的缓存 [PR #13232](https://github.com/grpc/grpc-java/pull/13232) |
| [Druid](https://github.com/alibaba/druid) | 达梦等方言支持 alter table add (列) 括号写法 [PR #6756](https://github.com/alibaba/druid/pull/6756) |

[全部 PR →](https://github.com/pulls?q=is%3Apr+author%3AAde-hale) · [问题报告 →](https://github.com/issues?q=is%3Aissue+author%3AAde-hale)

### <img align="absmiddle" src="./assets/icons/layers.svg" width="20" height="20" alt=""> 技术方向

| 方向 | 公开项目与贡献中的实践 |
| :--- | :--- |
| **Java** | Spring AI、Liquibase、HikariCP 修复 |
| **Python / Go** | 自动化与 Agent 工具 |
| **TypeScript / JavaScript** | OpenClaw 修复、dsh-skill-conflicts |
| **消息平台集成** | 飞书 / Lark 文件发送、回复投递与附件元数据处理 |
| **AI Agent 工具** | Pawlish、triggercheck、Tongwen、Skill 冲突检测 |

> 先把问题看清楚，再写一个可以验证的小版本；每次都比上次前进一点点。

---

<div align="center">

**欢迎交流 AI Agent 工具、消息平台集成与开源项目。**

[个人网站](https://ade-hale.github.io) · [浏览仓库](https://github.com/Ade-hale?tab=repositories) · [English](./README.en.md)

<sub>联系我：在任意仓库开 issue 或 discussion 即可。</sub>

</div>
