# MECHANISM: hand-in

## 1. Five submissions
Scores: height / compact / stable / easy / makeable / looks / original.

**A. SOMERSAULT (pick).** The folded slab is a shallow tray lying face-down over a base frame. Lift the "tongue" at the rear: two unequal legs rise, the tray somersaults 112° through its own legs, and the tongue comes through the tray's window to become the phone ledge. The legs meet in a slim A under the ledge (100 mm); the tray falls back onto a heel stop. 150 x 75 x 11 folded, phone at 68°. *Best:* phone weight, prods and ledge loads all close the same stop. *Fatal risk:* closing passes a 0.42 mm tight spot, so pin holes must be right. **9/9/6/8/6/7/7**

**B. CROSSBILL.** Same layers, but the legs cross under the ledge and the tray drops backward from them. Legs 100 and 110 mm, 146 mm long folded. *Best:* handsome crossed frames, easiest to print. *Fatal risk:* the crossing point lies in front of the phone's centre of mass, so the phone drives it **shut** with about 110 Nmm. It needs a latch. **9/9/2/7/7/8/6**

**C. FOLIO (spherical, pop-up book).** Two 75 x 150 leaves stand upright and open ±50° about a vertical spine; notches in their edges carry the phone at 100. A V-fold sheet between them (four hinge lines through one point, 60°/56.2° sectors) swings from 116° to exactly 90° from vertical and becomes a rear shelf. *Best:* purest, most original motion. *Fatal risk:* the leaves reach back only 48 mm; about 135 is needed. **8/7/2/9/3/9/10**

**D. LIFT (Sarrus).** Deck and base joined by two pairs of 50+50 mm folding walls at right angles, so the deck can only rise straight up to 100. Walls go 3° past straight and stop. *Best:* very strong straight down. *Fatal risk:* 12 hinges; play gives about 1.2 mm of sway (estimate), and the phone cradle needs a second motion. **8/6/5/5/4/5/7**

**E. TWIST.** A deck on the base carries slanted 130 mm struts lying flat along the slab; turning it 90° stands them up, lifting it 92 mm. *Best:* magical gesture. *Fatal risk:* weight always untwists it (about 190 Nmm), and the struts collide before any dead centre. **7/7/2/7/3/8/9**

## 2. Pick: SOMERSAULT
**Parts (4 + pins):** base, front leg, mast (with tongue/ledge), tray.
Side view, mm. Table Z=0; Y=0 is the mast's base hinge; phone faces -Y.

| Axis | Joins | Folded (Y, Z) | Open (Y, Z) |
|---|---|---|---|
| O | base-mast | 0, 2.8 | 0, 2.8 |
| A | base-leg | -34, 4.4 | -34, 4.4 |
| B | mast-tray | 78.19, 7.8 | -22.91, 77.72 |
| C | leg-tray | 59.40, 3.6 | -19.77, 96.71 |
| V (ledge root on tray face, not a hinge) | | 57.19, 0.3 | -22, 100 |

Lengths: OA 34.04, OB 78.35, AC 93.40, BC 19.25.
Open angles from +Y: mast 107.0°, leg 81.2°, tray 68°, ledge 143° (75° between ledge and tray, so the phone sits in a V).
Ledge: V to tip 13.5 mm, tip at (-32.8, 108.1).

**Tray axes:** s up the tray from V, n behind its face. B = (-21, 7.5), C = (-2.2, 3.3).
- Face n=0; back panel n 8.2-10.7; s from -24 to 94.
- Side rims |x| 35.1-37.5, full depth. The 8 mm cavity swallows camera bumps.
- Window |x|<23 from s=-24 to 13, except a central strap |x|<7.6 running down to B.
- **Two cross walls |x|<25.9, full depth, at s 66-69 and 84-87.** Without them, phones narrower than 70 mm fall between the rims.
- **Heel:** the panel strip |x| 26-37.5 continues down to s=-21.8, inner face sloping from (-12.1, 8.2) to (-21.8, 10.5). This is the stop.

**Lanes (half-widths |x|, about 0.4 gaps):** tray rim 35.1-37.5; base rail 30.7-34.7; leg 26.3-30.3; tray lug for C 23.3-25.9; mast and tongue 7.9-22.9 (two prongs, cable gap 15.8 between them); strap 0-7.6.

