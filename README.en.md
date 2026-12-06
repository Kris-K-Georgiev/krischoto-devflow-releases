<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="KRISCHOTO DevFlow for Claude Code" width="640">
  </picture>
</p>

<p align="center"><b>From idea to working product, step by step, with Claude Code and your assistant KRISCHO.</b></p>

<p align="center">
  <a href="https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/Kris-K-Georgiev/krischoto-devflow-releases?label=version&color=f26b1d"></a>
  <img alt="Windows | macOS" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS-555">
  <img alt="Claude Code" src="https://img.shields.io/badge/for-Claude%20Code-555">
  <img alt="Invite only" src="https://img.shields.io/badge/access-invite%20only-555">
</p>

<p align="center"><a href="README.md">Български</a> &nbsp;·&nbsp; <b>English</b></p>

<p align="center"><a href="#download">Download</a> &nbsp;·&nbsp; <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#updates">Updates</a> &nbsp;·&nbsp; <a href="#if-something-does-not-work">Help</a> &nbsp;·&nbsp; <a href="#security-and-privacy">Security</a></p>

<p align="center"><a href="https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases/latest"><b>Download the latest version</b></a></p>

## About

KRISCHOTO DevFlow is a desktop app and a plugin for Claude Code. It takes a project from an idea to a working product in clear steps. Your assistant KRISCHO sits in the corner of the screen: it tells you when it is your turn, follows the cursor with its eyes and guides you step by step.

> **Invite only.** You sign up with an invite code and the email it was issued for. No code? Ask the owner for one.

## What you get

- **The whole project path:** questionnaire, research, design, architecture, plan, code, tests, documentation and release. Every step ends with a clear result.
- **Studio:** a window with the project board, tasks and decisions. You see how far the project is and what is waiting for you.
- **KRISCHO on your screen:** speech bubbles when it is your turn, animations while it thinks or works, and a click opens Studio. You choose its shape, colour and tone, and whether it speaks to you formally or casually.
- **Projects and connections:** create or open a project with one click and open it in Claude Code or in your editor (VS Code, Cursor and others). The app checks that Claude Code, Python, Git and GitHub CLI are in place.
- **Documentation by the rules:** README, guides, architecture, ADRs and CHANGELOG are kept up to date with every task.
- **English and Bulgarian** throughout.

## Download

Get the file for your system from the **[latest version](https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases/latest)** (the *Assets* section):

| System | File |
|---|---|
| Windows 10 / 11, 64-bit | `KRISCHOTO-DevFlow-Setup-X.Y.Z.exe` |
| macOS with Apple Silicon (M1 and later) | `KRISCHOTO-DevFlow-X.Y.Z-mac-arm64.dmg` |
| macOS with Intel | `KRISCHOTO-DevFlow-X.Y.Z-mac-x64.dmg` |

`X.Y.Z` is the version number, for example `6.7.0`. Not sure which Mac you have? Open the Apple menu and choose **About This Mac**: "Chip: Apple M…" means Apple Silicon, "Processor: Intel…" means Intel.

### What you need

| Program | What for | Required |
|---|---|---|
| [Claude Code](https://docs.claude.com/en/docs/claude-code/setup) | Runs the DevFlow plugin | yes |
| [Python 3.8+](https://www.python.org/downloads/) | Studio and the plugin scripts | yes |
| [Git](https://git-scm.com/downloads) | Projects and their history | yes |
| [GitHub CLI](https://cli.github.com/) | Connection to GitHub (PRs, issues) | optional |

You do not have to check this yourself. During the first steps the app shows what is missing and where to get it. If the plugin is missing, it installs it with one button.

## Install

### Windows
1. Run `KRISCHOTO-DevFlow-Setup-X.Y.Z.exe`. No administrator rights are needed.
2. If you see "Windows protected your PC", click **More info → Run anyway**. The warning appears because the app is not yet signed with a commercial certificate.
3. Choose whether you want a desktop shortcut and start with Windows, then **Start KRISCHOTO DevFlow**.

### macOS
1. Open the `.dmg` and drag **KRISCHOTO DevFlow** into **Applications**.
2. First launch: if macOS says it cannot verify the developer, open **System Settings → Privacy & Security**, scroll to the message about KRISCHOTO DevFlow and click **Open Anyway**. On older macOS versions: right-click the app → **Open** → **Open**.

### First start
1. **Sign up:** the invite code (8 characters, for example `K7QM-2XPA`), the email it was issued for, and a password. The password stays on your computer only. Sign-in is remembered for 30 days.
2. **First steps:** KRISCHO asks how to address you, checks your tools, connects your editor and Git, and helps you create or open your first project.
3. **Tour:** KRISCHO shows you what is where in the app. You can replay it later from **Updates & help**.

## Updates

The app checks here for a new version 20 seconds after it starts and then every 6 hours. When there is one, KRISCHO tells you in a bubble. In **Updates & help** click **Download and install**: the file is downloaded, checked against SHA-256 and installed. From 6.7.0 on, installing on Windows runs quietly, without the wizard. Your settings, sign-in and projects are kept.

To turn automatic checks off, switch off "Check for new versions". **Check now** checks right away.

## If something does not work

<details>
<summary><b>Windows: nothing appears after installing</b></summary>

If you installed outside your user profile (for example on `D:\`), Windows may not let the app read its own files. The installer fixes this itself from 6.1.2 on. For an older installation, run this in PowerShell (use your own path):

```powershell
icacls "D:\KRISCHOTO DevFlow\*" /grant *S-1-15-2-1:(RX) /T
```
</details>

<details>
<summary><b>"The code is not valid" or "No invite with this code for this email"</b></summary>

A code works only for the email it was issued for. Check that the email is exactly the same, without spaces. The dash in the code is added for you. If the invite has expired or was revoked, ask the owner for a new one.
</details>

<details>
<summary><b>Forgotten password</b></summary>

Sign up again with the same invite code and the same email and choose a new password. Your projects and settings stay.
</details>

<details>
<summary><b>Studio does not start</b></summary>

Open **Connections** and check that Python and the DevFlow plugin have a green dot. If not, follow the button next to them. Details are in the log: from the icon next to the clock choose **Show the log**.
</details>

<details>
<summary><b>How to uninstall</b></summary>

**Windows:** Settings → Apps → KRISCHOTO DevFlow → Uninstall. **macOS:** move the app from Applications to the Trash. Your projects are not deleted.
</details>

## Security and privacy

- **Everything stays with you:** projects, Studio, settings and the KRISCHO profile live on your computer. From the internet the app reads only this repository, for new versions and the invite list.
- **Verified files:** every version has `SHA256SUMS.txt`. The app checks the downloaded file against it and runs only a file that matches.
- **Signed invite list:** `access.json` is signed with the owner's key (Ed25519), so a tampered list is rejected. It contains no names, emails or codes. For each invite there is only an ID, a role, dates and a fingerprint (scrypt).

To check a file yourself:

```powershell
# Windows (PowerShell)
Get-FileHash .\KRISCHOTO-DevFlow-Setup-X.Y.Z.exe -Algorithm SHA256
```
```bash
# macOS
shasum -a 256 KRISCHOTO-DevFlow-X.Y.Z-mac-arm64.dmg
```

The result must match the line for that file in `SHA256SUMS.txt`.

## About this repository

The code is in a private repository. This one holds only:
- **Releases:** the installers and `SHA256SUMS.txt`;
- **`access.json`:** the signed invite list;
- **`assets/`:** the logo and the banner.

---

<p align="center"><img src="assets/logo.png" alt="" width="48"><br><sub>© KRISCHOTO · KRISCHOTO DevFlow</sub></p>
