<p align="center">
  <img src="assets/ulamander.png" alt="Ulamander" width="96" />
</p>

<h1 align="center">Ulamander Voice Lab</h1>

<p align="center">
  <b>Local AI voice cloning · TTS · audiobooks · dubbing</b><br/>
  Curated by <a href="https://github.com/MiguelGranado"><b>Miguel Granados</b></a> · Founder of <a href="https://ulamander.com">Ulamander</a>
</p>

<p align="center">
  <a href="https://github.com/MiguelGranado/ulamander-voice-lab/stargazers"><img src="https://img.shields.io/github/stars/MiguelGranado/ulamander-voice-lab?style=for-the-badge&logo=github&color=fe702d&labelColor=0d1117" alt="Stars"/></a>
  &nbsp;
  <a href="https://ulamander.com"><img src="https://img.shields.io/badge/Ulamander-fe702d?style=for-the-badge&labelColor=0d1117" alt="Ulamander"/></a>
  &nbsp;
  <a href="https://miguel.ulamander.com"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=googlechrome&logoColor=fe702d" alt="Portfolio"/></a>
</p>

<p align="center">
  <sub>If this stack helps you ship voice features faster — <b>⭐ star this repo</b>. It keeps the lab visible and growing.</sub>
</p>

---

## Why this lab exists

I build production AI systems at **Ulamander** (SaaS, Real Estate OS, neural agents).  
Voice is part of that stack: **clone → synthesize → ship** — locally when privacy matters, in the cloud when scale matters.

This repository is my **public voice engineering map**: the tools I study, fork, and wire into real products.

---

## Stack at a glance

| Repo | Role | Stars welcome |
|------|------|----------------|
| **[voicebox](https://github.com/MiguelGranado/voicebox)** | Full local AI voice studio — clone, dictate, create | ⭐ |
| **[OpenVoice](https://github.com/MiguelGranado/OpenVoice)** | Instant zero-shot voice cloning (MIT / MyShell) | ⭐ |
| **[VoiceStudio](https://github.com/MiguelGranado/VoiceStudio)** | Open-source ElevenLabs-style studio | ⭐ |
| **[ebook2audiobook](https://github.com/MiguelGranado/ebook2audiobook)** | E-books → audiobooks + voice cloning | ⭐ |

> All forks keep **upstream licenses and credits**. This hub is the curated entry point under the Ulamander brand.

---

## What you can build

- **Brand voices** for SaaS product narrations (on-brand demos, onboarding)
- **Agent speech** for local LLM / n8n / Copilot-style assistants
- **Audiobooks & training content** from docs / PDFs / ePub
- **Multilingual dubbing** pipelines for marketing & support
- **Privacy-first cloning** that never leaves your machine

---

## Quick start (recommended path)

```bash
# 1) Studio UI (desktop / local)
git clone https://github.com/MiguelGranado/voicebox.git
cd voicebox && # follow upstream install (see that README)

# 2) Instant cloning research / API experiments
git clone https://github.com/MiguelGranado/OpenVoice.git

# 3) Audiobook pipeline
git clone https://github.com/MiguelGranado/ebook2audiobook.git
```

Need a production voice layer for a business product?  
→ [ulamander.com](https://ulamander.com) · [miguel.ulamander.com](https://miguel.ulamander.com) · `info@ulamander.com`

---

## Architecture (how I think about voice)

```text
  [ Source audio / text ]
            │
            ▼
   ┌────────────────────┐
   │  Clone / Embed     │  OpenVoice · Voicebox
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐
   │  TTS / Generate    │  Voicebox · VoiceStudio
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐
   │  Product surface   │  SaaS · Agents · Audiobooks · Dubbing
   └────────────────────┘
             │
             ▼
        Ulamander apps
```

---

## About Miguel

**Miguel Granados** — AI Development Technician & Full Stack Engineer · Turin, Italy  

- Founder of **[Ulamander](https://ulamander.com)**
- Azure · Sentinel · Defender · Fortinet NSE · GitHub Advanced Security
- Shipping: SaaS Agencies, Real Estate OS, Neural systems, edge deploy

<p align="center">
  <a href="https://github.com/MiguelGranado"><img src="https://img.shields.io/badge/Follow-MiguelGranado-0d1117?style=for-the-badge&logo=github" alt="Follow"/></a>
  <a href="https://www.linkedin.com/in/miguel-granados-820b15192/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

## Credits

Upstream projects (licenses apply as published by their authors):

- [jamiepine/voicebox](https://github.com/jamiepine/voicebox)
- [myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice)
- [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)
- [DrewThomasson/ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook)

This hub does **not** claim ownership of upstream code — it curates and documents how I use them inside Ulamander work.

---

<p align="center">
  <b>⭐ Star this repo</b> if you want more Ulamander open notes on AI + voice + security.<br/>
  <img src="assets/favicon.png" alt="Ulamander" width="40" /><br/>
  <sub>Miguel Granados · Ulamander · 2026</sub>
</p>
