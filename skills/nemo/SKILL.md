---
name: nemo
description: "Control Nemo, a macOS terminal with agent-aware sessions. Use only when the user explicitly mentions Nemo or asks to inspect or control its terminals, panes, or agents. Do not use merely because a task could benefit from a background terminal or parallel work."
---

# Nemo

Nemo organizes terminals into spaces and panes, detects coding agents
running inside them (working / blocked / idle), and is driven by one
command, `nemo`: the same program in any terminal and inside every Nemo
pane.

Find `nemo` first:

```bash
NEMO=$(command -v nemo || echo "/Applications/Nemo.app/Contents/MacOS/nemo-session")
"$NEMO" version
```

If that fails, say that Nemo is not available and stop. The commands
under Commands drive the Mac app, so they also need it running:

```bash
test -S "$HOME/Library/Application Support/nemo/control.sock"
```

Badges, events and the daemon's API work without the app, and inside a
pane on another machine, where that check fails.

## Commands

```bash
"$NEMO" list
```

Every terminal and pane, with short ids, the running process, and the
detected agent state. Pane ids (8-hex prefixes) address the other
commands.

```bash
"$NEMO" read --panel <id> --lines 40      # a pane's visible screen
"$NEMO" send --panel <id> "npm test"      # type + run in a pane
"$NEMO" send --panel <id> --raw "y"       # type without newline
"$NEMO" split [--down]                    # split the focused terminal
"$NEMO" new --space Work --cwd ~/api      # new terminal in a space
"$NEMO" new --worktree                    # new git worktree + terminal
"$NEMO" new --cwd ~/api --command "npm run dev"  # new terminal running a command
"$NEMO" wait --panel <id> --until blocked --timeout 300
"$NEMO" wait --panel <id> --until command # exits with the command's status
"$NEMO" notify                            # ask for the user's attention
"$NEMO" icon [--use theme] [--case-top '#RRGGBB'] [--reset]  # Dock icon and its colors
"$NEMO" install-cli                       # put `nemo` on PATH
"$NEMO" install-hooks                     # exact Claude Code state via hooks
"$NEMO" install-mcp [--agent codex]       # register nemo as MCP tools
"$NEMO" install-skill [--agent codex]     # this skill, where the agent reads skills (codex, gemini: ~/.agents/skills)
"$NEMO" agents                            # which agents have hooks, MCP, the skill
"$NEMO" keys                              # reread keybindings.json, list its problems

```

`new --worktree` creates a git worktree on a fresh branch beside the
repository (`<repo>-worktrees/<branch>`) and opens a terminal in it, so
parallel agents do not fight over one checkout. It prints
`branch<TAB>path` before the panel id.

`new --command CMD` spawns the fresh terminal's shell already running
CMD (then drops into an interactive shell). Because it runs code, it
clears the same one-per-run approval prompt as `send`. A denial creates
no terminal.

The first `send` of each app run asks the user to allow it, since any
local process can reach the socket. Expect a prompt, and do not retry in
a loop if it is denied.

`wait` blocks until the pane's detected agent state matches
(`blocked` | `working` | `idle`). Exit code 2 means timeout, and the
final state is printed either way.

`wait --until command` waits for a shell command in the pane to finish,
prints its exit status (`none` if the shell sent none) and exits with
it, or 124 on timeout. After a `send`, it waits for the command that
send typed, even if it already finished, never one that was already
running. It needs shell integration in that pane (on by default for zsh
and fish). Without it, it times out.

## Typical patterns

Watch a sibling agent and take over when it needs input:

```bash
"$NEMO" wait --panel 9d6bcc93 --until blocked && "$NEMO" read --panel 9d6bcc93 --lines 20
```

Fan work out to a new pane and collect the result:

```bash
panel=$("$NEMO" split --down)
"$NEMO" send --panel "$panel" "cargo test 2>&1 | tail -5"
if "$NEMO" wait --panel "$panel" --until command --timeout 600; then
    echo "tests passed"
fi
"$NEMO" read --panel "$panel" --lines 10
```

## Badges on your tab

Inside a Nemo pane (`$NEMO_SESSION` is set), `nemo badge` puts short
facts under this tab's title in Nemo's sidebar, and on the user's phone. Use it for what the user should see at a glance
while you work, and only when that helps them:

```bash
nemo badge set tests "12 passing" --tone green --icon checkmark.circle --source claude
nemo badge set tests "3 failing" --tone red --icon xmark.circle --source claude
nemo badge set task "migrating db" --ttl 900 --source claude
nemo badge clear --source claude          # all of yours, when done
nemo badge list                           # what this tab shows, from every source
```

