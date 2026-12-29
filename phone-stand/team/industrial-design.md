# Industrial design hand-in

Finding that drove everything: at ledge 100 mm, a 2 N tap at the top of a light phone needs the rear foot about **150 mm or more behind the phone's heel**. The slab is 150 long, so its long edge must end up on the table AND something about 150 tall must stand on it.

## 1. Five submissions

**A. WREN (pick).** Two covers stand on end like an open book; a "tail" stored between them swings out behind. The phone sits in notches cut in the covers' front edges. The tail's end block fills the bite above the notch, so the folded slab is a full rectangle, 75 x 150 x 11.2. Best: load drives the tail *into* its stop. Fatal risk: 270° tail swing is unfamiliar. Height 9, compact 9, stable 8, easy 7, makeable 8, looks 9, original 9.

**B. POP-UP BOOK.** Lay the slab down and open it flat to 150 x 150; a V-fold tower rises from windows in the covers, hinged on oblique creases. One motion, and the table itself is the lock (calculated: spine goes 135° to 90° as the covers open). Fatal: a tower that fits a 68 mm cover at 45° is only 96 tall and leaves 82 behind it; 2 N portrait top corner SF is 0.61-0.77. 6, 7, 4, 10, 5, 9, 9.

**C. FOUR LEAVES, ONE PIN.** Four 75 x 150 leaves radiate from one vertical pin, front and rear pairs half-lapped into two 5.5 layers. No hinge axis feels gravity. Best: purity. Fatal: rear reach is only about 100 from the heel; 2 N portrait SF 0.52-0.69. 9, 9, 4, 8, 7, 8, 8.

**D. RAKED GARDEN.** One 8 mm layer of nested frames, printed in place: outer frame is the base, middle rises 90° as a mast, inner shutters swing back as gate-leg props. Best: thinnest, comes off the bed finished. Fatal: nothing coplanar gives a phone ledge without 4-5 motions; SF 0.82-1.10. 8, 10, 6, 4, 8, 9, 7.

**E. TWIST LANTERN.** Two 75 mm discs joined by six slanted links; twist and pull, and it rises 100 mm. Best: theatre. Fatal: 75 mm footprint tips at a touch, and the load untwists it. 8, 6, 2, 8, 4, 9, 6.

## 2. The pick: WREN

A wren is tiny, upright and cocks its tail. So does this. One quick web search found no phone stand of that name; clear it properly before selling.

**Axes.** Y = 0 at main hinge, front is -Y, table Z = 0. "r" = distance forward of the hinge in a cover's own plane; "s" = distance from the slab's mid-plane.

**Printed parts (4) + 2 pins of 1.75 filament**

| Part | Layer | Colour |
|---|---|---|
| Cover R, Cover L (mirror; knuckles alternate) | s 2.2-5.6 (3.4 thick) | Oat |
| Spine | full 11.2 at ends, 3.6-4 mid-layer rail between | Bark |
| Tail | 4.0 thick, end block 11.2 | Rust |

**Axis 1, covers:** vertical, Y=0, X=0, Z 0-150. Knuckles R5.6, bore 2.1. Spine knuckles Z 20.2-34 and 136.9-150. Covers alternate: R 34.4-59.7, L 60-85.3, R 85.6-110.9, L 111.2-136.5.

**Axis 2, tail:** along X at **Y=-20, Z=8**, through two spine cheeks (s 2.2-5.6) and the tail between them.

**Spine:** cheeks run from Y+5.6 to Y-27.4, Z 0.6-34; a *bridge* closes them above Z 20.2 (Y -11.6 to +5.6); rail at r 6-11.6 climbs to the top knuckle.

**Cover outline (r, z):** outer edge r 69.4; bottom r 31.4-69.4 at z 0; lower rear corner (r<31, z<20) cut away around the cheeks. Seat corner **(42, 100)**. Backrest straight from there to (19.5, 150), which leans the phone 22°. Seat rises to **(58.7, 111.3)**, lip face up to z 115.3. Outer top edge is an arc R114.5 centred on Axis 2, reaching r 69.4 near z 112.

**Tail, open (Y, Z):** from Y-27 to **Y+122**, underside at Z 1, touching the table only from Y 102. Top edge Z 20 under the bridge, dipping to 18 at Y 30-60, sweeping up to the block, Z 57. Folded position of any tail point: r = Z+12, z = Y+28.
**Block:** the piece beyond radius 115.1 from Axis 2 and 0.7 clear of the backrest line.

