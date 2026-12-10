<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img src="assets/banner-light.png" alt="KRISCHOTO DevFlow" width="560">
  </picture>
</p>

<p align="center"><a href="README.md"><img src="assets/flag-bg.svg" width="20" height="14" alt=""> Български</a> &nbsp;&nbsp;|&nbsp;&nbsp; <img src="assets/flag-en.svg" width="20" height="14" alt=""> <b>English</b></p>

<p align="center"><em>From idea to working product, step by step, with Claude Code and your assistant KRISCHO.</em></p>

<p align="center">
  <a href="https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases/latest"><img alt="" src="https://img.shields.io/badge/version-7.1.5-f26b1d?style=flat-square"></a>
  <img alt="" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS-555?style=flat-square">
  <img alt="" src="https://img.shields.io/badge/Claude%20Code-ready-555?style=flat-square">
  <img alt="" src="https://img.shields.io/badge/access-invite%20only-555?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases/latest"><b>Download</b></a> &nbsp;·&nbsp; <a href="#what-it-is"><b>What it is</b></a> &nbsp;·&nbsp; <a href="#what-is-new-in-version-711"><b>What is new</b></a> &nbsp;·&nbsp; <a href="#how-to-use-it"><b>How to use it</b></a> &nbsp;·&nbsp; <a href="docs/GUIDE.en.md"><b>Guide</b></a>
</p>

---

## What it is

**KRISCHOTO DevFlow is a desktop app for Windows and macOS that guides work on a software project from idea to finished product.** It works together with [Claude Code](https://code.claude.com): Claude Code writes the code, and DevFlow gives it order, memory and control over the result.

**The problem.** When you hand a whole project to an AI assistant, it is easy to end up with chaos: no clear plan, decisions get lost, nobody checks the result and you do not know how far the work has got.

**The solution.** DevFlow turns the project into a series of short steps: questionnaire, idea, design, technology, plan, build, checks and release. At every step the AI proposes and **you approve** (or ask for changes). Nothing is built until you have said “yes”.

The app has three parts that work together:

| Part | What it is for |
|---|---|
| **KRISCHO** | Your assistant. It sits in the corner of the screen, tells you when it is your turn, shows what it is doing and answers in a chat. |
| **Studio** | A window with the project board: steps, proposals to approve, tasks, live design and checks. |
| **Projects** | Your working folders. The app keeps the history, decisions and documentation of each project. |

**Who it is for.** People who want to build a website, an app or a game with Claude Code, but with a clear process: founders, designers, small teams and developers who do not want to lose the thread.

**What you get at the end.** A working project, a README, architecture and recorded decisions, a changelog and checks for security, accessibility and performance.

## What is new in version 7.1.4

Collected from the last published version (6.8.0) to today.

### Fixed in 7.1.4
- **KRISCHO on the screen** appears again and moves in more varied ways: more resting motions and a small move when a message arrives.
- **The Windows taskbar icon** is now the logo: the app removes stale Start menu shortcuts that replaced it with a blank document.

### Fixed in 7.1.3
- **The Windows taskbar icon** is now the logo, not a blank document. After updating, unpin the old taskbar button and pin it again.
- **KRISCHO on the screen** returns to its place, above other windows, when you hide or minimise the app window.

### New
- **Chat with KRISCHO.** You write on the right, KRISCHO answers on the left. Pick the model and effort, press “Stop”, bring back past conversations and give files or folders with @. A long conversation can be compacted.
- **Five stages from idea to product.** Every screen says “Stage X of 5”, what it is for and what comes next.
- **Project passport.** Before building, KRISCHO puts together a short passport: who the product is for, what is in the first version and what is not.
- **Market check and technology choice.** You get 2–3 options with a time estimate and dependencies, or pick your own.
- **Version by version.** Each version is built, checked and approved separately, with a restore point before it.
- **Games.** A game project has its own step for the rules, the levels and the feel.
- **Live design.** Colours, fonts, corner radius and spacing change in front of you, with a check that the text can be read and a “Fix” button. “Suggest an improvement” offers 2–3 options; export the tokens for developers.
- **Questionnaire level.** “Beginner”, “Advanced” or “Pro”: as many questions as you want to answer.
- **3D objects when you need them.** Not chosen up front; a “Make the 3D objects” button in “Build”.

### Improved
- The side menu is cleaner: the “Your turn” card is not repeated on the step it points to, and empty screens show what comes next.
- Settings and tools are arranged in groups with switches.
- KRISCHO gets curious when the mouse passes over it, can also be moved by its speech bubble, and there is a “Motion” setting.

### Fixed
- The Windows taskbar icon now shows correctly instead of a white document.

## How to use it

Example: you want to build a website for events.

1. **Download and install** the app (the table below). You sign in with an invite code and the email it was issued for; no code? Ask the owner. KRISCHO installs the missing programs (Claude Code, Git, Python) and asks how to address you.
2. **Create a project.** Press “New project” and pick a folder, or open a folder with existing code. KRISCHO asks whether you are starting a new project, working on an existing one or only want a check.
3. **Fill in a short questionnaire.** What you are making, for whom, on which devices. The questions come one per screen; the “Beginner / Advanced / Pro” level (Settings) decides how many. For existing code KRISCHO fills in what it can.
4. **Approve the proposals.** KRISCHO prepares the idea, a look at the competition, user journeys and design directions. You go through each proposal part by part and press “Approve” or “Ask for changes”. You always decide.
5. **Choose the design and technology.** In Studio you change colours, fonts and shapes and see the result at once. KRISCHO offers 2–3 technologies with a time and a risk; you pick one or your own.
6. **Approve the plan and start building.** You get a list of tasks by version. KRISCHO carries them out one by one in Claude Code, with tests and review, and you follow the board. If you have a question or want a change, write in the chat.
7. **Check and release.** Before release a checklist for security, accessibility and performance runs. The documentation (README, decisions, changelog) is already done.

**When you do not know what is next.** Look at KRISCHO in the corner: the speech bubble says what is waiting for you. In Studio the “Your turn” card takes you to the right screen. You do not have to go the whole way: you can pick only some of the steps, for example only design or only a check of finished code.

Details on first start and all settings are in the [guide](docs/GUIDE.en.md).

## Download

Download the file for your system from the **[latest release](https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases/latest)**, section *Assets*:

| System | File |
|---|---|
| Windows 10 / 11, 64-bit | `KRISCHOTO-DevFlow-Setup-X.Y.Z.exe` |
| macOS, Apple Silicon (M1 and newer) | `KRISCHOTO-DevFlow-X.Y.Z-mac-arm64.dmg` |
| macOS, Intel | `KRISCHOTO-DevFlow-X.Y.Z-mac-x64.dmg` |

`X.Y.Z` is the version number. Every file is checked with `SHA256SUMS.txt`.

You need: Windows 10/11 (64-bit) or macOS 13+, a subscription that includes Claude Code, and internet.

## More

- [Guide](docs/GUIDE.en.md): install, first start, updates, FAQ, security
- [All versions and changes](https://github.com/Kris-K-Georgiev/krischoto-devflow-releases/releases)
- For questions, problems and new invites, contact the owner who invited you.

---

<p align="center"><img src="assets/logo.png" alt="" width="36"><br><sub>© KRISCHOTO. All rights reserved.</sub></p>
