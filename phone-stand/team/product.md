# Product and reliability

**Who and where.** Desk, kitchen, tray table: 2-6 openings a day, so 5,000 cycles is 2-5 years.
**Why stands get abandoned.** Taps rock the phone; hinges sag; no room for the cable; side buttons get pressed; feet slide; it opens in the bag. **Why one stays in the bag:** flat, snag-free, shut without a band.

## 1. Five submissions

Scores: height / compact / stable / easy / makeable / looks / original.

**A. TERN** - 9/8/6/7/7/9/9. Three upright fins on one vertical spine, like a book stood on end. Pull out the tail, swing its fin to the back, spread the wings; the phone sits in V-notches 100 mm up. Folded 75 x 150 x 12. *Best:* every hinge is vertical, so phone weight cannot turn one. *Fatal risk:* one rear foot, so screen corners tip first.

**B. WICKET** - 9/9/7/6/8/6/5. A 150 mm base frame; a 138 mm gate rises at its front; a full-height door in the gate swings back 90 degrees as the brace, and a drawbridge flap drops as the ledge. Folded about 11. *Best:* four wide feet. *Risk:* three actions, and a conventional outline.

**C. QUARTO** - 9/7/5/8/5/8/8. A sheet folded in four like a map: four 75 x 148 x 2.8 panels. Unfold to 148 x 148 wings, then crease into a V; once the V opens, the horizontal crease cannot fold. *Best:* no latch. *Risk:* four creases wobble.

**D. KITE** - 8/8/5/9/6/8/8. Two fins joined by a two-piece folding ledge. Phone push spreads the fins and pulls the ledge straight, in tension. *Best:* loading tightens it. *Risk:* only 70 mm of depth, so it tips below about 1 N.

**E. TAMBOUR** - 7/6/3/5/4/9/8. A 75 x 150 mat of slats rolls into a 95 mm drum; end hooks close it and a slat lifts as the ledge. *Best:* tactile. *Risk:* tiny footprint; hinges fill with crumbs.

## 2. Pick: TERN

**Parts** (tail extends 45 mm): left wing L, right wing R, tail fin T, tail drawer D, one 1.75 mm filament pin (142 mm). Estimated 88 g. Rubber on three feet.

**Opening:** (1) pull the tail and keep swinging it round until it stops; (2) spread the wings until they stop. Set it down. D's end block hooks across both wings when stowed, so **nothing opens until the tail is out**: one part is handle, bag latch and rear foot.

**Folded section** (u = distance from spine axis, v = thickness, axis at 0,0):

| Part | v | u |
|---|---|---|
| L | -5.7 to -2.3 (3.4) | 7.5 to 68 |
| R | -2.0 to 2.0 (4.0) | 7.5 to 68 |
| T | 2.3 to 6.3 (4.0) | 7.5 to 68.5 |
| D bar | same layer as T, z 6-34 | 8.5 to 62 |
| D block | -5.7 to 6.3, z 0-14 | 62 to 68.5 |

D's block has a 1.2 mm hook, underside bevelled 45 degrees, over a recess in L's outer face. Total 12.0 thick, 148 high (150 with the tail foot).

**Open, plan view** (spine at x=0, y=0; the only main hinge is vertical, z 1-146). Fin directions, anticlockwise from +X: R -60, L -116, T +87.8 degrees. T turns 147.8 from R; L turns 56. Feet: R (29.5, -51), L (-29.5, -51), tail (0, 110).

**Wing outline (u, z), sharp corners before rounding, R:** (7.5,148) (22.6,148) backrest down to V root (51.4,94.7), lip tip (61.7,113.8), (65.2,112.8) (68,104) (68,92) (61,14) (61,0) (55,0) (51,30) (36,46) (20,46) (12,36) (12,1) (7.5,1). For L the backrest passes (24.8,146) and (48.7,100), root (51.4,94.7), lip tip (61.4,113.8). Round the root R3, all else R1.5.

**Seat.** In side view the backrest leans back 25 degrees and the lip forward 25: a 50 degree V. A 7 mm phone rests at z=100, a 14 mm one at about 105, both without slack. Contact is on the phone's bottom edges at x=+/-28, away from mid-side buttons; the cable hangs between the wings; the camera sits clear.

**Spine stack, open (z):** T 8-24, R 22-38, L 38.3-54, T 60-76, R 74-90, L 90.3-106, T 112-128, L 128.2-146. R's knuckles are flat tabs 4 thick; L's and T's are octagons, 10.6 across flats, bore 2.2. All fins print flat, outer face down.

