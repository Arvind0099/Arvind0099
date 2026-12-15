<p align="center">
  <img src="./banner.svg" alt="Prashant Singh: Android reverse engineering, application security, Go and Python backend" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/Arvind0099?tab=repositories">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=00FFA3&center=true&vCenter=true&width=680&lines=Tearing+apart+APKs+one+smali+at+a+time;Ghidra+%7C+Frida+%7C+jadx+%7C+apktool+%7C+Burp;Android+app+security+testing%2C+MASVS-aligned;Go+%26+Python+backends+that+hold+up;16+live+products+on+Cloudflare+Workers" alt="Tearing apart APKs one smali at a time. Ghidra, Frida, jadx, apktool, Burp. Android app security testing. Go and Python backends. 16 live products on Cloudflare Workers."/>
  </a>
</p>

<!-- links:start (portfolio, résumé and email buttons go here later)
<p align="center">
  <a href="https://prashantlabs.me"><img src="https://img.shields.io/badge/portfolio-prashantlabs.me-00ffa3?style=for-the-badge&labelColor=0a1020" alt="Portfolio: prashantlabs.me"/></a>
  <a href="https://prashantlabs.me/resume"><img src="https://img.shields.io/badge/r%C3%A9sum%C3%A9-one_page-00d4ff?style=for-the-badge&labelColor=0a1020" alt="Résumé"/></a>
  <a href="mailto:contact@prashantlabs.me"><img src="https://img.shields.io/badge/email-contact%40prashantlabs.me-a66bff?style=for-the-badge&labelColor=0a1020" alt="Email: contact@prashantlabs.me"/></a>
</p>
links:end -->

<p align="center">
  <img src="https://img.shields.io/badge/based_in-Agra%2C_India-00d4ff?style=flat-square&labelColor=0a1020" alt="Based in Agra, India"/>
  <img src="https://img.shields.io/badge/MSc-Physics-a66bff?style=flat-square&labelColor=0a1020" alt="MSc Physics"/>
</p>

---

### `> cat about.go`

```go
package main

type Engineer struct {
    Name      string
    Roles     []string
    Languages []string
    Toolbox   []string
    Focus     []string
}

func main() {
    me := Engineer{
        Name:      "Prashant Singh",
        Roles:     []string{"Android Reverse Engineer", "Application Security Tester", "Backend Developer"},
        Languages: []string{"Go", "Python", "Smali", "TypeScript", "Java / Kotlin", "C"},
        Toolbox:   []string{"jadx", "apktool", "Ghidra", "IDA", "Frida", "Burp Suite", "Wireshark"},
        Focus:     []string{"AppSec", "Android pentesting", "Reverse engineering", "Go backend"},
    }
    _ = me
}
```

- 🔬 I take Android apps apart, **APK → smali → native libs**, to see how they really work
- 🛡️ **Application security testing**: static and dynamic analysis, traffic interception, auth and storage review, mapped to **OWASP MASVS**
- 🎞️ I study how paid video is protected: **Widevine architecture, CENC / CPIX packaging, licence flows**
- ⚙️ **Backends in Go and Python**: APIs, workers, queues, bots that run 24/7
- 🚀 I ship: **16 live products** on Cloudflare Workers plus self-hosted tools, eight of them open source below

---

### `> ./audit --apk target.apk`

How I work through an Android app, start to finish:

```mermaid
flowchart LR
  A["Recon<br/>manifest, permissions,<br/>exported components"] --> B["Static<br/>jadx, apktool, smali,<br/>native .so in Ghidra"]
  B --> C["Dynamic<br/>Frida hooks, ADB,<br/>runtime tracing"]
  C --> D["Network<br/>Burp, TLS and pinning,<br/>API auth and sessions"]
  D --> E["Report<br/>MASVS mapping, severity,<br/>proof of concept, fix"]
```

