# Guide

Details on installing, first start, updates, questions and security. [← Back to the start](../README.en.md)

## Requirements

| | |
|---|---|
| **Operating system** | Windows 10 or 11 (64-bit), macOS 13 or later |
| **Claude Code account** | A plan that includes Claude Code |
| **Internet** | For Claude Code, GitHub sign-in and updates |
| **GitHub account** | Optional: for sign-in, repositories and commits under your name |

The rest is installed by the app during the first steps if it is missing:

| Program | What it is for |
|---|---|
| [Claude Code](https://code.claude.com/docs/en/setup) | Where KRISCHO works |
| [Python 3.8+](https://www.python.org/downloads/) | Runs Studio |
| [Git](https://git-scm.com/downloads) | Keeps the project history |
| [GitHub CLI](https://cli.github.com/) | GitHub sign-in |


## Install

### Windows

1. Run `KRISCHOTO-DevFlow-Setup-X.Y.Z.exe`. No administrator rights are needed.
2. If you see "Windows protected your PC", click **More info**, then **Run anyway**. The warning appears because the app is not yet signed with a commercial certificate.
3. Choose whether you want a desktop shortcut and start with Windows.
4. Click **Start KRISCHOTO DevFlow**.

### macOS

1. Open the `.dmg` file and drag **KRISCHOTO DevFlow** into **Applications**.
2. On first launch macOS may say it cannot verify the developer. Open **System Settings → Privacy & Security**, scroll to the message about KRISCHOTO DevFlow and click **Open Anyway**.


## First start

1. **Sign up.** Enter the invite code (8 characters, for example `K7QM-2XPA`), the email it was issued for, and a password. The password stays on your computer only. Sign-in is remembered for 30 days.
2. **Meet.** KRISCHO asks how to address you and which tone to use.
3. **Programs.** Missing programs install by themselves. If Windows asks for permission, click "Yes".
4. **GitHub.** Click "Sign in with GitHub", paste the code shown on the page that opens, and confirm.
5. **Workspace.** Choose the folder for your projects and your editor.
6. **Project.** Create a new project, open a folder or continue an existing one.
7. **Tour.** KRISCHO shows you what is where. You can replay it from **Updates & help**.

Every step can be skipped and finished later from **Connections**.


## Updates

- The app checks for a new version shortly after it starts and then every 6 hours.
- When there is one, KRISCHO tells you in a bubble. In **Updates & help** click **Download and install**.
- The file is verified before it is installed. Your settings, sign-in and projects are kept.
- The DevFlow plugin is updated together with the app.
- Turn automatic checks off with "Check for new versions". **Check now** checks right away.

What is new in each version is on the **[Releases](https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases)** page.


## Your KRISCHO

In **Avatar & KRISCHO** you choose how your assistant looks and talks:

- **Shape:** cloud, drop, kitten, puppy, robot, ghost and more.
- **Colour:** ready-made colours or your own.
- **Accessory:** Santa hat, crown, glasses and more.
- **Size and behaviour:** size on screen, bubbles and notifications.
- **Tone:** friendly, professional, brief or playful.

KRISCHO follows the cursor with its eyes, falls asleep when you are away and closes its eyes while you type a password.


## Frequently asked questions

<details>
<summary><b>Do I need Claude Code?</b></summary>

Yes. KRISCHOTO DevFlow runs the process and shows the results; the project work itself happens in Claude Code. If you do not have it, the app installs it during the first steps. You also need a plan that includes Claude Code.
</details>

<details>
<summary><b>Where are my projects stored?</b></summary>

On your computer, in the folder you chose. The app does not upload your projects anywhere.
</details>

<details>
<summary><b>Can I use it for an existing project?</b></summary>

Yes. Choose "Work on an existing project" or "Check existing code". KRISCHO reads the code first and then proposes the steps.
</details>

<details>
<summary><b>Can I use the app on more than one computer?</b></summary>

Yes. Sign up on each computer with the same invite code and the same email.
</details>

<details>
<summary><b>Does it run on Linux?</b></summary>

Ready-made installers are for Windows and macOS.
</details>


## If something does not work

<details>
<summary><b>Windows: nothing appears after installing</b></summary>

Install again with the latest installer. If you chose a folder outside your user profile (for example on `D:\`), try the default folder.
</details>

<details>
<summary><b>"No invite with this code for this email"</b></summary>

A code works only for the email it was issued for. Check that the email is exactly the same, without spaces. The dash in the code is added for you. If the invite has expired or was revoked, ask the owner for a new one.
</details>

<details>
<summary><b>Forgotten password</b></summary>

Sign up again with the same invite code and the same email and choose a new password. Your projects and settings stay.
</details>

<details>
<summary><b>A program does not install during the first steps</b></summary>

Click "Try again". If it still fails, download the program from its website (links are in [Requirements](#requirements)), install it and click "Check again".
</details>

<details>
<summary><b>Studio does not start</b></summary>

Open **Connections** and check that Python and the DevFlow plugin have a green dot. If not, click the button next to them. Details are in the log: from the icon next to the clock choose **Show the log**.
</details>

<details>
<summary><b>How to uninstall</b></summary>

**Windows:** Settings → Apps → KRISCHOTO DevFlow → Uninstall. **macOS:** move the app from Applications to the Trash. Your projects are not deleted.
</details>


## Security and privacy

- **Your projects stay with you.** Projects, settings and your profile live on your computer.
- **Your password never leaves the computer.** It is kept locally only, in protected form.
- **Verified updates.** Every version has a `SHA256SUMS.txt` file. The app checks the downloaded file against it and installs only a file that matches.
- **Signed invite list.** The `access.json` file in this repository is signed by the owner, so a tampered list is rejected. It contains no names, emails or codes.
- **What the app reads from the internet.** Only this repository: for new versions and the invite list.

To check a downloaded file yourself:

```powershell
# Windows (PowerShell)
Get-FileHash .\KRISCHOTO-DevFlow-Setup-X.Y.Z.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 KRISCHOTO-DevFlow-X.Y.Z-mac-arm64.dmg
```

The result must match the line for that file in `SHA256SUMS.txt`.


## Support

For questions, problems and new invites, contact the owner who invited you. When reporting a problem, attach the log: from the icon next to the clock choose **Show the log**.

---

<p align="center"><img src="assets/logo.png" alt="" width="40"><br><sub>© KRISCHOTO. All rights reserved.</sub></p>
