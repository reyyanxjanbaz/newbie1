# WREN: a folding phone stand

A flat slab, 175 x 88 x 13 mm, that rises out of its own outline. Pull the green
tab and the stand unfolds, clicks open and holds the phone about 75 mm above the
table. To change the angle, just push the phone: it stays anywhere from
**8 to 58 degrees** back.

![The stand open, folded, from behind and in other colors](views.png)

**Nothing has been printed yet.** Every number here comes from simulation or
calculation. Have someone qualified check the design before you rely on it.

## Use

- **Open:** hook a finger in the green tab and pull it up and toward you. The leg
  should click into the front edge.
- **Change the angle:** press the phone's top edge to lay it back. Press its
  bottom edge, or hold the phone and tilt it, to raise it. Don't pull the top
  toward you, because that can tip the stand.
- **Charge:** the plug goes through the hole in the ledge, and the cable leaves
  through the slit, so the phone lifts off while it's plugged in.
- **Fold:** push the foot back with a thumb and lay the leg down. A magnet holds
  it shut.

## What changed

The last version had nine odd-shaped parts, two wings and a threaded dial. Five
new specialists, who knew nothing of the earlier work, each redesigned it. This
version merges their ideas, and then they all criticized the merged design.

| Specialist | What they brought |
|---|---|
| Industrial design | One calm slab: every part nests in one outline, and the pull tab becomes the ledge |
| Mechanism | No dial. The tilting joint sits near the phone's middle, so light friction holds it |
| Everyday use | The deep ledge, the cable slit, soft pads, and a lock that clicks |
| Finish | One thickness, one gap all round, and faces that take the print bed's texture |
| Critic | Ten pass or fail questions, and the list of what to remove |

Their notes are in `review/polish.md`.

## Print

`print/all-parts.3mf` has every part laid out the right way up, or use the STLs.
No part needs supports. Use matte PLA, 4 walls, solid. It needs a bed of at
least 180 x 180 mm.

| Part | How it lies | Color |
|---|---|---|
| Frame | face down | chalk, `#dedad1` |
| Mast | on its back | chalk |
| Head | face down | chalk |
| Ledge | underside down | sage, `#6f7a68` |
| Three caps | flat | chalk |

## Buy

- 3 mm stainless rod: one piece 72.4 mm long and one 48.4 mm long, ends filed round
- One M3 x 60 socket head screw and one M3 nut
- Four disc springs, 6 x 3.2 x 0.3 mm
- Two soft compression springs, 3 mm wide, 15 mm long, 0.4 mm wire
- Two round magnets, 6 x 3 mm
- Self-adhesive silicone: four feet of 24 x 5 x 1.5 mm, and two pads of 11 x 6 x 1 mm
- Super glue and thread locker

Small magnets are dangerous if swallowed. Glue them in well, and keep them away
from children.

## Put together

1. Glue one magnet into the frame from below, and one into the mast from the
   front. First check that they pull toward each other.
2. Put the ledge in the head's window, and push the short rod in from the side.
3. Set the head between the mast's prongs.
4. Press the nut into the left prong. Put the disc springs on the screw, in two
   pairs that face each other, and drive it in from the right. Tighten it until
   the head stays where you leave it but still moves with a light push. Then
   lock the nut with thread locker.
5. Stand the mast in the frame, about 4 mm behind the front edge, so that the
   holes line up. Slide in the long rod from the right.
6. Push the foot forward until its toe is under the front edge.
7. With tweezers, squeeze a small spring into each slot, behind the rod. Put a
   tiny drop of glue at its rear end, and none on the rod.
8. Glue the caps over the holes, and stick on the silicone.

## Estimated strength

Typical PLA print, brief load. The target was 2 times the load.

| Load | Margin |
|---|---|
| Hand leaning on the phone, 40 N (about 4 kg), checked in the frame | 2.26 |
| The same lean, checked in the head | 2.95 |
| The same lean, checked in the mast | 3.37 |
| The same lean, checked in the ledge | 3.83 |
| Ledge's lip caught or knocked, 22 N | 7 |

The frame is the weakest part, where the long rod sits. Its margin moved between
2.14 and 2.26 when the load was placed slightly differently.

## Limits

- **Don't pull the top of the phone toward you.** About 0.6 to 1.3 N there tips
  the stand forward, roughly the weight of 60 to 130 g.
- Pushing the top of an upright phone back tips it at about 2.4 N or more. By
  calculation, the joint gives way first for phones of 165 to 330 g.
- With the screw set to 0.2 N m, a phone starts to tilt at about 1.2 to 2.4 N. A
  heavy 330 g phone, laid back past 45 degrees, may slip under a hard tap.
- The simulation used a 200 g phone, soft feet, and a stiff joint in place of the
  lock. The click, the feel of the friction, and how it holds after months of use
  need a real print.
- It is thinner than the last version (13 mm, not 18) but longer (175 mm, not
  156) and heavier (about 230 g, not 125). It suits a bag more than a pocket.
- The originality search was made for the first version. It doesn't cover this
  one, and it is not legal clearance.

## Folders

`design/` has the source of each part, and `phone-stand.step` opens in CAD
programs. `handoff/` has the prompt and notes for the next design, with the dial
version. `team/` has the first eight specialists' concepts. `review/` has the
reviews of an earlier version, and `polish.md` for this one.
