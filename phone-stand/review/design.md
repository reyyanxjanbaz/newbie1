# Design and making review

Review of the first, single-angle version. Its ideas were tested, and not all were used.


(calc) = calculated by me, (guess) = judgement.

## 1. What is wrong, worst first

1. **One angle.**
2. **It covers the screen.** The front lips stand 23 mm up in front of the phone; 4-5 mm would do.
3. **It reads as a machine.** Dark spine, bone wings and orange tail turn every knuckle into a zebra stripe.
4. **The folded slab isn't a slab.** A see-through triangle at the top, a 34 x 28 mm void at the bottom with wedges showing. It suits a bag, not a pocket.
5. **The five arcs are decoration.** They explain nothing.
6. **"No supports" is optimistic.** The backrest edge prints 60 degrees off vertical (calc), on a blade 73 mm tall and 4.6 thick.
7. **First to go in a year** (guess): the 0.45 mm click bumps, then the rubber on the ledges, then creep if the wings are left pinched.

## 2. Ideas

1. **Crescent steps.** Replace the slot with three steps on a curve centred on one rest point. *Risk: it cuts away wing that carries the pinch.*
2. **Tail with several stops.** The whole stand tips. *Risk: the wedges only hold the wings in the last 4-5 degrees.*
3. **Rising pin.** The hinge pin pulls up as a taller backrest. *Risk: small change in angle, and it is a knob.*
4. **Use it both ways round,** with a second seat at the back. *Risk: only two angles, and the tail is then in front.*
5. **Lie it on its side** for a low, flat angle. *Risk: loses the height people bought.*
6. **Wings part open.** *Risk: 0 to 50 degrees open only moves the lean from 30 to 20 (calc).*
7. **Sliding cross-bar** between the wings. *Risk: a new part to lose, and it blocks folding.*

## 3. My pick: the Crescent

**No parts added.** Each wing's top becomes a small rising staircase. The phone's back always leans on one point, the top of the spine. Its foot sits on step 1, 2 or 3. 

**Rest point.** The spine's head becomes a solid brow, 14 wide, z 122-150. Its front face slopes from 14 in front of the pin at z 122 to 7 at z 147, then R3 over the top. No overhang on its back.

**Steps** (seat square to the phone; 11.5 from back stop to lip):

| Step | Lean | Distance to rest point | Seat back corner r, z | Seat front corner r, z |
|---|---|---|---|---|
| 1 | 16 | 63 | 27.6, 86.4 | 40.1, 89.6 |
| 2 | 29 | 60 | 40.9, 94.5 | 52.3, 100.1 |
| 3 | 42 | 57 | 51.1, 104.6 | 60.8, 112.3 |

A 9 mm cased phone rests against the lip and leans about 2 degrees more: roughly 18, 31 and 45. Thicker cases ride up on the crest, as today.

**Wing outline above the foot** (r, z), replacing everything from (7.5,150) to (66,111.95):
(7.5,117.3) (9.8,117.3) (27.6,86.4) (40.1,89.6) (39.0,93.0) (38.6,96.9) (40.9,94.5) (52.3,100.1) (50.3,103.2) (48.3,106.5) (51.1,104.6) (60.8,112.3) (57.4,115.7) (60.8,115.4) (66,109.2).
Lips and crests R1.7, inside corners R1.2, front shoulder R6. Lips are 3.7 thick, leaning with the phone.

**Hinge changes.** Delete the right wing's top knuckle (z 121-138). Shorten the left wing's top knuckle to z 101.3-111.5. Move the upper pair of jaws to z 112-117.3. End the ribs at 117.3, their front edge tapering from r 12 at z 44 to r 15 at z 117. Raise the tail tip's inner arc from radius 115 to 117 so it clears the lips.

**Making.** Same directions. The steps need no support beyond 3 mm crests. The wing's rear edge is 60 degrees off vertical, no worse than today. Use 0.16 mm layers there.

**Strength** (calc, coarse solid model, 15 N at r 62, old against new):

| Pinch height | Peak pull, MPa | Movement, mm |
|---|---|---|
| z 60 | 7.2 to 8.0 | 0.59 to 0.69 |
| z 100 | 6.3 to 6.9 (before the rib taper) | 0.95 to 1.16 |

So the pinch margin falls from 2.05 to about 1.85. **Fix:** make the wings 4.9 thick, adding the 0.3 outside. That should bring it back to about 2.0 (calc from section, not re-run). Slab: 14.6. A 22 N knock on one lip gives about 15 MPa, roughly 2.7x (calc, 40 MPa assumed).

**Tipping,** 165 g phone, push square to the screen (calc):

| | Today | Step 1 | Step 2 | Step 3 |
|---|---|---|---|---|
| Top middle, N | 2.7 | 2.1 | 2.6 | 3.5 |
| Top corner, N | 1.7 | 1.6 | 1.55 | 1.55 |

Step 1 is the weak one.

**How the setting shows.** Empty steps in front of the phone: two is upright, one is normal, none is laid back. No text.

**Signature.** Folded, the crescent becomes a thumb window with the terracotta tail crossing it. The narrow V between brow and tail tip is the thumbnail catch for opening it.

**Colour: two, not three.** Wings, spine and pins matt warm bone `#E4DCCD`; tail alone terracotta `#C4532B`. Rubber charcoal `#2A2826`.

**Trying to kill it.** Pressing low on the screen pushes the phone's foot backwards off a plain step, so each step needs its 3 mm back stop. A landscape phone 67 mm wide still reaches the rest point (63 at most). The cable gap at step 1 is about 30 mm.

## 4. Small improvements, best value first

1. One body colour.
2. Delete the five arcs.
3. One rubber pad, 12 x 15 x 1, set flush, wrapped over the brow. It grips the phone and hides the hinge pin hole. Drop the ledge rubber: total four pads, not five.
4. One edge rule: 1.0 round where hands or phone touch, 0.6 chamfer on edges that print on the bed.
5. Print the wings one at a time with an 8 mm brim.
6. Add a small test piece: pin, one knuckle, one click bump.

## 5. Unsure

- The 40 N lean has **not** been re-run. The phone now pushes on the spine directly, not through the wings. Check the 9.8 mm back wall first.
- My strength model is coarse and ignores layer direction. Trust the comparison only.
- Folding clearance was checked in side outline only, not through the full swing.
- A thin phone can slide up to 2-3 mm between back stop and lip. If that clicks, a 0.5 mm rubber strip on each step cures it.
