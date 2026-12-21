# Liber Primus LP2 — Pages 3–7

**Geometric decryption · Three-rune nodes · Euler's totient · Möbius phase prediction**

This repository continues my [research on pages 0–2](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption). My aim is to determine whether the geometric decryption method developed for the 27×27 matrix can be transferred to the subsequent pages of Liber Primus.

The first result is a proposed opening sentence on page 3, reconstructed using a 17×7 matrix and the same phase-prediction mechanism.

| | Pages 0–2 | Page 3 |
| :--- | ---: | ---: |
| Matrix (columns × rows) | 27×27 | 17×7 |
| Matrix cells | 729 | 119 |
| Reconstructed blocks | 39 | 8 |
| Phase predictions matching the recorded route | **38/38** | **7/7** |
| Phase-2 keys with totient GCD = 2 | 9/9 | 2/2 (reported) |

## Proposed plaintext

### Page 3

<p align="center">
  <strong>
    The thing I ask of you is to be free.
  </strong>
</p>

<p align="center"><sub>8 blocks · 23 runes · Proposed opening sentence</sub></p>

Spaces, punctuation and capitalization are editorial. This is a candidate reading of the opening of page 3, not a complete decryption of pages 3–7.

---

## Read this to understand the idea in just one minute

My hypothesis is that the ciphertext and its keys are hidden in the same place: a two-dimensional map. Three equally spaced runes form a key. Euler's totient can transform its center, the Möbius function determines the rotation of the derived key, and subtraction modulo 29 produces the plaintext.

In my previous reconstruction, the text contains the instruction **THE KEY IS TO GO TO THE EAST OF THE MAP**. Following this instruction reveals a particular three-rune node, **J–OE–T**, in the 27×27 matrix. The same node reappears in a 17×7 matrix made from the 119 runes of page 3, where it is connected to the opening key **E–OE–J**.

The most interesting result is that the same compact phase formula reproduces all 38 transitions in the previous route and all seven transitions in the new route. I also found a series of numerical relationships connecting the previous plaintext, the new matrix, the two opening keys and the number 3301.

The phase rule constrains the next key's rotation; it does not yet uniquely determine the next node or ciphertext segment. Solving that remaining problem is the main purpose of this repository.

## Contents

