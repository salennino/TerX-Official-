<div align="center">
  <img src="https://raw.githubusercontent.com/salennino/TerX-Official-/refs/heads/main/IMG_20261226_173516_906.jpg" alt="TerX Official Logo" width="420" />
  <h1>TerX Official</h1>
  <p><strong>Android System Developer &amp; Creator of Regieren AI</strong></p>
  <p>
    <a href="https://github.com/salennino">GitHub (salennino)</a> ·
    <a href="https://github.com/terx000">Previous GitHub (terx000)</a> ·
    <a href="https://t.me/terxofficial/1733">Telegram Channel</a>
  </p>
</div>

---

## About

**TerX Official** (**Niño Salen**) is a Filipino software developer and CSS student specializing in Android system optimization tools and cross-platform AI productivity software. He actively publishes new releases under his [salennino GitHub profile](https://github.com/salennino) and shares announcements via the [TerX Official Telegram Channel](https://t.me/terxofficial/1733).

---

## Regieren AI — Version 3.0 (Official Release)

**Regieren AI v3.0** is an AI assistant built for demanding workflows such as coding, document processing, and everyday productivity. Powered by LLM APIs delivered through a publicly accessible gateway, it features a refined dark interface and native platform integrations.

- **Supported Platforms:** **Android** and **Windows** *(other operating systems are not yet supported)*
- **Release Schedule:** Free version announced for December; paid tier planned for next year
- **Source & Changelog:** [Regieren AI Full Changelog](https://github.com/salennino/TerX-Official-/compare/FrierenAI...Regieren-Apps)

### Modes & Usage Limits

| Mode | Token Limit | Primary Purpose |
| :--- | :--- | :--- |
| **Regieren Chat** | 150k tokens | Lightweight, everyday intelligent conversations |
| **Regieren Code** | 450k tokens | Direct project-directory access without uploading files one by one |
| **Regieren Image** | 100k tokens | AI image generation (moderate pace recommended due to higher usage) |

### Core Capabilities

- **AI Conversations:** OpenRouter and Groq integration, model selection, provider configuration, backup provider support, and conversation history.
- **Document Handling:** Native Android file picker, multi-file attachments, supported document reading, file-based AI conversations, and generated content management.
- **Export & Storage:** Export support for TXT, Markdown, HTML, JSON, and ZIP formats; backup import/export; native Android download management.
- **User Experience:** Refined dark interface, responsive mobile layout, animated welcome screen, custom branding, and native Android integration.

### Installation

**Windows**
1. Download the installer from the official links.
2. Extract the downloaded archive and run the setup file.
3. Choose whether to install for yourself only or for all users.
4. Click **Install** — the interface opens automatically once complete.

**Android (Build from Source)**
- **Requirements:** Android SDK, JDK 21, Gradle-compatible environment
- **Build Command:** `gradle --no-daemon assembleDebug`
- **APK Output:** `app/build/outputs/apk/debug/app-debug.apk`
- *Android download link status: Fixed*

### Account & Security Notes

- Activity and device information are saved in the database. Logging out or signing up again will not immediately reset token limits.
- Always use your own API credentials, keep sensitive configuration out of public repositories, and revoke exposed credentials immediately.

### Development Team

- **Salen Niño** — Owner and Founder
- **Daphnie Liane** — Co-owner and Partner

---

## Android Root Modules & Earlier Work

Under his earlier [terx000 GitHub profile](https://github.com/terx000) and the [TerX-Official Repository](https://github.com/terx000/TerX-Official), TerX Official developed charging, battery, thermal, and gaming optimization modules compatible with **Magisk**, **KernelSU**, **APatch**, and **Ax Manager**:

- **Atmosphere Battery UI** *(co-created with John Davee)* — Charging wattage selection, battery temperature optimization, Surface Flinger and `schedutil` tuning, and extended battery longevity.
- **TerX Project Phoenix A & TerX-Performance** — Aggressive CPU/GPU optimization, thermal throttling removal, RAM/cache cleaning, and unlocked high FPS/refresh rates.
- **[Mio Haimiya Game Optimizer](https://www.magiskmodule.com/mio-haimiya)** *(v2.5)* — Optimization support for 400+ games with FPS locks (30–144 FPS), renderer switching (OpenGL, SkiaGL, Vulkan), VSync toggle, Adreno/Mali governor tuning, and seven thermal levels.
