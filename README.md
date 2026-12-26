<p align="center">
  <img src="images/icon.png" width="96" alt="Pipo icon" />
</p>

<h1 align="center">Pipo</h1>

<p align="center">
  <b>The lazy cat that does your computer work.</b><br/>
  Pipo naps on your screen until you ask for something. Then it browses, clicks, writes documents, shows you how things work and plays your music.
</p>

<p align="center">
  <a href="https://github.com/Itsmedexexplorer/TOKA/releases/latest/download/Pipo-windows-setup.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#linux"><b>⬇ Install on Linux</b></a>
  &nbsp;·&nbsp;
  <a href="https://pipocat.vercel.app"><b>Website</b></a>
  &nbsp;·&nbsp;
  <a href="GUIDE.md">User guide</a>
</p>

<p align="center">
  <a href="https://pipocat.vercel.app"><img src="images/hero.jpg" width="860" alt="Pipo, a small fluffy black cat with big white eyes, sitting on a keyboard key at sunset" /></a>
</p>

---

> **Pipo used to be called TO'KA.** Same app, same settings, new cat. Version 1.3 and newer update by themselves. On Windows, the install folder and the entry under Installed apps still say TOKA.

## Install

### Windows

1. Download **[Pipo-windows-setup.exe](https://github.com/Itsmedexexplorer/TOKA/releases/latest/download/Pipo-windows-setup.exe)**.
2. Double-click it. No admin rights needed.
   If you see *"Windows protected your PC"*, click **More info → Run anyway**.
3. Pipo starts. Next time, open **Pipo** from the Start menu.

<details>
<summary>Prefer one command? (PowerShell)</summary>

```powershell
irm https://raw.githubusercontent.com/Itsmedexexplorer/TOKA/main/scripts/install.ps1 | iex
```
Run it again any time to update.
</details>

### Linux

Open a terminal (**Ctrl+Alt+T** on Ubuntu) and paste:

```bash
curl -fsSL https://raw.githubusercontent.com/Itsmedexexplorer/TOKA/main/scripts/install.sh | sh
```

That's it: it picks the right package for your system, asks for your password once, and adds **Pipo** to your app menu. Run it again any time to update.

<details>
<summary>Rather download a file?</summary>

| System | Download | Then |
|---|---|---|
| Ubuntu, Debian, Mint, Pop!_OS | [Pipo-linux-amd64.deb](https://github.com/Itsmedexexplorer/TOKA/releases/latest/download/Pipo-linux-amd64.deb) | Double-click it → **Install** |
| Fedora, openSUSE | [Pipo-linux-x86_64.rpm](https://github.com/Itsmedexexplorer/TOKA/releases/latest/download/Pipo-linux-x86_64.rpm) | Double-click it → **Install** |
| Any other | [Pipo-linux-amd64.AppImage](https://github.com/Itsmedexexplorer/TOKA/releases/latest/download/Pipo-linux-amd64.AppImage) | Right-click → Properties → *Allow executing*, then double-click |
</details>

**Already have Pipo?** From 1.3 on it updates itself (Settings → Updates). On 1.2 or older, install once more the same way.

**Needs:** Windows 10 or 11, or 64-bit Linux (Ubuntu 22.04 or newer, or similar).

---

## First steps

1. **Pick a brain.** Setup asks for one: paste a key from Claude, OpenAI, Gemini, DeepSeek and others and Pipo works out whose it is, or use a model on your own computer with Ollama. If you already use Claude Code, Codex or another AI tool, Pipo can use that instead.
2. **Ask something.** Double-tap the character (or click the notch) and type, or click the 🎤 and just say it.
3. Optional: add the [browser extension](GUIDE.md#use-your-own-browser-the-pipo-bridge-extension) so Pipo can work in your own browser.

---

## What it does

### ✏️ It shows you, on your own screen

Ask *"how do I make a chart here?"* and Pipo walks to the right spot, then circles, points and underlines while it explains. You stay in the app you were stuck in.

<p align="center">
  <img src="images/draws.jpg" width="760" alt="Illustration: Pipo sitting beside a spreadsheet with hand-drawn orange circles around the numbers and the Insert menu" />
</p>

### 🐈 It works, then goes back to sleep

Pipo lies around when there is nothing to do, looks about while it searches and gets its laptop out while it works. Pick a black coat with white eyes, or a white one with blue eyes.

<p align="center">
  <img src="images/pipo.jpg" width="640" alt="Pipo lying down, sitting, waving and working on a laptop, in black and in white" />
</p>

### 🎤 Talk to it

Press the mic or **Ctrl+Space**, speak, and pause. Pipo turns your speech into text **on your computer** and sends it. Your voice is never uploaded.

### 👀 See what it's thinking

The **Live** panel shows the AI's thinking, its plan as a checklist, its next move and every step it takes. The small ring fills up as the AI's memory fills: green, then amber, then red.

### And more

| | |
|---|---|
| **Never gets stuck** | If one AI hits its limit, gets signed out or times out, Pipo retries and then hands the task to the next one, conversation included. No questions asked. |
| **Videos** | *"Summarise the video I'm watching"* reads the transcript, chapters and top comments and gives you key points with timestamps. |
| **Music** | Learns what you like (kept on your computer) and plays it on YouTube Music, YouTube or Spotify. |
| **Study help** | Stuck on a topic? It explains step by step and finds good videos. |
| **Browser** | Opens sites, fills forms, clicks and reads pages, in its own window or your everyday browser. |
| **Documents** | Real Word, Excel and PDF files. |
| **Inside your apps** | Reads the real buttons and fields of a window and uses them directly, several at a time. |
| **Your desktop** | Opens apps and files, looks at the screen, types and clicks, asking first if you want it to. |
| **Two looks** | A floating character, or a black notch at the top of the screen. |
| **Autopilot** | Just does the work. It stops for your OK only before paying, sending, deleting or changing the system, and not even then when that's what you asked for. |
| **Instant actions** | *"Open YouTube"*, *"play Tum Hi Ho"*, *"pause"*, *"open the terminal"*: done at once, without waiting for an AI. |
| **Helper agents** | Big jobs can be split across the other AI tools you have installed, running at the same time. |
| **Skills gallery** | Ready-made skills (meeting notes, resume tailoring, trip planning, flashcards…), one click to install. |
| **Plugins** | Connect Notion, GitHub, a folder or a knowledge graph, and Pipo can use them. |
| **Reminders and weather** | *"Remind me at 6:30 to call mum"*, *"What's the weather in Pune?"* |
| **Improves itself** | Ask it to change its look, remember a preference, learn a skill or add a plugin. |
| **Updates itself** | From 1.3 on, new versions install with one click. |

Everything is explained in the **[user guide](GUIDE.md)**.

---

## Privacy

- Pipo runs on your computer. Your messages go only to the AI you pick.
- Voice is turned into text on your computer; audio is never saved or uploaded.
- Your settings, keys, memory and listening history stay in your own folder.
- On autopilot it asks before paying, sending, deleting or changing your system. Turn autopilot off to choose exactly which actions need your OK.

## Help

Something not working? Check **[Troubleshooting](GUIDE.md#troubleshooting)**, or **[open an issue](https://github.com/Itsmedexexplorer/TOKA/issues)**.

## License

Free to download and use. The source code is private and all rights are reserved; see [LICENSE](LICENSE).
