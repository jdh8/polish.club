# Opener's replies to 2♦ - 2NT: the page's table against bisection

Measured 12 December 2026. The question: does the trisecting table in
[2D.md][book] (3♣!/3♦! minimum, 3♥!/3♠! game-forcing in the other major,
responder relaying to invite) score better or worse than a bisecting,
maximum-first table that keeps every contract right-sided? Nothing here
edits the book.

[book]: ../src/2D.md

**Verdict: a wash. No change.**

## The measurement

pons bids both tables under the same Multi 2♦ (4–10, exactly six cards in a
major, seats one to three) against BBA on its 2/1 card, scored double dummy,
1,638,400 boards in each of two vulnerability cells. The page's table is
pons's `strawberry()` as committed; the other arm is the same tree with the
house table (pons's `american()` Multi structure) answering 2NT.

Page's table minus the bisecting table, IMPs per board with 95% intervals:

| Vulnerability | Plain double dummy | Perfect defense | Boards that differ |
| --- | --- | --- | ---: |
| none | 0.0000 ±0.0002 | +0.0003 ±0.0003 | 3,275 |
| both | +0.0000 ±0.0003 | +0.0004 ±0.0004 | 3,591 |

Plain double dummy is the verdict score and both intervals sit inside
±0.002, the margin pons treats as zero: the tables are equivalent. The 2NT
ask comes up on about one board in 300 at a table, and the final contract
differs on one in 500.

The perfect-defense column, which doubles every contract that fails, leans
to the page's table. All of that lean is one auction: over the 3♣/3♦ reply
the bisecting table's responder bids 3NT where the page's responder signs
off in three of the major (about 260 boards a cell, 2 IMPs each under
perfect defense, a fraction of an IMP on plain).

## What the measurement cannot see

- **Right-siding.** Double dummy prices the lead direction only when
  declarer changes, and never the concealment. The page accepts wrong-siding
  3♥♠ in exchange for the narrow maximum; the cost of that trade is not in
  these numbers.
- **The opponent** is BBA, and the bidder is pons: judgement past the table
  (when responder invites, what opener accepts) is pons's, the same in both
  arms.

## Source

pons commit `6f6ee24f`, `docs/strawberry.md` §6, round 12, item 1, and the
first row of `docs/book-lab.md` §5. Book read at `53f9317`.

## Proposed change

No change.
