# Opening the Multi 2♦ against passing those hands

Measured 12 December 2026. The question: does opening 2♦ on 4–10 HCP with
exactly six cards in a major, in seats one to three ([Openings.md][open],
[2D.md][book]), score better than passing those hands? Nothing here edits
the book.

[open]: ../src/Openings.md
[book]: ../src/2D.md

**Verdict: the opening wins. No change.**

## The measurement

pons's `strawberry()` with the opening and the whole page under it, against
the same system one commit earlier, which had no weak opening in a major
and passed these hands. Both against BBA on its 2/1 card, scored double
dummy, 409,600 boards in each of two vulnerability cells.

Opening minus passing, IMPs per board with 95% intervals:

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | ---: |
| none | +0.0094 ±0.0027 | −0.0007 ±0.0031 | 9,371 |
| both | +0.0119 ±0.0034 | −0.0055 ±0.0040 | 9,382 |

Plain double dummy is the verdict score: a win in both cells, about half
an IMP on each of the 2.3% of boards where the opening comes up. By seat,
plain IMPs a board, none / both:

| Seat | Boards | Plain |
| --- | ---: | --- |
| first | 6,148 | +0.43 / +0.57 |
| second | 2,602 / 2,610 | +0.18 / +0.16 |
| third | 598 / 600 | +1.30 / +1.56 |

The perfect-defense column doubles every contract that fails. It is flat
not vulnerable and negative vulnerable, in first and second seat; third
seat wins on both scores. BBA's real doubles are already in the plain
score, so the perfect-defense loss is a bound on what a sharper doubler
could take back, not a result.

## What the measurement cannot see

- **Obstruction.** Double dummy charges the overbid in full, and what the
  opening does to BBA's auction is in the score, but the guesses it forces
  on lead and in the play are not. The opening is worth more than this.
- **The comparison is with passing,** not with natural weak twos. Against
  pons's house system, which opens weak twos with Ogust, the Multi's
  minimum replies to 2NT (3♣, 3♦) are its weakest auctions: 1.4 to 2.2 IMPs
  a board behind over about 750 boards a cell. That compares two different
  systems and is a lead, not a verdict.
- **The fourth-seat 9–12 form** is not authored in pons and not measured.

## Source

pons commit `d414374d`, `docs/strawberry.md` §6, round 12, item 2, and the
second row of `docs/book-lab.md` §5. Book read at `53f9317`.

## Proposed change

No change.
