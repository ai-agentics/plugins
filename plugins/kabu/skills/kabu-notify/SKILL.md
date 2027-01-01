---
name: kabu-notify
description: Notify, ask or interview the user on their phone through Kabu. Use for live prompt clarification, approvals, choices, spoken or written answers, milestones, blockers and completion. Runs the kabu CLI that ships with this plugin.
allowed-tools: Bash(kabu:*)
---

# Kabu: notify and ask the user

`kabu` pushes to the user's phone (the Kabu app) and, for a question, waits for their answer. Use it instead of a
terminal prompt when the user may be away, and instead of finishing long work silently.

## Run it

The CLI ships with this plugin, in its `bin/` folder.

- Claude Code: run the commands below as written; Claude Code puts that folder on PATH. If `kabu` is not found, use
  `python3 "${CLAUDE_PLUGIN_ROOT}/bin/kabu"` in its place.
- Copilot CLI: in every command below, put `python3 "<base>/../../bin/kabu"` in place of `kabu`, where `<base>` is the
  absolute base directory Copilot gives for this skill. Copilot fills in no plugin path in skills.

Each command prints one JSON object on stdout; an error is one JSON line on stderr with a `hint`, which is the fix.
On `missing_api_key`, connect this computer yourself: start `kabu login --device` as a background command (it waits up
to 10 minutes), show the user what it prints on stderr (the code to enter in the Kabu app under Connect a computer,
or a link that approves it in a browser; an admin or owner of the workspace must approve it), and carry on once they
have.
If the `kabu` MCP server had failed for want of a key, ask them to reconnect it in `/mcp`. Never ask for, print or pass
an API key yourself.

## When

- Notify when work of more than a few minutes ends, fails or is blocked, and at milestones of a long run; not every step.
- `kabu tasks start`, `done` and `fail` already tell the user: send nothing for the same news, unless it has a file or a
  link.
- Ask before anything irreversible or production-facing (deploys, migrations, deleting data, force-pushes, messages to
  other people) and when only the user can decide. No answer is never a yes.
- Title up to 120 characters, detail in the message (8192). Never send secrets; `--sensitive` hides the content on the
  Lock Screen.

## Notify

```bash
kabu send "Tests passed" "412 passed, 0 failed in 3m12s"
kabu send "Deploy failed" "Migration 42 timed out" --priority high --link "Logs=https://ci.example.com/runs/77"
kabu send "Nightly report" "All jobs green" --file report.png --field env=prod --field duration=14m
git diff --stat | kabu send "Ready for review" -
```

`-` as the message reads it from stdin; `--diff -`, `--code -` and `--quote -` read a block from stdin instead.
It prints `{"ok": true, "id": "msg_…", "status": "sent", "attachments": 0, "project": "…", "project_source": {…},
"session": null}`.

## Ask

Choose by the answer you need, not by the shortest command. A bare ask shows **Approve / Reject**.
Reserve it for an action needing permission. For “What should change?” use `--type text`. For “Which
direction?” offer 2–4 distinct `-c` labels and explain your recommendation in the message. For multiple
selections use `--type multi`. Keep a transcript or an alternate reply separate from authorization.

`kabu ask` blocks until the user answers or the ask expires (`--expires-in`, default 300 seconds), so give the shell
call a longer timeout (Claude Code: 600000 ms).

New approvals and choices offer both a note and a written alternative by default. Read
`comment` with the decision. A note on approval still authorizes the action. A reply to a confirm closes it
without permission and exits 10 with `decision` set to `respond`. Read `text`, address it and ask again if needed.
For choices, a written alternative returns `text` instead of a selection. Use `--no-reply` for strict option IDs.
`--no-comment` hides the note field.
With MCP, set `ask.allow_comment` or `ask.allow_reply` to false to opt out. For an urgent call use `call.ring` alongside `ask`.

| To | Run | Then |
|---|---|---|
| Approve or reject | `kabu ask "Deploy v1.4.2 to prod?" "Canary green for 30 min"` | exit 0 approved, 10 rejected or replied |
| Urgent blocker, calls opted in and `kabu whoami` reports `calls: true` | `kabu ask --call "Roll back?"` | Wait for the answer; a missed call is not approval |
| Approve an exact action | add `--action db.migrate --args '{"version": 42}' --irreversible` | same |
| Pick one | `kabu ask "Which environment?" -c staging -c production` | read `text` or `option` |
| Pick several | `kabu ask "Which checks?" -c lint -c tests -c e2e --type multi` | read `text` or `choices` |
| Get a typed answer | `kabu ask "Name for the release?" --type text` | read `text` |

In an action's arguments, write an ID beyond 9007199254740991 as a string; a number that large is refused.

The answer is one JSON object with `outcome`, `decision`, `option`, `choices`, `comment` and `text`. A choice exits 0 for any answer.
Check `text` before using `option` or `choices`. For yes or no, use the approve-or-reject form. `option` is the
picked option's id: its label in lower case, with `_` for every character but an ASCII letter or digit and none at
either end (`-c "Roll back"` gives `roll_back`, `-c "Ship it."` gives `ship_it`). For a label with punctuation or
accents, set your own id: `-c "eu:Prod (EU)"` answers `eu`.

Exit codes: `0` approved, or a choice or text answered; `10` rejected, or a typed reply to an approve-or-reject ask
(read `text`); `20` expired with no answer; `21` cancelled, or `ask_gone`: deleted with its project, so ask again only
if you still need the answer; `2` bad command, nothing sent (fix it from the hint); `3` network or API error, or an
answer kabu does not know. Only `0` is a go: on any other code, do not act. A `3` error with an `id` means the ask is
still open: run its hint, `kabu status ID --wait 50`, and never ask again.

