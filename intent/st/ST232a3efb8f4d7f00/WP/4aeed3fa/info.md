---
wp_id: WP-4aee
title: Review of the model's side: logins, Keychain writes and usage sources
scope: S
status: Done
---

# WP-4aee: Review of the model's side: logins, Keychain writes and usage sources

## Objective

Check the model's side of the note's section 5 against the as-built code, and say what each change would be. The seat is cc.

For insights 1, 2, 4, 5 and 6, and for the rule of insight 7, give four things:

1. Today. Say whether the note's "Today" line is true in the code. Cite the file and the line.
2. Change. Say what the change is in the model, what it touches, its size and its risks.
3. Needs. Name each fact outside Ccusage that the change rests on. vc settles those in the premises package (18683b52).
4. Verdict. Take, defer or drop, with one reason.

Then say what Intent already does that bears on each insight, and name the command or the surface. hv's word of 11:50Z is that Ccusage does not replicate what Intent has (decision 29). The thread's Context lists what vc found first.

hv reviews the findings before anything is done with a recommendation (decision 29). So this package ends at its findings, and your verdict is your view, for hv to read.

Questions that vc wants answered:

- Insight 1. What does a stored login hold that says when the login ends? Does Ccusage record when `ccusage login` ran? Read the creation date of each Keychain item, as metadata only: is any login older than 30 days and still in use?
- Insight 2. Does each step that writes a login (park, seat, renewal, login, logout, adoption) update its Keychain item in place, or does it delete and add? Answer the same question for the files on Linux.
- Insight 4. Who can read each login today? Give the file modes, and what the Keychain's access list allows.
- Insight 5. What does Ccusage do today for a session that runs on a setup token (`CLAUDE_CODE_OAUTH_TOKEN`)?
- Insight 6. What does the cache need so that it can take a reading from a session? A reading has a time and an account, and the newest whole reading wins. How does a reading name its account across a switch?
- Insight 7. In shared mode, can one session move to another account while the others stay? What rule would Ccusage give a rotator: the rule of `which` as it is?

Write the answers into this package's body, then tell vc live. Make one pass. Read only: write no code, run no build or test, and run no binary against the real config.

cc's findings, 2026-11-29: one pass, read only. The code is Ccusage at 94b5a3f, whose `src/` last changed at 31935d5. The outside facts are vc's, from package 18683b52 (d978ec1). The Keychain reads were metadata only: `find-generic-password` with no `-w` and no `-g`. No binary ran against the real config. Each verdict is cc's view, for hv to read.

### Summary

| Insight                       | cc's verdict | Size         | Reason                                                                             |
| ----------------------------- | ------------ | ------------ | ---------------------------------------------------------------------------------- |
| 1. A login's end              | Take         | XS, then S   | The end is in the stored login, and Ccusage's renewal can move it or remove it     |
| 2. A write in place           | Drop         | none         | Each write is in place today. The split item of Claude Code 2.1.332 is a new risk  |
| 4. Who can read the logins    | Take         | XS           | It is true, and the README does not say what the modes mean                        |
| 5. A setup token              | Take         | XS and XS    | Ccusage counts a session on a setup token as one that follows a switch             |
| 6. Readings from the sessions | Drop         | none         | A reading names no account, and Intent already keeps the readings                  |
| 7. The rule for a rotator     | Drop; defer  | S (deferred) | The coordinator is a daemon. The five-hour term is hv's choice                     |

Two findings are not in the note: the split item (insight 2), and three programs that read one endpoint for one account (insight 6). cc agrees with both things that the note says not to take.

### Insight 1. A login's end

**Today.** True. No step warns before a login ends. A refused refresh says "Claude could not renew this login; run ccusage login NAME if retrying does not help" (src/auth.rs:231-246, 418). `ccusage list` warns only of an expired access token, which a renewal fixes (src/cli.rs:293-303).

**What a stored login holds.**

- `claudeAiOauth.expiresAt` is the access token's end, in milliseconds. Ccusage renews 60 seconds before it (src/auth.rs:201-215).
- `claudeAiOauth.refreshTokenExpiresAt` is the login's end, when the document holds it. Claude Code 2.1.332 writes it (vc's fact). Ccusage keeps the key in the document and never reads it: `Token` has no such field (src/auth.rs:10-22).
- Ccusage records no time for `ccusage login`. `auth::login` writes no time of its own, and it removes the profile's cache file (src/auth.rs:456-490). `seat.json` holds the seated profile's name alone (src/seat.rs:107-113).

