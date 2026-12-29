# Human factors hand-in

Key: **[C]** calculated by script, **[H]** hand calculation, **[G]** judgement. Scripts: `ergonomics-work/sight.py`, `heron.py`, `mech.py`, `wag.py`. Nothing is built.

## Sight lines: what tilt and height are for
Ideal lean = the angle at which the screen faces the eye. Portrait / landscape, 100 mm ledge **[C]**; eye positions are my assumptions **[G]**.

| Use | Eye above surface / distance, mm | Ideal lean from vertical |
|---|---|---|
| Desk, small / mid / tall | 370, 450, 560 / 500 | 21/25, **28/32**, 36/40 deg |
| Eating | 430 / 420 | 30/34 |
| Bed tray | 400 / 380 | 29/34 |
| Train table | 470 / 400 | 35/39 |
| Cooking, standing, mid / tall | 680, 820 / 600 | 39/42, 46/48 |

- **Essential: 30 deg.** Within 10 deg of ideal for all seated uses. On a mid-desk call the face is ~9 deg off the camera axis: fine.
- **Nice: a second stop at 40 deg** for standing, trains and landscape.
- **Essential: ledge 90+. Nice: 100.** At a mid desk, gaze drops 35 deg at table level, 28 at 100. 130 gains only 2.5 more and costs tipping margin.

## 1. Five submissions
Scores: height, compact, stable, easy, makeable, looks, original.

**A. HERON (pick).** Four nested frames, all in one 13 mm slab. Pull the crossbar: a post rises and its trailing leg drops into a pocket. The phone sits between a "beak" and a leaning back. *Best:* both clicks are correct positions. *Fatal risk:* hinge slop magnified at the phone. **9 8 8 9 7 8 7**

**B. PAGE-TURNER.** A book with 150 x 75 covers. Opening it flat raises two pop-up V-walls up to 140 tall: ledge in front, backrest behind. *Best:* 150 x 150 footprint, one motion. *Fatal risk:* seven skew hinges meeting at two points. **8 7 10 9 3 9 9**

**C. BYOBU.** Two 150 x 75 pages stand like a folding screen, spine vertical. The phone sits in notches in their top edges, so load never works the hinge. *Best:* two parts, very stiff. *Fatal risk:* only ~70 mm deep, so taps tip it. **10 9 3 7 9 9 8**

**D. WAGTAIL.** Lift it by the top and the tail drops; a folding base (toe 14, tail 143) straightens under a mast and post. *Best:* opens by gravity. *Fatal risk:* **[C]** rearward load lifts the toe and folds it. The real tipping edge becomes the post pivot, not the tail. **9 8 2 9 6 8 8**

**E. ARMADILLO.** A 300 mm slatted strip, folded double, bends one way only into a ~100 mm arch held by a base strap. *Best:* wonderful feel. *Fatal risk:* slat gaps add up to sag. **8 7 5 4 5 9 8**

## 2. The pick: HERON
Four parts plus five pins. Slab **75 x 150 x 13**. Side view: Y=0 at the post pivot, front negative, table Z=0.

**Widths (|x|), 0.3 gap between neighbours**

| Lane | 31.3-37.5 | 24-31 | 14.6-23.7 | 0-14.3 |
|---|---|---|---|---|
| Part | Base rails | Post rails + beaks | Back rails | Leg to 8.7; post cheeks 9-14.3 |

**Axes (Y, Z)**

| | Folded | 30 deg click | 40 deg click |
|---|---|---|---|
| H, post-base | 0, 6.5 | same | same |
| K, leg-post | 58, 7.5 | -1, 64.5 | 9.1, 63.8 |
| A, back-post | 88.5, 6.5 | 0, 95 | 15.4, 93.7 |
| S, leg foot centre (r 4) | 126, 7.5 | 33.3, 5.8 | 44.6, 5.8 |
| Phone's lowest rear edge, 7 mm / 14 mm thick | - | Z 101 / 107 | Z 99 / 104 |
| Back tip | 12.5 | 38.9, 160 | 65, 151 |

Links: HA 88.5; HK 58 (axis 1 mm toward the F face, i.e. the top when folded, the front when open); KS 68; back 76. Post angle 90 or 80 deg.

**Profiles (folded Y, Z)**
- **Base:** rails Y -14..136, full height. Bars at -14..-7 and 131..136. Centre floor 1.8 thick, |x|<14, Y 12.5..136. Cross-bar Y 30..46, 4.2 high, under the post and back. Centre block: front wall Y 12.5..28.8, 7 high; pocket 28.8..37.8; ridge 37.8..39.1, 8.3 high, sloping to the floor at 40; pocket to 49.1; wall 49.1..50.1, 8.3 high; entry ramp down to the floor at Y 55. Round the ridge tops.
- **Post:** 13 thick, end radius 6.5. Top notch Y 12.1..22.9 above Z 7.2. Bottom notch Y 29.6..46.4 below Z 4.5. Tie across at Y 51..65, Z 0..7.2.
- **Beak:** (92,0) (92.1,1.1) (95,6.8) (109.4,10.6) (110,13). Its inner face is the 45 deg nest.
- **Back:** rails 5.5 thick, Z 7.5..13. Crossbar Y 12.5..22.5, full width to |x|=31. Heel Y 88.5..100.7, Z 9..13, |x| 20-23.7. Hub radius 6.5. Rail notched to |x|<20 over Y 75.5..83.5.
- **Stop lug on the post,** |x| 20-23.7: (76.9,10.3) (76.9,13) (82.8,13) (81.2,7.8).
- **Leg:** 17.4 wide, 6.8 thick at the foot, thickening on the F face to 8.9.

**Load paths, none by friction:** weight and rearward taps rotate the post back, driving the foot into a solid wall. The phone presses the back onto the heel-and-lug stop. Leaning forward, the post meets the front bar at ~4 deg **[H]**.

**Proof [C]:** folded bounds are 150 x 13. No clashes folded, at either click, or over the sampled path in 1-2 deg steps, except that the back reaches the base's tail bar if swung to 170 deg while the post is still down (harmless). Two degrees past the stop the lug and heel clash, so the stop is real. Leg/cheek fit at K was not checked.

**The nest.** The 45 deg beak touches only the phone's front bottom corner. So any thickness self-seats with no slack; side buttons facing down in landscape aren't squeezed; the 48 mm between beaks frees the plug, speaker and home swipe. A gentler 20 deg nest lets a thin phone's foot kick out at 0.7 N at the top; 45 deg holds 2.0 N **[C, mu 0.25]**.

**Tap that starts tipping, N [C; stand taken as 90 g]**

| Phone | Portrait top corner | 2/3 up | Middle | Landscape top corner |
|---|---|---|---|---|
| 330 g, 30 deg | 2.0 | 2.7 | 3.4 | 4.4 |
| 230 g, 30 deg | **1.7** | 2.3 | 2.8 | 3.5 |
| 180 g, 30 deg | **1.5** | 2.0 | 2.5 | 3.2 |
| 230 g, 40 deg | 1.5 | 2.1 | 2.7 | 3.8 |

So 2 N everywhere is met only with a heavy phone, and the **5 N prod over the lower two thirds is not met**. Ordinary taps are about 0.5-1 N **[G]**. A 40 N lean lands at Y -4, behind the front foot at -14.

At a 5 N top prod **[C/H]**: leg 47 N, stop 45 N a side, back rail ~15 MPa.

**Sliding:** a 2 N tap needs friction of 0.34 (330 g) to 0.47 (180 g). Bare PLA may slide. Groove both ends for a rubber band, or fit TPU feet.

### Use sequence
1. Slab down, beaks up, thumb scoop toward you.
2. Hook a **thumb or any finger** under the crossbar, 12-22 mm behind the pivot. Rest the other fingertips on the front bar.
3. Pull up, then toward you. As the back swings, its heel presses on the table and starts the post rising (up to 5 deg).
4. **Click one** = 40 deg, usable. **Click two** = 30 deg. Let go.
5. Lean the phone on the crossbar and slide it down until it stops. No aiming; the cable can already be in.
6. To close: thumb on the post's front, two fingers behind the leg, **squeeze** (foot rises ~7 mm), lower, fold the back in.

Symmetrical, so left-handers do the same.

## 3. Demands, whoever wins
1. Lean 30 +/-3 deg, ledge 90-110 mm. A second angle, if any, 38-42.
2. Every place it can come to rest is either a safe working position or plainly flat.
3. Phone nest self-seats 7-14 mm with under 1 mm slack; front face 40-50 deg; back contact at least 60 mm wide and 60-70 mm above the phone's bottom edge (below portrait cameras).
4. Centre gap at least 28 mm wide and 35 mm deep below the phone. Lip covers no more than 10 mm of screen height, and only outside |x| 24.
5. Opening pull 5 N or less, latch 3-6 N, one digit; finger scoop at least 18 x 10 x 5 mm.
6. Tipping: at least 1.5 N at the top corner with a 180 g phone, 2 N at two-thirds height. **Measure from the true tipping edge: any upward-folding front foot moves it.**
7. Feet friction at least 0.5; total free play at the phone's top 3 mm or less.
8. Edges radius 1 mm or more, 2 where held. Closing gaps either under 0.5 mm or over 8 mm where a fingertip could enter.

## 4. Unsure
- Hinge slop: 0.15 mm in three joints gives ~2.9 mm at the phone's top **[H]**. It should settle one way under weight. Prototype this first.
- Whether a light base lifts during a one-handed pull; the "click" feel; bag latch (I'd use two small bumps, beak to rail). All guesses.
- The leg drops by gravity, so K must turn freely.
- Pins: 4 mm, printed lying down; 1.75 filament as fallback. Untested.
- Large camera plates in landscape may touch the crossbar's end.
- Originality: a propped post is a known element. The arrangement was worked out here, but I did no market search.