**Open:** covers 26° each side of centre (52° between). Feet at X ±32-35, Y -60; tail foot 11.2 wide at Y 102-122. Base 182 long. Phone heel at Y -37, so the rear foot is **159 behind it**.

**Motions, any order.** (1) Finger in the crescent, swing the rust corner forward, under and up behind, 270°, until it meets the bridge. (2) Spread the covers to the stop.

**Load paths**
- *Weight or 40 N lean:* seat, straight down the cover to its own foot, in-plane. The vertical hinge gets no moment from gravity.
- *Tap:* tips it back, table pushes the tail up, tail presses the bridge. About 28 N at the bridge, 23 N at Axis 2, 2-3 MPa tail bending at the moment of tipping. No latch.
- *Covers:* pressure on the backrest spreads them into 26° dog stops cut in the knuckle ends (4 mm radius, 3 x 8 mm faces).
- *Weak spot:* a 2 N tap at the very top of a phone levers it against the lips and *closes* the covers by about 16 Nmm each. Friction exceeds this, but we don't rely on friction: fit a click detent of 40 Nmm or more at 0° and 26°.

**Fold proof (script `wren.py`):** folded overlaps zero; 0-270° tail sweep in 1° steps, zero collision with spine, block clears covers; covers 0-26° clear each other and the rail; past 270° the tail bites the bridge, so it stops. Tail-to-bridge gap 0.2.

**Tip margins** (safety factor at worst screen point; stand about 97 g)

| Phone | 2 N portrait | 2 N landscape | 5 N: share of screen stable, port/land |
|---|---|---|---|
| 200 g | 1.02 | 1.03 | 19 / 20% |
| 240 g | 1.06 | 1.08 | 23 / 26% |
| 330 g | 1.29 | 1.33 | 35 / 43% |

2 N passes everywhere, corners included. **5 N over the lower two thirds fails**: on the centreline it holds to 52 of 163 mm (240 g). I believe no slab this size can meet it.

### Look
- **Palette, all matte:** Oat **#E4D8C3** covers; Bark **#4A382C** spine; Rust **#B4532A** tail. Name debossed 0.4 on the spine, 5 mm caps.
- **Folded graphic:** the slab draws its own open side view. The diagonal seam *is* the phone's lean, the crescent *is* the seat and finger pull, the rust corner says "pull me".
- **Line hierarchy:** 1) diagonal seam and crescent, 0.6-0.7 gap; 2) raked arcs; 3) spine joints, 0.3-0.4, quiet.
- **Texture:** print covers outside-face-down with 5 grooves, 0.6 wide x 0.4 deep, 10 mm pitch, all arcs centred on Axis 2 (radii 104, 94, 84, 74, 64). They read as wing barring. Concentric first-layer lines let the filament follow them.
- **Corners:** slab R7 fore-edge, R3 spine. Bed edges 0.8 x 45° chamfer; upper edges R1; phone-contact edges R1; lip tips R1.5.
- **Cable:** the open V leaves the centre clear from seat to table, about 40 wide at the seat.

## 3. Demands
1. Rear foot **≥150 mm behind the phone's heel** at 100 mm ledge height. 2 N SF ≥1.0 at every screen point with a 200 g phone.
2. **Feet with friction ≥0.6.** A 2 N tap needs 0.51 at 200 g; bare PLA is about 0.3 and slides. Silicone dots, TPU or cut rubber band, 1 mm proud in recesses.
3. Tap load closes the main structural stop; any joint it can open has a detent ≥2x that torque.
4. Folded: unbroken rectangle, surfaces flush within 0.3 mm, seams 0.3-0.7 mm, no hole through the outline.
5. Lip faces within X ±31 so a 65 mm phone is caught; seat contacts at least 40 mm apart.
6. Maximum three colours, no visible screws. The part you pull first is the only accent.
7. Seat rises ≥15° toward the lip relative to the phone, so an 8 mm phone in a 14 mm slot sits back without rattling at 1 N.
8. No supported faces; every edge at least R0.8 or a 0.8 chamfer.

## 4. Unsure
**Calculated:** folding, sweeps (2D by layer, not full 3D), footprint, tip margins, contact forces, simple stresses, mass at 85% solid.
**Guessed:** friction values, click feel, opening time (3-4 s, over the 3 s target), whether 270° feels natural, dog-stop strength, hinge wobble. The crescent narrows from about 24 to 3 mm. It is open right through where the tail web doesn't sit behind it, which bends my own demand 4: extend the 4 mm web across it. A 0.9-1.2 N forward pull at screen centre tips it. Tail is laterally soft (about 3-4 mm per N).
