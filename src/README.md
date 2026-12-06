# ![Strawberry Polish Club](favicon-bdbfa069.svg)

Strawberry Polish Club has a wider 1♦ and narrower 1♥♠ than *Polish Club 2020:
Expert*.  The wider 1♦ relieves the nebulous 1♣ opening of awkward rebids,
while Precision-like narrow major openings let responder judge faster and give
opponents less information to defend against.

Polish Club serves as a gateway to the world of forcing clubs.  Its bidding
structure is similar to 2/1, the lingua franca of modern bridge.

## Hand evaluation

- **HCP:** the well-known Milton Work 4-3-2-1 count
- **Points:** HCP + upgrade
  - Upgrade an unbalanced hand by 1
  - Upgrade by 1 more with 10+ cards in the two longest suits
  - Cancel one upgrade per short suit (0--2 cards) with wasted honors
    - Wasted: any honors other than Ax or Kx
- **Support points:** points once a fit is found
  - Trumps: HCP
  - Side suits: HCP + shortness
    - Void = 3, singleton = 2, doubleton = 1
    - Subtract 1 per short suit with HCP
  - Add 1 with 10+ cards in the two longest suits

### Stopper

I evaluate stopper quality as [GIB] does.

- **Partial stop:** length + HCP = 4
- **Likely stop:** length + HCP = 5
- **Stop:** A or QJx or length + HCP at least 7
- **Two stops:** length + HCP at least 8

[GIB]: https://www.bridgebase.com/doc/gib_descriptions.php

### Double-dummy research

I measured how these counts correlate to levels with double-dummy censuses in
[pons].

- **Game:** [3NT][notrump-game], [4♥♠][major-game], [5♣♦][minor-game]
- **Slam:** [suit][suit-slam], [notrump][notrump-slam]
- **Other evaluators:** [NLTC][nltc-census], [Zar][zar]

[pons]: https://github.com/jdh8/pons
[major-game]: https://github.com/jdh8/pons/blob/main/docs/major-game-threshold.md
[minor-game]: https://github.com/jdh8/pons/blob/main/docs/minor-game-threshold.md
[notrump-game]: https://github.com/jdh8/pons/blob/main/docs/notrump-game-threshold.md
[suit-slam]: https://github.com/jdh8/pons/blob/main/docs/suit-slam.md
[notrump-slam]: https://github.com/jdh8/pons/blob/main/docs/notrump-slam.md
[nltc-census]: https://github.com/jdh8/pons/blob/main/docs/nltc.md
[zar]: https://github.com/jdh8/pons/blob/main/docs/zar.md

## Bidding notation

Separate calls with spaces: <code>1NT - 2♣ (X) XX -</code>.  Parenthesize
opposing non-pass calls.  Write passes as `-`, but write out `P` for initial
(quantified) passes or a single call, such as a table row offering pass.
Implicit `P*` prepends every auction, assuming that nobody plays significant
passes (likely a HUM).  Thus <code>P - 1♥ - 1NT -</code> starts with 2-3 initial
passes and the 1♥ opener gets to bid.

The header of a bidding table shows the auction so far, and body rows add the
next call.  The second header cell states constraints: restrictions on
[suit variables](Defense/SuitVariables.md) as inequalities, such as
<code>x < y</code>, or the meaning of an opposing call, such as
<code>Both majors</code>.  Suit variables are lowercase and carry no implicit
rules.  Start each new round with
`<br>`: <code>1NT - 2♣ -&lt;br>2♦ -</code>.  Do not use `<br>` in body rows.

## Punctuation

Descriptions in bidding tables are dense with information.  To keep them
concise, I use [abbreviations suggested by the WBF][abbr] in tables and full
words in paragraphs.  Familiar convention names such as RKCB stay abbreviated
in paragraphs too.  Strength ranges and suit lengths keep their compact
notation.

[abbr]: http://www.worldbridge.org/wp-content/uploads/2017/04/Guidetocompletion.pdf

- **All conditions:** write `A and B` or `A, B`; for longer lists, write
  `A and B and C` or `A, B, C`.  For example, <code>INV, 9--11, 6+♣</code>.
- **Alternatives:** write every `or` explicitly: `A or B or C`.
- **Grouping:** `and` and `or` bind tighter than `,`, so
  <code>NAT, 11--14 or 18+, 4+♦</code> requires natural diamonds with either
  strength range.  Parenthesize an alternative that contains a comma:
  <code>(11--16, 3=♥) or (17, 4=♠, 3=♥)</code>.
- **Oxford comma:** a comma before `and` or `or` joins clauses, never items:
  <code>(11--16, 3=♥), (17, 4=♠, 3=♥), or (18+, 3=♥)</code>.  Items are short
  enough for `A and B and C`, and a comma-free list leaves no doubt where it
  stops.
- **Long alternatives:** keep separate lines, with an explicit `or` between
  alternatives.  Colons and semicolons have their ordinary punctuation meanings.

Parentheses within shapes such as `33(43)` still identify suits whose lengths
may swap order.  Compact suit notation and the <code>(R)</code> relay tag are unchanged.

The precedence between `and` and `or` is undefined on purpose; parenthesize
when mixing them.  Only `:` binds looser than everything, so a tag may govern an
unparenthesized phrase: `eats: shoots, leaves`.  Thus
[`eats(,) shoots and leaves`][ESL] is unambiguous:

- `eats shoots and leaves` is `(eats shoots) and leaves`
- `eats, shoots and leaves` is `eats, (shoots and leaves)`

[ESL]: https://en.wikipedia.org/wiki/Eats,_Shoots_%26_Leaves

## References

### General methods

- Jan Eric Larsson.  *Good, Better, Best: A comparison of bridge bidding
  systems and conventions by computer simulation*.  ISBN 978-1771402415
- Thomas Andrews.  [Thomas's Bridge Fantasia](https://bridge.thomasoandrews.com/bridge/valuations/)
- Bridge Base.  [GIB Bid Descriptions][GIB]

### Polish Club

- Krzysztof Jassem & Tomek Brus.  *Polish Club 2020: Expert*.  ISBN 978-1771402248
- Krzysztof Jassem & Tomek Brus.  *Polish Club 2020: Standard*.  ISBN 978-1771402231
- Krzysztof Jassem.
  [*Wspólny Język 2020 Standard*](https://web.archive.org/web/20260129184409/https://jassem.pl/wp-content/uploads/2019/12/wj2020-25-59.pdf)
- Piotr Cegielski.
  [*Wspólny Język DUCE*](https://iccs.pl/wp-content/uploads/2020/11/Wspolny-Jezyk-DUCE-wersja-Q1.2021.pdf)
- Krzysztof Jassem.
  [*Polish Club International 2010*](https://web.archive.org/web/20240302061840/https://jassem.pl/wp-content/uploads/2016/08/Polish_Club-2010.html)
- Krzysztof Jassem.
  [*Wspólny Język 2005 (Polish Standard)*](https://web.archive.org/web/20260129184422/https://par.cse.nsysu.edu.tw/~kbc/class/Polish_Club/WJ2005Full_original.pdf)

### Other systems

- Benito Garozzo et al.  [Sistemi Ambra](http://www.infobridge.it/Sistemi_ambra_eng.pdf)
- Eric Kokish & Beverly Kraft.
  [*Weak Notrump System*](https://bridgewithdan.com/wp-content/uploads/2019/07/WEAK-NOTRUMP-SYSTEM-Kokish-Kraft-Jan-2008.pdf) (2008)
