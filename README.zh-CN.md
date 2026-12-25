# NeoIndustrial 企业版 · 下载 / 试用 / 授权

**中文** | [English](README.md)

> **NeoIndustrial** 是一套跑在工厂现场的工业数据采集与智能分析平台（Web 企业版，闭源商业软件）。
> 本仓库只做一件事：发布**企业版安装包**和**试用 / 授权说明**。
>
> 开源社区版（Windows 桌面采集器，AGPL-3.0）在另一仓库：
> [github.com/18354356258/NeoIndustrial](https://github.com/18354356258/NeoIndustrial) ｜ [gitee.com/JEDI_MASTER/neoIndustrial](https://gitee.com/JEDI_MASTER/neoIndustrial)

---

## 🔖 当前版本：v3.30.08（2026-12-25）

| 平台 | 安装包 | 大小 | SHA256 |
|---|---|---|---|
| Windows x64 | `NeoIndustrial_Windows_v3.30.08_20261225_win-x64.zip` | 335 MB | `46f0c48a274b4bfca8778d31531cf0a25bb4df128050ae966757db3050e64e02` |
| 信创 Linux x64 | `NeoIndustrial_Linux_Xinchuang_v3.30.08_20261225.tar.gz`（本地包名 `NeoIndustrial_信创自测包_v3.30.08_20261225.tar.gz`） | 349 MB | `3f2480885d65aee60227cfb56ed1a1445bff9905f7b379fde163faef0ed9269d` |

**下载**：

- GitHub Releases（完整单文件）：[→ Releases 页面](https://github.com/18354356258/neoindustrial-releases/releases)
- Gitee Releases（镜像）：[→ v3.30.08](https://gitee.com/JEDI_MASTER/neoindustrial-releases/releases/tag/v3.30.08)

> **Gitee 分卷说明**：Gitee 的 Release 附件单文件限 **100 MB**，所以两个大包在 Gitee 上以 90 MB 分卷发布（`…zip.001`~`…004`、`…tar.gz.001`~`…004`）。请下载同一包的**全部分卷**后合并，合并后的 SHA256 见上表：
>
> - Windows：`copy /b NeoIndustrial_Windows_v3.30.08_20261225_win-x64.zip.001 + ….002 + ….003 + ….004 NeoIndustrial_Windows_v3.30.08_20261225_win-x64.zip`（或用 7-Zip / WinRAR 打开 `.001` 直接解压）
> - Linux：`cat NeoIndustrial_Linux_Xinchuang_v3.30.08_20261225.tar.gz.00[1-4] > NeoIndustrial_Linux_Xinchuang_v3.30.08_20261225.tar.gz`

---

## 🖼 界面

**登录页**（英文界面）

![NeoIndustrial 登录页](screenshots/login.png)

**AI 干活**（Hermes Evolution：一句话 → 拆任务 → 调工具 → 出看板）

![NeoIndustrial AI 页面 · 干活中](screenshots/ai-working.png)

---

## 先说清楚：这是什么、不是什么

**是**——一套已经在工厂里跑着的平台：数据采集 → 语义建模 → 数据源与分析 → AI 助手（取数、分析、出看板/报告）→ 成果交付，一个进程、浏览器访问。

**真实部署现场**（论文口径，2026-12）：

- 山东一家铝挤压工厂，**一条**铝挤压线：6 台设备、262 个点位、30 个生产级协议驱动、253 个 MCP 工具；
- 平台经历 419 次版本迭代、463 条自动化回归断言；
- 读路径（查数、看板、报告）每天在生产里用；
- **写路径（改参数、下发程序、启停）完整实现并在测试通道里验证过，但从未在生产机床上执行过任何一个动作**——一帧发出去的报文收不回来，程序装进机床就开始削了，所以没有做「自动执行」。

**不是**——不是「AI 全自动工厂」，也不是「通过认证 / 官方测评」：

- 写操作必须过命令单：试运行、指定人审批、有效期（TTL）、联锁与熔断、回读对账五判定；
- 论文是 AAAI-27 Bridge 的 non-archival 论文（见下），不是 AAAI 主会；
- 企业版**不开源**，是商业授权软件（见 [EULA](EULA.md)）。

> 数字口径提示：上面是**论文投稿时（2026-12）的快照**。当前版本更大——267 个内置 MCP 工具、24 个可采集驱动（内置 21 + 随包插件 3）、9 类语义实体 / 17 种变量关系 / 12 种事件处理方式。论文里写 253 个工具，是因为论文只认当时那个版本的数字。

---

## ⚖️ 使用限制与法律声明（重要）

> **下载、安装、复制或运行本软件，即视为您已阅读、理解并同意受 [《最终用户许可协议（EULA）》](EULA.md) 及以下全部条款约束。如不同意，请勿下载、安装或使用本软件。**

未经许可方书面同意，**禁止**下列任何行为：

- **逆向工程**：反编译、反汇编、反向工程本软件，或试图获取其源代码；
- **修改**：修改、翻译、改编本软件，或基于本软件制作衍生作品；
- **规避技术保护**：破解、绕过、删除或以任何方式规避授权校验、机器码绑定、试用期限制等技术保护措施；
- **出租 / 分发**：出租、出借、出售、转让、分发本软件或授权码，或将本软件作为服务提供给第三方；
- **抹除标识**：移除或修改本软件中的版权、商标及其他权利标识；
- **违法用途**：将本软件用于任何违反中华人民共和国法律法规的用途。

**法律责任**：违反上述任一条款的，许可方有权立即终止您的使用许可，并保留依据《中华人民共和国著作权法》《计算机软件保护条例》《中华人民共和国反不正当竞争法》等法律法规追究法律责任的权利，包括要求停止侵权、消除影响、赔偿损失及合理的维权费用；涉嫌犯罪的，依法移送司法机关处理。

**关于试用**：未激活时的 30 天试用（设备 2 台、用户 2 人）仅供评估；不得通过修改、绕过试用限制等方式延长试用或规避限制。

---

## 📦 下载与安装

### Windows x64

1. 下载 zip，解压到任意目录（如 `D:\NeoIndustrial`）
2. 双击 `start.bat`
3. 浏览器打开 <http://localhost:5160>
4. 初始账号 `admin` / `admin@123`（**首次登录后请立即修改密码**）

> 需要 Windows 10 / 11 或 Server 2016+（x64）；自带 .NET 运行时与 MySQL，无需另外安装。

### 信创 Linux x64

```bash
sudo mkdir -p /opt/NeoIndustrial/Data
sudo tar -xzf NeoIndustrial_信创自测包_v3.30.08_20261225.tar.gz -C /opt/NeoIndustrial
# 然后按包内《安装部署说明》《部署自检清单》操作（SELinux 处理、systemd 托管、升级回滚）
```

- 包内文档：《安装部署说明》《部署自检清单》《系统使用手册》《版本切换与升级手册》等。
- 支持信创环境（麒麟 + 达梦/MySQL 等，按《安装部署说明》为准）。

---

## 🎫 试用与授权

| 状态 | 限制 |
|---|---|
| **未激活（试用）** | 自首次启动起 **30 天**；最多 **2 台设备**、**2 个用户** |
| **试用到期未激活** | 除激活页（`/activation`）外不可进入系统 |
| **已激活** | 按授权码的授权范围（设备数 / 有效期）使用 |

**怎么激活**（离线 RSA 授权，机器码绑定，不需要联网）：

1. 登录后打开 `/activation` 页面 → 复制**机器码**；
2. 把机器码发到下面的联系方式；
3. 收到**授权码** → 粘贴到激活页 → 激活。

**试用延期 / 购买授权 / 授权咨询**：📮 `751326339@qq.com`　📞 `18354356258` / `18854344113`（张成龙，微信同号）

---

## 📄 论文与视频

**论文**（AAAI-27 Bridge Programme *From Agent Benchmarks to Deployment Evidence*，Bench2Evidence，Montréal，2027-02-16/17，non-archival，**Poster #79 · Accept**）：

> *Deployment Evidence from a Live Industrial Platform: Tool Gating, Execution Governance, and What We Refused to Automate*
> Chenglong Zhang, Luchang Cui — Shandong Innovation Precision Technology Co., Ltd.

- 论文 PDF（8 页）/ A0 海报 / 15 分钟宣讲视频：
  [GitHub · `academic/`](https://github.com/18354356258/NeoIndustrial/tree/main/academic) ｜ [Gitee · `学术材料/`](https://gitee.com/JEDI_MASTER/neoIndustrial/tree/master/学术材料)
- 另有一篇 2 页实践者声明（#13）获 **Accept as Statement of Interest**。

**视频**

| 视频 | 时长 | 语言 | 链接 |
|---|---|---|---|
| AAAI-27 Bridge 宣讲（Bench2Evidence） | 15:01 | 英文讲解 + 中英字幕 | [GitHub](https://github.com/18354356258/NeoIndustrial/blob/main/academic/NeoIndustrial_AAAI27_BridgeB2_talk_15min_EN.mp4) |
| NeoIndustrial 平台全流程演示 | 9:10 | 中文旁白 + 中英字幕 | [v3.30.08 Release 附件](https://github.com/18354356258/neoindustrial-releases/releases) |

---

## ⚖️ 许可

- **企业版**：闭源商业软件，使用受 [最终用户许可协议（EULA）](EULA.md) 约束；未获授权仅可用于 30 天试用评估。
- **社区版**（另一仓库）：Windows 桌面采集器，AGPL-3.0 开源。
- 随包第三方组件许可见包内 `licenses/` 目录。

## 📬 联系

📮 `751326339@qq.com`　📞 `18354356258` / `18854344113`（张成龙，微信同号）

GitHub：[18354356258/NeoIndustrial](https://github.com/18354356258/NeoIndustrial) ｜ Gitee：[JEDI_MASTER/neoIndustrial](https://gitee.com/JEDI_MASTER/neoIndustrial)
