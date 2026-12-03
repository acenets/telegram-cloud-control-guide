# ACE TG (TG MATRIX) — Telegram / 纸飞机 / 电报云控多开、TG 群发、AI 炒群与自动化引流获客系统

[![Platform](https://img.shields.io/badge/Platform-Cloud%20SaaS%20%7C%20Docker-229ED9?style=flat-square)](https://acetg.net/)
[![Telegram](https://img.shields.io/badge/Telegram-Multi--Account%20%26%20Automation-0088cc?style=flat-square)](https://acetg.net/doc/guides.html)
[![AI Powered](https://img.shields.io/badge/AI-VLM%20Verify%20%26%20Group%20Chat-6366f1?style=flat-square)](https://acetg.net/doc/tg-group-marketing.html)
[![GitBook Handbook](https://img.shields.io/badge/GitBook-官方操作手册-10b981?style=flat-square)](https://acetg.gitbook.io/acetg-handbook/)
[![GitBook Wiki](https://img.shields.io/badge/GitBook-排障与防封百科-f59e0b?style=flat-square)](https://acetg.gitbook.io/telegram-ops-wiki/)

> **中文全称**：ACE TG（TG MATRIX）Telegram / 纸飞机 / 电报云控多开与自动化营销获客平台（Telegram Cloud Control & Multi-Account Marketing Automation SaaS）
> 🌐 **官网主页**：[https://acetg.net/](https://acetg.net/) ｜ 🚀 **控制台入口**：[免费注册 / 登录工作台](https://acetg.net/login.html) ｜ 📖 **在线手册**：[ACE TG 操作手册](https://acetg.gitbook.io/acetg-handbook/) · [TG 排障防封百科](https://acetg.gitbook.io/telegram-ops-wiki/)

![ACE TG 云端多开与自动化营销控制台](./assets/acetg-cloud-dashboard-hero.jpg)

---

## 目录导航

- [为什么需要云端容器化 Telegram / 纸飞机云控？](#为什么需要云端容器化-telegram--纸飞机云控)
- [高频需求与中文搜索场景直达](#高频需求与中文搜索场景直达)
- [本仓库深度实战文档索引](#本仓库深度实战文档索引)
- [分布式独立容器架构](#分布式独立容器架构)
- [核心功能矩阵（6 大增长模块）](#核心功能矩阵6-大增长模块)
- [典型行业落地场景](#典型行业落地场景)
- [高频问题 FAQ](#高频问题-faq)
- [快速开始](#快速开始)

---

## 高频需求与中文搜索场景直达

无论您是在寻找 **TG 云控 / 纸飞机多开 / 电报群发 / AI 炒群 / 频道搬运**，还是解决 **纸飞机收不到验证码 / TG 防封号 / 双向限制解除 / 代理 IP 防关联**，都可以从下表快速定位对应方案：

| 您正在搜索或解决的问题 | 推荐方案与直达入口 |
| :--- | :--- |
| **TG 多开 / 纸飞机多开 / 电报多开 / 协议号云端挂机 / 聚合客服** | [云端独立容器多开与聚合客服方案](https://acetg.net/doc/tg-multi-account.html) ｜ [ACE TG 操作手册](https://acetg.gitbook.io/acetg-handbook/02-multi-account-hosting) |
| **TG 群发 / 纸飞机群发 / 电报私信群发 / 群组定时循环广播** | [TG 群发防封与轮询限频指南](https://acetg.net/doc/tg-bulk-send.html) ｜ [群发与广播 SOP](https://acetg.gitbook.io/acetg-handbook/03-bulk-send-sop) |
| **TG AI 炒群 / 电报自动炒群 / 纸飞机活跃气氛 / Forum 话题群** | [AI 智能导演炒群与单哨兵监听](https://acetg.net/doc/tg-group-marketing.html) ｜ [AI 炒群实操](https://acetg.gitbook.io/acetg-handbook/04-ai-group-chat) |
| **TG 关键词监听截流 / 群成员采集 / AI 过验证加群 / 频道克隆搬运** | [Telegram 增长自动化全链路手册](./docs/03-telegram-growth-automation-playbook.md) |
| **纸飞机收不到短信验证码 / 电报注册登录 / TG 怎么改中文汉化** | [Telegram 收不到验证码 2026 排查 Checklist](./docs/01-telegram-no-sms-code-checklist.md) |
| **TG 防封号 / 电报双向限制 SpamBot 申诉 / 代理 IP 选型 / 新号养号** | [Telegram 多开防封与代理 IP 隔离工程实践](./docs/02-telegram-anti-ban-and-proxy-guide.md) |

---

## 为什么需要云端容器化 Telegram / 纸飞机云控？

对于跨境电商、Web3 社区、独立站与海外服务团队而言，传统本地 **Telegram（纸飞机 / 电报 / TG）多开与群发工具**普遍面临三大瓶颈：

| 对比维度 | 传统本地多开 / 脚本工具 | ACE TG 云端独立容器 SaaS |
| :--- | :--- | :--- |
| **挂机与硬件成本** | 本地电脑需 24H 开机，开 20~30 个客户端即内存爆满 | 7×24H 云端分布式算力托管，电脑/手机浏览器随时管理上千号 |
| **防关联与防封能力** | 多号共享本机硬件指纹与同一 VPN 节点，一封连坐 | 一账号一独立 Docker 容器 + 持久化独立指纹 + 专属静态 SOCKS5/IPv6 主备代理 |
| **风控与过验效率** | 固定话术群发易折叠，自动加群频频卡死在图形/算术验证码 | 多号轮询随机延迟防折叠 + 多模态 AI 视觉自动过验加群 + `@SpamBot` 批量体检 |
| **团队协作与客服** | 聊天记录分散在多台电脑，换设备需反复收短信验证码 | 网页端聚合客服一屏接待，支持 **Passkey 免短信登录** 与协议号批量托管 |

---

## 本仓库深度实战文档索引

本仓库同时沉淀了一线出海团队的 Telegram 排障、防封与增长 SOP，建议收藏查阅：

| 文档 | 核心解决的问题 | 阅读入口 |
| :--- | :--- | :--- |
| **01. 收不到验证码排查清单** | 注册/登录收不到 SMS 短信、+86 拦截、FloodWait 冷却、VoIP 虚拟号避坑 | [阅读排查 Checklist →](./docs/01-telegram-no-sms-code-checklist.md) |
| **02. 多开防封与代理 IP 工程实践** | 批量封号 4 大技术诱因、4 层隔离架构、代理选型表与 `@SpamBot` 英文申诉模板 | [阅读防封与代理指南 →](./docs/02-telegram-anti-ban-and-proxy-guide.md) |
| **03. Telegram 增长自动化手册** | 从 AI 过验加群、活跃成员采集、关键词截流到 AI 炒群与频道克隆全链路漏斗 | [阅读增长自动化手册 →](./docs/03-telegram-growth-automation-playbook.md) |

> 📚 更多在线交互式文档：[ACE TG 官方操作手册（GitBook）](https://acetg.gitbook.io/acetg-handbook/) ｜ [Telegram 排障与防风控速查手册（GitBook）](https://acetg.gitbook.io/telegram-ops-wiki/)

---

## 分布式独立容器架构

```mermaid
flowchart LR
    A["浏览器 Web 控制台<br/>(PC / Mobile 随时访问)"] -->|HTTPS 加密网关| B["SaaS 业务中控<br/>(API + 任务调度 + Redis 队列)"]
    B -->|WSS 实时指令与状态回传| C1["独立容器 #1<br/>独立指纹 + 专属 SOCKS5/IPv6"]
    B -->|WSS 实时指令与状态回传| C2["独立容器 #2<br/>独立指纹 + 专属 SOCKS5/IPv6"]
    B -->|WSS 实时指令与状态回传| C3["独立容器 #N<br/>AI 视觉过验 / 监听 / 群发 / 炒群"]
    C1 --> D(("Telegram Cloud DC"))
    C2 --> D
    C3 --> D
```

![Telegram 多开独立容器隔离架构](./assets/telegram-container-isolation.jpg)

---

## 核心功能矩阵（6 大增长模块）

### 1. 云端 TG 多开与聚合客服面板
- **多方式便捷上号**：支持二维码扫码登录、手机号验证码登录、协议号会话批量导入，以及 **软件托管 Passkey 免短信登录**。
- **硬件级防关联隔离**：一账号一独立 Docker 容器、持久化设备指纹与专属静态代理（支持主备代理故障热切换及高性价比 IPv6 代理）。
- **网页聚合客服工作台**：一屏接待全部多开账号的私信与群聊，内置批量 `@SpamBot` 双向限制体检、资料批量维护、2FA 与多端设备管理。
- 👉 详细方案：[TG 多开与纸飞机多开终极指南](https://acetg.net/doc/tg-multi-account.html)

### 2. TG 群发 / 纸飞机群发 / 电报群发引擎
- 支持 **定向私信精准群发** 与 **群组定时循环广播** 双模式。
- 内置多账号自动轮询分摊、随机发送间隔、多文案模板轮换防折叠与图文发送，遇到限频或双向限制自动熔断保护。
- 👉 实战教程：[TG 群发与电报群发防封指南](https://acetg.net/doc/tg-bulk-send.html)

### 3. AI 智能导演炒群（支持 Forum Topic 话题群）
- **中控 AI 导演 + 单哨兵实时监听**：多角色按设定人设自然互动，遇到群内真人提问立即自然接话，打破冷群僵局。
- 支持 **自有 API Key（BYOK，不扣平台余额）** 与 **平台官方通道** 自由切换；内置「AI 一键生成主题与角色」「AI 继续生成子话题」与启动前对话预演。
- 👉 玩法解析：[TG AI 炒群与社群活跃运营方案](https://acetg.net/doc/tg-group-marketing.html)

### 4. 千群千面关键词监听截流
- 7×24H 毫秒级监听行业大群内的意向关键词（如「求推荐」「怎么买」「找渠道」「报价」）。
- 严格支持 **群内回复 / 定向私信二选一互斥** 与 5~20 秒拟人化延迟，最大化精准转化率同时规避风控。
- 👉 实战攻略：[Telegram 关键词监听自动回复实战](https://acetg.net/doc/tg-keyword-reply.html)

### 5. 活跃成员采集与 AI 视觉过验加群
- **AI 智能过加群验证**：规则引擎直解 + 多模态 AI 视觉大模型自动识别图形验证码、算术题与内联按钮（适配 Rose / Shieldy 等常见机器人）。
- **群成员精准采集**：筛选 `Recently` / 3 天内活跃用户及带 `@username` 真实账号，支持隐藏成员群的发言者采集。
- 👉 采集指南：[TG 群成员采集与 AI 过验加群指南](https://acetg.net/doc/tg-member-extract.html)

### 6. 频道一键克隆与增量同步
- 自动补齐源频道历史图文相册并实时搬运新增动态，自动替换原频道链接、移除竞品水印并追加专属品牌落款。
- 👉 同步方案：[Telegram 频道克隆与矩阵同步方案](https://acetg.net/doc/tg-channel-clone.html)

---

## 典型行业落地场景

- **跨境电商 / 独立站**：垂直行业大群关键词监听截流 + 活跃成员采集轮询私信，将精准流量导入私域客服转化。
- **Web3 / 出海社群**：AI 多角色炒群维持 24H 社区活跃度，配合频道内容矩阵自动同步项目快讯与福利。
- **海外客服与代理团队**：网页端聚合多开统一接待，电脑/手机随时无缝切换，关机不掉线、换人交接无需反复收码。

---

## 高频问题 FAQ

<details>
<summary><strong>Q1：Telegram 账号托管在云端，换电脑或手机需要重新收短信验证码吗？</strong></summary>

不需要。每个账号的会话文件持久化运行在独立云端容器中，您在任何电脑或手机浏览器登录 ACE TG 控制台即可直接操作，彻底摆脱反复收码与异地登录风控；同时支持软件托管 Passkey 免短信安全验证。
</details>

<details>
<summary><strong>Q2：做 TG 多开和群发，怎样才能最大程度避免批量封号？</strong></summary>

核心遵循「四层隔离 + 渐进节奏」：独立容器、固定指纹、1 账号 1 独享静态代理（SOCKS5 住宅或纯净静态 IPv4/IPv6），新号先冷启动养号 3~7 天，群发开启多号轮询与随机间隔。详见 [多开防封与代理 IP 工程实践](./docs/02-telegram-anti-ban-and-proxy-guide.md)。
</details>

<details>
<summary><strong>Q3：注册或登录纸飞机时一直收不到短信验证码怎么办？</strong></summary>

优先排查是否已被已登录设备 App 内通知截流、是否使用了被风控的免费共享节点，或手机运营商屏蔽了国际短信。完整 6 步排查清单请查看 [Telegram 收不到验证码排查 Checklist](./docs/01-telegram-no-sms-code-checklist.md)。
</details>

---

## 快速开始

1. 访问官网 **[https://acetg.net/](https://acetg.net/)** 查看完整产品介绍与演示。
2. 前往 **[控制台免费注册 / 登录](https://acetg.net/login.html)**，绑定独享代理即可一键托管上线。
3. 延伸阅读：
   - 📘 [ACE TG 官方操作手册（GitBook）](https://acetg.gitbook.io/acetg-handbook/)
   - 🛡️ [Telegram 排障与防风控速查手册（GitBook）](https://acetg.gitbook.io/telegram-ops-wiki/)
   - 📚 [官网 13 篇完整 TG 实战攻略百科](https://acetg.net/doc/guides.html)
