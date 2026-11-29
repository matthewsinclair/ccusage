---
wp_id: WP-fa1b
title: Review of proof and release cost: tests, the Linux leg and installs
scope: XS
status: Done
---

# WP-fa1b: Review of proof and release cost: tests, the Linux leg and installs

## Objective

Say how each change of the note's section 5 would be proven and released. The seat is dc.

For each of the seven insights, give four things:

1. Proof. Say how the change is tested without a real login: the disposable keychains of `docs/releasing.md`, a throwaway HOME, or the Linux leg on kovacs.
2. Release. Say what the change adds to a cut: a verb's completions, the formula, the Herdr mod, or documents.
3. Install. If the change needs something outside the binary (a hook, a status line command, or a service), say where it lives and who installs it.
4. Size. Give the size of the proof, and any risk to the pipeline.

Then say what Intent already does that bears on each insight, and name the command or the surface. hv's word of 11:50Z is that Ccusage does not replicate what Intent has (decision 29). The thread's Context lists what vc found first.

hv reviews the findings before anything is done with a recommendation (decision 29). So this package ends at its findings, and your verdict is your view, for hv to read.

Questions that vc wants answered:

- Insight 2. Can a test read the shared item during a switch, on a disposable keychain? What does the harness of the release document give today?
- Insight 6. A hook or a status line command is part of hv's Claude Code config, which Molt owns. What is the smallest install that ships with ccusage, as `ccusage herdr install` ships the mod?
- Insight 7. Does a coordinator need a process that stays up? What would that mean for the pipeline and for "no daemon"?

Write the answers into this package's body, then tell vc live. Make one pass. Read only: write no code, run no build or test, take no Desk slot, and make no kovacs login.

## Findings

dc's one read-only pass, written 2026-11-29 12:01Z by date -u, at main e7ef749. The source is section 5 and lines 123 to 149 of Cybri's `docs/research/fleetlayer-deepdive.md` (sha256 `b19cea4d9b52827f`, as the thread says). The verdicts are dc's view, for hv to read.

### The answer first

- Each of insights 1 to 6 can be proven without a real login, with the harness that Ccusage has today. Insight 2 needs one more check in a test that exists.
- Only the premise of insight 1 cannot be proven by a test: that a login ends 30 days after its sign-in. It needs an outside source, or a real login that hv watches for 30 days.
- Insights 1 to 6 add no shell completions, no formula change, no change to the release config and no service. Ccusage ships no completions today. A change to the Herdr mod ships inside the binary.
- Insight 6 needs no install from Ccusage if Ccusage reads what `intent estate statusline` keeps already. An intake of Ccusage's own would copy what Intent does (decision 29).
- Insight 7 needs a process that stays up if the coordinator receives the sessions' readings. That breaks "no daemon", and its cost to the pipeline is L. Intent's `intentd` stays up already.
- Insight 7 also switches accounts by itself. hv's decision 7 says that hv alone runs `ccusage use`.

### What the pipeline gives today

- **`cargo test`.** Unit tests and CLI tests, on rhadamanth's gates, on CI's four targets and on the kovacs leg. A fake `claude` writes `.credentials.json` (tests/cli.rs:28-48). Each CLI test runs in a throwaway HOME and XDG tree, with `CLAUDE_CONFIG_DIR` removed (tests/cli.rs:93-105). Loopback HTTP fixtures stand in for the usage and token endpoints (src/loopback.rs). Each unit test has a private scratch directory (src/scratch.rs).
- **`test keychain`.** Two ignored tests on disposable keychains, on macOS only: renewal (src/auth.rs:817) and the login move (src/seat.rs:1227). rhadamanth's gates and CI's macOS step run them. The filter is the name `readable_by_security` (bin/.devbin/config.yaml), so a new test with that name joins the run.
- **The kovacs leg.** `check all`, `test all`, `build` and `doctor` on Linux ARM64, before the cut. Linux clippy finds code that only a macOS arm reads. dc's driver needs the fix of dc's todo 17 before its next use.
- **`brew test`.** On the tap's CI, on macOS and Linux, with fixture data: `ccusage --version`, `usage --demo` (it asserts `PLAN USAGE`), `init` and `add` (packaging/homebrew/ccusage.rb).
- **hv's look.** hv looks at the Herdr panel from a build, as for 0.1.10 and 0.1.11.

Facts that bear on what each insight adds to a release:

- Ccusage has no completion verb, and the formula installs no completions. A new verb adds `ccusage help` text and README text only.
- The Herdr mod's files are built into the binary (src/herdr.rs:40-44). So a mod change ships with the binary. After `brew upgrade`, hv runs `ccusage herdr install`. It replaces a copy that it wrote and that nobody has edited.
- `which --json` and `predict --json` are contracts at version 1. An added field keeps the version (README.md:190 and :201).
- None of insights 1 to 6 changes the `release:` or `formula:` block. So the cut needs no release dry run for them. dc's todo 17 runs one only when the release config moves.

### Insight 1. Warn before a login's 30 days end

