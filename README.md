<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-white.png">
    <img src="images/logo-black.png" alt="Zyrion" width="320">
  </picture>
</p>

<h3 align="center">The space-themed browser with an AI that does the clicking for you.</h3>

<p align="center">
  Zyrion is a fast, private web browser with <b>Hyperal</b> built in: an AI agent that works right inside your tab.<br>
  It works straight away on the <b>S-HYPER server</b>, or <b>entirely on your own computer with your own local models</b>, so nothing leaves your machine. No account and no subscription either way.
</p>

<p align="center">
  <a href="https://github.com/S-HYPER/zyrion-releases/releases/latest"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/S-HYPER/zyrion-releases/releases/latest"><b>⬇ Download for macOS</b></a>
</p>

<p align="center">
  <img src="images/home.png" alt="Zyrion's home page in deep space: out-of-focus planets behind a search box, an orbit clock, the moon phase, Hyperal's activity and your most visited sites" width="900">
</p>

## New in Zyrion 1.1.2

- **The shield.** Click it in the address bar to see what's blocked, or turn protection off for just the site you're on.
- **Much stronger protection.** Far more ads and trackers blocked, plus warnings before scam sites and risky downloads. [See how it protects you](#protection-that-stays-out-of-your-way).
- **Signing in works everywhere it should.** "Sign in with..." windows open, finish and close properly.
- **More than thirty fixes,** from right-click menus and page zoom to find in page and "Continue where you left off".

## New in Zyrion 1.1

- **A new look.** The whole browser now matches the startup intro: deep space, with out-of-focus stars and planets behind everything.
- **A redesigned Hyperal.** Watch it work: a live picture of the tab and every step it takes, its cursor gliding to each thing it clicks, and answers that write themselves in word by word.
- **Fewer Google CAPTCHAs.** Zyrion now identifies itself to sites exactly as a standard Chromium browser does, and Hyperal does its own web searches on DuckDuckGo.
- **Smoother updates.** After you press Restart, the update screen stays up while Windows installs, until Zyrion opens again.

---

## Meet Hyperal

Open any site, press **Ctrl + J**, and tell Hyperal what you need. It reads the page, then clicks, types and scrolls in the tab you're looking at, step by step, while you watch.

- **Built for schoolwork.** Hyperal is tuned for activity sites like Quill: it answers, presses *Check*, reads the feedback and revises until the work is right.
- **"Do all my assignments."** Point it at a class dashboard and it works through each assignment, one at a time.
- **Queue follow-ups.** Type your next request while Hyperal is still working; it starts as soon as the current task finishes.
- **Pick up where you left off.** A stopped or interrupted task shows a *Continue* card, even after a restart.
- **It checks its own work.** Before it says a task is finished, Hyperal looks at the page once more to confirm.
- **Watch it work.** The panel shows a live picture of the tab after every step, with each step listed underneath. On the page, Hyperal's cursor glides to whatever it's about to click.
- **You're always in control.** While Hyperal works, a soft blue glow surrounds the page and your clicks stay off it, so you can't knock it off course. A bar at the bottom shows what it's doing, with **Take over** and **Stop** buttons (or press **Esc**).

<p align="center">
  <img src="images/hyperal.png" alt="Hyperal filling in a science quiz: a soft blue glow surrounds the page, its cursor is on the Check answers button, the panel on the right shows a live picture of the tab and each step, and a bar at the bottom says Controlled by Hyperal with Take over and Stop buttons" width="900">
  <br><sub>Hyperal filling in a fill-in-the-blank quiz, with a live picture of the tab and each step in the panel on the right.</sub>
</p>

## Use your own local models

Out of the box, Hyperal runs on the S-HYPER server, which runs Hyperal 1.0 for you: nothing to install. When it does, the page you're on and your task go to that server. Prefer to keep everything on your machine? Switch Hyperal to **[Ollama](https://ollama.com)**, and it runs right on your computer, with whichever model you choose.

- **Private by design.** With local models, your pages, your tasks and your answers stay on your machine.
- **Free forever.** Local models need no API keys, no credits and no monthly plan.
- **Any model that can use tools.** Small models for quick answers, bigger ones for harder work. Switch any time from the menu at the bottom of the Hyperal panel, or in Settings.
- **Fast on a gaming GPU.** On an 8 GB graphics card, an 8B model like Qwen3 8B answers each quiz question in a few seconds.
- **Switch any time.** Choose *This computer* or *S-HYPER server* in Settings, under *Where Hyperal runs*.

<p align="center">
  <img src="images/local-models.png" alt="The Hyperal panel's model menu open, listing the Ollama models installed on this computer with their sizes" width="900">
  <br><sub>Every Ollama model on your computer shows up in the menu.</sub>
</p>

**Run Hyperal on your own computer in three steps:**

1. Install [Ollama](https://ollama.com/download).
2. Download a model that can use tools, for example:
   ```
   ollama pull qwen3:8b
   ```
3. In Zyrion, open **Settings → You and Hyperal**, set *Where Hyperal runs* to **This computer**, then go to any site and press **Ctrl + J**.

## Safety checks that are always on

Hyperal **never types passwords, verification codes or card details**, and it **asks you first** before it buys something, sends something, signs in or leaves the site you're on. These checks can't be turned off.

## Protection that stays out of your way

Zyrion blocks **98% of the ads and trackers** on the [Turtlecute ad block test](https://adblock.turtlecute.org/) (127 of 130, December 2026), straight after installing, with no extensions.

<p align="center">
  <img src="images/shield.png" alt="NASA's Saturn page in Zyrion with the shield panel open: protection is on, 3 ads and trackers blocked, and switches for ads and trackers, tracking cookies and scripts" width="900">
  <br><sub>One click on the shield shows what was blocked. If a site looks broken, turn protection off just there.</sub>
</p>

- **Ads and trackers.** Blocked with well-known public lists that refresh every day.
- **Tracking cookies.** Removed, along with the trackers hidden in links, so it's much harder for companies to follow you from site to site. Sites you use yourself keep working inside other pages.
- **Scam and virus sites.** Zyrion warns you before a reported site opens. The check happens on your computer, so the addresses you visit aren't sent anywhere for it.
- **Risky downloads.** It asks before keeping files that are disguised as something else or often carry viruses.
- **Secure connections first.** It tries the secure version of a site, and shows an open lock when there isn't one.
- **No surprise pop-ups.** A new window only opens when you clicked something.

## A real browser, not a wrapper

Zyrion draws every part of its own window: tabs, address bar, sidebar, menus and pages. You won't see a trace of a stock browser.

| | |
|---|---|
| **Sidebar** | New tab, Ask Hyperal and Home, plus your bookmarks, Hyperal's recent missions and your most visited sites. It folds down to a slim rail. |
| **Home page** | Deep space with your name, an orbit clock, tonight's moon phase, what Hyperal did today and your favourite sites. |
| **Ad and tracker blocking** | Built in and on by default. Click the shield in the address bar to see the count and switch things on or off per site. |
| **Bookmarks, History, Downloads** | Star a page or press Ctrl + D. History is grouped by day and searchable. Downloads show live progress. |
| **Tabs** | Drag to reorder, and reopen a closed tab with Ctrl + Shift + T. Links from other apps open in the window you already have. |
| **Find in page, zoom, privacy** | Find (Ctrl + F), zoom, Do Not Track, clear browsing data, and permissions per site for location, camera, microphone, notifications and clipboard. |
| **Automatic updates** | On Windows, Zyrion updates itself in the background, asks you to restart when it's ready, and keeps its update screen up while it installs. |

<p align="center">
  <img src="images/settings.png" alt="Zyrion's Settings page, showing You and Hyperal, Search engine and On startup" width="900">
  <br><sub>Settings has everything you'd expect from a browser, plus Hyperal's own.</sub>
</p>

## Three themes

**Hyper** is the deep space shown above, the same look as the startup intro. **Dark** is plain charcoal. **Light** is clean and bright. Switch instantly in *Settings → Appearance*.

<table>
  <tr>
    <td><img src="images/theme-dark.png" alt="Zyrion in the Dark theme"></td>
    <td><img src="images/theme-light.png" alt="Zyrion in the Light theme"></td>
  </tr>
  <tr>
    <td align="center"><sub>Dark</sub></td>
    <td align="center"><sub>Light</sub></td>
  </tr>
</table>

## Welcome aboard

The first time you open Zyrion, choose a name and a planet. Hyperal uses your name, and your planet marks your profile.

<p align="center">
  <img src="images/welcome.png" alt="Zyrion's welcome screen: Welcome aboard, a name box and a row of nine planets to choose from" width="900">
</p>

---

## Download

Get the latest version from the **[Releases page](https://github.com/S-HYPER/zyrion-releases/releases/latest)**.

| Your computer | File to download |
|---|---|
| **Windows 10 or 11** (64-bit) | `Zyrion-Setup-x.y.z.exe` |
| **Mac with Apple Silicon** (M1 or newer) | `Zyrion-x.y.z-arm64.dmg` |
| **Mac with an Intel processor** | `Zyrion-x.y.z-x64.dmg` |

**First install on Windows:** Windows may show *"Windows protected your PC"*. Click **More info**, then **Run anyway**. Zyrion installs for your account only, with no admin rights needed.

**First open on a Mac:** open the `.dmg` and drag Zyrion to Applications. If macOS says it can't verify Zyrion, open **System Settings → Privacy & Security** and click **Open Anyway**. Mac versions don't update themselves yet: Zyrion tells you when a new version is out, and the **Download** button brings you here.

**For Hyperal:** nothing extra on the S-HYPER server. To run it on your own computer instead, [Ollama](https://ollama.com) with at least one model that can use tools. A graphics card with 8 GB of memory is recommended for 8B models; smaller models run on most computers.

## Keyboard shortcuts

| Shortcut | What it does |
|---|---|
| **Ctrl + J** | Ask Hyperal |
| **Esc** | Stop Hyperal |
| **Ctrl + T** / **Ctrl + W** | New tab / close tab |
| **Ctrl + Shift + T** | Reopen closed tab |
| **Ctrl + L** | Go to the address bar |
| **Ctrl + D** | Bookmark this page |
| **Ctrl + F** | Find in page |
| **Ctrl + H** / **Ctrl + Shift + O** | History / Downloads |
| **Ctrl + Tab** | Next tab |
| **Ctrl + Plus / Minus / 0** | Zoom in / out / reset |

On a Mac, use **Cmd** instead of **Ctrl**.

<p align="center"><br><img src="images/icon.png" alt="" width="64"><br><sub>Zyrion. Browse the web with a copilot on board.</sub></p>
