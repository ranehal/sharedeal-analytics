# ShareDeal Tracker: launch film spec

**Goal.** Explain three prices for one item, then the rule for calling a price the lowest.

**Idea.** Every scene is a coupon. Every cut is that coupon being torn along its perforation.

## Output

1920 × 1080, 30 fps, 20.7 s (621 frames), H.264 with AAC sound, no voiceover. Built as HTML with a paused GSAP timeline and rendered frame by frame with HyperFrames.

## Time

Music at 104.45 BPM: one beat is 0.574 s, or 17.2 frames. Cuts and landings are placed against that beat.

## Look

- Mint `#aef0c8`, yellow `#ffd84a`, coral `#ff9a76`, bottle green `#0d3b26`
- Gabarito 900 only
- Perforation at x = 1240 px, holes every 45 px

## Motion

- Tear: the stub jerks 2.2° in 0.14 s, then rotates 24° and leaves in 0.42 s; the body falls the other way
- Prices pop with `back.out(1.7)`
- Buyers appear one by one: 1, 3, 6
- Titles stand still once they have landed; the end card holds

## Shots

| Time | Frames | What happens |
|---|---|---|
| 0 to 5.2 s | 0 to 155 | Egg storage box: ৳350 alone, ৳320 on offer, ৳270 as a group |
| 5.2 to 8 s | 156 to 239 | Savlon antiseptic: ৳270 to ৳165 |
| 8 to 10.9 s | 240 to 326 | A dozen eggs: ৳185 to ৳145 |
| 10.9 to 13.8 s | 327 to 413 | 489 coupons, 406 never moved, 16 real lows |
| 13.8 to 16.7 s | 414 to 500 | Real dashboard |
| 16.7 to 20.7 s | 501 to 620 | End card: "Tear off the real one." |

## Not allowed

No confetti, no percent badges, no countdown. No dark void with a glow, no purple gradient, no invented numbers or reviews.

## Facts

- Every price, date and total comes from this repo's own recorded data. The dashboard on screen is the live page.
- A price counts as a low only if it has been at least 3% and ৳1 higher before.

## Sound

Music: Mixkit, free licence. Effects: Pixabay licence. The sounds sit on visible actions.
