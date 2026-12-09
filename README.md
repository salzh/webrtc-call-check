# WebRTC Call Check

**One page that tells you why the call fails.**
**网页电话自检：一页看清为什么打不通。**

Single file. No backend. Nothing uploaded. Works offline once opened.

单文件，无后端，不上传任何数据；打开就能跑。

---

## Why this exists / 为什么做这个

When a web call does not work, the report you usually get is *"it doesn't work here"*. That tells you nothing.
The cause is almost always one of five things: no mic permission, no playback, no ICE candidates, a NAT that forbids direct media, or a codec the far end cannot accept.

网页电话打不通的时候，通常只能听到一句“我这儿就是打不通”。这句话里没有任何信息。
真正的原因基本上只有五种：没有麦克风权限、听不到声音、收不到 ICE 候选、NAT 不允许直连、编码对不上。

This page checks all five and gives you a report the other side can act on.

这一页把这五项一次跑完，最后给你一份对方能直接拿来处理的报告。

---

## Start in 30 seconds / 30 秒开始

```bash
git clone https://github.com/salzh/webrtc-call-check.git
cd webrtc-call-check
python3 -m http.server 8080
# open http://localhost:8080/
```

`localhost` counts as a secure context, so the microphone works. **Opening the file directly with `file://` will block the mic** on most browsers.

`localhost` 被视为安全上下文，麦克风可用。**用 `file://` 直接打开，多数浏览器会拒绝麦克风。**

Production / 线上部署：put it behind HTTPS and you are done. Any static host works — GitHub Pages, an object store, or your own nginx.

放到 HTTPS 后面就行，任何静态托管都能用。

---

## What it checks / 检查什么

| Check 检查项 | What it answers 它回答什么 |
|---|---|
| Environment 环境 | Browser, platform, whether the page is a secure context 浏览器、平台、是否安全上下文 |
| Microphone 麦克风 | Permission granted? Which device? 权限有没有、用的哪个设备 |
| Playback 播放 | Can this device actually output audio? 这台设备到底能不能出声 |
| ICE 候选 | How many `host` / `srflx` / `relay` candidates — the core signal ICE 候选的构成，最关键的一项 |
| NAT guess NAT 推断 | Direct media possible, or relay required? 能不能直连，还是要中继 |
| Repeated runs 连测 | Success rate over N runs, plus failure reasons 跑 N 次的成功率与失败原因 |
| Codecs 编码 | Audio codecs the sender supports 发送端支持的音频编码 |

---

## How to read the ICE result / 怎么看 ICE 结果

| What you see 看到的 | What it means 含义 | What to do 怎么办 |
|---|---|---|
| Only `host` 只有 host | Symmetric NAT, or UDP blocked 对称 NAT，或 UDP 被封 | Direct media is out. Relay or fallback required 直连没戏，上中继或兜底 |
| `host` + `srflx` | Public mapping exists, direct media likely 有公网映射，大概率能直连 | Try direct first 先试直连 |
| `relay` present 有 relay | Worst case still connects 最差也能通 | Keep relay as fallback 把中继留作兜底 |

> This is an empirical guess from candidate composition, **not** a formal RFC 3489 NAT-type test. RFC 3489 has been deprecated for good reasons.

> 这是根据候选构成做的经验推断，**不是** RFC 3489 的正式 NAT 类型判定。那套方法早已废弃。

---

## Why repeated runs matter / 为什么必须连测

Media from one country to another does not take a fixed path. Every dial and even every page reload can land on a different route: direct once, relay next time. A single successful test proves nothing, and a single failure proves nothing either.

跨国的媒体路径不是固定的——每次拨号、甚至每次刷新，走的线路都可能不同。这次直连、下次中继。所以**单次成功不代表能用，单次失败也不代表坏了**。

Run it 10 or 20 times and look at the distribution. That number is what you quote to a customer, not "it worked when I tried".

连跑 10 次或 20 次，看分布。你跟客户说的是这个成功率，不是“我刚才试通了”。

---

## FAQ / 常见问题

**Zero candidates / 一个候选都没有**
UDP is blocked or every STUN is unreachable. Try a TURN server, another network, or a TCP transport.
UDP 被封，或所有 STUN 都不可达。换 TURN、换网络，或改用 TCP 传输。

**Microphone blocked / 麦克风被拒**
Not a secure context. Use `https://` or `localhost`. System-level mic permission also applies.
页面不是安全上下文。用 `https://` 或 `localhost`；另外系统层也要允许麦克风。

**Connects then drops / 刚连上就断**
Usually symmetric NAT without relay, or an ICE restart, or a codec the far end refuses (488).
多半是对称 NAT 又没有中继，或发生 ICE 重启，或对端不接受该编码（488）。

**Works sometimes / 时好时坏**
The route is not fixed. Run the series and look at the distribution, not a single result.
路由不固定。跑连测看分布，别信单次结果。

---

## Privacy / 隐私

Everything runs in your browser. No request leaves the page except the STUN/TURN lookups you configure yourself. The report stays local until you copy it.

全部在浏览器里跑。除了你自己填的 STUN/TURN，不发任何请求。报告只在你本地，直到你复制它。

---

---

## Maintenance / 维护

This is a tool I use in my own deployments. I fix it when it breaks on something I hit, not on a schedule.
No roadmap, no promised response time on issues. PRs welcome, may not be merged.

这是我自己部署时用的工具。我遇到问题就顺手修，不按计划推进。
没有路线图，也不承诺 issue 的响应时间。欢迎 PR，但不一定合并。

唯一的需求来源是真实的调试现场——不是"让项目保持活跃"。

---

## Live demo / 在线演示

GitHub Pages, branch deploy — no build step, nothing to compile.

GitHub Pages 分支部署，没有构建步骤：

Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)`.

Then open `https://<account>.github.io/webrtc-call-check/`.

## License / 许可

MIT. Use it, fork it, ship it inside your own product.

MIT。可以随便用、随便改、装进你自己的产品里。

---

Built for real deployments, not demos. If you need the multi-tenant version with provisioning, QR onboarding, and fallback chains, see the full version: <https://s.erzhongtech.com:4430/c/pbxnew>

为真实部署做的，不是演示玩具。需要多租户、扫码开通、兜底链那一套完整版，看这里：<https://s.erzhongtech.com:4430/c/pbxnew>