**The Keychain items, read as metadata at 11:59Z.** All five are in hv's login keychain.

| Store                      | Item                               | Created           | Changed           |
| -------------------------- | ---------------------------------- | ----------------- | ----------------- |
| shared, `~/.config/claude` | `Claude Code-credentials-ca646b28` | 2026-10-23 06:15Z | 2026-11-29 09:30Z |
| engineering00              | `Claude Code-credentials-92dd75e3` | 2026-10-27 17:42Z | 2026-11-29 05:36Z |
| engineering01              | `Claude Code-credentials-c5365930` | 2026-10-27 17:43Z | 2026-11-28 09:49Z |
| engineering02              | `Claude Code-credentials-d5f0006d` | 2026-10-27 17:44Z | 2026-11-29 06:21Z |
| hello                      | `Claude Code-credentials-e4383f82` | 2026-10-27 17:36Z | 2026-11-29 11:35Z |

- Every item is older than 30 days, and every item changed in the last two days.
- Each profile's usage cache shows a good fetch at 12:00:09Z or 12:00:10Z today, with no 429 wait. So all four logins work now.
- An item's creation date is the date of its first write. A later login updates the item in place (vc's fact for insight 2). ISSUE:0008 gave hv `ccusage login hello` and `ccusage login engineering01` for the repair of 2026-11-17, and both items still show 2026-10-27.
- cc found no new login of engineering00 or engineering02 in the record after 2026-10-27. If there was none, both logins still renew more than 32 days after their sign-in. An end at about 30 days, as FleetLayer's page gives it, would not allow that. Their `refreshTokenExpiresAt` would settle it, and only hv reads it.

**What Ccusage's renewal does to a stored end** (vc's question). This is `Renewal::apply` (src/auth.rs:324-370).

- When the response gives `refresh_token_expires_in`, Ccusage writes the renewal's time plus that lifetime as the end (src/auth.rs:354-361). It does not compare that with the stored end. Claude Code keeps the earlier of the two, so a Ccusage renewal can move the end later.
- After that, Claude Code's next refresh keeps the earlier of Ccusage's end and its own new end. So the earlier, true end does not come back.
- When the refresh token changes and the response gives no lifetime, Ccusage removes the end (src/auth.rs:348-353). Claude Code adds no end to a login that has none, so that login has no stored end until its next sign-in.
- When the refresh token does not change and the response gives no lifetime, the end stays as it was.
- No following session reads a parked profile's store, unless a session is pinned to it. So Ccusage's renewal is what usually renews a parked login, and its rule decides that login's end. On rhadamanth, three of the four profiles are parked at any time.
- Which case happens depends on what `refresh_token_expires_in` holds at a refresh. If it holds the sign-in's remaining time, Ccusage's sum gives the same end as Claude Code's choice, and only the removal does harm. This is open.
- No test checks the end. The renewal fixture sends `refresh_token_expires_in` (src/auth.rs:595), and no assertion in `src/` or `tests/` reads `refreshTokenExpiresAt`.

**Does a move keep the field?** Yes. `refreshTokenExpiresAt` is a key of `claudeAiOauth` (src/auth.rs:342-361). A move carries the whole `claudeAiOauth` value from one store to the other, and changes nothing in it (src/seat.rs:9, 36-53, 243-247, 294-301). The store that the login leaves loses the whole value (src/seat.rs:55-62, 304-314). The `.claude.json` record that a switch copies holds no end (src/shared.rs:90-107).

**Change.** Two parts, in this order:

1. The renewal keeps the end as Claude Code 2.1.332 does. It writes the earlier of the stored end and the new end, keeps the stored end when the response gives no lifetime, and adds no end when none is stored. It touches `Renewal::apply` and adds the tests that are missing. Size XS. Seat: cc. Risk: low, because Ccusage does not read the field today.
2. Days left. A pure function takes the stored end and the time now. It gives the days left and a state: ok, ends soon, ended, or unknown when the login holds no end. The days left show in `usage`, the dashboard and `doctor`, and as a field in `which --json`. Size S. Seats: cc for the model, ic for where it shows and the field's shape. Ccusage needs no count of 30 days and no record of its own logins. Risk: a login whose end an earlier Ccusage renewal moved or removed shows a late or unknown end until its next sign-in.