To wait longer than one tool call allows: `kabu ask "…" --no-wait --expires-in 3600` prints the `id` (`msg_…`). Then
run `kabu status msg_… --wait 50` until `status` is no longer `pending`. It exits 0 whatever the answer, so read it:
when `status` is `answered`, an approve-or-reject ask is a go only if `resolution.decision` is `approve`, and a pick or
a typed answer is in `resolution.option`, `resolution.options` or `resolution.text`. `expired` and `cancelled` mean no
answer.

## Show session progress

Report progress only when it is measurable (items done of a known total) or for known steps; set `--progress-label` to
what is counted; never estimate a percentage; otherwise send only a `--headline`. The phone shows exactly what you send:
`--progress 54/172 --progress-label projects` reads "54 of 172 projects".

```bash
kabu session start --title "Migrate billing to v2" --headline "Copying tables" --progress 0/4 --progress-label tables
```

It prints the session: keep its `id` (`ses_…`) and pass it to every later call, as a shell variable may not survive
between calls.

```bash
kabu session update ses_… --headline "Copying tables" --progress 2/4 --progress-label tables
kabu session update ses_… --headline "Running tests"
kabu send "Tables copied" "4 of 4 verified" --session ses_…
kabu session end ses_… --outcome success --summary "PR #12 opened"
```

`--outcome` is `success`, `failure` or `cancelled`. Messages sent with `--session` group under it in the app. If a
send prints `session_gone`, that session was deleted with its project: kabu leaves the id out from then on and puts
later messages in a fresh session, whose id each output gives in `session`.

## Presence

The plugin's hooks tell the app whether this session is working, idle or waiting at the computer: only those states,
hashed ids, the client's name and the session's project leave the machine. Your `kabu send` and `kabu ask` go in the same session by themselves: do not start one for that.
`kabu presence status` shows what is reported; if the user wants it off, `kabu presence off` (or `KABU_PRESENCE=0`).

## Check first

- `kabu whoami`: what the key may do, and the project and agent kabu sends as.
- Never pass `--project`, or set `KABU_PROJECT`, unless the user named a project: kabu names it, the same for every
  agent, subagent, subfolder and worktree of one piece of work, from the folder your session started in (a `.kabu`
  file or `KABU_PROJECT` in `.env` there or above it, else a name `kabu project set` gave it or a folder above, else
  its git repository), wherever you run kabu; a scratch folder in `/tmp` never names one. `kabu project` shows it and
  `project_source` says why. When `project_source.rule` is `folder` (`<folder>@<host>`), tell the user its `hint`,
  `kabu project set NAME --dir DIR`, names that workspace once for every agent; never pick a name yourself.
- `--dry-run` on `send` or `ask`: the API checks it and shows the push; nothing is sent.
- `kabu COMMAND --help`: every option and its limit.
- For one project, show the user `kabu guide --rules` to paste into its instructions. For one tool across projects,
  have the user run `kabu agents setup` in a terminal, review the changes and confirm. Never confirm for them.
- Only when the user asks for every coding agent on the computer to use Kabu: `kabu agents install --dry-run` shows
  what it would write, then `kabu agents install` puts Kabu's rules in each agent's global instructions (`kabu agents
  status` shows which have them). Never run it otherwise: it writes outside this project.

## MCP tools

The plugin also runs the `kabu` MCP server (`kabu mcp`, with the same login): `notify_human`, `ask_human`,
`wait_for_human_answer`, `check_or_withdraw`, `upload_file_for_human`, `show_progress` and `tasks_from_human` (only when
the user asked you to work on their tasks). `kabu_help` names the fields the schemas leave out. Use the CLI or the tools for a message, not both. For the tools
that take a project, `kabu mcp` fills in the one `kabu send` would name, at each call, unless your key is bound to a
project; the server names the agent after your client. Pass either only when the user names another.
`ask_human` and `wait_for_human_answer` wait 25 s; to wait until the human replies, pass `max_wait_seconds: 3600`.
If either still returns an `id`, call `wait_for_human_answer` with it again.

For a fuzzy brief, use `start_interview` with project, agent, goal, and a `brief_schema` array of
`key`, `label`, `description`, and `proposed` defaults. Use `interview_say` for a few material questions.
Give each a recommended answer, Markdown `rich` and natural `spoken` sentences. Keep calling
`interview_listen` with `session_id` and the previous `next_cursor` as `cursor`, even after empty holds.
Respect pauses, revisions and direct edits. Merge accepted `values` with `interview_update_brief`.
When complete, request review with `end_interview` and keep listening. Only act on `confirmed_brief`
from a confirmed interview. End, silence and a draft are not consent.

CLI loop for a coding agent: start with `kabu interview --goal "Topic" --schema brief.json --once`.
Send the first proposal via `kabu interview say ID --rich "..." --spoken "..."`. Run
`kabu interview listen ID --next --cursor 0` as a blocking call. On a page, process all events, answer
or update the brief **before** waiting again, then pass the last listen's `next_cursor`. When tools have
a short timeout use `--once` and immediately repeat empty holds. Never schedule periodic checks or run a
passive follower instead of handling turns. The default JSON-lines follower is for programs that consume
stdout continuously, not a tool that only shows output at process exit.
