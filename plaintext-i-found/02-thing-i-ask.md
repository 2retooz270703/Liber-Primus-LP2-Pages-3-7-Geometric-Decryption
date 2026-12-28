# 02 · THING I ASK

LP2 · Page 3 · [Highlight this block](../3-live-map.html#block-02) · [All blocks](README.md)

The archived route has this horizontal key; J–OE–T is the alternative source of the same derived key.

**Ciphertext (reading order)**  3, 4, 5, 6, 7, 8  
**Source node (ordered)**  J–I–T  
**Center transformation**  None  
**Derived key**  J–I–T (11, 10, 16)  
**Aligned key**  I–T–J (10, 16, 11)  
**Totients**  (10, 4, 8), GCD 2  
**Signature**  (+1, 0, 0)  
**Phase**  1, S = 1  
**Radius**  1 grid steps

## Key locations

| Position | Row | Column | Rune | Index |
| ---: | ---: | ---: | :---: | ---: |
| [110](../3-live-map.html#cell-110) | 7 | 8 | J | 11 |
| [111](../3-live-map.html#cell-111) | 7 | 9 | I | 10 |
| [112](../3-live-map.html#cell-112) | 7 | 10 | T | 16 |

## Decryption

| Position | Row | Column | Cipher rune (C) | Key index (K) | (C − K) mod 29 | Plain rune |
| ---: | ---: | ---: | :---: | ---: | ---: | :---: |
| [3](../3-live-map.html#cell-3) | 1 | 3 | EO (12) | 10 | 2 | TH |
| [4](../3-live-map.html#cell-4) | 1 | 4 | H (8) | 16 | 21 | ING |
| [5](../3-live-map.html#cell-5) | 1 | 5 | NG (21) | 11 | 10 | I |
| [6](../3-live-map.html#cell-6) | 1 | 6 | C/K (5) | 10 | 24 | A |
| [7](../3-live-map.html#cell-7) | 1 | 7 | TH (2) | 16 | 15 | S |
| [8](../3-live-map.html#cell-8) | 1 | 8 | T (16) | 11 | 5 | K |

The alternate diagonal J–OE–T occupies positions 110, 62 and 14. Applying φ(22) = 10 yields J–I–T. However, the geometry audit matches the full report profile only with the horizontal J–I–T at 110, 111 and 112 as the physical node. The alternative diagonal is shown in green.

**Result**  THING I ASK

This is a conditional reconstruction of the proposed plaintext. The coordinates and arithmetic are reproducible under the tested rules.