**Base:** Y -37.3 to 112.7. Rails Z 0-8.1. Rear bar Y 108.7-112.7, Z 0-4.5. Cross strap Y ±7, Z 0-1.6, carrying lugs for O. No tall front bar: it would hit the cross walls.
**Leg:** U-frame, crossbar on axis A. Rails 5 deep as checked. Thicken to 7 on the face that is up when folded (to Z 8, not re-checked); never on the lower face, which meets the heel.
**Mast:** 5 deep. The two halves join by crossbars below Z 8.1, at least 5 mm from B. Folded tongue outline (Y, Z): (75.2,4.6) (75.2,10.2) (78.2,10.5) (110,10.4) (111.7,8.4) (108.9,5.5) (99.6,0.3) (86.1,0.3).
**Pins:** 1.75 filament at O, A, B; printed 3.5 mm at C (eye radius 3.3).

**Motion** (`lastmile.py`, side-view polygons by lane, every 3-6°):

| Tray | 180 | 156 | 150 | 134 | 122 | 104 | 86 | 68 |
|---|---|---|---|---|---|---|---|---|
| Mast | 3.8 | 19.2 | 38.4 | 72.6 | 87.8 | 100.3 | 105.7 | 107.0 |

- **No overlaps, nothing below the table.** The wrong way out of the fold is blocked by the table.
- **Tight spot:** from 159° to 180° the mast is already down and the tray closes alone, needing up to 0.42 mm from pin clearance. Four joints at 0.2 per side give 0.8. With zero clearance it jams at 158°. Leftover tightness may act as a "stays shut" click.
- **Unfolding:** near the end the mast stops moving and the tray falls the last ~30° by itself.
- **Folding:** pull the tray's top forward and down.

**Lock.** Open, the tray's instant centre is 0.5 mm from B, so legs and base form a rigid triangle and the tray leans on the heel (contact s -17, n 9.3; arm 15.9). Stop force, positive = pressed shut:

| Load | Stop N |
|---|---|
| Empty | 1.1 |
| 330 g portrait / landscape | 21 / 14 |
| + 5 N prod at s=10 / 85 / 113 / 160 | 40 / 87 / 104 / 133 |
| 40 N on ledge, with phone / bare | 20 / **0.3** |

Bare-ledge lean is neutral: with the leg 0.8 mm short it is -1.1 N. Empty, only 2.3 mJ holds it open. **Add a snap bump at the heel worth at least 5 N.**

Largest pin force (5 N at s=160): C 124 N, others under 45 N. Leg bending there is about 34 MPa with 5-deep rails, about 17 with 7-deep.

**Tipping** (static; feet Y -36.5 to 112, X ±33; stand taken as 90 g):

| Case | Result |
|---|---|
| 330 g, 2 N, top corner portrait | stable, **2 mm margin** |
| 330 g, 2 N, landscape ends | stable, 20 mm |
| 330 g portrait, steady push that tips | 4.3 N at 1/3 up, 3.3 middle, 2.7 at 2/3, 2.1 top |
| 330 g landscape, same | 7.0 / 5.8 / 5.0 / 4.0 N |
| 200 g portrait | 2.1 N at 2/3, **1.6 N at top: fails the 2 N tap** |

**The brief's 5 N over the lower two-thirds is not met in portrait.** Landscape meets it, with almost no margin at the far ends. The fix is more rear reach, not more strength.

## 3. Demands
1. Every load (weight, 5 N at any height, 40 N on the ledge with and without phone) must give a stop force above 0, with part lengths ±0.4 mm. A snap may supply the last 5 N, never more.
2. Feet at least 135 mm behind the ledge root; 150+ if a 200 g phone must pass 2 N at the top.
3. Ledge-to-tray angle 75-80°, and back support at least 94 mm above the ledge. Otherwise a top tap kicks the phone's bottom out.
4. Back support 75 mm wide in landscape; something solid within |x|<32 for narrow phones.
5. Feet with friction at least 0.55. A 2 N tap needs 0.38 (330 g) or 0.51 (200 g); bare PLA is about 0.3.
6. Stop arm at least 15 mm from its hinge: 0.2 mm error is then 0.7° of tilt.
7. No fold may need more than half the total pin clearance (0.4 of 0.8 mm).
8. Empty, it must need at least 1 N at the tray top to fold.

## 4. Calculated or guessed
**Calculated:** hinge positions, path, side-view collisions, stop and pin forces, static tipping, friction needs.
**Guessed:** 90 g mass, PLA friction, snap feel, D's sway, all scores. Stresses are hand sums, not FEA.
**Not checked:** 3D collisions, the 7-deep rail, the C eye at radius 3.3, cross walls, tray twist, finger pinch at the window, print orientation, dynamic taps.
**Known weaknesses:** the ledge is only 46 mm wide, so pressing a side button near the end of a landscape phone can roll it. No angle adjustment; a heel shim would give about 3.6° per mm, untested.
**First print:** the four-bar alone, to tune the C hole.