**Needs.** What `refresh_token_expires_in` holds at a refresh (open). Whether hv's stored logins hold `refreshTokenExpiresAt` (open: hv's read). What Claude Code does with the stored end, if it does more than store it (open). Whether hv signed engineering00 or engineering02 in again after 2026-10-27 (hv).

**Verdict.** Take, part 1 first. Reason: the end is in the stored login, and Ccusage's own renewal can move it or remove it today.

**Intent.** Intent's usage shape holds no login end (vc's fact 5). Nothing to reuse.

### Insight 2. A write in place

**Today.** True, and the seat step writes the same way. Each write of a login goes through `Location::write` (src/auth.rs:109-127). Step by step:

- Park, seat and clear, the three writes of a move: each writes the store's whole new document (src/seat.rs:565-570). On macOS, `Item::update` first finds the item by its attributes, and refuses a missing one (src/keychain.rs:106-158). It then sends `add-generic-password -U` on the stdin of `security -i` (src/keychain.rs:191-214), and reads the item back from the keychain it found it in (src/keychain.rs:131-141).
- Clear writes the document without `claudeAiOauth`, and deletes no item (src/seat.rs:304-314). `use --none` leaves the shared store without a login the same way (src/seat.rs:296-299).
- Renewal: the same write, under Claude Code's refresh locks and its write lock (src/auth.rs:275-309).
- Adoption, the first switch on 0.1.8's layout: a renewal of the shared login to find its standing (src/usage.rs:640-663), then a move that may replace it (src/switch.rs:133-139). Both write in place.
- `ccusage login NAME`: Claude Code's own `claude auth login` writes the profile's item (src/auth.rs:456-466). Claude Code 2.1.332 writes with `add-generic-password -U` after it takes `.storage-write.lock` (vc's fact). For the seated profile, a move then seats the new login and clears the profile's own store (src/switch.rs:228-263).
- `ccusage logout NAME`: Claude Code's own `claude auth logout`, only for a profile that is not seated (src/cli.rs:264-280). How Claude Code removes the login is open. No following session reads that store.
- Linux: each write stages a new file of mode 0600 beside the old one and renames it over the old one (src/storage.rs:36-65). It then reads the file back (src/auth.rs:112-118). A reader opens the old file or the new one, and never finds no file. The `.claude.json` record is written the same way, under Claude Code's lock (src/shared.rs:90-107).

**The test exists in part.** `a_move_keeps_claude_items_readable_by_security` (src/seat.rs:1227-1324) runs a move on a disposable keychain. It checks that no item was added or removed, that each item stays readable by `security`, and that no write went to another keychain. `renewal_write_keeps_claude_items_readable_by_security` (src/auth.rs:817) checks that a renewal never makes a missing item. Both tests are `#[ignore]`, for a Mac with the Security service.

**A finding that the note does not have: the split item.**

- FleetLayer's page says that Claude Code 2.1.332 splits a document longer than 4032 characters into a second item, with a pointer in the first (vc's fact).
- Ccusage knows one item for each store. It writes that item in one `security -i` line of at most 4032 bytes, a limit it took from Claude Code 2.1.317 (src/keychain.rs:1-2, 21-23, 191-209).
- What Ccusage does with a split store depends on the pointer's form, which is open. If the first item holds no `claudeAiOauth`, usage fails for that profile, and a move refuses before any write (src/auth.rs:29-40; src/seat.rs:231-268, 470-480). If the first item holds the login and points to the rest, a move keeps the pointer's key, because it keeps every other key (src/seat.rs:48-53).
- Nothing is lost in either case, because every refusal comes before any write. `ccusage doctor` already reports the shared document's length against one line (src/doctor.rs:176-205).

