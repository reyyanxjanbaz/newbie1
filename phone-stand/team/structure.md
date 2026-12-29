# Structure hand-in

**Principle: nest, don't stack.** Stiffness goes with depth cubed. A 75 x 3.5 plate (one of three stacked layers) has I = 268 mm4; two nested 6.5 x 11 bars have 1,442.

## 1. Five submissions
330 g phone, 2 N tap at the top. "Tip" is the tap force that lifts the front feet. PLA E = 2400 MPa.

**A. KEYSTONE.** Five flat frames nest in one 11 mm layer, each in its own side-to-side lane. Pull the outer handle up: it becomes the backrest and hauls up a mast while a two-link rear strut straightens. The strut's upper link runs *through* the mast to become the ledge, so phone weight drives the knee further past centre. Ledge 104, slab 149.5 x 75 x 11.
Best: the phone locks its own stand. Fatal risk: empty, it wants to unlock (see section 4).

**B. STRETCH.** An A-frame of nested bars, legs 110 and 145 pin to pin, spreads to a 167 footprint from a 150 slab. Its two-link floor tie (66 + 101) is in *tension*, so load straightens it. Folds flat: 110 - 66 = 145 - 101. A 100 mm cradle hinges at the apex; a separate ledge flips out.
Best: unconditionally stable lock. Fatal risk: only 110 mm of footprint behind; two extra actions.

**C. SWIFT.** Two 3 mm triangular wings (92/118/146) share a ridge and open like a book, so taps load them edge-on as shear walls. A 5 mm cradle plate flips over the ridge. Ledge about 95.
Best: legs effectively rigid (0.005 mm). Fatal risk: triangle altitude is 74.3 of the 75 available, so it cannot grow taller.

**D. VERTEBRA.** A chain of bevelled blocks curls into an arch when a cord is pulled, all in compression.
Best: spectacular. Fatal risk: thrust is only ~2.5 N, so a tap opens the joints unless the cord holds 58 N (24 MPa in 1.75 filament), which creeps away.

**E. BOXER.** Four edge-hinged panels open into a 35 mm square tube, 148 tall, with two swing-out feet and a wall tab as ledge.
Best: closed section, tube bend 0.03 mm. Fatal risk: feet 5 mm thick give 5.6 mm of wobble; they need 11, which doubles the slab.

| | wobble mm | peak MPa, 2 N tap | tip N | height | compact | stable | easy | makeable | looks | original |
|---|---|---|---|---|---|---|---|---|---|---|
| A | 1.20 (3D frame) | 1.9 | 2.0 | 9 | 10 | 8 | 9 | 7 | 8 | 9 |
| B | ~1.1 (hand) | 1.2 | 1.7 | 9 | 8 | 6 | 5 | 7 | 6 | 6 |
| C | ~1.0 (cradle only) | 1.7 (4 mm cradle) | 1.8 | 7 | 7 | 7 | 6 | 8 | 9 | 7 |
| D | joints open | 24 (cord) | n/a | 6 | 4 | 2 | 4 | 3 | 9 | 9 |
| E | 5.6 / 0.5 (feet 5 / 11 mm) | 3.1 / 0.6 | 2.1 | 8 | 4 | 6 | 5 | 6 | 6 | 7 |

## 2. Pick: KEYSTONE
Side view; y from the slab's front edge (Y = y - 75), Z up, mm.

| Point | Folded | Open |
|---|---|---|
| F base-mast | 12, 5.5 | 12, 5.5 |
| M mast-handle-crank | 106, 5.5 | 25.1, 98.6 |
| K crank-strut (knee) | 48.9, 5.5 | 70.6, 64.1 |
| R strut-base | 139, 5.5 | 139, 5.5 |
| Handle bar centre | 3.3, 5.5 | 65, 193 |
| Ledge tip | 131, 5.5 | 5, 114 |

Links: F-M 94.00, M-K 57.09, K-R 90.09, F-R 127.00. Flat-fold condition K-R - M-K = F-R - F-M = 33.00. Mast leans back 8 deg, phone 23 deg. Knee stops 3.5 deg past straight, K 2.1 mm *above* line M-R. Phone's low edge: 104.

**Five printed parts, mirrored about x = 0. Lanes keep 0.4 gaps. All are 11 thick, bar ends radius 5.45.**
- **Handle**, |x| 29.5-37.5: rails from M to a full-width bar at y 0.5-6 (folded).
- **Mast**, 22.6-29.1: crossbar y 20-30, z 6-11.
- **Crank**, 16.2-22.2: ledge prongs M to y 131, floor z 6-11 (5 thick), lip y 128-131. Knee-stop crossbar 7.5-15.5 beyond K, z 6-11.
- **Strut**, 10-15.8: underside notched 5.6-16.5 from K to take that crossbar, 5 mm left. Crossbar y 118-128, z 6-11.
- **Base**: spine |x| < 9.6, z 0-5.5; front block to |x| 22.2, y 6.5-17.5; lug at R; rear bar y 145.5-150 to |x| 37.5, with flares y 131.6-150 at |x| 22.6-37.5.

**Pins:** 4 mm, stubs at M and K (they must not enter the lanes inside); through-pins at F and R.

**Backrest stop.** Split the handle's lane near M. Its outer 4.2 mm stays full depth. Inside that, within 21 mm of M, the mast carries a wedge ear (toward F, above a line rising 7.5 deg from M, r 7-20) and the handle a matching tail wedge beyond M. They meet at 15 deg relative lean.