- **Proof.** The days left are a pure function of a login's end, or its sign-in time, and the time now. Unit tests prove it with a fixed clock.
- A CLI test with the fake `claude` proves that `ccusage login` records the sign-in time. It also proves that `usage`, `doctor` and `which --json` show the days left.
- A login made before the change has no recorded time. So the test also proves that Ccusage says that the end is not known, and does not guess. No real login is used.
- **The limit of the proof.** No test can prove the premise: that a sign-in ends after 30 days whatever its refreshes. If the premise is false, the warning is wrong each month. The proof needs an outside source (vc's package 18683b52), or one real login that hv watches past day 30.
- **Release.** A field in `which --json`, at version 1. Lines in `usage`, the dashboard and `doctor`. If the panel shows the days left: a mod change, and hv's look. README and CHANGELOG. The formula's test asserts `PLAN USAGE` in `usage --demo`, so the change keeps that heading.
- **Install.** None.
- **Size.** S. Risk to the pipeline: low. The new code is the same on macOS and Linux, and the kovacs leg covers Linux.
- **Intent.** Nothing in Intent tracks the end of a Claude login.

### Insight 2. Write each Keychain item in place during a switch

- **Today in the code.** Each Keychain write finds its item first, and refuses when the item is missing. Then it writes with `add-generic-password -U` on `security -i`, and reads the item back (src/keychain.rs:106-143).
- A file store is written to a temporary file, which is renamed over the old one (src/auth.rs:110-116, src/storage.rs:37-55). So a reader sees the old file or the new one, never none. cc confirms each step of the seat path (package 4aeed3fa).
- **Proof: vc's question.** Yes, a test can read the shared item during a switch, on a disposable keychain. The harness makes a disposable keychain under `~/Library/Keychains` (src/keychain.rs:267). It adds items as Claude Code does, and reads them as Claude Code does. It also reads each item's access list and the list of items.
- The move's test reads the items before the move and after it, not during it. It proves that the move makes no item. It does not prove that the move never deletes an item and adds it again.
- dc's recommendation: read each item's creation time (`cdat`, from the item's attributes, metadata only) before the move and after it. An update in place keeps the time, and a delete and an add gives a new one. The test's first run on today's code proves that the time stays.
- The times have a resolution of one second, so the test first waits past the next whole second. The check is deterministic, and it adds one read to the harness.
- A second way is weaker. A thread reads the shared item again and again during the move. It finds a gap only when one of its reads falls in the gap, and its timing can make a gate flaky. dc does not recommend it.
- **Release.** A test only, and a CHANGELOG line if the seat path changes.
- **Install.** None.
- **Size.** XS. The test needs the macOS Security service, so it runs in `test keychain` on macOS. It can fail to make its keychain inside an agent sandbox, as docs/releasing.md says.
- **Intent.** Nothing.

### Insight 3. An account list for a menu bar app

- **Proof.** A CLI test prints the list from a throwaway XDG tree and a fixture cache, and compares it with a golden file. No real login is used.
- The test is only as good as its golden file. The file must come from the reader's own format (the account list of claude-swap, which CodexBar reads), not from FleetLayer's page. Otherwise the test proves only that Ccusage agrees with itself.
- **Release.** A new verb or flag: `ccusage help` text, README and CHANGELOG. It is a second JSON contract, which Ccusage keeps for a reader that Ccusage does not test.
- **Install.** The menu bar app is outside Ccusage, and hv installs it.
- **Size.** S. Risk: the outside format can change, and no gate of Ccusage sees the change.
- **Intent.** Intent has a menu bar app (`intent app`). For a reader of Intent's, `ccusage which --json` is a versioned contract already, so it needs no second format.

### Insight 4. Say who can read the logins

- **Proof.** Text only. The facts are cc's (package 4aeed3fa), and Ccusage's own tests prove them already.
- On macOS, the move's test asserts that each item keeps `/usr/bin/security` in its decrypt list (src/seat.rs:1315). So with the keychain unlocked, a process of the same Unix user can read the login of each profile through `security`, with no prompt.
- On Linux, the files have mode 0600, and `doctor` checks it (README.md:141).
- **Release.** README and CHANGELOG. The text reaches readers with the next push upstream, which is a release.
- **Install.** None.
- **Size.** XS. No risk to the pipeline.
- **Intent.** Nothing.

### Insight 5. Say where a setup token fits

- **Proof.** Text only. Ccusage reads usage for the login of each profile, not for each session. `ccusage run` removes `ANTHROPIC_API_KEY` and `CLAUDE_CODE_OAUTH_TOKEN` from the environment that it gives claude (src/auth.rs:440-451).
- Two facts come from outside, and go to vc's package 18683b52. A setup token gets 403 from the usage endpoint. Two copies of one login sign each other out at a refresh.
- **Release.** README and CHANGELOG.
- **Install.** None.
- **Size.** XS. No risk to the pipeline.
- **Intent.** Nothing.

### Insight 6. A second source of usage, from the sessions

- **Proof.** It has two parts. First, the rule that the newest whole reading wins is a pure function. Fixture readings with their times prove it.
- Second, each reading must go to the right account. In shared mode, the sessions share one config directory, and a switch moves the login under the sessions that run. So the test needs a fixture with a switch between a reading and its intake. A reading made before the switch belongs to the old account.
- The rule is cc's, and this second test is the one that matters. No real login is used, because the readings are fixture JSON.
- **The limit of the proof.** The status line input is Claude Code's, and a Claude Code upgrade can change it. A fixture cannot see that change. So the intake must ignore a reading that it cannot read, and `doctor` must say so.
- **Install: vc's question.** The smallest install that ships with Ccusage is none. hv's status line command can pipe its input into `intent estate statusline`. That step keeps the newest `rate_limits` of each session as the estate's usage fallback (`intent llm guide`).
- If Intent keeps those readings where Ccusage can read them, with enough to name the account, then Ccusage reads them. It ships no hook, no status line command and no install verb.
- If that is not possible, the next smallest is a verb, eg `ccusage statusline`. It reads the input on stdin, keeps the reading and prints nothing. hv's status line script calls it beside Intent's step.
- Ccusage ships the verb, and Molt-matts carries the one line, as hv carries the Herdr panel's line in keys.json (decision 17). Unlike `ccusage herdr install`, no verb of Ccusage writes Claude Code's settings, because Molt owns that file.
- This second route takes the same readings a second time, which decision 29 rules against.
- **Release.** To read Intent's store: a CHANGELOG line, and a README line that names Intent as the source. For a verb of its own: `ccusage help` text, README, CHANGELOG, and the line in Molt-matts.
- **Size.** S to read Intent's store. M for an intake of Ccusage's own. Risk: a store of Intent's that Ccusage reads becomes a contract between the two projects, so Intent must keep it versioned.
- **Intent.** `intent estate statusline` takes the readings already. This is the main case of decision 29 in the thread.

### Insight 7. Serve an account rotator's coordinator

- **Vc's question: does a coordinator need a process that stays up?** It depends on the interface, which only FleetLayer's page describes.
- If the mod only asks which account comes next, a command answers that, with no process that stays up. `ccusage which --json` is that command today.
- If the coordinator receives the readings that the sessions post, something must listen. That is a process that stays up, and it breaks "no daemon" (README.md:43).
- **What a process that stays up costs the pipeline.** A launchd agent on macOS and a systemd user unit on Linux, with their install and removal. Tests of a server: it starts, answers, stops, and starts again after a crash. A port or a socket that it owns.
- Also: a test of the Linux unit on the kovacs leg, and a `service do` block in the formula, which the tap's `brew audit --strict` reads and `brew test` cannot run. The release config moves, so the cut needs a release dry run. A process that holds tokens is a larger target for an attack. Size L.
- **Release, if a command is enough.** Nothing new, because `which --json` exists. Size XS.
- **A premise for hv.** A rotator moves sessions between accounts by itself. In shared mode a move is `ccusage use`, and hv's decision 7 says that hv alone runs it. So hv decides this premise before any design.
- **Intent.** `intentd` is a machine-level daemon that stays up already (`intent daemon`). A coordinator that must stay up goes there, or to Cybri, and calls Ccusage's rule as a command.

### The two exclusions

- **A check by `claude -p`.** dc agrees that Ccusage does not take it. No test can prove it without a real login, and each check spends tokens. A usage fetch proves a login already, with no model request.
- **A hub and a daemon.** dc agrees. Intent's `intentd` and Cybri cover the fleet side.

### Outside facts that dc needs (for vc's package 18683b52)

1. Insight 1: does a claude.ai sign-in end 30 days after it is made, whatever its refreshes? Does Claude Code's stored credential hold that end?
2. Insight 3: the account-list format that CodexBar reads, from the source of claude-swap or CodexBar, with its version. It becomes the golden file.
3. Insight 5: does a setup token get 403 from the usage endpoint? Do two copies of one login sign each other out at a refresh?
4. Insight 6: does Claude Code's status line input carry `rate_limits`, and anything that names the account or the config directory? Where does `intent estate statusline` keep a reading, in what form, and can another program read it? What does hv's status line command run today, in Molt-matts?
5. Insight 7: the interface of the coordinator: HTTP, a socket or a command. Who starts it? Can the mod call a command in its place?

### What every change shares

- Everything that hv rules in goes into one cut. Each builder proves its unit with one measured run in a Desk slot. dc runs the kovacs leg at the final tip in one heavy slot, after the fix of todo 17.
- No change for insights 1 to 6 moves the release config. Only a process that stays up (insight 7) moves it.
- A change to the Herdr panel adds hv's look to the sequence of the cut.

## Acceptance

Acceptance Criteria for this work package are RENDERED into `ST232a3ef/acceptance.md`, under the `WP-fa1b` heading. THAT FILE IS A GENERATED VIEW -- a row authored there is discarded by the next sync. The contract is canon in the thread's model, and the verbs write it: `intent ac new` and `intent at new` mint a row, `intent ac edit` and `intent at edit` reword or re-cite one, and `intent ac satisfy|unsatisfy|descope|rescope|withdraw|reinstate` and `intent at green|red|na` move its state. This cover never restates them.

---

_Generated by Intent v3 from the thread canon. Do not edit this file -- it is rendered from the model, and `intent doctor` reports any hand-edit as skew._
