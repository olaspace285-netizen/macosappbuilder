# 🍎 macOS Web Terminal (Auto CF Tunnel + Latest Xcode)

A GitHub Actions workflow that spins up a **macOS runner** with the **latest Xcode**, launches a **browser-based terminal** (ttyd), and exposes it publicly via a **Cloudflare Quick Tunnel** — all automatically. Open the URL, log in, and run `xcodebuild` to build `.ipa` / `.app` artifacts from any device.

---

## ✨ Features

- 🧰 **Auto-installs** `ttyd` + `cloudflared` (Homebrew → direct download fallback)
- 🔎 **Auto-locates** the `cloudflared` binary (PATH → known dirs → deep `find`)
- 🌐 **Auto-starts** a Cloudflare Quick Tunnel and extracts the public URL
- 🔐 **Password-protected** terminal (`TTYD_USER` / `TTYD_PASS` secrets)
- 🩹 **Self-healing** — restarts `ttyd` / `cloudflared` if they crash
- 📊 Publishes the URL to logs, a `::notice`, and the **job summary**
- ⏱️ Runs up to **6 hours** (GitHub-hosted macOS runner limit)

---

## 📋 Requirements

- A GitHub account
- A repository (can be private)
- (Optional but recommended) Two repo secrets: `TTYD_USER`, `TTYD_PASS`

---

## 🚀 Setup

### 1. Add the workflow file

Create the file at:
