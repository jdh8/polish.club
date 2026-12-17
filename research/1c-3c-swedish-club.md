# 1♣–3♣ in Swedish Club and a Strawberry Proposal

The closest precedent in this sample for weakening direct 1♣–3♣ to a constructive bid is Ahlesved–Axelsson's [*Zebra 2000*](https://bridgewithdan.com/wp-content/uploads/2019/07/Zebra.pdf) (pp. 9, 26, 37–38). Swedish Club here means a weak balanced or strong 1♣ opening. No published example found here routes a six-club invitation via 1♦.

In *Zebra 2000*, considering only normal 11–13 BAL (4414 possible) or 17+ openings and excluding special favorable ranges, direct 3♣ shows 8–11 with 6+♣ and the weak opener always passes. Hands that are INV+ with clubs and no major start with 2♣. After 1♣–2♣–2♦ (11–13), responder bids 2♠ to show INV+ with 6+♣, and opener's 2NT accepts and asks for a singleton.

## Swedish Club Comparison

| Pair or Author | Direct 3♣ | Club INV and 2♣ | 1♦ Response |
| --- | --- | --- | --- |
| Ahlesved–Axelsson ([*Zebra 2000*](https://bridgewithdan.com/wp-content/uploads/2019/07/Zebra.pdf), pp. 9, 26, 37–38) | 8–11, 6+♣, weak opener always passes (normal 11–13 BAL, 4414 possible, or 17+) | INV+ clubs, no major starts 2♣. 1♣–2♣–2♦–2♠ INV+ 6+♣, 2NT accepts asking singleton | 0–7, or special 8–11 with 4♥ and 4+♦ |
| Lindkvist–Fredin ([convention card](https://www.bridgefederation.se/landslag/obs/cc1l_f.pdf#page=1), p. 1) | 3m INV opposite 11–13, 6+m | 2m 8–12, 5+m | Negative |
| Efraimsson–Morath ([Riga 2026](https://files.bridge-for-peace.com/26riga/Seniors_Teams/SWEDEN_4199_MORATH_7485_EFRAIMSSON.pdf#page=2), p. 2) | 3m 10–11, six cards (card does not say INV) | 2m 8–12 NF, five cards, no major | 0–7 |
| Gustawsson–Morath ([convention card](https://www.bridgefederation.se/niklasdata/morath.pdf#page=2), p. 2, and [*Swan 4.0*](https://bridgewithdan.com/wp-content/uploads/2019/07/Swan40.zip), `Swan4.0.doc`, "Responses" and "After 1♣ - 3m", pp. 18, 25) | 3m NAT INV (card). In *Swan 4.0*, 3m INV and weak opener tends to accept with 3NT unless minimum with bad fit | 2m 8–13 NF, no major (card) | 0–7 passable (*Swan 4.0*) |
| Sundelin–Sylvan ([NEC 2002](https://www.jcbl.or.jp/Portals/0/pdf/nec/2002/swesusyb.PDF#page=1), p. 1) | Artificial FG 6+♦ | 2♠ INV+ 6+♣ or FG both minors, opener's 3♣ signoff | 0–7 passable |
| Erik Sjöstrand ([Swedish Club](https://www.bridgewebs.com/ocala/swedishclub.pdf), pp. 2, 8–9) | 3X weak seven | 1NT transfer showing clubs 8+. Over mini 2♣, pass typically 8–11 and 3♣ INV | Most 0–7 or flat 8–11 without 4M, passable |

## Proposed Change for Strawberry

For unpassed hands, I recommend trying constructive 1♣–3♣ with invitations via 1♦. Lowering direct 3♣ one point from Zebra 2000 offsets Strawberry's higher weak balanced opener, preserving the combined HCP range.

| System | Weak balanced opener | Direct 3♣ | Combined HCP |
| --- | --- | --- | --- |
| Zebra 2000 (normal) | 11–13 | 8–11 | 19–24 |
| Strawberry (proposal) | 12–14 | 7–10 | 19–24 |

Although several Swedish pairs allow opener to pass 1♦, Strawberry keeps 1♦ forcing for an unpassed responder, leaving 1♦ available for invitations without risking a pass.

This is a proposal only, with no book changes to [`../src/1C.md`](../src/1C.md), [`../src/1C/1D.md`](../src/1C/1D.md), or [`../src/1C/2CD.md`](../src/1C/2CD.md). For an unpassed hand with no 4M, change direct 3♣ from 9–11 INV to ~7–10 with 6+♣ CONST NF. The 12–14 BAL opener normally passes, while 15–16 with long clubs or the strong side uses judgement since 7+17 can be 24.

Good 9–11 INV hands start with forcing 1♦ and make a new jump to 3♣ with 6+♣ after 1M, leaving 2♣ NF 7–11 5+♣ for residual hands. After opener's 2♣ rebid, the existing 3♣ INV with 4+♣ still applies. After an 18–20 1NT rebid, the 2♠ transfer is available and the partnership is in game already. Hands that are FG with clubs bid direct 2♦.

The 9–10 band splits by judgement. For example, ♠xx ♥Axx ♦xx ♣KQJxxx takes the INV route because of ready tricks. The costs are losing a cheap 2♣ partscore on constructive hands and facing interference over 1♦ on invitations. Keep the passed-hand exception separate, since P–1♣–1♦ can be passed with a weak balanced hand and 4♦.

## Measured with pons (2026-12-15)

### What was compared

Four treatments for an unpassed responder with six clubs and no four-card
major over Polish `1♣` were tested against BBA (a strong 2/1 bridge robot)
over 1,638,400 deals per vulnerability (none and both). Within 9-11 points
and 6♣, INV meant 11 points or two of the top three club honours; every
other 7-10 hand with 6♣ was CONST.

- **Page baseline:** `1♣ - 3♣` = 9-11 INV, 6♣; `1♣ - 2♠!` = 9-11 INV, 6♦.
- **INV via `1♦!`:** `3♣` = 7-10 CONST NF; ♣ INV bids `1♦!` then jumps to
  `3♣` over `1M`; `2♠!` unchanged.
- **Either-minor `2♠!`:** `3♣` CONST NF; `2♠!` = INV in either 6-card minor.
- **Both-minors `2♠!`:** `3♣` CONST NF; `2♠!` = 9-11 INV, both minors (5-4+);
  both one-minor INV hands start `1♦!` and jump to `3m` over `1M`.

### Result

Each deal was scored plain double dummy (best play of the reached contract
with all four hands open) and perfect defense (the same play, with defenders
doubling when profitable). Figures are IMPs per board vs the page baseline,
plain / PD, with 95% half-widths; positive favours the alternative.

| Treatment | Vul | Changed | Plain | PD |
| --- | --- | ---: | --- | --- |
| INV via `1♦!` | none | 623 | +0.0001 ±0.0002 | +0.0002 ±0.0002 |
| INV via `1♦!` | both | 631 | +0.0002 ±0.0002 | +0.0002 ±0.0003 |
| Either-minor `2♠!` | none | 839 | +0.0001 ±0.0001 | +0.0002 ±0.0002 |
| Either-minor `2♠!` | both | 863 | +0.0002 ±0.0002 | +0.0001 ±0.0002 |
| Both-minors `2♠!` | none | 2,581 | +0.0003 ±0.0003 | +0.0003 ±0.0004 |
| Both-minors `2♠!` | both | 2,639 | +0.0004 ±0.0004 | +0.0002 ±0.0005 |

The effect is tiny in absolute terms: three to four ten-thousandths of an IMP
per board for both-minors `2♠!`, because about one deal in 600 is affected.
Total plain / PD IMPs (none; both): INV via `1♦!` +210 / +389 and +291 /
+380; either-minor `2♠!` +196 / +255 and +288 / +232; both-minors `2♠!` +506
/ +413 and +648 / +312. Only both-minors `2♠!` won plain in both
vulnerabilities, with lower bounds sitting near zero.

### Where the difference comes from

In every version, the robot's opener bid `3NT` too freely opposite the INV:
at 23 combined HCP (22 with three-card support) and no stopper check, so 14
HCP or 13 with three cards opposite 9-11. Compared with the earlier baseline
without that accept rule, signing off beat `3NT` by +517 / +1,497 IMPs on
482 deals (none) and +690 / +1,849 on 495 (both), about +1.1 to +1.4 plain
and +3.1 to +3.7 PD per deal. This overbidding, not the route, is what made
constructive `3♣` look good in the first two alternatives: on deals where
both versions bid `3♣`, opener passing under CONST instead of bidding `3NT`
gained +212 of +210 plain IMPs at none and +282 of +291 at both (84 and 85
deals). Rerouting ♣ INV itself was flat (+42 none, -3 both via `1♦!`; +17
none, -14 both via `2♠!`), and 7-8 point `3♣` jumps were plain-flat (+1, +71)
and lost PD (-129, -164). The note's earlier proposal (INV via `1♦!` with
`2♠!` unchanged) measured as a wash.

Both-minors `2♠!` also took a quarter of its plain gain from that `3NT` pass
(+128 of +506 at none, +163 of +648 at both), but kept +378 (none) and +485
(both) plain IMPs outside it (no confidence interval computed). Those came
from ♦ INV via `1♦!` (+91, +237), 5-4 minors moved out of `1♦!` (+253, +187;
PD -140, -307), and 6-4 hands (+37, +23); 5-4 hands moved out of `1NT`/`2NT`
were plain-flat (+5, -8) and lost PD (-148, -216).

### What the measurement cannot see

(1) Every version sat on the light 23-HCP `3NT` accept rule; tightening it to
24 or 25 combined HCP or requiring a stopper changes the baseline, so
both-minors `2♠!` should be retested after that fix. (2) Double dummy counts
a constructive `3♣` overbid in full and values obstruction only through what
BBA chose to bid. (3) Hiding INV behind `1♦!` exposes fourth-hand overcalls
to a neural fallback bidder never trained on a Polish club. (4) BBA's system
card was unchanged; how it read `1♣ - 3♣` and `1♣ - 2♠!` was unchecked. (5)
Under both-minors `2♠!`, `2♦` over `1♣ - 1♦! - 2♣` was 7-11; an 8-11 range
was not priced. (6) All deals were played against one opponent, BBA.

### Proposed change to the page

Proposed to jdh8 to take or decline, for an unpassed hand with no four-card
major: `1♣ - 3♣` = about 7-10, 6+♣, CONST NF; `1♣ - 2♠!` = 9-11 INV with
both minors (5-4 or better); INV with one six-card minor starts `1♦!` and
jumps to `3m` over `1M`. The note's earlier proposal (INV via `1♦!` with
`2♠!` unchanged) measured as a wash and is not proposed.

### Source

Measured in pons `docs/strawberry.md` §6, round 15, and recorded in the fifth
row of `docs/book-lab.md` §5; authored at pons commits `959c69a8` and
`59a261f7`; book read at `230c272`.

## Remeasured after the 3NT fix (2026-12-16)

Both treatments from the 2026-12-15 test were rerun against the book's 9-11
invitational `1♣ - 3♣` after the robot's opener raised its game-acceptance
threshold from 23 to 24 combined HCP. Each vulnerability (none and both) ran
1,638,400 boards against BBA on its 2/1 card; plain and PD are as in the
section above (IMPs/board ±95%; NI = non-inferior, W = win, L = loss).

### Result

| Treatment | Vul | Deals affected | Plain | PD |
| --- | --- | --- | --- | --- |
| INV via `1♦!` | none | 583 | -0.0001 ±0.0002 (NI) | -0.0001 ±0.0002 (NI) |
| INV via `1♦!` | both | 622 | -0.0000 ±0.0002 (NI) | -0.0001 ±0.0003 (NI) |
| both-minors `2♠!` | none | 2,746 | +0.0002 ±0.0003 (NI) | +0.0002 ±0.0003 (NI) |
| both-minors `2♠!` | both | 2,852 | +0.0002 ±0.0004 (NI) | +0.0001 ±0.0004 (NI) |

Under the old 23-point threshold, both-minors `2♠!` won plain at both
vulnerabilities (+0.0003 ±0.0003 and +0.0004 ±0.0004; totals +506 and +648
plain IMPs). At 24 HCP it drops to +347 and +299 plain IMPs (+377 and +168 PD)
and is non-inferior at both; INV via `1♦!` is slightly negative (-182 and -71
plain; -172 and -137 PD). Two hand classes drive the change: deals where both
treatments bid `3♣` and the robot's opener passes where the book bids `3NT`
shrank from 69 boards (+128 and +163 plain) to 28 and 29 (+39 and +55), as
intended, while club invitations through `1♦!` moved from flat (-3, -11) to a
loss (-108 and -141 plain on 159 and 165 deals).

### The floor of the constructive 3♣

Under both-minors `2♠!`, constructive `3♣` floors of 5, 6, 7 and 8 points (top
10) were compared in one-point steps. No step wins plain at both
vulnerabilities: 7 to 6 is flat (+0.0000 ±0.0001 and -0.0000 ±0.0001, NI
both); 6 to 5 loses plain at both vulnerable (-0.0001 ±0.0001 NI; -0.0002
±0.0001 L); 7 to 8 wins plain at none vulnerable only (+0.0001 ±0.0001 W;
+0.0001 ±0.0001 NI) while winning PD in both (+0.0002 ±0.0001 W in each).
Against the book's `3♣`, floor 8 likewise wins plain at none vulnerable only
(+0.0003 ±0.0003 W; +0.0003 ±0.0004 NI).

The main finding is a confound. After `1♣ - 3♣`, the robot's opener counts
responder at the floor when deciding whether to bid `3NT` or a forcing
`3♥`/`3♠` on a five-card major (needing 24 combined HCP), so every one-point
floor step shifts opener's threshold by one HCP on every `3♣` hand. Splitting
each step into responder's first call (`3♣` vs `1♦!`) and opener's answer
shows responder's hands are within noise at every floor: 6-point `3♣` gains
about +1 plain IMP per board, 7-point loses about half an IMP per board, and
5-point is flat to negative, over 110 to 150 deals per step (95% noise roughly
±140 IMPs). The clear signal is the robot's opener's forcing `3♥`/`3♠`:
bidding it one HCP lighter at floor 8 gains +118 and +165 plain IMPs on 28
deals per vulnerability (about +4 to +6 plain IMPs per board), and giving it
up costs at floors 6 and 5. At floor 5 (both vulnerable), the worst boards are
the robot's opener jumping `1♣ - 3♣ - 6♣` opposite a 5-count (3 of the worst
6) and passing `3♣` on 18 HCP with a five-card major. The floor comparison
therefore mostly measured opener's forcing major bid, not responder's floor.

Split by opener's hand type (strong = 18+ HCP; balanced = 12-14 HCP with 4333,
4432 or 5332; clubs = the rest), the weak jump to `3♣` shows the same pattern
at every floor: it gains opposite a weak balanced opener (the obstruction
case) and loses opposite strong and club openers, all within noise per class.

### What the measurement cannot see

Double dummy prices the weak jump's obstruction only through BBA's calls;
BBA's card is unchanged and its reading of `1♣ - 3♣` was not checked. The
floor sweep tested only both-minors `2♠!` against one opponent. None and both
vulnerable share one seed (the same deals, not independent replications).
Opener's hand-type classes are a reader classification by HCP and shape, not
the book's. Still unpriced: `1♣ - 1♦ - 2♣ - 2♦` as 7-11 vs 8-11.

### Proposal withdrawn

The 2026-12-15 proposal (the both-minors `2♠!` treatment) no longer meets the
bar of a plain win at both vulnerabilities. The page stays as it is: `1♣ - 3♣`
remains 9-11 invitational. Both-minors `2♠!` keeps a positive point estimate
(+347 and +299 plain IMPs), so it is unproven, not refuted. No floor other
than 7 is supported.

### Source

Measured in pons `docs/strawberry.md` §6, round 17; base tree at pons commit
`cb93446b`.

## Remeasured with opener's forcing major freed (2026-12-16)

The previous floor sweep was confounded because, after a constructive `1♣ - 3♣`
(7-10), the robot's opener bid the game-forcing `3♥`/`3♠` (five-card major;
responder raises with three and bids `3NT` otherwise) only with 24 combined HCP
counting responder at the floor, so each floor step also shifted that
threshold. Yet a `1♣` opener with a five-card major is always in the strong
variant (17+ points counting shape upgrades of up to 2), since the club variant
excludes a five-card major and the weak notrump variant has none. The gate
therefore held back only 15-16 HCP hands upgraded for shape, such as 4=5=4=0 or
2=6=5=0.

### What was compared

A fresh set of 1,638,400 deals was played double dummy at each of none and both
vulnerable (the same deals at both vulnerabilities) by pons playing Strawberry
against BBA on its 2/1 card. Four versions of the both-minors `2♠!` treatment
(constructive `3♣` = 7-10, `2♠!` = 9-11 with both minors, one-minor invitations
through `1♦!`) were tested against the page as written (`1♣ - 3♣` = 9-11
invitational): the previous round's treatment with opener's forcing major gated
as before; the same treatment with opener bidding the forcing `3♥`/`3♠` on any
five-card major; and floor 6 (6-10) and floor 8 (8-10) versions of that ungated
treatment, so the floor is compared with opener's forcing major held fixed.

The reading rule was fixed before the results were read: opener's forcing major
drops its gate unless freeing it loses; the floor moves off 7 only if the mean
plain IMPs per affected deal (deals where responder's first call changes) is
clearly different from zero in favour of the move; and the page changes only on
a plain double-dummy win at both vulnerabilities.

### Result

Freeing opener's forcing `3♥`/`3♠` (any five-card major versus gated) changes
52 deals at none vulnerable and 53 at both, every one of them opener bidding
`3♥`/`3♠` instead of passing `3♣`, with 16 HCP (33 and 34 deals) or 15 HCP (19
and 19). Plain scoring is +45 and +43 IMPs, about +0.8 IMPs per deal, well
inside noise (95% interval roughly -1.3 to +3.0 per deal); perfect-defence (PD)
scoring is -29 and -31 IMPs, also inside noise. The change is a wash, and the
previous round's apparent +118 and +165 IMPs on 28 deals (16-HCP hands) did not
replicate at that size. By the pre-set rule the robot drops the gate as the
simpler rule (opener in the strong variant facing 7-10 has game values); this
concerns only the robot's continuation, on which the page is silent.

Against the page, the ungated treatment at floor 7 scores +0.0002 ±0.0003 plain
IMPs/board (+348 IMPs) at none vulnerable and +0.0002 ±0.0004 (+265 IMPs) at
both: not worse, not a win. The gated version replicated the previous round
(+298 and +210 plain IMPs here against +347 and +299 there). Pooling the two
rounds of the gated version (3,276,800 deals per vulnerability) gives plain
+0.00020 ±0.00021 at none (+645 IMPs) and +0.00016 ±0.00027 at both (+509
IMPs), and PD +0.00021 ±0.00024 and +0.00007 ±0.00031: consistently positive,
just short of a win at none vulnerable, not at both.

### The floor of the constructive 3♣

With opener's forcing major held fixed, the table reports plain IMPs per deal
on deals where responder's first call changes, averaged over the two
vulnerabilities (at floor 6, 6-point hands bid `3♣` instead of `1♦!`; at floor
8, 7-point hands go through `1♦!` instead of `3♣`). One IMP per affected deal
is about 0.0001 IMPs per board overall.

| Floor step | Sample | Deals | Mean plain IMPs/deal (95% interval) |
| --- | --- | --- | --- |
| 7 to 6 | This round | 161 | +0.44 (-0.58 to +1.46) |
| 7 to 6 | Previous | 128 | +1.00 |
| 7 to 6 | Pooled | 289 | +0.69 (-0.07 to +1.45) |
| 7 to 8 | This round | 143 | -1.20 (-2.20 to -0.19) |
| 7 to 8 | Previous | 153 | +0.39 |
| 7 to 8 | Pooled | 296 | -0.38 (-1.10 to +0.35) |

Floor 8 is the one step double dummy rejects in this round; the previous
round's gain at floor 8 came from opener's forcing major being one HCP lighter,
not from responder's hands. Between 6 and 7 double dummy cannot separate the
floors: floor 6 is positive in both rounds but falls short of the bar in both.
Floor 7 therefore stays, as the book's judgement rather than a measured
optimum.

### What the measurement cannot see

Double dummy prices the weak jump's obstruction only through BBA's calls, with
one opponent whose card is unchanged. The two vulnerabilities share the same
deals, so they are not independent replications. The continuation over the
forcing major is a first cut: there is no slam try over `3♥`/`3♠`, and
responder's `3NT` is not checked for stoppers. A decisive test at an effect of
+0.0002 IMPs/board would need about eight times the deals (roughly 13 million
per vulnerability) and was not run.

### Where this leaves the page

No change is proposed; `1♣ - 3♣` stays 9-11 invitational. The both-minors
treatment remains unproven, not refuted, with positive point estimates across
three measurements but never by enough to meet the bar. If it were adopted on
judgement, the evidence points to floor 7 (or 6), not 8, and opener's `3♥`/`3♠`
forcing on any five-card major.

### Source

Measured in pons `docs/strawberry.md` §6, round 18; queue snapshot pons commit
`1430d155`.

## Clubs out of 1♦: the configuration to test (2026-12-18)

Routing the six-card club invitation through `1♦!` was the one component that
measured negative in earlier rounds (round 17: -108 and -141 plain IMPs on 159
and 165 deals, inside noise). A club invitation therefore belongs in `2♠!` or
`3♣`; if `3♣` is constructive, it goes to `2♠!`. The aim is to take club hands
out of `1♦!` so calls promising a club fit can be bid aggressively. Everything
below applies to an unpassed responder with no four-card major.

### The configuration

| Hand | Route | Notes |
| --- | --- | --- |
| 6+♣, 7-10 | `1♣ - 3♣` | CONST NF. |
| 5+♣, 9-11, unbalanced (too shapely for natural `2NT`) | `1♣ - 2♠!` | INV; covers 6+♣ one-suiters and 5+♣ 4+♦ (5-5 included). |
| 6+♦, 9-11 | `1♦!`, then jump to `3♦` over `1M` | Over `2♣`, bid `2♦`, which widens from 7-9 to 7-11. |
| 5+♦, exactly 4♣ (6♦4♣ included), 9-11 | `1♦!`, then jump to `3♣` over `1M` | Over `2♣`, existing `3♣` INV (4+♣); over 18-20 `1NT`, existing `2NT` (6+♦ or 5+♦ 4+♣). |
| 7-9 diamonds, or INV too weak for the three level | `1♦!`, then `2♦` | NF. |
| Exactly 5♣, unbalanced, 7-9 | `1♦!`, then `2♣` over `1M` | The one club hand that cannot leave `1♦!`: too weak for `2♠!` and a 5-2 fit at the three level has no escape. |

With six-card and balanced hands gone, `1♣ - 1♦! - 1M - 2♣` narrows to exactly
5♣, 7-9, usually 4♦, so opener may correct to `2♦` with 2♣ and 4♦. Within 9-10
points and 6♣ the split between `3♣` and `2♠!` is by judgement; earlier tests
used 11 points or two of the top three club honours for INV.

### Over `2♠!`

| Call | Meaning |
| --- | --- |
| `2NT` | MIN, fewer than 3♣, NF. Responder bids `3♣` with 6+♣; with 5♣ and 4+♦ passes or bids `3♦`. |
| `3♣` | MIN, 3+♣, S/O. |
| `3♦!` | Game-interest ask (suggestion, not yet settled). Free because a natural `3♦` preference would force the one-suiter to `4♣`; only `3♥`, `3♠`, and `3NT` remain as replies, one step less room than a `2NT` ask. |
| `3NT` | S/O. |

A weak BAL opener with exactly 2♣ must hold 3-4♦ and 4-4 or 4-3 in the majors,
so `2NT` never holds a short major and responder's `3♦` always finds a 7- or
8-card fit. With 3+♣ opposite 5+♣ the `3♣` signoff is on 8+ cards. A club
opener (5+♣ or 4414) has 9+ combined clubs opposite `2♠!` and 10+ opposite `3♣`
(11+ when opener has 5+♣), which licenses bidding to the level of the fit.

### Why two-suiters split at five clubs

Four clubs do not promise a fit: opposite opener's doubleton they make six. If
`2♠!` held every 5-4 minor hand, opener would need 4♣ to sign off in `3♣`,
`2NT` would widen to 2-3♣ and could hold a doubleton major (4=2=4=3) facing
responder's likely singleton, and responder escaping to `3♦` could not know
opener's diamond length (2-4). The diamond-led two-suiter fits `1♦!` well:
every opener rebid has a call, and because `1♣ - 1♦! - 1M - 3♣` shows 5+♦ and
4♣ with orientation known, opener places the contract exactly (pass with clubs
at least two longer than diamonds, otherwise `3♦`). Opposite a weak BAL opener
only 4=4=2=3 lands on a seven-card fit. There is no `2NT` resting place on this
route, so the jump needs a good 10-11 or a singleton; ordinary hands bid `2♦`.
This mirrors the existing structure over `1♣ - 1♦! - 1NT`, where `2NT` is 6+♦
or 5+♦ 4+♣ and `2♠!` is 6+♣.

### What the evidence says about 7-10

The measurements are compatible with 7-10 and give no reason to move it, but
they do not prove it. With opener's forcing major held fixed (round 18), moving
the floor from 7 to 8 lost -1.20 plain IMPs per affected deal (95% interval
-2.20 to -0.19), and pooled with the previous round -0.38 (-1.10 to +0.35).
Moving from 7 to 6 was +0.44 (-0.58 to +1.46), pooled +0.69 (-0.07 to +1.45).
Thus 8 is the one floor a round rejected, 6 leans positive without reaching the
bar, and 7 stands on judgement rather than as a measured optimum. The ceiling
of 10 is set by the INV split above and was not varied.

Constructive versus invitational `3♣` itself is unproven: the both-minors
treatment carrying constructive `3♣` scored +0.0002 ±0.0003 (none) and +0.0002
±0.0004 (both) plain IMPs/board against the page, never a win at both
vulnerabilities. Double dummy prices the jump's obstruction only through BBA's
own calls, so the main benefit of constructive `3♣` is likely under-counted,
and its cost (7-8 point hands playing `3♣` instead of `2♣`) is counted in full.

### What is not measured

This configuration has not been measured as a whole. It differs from the round
18 both-minors treatment in three ways: the club invitation goes through `2♠!`
instead of `1♦!`; `2♠!` holds club-led hands (5+♣) instead of every 5-4 minor
hand; and the diamond-led two-suiter goes through `1♦!`. Earlier component
readings, all inside noise and not additive: club INV through `2♠!` was flat
(+17 and -14 plain IMPs, round 15, under the old 23-HCP accept rule); diamond
INV through `1♦!` scored +91 and +237; 5-4 minor hands moved out of `1♦!`
scored +253 and +187 plain but -140 and -307 with perfect defence, hinting that
three-level contracts on these hands are fragile. The passed-hand table is
unchanged, so `P - 1♣ - 2♠!` (9-11, both minors 5-4+) will differ from the
unpassed `2♠!`. Interference over `1♣ - 1♦!` is not yet written in the book,
which matters more once diamond invitations hide there.

### Status

Chosen on judgement as the next configuration to test. No book change is
proposed until it is measured. The bar is unchanged: a plain double-dummy win
at both vulnerabilities.

Queued 2026-12-18 as pons round 19 (`docs/strawberry.md` §6, pueue label
`strawberry-club-led`): 1,638,400 deals at each of none and both vulnerable
against BBA, this configuration and the round 18 both-minors treatment each
against the page. As the robot plays it: "unbalanced" for a five-club `2♠!` is
a singleton or void, so 2=2=4=5 stays in `1NT`/`2NT`; `3♦!` is not played, so
opener decides game over `2♠!` by the same rule as over the page's `3♣`; over
the `2NT` decline a 5♣-4♦ responder passes and a 5-5 bids `3♦`; and the jump
to `3♣` over `1M` is any 9-11 with 5+♦ and exactly 4♣. One run of this size
is unlikely to clear the bar at the effect sizes seen so far (about +0.0002
IMPs/board); it adds a point estimate and a component split.
