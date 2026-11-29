---
st_id: ST232a3ef
title: Account management: what Ccusage takes from FleetLayer
status: WIP
created: 2026-11-29
completed:
---

# ST232a3ef: Account management: what Ccusage takes from FleetLayer

## Objective

Decide what Ccusage takes from FleetLayer's handling of Claude Code accounts, and design it for hv's review.

The source is section 5 of Cybri's research note, `docs/research/fleetlayer-deepdive.md` in `matthewsinclair/cybri` (on main since 6e10551, sha256 `b19cea4d9b52827f`). It gives Ccusage seven insights and names two things not to take. Its author read Ccusage's README and release document only, and tested no premise.

This thread has four steps:

1. Review. Settle each premise, check each "Today" line against the as-built code, and name what Intent already does.
2. Findings. vc puts the findings to hv in one report. hv reviews them before anything is done with a recommendation (hv's decision 29).
3. Design. On hv's word, for what hv wants taken: the change, its size, its seat and its acceptance.
4. Build. Only what hv rules in, and only on hv's go.

Ccusage does not replicate what Intent already does (hv's decision 29). No seat writes code before hv's go (hv's decision 28).

## Context

### hv's words

hv typed these in vc's window on 2026-11-29. They are decision 28 on hv's board.

- Read at 11:37Z: "Please finish booting, then corral your CC, IC, and DC claudes here. I have some research on claude code account management that I want you to review. I will have it sent over from cybri-vc once it returns from it's compact."
- Read at 11:38Z: "Ihave turned on fable here for the review and design step, which will happen next (in a new ST). Please do not start any coding work until I give the go ahead, and don't start any design review until you hear from cybri-vc. Ok?"

- Read at 11:50Z: "We need to be careful not to replicate functionality that is already in Intent."
- Read at 11:51Z: "Note: I want review the findings before we do anything with the recs."

- Read at 11:53Z: "I'm mostly (only, really) interested in the Claude Code account usage stuff. Between Intent and Cybri, we already have most if not more of what FleetLayer does."

The words of 11:50Z and 11:51Z are decision 29 on hv's board. The word of 11:53Z is decision 30.

### Where the review gives its depth

hv's word of 11:53Z narrows the review. It gives its depth to how Claude Code accounts and their usage work: a login and its end, tokens, the sources of the usage figures, each account's state, and the choice of account. For the fleet machinery around them (a hub, a daemon, a coordinator service, a menu bar app, messages between sessions), a review says in one line what Intent or Cybri already has, and goes no further.

cybri-vc's handover reached vc the same day, in three parts. hv has ruled on none of the seven insights. No session of Cybri builds them.

### What Intent already does

hv's word of 11:50Z governs the design. Where an insight needs something that Intent already does, the design does not build a second one in Ccusage. It says which project does each part.

vc's first read of the guide of Intent 3.5.6 (`intent llm guide`) finds these:

- `intent estate statusline` takes the JSON that Claude Code gives a status line command. It keeps the `rate_limits` in it as the host's usage fallback. This bears on insight 6.
- `intentd` is a machine-level daemon (`intent daemon`). It serves the estate page. This bears on insight 7, and on "no daemon".
- Intent has a menubar app (`intent app`). This bears on insight 3.
- `intent estate status` lists every Claude session on the host. The estate's slots and the whiteboard carry the work between sessions.

Each review names what Intent has that bears on its insight.

### The source

- On rhadamanth the note is `/Users/matts/Devel/prj/Cybri/docs/research/fleetlayer-deepdive.md`. Lines 123 to 149 give FleetLayer's mechanisms for Claude accounts. Lines 376 to 456 are section 5, "For Ccusage".
- In Cybri's checkout, read only that file. Do not search the checkout. Do not read a file there that git does not track. This is cybri-vc's rule.
- The note read FleetLayer at its release v0.4.5 (commit bc51314).

### The seven insights, and who reviews each

1. Warn before a login's 30 days end (the note's size: S). cc: where a login's end comes from. ic: where the days left show.
2. Write each Keychain item in place during a switch (XS). cc: how each step of a switch writes. dc: the test.
3. An account list for a menu bar app (S). ic.
4. Say who can read the logins (XS). cc: the facts. ic: the README text.
5. Say where a setup token fits (XS). cc: the facts. ic: the README text.
6. A second source of usage, from the sessions (M). cc: what the cache does with a reading. ic: how a session posts one.
7. Serve an account rotator's coordinator (M). ic: the interface. cc: the rule.

The note names two things that Ccusage does not take: a check by `claude -p`, and a hub with a daemon. A seat that disagrees says so.

vc settles the facts from outside Ccusage in the premises package (18683b52): FleetLayer's pages, claude-swap, CodexBar and Claude Code's own documents. A seat names the outside facts that it needs, and does not fetch them.

### What holds throughout

- Ccusage needs no daemon and makes no model request.
- hv alone runs `ccusage use`, `ccusage login` and `ccusage which --use` (hv's decision 7).
- No build runs against the real config, and a Keychain read is metadata only.
- Everything that hv rules in goes into one release.
- The review is one pass for each seat. It reads. It builds nothing and runs nothing.
- Each review ends at its findings. hv reviews the findings before anything is done with a recommendation. A seat's verdict is its view, for hv to read.

## Work Packages

Each work package is a record of its own: `intent wp list ST232a3ef` lists them, and `intent wp show ST232a3ef/<id>` shows one. A realised package's cover is `WP/<id>/info.md` beside this file. This cover carries the thread's own fields only.

## Acceptance

Acceptance criteria and tests are records of their own: `intent ac list ST232a3ef` and `intent at list ST232a3ef` list them, and `intent ac gate ST232a3ef` says whether the contract passes. `acceptance.md` beside this file is a GENERATED VIEW of them, and a row authored there is discarded by the next sync. The verbs write the contract: `intent ac new` and `intent at new` mint a row, `intent ac edit` and `intent at edit` reword or re-cite one, and `intent ac satisfy|unsatisfy|descope|rescope|withdraw|reinstate` and `intent at green|red|na` move its state. This cover never restates them.

---

_Generated by Intent v3 from the thread canon. Do not edit this file -- it is rendered from the model, and `intent doctor` reports any hand-edit as skew._