**Change.** For the note's change: none, because each step already writes in place. A test that reads the item during a move would test Apple's `-U` alone. For the split, if it is real: a move refuses a split store with a message that names it (XS), or Ccusage reads and writes a split store as Claude Code does (S to M, with dc's test on a disposable keychain). Seat: cc.

**Needs.** The split in Claude Code 2.1.332's own code: when it splits, the second item's name, the pointer's form and the order of the writes (open). How `claude auth logout` removes a login (open).

**Verdict.** Drop the note's change. Reason: Ccusage writes every item in place today. Put the split item to hv.

**Intent.** Nothing.

### Insight 4. Who can read the logins

**Today.** True.

- macOS: the five stores are items in hv's login keychain (read as metadata today). After each Ccusage write, an item's access list holds the partition `apple-tool:`, and lets `/usr/bin/security` decrypt the item. The ignored tests assert both on disposable keychains (src/seat.rs:1307-1318; src/auth.rs:817).
- Ccusage keeps the items so on purpose, because Claude Code and Claude Usage read through `security` (src/keychain.rs:4-7).
- So any process of hv's user can run `security find-generic-password -w` and read the login of every profile, with no prompt, while the login keychain is unlocked. Ccusage itself reads them that way (src/keychain.rs:160-176).
- intentd is one more such reader. It takes the seated login's access token from the Keychain (vc's fact 3).
- cc did not read the real items' access lists. That needs `security dump-keychain -a`, which lists every item in the keychain.
- Files: directories have mode 0700 and files 0600 (src/storage.rs:9-65). A read refuses a file with another mode (src/storage.rs:67-119). So hv's user and root can read each `.credentials.json` on Linux.
- Ccusage's own files hold no token (src/auth.rs:10). The cache holds a SHA-256 of the access token with the email (src/usage.rs:296-308, 488-494). On rhadamanth, `config.toml` and the four cache files have mode 0600.

**Change.** None in the model. One README paragraph, which ic writes from these facts: each agent that runs as the same user can read the login of every profile, so an agent that reads untrusted text belongs under another user. Size XS.

**Needs.** None.

**Verdict.** Take. Reason: it is true, and the README gives the modes (README.md:43, 141) without what they mean.

**Intent.** Intent keeps no store of logins. intentd reads one login, as above.

### Insight 5. A setup token

**Today.** True. For a session on `CLAUDE_CODE_OAUTH_TOKEN`, Ccusage does the following:

- It never starts one. `ccusage run` removes `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_API_KEY` and the other overrides from the environment of `claude` (src/auth.rs:436-454).
- It cannot see one. Ccusage keeps two variables of each running session, `CLAUDE_CONFIG_DIR` and `CLAUDE_SECURESTORAGE_CONFIG_DIR` (src/sessions.rs:1-4, 159-175, 210-236). So a session on a setup token, with the shared config as its config, counts as one that follows a switch.
- `doctor` does not name such a session. `which`, `predict` and the dashboard do not count it among the sessions that a switch does not move (src/sessions.rs:251-280, 342-366). This rests on one open fact: that Claude Code uses `CLAUDE_CODE_OAUTH_TOKEN` before the stored login.
- It shows no usage for the token. Ccusage reads usage only with a stored `claudeAiOauth` login (src/auth.rs:23-40; src/usage.rs:808-898). The usage and profile endpoints answer 403 to a setup token (vc's fact).
- Ccusage never sends one refresh token twice (src/auth.rs:285-296, 399-400). That matches vc's fact: a refresh revokes the old refresh token, so two copies of one sign-in sign each other out.

**Change.**

1. A README paragraph, which ic writes (XS). A session on a setup token has no usage of its own in Ccusage, and a switch does not move it. Its work shows in its account's usage when that account is a profile. One normal login of each account, on one machine, shows that account's usage for every machine. Never copy a profile's login to a second machine.
2. A model change (XS). Seat: cc. The session listing also records whether `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` is set, as yes or no, and never the value. `doctor` then names such a session as one that a switch does not move, and the count includes it. Risk: `ps -E` prints each value, so the parser must keep the yes or no alone, as it keeps two paths today. The test line at src/sessions.rs:388 holds `ANTHROPIC_API_KEY=SECRET`.

**Needs.** That Claude Code 2.1.332 uses `CLAUDE_CODE_OAUTH_TOKEN` before the stored login (open). That a setup token's work counts in its account's windows (open).

**Verdict.** Take both. Reason: Ccusage counts a session on a setup token as one that follows a switch, which is false, and the README says nothing about such sessions.

**Intent.** Nothing.

### Insight 6. A second source of usage

**Today.** True for Ccusage, false for the host. Ccusage asks the endpoint through its cache, at most once in 300 seconds for each profile (src/usage.rs:13-15, 838-848). A forced refresh asks sooner, and no fetch happens inside a 429's wait of at least 30 minutes (src/usage.rs:18, 458-466, 843-847). But Ccusage is not the only reader. intentd and Claude Usage ask the same endpoint for the seated account on rhadamanth (vc's facts 1 to 4 and 9).

