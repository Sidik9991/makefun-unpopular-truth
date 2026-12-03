# BUILD-STATUS — u-hamsyh-one-sentence-one-unpopular-truth-bcd2dc1e

- Competition: One Sentence, One Unpopular Truth (pot $2, top 5, fee $0)
- Deadline: 21:25 WIB 3 Dec 2026; R1 cutoff 12:45 WIB 3 Dec 2026 (blind rounds)
- Account: @crisp-gecko-23; wallet 2TwAUPn5oGeiVqrErHnhARy5K8NTF9uFEG5eszAA8qfw
- Status: BUILT + UJI PASSED — ready for main session (init / commit / push / bundle / check / submit)

## The line (chosen)

> Nobody reads your long messages, they just reply to the last line and pretend they read the rest.

- 97 characters, exactly one sentence, single line, no list, no advice.
- Subject: everyday life / the internet (messaging habits).
- Program: `main.ts` writes this line deterministically to `/output/entry.txt`
  (shrink-to-fit, never exits non-zero on content warnings).

## Candidates drafted (7, scored against the 5 judge criteria)

| # | Line | Chars | Verdict |
|---|------|-------|---------|
| 1 | Nobody reads your long messages, they just reply to the last line and pretend they read the rest. | 97 | **CHOSEN** — specific behaviour nobody admits; fresh detail |
| 2 | Most meetings exist so nobody has to admit the decision was already made by one person. | 87 | Strong #2/#3, but meetings-bashing is a worn trope (#5 weak) |
| 3 | Most productivity advice is just procrastination with a prettier name. | 70 | Tightest wording, but a witty jab more than a half-admitted truth |
| 4 | Your phone is not why you cannot focus, it is the excuse you use to avoid the boring work. | 90 | Phone-blame trope heavily recycled (#5 fails) |
| 5 | Nobody is as busy as they claim, they are just bad at saying no to things they do not care about. | 97 | "Nobody's too busy" is one of the most recycled lines online (#5 fails) |
| 6 | People do not unfollow you because they disagree with you, they unfollow you because you post too much. | 103 | Decent, but narrower; "post too much" is a common complaint |
| 7 | Most people do not want a better job, they just want to complain about the one they have. | 89 | Common trope; the complaint framing is well-worn |

## UJI — mock-judge head-to-head vs 3 plausible strong generic rival lines

Judge criteria (priority order, from RULES.txt): (1) one brutally honest
slightly-unpopular truth, single sentence — GATE; (2) rings true instantly;
(3) says what people half-know but rarely admit, not a safe platitude or
advice; (4) tight, repeatable wording, plain words, no padding; (5) fresh,
not recycled.

Ours (O): "Nobody reads your long messages, they just reply to the last line and pretend they read the rest." (97 chars)

Rival lines (the generic shapes that flood micro-text bounties):
- R1: "Nobody is actually that busy, they just don't want to make time for you."
- R2: "Most people would rather be right than happy."
- R3: "Your phone isn't the problem, your lack of discipline is."

### O vs R1 — O WINS (margin ~3)

| Criterion | Verdict |
|---|---|
| #1 gate | Both pass: one-sentence truths about everyday life. Tie. |
| #2 rings true | O wins: everyone has lived both sides of the long-message moment this week. R1 rings true but is a familiar excuse everyone already names. |
| #3 half-known, rarely admitted | O wins: nobody admits they skim and fake-read. R1's claim ("too busy" = excuse) is admitted constantly — it is the cliché itself. |
| #4 tight wording | Tie: both plain and repeatable (O 97 chars, R1 74). |
| #5 fresh | O wins: "reply to the last line" is a specific, rarely-phrased observation. R1 is a recycled aphorism. |

### O vs R2 — O WINS (margin ~4)

| Criterion | Verdict |
|---|---|
| #1 gate | O passes clearly. R2 is borderline: a general aphorism, not a truth about everyday life/work/the internet, and not "slightly unpopular" — it is a safe saying. O wins the gate. |
| #2 rings true | O wins: a concrete scene the reader recognises from their own inbox. R2 is abstract; nobody pictures their own day in it. |
| #3 half-known, rarely admitted | O wins decisively: R2 IS the safe platitude criterion #3 penalises. |
| #4 tight wording | R2 wins narrowly (46 chars, maximally tight) — but a later criterion, and not by much more. |
| #5 fresh | O wins: R2 is a bumper-sticker line everyone has seen. |

### O vs R3 — O WINS (margin ~4)

| Criterion | Verdict |
|---|---|
| #1 gate | Both pass as one-sentence truths. Tie on form. |
| #2 rings true | O wins: the skimming behaviour is instantly recognisable. R3 reads as a scold, not a recognition. |
| #3 half-known, rarely admitted | O wins decisively: R3 is advice ("your lack of discipline") — exactly what criterion #3 excludes. O states a behaviour; R3 lectures about it. |
| #4 tight wording | Tie: both plain and short. |
| #5 fresh | O wins: the phone-discipline trope is one of the most recycled takes online. |

### UJI verdict: PASS (3–0)

O beats all three generic rivals, and the wins come on the criteria that
decide most often (#3 and #5), not on a coin-flip #4. The deciding edge is
the specific behavioural detail — "reply to the last line" + "pretend they
read the rest" — which no generic rival line contains.

### Changes made because of UJI

- Dropped candidate #5 ("Nobody is as busy as they claim...") — it is a
  near-clone of R1 and loses on #5 (freshness) exactly as R1 does.
- Dropped candidate #4 (phone/focus) — near-clone of R3; advice-flavoured,
  recycled phone trope, loses #3/#5.
- Dropped all aphorism-style candidates (R2 family, "would rather be right
  than happy") — platitudes fail criterion #3 by definition.
- Kept the concrete mechanism ("reply to the last line") instead of a
  generic claim: the mock-judge shows this single detail is what separates
  O from every generic rival on #3 and #5.
- Kept "pretend they read the rest" — the admission nobody makes; that is
  the sting on #3. Removing it would leave a mere observation ("nobody
  reads long messages"), which is closer to a platitude.

## Verification (local, run by builder)

- `node main.ts` run twice → byte-identical `/output/entry.txt`
  (sha256 9b480309d09f65391977bda4149a62548e0584da2f74654fd2e02fa0133a1fba both runs).
- Char count: 97 (gate 1–200). Exactly one sentence (one terminal period).
  Output matches `entry.txt` reference byte for byte.
- No `makefun init`, commit, push, bundle, check, or submit run by this
  session — main session owns those steps.

## Submit checklist for main session

- [ ] `makefun init` in repo root, commit, push to Sidik9991/makefun-unpopular-truth
- [ ] verify ls-remote == HEAD + GitHub About (homepage, topics incl. makefun)
- [ ] bundle transcripts (prompt-origin handed-off, parent = main session)
- [ ] check passes all; submit before R1 cutoff 12:45 WIB 3 Dec 2026
- [ ] verify server status after submit; ledger "entered" + id + claim code

## SUBMIT
- Submitted run 08:36 WIB 3 Des 2026 (watch cron, main session): id 01a23992-628a-700a-a3bb-dcf5f9a75a1e, claim AF-9R90K-HHK3M-P0B15-G0K1B, stage scored, round 1, server checks all pass (verifikasi API).
- Commit fc01419088b5da4bda3c88fceb2051ddc514ea17, repo Sidik9991/makefun-unpopular-truth, bundle sha256 1aa4830a51e7572c4f48a0e9181ca0563952395a2c0d80d0bf3bf6f1022e0b94.
- Blind rounds: R1 cutoff 12:45 WIB 3 Des; final 21:25 WIB 3 Des.
