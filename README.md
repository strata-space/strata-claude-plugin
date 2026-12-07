# StrataSpace Plugin for Claude Code and Codex

> This release switches MCP to `https://api.strata.space/mcp`. Update the plugin and authenticate again after the API hostname cutover. Manually configured MCP clients must re-add the server with the new URL.

Work with your [StrataSpace](https://strata.space) documents from inside Claude:
link a folder to a Space for live two-way sync, mount your Spaces as local
folders of Markdown, or read, search, publish, and review your documents
directly in conversation, including writing blog posts and creating and revising presentations. Installing the plugin registers the StrataSpace MCP server
automatically (no setup step), so the in-conversation skills work out of the
box; the filesystem skills add an optional CLI.

## Table of contents

- [What you get](#what-you-get)
- [Quickstart](#quickstart)
- [Install the plugin](#install-the-plugin)
- [Install the Strata CLI (optional)](#install-the-strata-cli-optional)
- [Requirements](#requirements)
- [The eleven skills](#the-eleven-skills)
- [Inbox watch hooks](#inbox-watch-hooks)
- [Getting documents onto disk: link vs mount vs snapshot](#getting-documents-onto-disk-link-vs-mount-vs-snapshot)
- [Other MCP clients](#other-mcp-clients)
- [Privacy and consent](#privacy-and-consent)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [License](#license)

## What you get

The plugin ships eleven skills and a bundled `.mcp.json` that registers the
StrataSpace MCP server on install. Two halves:

- **Conversation skills** use the MCP server without the Strata CLI. Search your Spaces, read
  documents, publish a draft, leave review comments, write and style blog posts, create presentations
  from a conversation or an existing local deck file, and make and work plans.
- **Filesystem skills** drive the `strata` CLI to bring a Space onto disk as
  real `.md` files — as a live-linked folder, a virtual-drive mount, or a
  one-time snapshot — so any editor can open them.

You only need the CLI for the filesystem half. Everything else works the moment
the plugin is installed.

## Quickstart

1. **Install the plugin** (registers the MCP server):

   ```
   /plugin marketplace add strata-space/marketplace
   /plugin install strata@strata-space
   ```

2. **Sign in** — the first StrataSpace tool call opens a browser once for OAuth. If
   you are already signed in to strata.space, it completes in a click.

3. **Try a conversation skill** (no CLI needed). Ask Claude:

   > Search my Spaces for the Lighthouse rollout plan and summarize it
   > with citations.

4. **(Optional) bring a Space onto disk.** Install the CLI (below), then ask:

   > Keep a local folder in two-way sync with my "Engineering" Space.

   or, for a virtual drive that shows the Space as a mounted volume:

   > Mount my "Engineering" Space as a local folder.

## Install the plugin

Add the StrataSpace marketplace, then install the plugin:

```
/plugin marketplace add strata-space/marketplace
/plugin install strata@strata-space
```

inside any Claude client that speaks the marketplace protocol. On install, the
bundled `.mcp.json` registers the StrataSpace MCP server with your client; on the
first tool call it opens a browser once for sign-in. No further configuration is
required for the conversation skills.

Or, without the marketplace, install the plugin directly from its repo:

```
/plugin install strata-space/strata-claude-plugin
```

### Codex

The same repository ships a Codex manifest (`.codex-plugin/plugin.json`), so
Codex users get the bundled MCP server and the eleven skills too. Add the
marketplace source and enable the plugin (or install it from the Codex app's
plugin directory):

```toml
# ~/.codex/config.toml
[plugins."strata@strata-space"]
marketplace = "github:strata-space/marketplace"
```

Then run `/plugins` in Codex and install `strata`.

### Antigravity CLI (`agy`)

The repository root also holds the Antigravity CLI plugin files
(`plugin.json`, `hooks.json` and `mcp_config.json`). Install the plugin from
GitHub:

```bash
agy plugin install https://github.com/strata-space/strata-claude-plugin
```

The install registers the StrataSpace MCP server and the eleven skills. The
first tool call opens the browser once for sign-in. Run
`agy plugin validate <folder>` to check a local copy. The plugin name is
`strata` and the server key is `strata`, so `agy` names the server
`strata_strata`.

## Install the Strata CLI (optional)

The CLI is only needed for the **filesystem** features: linking a folder for
live sync, mounting a Space (`strata-spaces`), and bulk folder publish
(`strata-publish`).
The `strata-spaces` skill installs it for you on first run under explicit
consent, so you can skip this section and let the skill drive. To install it
yourself ahead of time:

**macOS (Homebrew):**

```bash
brew install --cask strata-space/tap/strata
```

This taps `strata-space/tap` and installs the `strata` cask (the CLI plus the
bundled FSKit filesystem module). After install, enable the module once:
**System Settings → General → Login Items & Extensions → File System
Extensions → Strata CLI** (switch the Extensions list to **By Category** if the
toggle looks stuck in the By App view).

**macOS or Linux (official installer):**

```bash
curl -sSf https://github.com/strata-space/strata/releases/latest/download/install-cli.sh | sh
```

The installer detects your OS and architecture, verifies the download, and
places `strata` in `~/.local/bin` by default (override with
`STRATA_INSTALL_DIR`). On Linux it lays out the binary alongside the
`st-agent` background agent and its `libstrata_fuse.so` cdylib; on macOS it
installs the app and symlinks `strata`.

**Windows (early-adopter):** download `strata-windows-x86_64.zip` from the
[latest release](https://github.com/strata-space/strata/releases/latest),
extract it somewhere stable (keep `strata.exe` and `st-agent.exe` together),
and add the folder to `PATH`. The build is not yet code-signed — terminals run
it without fuss; Explorer shows a SmartScreen prompt ("More info" → "Run
anyway"). Live folder links work; virtual-drive mounts are macOS/Linux only.

**Linux (manual):** download the matching tarball from the
[latest release](https://github.com/strata-space/strata/releases/latest) —
`strata-linux-x86_64.tar.gz` or `strata-linux-aarch64.tar.gz` — verify it
against `checksums.txt`, and extract `strata` (plus `libstrata_fuse.so`, kept in
the same directory) onto your `PATH`. A live mount also needs the `fuse3`
userspace helper from your distro (`sudo apt install fuse3`, or the `dnf` /
`pacman` / `zypper` / `apk` equivalent).

**Verify:**

```bash
strata --version
strata login          # opens a browser; on a headless host, prints a URL + code
strata status         # shows auth, mounts, and sync sessions
```

## Requirements

- **Conversation skills** (`strata-research`, `strata-publish` single-doc,
  `strata-review`, `strata-blog`, `strata-presentation`, `strata-doctor` connectivity half) — an MCP client that supports remote HTTP servers with OAuth (in Claude Code, run `/mcp` and choose Authenticate on first use). No Strata CLI needed.
- **Live folder link** (`strata link`, recommended) and **bulk folder publish**
  (`strata-publish` folder mode) — the Strata CLI only. Linking uses ordinary
  files and the StrataSpace background agent (one per-user login item that
  supervises every linked folder; `strata agent status` shows it), **not** a
  kernel filesystem, so it works cross-platform (macOS, Linux, and Windows)
  on systems where a mount cannot (older macOS, WSL, containers) as long as
  the agent can run.
- **Virtual-drive mount** (`strata mount`, optional) — the Strata CLI, plus
  either macOS 15.4+ (FSKit backend, read-only, needs a one-time System Settings
  permission) or Linux with kernel ≥ 4.18 and the `fuse3` userspace helper (FUSE
  backend, read/write).
- **Plan skills** (`strata-plan`, `strata-plan-work`, `strata-plan-lead`):
  Plans available on your StrataSpace account (the `plans` tool group is on by
  default while Plans is on; if you name your groups, list `plans`, see
  [Other MCP clients](#other-mcp-clients)), and write scope. No Strata CLI needed.
- **Windows** is detected and routed to the in-conversation MCP skills; a native
  mount is out of scope.

## The eleven skills

Skills activate from natural language — you do not call them by name. The
example prompts below are illustrative.

### `strata-research` — answer from your Spaces (MCP, no CLI)

Searches and reads your documents over the MCP server and links every claim back
to its source. Read-only.

> What did we decide about the buoy firmware OTA process? Cite the docs.

### `strata-publish` — push local content up (MCP + CLI)

Two shapes. A **single document** (a draft in the conversation or one file) goes
up over MCP with no CLI. A **folder of Markdown** (many files, possibly nested)
syncs via the CLI's `strata sync push` — the only path that handles creates,
updates, and deletes in one operation and can mirror a nested folder tree (with
`--folders`). A new document's audience is the folder it lands in; new docs
default to your private personal folder.

> Publish this draft to my "Specs" Space.
>
> Push my `./notes` folder up to the "Research" Space, keeping the subfolders.

### `strata-review` — comment, don't rewrite (MCP, no CLI)

Reads a document and posts feedback as anchored comments rather than editing the
body. Read-only with respect to the document text.

> Review the "API Gateway LLD" doc and leave comments on anything risky.

### `strata-blog` — write and style blog posts (MCP, no CLI)

Drafts a blog post from your prompt or turns an existing document into one, in
your voice. Sets the post's `blog:` frontmatter: summary, tags, cover
thumbnail, header image, typography, colors, wallpaper, and series. Fixes
every validation finding and leaves the post as a draft for you to publish.

> Turn my "launch notes" doc into a blog post. Use the photo as the thumbnail
> and a wide crop of it as the header.

### `strata-presentation` — create and revise decks (MCP, no CLI)

Authors a presentation as a StrataSpace document from your prompt and source documents.
Infers the audience, purpose, length, and theme, bundling necessary questions into
one round. Supports slide edits, company themes, existing HTML deck import,
validation, and export through the connected server's available tools.

> Turn these project notes into a short presentation for the leadership team.
>
> Use our company theme and tighten the recommendation on slide three.

### `strata-spaces` — bring a Space onto disk (CLI)

Links a folder to a Space for live two-way sync as the recommended,
cross-platform path: installs the CLI on first run, logs in, sets up the link
Git-safely (auto-adds the folder to `.gitignore`, never commits), and manages
the lifecycle — list, unlink, recover stuck sessions. As an optional
virtual-drive alternative it can `strata mount` the Space (handling the macOS
FSKit extension or the Linux FUSE helper), and it falls back to a one-time
static-snapshot pull when even a link is not wanted.

> Keep ~/strata/engineering in sync with my "Engineering" Space.
>
> Mount the Lighthouse Space as a virtual drive.

### `strata-doctor` — diagnose why StrataSpace is not working (MCP + CLI)

Read-only diagnostician. Probes the MCP connection (registered, signed in, write
scope, tool groups) and, when the CLI is present, its auth state, environment
consistency, mount-backend prerequisites (the macOS FSKit module / the Linux
FUSE runtime), mount health, **live folder-sync health** (stuck / paused /
degraded sessions, the pending write journal, blocked supervised mounts), and
the most recent write failure (with the owner and a request-access link). It
routes every finding to a fix — a command you run or a hand-off to the owning
skill — and never remediates by side effect.

> StrataSpace isn't showing my documents in Claude — what's wrong?
>
> My edits aren't syncing / my save failed. Diagnose it.

### `strata-plan`: make a plan (MCP, no CLI)

Makes a plan ad hoc from your description or from a StrataSpace document, and
writes its milestones and items as proposals with testable acceptance
criteria. Items made from a document cite the passage they come from. A person
with manage access accepts the proposals. When that person chose Auto for
agents on the plan, the lead agent can accept most of them for the person.

> Turn the "Billing rewrite" design doc into a plan for the backend team.

### `strata-plan-work`: take an item and finish it (MCP, no CLI)

Claims the next item of a plan, works from the item text in the claim, cites
the item in the pull request, submits it for review and completes it after the
merge, then takes the next.

> Work the next backend item of my plan.

### `strata-plan-lead`: run a plan with a team of agents (MCP, no CLI)

Reads which items are ready, gives each to one worker agent that claims it as
its own persona, reviews, completes after the merge, and turns findings for later items into
proposed edits. When the person chose Auto for agents on the plan, it also
accepts proposals and ready milestones for that person. Uses the plan as the
board, with no local state.

> Run my plan with three workers.

### `strata-inbox`: read the inbox watch lines (MCP, no CLI)

Explains the lines that the inbox watch hooks add to a session, and what the
agent may claim after each one. See [Inbox watch hooks](#inbox-watch-hooks).

## Getting documents onto disk: link vs mount vs snapshot

There are three ways to get a Space's documents into a local folder. The
`strata-spaces` skill picks the right one for your platform; here is the model.

| Mode | Command | Files | Live? | Needs FUSE/FSKit? | Best when |
| ---- | ------- | ----- | ----- | ----------------- | --------- |
| **Live link** (recommended) | `strata link` | ordinary `.md` files | yes (seconds) | **no** | the default: cross-platform read/write two-way sync, no kernel extension, no permissions |
| **Mount** (virtual drive) | `strata mount` | virtual filesystem | yes (real-time) | **yes** | you want the Space to appear like a mounted volume; Linux read/write (FUSE), macOS read-only (FSKit, one-time permission) |
| **Snapshot** | `strata sync pull` | ordinary `.md` files | no (one-time) | no | offline copy, or a platform where no live option works |

**Live link** is the recommended path and the most portable: a background
service keeps a folder and a Space in **two-way CRDT sync** — local saves push
to StrataSpace and remote edits land in the files within seconds — cross-platform on
macOS and Linux, with no kernel extension and no permissions. Concurrent editing
on both sides is safe: the service does a base-aware three-way merge and pauses a
local overwrite while you are mid-edit, so there is no clobber window. By default
`strata link <folder> --space <id>` installs a supervised background service
(launchd on macOS, systemd on Linux); pass `--foreground` to run it in the
terminal for one session (stop with Ctrl-C), or `--no-autostart` to install
without starting. Stop and remove a link with `strata unlink <space>` (`--pause`
stops it but leaves it to resume at next login).

The **mount** is the optional virtual-drive alternative: it shows the Space as a
mounted volume. On Linux it is read/write (FUSE); on macOS it is read-only and
needs a one-time System Settings permission (FSKit). Stop it with `strata
unmount`.

Deleting a file locally unlinks the document from the Space and propagates
immediately. Unlinks are reversible: the document is never destroyed and can be
re-added by recreating the file. If a sync session is interrupted or stuck,
re-run `strata link <folder> --space <id>` to recover it.

Check the health of any mount or sync session at a glance:

```bash
strata status --json | jq '{mounts, syncSessions, pendingJournal, blockedMounts}'
```

## Other MCP clients

Claude Code picks up the StrataSpace MCP server from the bundled `.mcp.json`
(authenticate once via `/mcp`); Claude Desktop and claude.ai use the StrataSpace
connector from the Connectors directory, and Cursor reads the bundled `mcp.json`.
For another MCP client (VS Code, Zed, Continue, Cline, Windsurf), add the server to that client's MCP config
yourself:

```json
{
  "mcpServers": {
    "strata": {
      "type": "http",
      "url": "https://api.strata.space/mcp"
    }
  }
}
```

No headers are needed for most skills: the server serves the core and comment
tools by default, so `strata-review` works as is (the comment group also exposes
StrataSpace's suggestion tool, which `strata-review` deliberately does not use).
The plan skills need the `plans` tool group. It is on by default while Plans is
on for your account. If you name your groups with an `X-Strata-Tool-Groups`
header or the `groups` parameter of the MCP URL, list `plans` too, for example
`core,comments,plans`. The plan tools appear only when Plans is available on
your account. `strata-plan-lead` also uses the persona tools (`list_personas`,
`create_persona`), which are in the `channels` group: list `channels` too, or
give the skill persona names that you made. On the first
tool call the server opens a
browser for OAuth. That login is separate from the CLI's keychain token, but if
you are already signed in to strata.space in your browser it completes in one
click, because it reuses your browser session rather than your CLI token.

## Inbox watch hooks

The plugin has hooks that tell a running agent session when its Strata inbox
has entries that the agent did not read. They add text with a count and
no message text. They never start, wake or task a session.

**Supported adapters (proven live).** Proven end-to-end on beta with `strata`
4.1.0 on **Claude Code 2.1.334** and **Codex CLI 0.172.0**. The hook files for
Antigravity CLI (`agy`) and Cursor are also shipped, marked *(not proven live)*
below until proven in live sessions.

**What they run.** Each hook entry runs one command:
`command -v strata >/dev/null 2>&1 && strata inbox hook --host <host> 2>/dev/null; exit 0`.
The entries are in `claude/hooks.json` (Claude Code), `codex/hooks.json`
(Codex), `hooks.json` at the repository root (Antigravity CLI, `agy`, not proven live) and
`cursor/hooks.json` (Cursor, not proven live).
The command always exits 0 and prints no error. Without the `strata`
CLI on `PATH`, or with a CLI older than `strata inbox hook`, it does nothing.

| Host | Support status | Binds after `inbox_read` | Delivers | Closes the turn (prints nothing) |
|---|---|---|---|---|
| Claude Code | Supported (proven on Claude Code `2.1.334`, `strata` `4.1.0`) | `PostToolUse`, matcher `mcp__.*__inbox_read` | `PostToolBatch`, `UserPromptSubmit` | `Stop`, `StopFailure`, `SessionEnd` |
| Codex | Supported (proven on Codex CLI `0.172.0`, `strata` `4.1.0`) | `PostToolUse`, no matcher | `PostToolUse`, `UserPromptSubmit` | `Stop`, `Interrupt` |
| Antigravity CLI (not proven live) | Shipped, not proven live | None. `agy` gives a hook no tool result, so the bind reads the result of `inbox_read` from the session transcript at the next model call | `PreInvocation` (before every model call) | `Stop` |
| Cursor (not proven live) | Shipped, not proven live | `afterMCPExecution`, for tool `inbox_read` of server `strata` | `postToolUse` only. The start of a turn (`beforeSubmitPrompt`) opens the turn and adds no text | `stop` |

A session binds only when its own agent called `inbox_read` on the Strata
server of this plugin. A session with no binding makes no network call. The
hook never reads or sends a Strata document.

**What they send.** A bound session sends `server/discover` on the first bind,
and then `events/poll`, to the Strata API of your `strata login` sign-in. If
the API answers 401 and a new token was saved, the hook sends the poll once
more. The requests hold the agent id and a cursor (a sequence number). They
use your `strata login` sign-in. The hook uses `STRATA_API_URL` as the target
only when you set it, and then the stored sign-in must be for that API. The
hooks send no message text. If a state stops the watch, the hook prints one of
these texts:

- `Strata inbox watch: not active (sign in with `strata login`).`
- `Strata inbox watch: not active (the `strata login` sign-in is for another API).`
- `Strata inbox watch: not active (this sign-in may not watch this agent).`
- `Strata inbox watch: not active (the sign-in expired: start the Strata agent, or run a `strata` command to renew it).` The hook never renews the sign-in. Start the Strata agent, or run a `strata` command that calls the API.
- `Strata inbox watch: not active (the server does not offer inbox events).`

The other texts are `Strata inbox watch: ready for this session.`, the count
line `Strata inbox: N entries are not yet delivered to you. `inbox_read` returns
them.` and `Strata inbox: the watch position was reset. `inbox_read` returns
your unread entries.` A new bind with waiting entries prints the ready text
and then the count line. The `strata-inbox` skill says what the agent does for
each text.

**Antigravity CLI (not proven live).** The hook entries are `PreInvocation` (timeout 5 seconds)
and `Stop` (timeout 1 second). They have not been proven in a live `agy` session. The plugin has no `PreToolUse` entry. At the
start of a turn the hook delivers. At each later model call, the hook first
looks in the transcript file of the session for an `inbox_read` result of this
plugin's server (`strata_strata`), and binds from it. The transcript is a local
file that `agy` writes. The hook reads the file, and keeps only the watch
handle. It sends no message text. If `agy` compacts the transcript in the middle of a turn,
delivery pauses until the next turn.
`Stop` closes the turn.

**Cursor (not proven live).** The hook entries are `afterMCPExecution`,
`postToolUse` and `beforeSubmitPrompt` (timeout 5 seconds each) and `stop`
(timeout 1 second). They come from the Cursor hook reference. They were not run
in a live Cursor session. `.cursor-plugin/plugin.json` names the file in its
`hooks` field. The watch text reaches the agent after a tool call, through
`additional_context` of `postToolUse`. Cursor has no hook that adds text at the
start of a turn, so a turn with no tool call gets no text. The hook reads
`result_json` of `inbox_read` and keeps only the watch handle. The plugin has
no `preToolUse` or `beforeMCPExecution` entry, and the hooks never print
`followup_message`, so they never continue a turn. When `strata` prints
nothing (not installed, or too old), each entry prints `{}`, and
`beforeSubmitPrompt` prints `{"continue":true}`, so Cursor never reads an empty
answer from a hook that can block a prompt.

**Codex.** A person must review and trust the plugin hooks before they run.
Use `/hooks` in Codex, or the Hooks control in the app. On native Windows, the
Codex hooks need a POSIX shell (WSL or Git Bash). Claude Code uses Git Bash.

**A connector that you added by hand.** Set `STRATA_INBOX_SERVERS` to the
server names, comma separated, in the environment of the host. See the
`strata-inbox` skill.

**Turn them off.** Set `STRATA_INBOX_WATCH=off` in the environment of the host.
Every hook then exits at once. To remove them, turn the plugin off in the host.

## Privacy and consent

Every privileged command (`brew install`, `apt install`, `dnf install`,
`pacman`, `zypper`, `apk`, `sudo usermod`, `diskutil unmount force`,
`fusermount3 -uz`) is proposed in conversation and requires explicit user
confirmation before execution. Operations that write to your StrataSpace content
(publishing, commenting) are confirmed in conversation before the first write.
Deleting a synced file unlinks the document from the Space (reversible, never
destroyed) and propagates immediately. No binary download
proceeds without SHA-256 verification against a published checksum. No
environment-specific URLs are hardcoded beyond the MCP endpoint; the rest is read
from your CLI auth state.

## Troubleshooting

The fastest path is to ask Claude — the `strata-doctor` skill runs a full
read-only diagnosis and routes each finding to a fix:

> Diagnose my StrataSpace setup.

A few things you can check yourself:

- **The StrataSpace tools are missing in Claude.** The plugin's `.mcp.json` registers
  the server on install; confirm the `strata` plugin is installed and enabled,
  and restart Claude if you just installed it.
- **A tool call fails with an auth error.** The first call opens a browser for
  sign-in; complete it and retry. For the CLI half, run `strata login`.
- **`strata-review` has no comment tool.** Re-authorize and accept the write
  scope. If your MCP config sets an `X-Strata-Tool-Groups` header, remove it
  or make sure it lists `comments`: the server's default already includes the
  comment tools.
- **The plan skills have no plan tools.** Plans must be available on your
  account, and, if your MCP connection names its tool groups, it must list `plans` (see
  [Other MCP clients](#other-mcp-clients)).
- **A mount silently does nothing on macOS.** The FSKit module is installed but
  not approved — enable **Strata CLI** under System Settings → General → Login
  Items & Extensions → File System Extensions (use the **By Category** view).
- **Edits are not syncing.** Run `strata status --json` and look at
  `syncSessions` (is it `live`, `degraded`, or `paused`?) and `pendingJournal`
  (is the backlog draining?). `strata-doctor` interprets these for you.
- **No "ready" line appears after `inbox_read` on Codex.** The Codex tool name of
  the plugin server was not checked live. Set `STRATA_INBOX_SERVERS=strata` in
  the environment of Codex (or the server name that Codex shows), and call
  `inbox_read` again. See the `strata-inbox` skill.

## Development

Layout:

```
.claude-plugin/plugin.json   # plugin manifest
.mcp.json                    # auto-registers the StrataSpace MCP server
skills/
  strata-research/SKILL.md   # ask your Spaces (MCP)
  strata-publish/SKILL.md    # push local content up (MCP + CLI)
  strata-review/SKILL.md     # comment on a document (MCP)
  strata-blog/SKILL.md       # blog post authoring and styling (MCP)
  strata-presentation/      # deck authoring skill and references (MCP)
  strata-spaces/SKILL.md     # mount + live-sync lifecycle (CLI)
  strata-doctor/SKILL.md     # diagnose connectivity, mounts, sync, write failures (MCP + CLI)
  strata-plan/SKILL.md       # make a plan and write its items (MCP)
  strata-plan-work/SKILL.md  # take a plan item and finish it (MCP)
  strata-plan-lead/SKILL.md  # run a plan with a team of agents (MCP)
```

Tests live in [strata-space/strata-claude-plugin-tests](https://github.com/strata-space/strata-claude-plugin-tests):
the VM smoke runners (bash) and the presentation skill checks (Node.js). The
Claude plugin directory accepts only Markdown, text, JSON, YAML and images in
this repo, so scripts stay out of it. Clone the tests repo next to this one
and follow its README.

## License

MIT. See [LICENSE](./LICENSE).
