<div align="center">

# Hi, I'm Ade-hale <img align="absmiddle" src="./assets/icons/sparkles.svg" width="26" height="26" alt="">

[简体中文](./README.md) · **English**

**Reproduce first, fix with evidence.** Turn complex problems into small, verifiable steps.

<img align="absmiddle" src="./assets/icons/map-pin.svg" width="20" height="20" alt=""> China · <img align="absmiddle" src="./assets/tech/java-badge.svg" width="22" height="22" alt=""> Java · <img align="absmiddle" src="./assets/tech/python-badge.svg" width="22" height="22" alt=""> Python · <img align="absmiddle" src="./assets/tech/go-badge.svg" width="22" height="22" alt=""> Go · <img align="absmiddle" src="./assets/tech/typescript-badge.svg" width="22" height="22" alt=""> TypeScript · <img align="absmiddle" src="./assets/tech/javascript-badge.svg" width="22" height="22" alt=""> JavaScript

<img align="absmiddle" src="./assets/icons/globe.svg" width="20" height="20" alt=""> **[Personal site →](https://ade-hale.github.io)** · [Open source ↓](#open-source)

</div>

---

### <img align="absmiddle" src="./assets/icons/compass.svg" width="20" height="20" alt=""> What I'm Working On

I focus on the AI assistant ecosystem, messaging platform integrations, and agent tooling — mainly in Java / Python / Go, and in TypeScript / JavaScript for projects such as OpenClaw.

My public contributions include OpenClaw and Spring AI: finding the root cause, making small and complete fixes, adding regression tests, and verifying against real environments rather than only making unit tests pass.

I like to start from a concrete problem: reproduce it, break it down, ship a small verifiable version, then keep improving it.

### <img align="absmiddle" src="./assets/icons/rocket.svg" width="20" height="20" alt=""> My Projects

#### <img align="absmiddle" src="./assets/icons/puzzle.svg" width="18" height="18" alt=""> [dsh-skill-conflicts](https://github.com/Ade-hale/dsh-skill-conflicts)

**Group installed skills by capability, and flag the overlapping ones.** A DeepSeek Harness tool that reads the current skill directory, groups skills by capability (web search, deep research, code review, browser, Git, memory, and more), and marks any group with two or more members as potentially redundant.

Every entry carries its source (bundled / user / project / custom), so you can tell where a skill came from before removing it. Grouping is heuristic — flagged items are *suspected* overlaps, not confirmed conflicts.

[How to use it →](https://github.com/Ade-hale/dsh-skill-conflicts#用法)

#### [Pawlish](https://github.com/Ade-hale/pawlish)

**Check the gate rules before you submit.** Deterministic PR preflight against the target repository's own rules (19 built-in presets), proof bound to the current HEAD and marked stale when it moves, unverified items stated plainly. v0.1.0 released; listed on GitHub Marketplace as [Pawlish PR Check](https://github.com/marketplace/actions/pawlish-pr-check).

#### [Cinnagraph](https://github.com/Ade-hale/cinnagraph)

**A Spring project, drawn as a graph you can trace.** Follow an endpoint down to its implementation, tables, and topics; check the blast radius before you change anything; keep architecture rules as a runnable check. Aspects and string-based reflection are linked statically, with an optional runtime agent when you want ground truth — runtime wins on conflict. v1.0.0 released.

#### [triggercheck](https://github.com/Ade-hale/triggercheck)

**Two skills. One trigger. Who answers?** Detects skills whose trigger descriptions compete for the same request: hard conflicts you can trust, suspected ones as a candidate list.

#### [Tongwen](https://github.com/Ade-hale/tongwen)

**One script for every agent.** Cross-agent config doctor and sync: read-only checks first, dry-run by default, conflicts never overwritten, secrets never synced automatically.

### <img align="absmiddle" src="./assets/icons/git-pull-request.svg" width="20" height="20" alt=""> <a name="open-source"></a>Open Source

Public work I have submitted — each link goes to the actual change:

**Merged**

| Project | My contribution |
| :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | Skip complete empty histories in Learn from conversations instead of synthesizing a checkpoint or failing the whole run — [PR #217731](https://github.com/openclaw/openclaw/pull/217731) (fixes [issue #217582](https://github.com/openclaw/openclaw/issues/217582), merged 2026-12-11) |
| [Spring AI](https://github.com/spring-projects/spring-ai) | Fix SessionMemoryAdvisor failing to find the session ID on zero-chunk stream completion — [PR #7513](https://github.com/spring-projects/spring-ai/pull/7513) (merged 2026-12-02) |

**In review**

| Project | My contribution |
| :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | Attachment filenames in the Feishu channel — [PR #205415](https://github.com/openclaw/openclaw/pull/205415); explicit errors when browser open with a label fails — [PR #206542](https://github.com/openclaw/openclaw/pull/206542); explicit $skill references expand in isolated cron jobs — [PR #229990](https://github.com/openclaw/openclaw/pull/229990) |
| [Liquibase](https://github.com/liquibase/liquibase) | Stop swallowing releaseLock failures — [PR #8101](https://github.com/liquibase/liquibase/pull/8101) |
| [HikariCP](https://github.com/brettwooldridge/HikariCP) | Prevent concurrent double-close from returning the same physical connection to the pool twice — [PR #2445](https://github.com/brettwooldridge/HikariCP/pull/2445) |
| [gRPC Java](https://github.com/grpc/grpc-java) | RLS cache refresh failures no longer discard still-valid cached data early — [PR #13232](https://github.com/grpc/grpc-java/pull/13232) |
| [Druid](https://github.com/alibaba/druid) | Support parenthesized alter table add column syntax for Dameng and other dialects — [PR #6756](https://github.com/alibaba/druid/pull/6756) |

[All PRs →](https://github.com/pulls?q=is%3Apr+author%3AAde-hale) · [Issue reports →](https://github.com/issues?q=is%3Aissue+author%3AAde-hale)

### <img align="absmiddle" src="./assets/icons/layers.svg" width="20" height="20" alt=""> Tech Focus

| Area | Practice in public projects & contributions |
| :--- | :--- |
| **Java** | Spring AI, Liquibase, and HikariCP fixes |
| **Python / Go** | Automation and agent tooling |
| **TypeScript / JavaScript** | OpenClaw fixes, dsh-skill-conflicts |
| **Messaging integrations** | Feishu / Lark file sending, reply delivery, and attachment metadata |
| **AI agent tooling** | Pawlish, triggercheck, Tongwen, skill conflict detection |

> Understand the problem clearly first, then write a small version you can verify; improve a little with every iteration.

---

<div align="center">

**Happy to talk about AI agent tooling, messaging integrations, and open source.**

[Personal site](https://ade-hale.github.io) · [Repositories](https://github.com/Ade-hale?tab=repositories) · [简体中文](./README.md)

<sub>Get in touch: open an issue or discussion in any of my repositories.</sub>

</div>
