<div align="center">

<img src="assets/keepaway-repo-cover-1600x400.png" alt="KeepAway Repo: Your repo's work, beside the chat." width="100%" />

<img src="assets/keepaway-repo-icon.svg" alt="KeepAway Repo mark: a milestone ring crossed by a kite, with one progress dot" width="96" />

# 🧭 KeepAway Repo

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8-English-blue.svg)](README.md) [![🇧🇷 Português (Brasil)](https://img.shields.io/badge/%F0%9F%87%A7%F0%9F%87%B7-Portugu%C3%AAs%20(Brasil)-green.svg)](README.pt-BR.md)

**A Claude Code Desktop mod for people who run several sessions on one GitHub repository. It shows which issue each session works on, and what the repository is doing right now.**

[![Version](https://img.shields.io/badge/version-0.2.0--beta.26-2BB8AE.svg)](CHANGELOG.md) [![License: MIT](https://img.shields.io/badge/license-MIT-1E2A47.svg)](LICENSE) ![Platform](https://img.shields.io/badge/Claude%20Code%20Desktop-mod-1E2A47.svg)

[🌐 Website](https://keepglide.com/keeptrack) · [Installation](#-installation) · [Usage](#-usage) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/KeepGlide/keepaway-repo/issues/new) · [Security](SECURITY.md)

</div>

<details>
<summary><strong>📑 Contents</strong></summary>

- [📌 Status](#-status)
- [💡 Why it exists](#-why-it-exists)
- [🎁 What it delivers](#-what-it-delivers)
- [📸 Screenshots](#-screenshots)
- [⚙️ How it works](#%EF%B8%8F-how-it-works)
- [📋 Prerequisites](#-prerequisites)
- [🚀 Installation](#-installation)
- [🤖 Install with an AI agent (spec)](#-install-with-an-ai-agent-spec)
- [🔄 Updating](#-updating)
- [🧹 Uninstall](#-uninstall)
- [🧭 Usage](#-usage)
- [🎛️ Configuration](#%EF%B8%8F-configuration)
- [📚 Documentation](#-documentation)
- [🔒 Security and privacy](#-security-and-privacy)
- [🩺 Troubleshooting](#-troubleshooting)
- [🐞 Known issues](#-known-issues)
- [🧪 Tests](#-tests)
- [🔧 Development](#-development)
- [🌿 Branching and releases](#-branching-and-releases)
- [📝 Changelog](#-changelog)
- [🤝 Contributing](#-contributing)
- [🧑‍🔧 Maintainer](#-maintainer)
- [📄 License](#-license)

</details>

## 📌 Status

Beta (`0.2.0-beta.26`). The project follows [SemVer](https://semver.org/): while the version is `0.y.z`, any release may change behavior without notice.

## 💡 Why it exists

When one repository has several Desktop sessions open at once, each session shows only its own conversation. Nothing tells you which session works on which issue, which issues no session touches, or whether a session is waiting for you. KeepAway Repo reads that information from GitHub and from this machine, and draws it in two places: a pane and a band above the prompt.

It is for one person on one machine: it reads that machine's session records.

It does **not** change anything on GitHub or in your repository. It does not track time, store reports, or sync between machines.

## 🎁 What it delivers

- **`/keepaway`** opens the pane (`/keepaway open` does the same). `/keepaway issue <n>` sets the issue of this window, `/keepaway issue none` clears it, and `/keepaway lang en|pt-BR|auto` sets the language.
- **This window first**: the session of the window with its issue's details and timeline.
- **Current task and timeline**: each session shows `Now: <task>` (the plan step in progress) and its plan steps, commits and PR, newest first; the 7 newest are drawn and the rest sit behind `▸ Earlier (N)`. On the desktop the events sit on a vertical line, alternating sides, each with its time in bold, its title in italic and a sentence or two under it (a commit's body, or a line Haiku writes for a finished step); a marker on the line, each kind in its own colour, tells release, commit, test, PR and session events apart, and the step in progress is green.
- **Sessions grouped as in the Desktop sidebar**: the group label on top, in plain bold text, then its sessions. A session filed in a Desktop sidebar Group (its own, or its root's) is drawn under the Group's name; every session without a Group is listed under one group labelled `Recents`, as the Desktop sidebar names them. The label is `Recents` in both languages, because the Desktop app has no translated label, and a Desktop Group named "Recents" keeps its own label next to it. Each top session is a titled `├`/`└` row with its state, issue and milestone, and its derived sessions (fork or spawn) are nested under it at 1, 3 and 5 cells. This window's group comes first, then the named Groups by newest activity, then `Recents`; inside a group, this window's session comes first, then the sessions waiting for you, then the newest. Each session title links to its Desktop session.
- **Ended sessions are not listed**: an archived Desktop session leaves the tree at once, unless it is this window's own session. An archived root is not drawn: its live derived sessions are rows of their group (`Recents` when they have no Group), with the parent's title in their timeline.
- **Open issues by milestone**: the open issues that no session works on, grouped by open milestone, with the milestone progress. Milestones sort by due date, earliest first; inside a group the issues sort by priority (`P0` to `P3`, read from the labels), and each row carries its tag.
- **A band above the prompt** with the state of this window: running or idle, the current tool or MCP server with its icon, the number of agents, the elapsed time, a waiting-for-you state, a data-error state, the milestone progress and the issue number. The band shows the state by its icon alone, with no word.
- **An Open button** on the band, with the KeepGlide mark before it (the mark shows on Desktop only).
- **English and Brazilian Portuguese** in the pane and the band.
- **Repo logo**: on the desktop, a session row shows its repo's logo (32 px) before the title when the repo has one: a PNG or JPEG logo file in the checkout (no SVG), else GitHub's contents, else the avatar of a GitHub organization that owns the repo; a GitLab repo gets its project's avatar through `glab`. A remote named by an ssh alias is read as the host the alias resolves to. Nothing is drawn otherwise.
- **Links**: on the desktop a session title opens that session. On the desktop, milestones, commits, PRs and issues link to their pages.
- **Risks first**: above the sessions, chips for an overdue milestone (⚠️), a milestone due within 14 days (📅, `due today` on the day) and the other sessions that stopped waiting for you (⏳, with their issue numbers); then `14 of 24 closed in the open milestones`, the bar, the issues left and the sessions working.
- **Waiting sessions**: another session whose last turn stopped needing you (the Desktop's post-turn summary, last activity under 24 h) shows ⏳ and a `Needs you:` line of up to 90 characters, and sorts right after this window's session. A group lists 20 top sessions, then `+k more`.
- **Summary of each session**: a line right under the session's title with its first prompt, cleaned and cut to 93 characters, with no label. `/keepaway summary off` hides it.
- **Decisions and objectives**: this window's block shows `Decided:` from the newest comment among the issue's newest 30 comments, by the owner, a member or a collaborator that starts with `Decision:` or `Decisão:`; each milestone shows its description as `Objective:`.
- **Icons after the title**: state (🟢 working, ⏳ waiting for you, 💤 idle, with no state word), the timeline (📝 commit, 🔀 PR, 🚀 session), issues to do (📋) or in progress (🛠️), milestones (🎯) with a text progress bar, due date (📅) and overdue marker (⚠️), and priorities (🔴 P0, 🟠 P1, 🟡 P2, ⚪ P3). A legend at the foot of the pane, an accordion named Labels Descriptions that is closed by default, names each one. The full table is in [SPEC section 19](plugins/keepaway-repo/SPEC.md). The screenshots still show the design from before the icons.

## 📸 Screenshots

> [!NOTE]
> **Design mocks, not captures.** The two images below are the approved design mock of the session-first layout (light and dark), not screenshots of the running Desktop app.

| Light | Dark |
|---|---|
| ![KeepAway Repo pane and band, light design mock](docs/screenshots/keepaway-session-first-light.jpg) | ![KeepAway Repo pane and band, dark design mock](docs/screenshots/keepaway-session-first-dark.jpg) |

> [!IMPORTANT]
> **Real captures are pending.** They wait for Sophia's check of the running mod in Claude Code Desktop ([SPEC §17](plugins/keepaway-repo/SPEC.md#17-desktop-check-for-sophia)). Until then, the slots below hold no image.

| Screen | Capture |
|---|---|
| Pane, light theme | Pending Sophia's Desktop check (SPEC §17) |
| Pane, dark theme | Pending Sophia's Desktop check (SPEC §17) |
| Band above the prompt | Pending Sophia's Desktop check (SPEC §17) |

## ⚙️ How it works

```mermaid
flowchart LR
    GH[GitHub via gh: milestones, issues, PRs] --> POLL
    GIT[Local git: remote, branch, log] --> POLL
    REC[Desktop session records] --> POLL
    POLL[Poll on use, at most once per 60 s, 30 s deadline] --> SNAP[Snapshot in one atom]
    SNAP --> PANE[Pane: /keepaway]
    SNAP --> BAND[Band above the prompt]
```

The main round trip of one poll:

```mermaid
sequenceDiagram
    participant T as Session use
    participant K as KeepAway Repo
    participant G as gh and git
    participant D as Desktop records
    T->>K: attach, pane open or session start
    K->>G: milestones, open issues, open PRs and milestone totals (4 gh calls, in parallel)
    G-->>K: JSON from GitHub
    K->>D: list records, read the changed ones
    D-->>K: session records
    K->>G: git rev-parse, git symbolic-ref and git log of kept sessions (local)
    G-->>K: branches and commits
    K-->>T: one snapshot written to the atom, then a redraw
```

There is no recurring poll. The mod reads the repository when the session is used. It polls at once when a session starts with a surface attached. It also polls when a client attaches and when the pane opens (once per opening), at most once per 60 seconds; an opening skips that limit when the last poll left a summary line or a step explanation unasked only because the pane was closed, so it can be asked for. Typing and running turns poll nothing. Setting or clearing the window's issue also polls once, and so do switching summaries and a newly written summary line while the pane is open. A step explanation the window asks for appears in its open pane as soon as it is written, with no poll. Opening the pane counts as use whether or not a surface is listed as attached; with none listed, nothing else starts a new poll (one already queued still runs). A poll that is not settled after 30 seconds is abandoned, and a newer poll may start. The pane and the band only read the snapshot; they call no process and no file. Once the data is older than 2 minutes, the band says when it was read, except on the idle line after a turn, which never shows the data's age. After GitHub's rate limit, the mod waits 2 minutes before it reads GitHub again; each limited poll doubles the wait, up to 15 minutes, and a poll whose reads all answer clears the wait.

The session-to-issue mapping takes the first match and never merges two sessions. The full rules are in [the spec](plugins/keepaway-repo/SPEC.md).

## 📋 Prerequisites

- Claude Code Desktop with the mod loader.
- [`gh`](https://cli.github.com/), signed in with `gh auth login`, with read access to the repository.
- `git`, and a repository with a remote on GitHub: `origin`, or the first remote when there is no `origin`. A remote on another host shows as `no GitHub remote`.

| Platform | Status | Notes |
|---|---|---|
| Claude Code Desktop on Linux | ✅ | |
| Claude Code Desktop on macOS | ⚠️ | Covered by the tests, not run end to end from this repository. Records are read from `~/Library/Application Support/Claude`, and `gh` is also looked for in `~/.local/bin`, `/opt/homebrew/bin` and `/usr/local/bin`. |
| Claude Code Desktop on Windows | ⚠️ | Not tested. Both default folders are built from `HOME`; when `HOME` is unset, the code finds no folder. |

## 🚀 Installation

KeepAway Repo is installed from this repository, which is its own marketplace: `.claude-plugin/marketplace.json`, named `keepglide-local`, lists `keepaway-repo`. These commands are not run yet for this plugin.

### 1️⃣ Add the marketplace (once per machine)

Skip this step when `claude plugin marketplace list` already shows `keepglide-local`.

```bash
claude plugin marketplace add KeepGlide/keepaway-repo
```

### 2️⃣ Install the plugin

```bash
claude plugin install keepaway-repo@keepglide-local
```

### 3️⃣ Load it

Restart Claude Code, or run `/reload-plugins` if your version has it. Then run `/keepaway` in a session of a repository with a GitHub remote.

<details>
<summary><strong>Manual path: load the mod from a clone, without a marketplace</strong></summary>

Clone this repository, then start Claude Code with the mod's folder. The `--plugin-dir` flag loads the plugin for that session only, so repeat it on every start. Not checked in Claude Code Desktop.

```bash
git clone https://github.com/KeepGlide/keepaway-repo.git
```

```bash
claude --plugin-dir keepaway-repo/plugins/keepaway-repo
```

</details>

> [!NOTE]
> **KeepGlide catalog: pending.** The KeepGlide catalog ([KeepGlide/claude-plugins](https://github.com/KeepGlide/claude-plugins)) has no `keepaway` entry yet. When the entry is published, the install from it will be `claude plugin marketplace add KeepGlide/claude-plugins` and then `claude plugin install keepaway-repo@keepglide`, and the update and uninstall commands below take `@keepglide` in place of `@keepglide-local`. These commands are not run yet for this plugin.

### Install from a downloaded zip

Use this path when you have the `.zip` of this repository instead of access to the marketplace. The root holds `.claude-plugin/marketplace.json`, so the extracted folder is a local marketplace. Not checked in Claude Code Desktop.

1. Extract the zip into an empty folder, for example `keepaway-repo-main`.
2. In Claude Code, run `/plugin marketplace add ./keepaway-repo-main` (an absolute path works too).
3. Install from the `/plugin` panel with **+ › Add plugins** (Claude Desktop), or run `/plugin install keepaway-repo@keepglide-local`.

## 🤖 Install with an AI agent (spec)

> **For the agent:** follow this spec step by step and compare each result with **Expect**. Stop and report to the human on any mismatch. The instructions of your user come first. The spec installs from the `keepglide-local` marketplace, as [Installation](#-installation) does.

Ground rules:

- 🔑 **Secrets:** the agent never reads, types or prints a token or key. `gh` uses its own login; the human runs `gh auth login` if step 1 fails.
- 🧑 **Human OK:** steps 3, 4 and the undo steps change Claude Code's configuration (marketplace, plugin install and removal). Ask the human first.
- 💸 **Cost:** the steps below make no paid call of their own. The mod makes paid model calls while the pane is open and session summaries are on (see [Security and privacy](#-security-and-privacy)).
- **Platforms:** Linux is ✅ (see [Prerequisites](#-prerequisites)); macOS and Windows are ⚠️, not tested. Steps 5 to 8 run in a Claude Code Desktop session, not a plain terminal.

| # | Step | Run | Expect |
|---|---|---|---|
| 1 | Check that gh is signed in | `gh auth status` | Exit 0 and a line `Logged in to github.com`. If not, the human runs `gh auth login`. |
| 2 | Check that the repository has a GitHub remote | `git remote get-url origin` | Exit 0 and a URL whose host is `github.com`, or an SSH alias with `github` in its name (for example `git@github-<label>:<owner>/<repo>.git`). Otherwise the pane shows `no GitHub remote for this repo`. |
| 3 🧑 | Add the marketplace, unless `claude plugin marketplace list` already shows `keepglide-local` | `claude plugin marketplace add KeepGlide/keepaway-repo` | Exit 0, and `claude plugin marketplace list` shows `keepglide-local` with `Source: GitHub (KeepGlide/keepaway-repo)`. |
| 4 🧑 | Install the plugin | `claude plugin install keepaway-repo@keepglide-local` | Exit 0, and `claude plugin list` shows `keepaway-repo@keepglide-local` with `Version: 0.2.0-beta.26` and `Status: ✔ enabled`. |
| 5 | Check that the command is registered | In a Desktop session, `/keepaway bogus` | A toast with the usage line `Usage: /keepaway open \| issue <n> \| issue none \| lang en\|pt-BR\|auto \| summary on\|off`. Nothing changes. |
| 6 | Open the pane | `/keepaway` | A pane titled `KeepAway Repo` opens. It shows `Loading the repo...`, then the open issues by milestone, or an error line from [Troubleshooting](#-troubleshooting). |
| 7 | Switch the language to Portuguese | `/keepaway lang pt-BR` | The pane and the band switch to Portuguese. While loading, the pane shows `Carregando o repo...`. |
| 8 | Return to the automatic language | `/keepaway lang auto` | The stored choice is removed. The language follows the first set variable of `LC_ALL`, `LC_MESSAGES`, `LANG` or `LANGUAGE`: `pt*` gives Portuguese, anything else gives English. |
| 9 | Check that gh reads the repository | `gh issue list -R <owner>/<repo> --state open --limit 1 --json number` | Exit 0 and a JSON array: `[]` or `[{"number":<n>}]`. |
| 10 | Hand back | none | Report to the human the result of each step, the output of step 9 and any skipped step. No token is printed. |

✅ **Done when:** steps 1, 2 and 9 match; steps 3 and 4 match; steps 5 to 8 match in a Desktop session.

**Report:** the result of each step, the output of step 9, and every skipped step with its reason.

**Undo** (🧑 the human decides):

1. Run `/keepaway lang auto` and `/keepaway issue none` in each window where they were used.
2. Run `claude plugin uninstall keepaway-repo@keepglide-local`.
3. Run `claude plugin marketplace remove keepglide-local` only if step 3 added it and no other plugin uses that marketplace.

## 🔄 Updating

Refresh the marketplace, then update the plugin. The update prints `updated from <old> to <new>` and `Restart to apply changes`.

```bash
claude plugin marketplace update keepglide-local
```

```bash
claude plugin update keepaway-repo@keepglide-local
```

Restart Claude Code, or run `/reload-plugins`, after an update, as after an install.

## 🧹 Uninstall

```bash
claude plugin uninstall keepaway-repo@keepglide-local
```

Restart Claude Code, or run `/reload-plugins`, afterwards. What the mod leaves behind:

| Item | Where | After uninstall |
|---|---|---|
| Plugin code and hooks | Claude Code's plugin installation | Removed by `claude plugin uninstall`. |
| Stored language (`lang`) and window issues (`override:<session id>`) | The mod's store in Claude Code | Stay. The mod has no step that deletes them. Overrides expire after 30 days, or earlier when no session record lists their session. To clear the language first, run `/keepaway lang auto`. |
| Session records and the Desktop config | `claude-code-sessions` and `claude_desktop_config.json` in the Desktop folder (only the sidebar Groups and their session assignments are read) | Not touched. The mod only reads them. |
| GitHub and the repository | GitHub and your working tree | Not touched. The mod writes nothing there. |

## 🧭 Usage

| Command | What it does |
|---|---|
| `/keepaway` or `/keepaway open` | Opens the pane. Each opening polls once, unless a poll ran in the last 60 seconds; that limit is skipped after a closed-pane poll that met long first prompts or plan steps. The band's Open button does the same. |
| `/keepaway issue <n>` | Sets the issue of this window, from 1 to 999999. Stored per session as `override:<session id>` for 30 days. Only a Desktop session can set it; any other window gets a toast. A toast names the issue (`Issue set to #<n>`), and the band refreshes at once, with the pane closed too. |
| `/keepaway issue none` | Clears the issue of this window. A toast says `Issue cleared`. |
| `/keepaway lang en\|pt-BR\|auto` | Stores the language (case does not matter) and switches it at once. `auto` removes the stored choice and follows the environment. Extra words after the choice (for example `/keepaway lang pt-BR now`) show the usage toast and change nothing. |
| `/keepaway summary on\|off` | Shows or hides the summary line of each session (on by default). Off, no summary transcript is read, no summary line is drawn and no model call is made for summaries or step explanations. Step events still read the new bytes of each transcript. |
| Any other argument | A toast with the usage line. Nothing changes. Extra words after `open`, `issue <n>`, `lang` or `summary` (for example `/keepaway open now`) count as another argument. |

## 🎛️ Configuration

| Name | Default | Effect |
|---|---|---|
| `KEEPAWAY_DESKTOP_SESSIONS` | `claude-code-sessions` in the Desktop folder | Session records folder that is read (read only). Set for tests. |
| `LC_ALL`, `LC_MESSAGES`, `LANG`, `LANGUAGE` | unset | Language when no choice is stored: the first one that is set decides. `pt*` gives Portuguese; anything else gives English. A stored `/keepaway lang` choice always wins. |

The Desktop folder is `$HOME/Library/Application Support/Claude` when it exists (macOS), else `$HOME/.config/Claude`. When `HOME` is unset, the mod finds no records folder.

Fixed in the code, not configurable:

| Setting | Value | Where |
|---|---|---|
| Poll deadline | 30 s | `POLL_DEADLINE_MS`, `plugins/keepaway-repo/hooks/register.tsx` |
| Band redraw tick | 30 s | `BAND_TICK_MS`, `plugins/keepaway-repo/hooks/register.tsx` |
| gh call timeout | 15 s | `GH_TIMEOUT_MS`, `plugins/keepaway-repo/hooks/register.tsx` |
| git call timeout | 5 s | `GIT_TIMEOUT_MS`, `plugins/keepaway-repo/hooks/register.tsx` |
| Open issues per poll | 500 | `ISSUE_LIMIT`, `plugins/keepaway-repo/hooks/register.tsx` |
| Open pull requests per poll | 100 | `PR_LIMIT`, `plugins/keepaway-repo/hooks/register.tsx` |
| Session cutoff | 72 h | `SESSION_CUTOFF_MS`, `plugins/keepaway-repo/hooks/register.tsx` |
| Issue override lifetime | 30 days | `OVERRIDE_TTL_MS`, `plugins/keepaway-repo/hooks/register.tsx` |
| Abandoned polls allowed at once | 2 | `MAX_ABANDONED_POLLS`, `plugins/keepaway-repo/hooks/register.tsx` |
| Working-state window | 5 min after the last activity | `WORKING_WINDOW_MS`, `plugins/keepaway-repo/hooks/model.ts` |

## 📚 Documentation

- [SPEC.md](plugins/keepaway-repo/SPEC.md): what the code does now, and where it differs from the design record.
- [CONTRIBUTING.md](CONTRIBUTING.md): the repository layout and the test protocol.
- [CHANGELOG.md](CHANGELOG.md): every change, by version.

## 🔒 Security and privacy

- **What leaves the machine:**
  - `gh` calls to GitHub: milestones, open issues, open pull requests, milestone totals, one issue's details, and a repo owner's type and avatar.
  - `glab` calls to GitLab, for a GitLab repo only: the project and its avatar.
  - `sh` runs `curl` and `base64` to download a repo's avatar over https, from the host that the answer names, and nowhere else.
  - Paid model calls (`$.model.complete`, Haiku), made only while the KeepAway pane is open, on by default, and stopped by `/keepaway summary off`: (1) for a session whose first prompt is over 300 characters, the first 8000 characters of that prompt, to write its one-line summary; (2) for a finished step, its title and up to 1200 characters of the assistant text around it, to write its explanation.
- **What is read locally:**
  - The `git` remote, branch and log of the repository and of each listed session's folder, `ssh -G` for an SSH alias, and `date +%z` for the UTC offset.
  - The Desktop session records, and the Desktop config (its sidebar Groups only).
  - The checkout's logo files (a PNG or JPEG logo at the repository root or in a folder).
  - Each session's transcript under `~/.claude/projects/`: with summaries on, the first 256 KiB, for its first prompt (`head`); for step events, the bytes added since the last read (`tail`), whether or not summaries are on.
- **What is written:** only the mod's state in its store, never the repository or GitHub. The keys are: `override:<sessionId>` (the issue set by `/keepaway issue`, dropped after 30 days), `lang`, `summary` (on or off), `legendOpen`, `timelineOpen`, `briefs` (the newest one-line summaries, by session; the prompt itself is never stored), `explains` (the newest step explanations), `logo:<repo>` (where a repo's logo came from, and when it was looked up) `logo-lock:<repo>` (a short lock while a lookup runs), and `model-lock:<id>` (a short lock, two minutes, held while one model call for a summary line or a step explanation runs, released when it ends).
- To report a vulnerability, see [SECURITY.md](SECURITY.md).

## 🩺 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `claude plugin install keepaway-repo@keepglide` finds no plugin | The catalog entry is not published yet (see [Installation](#-installation)). | Install from `keepglide-local`, or wait for the entry. |
| `gh not found: showing sessions only` | `gh` cannot start (not installed, or not on the path Claude Code sees). | Install [`gh`](https://cli.github.com/) and check it with `gh --version`. |
| `gh is not signed in` | `gh` exits with a login message. | Run `gh auth login`, then close the pane and open it again after 60 seconds (attaching to the session again polls too). |
| `GitHub rate limit: showing the last data` | GitHub's API rate limit was reached. With no good read yet, the line has no age. | Wait, then close the pane and open it again (attaching to the session again polls too). Waiting alone polls nothing. The last data stays on screen until a poll succeeds. |
| `GitHub rate limit: showing data last read 12 min ago` (e.g.) | The same limit, with a good read behind the data on screen. The age is the time since that read. | Wait, as above. The wait doubles on each limited poll, up to 15 minutes (see the polling paragraph). |
| `GitHub did not answer in time` | A `gh` call ran longer than 15 s. With no good read yet, the line has no age. | Check the network, and run the failing call by hand. To poll again, close the pane and open it after 60 seconds, or attach to the session again. |
| `GitHub did not answer in time: showing data last read 12 min ago` (e.g.) | The same timeout, with a good read behind the data on screen. | Check the network, then close the pane and open it after 60 seconds, or attach to the session again. |
| `GitHub did not answer as expected: showing the last data` | A `gh` call failed without a known cause, or its output could not be read. With no good read yet, the line has no age. | Run `gh issue list -R <owner>/<repo> --state open` by hand to see the error. |
| `GitHub did not answer as expected: showing data last read 12 min ago` (e.g.) | The same failure, with a good read behind the data on screen. | Run `gh issue list -R <owner>/<repo> --state open` by hand to see the error. |
| `no GitHub remote for this repo` | The repository has no remote on GitHub. | Check `git remote -v`. The remote must point to `github.com`, or to an SSH alias with `github` in its name. |
| `list is partial (first 500)` (or `first 100`) | The repository has more open issues (or pull requests) than one poll reads. Exactly 500 open issues does not show the line. | None in the mod. The list is partial by design. |
| `{count} session records could not be read` | A records file did not parse, or a text field is over 4096 characters. For one record the line reads `1 session record could not be read`. Only `local_<id>.json` files are read as records; other files in the folder, such as `scheduled-tasks.json` and `deleted_<id>` tombstones, are ignored. | The bad record is skipped and the other sessions are shown. |
| `git failed in this folder · sessions shown without branch` | `git` failed in a session's folder. | Check that the folder exists and that `git status` works there. |
| `This window is not a Desktop session: nothing to set` | `/keepaway issue` ran in a window with no Desktop record. | Run it in a Desktop session window. |
| The pane stays on `Loading the repo...` | The first poll has not settled, or was abandoned after 30 s. | Close the pane and open it again after 60 seconds. The mod logs `poll skipped` when two abandoned polls are still running, and then starts nothing until one ends. |
| `Could not read the repo: state unknown. Check the remote with git remote -v, and gh with gh auth login.` | The repo's state could not be read. | Check the remote with `git remote -v`, then sign in with `gh auth login`. |
| `gh is not signed in: run gh auth login` | `gh` is not signed in. | Run `gh auth login`. |

## 🐞 Known issues

Open issues are listed on the [issues page](https://github.com/KeepGlide/keepaway-repo/issues). Found one? [Open an issue](https://github.com/KeepGlide/keepaway-repo/issues/new).

Known limitations, as the code does them today:

- **A merged pull request does not link its issue.** Only open pull requests are queried, so an issue whose PR was merged does not show that PR. Workaround: `/keepaway issue <n>` in the window sets the issue by hand.
- **Archived sessions are never listed.** An archived session leaves the tree at once, even when its branch has an open PR, unless it is this window's session. Its live derived sessions stay listed in their group, with its title only in their timeline. Workaround: none; reopen the session from the Desktop sidebar to see it again.
- **The working state is a heuristic.** A session counts as working for 5 minutes after its last activity, so the band can lag the real state. Workaround: none.
- **Only GitHub remotes count.** A remote on another host shows as `no GitHub remote`. gh is called without a host, so a GitHub Enterprise host whose name contains `github` is read from github.com; the maintainer accepts this. Workaround: none.
- **Lists are capped per poll.** 500 open issues and 100 open pull requests are read; past that the pane shows `list is partial`. Workaround: none. The milestone totals do not come from that capped list: GraphQL counts them, for the first 100 open milestones.

## 🧪 Tests

| Category | Tests |
|---|---|
| Rules: remote parsing, session tree, issue groups, timelines and event details, record projection, UTC offset parsing (`tests/model.test.ts`) | 129 |
| Hooks module: poll, pane command, attach and detach, close, host UTC offset, plan-step reads, commit bodies and step explanations (`tests/register.test.ts`) | 277 |
| Band: status line, states and Open button (`tests/band.test.ts`) | 44 |
| Pane: snapshot drawing, host clock, due dates, the Earlier accordion, the desktop timeline line, the header rule and the milestone blocks (`tests/pane.test.ts`) | 138 |
| Language: English and pt-BR dictionaries (`tests/i18n.test.ts`) | 11 |
| Turn transitions of the band (`tests/turn.test.ts`) | 8 |
| Repo logo: file lookup, raster checks and the avatar fetch script (`tests/repo-logo.test.ts`) | 16 |
| Summary: transcript cleanup, cuts, the linear tag scan and the condensed line (`tests/summary.test.ts`) | 31 |
| Plan steps: update_plan and TodoWrite inputs, events, the current step, step context and the explanation request (`tests/steps.test.ts`) | 13 |
| **Total** | **667** |

Counts from a full run of `claude plugin test plugins/keepaway-repo` on macOS with Claude Code 2.1.358, on the 0.2.0-beta.26 tree: 667 pass, 0 fail, 9 files. The look self-check (`scripts/keepaway-look-selftest.sh`) is a shell script and is not counted.

## 🔧 Development

From the repository root, validate the manifest, hooks and types:

```bash
claude plugin validate plugins/keepaway-repo
```

Run the tests:

```bash
claude plugin test plugins/keepaway-repo
```

Run the look check, which fails on any hex colour, colour function or emoji in the drawn code (`action-icons.ts` is exempt from the emoji check only):

```bash
bash plugins/keepaway-repo/scripts/keepaway-look-check.sh
```

Run the version check before a release. It fails, and names each place, when a version string differs from `plugins/keepaway-repo/.claude-plugin/plugin.json`:

```bash
bash plugins/keepaway-repo/scripts/keepaway-version-check.sh
```

Run the docs check before a release too. It fails, and names each place, when the Security and privacy sections leave out a program the hooks run or a model call; its self-check plants both cases in a copy and expects a failure:

```bash
bash plugins/keepaway-repo/scripts/keepaway-docs-check.sh
bash plugins/keepaway-repo/scripts/keepaway-docs-selftest.sh
```

The layout of the repository and the test protocol are in [CONTRIBUTING.md](CONTRIBUTING.md).

## 🌿 Branching and releases

`main` is the only long-lived branch. Make each change on a short branch from `main`, keep it small, run the tests, and open a pull request. Releases are SemVer tags on `main`, each with its entry in [CHANGELOG.md](CHANGELOG.md). No GitHub Release is published yet.

## 📝 Changelog

The changes of each version are in [CHANGELOG.md](CHANGELOG.md), in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. The project follows SemVer.

## 🤝 Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## 🧑‍🔧 Maintainer

Sophia Phillipa (KeepGlide), [keepglide.com](https://keepglide.com).

## 📄 License

MIT. Copyright (c) 2026 Sophia Phillipa (KeepGlide). SPDX identifier: `MIT`. See [LICENSE](LICENSE).
