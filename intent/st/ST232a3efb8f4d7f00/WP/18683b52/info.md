---
wp_id: WP-1868
title: Premises from outside: FleetLayer's pages and Claude Code's facts
scope: S
status: Done
---

# WP-1868: Premises from outside: FleetLayer's pages and Claude Code's facts

## Objective

Settle each fact outside Ccusage that the seven insights rest on. The seat is vc.

The note marks each of these premises "not checked" or "not tested":

- Insight 1. A normal sign-in ends 30 days after it is made, however often Claude Code refreshes it.
- Insight 3. The account-list format is claude-swap's, at schema version 1, and a menu bar app (CodexBar) reads it.
- Insight 5. A setup token lasts a year, never refreshes, has only the inference scope, and cannot read usage. Two copies of one sign-in sign each other out at a refresh.
- Insight 6. A session can read the five-hour and seven-day figures as it works, and can post them.
- Insight 7. The account rotator's coordinator has an interface that a tool other than FleetLayer can serve.

For each premise, record true, false or still open, with its source. The sources are FleetLayer's two pages at v0.4.5 (the Claude accounts guide and the plugin's page), claude-swap, CodexBar and Claude Code's own documents.

Write the facts into this package's body. The seats read them there.

Also record what Intent already does that bears on an insight (hv's decision 29): `intent estate statusline`, `intentd`, the menubar app and the estate page. Say what each one holds today, and where its usage figures come from.

vc recorded these facts on 2026-11-29. Each one names its source. "Open" marks what no source settles yet.

### Sources

- FleetLayer's two pages at its release v0.4.5, read from its repository: `docs/guides/claude-accounts.md` and `docs/plugins/claude-auth-manager.md`. Its author says that the token facts were tested in November 2026.
- Claude Code 2.1.332, the version installed on rhadamanth: its own code, read from the binary.
- Intent 3.5.6: `intent llm guide`, the module `native/rust/crates/intentsvcs/src/estate/usage.rs` in Intent's repository, and the reading that intentd keeps on rhadamanth.
- Ccusage at 61e59e1: only the lines that a premise touches.
- hv's Claude Code settings on rhadamanth: the status line command only.

### What Intent already does

1. intentd reads the same usage endpoint as Ccusage, `https://api.anthropic.com/api/oauth/usage` (Intent's `estate/usage.rs`; Ccusage's `src/usage.rs:10`).
2. intentd reads it at most once in five minutes. It waits longer after a failure, and never asks sooner than a 429's `Retry-After`. It keeps the last good reading through a restart.
3. intentd takes the access token from the Keychain item of one Claude config directory. It never renews a token.
4. On rhadamanth, intentd reads the endpoint now. Its kept reading is stamped 2026-11-29T11:56:27Z, with a wait of 300 seconds.
5. Intent's `usage` shape holds the source, an error, the time of the reading, the five-hour window, the seven-day window and each model's week. It does not name the account. After `ccusage use`, the estate shows the new account's figures and gives no sign that the account changed.
6. `intent estate statusline` keeps the `rate_limits` that Claude Code gives a status line command: `five_hour` and `seven_day`, each with `used_percentage` and `resets_at`. It keeps one file for each session. Intent measured the field on Claude Code 2.1.310. This is the second source of insight 6, and Intent has built it.
7. On rhadamanth, nothing feeds that step. hv's status line command runs `ccstatusline` alone, and Intent keeps no session reading.
8. Intent has a daemon (intentd, running) and a menubar app (Intent.app, running). They bear on insights 7 and 3.
9. Three programs read the endpoint for the seated account on rhadamanth: Ccusage, intentd and Claude Usage. Each has its own cache and its own wait after a failure. Intent's issue 0658 records a 429 from this endpoint.

### The premises

Insight 1, a login's end: true in Claude Code. The length comes from the server.

- Claude Code 2.1.332 stores `claudeAiOauth.refreshTokenExpiresAt`. It computes it from `refresh_token_expires_in` in the token response.
- At a sign-in, it stores the new end. At a refresh, it stores the earlier of the stored end and the new end, so a refresh never moves the end later. When the stored login has no end, a refresh adds none.
- FleetLayer's page says that the end is about 30 days after the sign-in, and that the usage endpoint does not give it.
- So Ccusage can read each login's end from the stored login. It needs no count of 30 days.
- Open: whether hv's stored logins hold the field. Only hv reads a real Keychain item.
- Ccusage differs from Claude Code here (`src/auth.rs:346-360`). At its own renewal, Ccusage writes the time of the renewal plus the new lifetime as the end. It removes the end when the refresh token changes and the response gives no lifetime. It does not keep the earlier end. cc says what this does to a stored end.

Insight 2, a write in place: true for Claude Code.

- FleetLayer's page says that Claude Code 2.1.332 writes its Keychain items with `security -i` and `add-generic-password -U`, and takes `.storage-write.lock` first. The binary names that lock.
- The page says that Claude Code splits a login longer than 4032 characters into a second item, with a pointer in the first.
- cc answers for Ccusage's own writes.

Insight 3, the account list: true as FleetLayer states it. Not checked against CodexBar.

- CodexBar has a setting "Read accounts from claude-swap" and a path for the program. FleetLayer's program answers `--list --json` in claude-swap's schema, version 1, and refuses `--switch-to`.
- A status in the list is `ok`, `token_expired`, `relogin_required` or `unavailable`.

Insight 5, a setup token: FleetLayer's statements.

- A setup token lasts a year, never refreshes and has only the `user:inference` scope. The profile and the usage endpoints answer 403 to it.
- A session on a setup token loses claude.ai connectors, and very likely artifacts, Remote Control and cloud sessions.
- A refresh uses a refresh token once. The server returns a new one and revokes the old one. So two holders of one sign-in sign each other out.
- `CLAUDE_SECURESTORAGE_CONFIG_DIR` is true in Claude Code 2.1.332. When it is set, Claude Code reads the login from that directory's store, whatever `CLAUDE_CONFIG_DIR` says. Ccusage already uses it: versions 0.1.6 to 0.1.8 gave it to each session, and `ccusage dir NAME` prints a parked profile's directory for it (`README.md:76-91`).

Insight 6, readings from the sessions: true.

- Claude Code gives a status line command the `rate_limits` of point 6 above. The binary also names `rate_limit_event` and the `anthropic-ratelimit-unified` response headers.
- A reading does not name its account. Only the endpoint gives each model's week.

Insight 7, the rotator's coordinator: true as FleetLayer states it.

- The rotator is a separate Claude Code mod, `ivokund/claude-account-rotator`. FleetLayer uses a fork for many sessions, `ndbroadbent/claude-account-rotator`, at 0.7.7 or later.
- The coordinator is one process for each user. It listens on a Unix socket, `~/.claude/account-rotator/coordinator.sock`, with `GET /state` as a long poll and `POST /readings`. So a program that serves it stays up.
- FleetLayer's guide names the fork for many sessions on one machine.

### Facts settled after the seats' reviews

cc's review named eight outside facts. vc settled four from Claude Code 2.1.332's own code and from FleetLayer's pages. Four stay open.

- Claude Code warns by itself before a login ends. It has a notice, `oauth-expiry`, that says "Your login expires in N days" with the hint "run /login to renew". It counts the days from the stored `refreshTokenExpiresAt`, inside a period before the end. A session shows it for the login that the session reads. In shared mode that is the seated login. No session reads a parked login, so nothing warns for one.
- The split of a long login is true. When a document is longer than the limit of `security -i`, Claude Code moves sections of it into a second item and keeps a pointer in the first. It writes both with `add-generic-password -U`. It refuses the write when the sections that must stay are still too long. Which sections must stay: open, for the design.
- `CLAUDE_CODE_OAUTH_TOKEN` is used before the stored login. FleetLayer's guide says to unset it and `ANTHROPIC_API_KEY`, because each one overrides the stored login.
- A setup token's work counts in its account's windows. FleetLayer's page says that sessions on a setup token report the five-hour and seven-day figures of their account.

Still open:

1. What `refresh_token_expires_in` holds at a refresh: the sign-in's remaining time, or a new full length. Only a real refresh shows it.
2. Whether hv's stored logins hold `refreshTokenExpiresAt`, and what date each one gives. Only hv reads a real Keychain item.
3. Whether hv signed engineering00 or engineering02 in again after 2026-10-27. If not, those logins are older than 30 days and still renew, which an end at 30 days does not allow.
4. How `claude auth logout` removes a login, and claude-swap's own field names. No verdict rests on either.

## Acceptance

Acceptance Criteria for this work package are RENDERED into `ST232a3ef/acceptance.md`, under the `WP-1868` heading. THAT FILE IS A GENERATED VIEW -- a row authored there is discarded by the next sync. The contract is canon in the thread's model, and the verbs write it: `intent ac new` and `intent at new` mint a row, `intent ac edit` and `intent at edit` reword or re-cite one, and `intent ac satisfy|unsatisfy|descope|rescope|withdraw|reinstate` and `intent at green|red|na` move its state. This cover never restates them.

---

_Generated by Intent v3 from the thread canon. Do not edit this file -- it is rendered from the model, and `intent doctor` reports any hand-edit as skew._