| Stage | What I check |
| --- | --- |
| **Storage and crypto** | Hard-coded keys, weak modes, secrets in shared preferences, databases and logs |
| **Auth and sessions** | Token handling, request signing, server-side checks that the client can skip |
| **Platform** | Exported activities, services and providers, deep links, WebView settings |
| **Resilience** | Root and tamper detection, obfuscation, what a patched build can do |

---

### `> ls ~/shipped`

Products I designed, built and run. Each repository has the source, tests, CI and a write-up of
how it is built. All eight pass CI. The security notes in each README are where I would start reading.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/uncc"><img src="https://raw.githubusercontent.com/Arvind0099/uncc/main/.github/assets/social-preview.png" alt="UNCC: Unacademy lesson renderer" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/uncc">UNCC</a></b> · <a href="https://github.com/Arvind0099/uncc/releases/latest">download</a><br>
<sub>Rebuilds a lesson as a real 720p MP4 from the player's event log and webcam: live ink, laser, zoom, green-screen keying. 300+ fps, frame-exact regression tests, fits a 512 MB dyno. Go, ffmpeg, x264.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/telebatch"><img src="https://raw.githubusercontent.com/Arvind0099/telebatch/main/docs/images/social-preview.png" alt="TeleBatch: TXT downloader and uploader for Telegram" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/telebatch">TeleBatch</a></b> · <a href="https://github.com/Arvind0099/telebatch/releases/latest">release</a><br>
<sub>Self-hosted TXT downloader and uploader for Telegram: send a .txt of links, every file is downloaded (yt-dlp, HLS), uploaded to your channel and catalogued. Live dashboard, REST API, runs in 512 MB. Python, Pyrogram.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/formwell"><img src="https://raw.githubusercontent.com/Arvind0099/formwell/main/docs/images/dashboard.png" alt="Formwell dashboard" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/formwell">Formwell</a></b> · <a href="https://formwell.arvind.eu.org">live</a><br>
<sub>Form backend for static sites. PBKDF2 passwords, <code>__Host-</code> session cookies, CSRF guard, HMAC-signed webhooks, layered spam filtering. TypeScript, Hono, D1.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/exampulse"><img src="https://raw.githubusercontent.com/Arvind0099/exampulse/main/docs/images/dashboard.png" alt="ExamPulse dashboard" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/exampulse">ExamPulse</a></b> · <a href="https://examfeed.arvind.eu.org">live</a><br>
<sub>Indian exam notices as a JSON API, RSS and JSON Feed. One scraper per site, each tested against saved pages. Worker reads Supabase through row-level security.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/skilldesk"><img src="https://raw.githubusercontent.com/Arvind0099/skilldesk/main/docs/images/dashboard.png" alt="SkillDesk dashboard" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/skilldesk">SkillDesk</a></b> · <a href="https://ssc.arvind.eu.org">live</a><br>
<sub>SSC typing and stenography practice with exam-style scoring. The daily leaderboard is re-scored on the server from the typed text, so a client cannot post a fake score.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/lumen-studio"><img src="https://raw.githubusercontent.com/Arvind0099/lumen-studio/main/docs/images/studio.png" alt="Lumen Studio" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/lumen-studio">Lumen Studio</a></b> · <a href="https://lumen.arvind.eu.org">live</a><br>
<sub>AI image and writing studio with an OpenAI-compatible API. Engine pool with shared state in KV, streaming chat, per-IP rate limits.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/gharnaksha-3d"><img src="https://raw.githubusercontent.com/Arvind0099/gharnaksha-3d/main/docs/images/plan-and-model.png" alt="GharNaksha 3D plan and model" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/gharnaksha-3d">GharNaksha 3D</a></b> · <a href="https://maps.arvind.eu.org">live</a><br>
<sub>House-plan designer: automatic 2D plans and a 3D walk-through from one JSON model. Plain ES modules and three.js, no build step.</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Arvind0099/kundali-pro"><img src="https://raw.githubusercontent.com/Arvind0099/kundali-pro/main/docs/images/charts.png" alt="Kundali Pro divisional charts" width="100%"></a><br>
<b><a href="https://github.com/Arvind0099/kundali-pro">Kundali Pro</a></b> · <a href="https://kundali.arvind.eu.org">live</a><br>
<sub>Vedic birth-chart engine computed from an ephemeris. One pure JavaScript engine shared by the browser, the Worker API and the tests.</sub>
</td>
</tr>
</table>