- [1. From the MAP to page 3](#1-from-the-map-to-page-3)
- [2. The opening geometry](#2-the-opening-geometry)
- [3. How the first two blocks are decrypted](#3-how-the-first-two-blocks-are-decrypted)
- [4. One phase algorithm for both matrices](#4-one-phase-algorithm-for-both-matrices)
- [5. The phase-2 GCD property](#5-the-phase-2-gcd-property)
- [6. Transferring the original reports](#6-transferring-the-original-reports)
- [7. Numerical relationships between the two routes](#7-numerical-relationships-between-the-two-routes)
- [8. Reproducible checks](#8-reproducible-checks)
- [9. What this may mean](#9-what-this-may-mean)

---

## 1. From the MAP to page 3

### 1.1. Why a 17×7 matrix?

In the previous route, the word MAP belongs to the block MAP LIFE, decrypted using **EO–X–I**. The Gematria Primus (GP) sum of this key is:

<p align="center"><strong>41 + 47 + 31 = 119 = 17 × 7</strong></p>

Page 3 contains exactly 119 runes when separators are excluded. I preserve their original order and arrange them into seven rows of 17 columns.

Two additional observations connect the matrices: the previous route contains 118 plaintext runes, and position 119 in the old matrix contains J, the first rune of the J–OE–T node. The new matrix contains 119 cells.

### 1.2. Following the instruction east of MAP

> THE KEY IS TO GO TO THE EAST OF THE MAP.

The MAP node is centered on X at `(16,9)` in the old matrix. Moving three cells east and nine cells north leads to OE at `(7,12)`. A vertical radius of two cells gives the node J–OE–T.

| Geometric step | Value |
| :--- | :--- |
| East | 3 cells |
| North | 3² = 9 cells |
| Radius | φ(3) = 2 cells |

```text
                  Column 9      Column 12
Row  5                              J
                                    │
Row  7                             OE
                                    │
Row  9                              T
                                    ↑
                                    │  9 cells north
                                    │
Row 15                EO            T
Row 16                 X ─── 3 ───► O
Row 17                 I            A
                      MAP
```

The center of J–OE–T lies in column 12, just like the original opening key AE–J–EA, whose center is `(13,12)`, absolute position 336. The two centers are six rows apart.

[Original MAP LIFE block](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/plaintext-i-found/28-map-life.md)

---

## 2. The opening geometry

### 2.1. The page 3 map

Coordinates are 1-based `(row, column)`. The absolute position is `n = 17(r − 1) + c`. The 180° reflected position is `120 − n`.

<details>
<summary>View the complete 17×7 rune matrix</summary>

```text
     01    02    03    04    05    06    07    08    09    10    11    12    13    14    15    16    17
01   L     J     EO    H     NG    C/K   TH    T     AE    J     T     X     H     T     U/V   OE    S/Z
02   P     R     G     Y     N     A     G     EO    NG    N     W     F     Y     N     B     EA    IA/IO
03   P     N     Y     A     S/Z   M     B     IA/IO EA    IA/IO I     O     B     R     N     L     EA
04   R     L     L     E     B     W     N     H     M     F     OE    B     NG    R     A     IA/IO G
05   OE    EO    T     M     X     D     EO    M     Y     H     EA    I     L     S/Z   N     W     C/K
06   F     P     M     P     L     EA    S/Z   TH    F     OE    IA/IO TH    E     Y     C/K   J     L
07   C/K   IA/IO M     B     D     C/K   EO    J     I     T     OE    D     EA    E     IA/IO N     T
```

</details>

### 2.2. Two connected nodes

J–OE–T reappears as a diagonal node in the new matrix. It shares its J cell with a horizontal node, E–OE–J. Both have OE at the center and a radius of three grid steps.

| Node | First rune | Center | Last rune | Radius |
| :--- | :--- | :--- | :--- | ---: |
| E–OE–J | E (7,14) · 116 | OE (7,11) · 113 | J (7,8) · 110 | 3 |
| J–OE–T | J (7,8) · 110 | OE (4,11) · 62 | T (1,14) · 14 | 3 |

```text
                 8   9  10  11  12  13  14  ← column
        Row 1                            T
                                        ╱
        Row 2                        ·
                                    ╱
        Row 3                    ·
                                ╱
        Row 4                OE
                            ╱
        Row 5            ·
                        ╱
        Row 6        ·
                    ╱
        Row 7    J   I   T  OE   D  EA   E
                 └───────────┴───────────┘
                   E–OE–J (right to left)
```

The adjacent cells 110–112 contain **J–I–T**, exactly the derived form of the diagonal node after applying Euler's totient to OE:

`J–OE–T → J–I–T`, because `φ(22) = 10`.

The radius of three, the common J, the two OE centers and the nearby transformed key are what led me to investigate this area as an entry point.

---

## 3. How the first two blocks are decrypted

### 3.1. The arithmetic

The 29 runes have indices 0–28 and corresponding prime values (GP). Indices are used for decryption; GP values are used for numerical relationships. Neither is the same as a cell's absolute position.

For a three-rune source `(a,b,c)`, the center can be replaced by `φ(b)` or left unchanged. For the resulting positive derived indices `(k₁,k₂,k₃)`:

$$
\sigma=(\mu(\varphi(k_1)),\mu(\varphi(k_2)),\mu(\varphi(k_3)))
$$

$$
p=(\sigma_1+\sigma_2+\sigma_3)\bmod 3
$$

Rotate the derived key left by `p` positions, repeat it over the selected ciphertext, then subtract modulo 29: `P = (C − K) mod 29`.

<details>
<summary>Rune alphabet and mathematical functions</summary>

| Rune | Index | GP | Rune | Index | GP |
| :---: | ---: | ---: | :---: | ---: | ---: |
| F | 0 | 2 | S/Z | 15 | 53 |
| U/V | 1 | 3 | T | 16 | 59 |
| TH | 2 | 5 | B | 17 | 61 |
| O | 3 | 7 | E | 18 | 67 |
| R | 4 | 11 | M | 19 | 71 |
| C/K | 5 | 13 | L | 20 | 73 |
| G | 6 | 17 | NG/ING | 21 | 79 |
| W | 7 | 19 | OE | 22 | 83 |
| H | 8 | 23 | D | 23 | 89 |
| N | 9 | 29 | A | 24 | 97 |
| I | 10 | 31 | AE | 25 | 101 |
| J | 11 | 37 | Y | 26 | 103 |
| EO | 12 | 41 | IA/IO | 27 | 107 |
| P | 13 | 43 | EA | 28 | 109 |
| X | 14 | 47 | | | |

- `φ(n)` is Euler's totient: the number of positive integers up to n coprime to n.
- `μ(n)` is the Möbius function: 0 if a squared prime divides n, otherwise +1 or −1 according to whether the number of distinct prime factors is even or odd. `μ(1) = +1`.

See the [original decryption method](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/Start-reading-here/00-decryption-method.md).

</details>

### 3.2. THE — positions 1–2

The horizontal node **E–OE–J** is used directly. Its indices are `(18,22,11)`, giving totients `(6,10,10)`, signature `(+1,+1,+1)` and phase **0**.

| Position | Ciphertext index | Key index | Plaintext index | Rune |
| ---: | ---: | ---: | ---: | :--- |
| 1 | L = 20 | E = 18 | 2 | TH |
| 2 | J = 11 | OE = 22 | 18 | E |

**TH · E → THE**

### 3.3. THING I ASK — positions 3–8

The diagonal source **J–OE–T** is transformed into **J–I–T**. The derived indices `(11,10,16)` give totients `(10,4,8)` and signature `(+1,0,0)`. Its phase is **1**, so the aligned key is **I–T–J**.

| Position | Ciphertext index | Key index | Plaintext index | Rune |
| ---: | ---: | ---: | ---: | :--- |
| 3 | EO = 12 | I = 10 | 2 | TH |
| 4 | H = 8 | T = 16 | 21 | ING |
| 5 | NG = 21 | J = 11 | 10 | I |
| 6 | C/K = 5 | I = 10 | 24 | A |
| 7 | TH = 2 | T = 16 | 15 | S |
| 8 | T = 16 | J = 11 | 5 | K |

**TH · ING · I · A · S · K → THING I ASK**

The first eight cells therefore give THE THING I ASK. More importantly, the transition from the first key's phase 0 to the second key's phase 1 is reproduced by the old phase algorithm.

---

## 4. One phase algorithm for both matrices

### 4.1. The four-mode cycle

Let `S` be the accumulated sum of phases through the current block. The opening phase is 0 in both routes. Every seven phase units select the next mode; the complete schedule repeats every 28 units.

| Mode `q` | `S mod 28` | Position used | Offset `b` |
| ---: | :--- | :--- | ---: |
| 0 | 0–6 | Direct: `n` | 1 |
| 1 | 7–13 | Reflected: `N + 1 − n` | 0 |
| 2 | 14–20 | Reflected: `N + 1 − n` | 1 |
| 3 | 21–27 | Direct: `n` | 0 |

```text
Direct/+1 → Reflected/+0 → Reflected/+1 → Direct/+0 → repeat
```

Here reflection is a 180° rotation of the entire matrix. For pages 0–2, `N = 729`; for page 3, `N = 119`. The phase rule uses only the total number of cells, not the shape of the matrix.

### 4.2. Simplified formula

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

| Variable | Meaning |
| :--- | :--- |
| `S` | Cumulative phase sum through the current block; updated with the predicted next phase |
| `q` | Current mode (0–3) |
| `b` | Additive offset (0 or 1) |
| `N` | Total number of cells |
| `blocks` | Ciphertext position lists for blocks with known outgoing transitions |
| `positions` | Absolute 1-based positions of the current ciphertext block |
| `n` | One position in that block |
| `mu()` | Möbius function |
| `p` | Predicted phase of the next block (0, 1 or 2) |

The original no-skipping constraint is separate: a phase update must not jump strictly across a multiple of seven (`6 → 8`, for example). The compact formula forecasts a phase; it does not itself enforce every decoder constraint.

### 4.3. The page 3 route

| Block | Ciphertext positions | Phase | S after block |
| :--- | :--- | ---: | ---: |
| THE | 1, 2 | 0 | 0 |
| THING I ASK | 3, 4, 5, 6, 7, 8 | 1 | 1 |
| OF | 74, 75 | 2 | 3 |
| YOU | 68, 84, 100 | 2 | 5 |
| IS | 70, 87 | 1 | 6 |
| TO | 54, 55 | 1 | **7** |
| BE | 61, 62 | 0 | **7** |
| FREE | 17, 33, 49, 65 | 0 | **7** |

The positions are listed as cell sets, not necessarily in decryption order. The phase formula is insensitive to their order.

| Current block | Mode | Möbius sum | Predicted next phase |
| :--- | :--- | ---: | ---: |
| THE | Direct/+1 | 0 | 1 |
| THING I ASK | Direct/+1 | −2 | 2 |
| OF | Direct/+1 | +1 | 2 |
| YOU | Direct/+1 | 0 | 1 |
| IS | Direct/+1 | 0 | 1 |
| TO | Reflected/+0 | 0 | 0 |
| BE | Reflected/+0 | 0 | 0 |

The sum reaches exactly **7** at TO, triggering Reflected/+0 for the outgoing transition. The phases of BE and FREE are both 0, so S remains 7 throughout **TO BE FREE**.

### 4.4. What transfers — and what remains unresolved

The same formula reproduces **38/38** recorded phase transitions in the old matrix and **7/7** in the new one. The replay in Section 8 checks both recorded sequences with identical code.

This is the phase component of the original algorithm, not automatically the full signature predictor. The old Report 01 also uses a shared outer signature value. The new derived J–I–T key has signature `(+1,0,0)`, whose outer components differ. Thus the original full signature table cannot be applied unchanged to that key, even though its phase is correctly predicted. This distinction is important when investigating how the method generalizes.

[Report 01 — Next key signature](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/Start-reading-here/01-next-key-signature.md) · [Report 11 — Seven thresholds and cyclic modes](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/Start-reading-here/11-seven-thresholds-and-cyclic-phase-modes.md)

---

## 5. The phase-2 GCD property

While comparing both routes, I noticed that every recorded phase-2 key has the same greatest common divisor of its three totients:

$$
\gcd(\varphi(k_1),\varphi(k_2),\varphi(k_3))=2
$$

Here `(k₁,k₂,k₃)` denotes the derived key before its rotation. The three totients are the same numbers to which the Möbius function is applied when calculating the signature.

| Route | Phase-2 keys satisfying GCD = 2 |
| :--- | ---: |
| Pages 0–2 | **9/9** |
| Page 3 | **2/2** (reported for OF and YOU) |
| Combined | **11/11** (including the reported page 3 cases) |

For example, the old WEATHER key X–I–X has totients `(6,4,6)`, signature `(+1,0,+1)` and phase 2. Their GCD is exactly 2.

<details>
<summary>All nine phase-2 cases in the 27×27 route</summary>

| Old block | Totients | GCD |
| :--- | :--- | ---: |
| 02 — WEATHER | (6, 4, 6) | 2 |
| 07 — NOW THE | (10, 4, 10) | 2 |
| 10 — THE | (10, 4, 10) | 2 |
| 11 — END | (10, 8, 10) | 2 |
| 13 — DEATH | (10, 8, 10) | 2 |
| 16 — SOON | (8, 2, 12) | 2 |
| 33 — OF | (20, 2, 4) | 2 |
| 35 — GO | (12, 2, 12) | 2 |
| 37 — AS | (10, 16, 6) | 2 |

</details>

All three totients in these cases are even, with no common divisor greater than 2. I do not yet know why this property is shared across the two routes. It may be a useful additional filter for selecting the next key, but it is not sufficient to determine a key, nor is it a universal consequence of phase 2. The full source-node placements for OF and YOU still need to be published for independent verification of the two new cases.

---

## 6. Transferring the original reports

I tested the reports 00–27 from the original algorithm against the new route. The recorded report-level results are:

| Matches | Reports | Count |
| :---: | :--- | ---: |
| **7/7** | 00, 01, 08, 11, 13, 14, 16, 17, 21, 22, 25, 26 | 12 |
| **6/7** | 06, 15, 19, 20, 23, 27 | 6 |
| 5/7 | 02, 09, 10, 12, 24 | 5 |
| 3/7 | 03, 04, 05, 07 | 4 |
| 2/7 | 18 | 1 |
| **Total** | | **28** |

Eighteen reports match at least six of the seven transitions; five more match five. The remaining five require further investigation. The results are promising because the original constraints were developed for a square matrix, whereas page 3 is rectangular.

These are the preliminary report-level scores from my research notes, not an independently replayed set of 28 tests. In particular, the 7/7 score recorded for Report 01 must be interpreted cautiously: the phase prediction is reproduced, but the complete original signature rule has the discrepancy explained in Section 4.4. The exact definitions used in scoring the other reports and the remaining node placements must also be documented.

[Read the original reports 00–27](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/tree/main/Start-reading-here)

---

## 7. Numerical relationships between the two routes

The following relationships link the ending of pages 0–2, the beginning of page 3 and the geometry of the two matrices. Each equality uses a specified quantity: rune indices, GP prime values or absolute cell positions.

### 7.1. DIE and the first key of page 3

| Sequence | Rune indices | Index sum | GP sum |
| :--- | :--- | ---: | ---: |
| DIE (old final word) | 23, 10, 18 | **51** | **187** |
| E–OE–J (new first key) | 18, 22, 11 | **51** | **187** |

The last plaintext word of the old route and the first key of the new route agree in both numerical systems.

### 7.2. The shared J–OE–T node points back to the original opening key

| Matrix | J | OE | T | Position sum |
| :--- | ---: | ---: | ---: | ---: |
| 27×27 | 120 | 174 | 228 | 522 |
| 17×7 | 110 | 62 | 14 | 186 |

<p align="center"><strong>522 − 186 = 336</strong></p>

Position 336 is the center of AE–J–EA, the opening source of the previous matrix.

### 7.3. The number 164

The 23 plaintext rune indices of THE THING I ASK OF YOU IS TO BE FREE sum to 249.

<p align="center"><strong>φ(249) = 164 = 17 + 33 + 49 + 65</strong></p>

The four positions on the right belong to FREE. The same value 164 is the sum of the **ciphertext** indices corresponding to GO DO AS I ASK in the previous route, and the absolute starting position of GO at `(7,2)`.

```text
Index sum of page 3 plaintext = 249
                         │ φ
                         ▼
                        164 ── position sum of FREE
                         ├──── index sum of old GO DO AS I ASK ciphertext
                         └──── starting position of old GO
```

The old phrase's plaintext index sum is 128, not 164. [Original I ASK worksheet](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/plaintext-i-found/38-i-ask.md)

### 7.4. The chain 1770 → 464 → 224 and the number 3301

The 23 ciphertext positions of the new sentence sum to 990. Reflecting all 23 positions gives:

`23 × 120 − 990 = 1770`

<p align="center"><strong>φ(1770) = 464</strong></p>

The 464th prime is **3301**. The GP sum of the previous plaintext GO DO AS I ASK is also 464.

The opening E–OE–J node occupies positions 116, 113 and 110, whose sum is 339. Its totient equals the totient of 464:

<p align="center"><strong>φ(339) = φ(464) = 224</strong></p>

```text
Reflected page 3 ciphertext positions
                 1770
                   │ φ
                   ▼
                  464 ─── 464th prime = 3301
                   ├───── GP(GO DO AS I ASK)
                   │ φ
                   ▼
                  224 ◄── φ(339)
                             ▲
                      116 + 113 + 110
                       opening key
```

### 7.5. The GP value of the proposed sentence

<p align="center"><strong>897 = 39 × 23</strong></p>

897 is the GP sum of the new sentence, 39 is the number of blocks in the previous route, and 23 is the number of runes in the new sentence.

<details>
<summary>Plaintext rune counts and sums</summary>

| Block | Runes | Index sum | GP sum |
| :--- | :--- | ---: | ---: |
| THE | TH E | 20 | 72 |
| THING I ASK | TH ING I A S K | 77 | 278 |
| OF | O F | 3 | 9 |
| YOU | Y O U | 30 | 113 |
| IS | I S | 25 | 84 |
| TO | T O | 19 | 66 |
| BE | B E | 35 | 128 |
| FREE | F R E E | 40 | 147 |
| **Total** | **23 runes** | **249** | **897** |

</details>

These arithmetic equalities are exact. Their significance as intentional features of the cipher remains a hypothesis, especially because they were identified during or after the reconstruction rather than fixed as predictions beforehand.

---

## 8. Reproducible checks

The following self-contained checks require Python and SymPy (`pip install sympy`). They replay the phase formula on the recorded routes and verify the numerical equalities. They do not reconstruct the full routes from scratch.

<details>
<summary>Python — replay both phase sequences and the old phase-2 GCD cases</summary>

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

Expected output:

```text
729 cells: 38/38 phase matches; S=33
119 cells: 7/7 phase matches; S=7
Old phase-2 GCD: 9/9
```

</details>

<details>
<summary>Python — verify the cross-matrix numerical relationships</summary>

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

The page 3 cell sets come from the highlighted route diagram in my research notes. The complete derived-key sequence for its later six blocks is not included in those notes, so the phase replay uses the recorded phase sequence and is not an independent verification of all eight decryptions. The first two blocks are explicitly reproduced in Section 3.

---

## 9. What this may mean

The end of the previous candidate plaintext reads:

<p align="center">
  <strong>
    Life may be the death of you.<br>
    Go, do as I ask.<br>
    Die.
  </strong>
</p>

The proposed opening of page 3 continues it:

<p align="center"><strong>The thing I ask of you is to be free.</strong></p>

The new phrase may clarify the earlier instruction in a figurative sense. It also links numerically to the previous route, which is why I find this continuation particularly interesting.

My working hypothesis is that the initial plaintext serves as a tutorial for discovering the real algorithm. Recognizable phrases and totient-based self-references may help the reader gradually uncover the geometric rules. Once the algorithm is understood, later passages might contain information that cannot be discovered by searching for English words alone, such as URLs or other specific strings. Perhaps the book was intended to be understood by future readers. These are ideas to investigate, not established conclusions about its authors' intentions.

### Research status

The central unresolved problem is to determine the next key node and ciphertext segment without using a desired plaintext as a guide. I intend to document the remaining node placements on page 3, investigate the report discrepancies and the GCD property, and test the resulting rules prospectively on the rest of page 3 and pages 4–7.

I have not found an alternative opening with the same combination of geometric, numerical and linguistic relationships. Nevertheless, agreement with the recorded routes does not establish uniqueness or independent confirmation of the proposed plaintext.

**Previous research:** [Liber Primus — 27×27 Map, 3-Rune Nodes and Totient Decryption](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption)

Independent verification, alternative routes and constructive criticism are welcome.

---

Research by [2retooz270703](https://github.com/2retooz270703).
