---
wp_id: WP-e244
title: Review of the interfaces: the account list, session readings and the rotator
scope: S
status: Done
---

# WP-e244: Review of the interfaces: the account list, session readings and the rotator

## Objective

Check the interfaces of the note's section 5 against the as-built code, and say what shape each change would take. The seat is ic.

For insights 3 and 7, and for the surfaces of insights 1, 4, 5 and 6, give four things:

1. Today. Say whether the note's "Today" line is true in the code. Cite the file and the line.
2. Change. Say what shape the change takes: the verb, the output, the transport, and each contract's version.
3. Needs. Name each fact outside Ccusage that the change rests on. vc settles those in the premises package (18683b52).
4. Verdict. Take, defer or drop, with one reason.

Then say what Intent already does that bears on each insight, and name the command or the surface. hv's word of 11:50Z is that Ccusage does not replicate what Intent has (decision 29). The thread's Context lists what vc found first.

hv reviews the findings before anything is done with a recommendation (decision 29). So this package ends at its findings, and your verdict is your view, for hv to read.

Questions that vc wants answered:

- Insight 3. What does Ccusage print today for each account (`usage --all --json`, `which --json`)? Which fields would an account list need that Ccusage does not hold? How does a list from Ccusage bear on Claude Usage and PR #18 (vc's hold 5)?
- Insight 1. Where would the days left show: `usage`, the TUI, the Herdr panel, `doctor` and `which --json`? Does an added field keep each contract's version?
- Insight 6. What verb would take a reading that a session posts? What would a hook or a status line command call, and with what input?
- Insight 7. If a coordinator needs a process that stays up, what does Ccusage have today that is nearest to one? What would the smallest interface be that keeps "no daemon"?
- Insights 4 and 5. Where does each paragraph go in the README?

Write the answers into this package's body, then tell vc live. Make one pass. Read only: write no code, run no build or test, and run no binary against the real config.

## Findings

ic's one read-only pass, written 2026-11-29 12:07Z by date -u, at main 94b5a3f. Ccusage's code is the same as at 33be2b9, the code of v0.1.11. The sources are lines 123 to 149 and 376 to 456 of Cybri's `docs/research/fleetlayer-deepdive.md` (sha256 `b19cea4d9b52827f`), the guide of Intent 3.5.6, and the premises that vc settled in 18683b52 (d978ec1). Insight 2 is cc's and dc's. The verdicts are ic's view, for hv to read.

### The answer first

| #   | Insight                            | The note's Today line | ic's verdict                             | Size |
| --- | ---------------------------------- | --------------------- | ---------------------------------------- | ---- |
| 1   | Warn before a login ends           | True                  | Take: read the end from the stored login | S    |
| 3   | An account list for a menu bar app | True, and incomplete  | Defer the list; take a typed login state | XS   |
| 4   | Say who can read the logins        | True                  | Take: one README paragraph               | XS   |
| 5   | Say where a setup token fits       | True, and incomplete  | Take: one paragraph and one sentence     | XS   |
| 6   | Readings from the sessions         | False on rhadamanth   | Drop in Ccusage: Intent has built it     | none |
| 7   | Serve the rotator's coordinator    | True                  | Drop: it needs a daemon                  | none |

- Insight 1 is the one change with weight. Claude Code writes each login's end into the stored login, and Ccusage reads that login on each call. So every surface can show the days left with no request and no new state.
- Each JSON output gains at most one field, and `which --json` stays at version 1.
- Intent has built what insights 6 and 7 need: `intent estate statusline` and intentd.
- One finding is outside the seven: three programs read the usage endpoint for the seated account on rhadamanth.

### Each account's figures and state today

Figures.

- They have one source: `GET https://api.anthropic.com/api/oauth/usage`, with the profile's own login (`src/usage.rs:10`). The endpoint is undocumented, and a read makes no model request (`README.md:158`).
- Each account has one cache. A fetch stays fresh for five minutes, and a 429 parks the account for at least 30 minutes (`src/usage.rs:15`, `:18`, `:839-885`).
- The plan comes from the stored login: `subscription_type` and `rate_limit_tier` (`src/auth.rs:18-21`, `src/usage.rs:317-319`). The usage response does not name it.
- Each report reads the stored login, on a cache hit too (`src/usage.rs:821`).
- `usage --json` and `which --json` say when each account's figures were fetched (`fetched_at`). `usage --json` also says whether they came from the cache (`cached`).

State. Ccusage tells these apart today:

- No login, or a login with no refresh token (`src/auth.rs:183`, `:378`).
- A renewal that the token endpoint refused with `invalid_grant` (`src/auth.rs:231-246`, `:418`).
- A login that Claude rejected after a renewal (`src/usage.rs:886-888`).
- Another account's login under the profile (`src/usage.rs:786-803`).
- A rate limit, with its wait (`src/usage.rs:843-847`).
- A plan that the endpoint gives no figures for. It shows as a note, and the account has no error (`src/usage.rs:325-335`, `:893`).
- Figures kept after a failed refresh: "last known; refresh failed" (`src/display.rs:262-268`).
- The rule's state: `chosen`, `eligible`, `at_cap` or `unknown`, with a cause (`src/which/view.rs:231-249`).

Each login state is text in an error line. No JSON field types it. No surface shows a login's end.

### Insight 1. Warn before a login ends

Today. True. Each refusal names `ccusage login NAME` (`src/auth.rs:183`, `:240-242`, `:378`; `src/usage.rs:887`). No surface shows a login's end. Ccusage's login type reads `expiresAt`, the access token's end, and does not read `refreshTokenExpiresAt` (`src/auth.rs:13-22`). The "token expired" of `ccusage list` is that access token (`src/cli.rs:294-300`). Ccusage renews it at its next fetch (`src/auth.rs:203-210`).

Change.

- The source is `claudeAiOauth.refreshTokenExpiresAt` in the stored login. Claude Code 2.1.332 writes it, and a refresh never moves it later (18683b52). Ccusage needs no count of 30 days and no new state file.
- It costs no request. Each surface below reads the stored login already (`src/usage.rs:821`, `src/cli.rs:293`).
- `ccusage list`: the end on each profile's line, at all times. `list` is the verb for local credential status (`src/cli.rs:21`, `:281-306`).
- `usage` text and the TUI's overview: one renderer, `lines()` (`src/display.rs:156-293`). It adds a line such as "login ends in 4d" in the warning period only, so the compact layout stays the same for most of a month. cc sets the period.
- The TUI's detail page and `--verbose`: the end at all times, in the verbose renderer (`src/display.rs:404`).
- `which` text: the same words on the account's line, in the period (`src/which/view.rs:61-98`).
- `which --json`: one added object for each account, `login`, with `ends_at` in RFC 3339 UTC, or null when the login holds no end. Insight 3 adds `state` to it. An added field keeps version 1 (`src/which/view.rs:14-16`, `README.md:190`).
- The Herdr panel reads `which --json`, and shows a tag in the period (`herdr/ccusage/main.js:279-328`). The mod is built into ccusage, so hv runs `ccusage herdr install` after the release (`README.md:218`). Until then the old mod works, and it ignores the field.
- `usage --json`: the same object on each report, with `ends_at` in Unix seconds, as its `fetched_at` is (`src/usage.rs:310-323`). That output has no version (`README.md:164`).
- `doctor`: ic's view is to leave it out. Outside shared mode it reads no credential contents (`README.md:27`, `src/doctor.rs:14-23`), so a line there breaks that promise. In shared mode it reads each store (`src/doctor.rs:100`, `:239`), and it could warn there alone. `list` gives the end in both modes.
- The JSON gives the time of the end. Each reader counts the days from it, because a count in a cached document goes stale.

Needs. Settled in 18683b52. Open there: whether hv's stored logins hold the field. Where a login holds none, the text shows nothing and the JSON shows null.

Verdict. Take. The end is in the login that Ccusage already reads on each call. cc says what Ccusage's own renewal does to a stored end (`src/auth.rs:348-361`), and whether the rule weighs a login's end.

What Intent has. Nothing that shows a login's end. intentd never renews a token (18683b52, point 3).

### Insight 3. An account list for a menu bar app

Today. True, and incomplete.

