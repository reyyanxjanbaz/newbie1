# Manufacturing lead: hand-in

Side view: Y rear, Z up, table Z=0, mm. [C] = calculated, [G] = judgement. Nothing has been sliced or printed.

## 1. Five submissions
Scores: height/compact/stable/easy/makeable/looks/original.

**1. LONG WAY ROUND (pick).** 75x150x12 slab: U-shaped base, mast between its rails, ring cradle sunk in the mast's face. The mast is pushed *down through* the base and swings 262 deg round the front to upright; the cradle flips 218 deg over the top. Each part reaches its stop from the far side, so weight and taps press it on. *Best:* no strut, latch or ratchet. *Fatal risk:* the unusual opening route must be taught by the shape. 9/9/7/7/8/8/9

**2. BYOBU.** Three 75x150x4 leaves share one *vertical* hinge and stand on edge, Y-shaped in plan (two wings 60 deg apart, one tail). Hooks in the wings hold the phone at 100. Weight can't fold a vertical hinge. *Best:* three flat 2D prints. *Fatal risk:* backrest stops 58 mm above the ledge, below a tall phone's middle; only 140 deep on one rear foot. 9/8/5/8/10/8/9

**3. ONE-PLATE.** Everything nested in a single 7 mm plate, printed in place. Front mast 104; elbow strut pinned 66 up the mast and at Y=100, links 43.2 and 69.2, elbow snaps past centre; flap ledge. *Best:* half the thickness limit, no assembly. *Fatal risk:* six print-in-place axes: one fused joint scraps it. 8/10/7/6/4/7/6

**4. ZIP MAST.** Two hinged ribbons of 10 mm teeth lie flat in the slab, bend round the front corner and mesh into a rigid 100 mm column. *Best:* any height. *Fatal risk:* ~20 small hinges; wobble adds up; slow. 9/6/5/6/2/8/9

**5. LANTERN.** Nine nested rings (12 high, 1.6 wall) in a 75 disc pull up and quarter-turn onto bayonet steps; two flat legs swing out. *Best:* lovely motion, one print. *Fatal risk:* disc plus legs exceeds 14 thick, and the 40 mm top ring rocks. 8/5/4/6/6/8/6

## 2. Pick: LONG WAY ROUND

**Parts:** base, mast, cradle, ledge shoe; hinge pins from 1.75 filament (one 72 mm, two 23.5 mm); four stick-on rubber feet. About 120 g [C], 5-6 h [G].

| Point | Folded (Y,Z) | Open (Y,Z) |
|---|---|---|
| A base hinge | 4.5, 3.2 | 4.5, 3.2 |
| P cradle hinge (AP = 101.0) | 105.5, 2.6 | -9.0, 103.3 |
| Phone's lowest edge | - | -3.4, **105.3** |
| Lip root / tip | 115.5, 8.1 / 120.6, 6.0 | -15.8, 112.4 / -14.4, 117.8 |
| Cradle top, front face | 18.3, 6.4 | 37.9, 176.9 |
| Heel pad centre | - | -11.3, 86.3 |

Mast leans 8 deg forward of vertical. Cradle leans 38 deg from the mast: **phone lean 30 deg**. Backrest reaches 82.7 above the phone's bottom edge.

**Base** (0-150 x 75 x 12): rails |x| 31.5-37.5, full height. Rear bar Y 128.5-150. Stop bar Z 6.5-12, Y 7.1-17.5, front face sloped 8 deg (top edge Y 6.3) to meet the mast flat. Lugs hang from the bar at |x| 0-4, 12-16, 23.4-31.5.
**Mast** (r = distance from A; folded Z): back layer Z 0-6, |x|<=31, r 13.4-76.5. Front layer Z 6-12, |x|<=22.5, r 22.4-76.5. Knuckles |x| 4.4-11.6 and 16.4-23, radius 3, Z 0.2-6. Neck Z 7.3-12 across r 76.4-88.1; behind it is the heel pocket. Cable slot |x|<7.5 from r 71 to the tip, open to the front. Cheeks at P: |x| 27.4-31.
**Cradle**: ring Z 6.4-12, |x|<=31, arms 8 wide, Y 18.3-125.2. Far bar 8 wide. Pivot blocks |x| 23-27, 5.2 wide, drop to P. The end bar beyond P (14.8-20.8) is bevelled 38 deg: this is the **heel**.
**Shoe**: ledge and lip (inner face 14.3 from the cradle face, 5.5 high) on a tongue Z 7-12, r 89-103.8. Slides in from the tip on two dovetails (0.2 gap) and bottoms at r=103.8, so phone weight seats it. Separate because the lip would print in mid-air on the mast. TPU optional, for grip.

**Load paths.** Phone weight: shoe, mast, A, base. Tap: cradle turns top-back; heel swings forward against the neck, 16 mm below P. Mast turns top-back onto the stop bar, 3.3-8.8 above A. Both stops are solid plastic. The stop bar covers the mast's root, so it can't be lifted the wrong way.

**Fold proof** (`manufacturing-work/geo.py`): four cross-sections, mast swept 0-262 deg and cradle 0-218 deg in ~1 deg steps: zero overlap folded, moving or open; 2 deg past either stop overlaps, so the stops are real.

