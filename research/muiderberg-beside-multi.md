# Muiderberg beside the Multi

Measured 15 December 2026. An earlier measurement found that opening six-card
majors (4-10 HCP) as natural weak twos with Ogust beats the book's [Multi
2♦][open] by +0.0040 (none vulnerable) and +0.0060 (both vulnerable) IMPs per
board on plain double dummy, and proposed switching to weak twos on condition
that [Muiderberg 2♥/2♠][book] (a five-card major and a 4+ minor, 4-10 HCP, in
seats one to three), which only the Multi leaves room for, did not repay that
cost. This note measures Muiderberg's worth beside the Multi and tests Multi
plus Muiderberg directly against natural weak twos alone. Nothing here edits
the book.

**Verdict: Muiderberg pays for the Multi. The weak-two proposal of
[multi-vs-weak-twos.md](multi-vs-weak-twos.md) is withdrawn. No change
proposed.**

**Provisional:** BBA was not told what the opening shows; see Disclosure
below. A disclosed rerun is queued.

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

Muiderberg against passing, holding the Multi fixed (positive favours
Muiderberg):

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | --- |
| None | +0.0271 ±0.0015 | +0.0104 ±0.0018 | 51,739 (3.16%) |
| Both | +0.0257 ±0.0020 | -0.0059 ±0.0023 | 52,415 (3.20%) |

Multi plus Muiderberg against natural weak twos with Ogust and 2♦ unused
(positive favours the book):

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | --- |
| None | +0.0201 ±0.0020 | -0.0050 ±0.0023 | 86,488 (5.28%) |
| Both | +0.0196 ±0.0025 | -0.0225 ±0.0029 | 87,600 (5.35%) |

Muiderberg plain IMPs per differing board by seat:

| Seat | None | Both |
| --- | --- | --- |
| First | +0.94 | +0.88 |
| Second | +0.62 | +0.58 |
| Third | +1.04 | +1.02 |

Muiderberg wins plain double dummy at both vulnerabilities, worth about +0.86
IMPs per differing board at none and +0.80 at both, and wins in every seat
and both majors at both vulnerabilities. On perfect defense it wins at none
and loses at both; that vulnerable loss is confined to first and second seat,
while third seat wins both scores at both vulnerabilities, and against BBA a
perfect-defense loss is recorded rather than treated as a veto. A small
residue of about 230 boards per vulnerability shifts hands that previously
opened 3♣/3♦ or a light third-seat 1♥ into a Muiderberg opening, moving under
100 IMPs either way in total. Multi plus Muiderberg beats natural weak twos
alone on plain double dummy at both vulnerabilities, so by the rule fixed
beforehand the weak-two proposal is withdrawn. Within that head-to-head
comparison, the six-card major hands alone still favour natural weak twos
over the Multi 2♦: +11,459 plain IMPs (+0.0070 per board dealt) and +25,139
perfect-defense IMPs (+0.0153) over 34,779 boards at none, and +9,987 plain
(+0.0061) and +26,983 perfect-defense (+0.0165) over 35,214 boards at both.
The earlier weak-two finding therefore replicates on a fresh set of deals,
but adopting weak twos gives up Muiderberg, which is worth about four times
as much on plain double dummy. One anomaly is flagged: the six-card plain
figure at none vulnerability (+0.0070) lies above the earlier +0.0040 ±0.0012
by more than deal noise should allow and is unexplained (at both: +0.0061
against +0.0060).

## What the measurement cannot see

- **Disclosure.** On our convention card BBA was told nothing about the
  opening: it read 2♥/2♠ as undefined (any hand, 0 to 37 points, 0 to 13
  cards in every suit). In direct seat, none vulnerable, BBA doubled our
  2♥/2♠ about three fifths as often as a natural weak two (8.8% and 8.5%
  against 14.6% and 13.7%) and only on stronger hands (average 17.5 HCP
  against 16.0 and 15.8), so its takeout double is largely gone. Opener's
  hands differ (five-four against a six-card suit), making the comparison
  indicative rather than a measurement, but part of the gain is BBA
  defending blind. The verdict above is therefore provisional, and a rerun
  with the opening disclosed as a five-card major two-suiter is queued.
- **Untuned openings and continuations.** The Muiderberg bars and
  continuations are a first cut, untuned.
- **Contested auctions.** The neural model that handles contested auctions
  after an overcall was never trained on Muiderberg.
- **Double-dummy scoring.** Double dummy is blind to the obstruction and the
  opening-lead problem, which understates Muiderberg.
- **One opponent.** Every board was played against BBA alone.
- **Unused 2♦ opening.** Under natural weak twos, the 2♦ opening was left
  unused and remains unpriced. A weak-two system that put something worth
  more than about 0.020 IMPs per board on 2♦, or kept a Muiderberg-like
  two-suiter on another call, is not ruled out by this measurement.

## Source

Measured in pons `docs/strawberry.md` §6, round 14, and recorded in the
fourth row of `docs/book-lab.md` §5; authored at pons commit `75bfcf1b`; book
read at `53f9317`.

[open]: ../src/Openings.md
[book]: ../src/2M.md