**Locks.**
- *Wings spreading:* 6 mm lugs on L's knuckles stop against R's tabs at 56 degrees.
- *Everything else:* T slides 2 mm on the pin. On the table the rear foot pushes T up: its slotted knuckles swallow R's tabs, and its top one swallows a 1.8 mm key under L. Flanks 5 degrees or steeper. **Set down, it locks; picked up, T drops and it folds.** A coloured band shows when unlocked.
- *Tail:* 15 mm stays in T. Foot load tilts the heel tooth (1.5 mm) into a notch; allow 1.6 mm above the heel so it droops free when lifted.

**The lock is not optional.** The phone pushes back near the spine but forward on the lips, further out, so the net torque *closes* the wings: about 8 Nmm each at rest, 25 under a 2 N top tap. Rubber feet hold about 35 at rest, almost none near tipping.

**Fold check** (`product-work/tern.py`): 1-degree plan sweep of both motions at all three knuckle levels: zero overlap, minimum gap 0.30. Keys, lugs and drawer hook not modelled.

**Largest tap, N, along the screen normal, before tipping or sliding (feet mu 0.6):**

| Phone | Top centre | Top corner | 2/3-height edge | Landscape top end |
|---|---|---|---|---|
| 185 g | 1.9 | 1.4 | 1.7 | 1.4 |
| 250 g | 2.1 | 1.5 | 1.8 | 1.6 |
| 330 g | 2.5 | 1.8 | 2.2 | 1.9 |

**It misses the brief's 2 N at the corners, and 5 N at the top.** An ideal 72 x 148 flat base, same height and lean, gives 1.6-1.8 / 1.8-2.0 / 2.2-2.4; compactness limits everyone. The seat itself holds 2.0 N at the worst spot.

**Strength (hand calculation):** 30 N on a lip 21 MPa; 20 N forcing the wings apart 11 MPa in the tabs; wing leg buckles at 79 N or more against 20 N each from the 40 N lean.

### Failure list

| Failure | Cause | Prevention |
|---|---|---|
| Wings fold under phone | lock not seated | lock lifts with load; coloured band; lead-in chamfers |
| Tail left in | haste | tail in = fins hooked shut |
| Opens in bag | loose hinge | tail block hooks all layers; 3-5 N detent |
| Forced wrong way | curiosity | broad stops take 20 N at the edge |
| 1 m drop, 0.9 J | corner hit | flush slab, no thin edge |
| 5,000 cycles | wear | only the detent flexes, 0.15%; pin slides 37 m in total |
| Hot car, 60 degC | PLA softens | no stored strain when shut; use PETG |
| Crumbs, spills | packed drawer | groove open at both ends |
| Slides | bare plastic | rubber; bare PLA (about 0.3) slides at 1-1.6 N |
| Finger pinch | closing fins | rounded edges |

**Free second use:** a 4 mm keyhole in T's top edge parks the charging plug.

## 3. Demands and acceptance tests

1. **Reach.** Rear feet at least 148 mm behind the phone's lower back edge, 160 wanted, and 60 mm apart if there are two. *Statics: 2.0 N top centre with 250 g; report corners honestly.*
2. **Grip.** Foot friction 0.6 or more: 2 N on a 185 g phone needs 0.51.
3. **No slack.** Phones of 7, 10 and 14 mm all touch front and back. *CAD: gap 0.2 or less.*
4. **Positive locks.** Every joint held by a face, not friction. *Simulation, friction zero in hinges, 2 N tap: joint movement under 1 degree.*
5. **Wobble.** All hinge play at its worst moves the top of the phone 2 mm or less. *Any brace needs a 35 mm lever.*
6. **Shut.** At most 75 x 150 x 14; any part pulled with 3 N stays shut.
7. **Abuse.** 40 N down on ledge, 20 N the wrong way at any free edge, both under 25 MPa; springs under 1.5% strain; no spring loaded when shut.
8. **Use.** Two motions; cable space 14 x 9 x 35 mm below the port; no contact with side buttons; fold sweep with zero overlap and 0.2 mm gap.

Then physically: six 1 m drops; 5,000 cycles; 4 h shut at 60 degC, warp under 1 mm.

## 4. Unsure

**Calculated:** tap limits, profiles, plan sweep, mass; by hand: stresses, closing torque, lock lift.
**Guessed:** friction, wear, drop survival, opening time (about 3 s), detent force, originality (no search done), and all scores for B-E.
**Biggest doubt:** self-locking with light phones. The rear foot lifts T with 0.36 N against about 0.30 N of friction; 330 g gives 0.73 against 0.50. Empty, it does not self-lock. It may need a thumb press. Prototype that joint first.