**Stress** at a 5 N prod (112 up the phone) [C]: base stop 180 N; pins 9.4 MPa over 8 shear faces; stop bar 9; mast root 7; neck 6.5; cradle arms 7 MPa. PLA takes about 50 in-plane. A 40 N lean on the ledge gives under 4 MPa, but acts 13 mm ahead of A, so it *swings the mast down* rather than breaking it.

**Tip reserve** (0% = lifts; rigid, static, 120 g stand) [C]:

| Phone | 2 N, worst point, portrait | 2 N, landscape | 5 N portrait: lower 2/3, 1/2, 1/3 |
|---|---|---|---|
| 330 g, 170 long | +31% | +69% | -22, +4, +30% |
| 228 g, 163 long | +14% | +61% | -52, -20, +12% |
| 171 g, 147 long | +9% | +56% | -62, -29, +5% |

**The brief's 5 N over the lower two thirds fails in portrait.** Landscape passes it. Ballast helps only at the *front*: print the mast solid.

**Printing.** Base top-face down, mast back down, cradle outer face down, shoe lip down. Pocket roof is a 12 mm bridge, ledge underside 38 deg. 0.2 layers, 4 walls, 40% infill, mast 100%. Base + mast fit a 180 bed; cradle and shoe go second.
**Assembly:** cradle pins, shoe, base pin. Tool-free except snipping filament.

### Hinges for plates 4-6 mm, axis in the bed plane

| Type | Dimensions I'd use | Thinnest plate | Verdict |
|---|---|---|---|
| **1.75 filament pin** | Teardrop hole 2.2, point up; knuckle dia 6, 4-8 wide; 0.4 between knuckles; edge chamfer 0.5 | 5.2 (wall 1.5) | **Stake my job.** 72 N breaks one PLA shear face; design to 24 N |
| Printed 4 mm pin, flat underneath | Hole 4.5; walls 2 | 8.5 | Strong, too thick |
| Print-in-place cones | 45 deg, 3.6 to 1.2 dia, 1.2 long; gap 0.3 normal (0.42 along axis) | 6 (wall 0.8) | Works on tuned printers; only 0.8 engaged. No |
| Print-in-place rod | 3.0 rod in 3.8 hole | 6 (wall 1.1) | Underside sags and fuses. No |
| Film hinge | 0.4 thick, 2 long | any | 180 deg = 31% strain. Never in PLA |

**Pin retention:** in the outer 16 mm of base (rail plus lug) shift the hole's middle 0.35. The pin bows (0.8% strain) and grips with 3 N (1.6-4.9 N loose-tight) [C].

### Click catches (cantilever: strain = 1.5td/L2, F = E b t^3 d / 4L^3, E 2500, 45 deg ramps, friction 0.3)

| Catch | L x b x t | Bend | Strain | Slide force each |
|---|---|---|---|---|
| Mast shut (2, rails near Y 100) | 18x8x1.6 | 0.7 | 0.52% | 4.6 N |
| Mast held open (2, rail fronts, Z 7-12) | 15x5x2.2 | 0.8 | 1.17% | 14.6 N: 220 Nmm, about 2 N at the mast top |
| Cradle shut (2) | 14x5x1.4 | 0.6 | 0.64% | 3.5 N |

Loose-tight printers: hold-open bend 0.5-1.0, strain 0.73-1.47%, 137-275 Nmm. Catches stop rattles and hold the *empty* mast (5 Nmm forward); they never carry the phone.

## 3. Demands (whoever wins)
1. **At least 160 mm from lip to rear foot** at 100-105 height (mine: 164). Check with a **171 g** phone: light is the worst case.
2. **Rubber or TPU feet, friction 0.5 or more.** A 2 N tap needs 0.45 with a light phone; bare PLA is about 0.3 [G] and will slide.
3. **Backrest at least 82 above the ledge, 60 wide, plus a lip 5 high.** Without a lip (friction ignored), 2 N at a phone's top or landscape end lifts it off.
4. Hinges in plates under 8 mm: filament pins only, teardrop 2.2 holes, wall 1.5, at least 4 shear faces; 8 where a stop's lever is under 8 mm.
5. Gaps: 0.4-0.5 beside moving plates, 0.2 a side sliding, 0.5 x 45 deg chamfer on every fitted bed edge.
6. Load stops are solid faces with a lever of 6 or more; catches stay under 1.2% strain nominal, 1.5% on a tight printer.
7. Bridges 15 or less, overhangs 45 deg or less, nothing starting in mid-air. Bending loads run in the layer plane.
8. Five printed parts or fewer, no glue, one plate under 6 h, a small hinge-and-catch test piece first.

## 4. Unsure
- **Calculated:** coordinates, sweeps, statics, beam stress, strains. Sweeps cover cross-sections (shoe and mast as one), not 3D corners.
- **Guessed:** friction, print time, density (92% average fill), real catch feel, bridge quality.
- The base stop's short lever turns 0.2 mm error into 2 deg of lean. Weight closes the gap, so it shouldn't rattle.
- One 6 mm underside by the cheeks slopes 52 deg from vertical; may look rough.
- A thumb between mast and rail could be nipped (0.5 gap): chamfer both edges 1.5.
- Pulling the phone *forward* folds the mast; it must be lifted off. Test this first.
