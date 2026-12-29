# WREN: a folding phone stand

A flat slab, 83 x 150 x 14 mm and about 135 g. Swing the orange tail round and
its wedge spreads two wings, so the phone sits about 87 mm above the table.
Roll the orange foot at the end of the tail to choose one of **three angles**.

![Folded, and the three angles](views.png)

*The pins and rubber are left out of this picture.*

**Nothing has been printed yet.** Every number here comes from simulation or
calculation. Have someone qualified check the design before you rely on it.

## Use

- **Open:** hold it by the spine and swing the tail round until it clicks. The
  wings open by themselves.
- **Change the angle:** take the phone off, lift the back and roll the foot over
  until it clicks. Each side of the foot is a different height.

| Setting | Phone leans back | Good for |
|---|---|---|
| Laid back | 36 degrees | cooking, typing, looking down at it |
| Middle | 30 degrees | everyday desk use |
| Upright | 23 degrees | video calls |

- **Fold:** roll the foot back to where it started, swing the tail back, then
  close the wings.

## Print

`print/all-parts.3mf` has every part laid out the right way up, or use the STLs.

| Part | How it lies | Fill |
|---|---|---|
| Spine | on its back | solid |
| Right wing, left wing | standing on the long front edge, 8 mm brim (add it in your slicer) | solid |
| Tail | on its long underside | 25% |
| Foot | standing on its short side, with the pin hole near the bed | 25% |
| Hinge pin, tail pin, foot pin | on their flats | solid |

PLA, 4 walls. Don't lay the wings flat: they are weaker where you pinch them.
Tail and foot are meant to be orange, and the rest bone white, but one color
works as well. Print the pins and the spine first, and check that the long pin
slides into the spine by hand. If it is tight, sand the pin.

## Put together

1. Turn the tail to point forward, slide its two prongs over the spine's hub and
   line up the holes. Put a drop of super glue in the far hole only, and push in
   the tail pin. Swing the tail while the glue sets.
2. Slide the foot over the end of the tail and push the foot pin through. Put a
   tiny drop of glue on each end of the pin, and none in the slot.
3. Fit the right wing's knuckles into the spine, then the left wing's.
4. Slide the long pin down through all of them. Put one drop of glue on its top
   end, and none on the wings.
5. Stick thin rubber strip under both wings, on the three sides that the foot
   stands on, and on both phone ledges.

## Estimated strength

Typical PLA print, brief load. The target was 2 times the load.

| Load | Margin |
|---|---|
| 15 N finger pinch on the open wings (right / left) | 2.04 / 2.01 |
| Hand leaning on it, 40 N (about 4 kg), checked in the spine | 2.02 |
| The same lean, checked in the tail | 2.02 |
| The same lean, checked in the foot | 2.98 |
| Phone lip caught or knocked, about 22 N | 2.22 |

These margins only just meet the target, and a poor print would be weaker: how
well the layers bond matters a lot here.

## Limits

- **It tips forward easily at the upright setting.** A pull toward you at the top
  of a 200 g phone tips it at about 0.95 N laid back, 0.75 N in the middle and
  0.5 N upright. That is as little as a 50 g weight, so mind a tugging cable.
- A push square to the screen, at the top, tips it at about 2.7 to 3.9 N.
- In simulation, taps at the top centre and a top corner left three phones of 165
  to 330 g, up to 14 mm thick, in place at all three angles. The two larger ones
  were also tried sideways. Taps were 1.5 N, or 1.2 N for the smallest phone and
  for sideways. The first version of this stand dropped the largest phone.
- It doesn't lean further back than 36 degrees.
- The clicks and pin fits depend on your printer and have not been felt by hand.
- The originality search was 13 web searches, made before the rolling foot was
  added. It is not legal clearance.

## Folders

`design/` has the source of each part, and `phone-stand.step` opens in CAD
programs. `team/` has the eight specialists' first concepts, and `review/` has
the three outside reviews of the single-angle version that led to this one.