<!-- more-products (link to the full list goes here later)
<p align="center"><sub>All 16 live products are on <a href="https://prashantlabs.me/#work">prashantlabs.me</a>.</sub></p>
-->

---

### `> ls ~/stack`

**Reverse engineering and security**

<p>
  <img src="https://img.shields.io/badge/Ghidra-E21B1B?style=for-the-badge&logoColor=white" alt="Ghidra"/>
  <img src="https://img.shields.io/badge/jadx-0B0F19?style=for-the-badge&logo=android&logoColor=3DDC84" alt="jadx"/>
  <img src="https://img.shields.io/badge/apktool-0B0F19?style=for-the-badge&logo=android&logoColor=3DDC84" alt="apktool"/>
  <img src="https://img.shields.io/badge/Smali-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Smali"/>
  <img src="https://img.shields.io/badge/Frida-EF6456?style=for-the-badge&logoColor=white" alt="Frida"/>
  <img src="https://img.shields.io/badge/IDA-0B0F19?style=for-the-badge&logoColor=white" alt="IDA"/>
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark"/>
  <img src="https://img.shields.io/badge/OWASP_MASVS-0B0F19?style=for-the-badge&logo=owasp&logoColor=white" alt="OWASP MASVS"/>
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux"/>
</p>

**Languages**

<p>
  <img src="https://skillicons.dev/icons?i=go,python,ts,js,java,kotlin,c,bash&theme=dark" alt="Go, Python, TypeScript, JavaScript, Java, Kotlin, C, Bash"/>
</p>

**Backend, infra and data**

<p>
  <img src="https://skillicons.dev/icons?i=cloudflare,workers,fastapi,docker,linux,nginx,redis,postgres,mongodb,supabase,githubactions&theme=dark" alt="Cloudflare, Workers, FastAPI, Docker, Linux, Nginx, Redis, PostgreSQL, MongoDB, Supabase, GitHub Actions"/>
</p>

---

### `> ls ~/lab`

| Area | What I work on |
| --- | --- |
| 📱 **Android RE** | APK unpacking, smali reading and patching, native `.so` analysis in Ghidra, Frida hooking |
| 🛡️ **AppSec** | Mobile and web pentesting, traffic analysis with Burp, findings with a proof of concept and a fix |
| 🎞️ **Media security** | Widevine CDM architecture, CENC / CPIX packaging, DASH and HLS licence flows |
| ⚙️ **Backend** | Go and Python services, REST APIs, workers, Docker deployments, Cloudflare Workers |
| 🤖 **Automation** | Telegram bots in Go and Python with async job queues |

---

<!-- hire:start (open-to-work section goes here later)
### `> ./hire`

Looking for a full-time role in **application and mobile security**: Android app testing,
penetration testing and reverse engineering. Backend work in Go or Python is a good second fit.

<p align="center">
  <a href="https://prashantlabs.me"><b>prashantlabs.me</b></a> · <a href="https://prashantlabs.me/resume"><b>résumé</b></a> · <a href="mailto:contact@prashantlabs.me"><b>contact@prashantlabs.me</b></a>
</p>
hire:end -->

<p align="center">
  <img src="https://img.shields.io/badge/research_is_for_learning_%26_authorised_testing_only-0a1020?style=flat-square" alt="Research is for learning and authorised testing only"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ffa3,50:00d4ff,100:a66bff&height=110&section=footer" width="100%" alt=""/>
</p>
