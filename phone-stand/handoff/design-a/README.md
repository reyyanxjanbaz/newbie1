# WREN: a folding phone stand

A flat slab, 84 x 156 x 18 mm and about 125 g. Swing the orange tail round and
its wedge spreads two wings, so the phone sits about 80 to 97 mm above the
table. Turn the orange dial behind the phone and the screen tilts smoothly,
anywhere from **11 to 43 degrees** back.

![Folded, and three of the dial's settings](views.png)

*The rubber is left out of this picture.*

**Nothing has been printed yet.** Every number here comes from simulation or
calculation. Have someone qualified check the design before you rely on it.

## Use

- **Open:** hold it by the spine and swing the tail round until it clicks. The
  wings open by themselves.
- **Change the angle:** reach behind the phone and turn the dial. Up stands the
  screen up, down lays it back. The whole range is about 1.4 turns, and the
  phone stays on.
- **Fold:** swing the tail back, then close the wings. The dial can stay where
  it is.

## How the dial works

The long hinge pin has a coarse thread. The dial climbs it like a nut, 8 mm per
turn. A groove round the dial carries the ends of two L-shaped arms, and the
arms hold the phone. Each arm pivots on a wing, so when the dial moves 11 mm,
both arms tilt together by 33 degrees. The groove goes all the way round, so the
wings can still fold at any setting.

## What else was tried

These were compared by calculation, not by building them.

| Idea | Why it lost |
|---|---|
| Stiff hinge that you push | Moving it takes about 2.2 N at the top of the phone, but the stand tips forward at 0.7 to 1.9 N |
| Lever or slider behind the phone | Holding a tap needs a grip of about 18 N, and pushing it can lift the whole stand |
| Rolling foot (the last version) | It is at the back, the phone comes off first, and it only gives 13 degrees |
| **Threaded dial** | About 1 to 2 N per fingertip, and the thread is meant to hold itself |

## Print

`print/all-parts.3mf` has every part laid out the right way up, or use the STLs.
No part needs supports.

| Part | How it lies | Fill |
|---|---|---|
| Spine | on its back | solid |
| Right wing, left wing | on the flat outer face | solid |
| Right arm, left arm | flat, with the round peg pointing up | solid |
| Dial | standing on its end | solid |
| Tail | on its long underside | solid |
| Hinge pin, tail pin | on their flats | solid |

PLA, 4 walls. The dial and tail are meant to be orange, and the rest bone white,
but one color works as well. Print the long pin and the dial first: the dial
should spin along the thread with a light touch. If it binds, sand the crests of
the thread. Then check that the pin slides into the spine by hand.

## Put together

1. Push an arm's peg into each wing, from the wing's inner side. The arms are
   mirror images, and each should swing freely.
2. Turn the tail to point forward, slide its two prongs over the spine's hub and
   line up the holes. Swing it round to the back.
3. Put a drop of super glue in the far hole only, and push in the tail pin.
   Swing the tail while the glue sets.
4. Hold the dial in the gap near the top of the spine, with its groove at the top.
5. Fit the right wing's rings into the spine and its arm's end into the groove.
   Then do the same with the left wing.
6. Drop the long pin in from the top. When it meets the dial, twist it clockwise
   until its head is seated. Put one drop of glue on the head, and none on the
   thread or wings.
7. Stick thin rubber strip under both wings, under the end of the tail, and on
   the arms where the phone leans and sits.

## Estimated strength

Typical PLA print, brief load. The target was 2 times the load.

| Load | Margin |
|---|---|
| Hand leaning on the phone's top, 40 N (about 4 kg), checked in the spine | 2.0 |
| The same lean, checked in the wing | 2.18 |
| The same lean, checked in the tail | 2.2 (2.14 for buckling) |
| The same lean, checked in the arm | 2.28 |
| The same lean, checked in the dial | 3.23 |
| 15 N finger pinch on the open wings (right / left) | 2.16 / 2.01 |
| One phone lip caught or knocked, 22 N | 2.07 |

The spine and the left wing only just meet the target. In a poor print, their
layers could split at about these loads.

## Limits

- **It tips forward easily.** A pull toward you at the top of the phone tips it at
  about 0.5 to 1.1 N, or roughly a 50 to 110 g weight. Mind a tugging cable.
- A push on the screen, near the top, tips it back at about 2.2 to 4.8 N. The
  upright end is the weakest.
- In simulation, two taps of 1.2 to 1.5 N left phones of 165 to 330 g, up to
  14 mm thick, in place at the top, middle and bottom settings, tall and sideways.
  That assumes the rubber is on.
- The dial's feel, and whether its thread holds the angle under every tap, depend
  on your print. The simulation used friction in place of the thread.
- It is 18 mm thick when folded. The last version was 14 mm.
- The originality search was made for the first version. It didn't cover the dial,
  and it is not legal clearance.

## Folders

`design/` has the source of each part, and `phone-stand.step` opens in CAD
programs. `team/` has the eight specialists' first concepts, and `review/` has
the three outside reviews of the single-angle version.
