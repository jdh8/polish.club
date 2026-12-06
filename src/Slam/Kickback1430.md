# Kickback RKCB 1430

RKCB is a powerful modern tool for slam bidding, checking trump quality and
controls at the same time.  Its usual home at 4NT, however, can be inconvenient
when the agreed trump suit is a minor.  Following the useful space principle,
Kickback moves RKCB down to 4x+1.  Because this can sometimes conflict with a
natural 4y bid, I use the following rule to locate RKCB:

1. Do not use RKCB for minor suits; use Turbo 4NT (or 4♣♦) instead.
2. With a heart fit, use 4♠ as RKCB only when it cannot be interpreted as
   natural and non-forcing; otherwise use 4NT.

- **Key cards** are the four aces and the trump king.
- A 10th trump counts as the trump queen.

| 4y - | |
|----|-|
| +1 | 1 or 4 key cards
| +2 | 0 or 3 key cards
| +3 | (2 or 5) key cards without the trump queen
| +4 | (2 or 5) key cards with the trump queen

## Anti-spiral scan

Spiral scan[^spiral] is a relay scheme that maps lower steps to more important
features.  Anti-spiral scan reverses that order after a slam-forcing ask,
signing off at 6x to deny the most important feature; in general, the higher
the step, the fewer features it promises.

[^spiral]: Regina Bridge Club.  [Spiral scanning after RKCB](https://reginabridge.com/content/conventions/Spiral%20scanning%20after%20RKCB.txt).  
Neil H. Timm.  [Using Spiral Scan Bids with Jacoby 2NT](https://www.bridgewebs.com/ocala/Spiral%20Scan%20Bids%20after%20Jacoby%202NT.pdf).

## Asking for the trump queen

To ask for the trump queen after 4y+1 and 4y+2, bid the cheapest step other than
5x.  If the asking bid is below 5x, we can stop at 5x with neither the trump
queen nor any useful void.

| 5z -                | 5z < 5x |
|---------------------|---|
| 5x                  | No trump Q
| 6x                  | No trump Q but a useful void
| \[5x+1..6x&minus;1] | Trump Q and *this* king
| 5NT                 | Trump Q but no side kings

If the asking bid is above 5x, it is slam-forcing and the anti-spiral scan
comes into play.  The cheapest step catches any unallocated side king, leaving
room for further investigation.

| 5z -                | 5z > 5x |
|---------------------|---|
| 6x                  | No trump Q
| 6x&minus;1          | Trump Q but no side kings
| \[5z+2..6x&minus;2] | Trump Q and *this* king
| 5NT                 | Trump Q and the king of X&minus;1
| 5z+1                | Trump Q and an unallocated side king

## Asking for side kings

After the queen ask is located (or not needed because the previous response
shows 2 or 5 key cards), the next available step other than 5x asks only for
side kings.

| 5z -                | 5z > 5x |
|---------------------|---|
| 6x                  | No side kings
| \[5z+2..6x&minus;1] | *This* king
| 5NT                 | The king of z
| 5z+1                | An unallocated side king

## 1430 vs 0314

> If the RKC call is 4T+1, there is no need for 1430 since the queen ask will be
> below 5T after both responses. It is preferable to play 0314 since more
> maneuvering room may be needed after the 0 response. For example, if a minor
> is trumps you may want to play in 4NT rather than 5 of the minor when off 2
> aces.
>
> If 4T+1 is not available and the RKC call is 4T+2, then 1430 is superior. It
> is more likely that you will want to make the queen ask below 5T when partner
> has 1 keycard than when he has 0 key cards, and 1430 caters to that. In fact,
> this is the sole reason 1430 was invented.
>
> The theoretically best approach is to play 0314 when the RKC call is 4T+1, but
> to play 1430 when the RKC call is 4T+2. We don't do this because we believe
> that the danger of forgetting in the heat of battle outweighs the small gain.
>
> ---[Kit Woolsey, 2017](https://bridgewinners.com/article/view/kickback-and-1430/#c509117),
> "Kickback and 1430" on Bridge Winners

I choose 1430 because I only use RKCB for major suits.