- `usage --all --json` prints a list of reports: `name`, `fetched_at` in Unix seconds, `cached`, `snapshot` (the endpoint's response, redacted), `error`, `subscription_type`, `rate_limit_tier` and `note` (`src/usage.rs:310-323`). It has no version.
- `which --json` is version 1: `version`, `now`, `cap`, `model`, `active`, `choice`, `activated` and `soonest`, then for each account `name`, `state`, `rank`, `percent`, `headroom`, `resets_at`, `reason`, `cause`, `scoped`, `session`, `fetched_at` and `error` (`src/which/view.rs:132-179`). The code names two programs that read it: the Herdr panel and geodica-estate (`src/which/view.rs:1-3`).
- `predict --json` is version 1 too (`README.md:201`). `list` prints text only (`src/cli.rs:281-306`).
- No JSON output prints an email, a login's end or a typed login state.

Change.

- CodexBar runs its program as `PROGRAM --list --json` (18683b52). Today `ccusage --list --json` fails with "unknown option: --list" (`src/cli.rs:97-125`).
- The shape that fits Ccusage: `--list` may stand where the command would, as `--all`, `--json` and `--refresh` do for `usage` (`src/cli.rs:56`, `:122-133`). `list --json` prints claude-swap's schema, version 1. It reads through the cache, as `which` does, so the bound of one request in five minutes for each account holds (`README.md:224`).
- `--switch-to` stays refused. Ccusage refuses an unknown option today (`src/cli.rs:123`), and a reader never switches (`README.md:160`; hv's decision 7).
- Ccusage holds most of a list: each profile's name, the active profile, each window's percent and reset, the plan, the fetch time and the error.
- It lacks a typed status. The four values, `ok`, `token_expired`, `relogin_required` and `unavailable` (18683b52), map onto the states above, which are text today. Insight 1's end is the other gap.
- The shape for the gap: `state` in each account's `login` object of `which --json`, beside insight 1's `ends_at`. cc says what each value means, since cc owns a contract's meaning and ic its shape. Version 1 stays.

Needs. Open: claude-swap's field names, whether the list needs the email, and how often CodexBar runs its program. vc did not check the schema against CodexBar.

Claude Usage and PR #18. Claude Usage reads the Keychain items itself and reads no list. So a list from Ccusage does not fix its stale names, and PR #18 stays needed while hv runs Claude Usage (vc's hold 5). If hv moves to a menu bar app that reads Ccusage, Claude Usage can go. Then PR #18 no longer matters to hv, and one of the three programs that read the endpoint goes (18683b52, point 9).

Verdict. Defer the list command until hv names a menu bar app that reads Ccusage. hv runs Claude Usage and Intent.app, and does not run CodexBar. Take the typed login state with insight 1, because each reader of `which --json` gains from it.

What Intent has. Intent.app, a menu bar app that runs on rhadamanth (18683b52, point 8). The estate's figures are intentd's, for one account that the estate does not name (point 5).

### Insights 4 and 5. Two README paragraphs

Insight 4, who can read the logins.

- Today. True (`README.md:137-141`). One more fact bears on it. Each write keeps the `apple-tool:` partition, so `/usr/bin/security` reads each item with no prompt (`README.md:121`). So each process of the same user can read every profile's login, on macOS as on Linux.
- Change. One paragraph after `README.md:141`, the paragraph on modes, in "Configuration and XDG paths". It says that an agent that runs as the same user can read the login of every profile. It says that an agent that reads untrusted text belongs under another Unix user.
- Needs. cc settles the macOS fact.
- Verdict. Take.

Insight 5, where a setup token fits.

- Today. True (`README.md:166`), and incomplete. `ccusage login` makes a full claude.ai login (`src/auth.rs:460`). It never makes a setup token. `ccusage run` removes `CLAUDE_CODE_OAUTH_TOKEN` (`src/auth.rs:442`, `README.md:53`), so a setup token given in that variable never reaches a session that `ccusage run` starts.
- Change. One paragraph after `README.md:166`, in "Usage and dashboard". It says that a setup token shows no usage, because the profile and usage endpoints answer 403 to it. It says that a session on a setup token starts with plain `claude`. It says that one normal login of the account in Ccusage shows that account's usage, which counts the work of all its sessions (the note's inference).
- One sentence after `README.md:117`, in "Configuration and XDG paths": never copy a profile's login to a second machine. A refresh revokes the old refresh token, so the two copies sign each other out (18683b52).
- Needs. Settled, as FleetLayer's statements (18683b52).
- Verdict. Take.

What Intent has. Nothing. These are Ccusage's own documents.

### Insight 6. Readings from the sessions

Today. True of Ccusage's own surfaces: they ask the endpoint only through the cache (`src/usage.rs:15`, `:839-848`). False of rhadamanth: three programs read the endpoint for the seated account, each with its own cache and wait (18683b52, point 9). Ccusage takes no reading from a session. It reads two variables of each running session, and nothing else (`src/sessions.rs:1-4`).

Change, if Ccusage took one: a verb, eg `ccusage statusline`, that reads the status line JSON on stdin, as `intent estate statusline` does. A status line command would pipe its input to it and ignore its exit code. It would print nothing on stdout, refuse a terminal on stdin, and find its profile from the session's own environment, as `src/sessions.rs` does for a running session. 18683b52 finds the figures in the status line input, and names no hook input that carries them.

Why ic drops it:

- Intent has built that step (18683b52, point 6). A Ccusage verb would replicate it (hv's decision 29).
- A reading names no account. Ccusage records no time of a switch (`src/config.rs:238-246`). So in shared mode, a reading taken just before a switch can land on the new account.
- A reading has no model's week (18683b52). So `which --model` and `predict` still need the endpoint.
- The gain is fresher figures for the seated account alone, and the cache already keeps them within five minutes.

Needs. Settled. Open: whether Intent promises the shape of its kept readings to other programs.

Verdict. Drop the Ccusage verb. If hv wants session readings, the step is one line in hv's status line command that feeds `intent estate statusline`. Nothing feeds it now (18683b52, point 7). That is Intent's side. A later read of Intent's readings by Ccusage needs Intent to name the account first.

What Intent has. `intent estate statusline`, built, and not fed on rhadamanth.

### Insight 7. Serve the rotator's coordinator

Today. True. `which --use` switches to the choice (`src/cli.rs:419-472`). The dashboard's `a` and the Herdr panel's confirmed click switch by a person's act (`README.md:160`, `:209`; `herdr/ccusage/main.js:191-206`). Nothing switches by itself.

Change.

- The coordinator is one process for each user. It listens on a Unix socket, with `GET /state` as a long poll and `POST /readings` (18683b52). So the program that serves it stays up.
- The nearest thing in Ccusage is `ccusage tui`. It stays up, with a worker that fetches and asks again once the cache's lifetime has passed (`src/display.rs:584-636`, `README.md:224`). It needs a terminal (`src/display.rs:603-605`), and it serves no other process.
- The Herdr panel stays up, but it is Herdr's process. It runs ccusage once for each tick (`herdr/ccusage/main.js:59`, `:143-145`).
- No interface serves this protocol and keeps "no daemon", because a long poll needs a server.
- With no daemon, a rotator can ask `ccusage which --json` when it chooses, through the shared cache (`README.md:224`). It can then start a session on the choice: `ccusage run NAME` outside shared mode, or, in shared mode, a session started with `CLAUDE_SECURESTORAGE_CONFIG_DIR` set from `ccusage dir NAME` (`README.md:80`).
- In shared mode, no running session moves alone. `use` moves every session (`README.md:76`), and hv alone runs it (decision 7).

Needs. Settled.

Verdict. Drop. The protocol needs a daemon. A move of one session does not fit shared mode. An automatic switch is against hv's decision 7 and `README.md:160`.

What Intent has. intentd, a machine-level daemon that already reads this endpoint. If hv wants a coordinator, it belongs with intentd or Cybri.

### The two that the note does not take

- A check by `claude -p`: ic agrees. Each fetch already proves a login with no model request. It reads the login, renews it when it must, checks its account and fetches (`src/usage.rs:808-916`).
- A hub and a daemon: ic agrees (`README.md:43`, `:224`). Intent has intentd.

### Other findings

1. Three programs read the usage endpoint for the seated account on rhadamanth: Ccusage, intentd and Claude Usage. Each has its own cache and its own wait, and Intent's issue 0658 records a 429 there (18683b52, point 9). Ccusage's bound of one request in five minutes for each account holds for Ccusage alone (`README.md:224`). The estate shows the seated account's figures and does not name the account (18683b52, point 5).
   - Option A. On a host where Ccusage runs, intentd takes its figures from `ccusage which --json`, which names the active account, and stops its own read of the endpoint. Intent's seat does it. The estate then names the account.
   - Option B. hv stops Claude Usage. hv does it. PR #18 then no longer matters to hv.
   - Option C. Leave it. The risk of a 429 stays.
2. `README.md:224` says that only ccusage asks the endpoint. Fix: say that the bound covers Ccusage alone, and that other programs that read the endpoint are outside it. XS, with insights 4 and 5.
3. `README.md:164` names five of the eight fields of `usage --json`. The code also prints `subscription_type`, `rate_limit_tier` and `note` (`src/usage.rs:310-323`). Fix: name all eight, and point readers to `which --json`, the versioned contract. Nit.
4. The "token expired" of `ccusage list` names the access token, which Ccusage renews at its next fetch (`src/cli.rs:294-300`, `src/auth.rs:203-210`). With insight 1's end on the same line, the two must read differently. Nit, for the design.

### Outside facts

The facts that this package needs are in 18683b52. Three stay open, and none of them changes a verdict above: whether hv's stored logins hold `refreshTokenExpiresAt` (insight 1), claude-swap's field names (insight 3), and whether Intent promises the shape of its kept readings (insight 6).

## Acceptance

Acceptance Criteria for this work package are RENDERED into `ST232a3ef/acceptance.md`, under the `WP-e244` heading. THAT FILE IS A GENERATED VIEW -- a row authored there is discarded by the next sync. The contract is canon in the thread's model, and the verbs write it: `intent ac new` and `intent at new` mint a row, `intent ac edit` and `intent at edit` reword or re-cite one, and `intent ac satisfy|unsatisfy|descope|rescope|withdraw|reinstate` and `intent at green|red|na` move its state. This cover never restates them.

---

_Generated by Intent v3 from the thread canon. Do not edit this file -- it is rendered from the model, and `intent doctor` reports any hand-edit as skew._