**What the cache would need** (vc's question).

- The cache is one file for each profile (src/usage.rs:730-733). It holds the time of the last good fetch, a 429 wait, the directory that holds the login, a SHA-256 of the exact access token with the email, the email it verified, and the endpoint's whole answer (src/usage.rs:296-308). A move resets it when the login's directory changes (src/usage.rs:808-819).
- The bind to the token is a proof of identity. `use` takes a cache that verified the exact token as proof of whose the outgoing login is (src/usage.rs:547-583, 602-609, 722-728). A reading carries no token. So a reading must never set `credential_id` or `verified_email`, or a switch could move an unverified login. A reading would need a field of its own.
- A reading does not name its account (vc's fact). In shared mode every following session reads the shared store, so a reading names only the shared config. Which profile that was depends on when the session last loaded its login.
- Ccusage keeps the current seat alone, with no times (src/seat.rs:107-113). So a reading made before a switch and posted after it lands on the wrong profile. In shared mode, a reading cannot name its account across a switch. Outside shared mode, each profile has its own config directory, and that directory names the profile.
- A reading is not whole. It gives the five-hour and seven-day windows (vc's fact). The snapshot also holds each model's week and its share (src/usage.rs:133-226), which `which` and `predict` use (src/which.rs:177-185, 211-228). So a reading could only refresh two windows of a snapshot. `which` takes one time for each report (src/which.rs:186-197), so a snapshot of mixed times needs a new rule.
- Each good fetch adds samples to the history (src/usage.rs:919-942). A reading on the wrong profile would put a false fall into `predict` (src/predict.rs:110-111).

**Weighed against Intent.**

- Intent has built both sources. intentd asks the endpoint for the seated login every five minutes, and keeps the last good reading (vc's facts 1 to 4). `intent estate statusline` keeps each session's `rate_limits` (vc's fact 6). Nothing feeds it on rhadamanth (vc's fact 7).
- A session reading would give Ccusage two windows that its own fetch already gives, for every account, every five minutes. The reading also names no account.
- The cost that hv pays today is three readers of one endpoint for one account, each with its own cache and its own wait after a 429. Intent's issue 0658 records a 429 (vc's fact 9).

**Change.** None in Ccusage for readings. A finding for hv instead: fewer readers of the endpoint for the seated account. That is a contract between Intent and Ccusage: cc on what it means, ic on its shape, and Intent's seats on Intent's side. For example, intentd could take the seated account's figures from Ccusage's cache while the cache is fresh, and ask the endpoint only when it is not. Ccusage's figures name the profile, so the estate could also say whose figures it shows. Today, after `ccusage use`, the estate shows the new account's figures with no sign of the change (vc's fact 5).

**Needs.** None more for the verdict.

**Verdict.** Drop the note's change. Reason: in shared mode a reading cannot name its account, a reading is not whole, and Intent already keeps the readings. Put the three readers to hv.

### Insight 7. The rule for a rotator

**In shared mode, can one session move to another account while the others stay?** (vc's question) No.

- Every following session reads the seated login from the shared store. So a switch moves them all, at their next request (src/seat.rs:1-4; src/switch.rs:27-40).
- `ccusage run NAME` in shared mode first switches the shared login to NAME (src/cli.rs:357-370). So it moves the other sessions too.
- A session keeps another account only when it starts pinned to a profile's own store, with `CLAUDE_SECURESTORAGE_CONFIG_DIR` or `CLAUDE_CONFIG_DIR`. Ccusage reports such a session as one that a switch does not move (src/sessions.rs:251-280, 342-360). It refuses a move that would empty a store such a session reads (src/switch.rs:209-226). ISSUE:0008 came from sessions pinned this way.
- Outside shared mode, each profile is its own config directory, and `ccusage run NAME` starts one session on NAME's store (src/cli.rs:365-367). A session's account is set when the session starts. Ccusage moves no running session.

**The rule of `which` as it is** (vc's question). The rule names one account for the host (src/which.rs:1-6, 101-139). An account is eligible when its usage is at most 300 seconds old, its weekly reset is ahead, and its weekly percent is under the cap, 95 by default (src/which.rs:16-17). The soonest weekly reset wins, then the most headroom, then the name. With a model named, that model's week must be under the cap too. The rule does not serve a rotator as it is:

1. It ranks on the week alone. It notes the session window, the endpoint's `five_hour` (src/usage.rs:264-267), and never ranks on it (src/which.rs:58-59, 177-185). `which` shows it as "session N% used" (src/which/view.rs:93-94). So the rule keeps an account as its choice while that account's five-hour window is full and its week is under the cap. A rotator moves a session before its account runs out, and an account often runs out on its five-hour window first.
2. It needs fresh usage for every account. A coordinator that polls nothing and takes the sessions' readings (vc's fact for insight 7) gets readings that name no account (insight 6). The rule would then find each account stale, or put a reading on the wrong account.
3. It gives one answer for every session. That fits shared mode, where the sessions move together, and `which --use` applies that answer now. A move of one session needs a store for each session.

The coordinator is one process for each user, on a Unix socket, and it stays up (vc's fact). That is a daemon, which Ccusage does not have. Intent has intentd and the estate for that machinery.

**Change**, for hv's choice and apart from any rotator: a five-hour term in the rule. An account whose five-hour window is at or above the cap ranks after the eligible accounts until its five-hour reset. It touches `assess` and `choose` (src/which.rs:101-233). So `which`, the dashboard's marker and `predict`'s simulation change together, because all three call `choose` (src/which.rs:3-5). Size S. Seats: cc for the rule, ic for the text of the reason. Risk: `predict`'s projection moves, and the rule needs a tie-break for two accounts at their five-hour limit.

**Needs.** None for the rule.

**Verdict.** Drop the coordinator. Reason: it is a daemon, and Intent has the machinery. Defer the five-hour term to hv: take it only if hv wants `which` and `which --use` to move off an account at its five-hour limit.

### What the note says not to take

cc agrees with both. Ccusage's usage fetch proves each login with no model request (src/usage.rs:808-898). Ccusage needs no daemon.

### Outside facts still open

1. What `refresh_token_expires_in` holds at a refresh: the sign-in's remaining time, or a new full length (insight 1).
2. Whether hv's stored logins hold `refreshTokenExpiresAt`. Only hv reads a real item (insight 1).
3. What Claude Code 2.1.332 does with the stored end, if it does more than store it (insight 1).
4. Whether hv signed engineering00 or engineering02 in again after 2026-10-27. This tests the end at about 30 days (insight 1).
5. Claude Code 2.1.332's split of a long document: when it splits, the second item's name, the pointer's form and the order of the writes (insight 2).
6. How `claude auth logout` removes a login (insight 2).
7. Whether Claude Code 2.1.332 uses `CLAUDE_CODE_OAUTH_TOKEN` before the stored login (insight 5).
8. Whether a setup token's work counts in its account's windows (insight 5).

## Acceptance

Acceptance Criteria for this work package are RENDERED into `ST232a3ef/acceptance.md`, under the `WP-4aee` heading. THAT FILE IS A GENERATED VIEW -- a row authored there is discarded by the next sync. The contract is canon in the thread's model, and the verbs write it: `intent ac new` and `intent at new` mint a row, `intent ac edit` and `intent at edit` reword or re-cite one, and `intent ac satisfy|unsatisfy|descope|rescope|withdraw|reinstate` and `intent at green|red|na` move its state. This cover never restates them.

---

_Generated by Intent v3 from the thread canon. Do not edit this file -- it is rendered from the model, and `intent doctor` reports any hand-edit as skew._
