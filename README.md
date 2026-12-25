# Yassine Barhoumi

**Computer Science student at Concordia University in Montréal. I build self-hosted apps, native clients, and the tools that let AI agents work with them.**

[jhinx.dev](https://jhinx.dev/) · [LinkedIn](https://www.linkedin.com/in/barhoumi-yassine/) · [YouTube](https://www.youtube.com/@JhinxDev) · [Design portfolio](https://design.jhinx.dev/) · [hello@jhinx.dev](mailto:hello@jhinx.dev)

> **Open to mentored 2027 internships**, winter or summer, 4 to 8 months, in Montréal, Ottawa/Gatineau, or remote in Canada: AI workflows, product engineering, QA automation, and infrastructure. English and French.

<p align="center">
  <a href="https://github.com/JhinxDev/omakase-plus"><img src="assets/omakase-plus.webp" width="49%" alt="Omakase Plus home screen with a featured anime and a Continue Watching row" /></a>
  <a href="https://github.com/JhinxDev/cadence"><img src="assets/cadence.webp" width="49%" alt="Cadence for Windows with a speed dial, quick picks, and playlists" /></a>
  <a href="https://github.com/JhinxDev/vespera"><img src="assets/vespera.webp" width="49%" alt="Vespera overview with connected platforms, a weekly calendar, and upcoming posts for sample accounts" /></a>
  <a href="https://github.com/JhinxDev/Sona"><img src="assets/sona.webp" width="49%" alt="Sona home screen with a finished dictation ready to review" /></a>
</p>

## Featured work

- **[Omakase Plus](https://github.com/JhinxDev/omakase-plus):** One private home for anime, movies, and TV. Your watchlist and progress follow you across the web, iPhone, and Apple TV, with a built-in player and a guided Docker install. The iPhone and Apple TV apps are in Apple App Review.<br>Python, FastAPI, SQLite, SwiftUI · [Docs](https://omakase-plus.jhinx.dev/) · [Overview video](https://youtu.be/xuZ9pCZfEJs) · [Showcase](https://youtu.be/WEDeuNd5NPM)
- **[Cadence](https://github.com/JhinxDev/cadence):** A modern player for a music library you host yourself. It runs on iPhone, Apple CarPlay, and Windows, with mixes that adapt to what you play, synced lyrics, and offline listening.<br>SwiftUI, Tauri, Rust, React, FastAPI · [Case study](https://jhinx.dev/work/cadence)
- **[Vespera](https://github.com/JhinxDev/vespera):** A publishing desk that runs on your own server. Schedule and upload videos to YouTube, TikTok, Instagram, X, and more, then answer comments and follow results in one place.<br>TypeScript, React, SQLite, Playwright · [Case study](https://jhinx.dev/work/vespera)
- **[Sona](https://github.com/JhinxDev/Sona):** Voice dictation for Windows that runs on your own PC. Speech models work locally, every draft can be reviewed, and Discord can mute while you talk.<br>C#, .NET, WPF, Whisper, Parakeet, Qwen3-ASR · [Case study](https://jhinx.dev/work/sona)

## Also building

- **[Vantage](https://github.com/JhinxDev/vantage):** Compares Amazon and eBay Canada with tax and shipping included, and only alerts on real price drops.
- **[Omakase](https://github.com/JhinxDev/omakase):** Anime recommendations from the language model you choose. [Try it live](https://omakase.jhinx.dev/)
- **Kairos and Lumen Home (private builds):** A bilingual study app where an AI agent runs spoken practice interviews, and a calm dashboard on top of Home Assistant.
- **Small tested samples:** [Read-only tools for a support assistant](https://github.com/JhinxDev/scoped-support-mcp), [safe webhook retries](https://github.com/JhinxDev/webhook-contract-repair), and [API exports that resume after a crash](https://github.com/JhinxDev/api-csv-workbench).

## How I work with agents

I direct AI coding agents, mainly Claude Code, and I stay responsible for what ships.

1. **Plan:** One model reads the project and its notes, asks its questions up front, and settles the plan with me.
2. **Build:** A second model takes well-defined pieces, each with its own files and its own check.
3. **Review:** A separate reviewer that did not write the code goes over risky changes such as sign-in, data, and deploys.
4. **Prove:** Tests and a real browser confirm the result before release, and decisions are saved as plain Markdown for the next session.

My public apps each come with a command line and an MCP server, so an agent can use them without clicking through a screen.

## Homelab

Most of this runs at home on a three-node Proxmox cluster, in a 10-inch rack with mounts I designed and 3D printed. It covers containers, a reverse proxy, metrics and logs in Grafana, and scheduled backups. [Browse the service catalog](https://jhinx.dev/services)

## Recently

- **Omakase Plus:** Direct movie and TV search, optional nightly updates, and a season picker on every device.
- **Vantage:** Amazon and eBay Canada prices side by side for everything in the cart.
- **Vespera:** Official Instagram and Threads connections, and safe replacement of a published YouTube video.
- **Cadence:** A command line and MCP server for discovery, lyrics, and listening history.