- Always pass `--source claude` (or your agent's name), so your badges
  don't clash with the user's tools, and clear them when the work ends.
- Text is at most 48 characters on one line. `--tone` is `neutral`,
  `green`, `amber`, `red`, `blue` or `violet`. `--icon` is an SF Symbol.
- `--ttl SECONDS` makes a badge go by itself unless set again.
- Nemo already shows the git branch and folder: don't repeat them.
- Up to 8 badges per source on a tab. `nemo api call badge.set '{…}'`
  takes the same as JSON, with `session` for another tab.

## Events: react instead of polling

`nemo events` streams what happens in every session, one JSON object a
line, until stopped. Filter by name (`session-*` for a prefix) or by one
session with `-s`:

```bash
nemo events command-finished -s "$NEMO_SESSION"   # each command's exit and duration
nemo events status-changed bell                   # agents' status (OSC 7501), bells
```

Events: `session-started`, `session-exited`, `title-changed`,
`command-started`, `command-finished` (`exit`, `secs`), `bell`,
`status-changed`, `badges-changed`, `layout-changed`, `workspace-changed`,
`notification`,
and the plugin ones. Prefer `wait` for one pane, `events` to watch many.

## Sessions and the daemon's API

Shells live in Nemo's session daemon, so they survive the app closing.

```bash
nemo ls                                   # this machine's sessions
nemo ls user@host                         # a cloud machine's
nemo api list                             # every method of the daemon's API
nemo api describe session.read            # its arguments and an example
nemo api call session.list '{"detail":true}'   # agent state, branch, folder, last line
nemo api call session.read '{"session":"nemo-…","lines":40}'
nemo api call workspace.get               # spaces and tabs, in the sidebar's order
nemo api call notify.send '{"title":"Done","body":"migration finished"}'
```

The API works with the Mac app closed, and over SSH inside a remote pane.
`notify.send` is the exception: it needs the app to show the notification.
`session.write` types into a session as the keyboard would: the same
caution as `send` applies.

## Inside a pane: the Mac's clipboard, links and files

These act on the Mac Nemo runs on, even from a pane on another machine
(all but `cp`, which runs on the Mac):

```bash
echo hello | nemo clip copy      # into the Mac's clipboard
nemo clip paste                  # out of it
nemo open https://example.com    # open on the Mac
nemo send-file report.pdf        # into the Mac's Downloads (--open to open it)
nemo cp :~/remote.log ./         # on the Mac: copy through a pane's connection
```

## Other machines

A pane can run on an SSH host, a cloud machine or another Mac paired on
the network. `nemo user@host` attaches to a session there (installing
Nemo's session program on first use). Badges, the branch and the path
show for those tabs too.

## Wire protocol

`nemo`'s app commands are a thin client over a unix socket at
`~/Library/Application Support/nemo/control.sock`. Talk to it directly
when a shell-out is awkward. Two formats, chosen by the first byte of the
connection:

- **JSON lines** (first byte `{`): one JSON object per line, replies are
  newline-terminated JSON.
- **MessagePack** (anything else): each message is a 4-byte big-endian
  length prefix followed by a MessagePack map. Replies use the same
  framing.

Request keys mirror the commands: `method`, `panel`, `terminal`, `direction`,
`space`, `cwd`, `text`, `lines`, `worktree`, `until`, `timeout`. Errors
come back as `{"error": "..."}`.

Two additional surfaces exist and are usually better than raw sockets:

- **MCP**: `nemo-mcp` (in Nemo.app/Contents/MacOS) exposes the
  app commands above as MCP tools (`nemo_list`, `nemo_send`, …).
  `install-mcp` registers it with Claude Code. Prefer these tools over
  shelling out when they are available in your session.
- **`agent-event`** (`agent`, `event`, `panel`, `session`, `cwd`,
  `message`, `detail`): how Claude Code hooks report lifecycle state.
  It's wired by `install-hooks`, not meant to be called by agents. Shells
  spawned by Nemo carry `NEMO_PANE_ID` — your own pane's id —
  which those hooks use for exact attribution.

## Cautions

- `send` types into a live terminal the user can see. Never send
  destructive commands without the user's explicit request.
- `read` returns whatever is on screen, which may include secrets the
  user has displayed. Do not exfiltrate it.
- Pane ids change across app restarts. Always start from `list`.
- Worktrees are removed only with the user's confirmation, and never
  when they contain uncommitted work.
