---
verblock: "2026-11-29T12:14:31Z:v0.1: vc - findings of the FleetLayer review, for hv's review"
---

# Findings: Claude Code accounts and usage, after the FleetLayer review

vc wrote this report for hv on 2026-11-29, in thread ST232a3efb8f4d7f00. hv reviews it before anything is done with a recommendation (hv's decision 29). Each view below is a view. No seat acts on one.

## Answer first

- FleetLayer gives Ccusage little that is new. Of the note's seven ideas, Intent has built one, Ccusage has built one, two are short README texts, and two are fleet machinery that Intent or Cybri covers.
- One idea has weight: say when each login ends. The end is stored in each login. Claude Code warns for one login only. Ccusage's own renewal can change the stored end.
- The review found more outside the seven ideas than inside them. The main finding: three programs ask one usage endpoint for one account, and Intent's estate does not say whose figures it shows.

## How the review was made

- cc read the model's side, ic the interfaces, and dc the proof and release cost. Each made one pass and read only. Their findings are in packages 4aeed3fa, e2442789 and fa1b56e3.
- vc read FleetLayer's two pages at v0.4.5, the code of Claude Code 2.1.332 as installed on rhadamanth, and Intent's usage module and guide. Those facts are in package 18683b52.
- Nothing was built or run. No real login was read. Each Keychain read was metadata only.

## What is true about a Claude Code login

1. A login holds an access token and a refresh token. The access token lasts about 8 hours. A refresh uses the refresh token once: the server returns a new one and revokes the old one. So two holders of one login sign each other out (FleetLayer's page).
2. A login has an end. Claude Code stores it in the login, as `refreshTokenExpiresAt`. At a refresh, Claude Code keeps the earlier of the stored end and the new one. So a refresh never moves the end later (the code of Claude Code 2.1.332).
3. FleetLayer's page says that the end is about 30 days after the sign-in. hv's own logins put that in doubt: see finding 7.
4. Claude Code warns before the end: "Your login expires in N days", with the hint "run /login to renew". A session shows it for the login that it reads. In shared mode that is the seated login. No session reads a parked login, so nothing warns for one.
5. A setup token (`claude setup-token`) lasts a year and never refreshes. It can run Claude. It cannot read usage or the profile. A session on one loses claude.ai connectors, and very likely artifacts, Remote Control and cloud sessions (FleetLayer's page). hv's seats use Remote Control, so a setup token does not fit them. That is vc's view.

## What is true about the usage figures

1. The figures have two sources. The usage endpoint gives every window and each model's week. Claude Code also gives a status line command the five-hour and seven-day figures, as `rate_limits`. A status line reading names no account.
2. On rhadamanth, three programs ask the endpoint for the seated account: Ccusage, Intent's intentd and Claude Usage. Each has its own cache, and its own wait after a failure.
3. intentd asks once in five minutes. Its kept reading was stamped 11:56:27Z today.
4. Intent's estate shows those figures and does not name the account. After `ccusage use`, it shows the new account's figures with no sign of the change.
5. Intent can also keep each session's status line figures, with `intent estate statusline`. On rhadamanth nothing feeds that step: hv's status line command runs `ccstatusline` alone.
6. Ccusage's rule for the next account, `which`, ranks on the week alone. It shows the five-hour window and does not rank on it.

## The seven ideas

| #   | Idea                               | Today in Ccusage                | Intent has                        | The seats' view              | Size        |
| --- | ---------------------------------- | ------------------------------- | --------------------------------- | ---------------------------- | ----------- |
| 1   | Warn before a login ends           | No surface shows a login's end  | Nothing                           | Take (cc, ic, dc)            | XS, then S  |
| 2   | Write each Keychain item in place  | Every write is in place already | Nothing                           | Drop (cc); an XS test (dc)   | none, or XS |
| 3   | An account list for a menu bar app | No such list                    | Intent.app                        | Defer (ic)                   | S, if taken |
| 4   | Say who can read the logins        | The README gives the modes only | Nothing                           | Take (cc, ic)                | XS          |
| 5   | Say where a setup token fits       | The README does not say         | Nothing                           | Take (cc, ic)                | XS          |
| 6   | Usage readings from the sessions   | None                            | `intent estate statusline`, built | Drop in Ccusage (cc, ic, dc) | none        |
| 7   | Serve a rotator's coordinator      | Nothing switches by itself      | intentd                           | Drop (cc, ic, dc)            | L, if taken |

### Idea 1. Warn before a login ends

- The end is in the login that Ccusage already reads at each call. So the days left cost no request, no new file and no count of 30 days.
- It matters most for a parked login, which no Claude Code session warns for. On rhadamanth, three of the four profiles are parked at any time.
- The days left would show in `ccusage list`, `usage`, the TUI, `which` and the Herdr panel. `which --json` would gain one field and stay at version 1 (ic).
- First, Ccusage's own renewal must keep the end as Claude Code does: see finding 2. That part is XS, and it is cc's.
- Every part can be proven with fixtures. No test can prove the 30 days (dc).

### Idea 2. Write each Keychain item in place

- Each write of a login is in place today. A Keychain write uses `add-generic-password -U`, and a file write renames a new file over the old one. The seat step of a switch writes the same way (cc).
- dc offers one XS check for a test that exists: compare each item's creation time before and after a move.

### Idea 3. An account list for a menu bar app

- This is machinery. CodexBar reads an account list from a program that it runs. By ic's read, hv runs Claude Usage and Intent.app, and not CodexBar.
- A list does not fix Claude Usage's stale names. So PR #18 stays needed while hv runs Claude Usage (ic).
- One part of it has use with idea 1: a typed login state in `which --json`, for every reader of that contract (ic).

### Ideas 4 and 5. Two README texts

- Each process of hv's user can read the login of every profile with no prompt, on macOS as on Linux. The README gives the modes and does not say what they mean (cc).
- The README says nothing of a session on a setup token. It also does not say that a profile's login must never be copied to a second machine.

### Idea 6. Usage readings from the sessions

- Intent has built this step. An intake in Ccusage would copy it, against hv's decision 29 (cc, ic, dc).
- In shared mode a reading cannot name its account across a switch, and a reading has no model's week (cc).

### Idea 7. Serve a rotator's coordinator

- This is machinery. A coordinator is a process that stays up, which Ccusage does not have and intentd is.
- A rotator switches accounts by itself. In shared mode no session moves alone: a switch moves them all. hv's decision 7 says that hv alone runs `ccusage use`.

### The two things that the note does not take

Every seat agrees with both: no check by `claude -p`, and no hub with a daemon.

## Findings outside the seven ideas

1. **Three programs read one endpoint for one account.** A 429 from it stops Ccusage's figures for that account for at least 30 minutes, and Intent's issue 0658 records one. ic gives three options. A: on a host where Ccusage runs, intentd takes its figures from Ccusage, which names the account, and stops its own read. Intent's seats do that. B: hv stops Claude Usage, and PR #18 then no longer matters to hv. C: leave it, and the risk stays.
2. **Ccusage's renewal can move or remove a login's stored end** (`src/auth.rs:346-360`). It writes the renewal's time plus the new lifetime, and it removes the end when the refresh token changes with no lifetime. Claude Code's warning can then come late or not at all. Ccusage's renewal is what usually renews a parked login. No test checks the end. The fix is XS, and it is cc's.
3. **Claude Code 2.1.332 can split a long login over two Keychain items.** Ccusage reads one item. It refuses before any write, so nothing is lost, but usage and switches stop for that store. All four profiles fetched usage at 12:00Z today, so no split stops a store now. A clear refusal is XS. Reading a split store is S to M (cc).
4. **A session on a setup token or an API key is counted as one that follows a switch.** That is false. `doctor`, `which`, `predict` and the dashboard are affected. The fix is XS (cc).
5. **`which` keeps an account as its choice while that account's five-hour window is full.** A five-hour term in the rule is S. It changes `which`, the dashboard's marker and `predict` together (cc).
6. **Three README lines are wrong or thin.** `README.md:224` says that only ccusage asks the endpoint. `README.md:164` names five of the eight fields of `usage --json`. `ccusage list` says "token expired" for the access token, which Ccusage renews by itself (ic).
7. **The 30 days are in doubt.** The Keychain items of engineering00 and engineering02 were made on 2026-10-27, and cc found no later sign-in of either in the record. Both fetched usage today. If hv did not sign them in again, those logins are 33 days old and still renew.

## What only hv can answer

1. Did you sign engineering00 or engineering02 in again after 2026-10-27? The answer tests the 30 days.
2. What end does each stored login hold? Only hv reads a real Keychain item. This line prints one date for each of the five stores, and nothing else:

   ```sh
   for s in ca646b28 92dd75e3 c5365930 d5f0006d e4383f82; do d=$(security find-generic-password -s "Claude Code-credentials-$s" -w 2>/dev/null | jq -r '.claudeAiOauth.refreshTokenExpiresAt | if . then (. / 1000 | floor | todate) else "no end stored" end' 2>/dev/null); echo "$s ${d:-no login}"; done
   ```

   The stores are, in order: the shared store, engineering00, engineering01, engineering02 and hello.
3. Which findings go on to design. vc's view of the candidates:
   - For Ccusage, in one release: the renewal fix (XS), the days left with a typed login state (S), the count of sessions on a setup token (XS), and the README texts (XS).
   - hv's choice: a five-hour term in `which` (S), and how far to go for a split login (XS, or S to M).
   - For Intent's seats, if hv wants it: fewer readers of the endpoint, and the account's name in the estate.
   - Not taken: the account list, the session readings and the coordinator.
