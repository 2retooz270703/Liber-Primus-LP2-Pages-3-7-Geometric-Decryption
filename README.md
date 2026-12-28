# Page 3 · Recovered block route

**THE THING I ASK OF YOU IS TO BE FREE**

The selected reconstruction reproduces the exact report-score distribution in the page 3 README. All positions are 1-based and listed in reading order.

| Block | Ciphertext | Source node | Node positions | Phase |
| :--- | :--- | :--- | :--- | ---: |
| [01 · THE](01-the.md) | [1, 2](../3-live-map.html#block-01) | E–OE–J | 116, 113, 110 | 0 |
| [02 · THING I ASK](02-thing-i-ask.md) | [3, 4, 5, 6, 7, 8](../3-live-map.html#block-02) | J–I–T | 110, 111, 112 | 1 |
| [03 · OF](03-of.md) | [74, 75](../3-live-map.html#block-03) | EO–E–L | 109, 55, 1 | 2 |
| [04 · YOU](04-you.md) | [68, 84, 100](../3-live-map.html#block-04) | R–R–N | 65, 48, 31 | 2 |
| [05 · IS](05-is.md) | [70, 87](../3-live-map.html#block-05) | L–TH–IA/IO | 90, 93, 96 | 1 |
| [06 · TO](06-to.md) | [55, 54](../3-live-map.html#block-06) | NG–R–B | 64, 48, 32 | 1 |
| [07 · BE](07-be.md) | [61, 62](../3-live-map.html#block-07) | EO–H–TH | 25, 59, 93 | 0 |
| [08 · FREE](08-free.md) | [17, 33, 49, 65](../3-live-map.html#block-08) | S/Z–A–L | 82, 66, 50 | 0 |

Blue marks identify the selected physical key nodes. Green marks identify the alternate diagonal J–OE–T, which gives the same derived key as the horizontal J–I–T. Purple marks identify ciphertext/route positions.

The selected route is unique under the fixed positions, phase schedule, eight-direction node definition and seven fully matching geometric checks (11, 13, 14, 21, 22, 25, 26). The full archived report profile also matches. Read the [audit](../KEY-PLACEMENT-AUDIT.md) for the scope of the broader search and the limits of this result.


# Liber Primus · LP2, Pages 3–7

I believe the first pages of *Liber Primus* Part 2 (LP2) **should not be read as a single stream of text**. In my [study of pages 0–2](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption), I arranged the 729 runes in a 27 × 27 square. I treated that square as a two-dimensional map containing both the ciphertext and its keys.

Would the same method work on a rectangle? Page 3 contains exactly 119 runes, enough to fill a **17 × 7 map**.

## Proposed reading

> **The thing I ask of you is to be free.**

This is my proposed opening sentence for page 3. It spans **8 blocks and 23 runes**. I added the spaces, capitalization, and punctuation. I have yet to reconstruct the rest of page 3 or pages 4–7.

Each key comes from three runes on the map. I call the rotation of the key its *phase*. On both maps, the same rule predicts the correct phase at every recorded transition. That leaves a harder question. **Where is the next key, and which cells does it unlock?**

| Measure                              | Pages 0–2 | Page 3         |
| :----------------------------------- | --------: | -------------: |
| Map dimensions (columns × rows)      | 27 × 27   | 17 × 7         |
| Cells                                | 729       | 119            |
| Blocks in the proposed reading       | 39        | 8              |
| Recorded phase transitions matched   | **38/38** | **7/7**        |
| Phase-2 keys with a totient GCD of 2 | 9/9       | 2/2 (reported) |

I can show the [first two blocks](#the-first-two-blocks) rune by rune. For the other six, my notes record the ciphertext positions and phases but lack the full set of keys. That limits what the [Python checks](#python-checks) can establish.

## Contents

- **The maps** · [From MAP to page 3](#from-map-to-page-3) · [The two opening nodes](#the-two-opening-nodes) · [The first two blocks](#the-first-two-blocks)
- **The comparison** · [Phase prediction](#phase-prediction) · [Phase 2 and the GCD](#phase-2-and-the-gcd) · [Earlier reports](#earlier-reports)
- **The evidence** · [Numerical links](#numerical-links) · [Python checks](#python-checks) · [Interpretation and open questions](#interpretation-and-open-questions)

## From MAP to page 3

One line in my proposed reading of pages 0–2 made me look again at the map itself.

> The key is to go to the east of the map.

### Why 17 columns and 7 rows?

The word **MAP** belongs to the [MAP LIFE block](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/plaintext-i-found/28-map-life.md). The three runes of its key, **EO–X–I**, have Gematria Primus (GP) values of 41, 47, and 31.

**41 + 47 + 31 = 119 = 17 × 7**

That sum caught my attention because page 3 contains exactly 119 runes once the separators are removed. I kept the original reading order and laid out the runes in seven rows of 17.

My proposed reading of pages 0–2 is 118 runes long. I also noted a **J** at position 119 on the original map. The [node comparison](#the-shared-node-and-position-336) places the **J** of **J–OE–T** at position 120.

### East of MAP

A *node* is a set of three equally spaced cells on a straight line. The node for MAP is centered on **X** at `(16, 9)` on the 27 × 27 map. I write coordinates as `(row, column)`, counting from 1.

I took *east* literally. The distances and the turn north are choices I made in the reconstruction.

| Geometric step | Value          |
| :------------- | :------------- |
| East           | 3 cells        |
| North          | 3² = 9 cells   |
| Radius         | φ(3) = 2 cells |

Moving three cells east and nine north brought me to **OE** at `(7, 12)`. Together with **J** two cells above it and **T** two cells below, it forms the vertical node **J–OE–T**.

<details>
<summary><strong>Selected cells in columns 9 and 12 of the original map</strong></summary>

| Row  | Column 9 | Column 12 |
| ---: | :------: | :-------: |
| 5    |          | **J**     |
| 7    |          | **OE**    |
| 9    |          | **T**     |
| 15   | **EO**   | T         |
| 16   | **X**    | O         |
| 17   | **I**    | A         |

Blank entries indicate cells omitted from this view.

</details>

The center of **AE–J–EA**, the opening node on the original map, lies six rows farther down that same column, at `(13, 12)`. This is position 336.

## The two opening nodes

On page 3, **J–OE–T** appears again, this time on a diagonal. It shares its **J** with a horizontal node, **E–OE–J**. Each has **OE** at its center and a radius of three grid steps.

Each entry below gives the rune, its coordinates, and its position in the original sequence.

| Node   | First rune      | Center           | Last rune      | Radius |
| :----- | :-------------- | :--------------- | :------------- | -----: |
| E–OE–J | E (7, 14) · 116 | OE (7, 11) · 113 | J (7, 8) · 110 | 3      |
| J–OE–T | J (7, 8) · 110  | OE (4, 11) · 62  | T (1, 14) · 14 | 3      |

<details>
<summary><strong>View the complete 17 × 7 map of page 3</strong></summary>

The row and column labels start at 1. The absolute position of cell `(r, c)` is `n = 17(r − 1) + c`. Rotating the map by 180° sends position `n` to `120 − n`.

| Row  | 01    | 02    | 03    | 04    | 05    | 06    | 07    | 08    | 09    | 10    | 11    | 12    | 13    | 14    | 15    | 16    | 17    |
| ---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 01   | L     | J     | EO    | H     | NG    | C/K   | TH    | T     | AE    | J     | T     | X     | H     | T     | U/V   | OE    | S/Z   |
| 02   | P     | R     | G     | Y     | N     | A     | G     | EO    | NG    | N     | W     | F     | Y     | N     | B     | EA    | IA/IO |
| 03   | P     | N     | Y     | A     | S/Z   | M     | B     | IA/IO | EA    | IA/IO | I     | O     | B     | R     | N     | L     | EA    |
| 04   | R     | L     | L     | E     | B     | W     | N     | H     | M     | F     | OE    | B     | NG    | R     | A     | IA/IO | G     |
| 05   | OE    | EO    | T     | M     | X     | D     | EO    | M     | Y     | H     | EA    | I     | L     | S/Z   | N     | W     | C/K   |
| 06   | F     | P     | M     | P     | L     | EA    | S/Z   | TH    | F     | OE    | IA/IO | TH    | E     | Y     | C/K   | J     | L     |
| 07   | C/K   | IA/IO | M     | B     | D     | C/K   | EO    | J     | I     | T     | OE    | D     | EA    | E     | IA/IO | N     | T     |

</details>

### Where the nodes meet

The diagonal runs from **J** up to **T**. The horizontal node runs from **E** to **J**, reading right to left along row 7.

| Row  | 8     | 9     | 10    | 11     | 12    | 13    | 14    |
| ---: | :---: | :---: | :---: | :----: | :---: | :---: | :---: |
| 1    |       |       |       |        |       |       | **T** |
| 2    |       |       |       |        |       | ·     |       |
| 3    |       |       |       |        | ·     |       |       |
| 4    |       |       |       | **OE** |       |       |       |
| 5    |       |       | ·     |        |       |       |       |
| 6    |       | ·     |       |        |       |       |       |
| 7    | **J** | I     | T     | **OE** | D     | EA    | **E** |

The dots trace the diagonal between the three cells of **J–OE–T**. The first three cells shown in row 7, positions 110–112, read **J–I–T** from left to right.

That is exactly what I get when I apply Euler’s totient to the center of **J–OE–T**. The index of **OE** is 22, and `φ(22) = 10`, the index of **I**. What drew me to these nodes was that the transformed key appears on the map itself, starting at the very cell the two nodes share.

## The first two blocks

### Notation

Each cell has a **position** on the map. The rune in that cell has two numerical values. I use its **index** (0–28) for decryption and its **GP value**, a prime number, to compare sums across passages.

<details>
<summary><strong>Rune indices, Gematria Primus values, and the two functions</strong></summary>

| Rune  | Index | GP   | Rune   | Index | GP   |
| :---: | ----: | ---: | :----: | ----: | ---: |
| F     | 0     | 2    | S/Z    | 15    | 53   |
| U/V   | 1     | 3    | T      | 16    | 59   |
| TH    | 2     | 5    | B      | 17    | 61   |
| O     | 3     | 7    | E      | 18    | 67   |
| R     | 4     | 11   | M      | 19    | 71   |
| C/K   | 5     | 13   | L      | 20    | 73   |
| G     | 6     | 17   | NG/ING | 21    | 79   |
| W     | 7     | 19   | OE     | 22    | 83   |
| H     | 8     | 23   | D      | 23    | 89   |
| N     | 9     | 29   | A      | 24    | 97   |
| I     | 10    | 31   | AE     | 25    | 101  |
| J     | 11    | 37   | Y      | 26    | 103  |
| EO    | 12    | 41   | IA/IO  | 27    | 107  |
| P     | 13    | 43   | EA     | 28    | 109  |
| X     | 14    | 47   |        |       |      |

- **Euler’s totient** `φ(n)` counts the positive integers up to and including `n` that are coprime to `n`.
- **The Möbius function** `μ(n)` is 0 if a squared prime divides `n`. Otherwise it is +1 for an even number of distinct prime factors and −1 for an odd number. In particular, `μ(1) = +1`.

[Read the original description of the method](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/Start-reading-here/00-decryption-method.md)

</details>

### From a source node to an aligned key

For a source node with indices `(a, b, c)`, I either keep the center index `b` or replace it with `φ(b)`. I call the result the *derived key*.

For a derived key with positive indices `(k₁, k₂, k₃)`, the **signature** has three components.

$$
\sigma=(\mu(\varphi(k_1)),\mu(\varphi(k_2)),\mu(\varphi(k_3)))
$$

The **phase** is the sum of those three values modulo 3.

$$
p=(\sigma_1+\sigma_2+\sigma_3)\bmod 3
$$

I rotate the derived key to the left by `p` places and repeat it across the selected ciphertext cells. For each cell, I subtract the aligned key index `K` from the ciphertext index `C` to obtain the plaintext index `P`.

`P = (C − K) mod 29`

### Block 1 · THE

For positions 1–2, I used the horizontal node **E–OE–J** unchanged. Its indices `(18, 22, 11)` give totients `(6, 10, 10)` and the signature `(+1, +1, +1)`. The phase is **0**, so the key stays in its original order.

| Position | Ciphertext index | Key index | Plaintext index | Rune |
| -------: | ---------------: | --------: | --------------: | :--- |
| 1        | L = 20           | E = 18    | 2               | TH   |
| 2        | J = 11           | OE = 22   | 18              | E    |

The two output runes, **TH · E**, spell **THE**.

### Block 2 · THING I ASK

For positions 3–8, I transformed the diagonal node **J–OE–T** into **J–I–T**. Its indices `(11, 10, 16)` give totients `(10, 4, 8)` and the signature `(+1, 0, 0)`. The phase is **1**, so the aligned key is **I–T–J**.

| Position | Ciphertext index | Key index | Plaintext index | Rune |
| -------: | ---------------: | --------: | --------------: | :--- |
| 3        | EO = 12          | I = 10    | 2               | TH   |
| 4        | H = 8            | T = 16    | 21              | ING  |
| 5        | NG = 21          | J = 11    | 10              | I    |
| 6        | C/K = 5          | I = 10    | 24              | A    |
| 7        | TH = 2           | T = 16    | 15              | S    |
| 8        | T = 16           | J = 11    | 5               | K    |

I read **TH · ING · I · A · S · K** as **THING I ASK**. Together, the first eight cells give **THE THING I ASK**.

The change from phase 0 to phase 1 is the first transition I could compare with the rule from pages 0–2.

## Phase prediction

So far, I’ve calculated the phase from a known key. Can I predict the phase of the **next** key from the ciphertext positions in the current block?

### The four modes

Both routes start at phase 0. I use `S` for the sum of the phases up to and including the current block. The mode changes each time that sum reaches another multiple of seven. The cycle repeats every 28 phase units.

| Mode `q` | `S mod 28` | Position used           | Offset `b` |
| -------: | :--------- | :---------------------- | ---------: |
| 0        | 0–6        | Direct · `n`            | 1          |
| 1        | 7–13       | Reflected · `N + 1 − n` | 0          |
| 2        | 14–20      | Reflected · `N + 1 − n` | 1          |
| 3        | 21–27      | Direct · `n`            | 0          |

A reflected position is the position of the same cell after a 180° rotation of the map. The rule uses the total cell count `N`, which is 729 for pages 0–2 and 119 for page 3. The width and height never enter the calculation separately.

### The phase formula

```python
from sympy import mobius as mu

S = 0

for positions in blocks:
    q = (S // 7) % 4
    b = 1 - q % 2

    p = (b + sum(
        mu(N + 1 - n if q in (1, 2) else n)
        for n in positions
    )) % 3

    S += p
    print(p)
```

<details>
<summary><strong>Variables in the phase formula</strong></summary>

| Symbol      | Meaning                                                                 |
| :---------- | :---------------------------------------------------------------------- |
| `S`         | Running sum of phases, updated after each prediction                    |
| `q`         | Current mode, from 0 to 3                                               |
| `b`         | Offset of 0 or 1                                                        |
| `N`         | Total number of cells                                                   |
| `blocks`    | Lists of ciphertext positions for blocks that have a recorded successor |
| `positions` | Positions in the current ciphertext block, counting from 1              |
| `n`         | One position in that block                                              |
| `mu()`      | Möbius function                                                         |
| `p`         | Predicted phase of the next block (0, 1, or 2)                          |

</details>

The original decoder also enforces a separate rule. An update may land on a multiple of seven, but it may never skip over one. A jump from `6 → 8`, for example, would skip 7. The [full replay](#python-checks) includes this additional check.

### The eight blocks on page 3

Each row lists the cells belonging to one block. Their order in the table can differ from the reading order because the phase calculation uses a sum.

| Block       | Ciphertext positions | Phase | `S` after block |
| :---------- | :------------------- | ----: | --------------: |
| THE         | 1, 2                 | 0     | 0               |
| THING I ASK | 3, 4, 5, 6, 7, 8     | 1     | 1               |
| OF          | 74, 75               | 2     | 3               |
| YOU         | 68, 84, 100          | 2     | 5               |
| IS          | 70, 87               | 1     | 6               |
| TO          | 54, 55               | 1     | **7**           |
| BE          | 61, 62               | 0     | **7**           |
| FREE        | 17, 33, 49, 65       | 0     | **7**           |

### The seven transitions

Each prediction in the last column applies to the block **after** the one named in the first column.

| Current block | Mode          | Möbius sum | Predicted next phase |
| :------------ | :------------ | ---------: | -------------------: |
| THE           | Direct + 1    | 0          | 1                    |
| THING I ASK   | Direct + 1    | −2         | 2                    |
| OF            | Direct + 1    | +1         | 2                    |
| YOU           | Direct + 1    | 0          | 1                    |
| IS            | Direct + 1    | 0          | 1                    |
| TO            | Reflected + 0 | 0          | 0                    |
| BE            | Reflected + 0 | 0          | 0                    |

At **TO**, the running sum reaches exactly 7. The mode switches to `Reflected + 0` for the transition from **TO** to **BE**. Both **BE** and **FREE** have phase 0, so the sum stays at 7 throughout **TO BE FREE**.

### Where the agreement ends

The same formula matches **38 of 38** recorded phase transitions on the square and **7 of 7** on the rectangle. The [replay](#python-checks) uses the same code for both.

A phase is a single number. A signature has three components. [Report 01](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/Start-reading-here/01-next-key-signature.md) assumes that the two outer components have the same value. On page 3, **J–I–T** has the signature `(+1, 0, 0)`. Its outer values differ, even though the rule predicts its phase correctly.

The phase rule therefore carries over to the recorded route on page 3, but the full signature table in Report 01 cannot be applied unchanged.

[Report 11 · Thresholds and cyclic phase modes](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/Start-reading-here/11-seven-thresholds-and-cyclic-phase-modes.md)

## Phase 2 and the GCD

In my notes, every key with phase 2 shares one numerical property. The greatest common divisor (GCD) of its three totients is 2.

$$
\gcd(\varphi(k_1),\varphi(k_2),\varphi(k_3))=2
$$

Here `(k₁, k₂, k₃)` denotes the derived key before rotation. The three totients in the formula are the ones I use to calculate the signature.

The key for **WEATHER** on the original map is **X–I–X**. Its totients are `(6, 4, 6)`, with a GCD of 2. Its signature is `(+1, 0, +1)`, which gives phase 2.

| Route     | Keys with GCD 2 | Evidence available                                                                   |
| :-------- | --------------: | :----------------------------------------------------------------------------------- |
| Pages 0–2 | **9/9**         | All nine sets of totients appear below and in the replay.                            |
| Page 3    | **2/2**         | My notes report the result for OF and YOU. The full node placements are unpublished. |
| Combined  | **11/11**       | This total includes both reported cases on page 3.                                   |

<details>
<summary><strong>All nine phase-2 keys on the 27 × 27 map</strong></summary>

| Block on pages 0–2 | Totients    | GCD  |
| :----------------- | :---------- | ---: |
| 02 — WEATHER       | (6, 4, 6)   | 2    |
| 07 — NOW THE       | (10, 4, 10) | 2    |
| 10 — THE           | (10, 4, 10) | 2    |
| 11 — END           | (10, 8, 10) | 2    |
| 13 — DEATH         | (10, 8, 10) | 2    |
| 16 — SOON          | (8, 2, 12)  | 2    |
| 33 — OF            | (20, 2, 4)  | 2    |
| 35 — GO            | (12, 2, 12) | 2    |
| 37 — AS            | (10, 16, 6) | 2    |

</details>

All three totients in each case are even, and they share no divisor greater than 2. I still do not know why this happens on both routes. It may help narrow the choice of a key, but it cannot identify one on its own. Phase 2 alone does not imply a GCD of 2.

## Earlier reports

I compared the rules in [reports 00–27](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/tree/main/Start-reading-here) with the seven transitions on page 3. The scores below come from my research notes.

| Matches   | Reports                                        | Count  |
| :-------: | :--------------------------------------------- | -----: |
| **7/7**   | 00, 01, 08, 11, 13, 14, 16, 17, 21, 22, 25, 26 | 12     |
| **6/7**   | 06, 15, 19, 20, 23, 27                         | 6      |
| 5/7       | 02, 09, 10, 12, 24                             | 5      |
| 3/7       | 03, 04, 05, 07                                 | 4      |
| 2/7       | 18                                             | 1      |
| **Total** |                                                | **28** |

Eighteen of the 28 reports matched at least six transitions. Another five matched five of the seven. I found that encouraging given the change from a square to a rectangle.

**These scores are preliminary.** I have yet to reproduce all 28 tests independently. For Report 01, I can account for the **7/7** score at the level of phase prediction only. The [outer signature values differ](#where-the-agreement-ends). I still need to document how I scored the other reports and publish the remaining node placements.

## Numerical links

I found these relationships during or after the reconstruction. The equalities are exact, but I had no advance prediction that they would hold. Their role in the design of the puzzle remains uncertain.

### The last word and the first key

My preferred ending for pages 0–2 is **DIE**. The first key on page 3, **E–OE–J**, has exactly the same index sum and GP sum as that word.

| Sequence        | Rune indices | Index sum | GP sum  |
| :-------------- | :----------- | --------: | ------: |
| DIE (pages 0–2) | 23, 10, 18   | **51**    | **187** |
| E–OE–J (page 3) | 18, 22, 11   | **51**    | **187** |

### The shared node and position 336

The three runes of **J–OE–T** occupy different positions on the two maps.

| Matrix  | J    | OE   | T    | Position sum |
| :------ | ---: | ---: | ---: | -----------: |
| 27 × 27 | 120  | 174  | 228  | 522          |
| 17 × 7  | 110  | 62   | 14   | 186          |

The difference between the two position sums is **522 − 186 = 336**. Position 336 is the center of **AE–J–EA**, the opening node on the original map.

### Three appearances of 164

The indices of the 23 plaintext runes in **THE THING I ASK OF YOU IS TO BE FREE** add up to 249. Applying Euler’s totient gives **φ(249) = 164**.

| Where 164 appears           | Quantity                                             |
| :-------------------------- | :--------------------------------------------------- |
| FREE on page 3              | Sum of the four positions, `17 + 33 + 49 + 65 = 164` |
| GO DO AS I ASK on pages 0–2 | Sum of the **ciphertext** indices                    |
| GO on pages 0–2             | Starting position of the block, cell `(7, 2)`        |

For **GO DO AS I ASK**, the *plaintext* indices add up to **128**. The distinction matters when comparing the two readings.

[View the original I ASK worksheet](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/plaintext-i-found/38-i-ask.md)

### The link to 3301

The 23 ciphertext positions on page 3 add up to 990. Rotating the map by 180° replaces each position `n` with `120 − n`, so the reflected positions add up to **23 × 120 − 990 = 1770**.

Euler’s totient gives **φ(1770) = 464**. This is also the GP sum of **GO DO AS I ASK** on the earlier route. The 464th prime is **3301**.

The opening node **E–OE–J** occupies positions 116, 113, and 110. Their sum is 339. Applying the totient to 339 and 464 gives the same result.

**φ(339) = φ(464) = 224**

### The GP sum of the sentence

The proposed sentence on page 3 has a GP sum of **897**. That is the product of the number of blocks on the earlier route and the number of plaintext runes in the new sentence.

**39 × 23 = 897**

<details>
<summary><strong>Rune counts, index sums, and GP sums by block</strong></summary>

| Block       | Runes          | Index sum | GP sum  |
| :---------- | :------------- | --------: | ------: |
| THE         | TH E           | 20        | 72      |
| THING I ASK | TH ING I A S K | 77        | 278     |
| OF          | O F            | 3         | 9       |
| YOU         | Y O U          | 30        | 113     |
| IS          | I S            | 25        | 84      |
| TO          | T O            | 19        | 66      |
| BE          | B E            | 35        | 128     |
| FREE        | F R E E        | 40        | 147     |
| **Total**   | **23 runes**   | **249**   | **897** |

</details>

## Python checks

The examples below require Python and SymPy (`pip install sympy`). They use the recorded positions and values as input. They replay the phase sequences and check the arithmetic without searching for a route.

<details>
<summary><strong>Replay both phase sequences and check the nine phase-2 cases on pages 0–2</strong></summary>

```python
from math import gcd
from sympy import mobius as mu

# Pages 0–2: (ciphertext positions, totients of the derived key).
# Transcribed from the 39 block worksheets in the previous repository.
old_route = [
    ([349, 350, 351, 352, 353, 354, 355], (20, 4, 12)),  # 01-as-i-go-the
    ([365, 366, 367, 368, 369], (6, 4, 6)),  # 02-weather
    ([370, 343, 316, 289, 262], (4, 12, 4)),  # 03-turns
    ([358, 331, 304, 277], (4, 1, 4)),  # 04-cold
    ([694, 693, 692, 691], (12, 8, 12)),  # 05-i-may
    ([502, 475, 448], (6, 2, 6)),  # 06-cry
    ([286, 314, 342, 370, 398], (10, 4, 10)),  # 07-now-the
    ([398, 424, 450], (8, 1, 8)),  # 08-idea
    ([474, 475], (10, 10, 10)),  # 09-of
    ([503, 502], (10, 4, 10)),  # 10-the
    ([509, 536, 563], (10, 8, 10)),  # 11-end
    ([549, 550], (4, 1, 4)),  # 12-is
    ([678, 677, 676], (10, 8, 10)),  # 13-death
    ([664, 690, 716], (12, 4, 12)),  # 14-see
    ([720, 692, 664], (12, 1, 12)),  # 15-YOU
    ([664, 665, 666, 667], (8, 2, 12)),  # 16-soon
    ([673, 674, 675], (18, 6, 18)),  # 17-then
    ([588, 560], (6, 6, 6)),  # 18-the
    ([544, 517, 490], (1, 2, 1)),  # 19-key
    ([466, 492], (6, 2, 6)),  # 20-is
    ([232, 206], (6, 6, 6)),  # 21-to
    ([236, 237], (1, 1, 1)),  # 22-go
    ([320, 319], (22, 2, 22)),  # 23-to
    ([235, 234], (8, 6, 8)),  # 24-the
    ([375, 401, 427], (6, 2, 22)),  # 25-east
    ([147, 175], (4, 4, 4)),  # 26-of
    ([525, 526], (10, 1, 1)),  # 27-the
    ([497, 471, 445, 419, 393, 367, 341], (4, 6, 4)),  # 28-map-life
    ([470, 471, 472], (8, 4, 20)),  # 29-may
    ([660, 686], (12, 8, 4)),  # 30-be
    ([281, 282], (12, 8, 4)),  # 31-the
    ([253, 279, 305], (1, 2, 10)),  # 32-death
    ([315, 314], (20, 2, 4)),  # 33-of
    ([146, 147, 148], (4, 1, 4)),  # 34-you
    ([164, 190], (12, 2, 12)),  # 35-go
    ([703, 704], (4, 8, 20)),  # 36-do
    ([569, 568], (10, 16, 6)),  # 37-as
    ([125, 152, 179, 206], (8, 18, 12)),  # 38-i-ask
    ([76, 104, 132], (4, 22, 18)),  # 39-DIE
]

new_positions = [
    [1, 2], [3, 4, 5, 6, 7, 8], [74, 75],
    [68, 84, 100], [70, 87], [54, 55],
    [61, 62], [17, 33, 49, 65],
]

old_positions = [positions for positions, _ in old_route]
old_phases = [int(sum(mu(t) for t in ts) % 3) for _, ts in old_route]
new_phases = [0, 1, 2, 2, 1, 1, 0, 0]


def replay(N, blocks, expected):
    S = expected[0]
    actual = [S]
    for positions in blocks[:-1]:
        q = (S // 7) % 4
        b = 1 - q % 2
        p = int((b + sum(
            mu(N + 1 - n if q in (1, 2) else n)
            for n in positions
        )) % 3)
        assert not (S % 7 == 6 and p == 2)
        S += p
        actual.append(p)
    assert actual == expected
    print(f"{N} cells: {len(actual)-1}/{len(expected)-1} phase matches; S={S}")


replay(729, old_positions, old_phases)
replay(119, new_positions, new_phases)
phase2 = [ts for (_, ts), p in zip(old_route, old_phases) if p == 2]
assert len(phase2) == 9 and all(gcd(*ts) == 2 for ts in phase2)
print("Old phase-2 GCD: 9/9")
```

**Expected output**

```text
729 cells: 38/38 phase matches; S=33
119 cells: 7/7 phase matches; S=7
Old phase-2 GCD: 9/9
```

</details>

<details>
<summary><strong>Check the numerical relationships between the two maps</strong></summary>

```python
from sympy import totient as phi, prime
from math import gcd

alphabet = 'F U TH O R C G W H N I J EO P X S T B E M L NG OE D A AE Y IA EA'.split()

def indices(runes):
    return [alphabet.index(r) for r in runes.split()]

def gp(runes):
    return sum(prime(i + 1) for i in indices(runes))

sentence = 'TH E TH NG I A S C O F Y O U I S T O B E F R E E'
old_phrase = 'G O D O A S I A S C'

assert gp('EO X I') == 119 == 17 * 7
assert sum(indices('D I E')) == sum(indices('E OE J')) == 51
assert gp('D I E') == gp('E OE J') == 187
assert sum([120, 174, 228]) - sum([110, 62, 14]) == 336
assert 27 * (13 - 1) + 12 == 336
assert len(indices(sentence)) == 23
assert sum(indices(sentence)) == 249
assert phi(249) == sum([17, 33, 49, 65]) == 164
assert gp(sentence) == 897 == 39 * 23
assert gp(old_phrase) == 464
assert sum(indices(old_phrase)) == 128

positions = [1, 2, 3, 4, 5, 6, 7, 8, 74, 75, 68, 84, 100,
             70, 87, 54, 55, 61, 62, 17, 33, 49, 65]
assert sum(positions) == 990
assert sum(120 - n for n in positions) == 1770
assert phi(1770) == 464 and prime(464) == 3301
assert phi(116 + 113 + 110) == phi(464) == 224
assert gcd(gcd(int(phi(14)), int(phi(10))), int(phi(14))) == 2

assert [(c-k)%29 for c,k in zip([20,11],[18,22])] == [2,18]
assert [(c-k)%29 for c,k in zip([12,8,21,5,2,16],[10,16,11]*2)] == [2,21,10,24,15,5]
print('All listed arithmetic checks passed.')
```

</details>

The page 3 positions come from the highlighted route diagram in my notes. The replay compares predicted phases with the phases I recorded. Without the full keys for the six blocks after **THING I ASK**, the replay cannot independently verify all eight decryptions.

## Interpretation and open questions

### What the speaker asks

My proposed reading of pages 0–2 ends with these lines.

> Life may be the death of you.<br>
> Go, do as I ask.<br>
> Die.

The word *ask* returns in my proposed opening for page 3.

> The thing I ask of you is to be free.

On a first reading, “Die” seems to be the answer to “Go, do as I ask.” The next sentence makes me pause. If the speaker is asking the reader to be free, could “Die” have a figurative meaning? The numerical links between the passages are another reason I find this continuation compelling.

I wonder whether the opening passages are meant to teach the reader how the map works. Familiar phrases and references to the text’s own numerical properties could help a reader recognize the geometric rules. Later passages might then contain something a search for English words would miss, such as a URL or another exact string of characters. Perhaps the authors had future readers in mind. Their intentions remain an open question.

### What remains open

My central question is whether the next node and ciphertext segment can be identified without first choosing the words I hope to read.

I still need to document the remaining nodes on page 3, explain the discrepancies in the report scores, and check the two outstanding GCD cases. I plan to test the rules on the rest of page 3 and pages 4–7, recording my predictions in advance.

I have yet to find another opening that brings together the same geometric, numerical, and linguistic patterns. Other readings may still be possible. Independent checks, alternative routes, and constructive criticism are welcome.

---

Research by [2retooz270703](https://github.com/2retooz270703) · [Earlier work on the 27 × 27 map](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption)
