# Telegram / 纸飞机收不到验证码怎么办？2026 实测排查 Checklist

> 🧭 [返回项目主页](../README.md) ｜ 📖 [在线 GitBook 版](https://acetg.gitbook.io/telegram-ops-wiki/01-sms-code-fix) ｜ 🌐 [完整图文百科](https://acetg.net/doc/tg-no-sms-code.html)

注册或登录 **Telegram（纸飞机 / 电报 / TG）** 时卡在验证码界面，是个人用户与出海运营团队最高频的痛点。本文按一线实测**命中率从高到低**整理成可直接勾选的排障清单与症状速查表。

---

## 一、常见症状与优先排查方向

| 遇到的问题表现 | 最常见原因 | 优先处理动作 |
| :--- | :--- | :--- |
| 界面提示 `We've sent the code to the Telegram app` | 该号码已在其他手机/电脑登录，验证码走 App 内推送 | 打开已登录设备的「Telegram」官方对话读取 5 位数字码 |
| 一直转圈 `Connecting...` 或点击发送无反应 | 代理节点脏/被风控，或未开启全局代理 | 更换独享静态 SOCKS5 节点，彻底重启 App 后重试 |
| 倒计时结束依然收不到 SMS 短信 | +86 运营商拦截国际短信 / 手机拦截箱 / 虚拟号段被拉黑 | 检查短信拦截箱、开通国际短信接收，或避开廉价 VoIP 号 |
| 提示 `Too many attempts, please try again later` | 短时间高频点击触发 FloodWait 冷却锁 | 停止点击等待 15~30 分钟（严重需 24 小时），切纯净 IP 再试 |

---

## 二、6 步快速排查 Checklist（按命中率排序）

- [ ] **1. 检查已登录设备 App 内通知（命中率 > 50%）**
  - 只要账号此前在任意手机或电脑登录过，Telegram 默认将 5 位验证码发送到 App 内的「Telegram 官方服务通知」，**不会直接发手机短信**。
  - 若旧设备已丢失，需等待页面出现 `Send the code as an SMS` 按钮后再尝试短信或语音电话验证。

- [ ] **2. 确认使用官方最新手机端 App 触发短信**
  - 新号注册与强制 SMS 短信验证必须在**官方最新版 iOS / Android 客户端**发起；Telegram Web（网页端）与部分桌面端通常无法直接拉起短信下发通道。

- [ ] **3. 更换纯净独享 SOCKS5 / 静态住宅代理**
  - 免费或万人共享机场节点的出口 IP 极易被 Telegram 风控静默丢弃短信请求。
  - 切换为干净的**独享静态代理**后，务必**彻底杀死 App 后台进程重新打开**，再点击获取验证码。

- [ ] **4. 核对手机骚扰拦截箱与国际短信权限**
  - 检查系统自带或第三方安全软件的「骚扰拦截 / 垃圾短信」文件夹。
  - 中国大陆 `+86` 手机号需确认运营商未默认开启「境外来电/国际及港澳台短信拦截」业务。

- [ ] **5. 避免短时间连点重试（防触发 FloodWait）**
  - 连续多次点击发送验证码会直接触发风控冷却。建议换好纯净节点后耐心等待 **15~30 分钟**再重新发起。

- [ ] **6. 避开高危回收 VoIP 虚拟号**
  - 廉价接码平台的回收虚拟号段（如部分低质 Google Voice / TextNow 号段）常已被 Telegram 标记为高危或直接拒发短信。商业主力号优先选用**实体 SIM 卡**或正规托管号。

---

## 三、多账号团队如何彻底告别反复接码？

对于需要管理几十甚至上千个 Telegram 账号的跨境电商、Web3 社区与客服团队，每次换电脑、换员工都重新收短信不仅耗时，还极易触发异地登录风控与冻结。

更稳妥的工程方案是采用 **云端独立 Docker 容器托管 + Passkey / 协议号上号**：
- **一次上号，7×24H 持久在线**：会话运行在独立云端容器，电脑/手机浏览器随时登录管理，换设备免重复收码。
- **支持 Passkey 免短信安全登录**：降低对实体 SIM 卡长期保号的依赖。
- 👉 了解完整方案：[ACE TG（TG MATRIX）云端多开与托管平台](https://acetg.net/) ｜ [登录控制台](https://acetg.net/login.html)

---

## 延伸阅读

- ➡️ 下一篇：[Telegram 多开防封与代理 IP 隔离工程实践](./02-telegram-anti-ban-and-proxy-guide.md)
- 🔗 相关专题：[电报 / 纸飞机 4 种登录方式对比](https://acetg.net/doc/tg-login-guide.html) ｜ [Telegram 防封与双向限制解除](https://acetg.net/doc/tg-anti-ban.html)
- 📖 在线百科：[Telegram 排障与防风控速查手册（GitBook）](https://acetg.gitbook.io/telegram-ops-wiki/)
