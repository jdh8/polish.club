# The Multi 2♦ against natural weak twos with Ogust

Measured 14 December 2026. The question: open 4-10 HCP with exactly six
cards in a major, seats one to three, as Multi 2♦ ([Openings.md][open],
[2D.md][book]) or natural weak 2♥/2♠ with an Ogust 2NT ask, leaving
2♦ unused. Only the opening and what is under it differ. Nothing here
edits the book.

[open]: ../src/Openings.md
[book]: ../src/2D.md

**Verdict: the weak two wins. Proposed: see the last section.**

**Withdrawn 15 December 2026:** Muiderberg, once disclosed to BBA, repays
the Multi's cost two to three times over; see
[muiderberg-beside-multi.md](muiderberg-beside-multi.md).

## The measurement

Weak two minus Multi, 1,638,400 shared-seed boards per cell against BBA
2/1, double dummy (IMPs/board, 95% intervals; plain verdict, perfect
defense doubles every failing contract):

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | --- |
| None | +0.0040 ±0.0012 | +0.0139 ±0.0014 | 34,916 (2.13%) |
| Both | +0.0060 ±0.0015 | +0.0176 ±0.0018 | 35,278 (2.15%) |

Plain IMPs per differing board by seat:

| Seat | None | Both |
| --- | --- | --- |
| First | +0.17 | +0.27 |
| Second | +0.34 | +0.36 |
| Third | -0.24 | -0.04 |

Every differing board parts at 2♥/2♠ against 2♦. Per differing
board, the weak two gains +0.19/+0.28 plain and +0.65/+0.82 perfect
defense (none/both), leading first and second seat in both majors,
vulnerabilities, and scores. Third seat is where the Multi holds its
own on plain (-500 over 2,105 boards at none, -89 over 2,147 at both),
trailing on perfect defense. Perfect defense moves further because
Multi auctions end in more failing contracts.

## What the measurement cannot see

- Freed calls unpriced: Muiderberg 2♥/2♠ under the Multi and 2♦
  under the weak two are unmeasured.
- **Contested auctions.** Splitting by whether opponents bid shows
  uncontested auctions carry about two fifths of the gain (+0.0016
  ±0.0004 at none and +0.0025 ±0.0005 IMPs/board at both in seats
  one and two, from Ogust and the known suit over Multi 2♦). That
  removes the doubt that the seats-one-and-two win rests solely on
  contested-auction bias, not the caveat on its size: auctions contested
  under both openings carry the rest and more, still open to judgement
  trained on natural weak twos.
- Double dummy misses opening-lead and play guesses forced by the Multi;
  for an obstructive or concealing call, a double-dummy loss is no veto.
- Different 2NT asks: 14 points with two trumps over the weak two,
  13 HCP over the Multi.
- One opponent (BBA), one defence each.
- Fourth-seat 9-12 Multi unmeasured.

## Source

pons `docs/strawberry.md` §6, round 13, and the third row of
`docs/book-lab.md` §5; set up at pons commit `83dd820e`, recorded at
`add4ef31` (the contested split at `efca9751`). Book read at `53f9317`.

## Proposed change

Consider natural weak 2♥/2♠ with Ogust in seats one and two, where
the evidence is clear; third seat is a wash on plain. The proposal is
conditional on freed-bid value: the Multi rests on Muiderberg 2♥/2♠,
unpriced here, so 0.004 to 0.006 IMPs a board (a fifth to a quarter of
an IMP per differing board) is what Muiderberg must repay.
