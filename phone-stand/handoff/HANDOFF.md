# Handoff: the Goldilocks phone stand

For an agent that knows nothing about this project. `PROMPT.md` says what to do.
This file says what is known.

**State of things:** two complete designs exist as 3D models with simulations.
Neither has been printed. The next job is a third design between them.

## 1. Where everything is

| | Design A: wings and dial | Design B: flat frame |
|---|---|---|
| Artifact | [Open A](https://claude.ai/artifact/QxgfzbDQXGzCHGdpGfrnAd) | [Open B](https://claude.ai/artifact/LWndb2dHHm9VkjGS9w13yn) |
| Slug | `c2088ba2-7ff6-4807-908f-6c3c7e2a7aaa` | `9e065329-890d-4be9-beb5-54cc61cfe745` |
| Files in the repo | `phone-stand/handoff/design-a/` | `phone-stand/` |

- Both artifacts are private to their owner and made from the **3D Builds** type.
  In the owner's account, read them with `list_files` and `read_file`. Their parts
  are text files under `project/`.
- **Don't change A or B.** Make a new artifact from the 3D Builds type.
- If you can't open the artifacts, use the repo or the handoff pack. Both have the
  pictures (`views.png`), the CAD file (`phone-stand.step`), the print files and a
  README for each design.
- Where a design's own README is more hopeful than this file, for example about the
  dial holding itself, trust this file.
- The very first version is in git at commit `18701bd`. It had one fixed angle and
  the cleanest slab of all: 83 x 150 x 14 mm.
- `phone-stand/team/` has the first eight specialists' concepts, and
  `phone-stand/review/` has later critiques. Mine them for ideas.

## 2. What the owner has said, in order

| Version | Their verdict |
|---|---|
| 1. Wings and tail, one fixed angle | Liked the concept and how minimal it was. Disliked having a single angle. |
| 2. Same, with a rolling foot for three angles | Disliked adjusting it at the back, and the angles barely differed. Asked for something mechanical that moves. |
| 3. **Design A:** a dial behind the phone tilts it | Accepted it, but it looked "too weird", "absurd" and "a bit over-engineered". |
| 4. **Design B:** flat frame, tilted by a finger | Loves that it's logical and basic. Went too far the other way. Asks what supports the phone at an angle. Misses the card shape. Wants a hint of over-engineering back. |

They want a finished product and not a prototype. They read plain language, not
jargon.

## 3. The two designs in numbers

All figures are simulated or calculated.

| | A: wings and dial | B: flat frame |
|---|---|---|
| Folded size | 84 x 156 x 18 mm | 88 x 175 x 13 mm |
| Length to width | 1.86 | 1.99 |
| Weight | about 125 g | about 230 g |
| Phone's lower edge above the table | 80 to 97 mm | 75 to about 105 mm |
| Lean back from upright | 11 to 43 degrees | 8 to 58 degrees |
| Printed parts | 9 | 4, plus 3 small caps |
| Bought parts | rubber strip | rod, screw, nut, 4 disc springs, 2 springs, 2 magnets, silicone |
| Angle is set by | turning a dial about 1.4 turns | pushing the phone |
| Angle is held by | a steep thread | one tightened screw |
| Pull at the top that tips it forward | 0.5 to 1.1 N | 0.6 to 1.3 N |
| Lowest strength margin, target 2 | 2.0 | 2.26 |

A real credit card is **85.6 x 54 mm**, with 3.2 mm corners. That is a ratio of
**1.59**. No version so far was card-sized. A is close in width only.

## 4. Logical mistakes to fix

### Design B

1. **Nothing solid holds the angle.** The head turns on one screw, and only
   friction stops it. There is no strut, notch or stop between its two ends. The
   owner spotted this, and they're right.
2. **The simulation hid that.** The joint was simply given 0.2 N m of friction.
   Getting that from the printed faces needs about 130 N of squeeze at a friction
   of 0.25, or 160 N at 0.2. Nobody checked that the disc springs can supply it,
   or that the plastic won't creep and loosen.
3. **It's too weak for a heavy phone.** A 330 g phone at 45 degrees, plus a 1.5 N tap,
   needs about 0.24 N m. The joint has 0.2.
4. **Raising the phone can tip the stand.** The natural gesture is to pull the top
   toward you. That tips the stand at 0.6 to 1.3 N, before the joint moves at 1.2
   to 2.4 N.
5. **The lock on the leg was never simulated.** A stiff joint stood in for it.
6. **It isn't card-shaped,** and it is nearly twice A's weight.

### Design A

1. **The dial may not hold either.** Its thread climbs 8 mm per turn, an angle of
   about 18 degrees. It needs a friction of about 0.3 to stay put, and printed
   plastic may have less. Friction in the simulation stood in for the thread. The
   earlier claim that it holds itself was too hopeful.
2. **The load's path is hard to see.** Phone, two arms, a groove, a dial, a thread, a
   pin, a spine, then two wings that a tail wedges open.
3. **Its folded outline is ragged.** The tail and arms stick out, so it is a slab but
   not a clean card.
4. **Nine odd-shaped parts,** with tabs and steps that look accidental.
5. **It tips forward easily,** at 0.5 to 1.1 N.

## 5. Keep and drop

| Keep from A | Keep from B | Drop |
|---|---|---|
| Folds to a slab you want to hold | One calm outline that the rest nests into | The dial's steep thread |
| A mechanism you can see and enjoy | One pull opens it | Friction as the only support |
| Low weight, almost no bought parts | The ledge doubles as the pull tab | Bright orange, tabs that stick out |
| Angle changes with the phone on | The slit that frees the charging cable | A long list of springs and washers |
| | The tilt axis near the phone's middle, chalk and sage colors | |

## 6. Must-pass tests

Do these in order. A design that fails 1 to 3 isn't worth polishing.

1. **Point at the support.** For the lowest, middle and highest angle, draw the
   forces from the phone to the table. Name the part that stops it falling back and
   the part that stops it falling forward.
2. **Zero friction.** Set the friction of the angle joint to 0 in the simulation.
   The phone must stay within 1 degree at every setting, with a 1.5 N tap at the
   top. *One exception:* a screw thread may count as solid support if it climbs at
   5 degrees or less, since it then needs a friction of only about 0.09.
3. **Card shape.** Folded, it is one rounded rectangle, length to width between 1.5
   and 1.7. Nothing sticks out. See the size ladder below.
4. **It stands.** A 1.5 N tap at the top corners neither tips nor slides it, with
   phones of 165 to 330 g, 145 to 170 mm tall and up to 14 mm thick, upright and
   sideways.
5. **No tipping gesture.** No instruction asks the user to pull the top of the phone
   forward. Aim for at least 1 N there before it tips, and report the real figure.
6. **The angle matters.** At least 15 to 45 degrees, in steps of 7.5 degrees or
   less, changed with the phone on. The phone can't drop when a step is released.
7. **It raises the phone.** Lower edge 70 to 100 mm above the table.
8. **Strength.** A margin of 2 on a typical PLA print, for a 40 N hand leaning on the
   phone and a 22 N knock on the lip.
9. **It can be made.** Ordinary printer, no supports, walls of at least 0.8 mm. At
   most 7 printed parts and 4 kinds of bought ones. Every part has a clear way in.
10. **A stranger can use it.** Opened and adjusted correctly without instructions.

### The size ladder

"Credit card shape" can mean the outline or the true size. Try for both, from the
top down:

1. True card size: 85.6 x 54 mm, at most 15 mm thick.
2. A larger card, up to about 100 x 63 mm.
3. A larger card, up to about 120 x 76 mm.

Take the smallest one that passes tests 1 to 8. If a rung fails, show the number
that killed it. Don't leave the ladder without saying so.

## 7. The physics that decides the size

This is why the card size is hard. It is a rough sum, so check it. The phone's
lower edge is 75 mm up, a 1.5 N tap lands 10 mm below its top, and the stand's
weight sits 40 percent of the way back.

| Phone | Stand | The base must reach this far behind the phone's lower edge |
|---|---|---|
| 165 g, 150 mm | 120 g | 102 to 132 mm |
| 200 g, 150 mm | 120 g | 99 to 118 mm |
| 330 g, 170 mm | 120 g | 95 to 103 mm |

The longer figure is mostly for upright phones. So:

- **A card-sized base can't stay card-sized when open.** It has to slide, unfold or
  swing out to about one and a half times its length.
- An 85.6 mm part is just long enough to lift the phone 75 mm. There is almost
  nothing to spare for overlap at the hinges.
- A lighter stand needs a longer base.
- One of the first specialists found that a phone's weight pulls a one-motion lifter
  back down the way it opened. A folding leg needs a real stop or lock.

## 8. Places to start

These are ideas to beat, not decisions.

- **Deckchair strut:** a prop behind the phone drops into a row of notches in the
  base. The phone's weight pushes it in deeper. Easy to see, and nearly free.
- **Toothed arc and catch:** a quarter gear beside the hinge with a spring catch and
  one button. More jewel-like, but it needs a safe release.
- **Screw strut:** a prop that gets longer as you turn a fine thread. It keeps A's
  dial idea, with a thread that really holds.
- **Sliding base:** the card opens like a drawer, and that sets the angle too.

The hint of over-engineering should be one of these, shown off on purpose. It
shouldn't be extra parts.

## 9. Lessons that cost time

- **Never let a number in the simulation stand in for a mechanism.** If a joint's
  friction is typed in, prove where it comes from.
- **Check the way in for every part.** A pin in B couldn't be inserted until the
  assembly check caught it.
- **Rerun every strength test after every change of shape.** A small hole took one part
  from passing to failing.
- **Move each test load by half a millimeter.** B's frame swung between 1.5 and 2.6
  until the weak corner was fixed. If the result jumps, fix the shape. Don't choose
  the lucky spot.
- **PETG scored far worse than PLA** in the one part where both were tried.
- **Soft silicone feet matter.** The simulations assumed them.
- **Look at the folded front, the back and the underside** in every round. That is where
  the design looked cheap.
- Fresh reviewers found faults that the designers had stopped seeing.

## 10. What nobody knows yet

- How any of it feels in the hand. Nothing has been printed.
- How long any click, thread or friction joint lasts.
- Whether the design is original. A short web search covered only the first version,
  and it isn't legal advice.

Have someone qualified check the final design before anyone relies on it. If it has
small magnets, warn that they are dangerous if swallowed.
