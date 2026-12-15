# Muiderberg beside the Multi

Measured 15 December 2026. An earlier measurement found that opening six-card
majors (4-10 HCP) as natural weak twos with Ogust beats the book's [Multi
`2♦`][open] by +0.0040 (none vulnerable) and +0.0060 (both vulnerable) IMPs
per board on plain double dummy, and proposed switching to weak twos on
condition that [Muiderberg `2♥`/`2♠`][book] (a five-card major and a 4+
minor, 4-10 HCP, in seats one to three), which only the Multi leaves room
for, did not repay that cost. This note measures Muiderberg's worth beside
the Multi and tests Multi plus Muiderberg directly against natural weak twos
alone. Nothing here edits the book.

**Verdict: Muiderberg pays for the Multi, by less than first measured. The
weak-two proposal of [multi-vs-weak-twos.md](multi-vs-weak-twos.md) stays
withdrawn. No change proposed.**

This verdict is from the disclosed rerun, with the opening marked on the
convention card as a five-card major two-suiter (5-10 points, 5+ cards in
the major); it replaces an earlier provisional read in which BBA saw
`2♥`/`2♠` as undefined.

## The measurement

Each comparison ran over 1,638,400 boards per vulnerability (none and both)
against BBA 2/1, scored double dummy: plain double dummy is the verdict
(threshold 0.002 IMPs per board) and perfect defense (every failing contract
doubled) is a guard, where a loss against BBA is recorded rather than treated
as a veto. By the rule fixed beforehand, the weak-two proposal would stand if
natural weak twos beat Multi plus Muiderberg on plain double dummy at both
vulnerabilities, and would be withdrawn if Multi plus Muiderberg beat natural
weak twos on plain double dummy at both vulnerabilities; anything else would
be inconclusive.

Muiderberg against passing, holding the Multi fixed, disclosed (positive
favours Muiderberg):

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | --- |
| None | +0.0147 ±0.0015 | -0.0001 ±0.0018 | 52,107 (3.18%) |
| Both | +0.0114 ±0.0020 | -0.0151 ±0.0023 | 52,800 (3.22%) |

Multi plus Muiderberg against natural weak twos with Ogust and `2♦` unused,
disclosed (positive favours the book):

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | --- |
| None | +0.0096 ±0.0020 | -0.0148 ±0.0023 | 87,196 (5.32%) |
| Both | +0.0049 ±0.0025 | -0.0330 ±0.0029 | 88,388 (5.39%) |

Muiderberg plain double-dummy IMPs per differing board by seat, disclosed:

| Seat | None | Both |
| --- | --- | --- |
| First | +0.49 | +0.35 |
| Second | +0.31 | +0.22 |
| Third | +0.85 | +0.88 |

Disclosed, Muiderberg still wins plain double dummy at both vulnerabilities,
worth about +0.46 IMPs per differing board at none and +0.35 at both, and
wins in every seat and both majors at both vulnerabilities. That is 54% (none)
and 44% (both) of the earlier, superseded undisclosed figures (+0.0271
±0.0015 and +0.0257 ±0.0020 on plain double dummy, or +0.86 and +0.80 IMPs
per differing board, with perfect defense +0.0104 ±0.0018 and -0.0059
±0.0023): about half of the first measurement's gain came from BBA defending
a call it could not read. On perfect defense, disclosed Muiderberg is a wash
at none and loses at both; seats one and two lose or wash (heavily when
vulnerable), while third seat wins both scores at both vulnerabilities, and
against BBA a perfect-defense loss is recorded rather than treated as a veto.
Compared with the earlier run, third seat's plain double-dummy gain is nearly
unchanged, while first seat's roughly halved.

In the head-to-head comparison, Multi plus Muiderberg beats natural weak twos
alone on plain double dummy at both vulnerabilities (+0.0096 ±0.0020 at none
and +0.0049 ±0.0025 at both, with both lower bounds above zero, the
vulnerable one at +0.0024). The margin is about a half (none) to a quarter
(both) of the superseded undisclosed result (+0.0201 ±0.0020 and +0.0196
±0.0025 on plain double dummy; -0.0050 ±0.0023 and -0.0225 ±0.0029 on perfect
defense), and perfect defense favours the weak twos more than before
(+0.0148 ±0.0023 and +0.0330 ±0.0029). By the rule fixed beforehand, the
withdrawal of the weak-two proposal is confirmed.

Within that head-to-head comparison, the six-card major hands alone still
favour natural weak twos over the Multi `2♦`: +8,297 plain double-dummy IMPs
(+0.0051 ±0.0012 per board dealt) and +23,976 perfect-defense IMPs (+0.0146
±0.0014) over 35,096 boards at none, and +10,332 plain double-dummy IMPs
(+0.0063 ±0.0016) and +29,105 perfect-defense IMPs (+0.0178 ±0.0018) over
35,593 boards at both. At none vulnerable, this third estimate lands between
the earlier +0.0040 ±0.0012 and the undisclosed run's +0.0070, so the three
are consistent with one true value near +0.005 and the earlier gap was deal
sampling (at both: +0.0060, +0.0061, +0.0063). The weak two remains the
better opening for the six-card hand, but adopting weak twos gives up
Muiderberg, which disclosed is still worth about three times as much at none
and about twice as much at both on plain double dummy.

## What the measurement cannot see

- **Disclosure.** In the earlier undisclosed run, BBA read `2♥`/`2♠` as
  undefined (any hand, 0 to 37 points, 0 to 13 cards in every suit) and
  doubled in direct seat, none vulnerable, only 8.8% and 8.5% of the time
  (average 17.5 HCP) against 14.6% and 13.7% (16.0 and 15.8 HCP) over a
  natural weak two. Turning on the `Polish two suiters` convention-card row
  restored BBA's takeout double in direct seat to about the weak-two rate and
  strength (12.6% and 13.3%, average 16.1 HCP, against 13.9% and 14.2% at
  16.0 and 15.8 HCP on the same deals) and cut Muiderberg's plain
  double-dummy gain roughly in half. A mismatch remains: the card row says
  5-5 where Strawberry is 5-4 (it promises nothing about a four-card minor
  and caps hearts at three under `2♠`), and BBA reads our continuations
  (`2NT` ask and replies) by Polish Club's two-suiter structure rather than
  ours.
- **Untuned openings and continuations.** The Muiderberg bars and
  continuations are a first cut, untuned.
- **Contested auctions.** The neural model that handles contested auctions
  after an overcall was never trained on Muiderberg.
- **Double-dummy scoring.** Double dummy is blind to the obstruction and the
  opening-lead problem, which understates Muiderberg; on the other side, the
  vulnerable perfect-defense loss says doubled sets are the real risk at the
  table.
- **One opponent.** Every board was played against BBA alone.
- **Unused `2♦` opening.** Under natural weak twos, the `2♦` opening was left
  unused and remains unpriced. A weak-two system that put something worth
  more than about 0.010 (none) or 0.005 (both) IMPs per board on `2♦` (down
  from 0.020 in the undisclosed run), or kept a Muiderberg-like two-suiter on
  another call, is not ruled out by this measurement.

## Source

Measured in pons `docs/strawberry.md` §6, rounds 14 and 14b, and recorded in
the fourth row of `docs/book-lab.md` §5; authored at pons commit `75bfcf1b`;
book read at `53f9317`.

[open]: ../src/Openings.md
[book]: ../src/2M.md