**Starter cam:** lifting the handle presses that tail on the table and raises the mast ~9 deg, off the dead-flat position where linkages stick.

**How loads lock**
- Phone weight or ledge lean: prong, crank, knee stop. Pushes K up, further past centre.
- Tap: rails, stop ear, mast (bending), strut (compression), spine (tension).
- Release: phone off, lift the ledge 0.9 mm.

**Checked** (`structure-work/collide.py`, 2D shapes per lane):
- Folded (149.5 x 11) and open: no overlaps.
- Full fold sweep: base, mast, crank and strut never collide or go below z = 0; K never drops below pin height.
- The handle must swing out as the mast rises, or its bar hits the table; pulling it does this.
- Solid PLA mass 116 g.

**Stress and movement** (3D frame, 1500 N/mm per pin joint assumed)

| Load | Moves mm | Peak MPa |
|---|---|---|
| 2 N, top centre / corner | 1.20 / 1.21 | 1.9 |
| 2 N, landscape end | 0.13 | 0.6 |
| 5 N, mid-screen | 0.71 | 2.0 |
| 40 N on ledge | 0.29 | 10.6 |
| 40 N on one prong | 0.54 | 21 (prong root) |

PETG gives 1.62 mm, a miss. Use PLA.

**Tip force, N** (stand 1.1 N)

| Phone | 1/3 up | 1/2 | 2/3 | top corner | landscape end, high |
|---|---|---|---|---|---|
| 330 g | 4.1 | 3.2 | 2.6 | 2.0 | 3.8 |
| 200 g | 3.0 | 2.4 | 1.9 | 1.5 | 2.8 |
| 150 g | 2.6 | 2.1 | 1.7 | 1.3 | 2.4 |

**The brief's 5 N over the lower two thirds is not met**, and 2 N at the top is met only by the heavy phone, with no margin. B, C and E beat it by 0.1 N at most. 50 g more adds ~0.2 N. A 40 N lean near the lip can tip it forward: the ledge overhangs the front foot there.

**Phone rocking on its rest.** Tap force before the phone kicks forward into the lip, by rest height: 50 mm 0.4 N, 65 0.9, 80 1.7, 101 3.6 (19 deg floor, friction 0.25). Landscape, by rest half-width: 20 mm 1.1 N, 33 2.5. The crank's own slope gives 14 deg; taper the prong floor 5 deg more.

**Section sizes that work** (movement at phone top, 2 N; limit 1.5)

| Member (width x depth) | Works | Fails |
|---|---|---|
| Mast | 5x11 1.36; 6x11 1.24; 7x11 1.16; 8x9 1.47 | 4x11 1.55; 6x9 1.74; 6x8 2.21; 6x7 2.99 |
| Handle rail | 5x11 1.38; 6x11 1.30; 8x11 1.20 | 7x9 1.62; 7x8 1.98 |
| Crank, strut | 4x11, 6x8, 6x6 all ~1.2 (lean 40: 0.41, 0.47, 0.87) | none tried |
| Spine | 19x5.5, 19x3, 12x5.5 all ~1.2 | none tried |
| Stop arm | 10: 1.48; 13: 1.30; 16: 1.20; 20: 1.11 | none tried |
| All members 9 deep | none | 2.18 |

**Pins, 40 N on one prong:** bending 139 MPa in 1.75 filament (breaks), 28 at 3 mm, 12 at 4 mm.

**Creep.** Constant stress is under 1 MPa. Sag at the phone's top: 0.29 mm fresh, 0.7 after ~1000 h, 1.4 on a 40 C desk (assumed creep moduli 900 and 450 MPa).

## 3. Demands
1. Mast and backrest members at least 11 mm deep in the bending direction, combined width 10 mm or more.
2. Rest contact at least 95 mm above the ledge and 66 mm wide; ledge floor rising 15-20 deg to the front, plus a lip.
3. Rear feet at least 125 mm behind the phone's low edge, 70 mm apart; stand mass 110 g or more.
4. Grippy feet, friction 0.7 or more. A 2 N tap needs 0.36-0.55 in portrait and 0.7-1.0 at a landscape end; bare PLA (~0.3) will slide.
5. Pins 4 mm, printed lying down, never standing; never bare 1.75 filament.
6. Every part printed flat, solid walls, so layers run along the load.
7. Gravity preloads joints the way a tap does. Otherwise 0.25 mm of play at a 16 mm stop arm becomes 2.5 mm at the top.
8. Any over-centre lock must hold with the phone *off*: detent at least 5x the unlocking moment.

## 4. Unsure
- **Empty lock (calculated).** Without a phone, the knee's own weight pulls it back through centre (0.25 mJ downhill); 330 g holds it (1.1 mJ uphill). A click is **mandatory**: a 14 x 10 x 1.6 mm spring tab on the crank's stop crossbar, 0.4 mm lift, 0.5% strain, ~3.6 N. Not yet drawn or collision-checked.
- **Calculated:** linkage, 2D clearances, tipping, frame stresses, pins. B-E are hand estimates.
- **Guessed:** pin-joint stiffness (at 300 N/mm wobble is 1.83, a miss; at 700, 1.38), printed modulus, creep moduli, friction, wear rate.
- Floor taper and foot pads are not in the collision model; pads add to the 11 mm.
- Stress raisers are not modelled. Nothing has been printed.
