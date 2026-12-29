# Mechanism review

Review of the first, single-angle version. Its ideas were tested, and not all were used.

(c) = calculated by the reviewer, (g) = guessed. Nothing has been printed.

## 1. What is wrong with it, worst first
1. **One angle, 27°.** The straight backrest wastes depth that could hold a second position.
2. **The seat is too thin.** Its floor is 7.5 mm deep. A cased phone never touches the rubber; it wedges in the V, up to 14 mm higher (c).
3. **It tips toward you easily.** A 0.7-0.9 N pull at the phone's top does it (c), such as a cable tug. The README quotes only the 2-3 N push.
4. **Its tail cannot give more recline.** The tail hub sits 0.5 mm above the table. Past about 1° it grounds, the front feet lift, and the stand balances on a 14 mm strip (c).
5. **The print advice looks half wrong.** In my plate model the right wing's peak pinch stress runs *across* the layers.
6. **The 30° backrest overhang** is called support-free. That is optimistic (g).

## 2. Ideas
1. **Two notches.** A second seat behind the first; move the phone, not the stand. *Risk: only two angles, because each notch must be as deep as a cased phone.*
2. **Push-in tail.** The tail slides 4.5 mm on its pin and stops 12° early under a tooth, tipping the stand forward 9.5°. *Risk: hollows out the tail's root.*
3. **Tail over-travel** for recline. *Dead: the hub grounds.*
4. **Half-open stop.** A shoulder on the wedge catches the ribs; spread the wings to pass it. *Risk: wings only about half open, so a narrow stance.*
5. **Notch on the front lip**, 48°, landscape only. *Dead: a portrait phone balances there, then falls backward when tapped.*
6. **Hinge pin as drop-lock** for the tail. *Dead: it drills out the 4.2 mm tongue that carries the lean.*
7. **Raised hinge pin** as a taller backrest. *Dead: 4-5° only, on a 6 mm post.*
8. **Turned round**: phone on the tail, leaning on the spine. *Dead: 4.4 mm wide seat, too low.*
9. **Three notches.** *Dead: at 14 mm thick, the third is nearly vertical and too narrow.*

## 3. Pick: Two Notches (no new parts, no moving lock)
**Use:** front notch = 31°, reading and typing. Back notch = 12.5°, calls. Lift the phone and set it in the other notch.

**Change:** only the upper outline of both wings. Replace it with these points:

| Point | r | z |
|---|---|---|
| Lip front (unchanged) | 66.0 | 111.95 |
| Lip top (unchanged) | 61.54 | 113.9 |
| Lip, inner top | 58.83 | 114.34 |
| Front notch, floor front | 58.83 | 100.14 |
| Front notch, floor back | 50.09 | 95.5 |
| Ridge, front top | 47.71 | 99.0 |
| Ridge, back top | 44.49 | 98.15 |
| Back notch, floor front | 39.77 | 84.95 |
| Back notch, floor back | 29.82 | 83.0 |
| Backrest top | 13.0 | 150.0 |

Round the notch bottoms 1.2-2 mm and the ridge 0.5 mm. Keep the 3.2 mm outer bevel on the lip. Put rubber on both floors and the backrest top.

Floors are 9 mm deep, square to the phone. Thicker phones ride up at the same lean: 11 mm by 2.8, 14 mm by 8. The lip still overlaps the front corner by 4.3-5 mm at 14 mm thick, 10 mm at 11 mm (c).

**Results (c)**, 200 g 148 mm phone / 330 g 170 mm phone:

| | Today | Front 31° | Back 12.5° |
|---|---|---|---|
| Phone's bottom above table, mm | 89 | 95 | 83 |
| Phone's centre above table, mm | 159 / 168 | 163 / 172 | 158 / 168 |
| Push back, top centre, N | 2.95 / 3.5 | 3.05 / 3.6 | 2.3 / 2.8 |
| Push back, top corner, N | 2.5 / 3.1 | 2.4 / 3.0 | 2.3 / 2.8 |
| Pull forward, top, N | 0.72 / 0.94 | 0.75 / 1.0 | 0.71 / 0.89 |
| Sideways, mid-screen, 200 g, N | 0.94 | 0.97 | **0.58** |

**What holds it:** solid walls front and back. Above about 0.5-1 N at the top, a thin phone slides up to 2 mm onto the lip and stops. Sideways it is friction and weight only. Force to change: the phone's weight.

**Strength:**
- 15 N pinch: peak stress rises 3-4%, so 2.05 becomes about **1.99**.
- 40 N lean at the phone's top: load rises 11% in the front notch, so 2.11 becomes about **1.9**, below target. It falls 23% in the back notch. If 2.0 is firm, cut the front notch at 29° (about 1.99).

**Checked on solid models:** no clash with the tail or spine folded, or with the tail through its swing (every 4°). Folded size stays 83 x 150 x 14.

**Trying to kill it:**
- *Printing:* the back notch's long edge is 14° off flat. It needs slicer support, one thin wall per wing.
- *Staying shut:* the tail tip now overlaps only the lip, not the backrest seam, so the hold is weaker.
- *Swipes:* a hard sideways swipe may rock a light phone in the back notch.

It survives.

**Second choice, only if two angles are not enough: push-in tail.** With the notches it gives 3°, 12.5°, 21.5° and 31°.
- Slot the tail prongs 4.5 mm toward the blade; fix the pin in the spine.
- Add a spine tooth at (y, z) = (-0.9,14.6), (-0.2,13.9), (2.9,13.9), (4.6,17.0), (4.6,20.1), and a matching tail pocket.
- It is a true positive stop, and the wings stay fully open (c). Pull or push while tilting, 5-10 N (g).
- **Not ready:** the tail's root drops from 16.4 to 13 mm high, so its margin falls from 2.33 to roughly 1.3-1.5. Slot stress and click positions are unchecked.

## 4. Small improvements, best value first
1. Add the forward pull to the README's limits.
2. Recheck the right wing's layer direction with a test print.
3. Mark the notches "upright" and "sit back".
4. Round the lip's inner top edge, so the phone drops in.
5. Use grippier rubber in the back notch.

## 5. Unsure of
- Pinch is a flat-plate comparison, old against new. Lean scales the README's margins.
- Whether people want 12.5° and 31°. Print one pair of wings; they fit the existing stand.
- Wide camera bumps on the backrest top in landscape.
- Assumed: rubber grip 0.4-0.5, tail 62% of solid weight.
- No originality search. Two-notch rests are a common idea in general.
