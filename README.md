# NeoIndustrial Enterprise Edition · Download / Trial / Licensing

[中文](README.zh-CN.md) | **English**

> **NeoIndustrial** is an industrial data-acquisition and intelligent-analysis platform that runs on the factory floor (Web Enterprise Edition, proprietary commercial software).
> This repository does exactly one thing: publish the **Enterprise Edition installers** and the **trial / licensing notes**.
>
> The open-source Community Edition (Windows desktop collector, AGPL-3.0) lives in a separate repository:
> [github.com/18354356258/NeoIndustrial](https://github.com/18354356258/NeoIndustrial) ｜ [gitee.com/JEDI_MASTER/neoIndustrial](https://gitee.com/JEDI_MASTER/neoIndustrial)

---

## 🔖 Current version: v3.30.08 (2026-12-25)

| Platform | Package | Size | SHA256 |
|---|---|---|---|
| Windows x64 | `NeoIndustrial_Windows_v3.30.08_20261225_win-x64.zip` | 335 MB | `46f0c48a274b4bfca8778d31531cf0a25bb4df128050ae966757db3050e64e02` |
| Linux x64 (Xinchuang) | `NeoIndustrial_Linux_Xinchuang_v3.30.08_20261225.tar.gz` (local package name `NeoIndustrial_信创自测包_v3.30.08_20261225.tar.gz`) | 349 MB | `3f2480885d65aee60227cfb56ed1a1445bff9905f7b379fde163faef0ed9269d` |

**Download**:

- GitHub Releases (complete single files): [→ Releases](https://github.com/18354356258/neoindustrial-releases/releases)
- Gitee Releases (mirror): [→ v3.30.08](https://gitee.com/JEDI_MASTER/neoindustrial-releases/releases/tag/v3.30.08)

> **Gitee split volumes**: Gitee caps each release asset at **100 MB**, so the two large packages are published as 90 MB volumes (`…zip.001`–`…004`, `…tar.gz.001`–`…004`). Download **all volumes** of a package and merge them — the merged SHA256 is in the table above:
>
> - Windows: `copy /b NeoIndustrial_Windows_v3.30.08_20261225_win-x64.zip.001 + ….002 + ….003 + ….004 NeoIndustrial_Windows_v3.30.08_20261225_win-x64.zip` (or open `.001` with 7-Zip / WinRAR to extract)
> - Linux: `cat NeoIndustrial_Linux_Xinchuang_v3.30.08_20261225.tar.gz.00[1-4] > NeoIndustrial_Linux_Xinchuang_v3.30.08_20261225.tar.gz`

---

## 🖼 Screens

**Sign in** (English UI)

![NeoIndustrial sign-in](screenshots/login.png)

**AI at work** (Hermes Evolution: one sentence → plan → tool calls → dashboard)

![NeoIndustrial AI page · working](screenshots/ai-working.png)

---

## What this is — and what it is not

**It is** a platform already running on a factory floor: data acquisition → semantic modelling → datasources & analytics → an AI assistant (queries, analysis, dashboards/reports) → deliverables — all in one process, accessed from a browser.

**The real deployment** (as reported in the paper, Dec 2026):

- one aluminium-extrusion line at a factory in Shandong: 6 machines, 262 tags, 30 production-grade protocol drivers, 253 MCP tools;
- 419 version iterations, 463 automated regression assertions;
- the **read path** (queries, dashboards, reports) is in daily production use;
- the **write path** (changing parameters, downloading programs, start/stop) is fully implemented and has been exercised in a test channel — **but it has never executed a single action on a production machine tool**: a frame already on the wire cannot be recalled, and a program starts cutting the moment it lands on the machine.

**It is not** an "AI-automatic factory", and it is not "certified" by anyone:

- write actions must travel as a ticket — dry run, named approval, TTL, interlocks and breakers, five-verdict reconciliation;
- the paper is a non-archival paper at the AAAI-27 Bridge Programme (see below), not the AAAI main conference;
- the Enterprise Edition is **not open source**; it is commercially licensed software (see [EULA](EULA.en.md)).

> A note on numbers: the figures above are the snapshot from the paper submission (Dec 2026). The current build is larger — 267 built-in MCP tools, 24 collectable drivers (21 built-in + 3 bundled plugins), 9 semantic entity types / 17 variable relation types / 12 event handling modes. The paper cites 253 tools because that is the number at the time it was written.

---

## ⚖️ Usage restrictions & legal notice (important)

> **By downloading, installing, copying, or running the Software you confirm that you have read, understood and agree to be bound by the [End User License Agreement (EULA)](EULA.en.md) and all terms below. If you do not agree, do not download, install or use the Software.**

Without the Licensor's prior written consent, the following are **prohibited**:

- **Reverse engineering** — decompiling, disassembling or reverse engineering the Software, or attempting to derive its source code;
- **Modification** — modifying, translating, adapting the Software, or creating derivative works based on it;
- **Circumventing protection** — cracking, bypassing, removing or otherwise defeating license verification, machine binding, trial-period limits or other technical protection measures;
- **Rental / distribution** — renting, lending, selling, assigning or distributing the Software or license codes, or providing the Software as a service to third parties;
- **Removing notices** — removing or altering copyright, trademark or other proprietary notices in the Software;
- **Unlawful use** — any use that violates the laws and regulations of the People's Republic of China.

**Legal liability** — If you breach any of the above, the Licensor may immediately terminate your license and reserves the right to pursue legal liability under the *Copyright Law of the People's Republic of China*, the *Regulations on the Protection of Computer Software*, the *Anti-Unfair Competition Law of the People's Republic of China* and other applicable laws — including demands to stop the infringement, eliminate the effects, compensate losses and cover reasonable enforcement costs. Suspected criminal offences will be referred to the judicial authorities.

**Trial** — The 30-day unactivated trial (2 devices, 2 users) is for evaluation only; you may not extend or evade the trial limits by modifying or circumventing them.

---

## 📦 Download & install

### Windows x64

1. Download the zip and extract it anywhere (e.g. `D:\NeoIndustrial`)
2. Double-click `start.bat`
3. Open <http://localhost:5160>
4. Initial account `admin` / `admin@123` (**change the password right after first login**)

> Requires Windows 10 / 11 or Server 2016+ (x64). Ships with the .NET runtime and MySQL — nothing else to install.

### Linux x64 (Xinchuang)

```bash
sudo mkdir -p /opt/NeoIndustrial/Data
sudo tar -xzf NeoIndustrial_信创自测包_v3.30.08_20261225.tar.gz -C /opt/NeoIndustrial
# then follow the documents inside the package (SELinux, systemd, upgrade/rollback)
```

- Docs in the package: installation guide, deployment checklist, user manual, upgrade manual (Chinese).
- Xinchuang environments (Kylin + DM/MySQL, etc.) are supported — see the installation guide.

---

## 🎫 Trial & licensing

| State | Limits |
|---|---|
| **Not activated (trial)** | **30 days** from first start; at most **2 devices** and **2 users** |
| **Trial expired** | only the activation page (`/activation`) is reachable |
| **Activated** | as per the license code (device count / expiry) |

**How to activate** (offline RSA license, bound to the machine ID, no internet needed):

1. Open `/activation` after login → copy the **machine ID**;
2. Send it to the contact below;
3. Paste the **license code** you receive into the activation page.

**Trial extension / purchase / licensing questions**: 📮 `751326339@qq.com`　📞 `+86 18354356258` / `+86 18854344113` (Zhang Chenglong, WeChat same number)

---

## 📄 Paper & videos

**Paper** (AAAI-27 Bridge Programme *From Agent Benchmarks to Deployment Evidence*, Bench2Evidence, Montréal, 16–17 Feb 2027, non-archival, **Poster #79 · Accept**):

> *Deployment Evidence from a Live Industrial Platform: Tool Gating, Execution Governance, and What We Refused to Automate*
> Chenglong Zhang, Luchang Cui — Shandong Innovation Precision Technology Co., Ltd.

- Paper PDF (8 pages) / A0 poster / 15-minute talk:
  [GitHub · `academic/`](https://github.com/18354356258/NeoIndustrial/tree/main/academic) ｜ [Gitee · `学术材料/`](https://gitee.com/JEDI_MASTER/neoIndustrial/tree/master/学术材料)
- A 2-page practitioner statement (#13) was also accepted as a Statement of Interest.

**Videos**

| Video | Length | Language | Link |
|---|---|---|---|
| AAAI-27 Bridge talk (Bench2Evidence) | 15:01 | English narration, EN+ZH subtitles | [GitHub](https://github.com/18354356258/NeoIndustrial/blob/main/academic/NeoIndustrial_AAAI27_BridgeB2_talk_15min_EN.mp4) |
| NeoIndustrial platform walkthrough | 9:10 | Chinese narration, ZH+EN subtitles | [v3.30.08 Release asset](https://github.com/18354356258/neoindustrial-releases/releases) |

---

## ⚖️ License

- **Enterprise Edition**: proprietary commercial software, governed by the [End User License Agreement (EULA)](EULA.en.md); without a commercial license it may only be used for the 30-day trial evaluation.
- **Community Edition** (separate repository): Windows desktop collector, AGPL-3.0.
- Third-party component licenses are listed in `licenses/` inside the package.

## 📬 Contact

📮 `751326339@qq.com`　📞 `+86 18354356258` / `+86 18854344113` (Zhang Chenglong, WeChat same number)

GitHub: [18354356258/NeoIndustrial](https://github.com/18354356258/NeoIndustrial) ｜ Gitee: [JEDI_MASTER/neoIndustrial](https://gitee.com/JEDI_MASTER/neoIndustrial)
