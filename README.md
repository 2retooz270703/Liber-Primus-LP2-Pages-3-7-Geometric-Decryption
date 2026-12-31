I applied the same decryption method to page 3.

The matrix on page 3 consists of 119 runes, which is exactly a 17×7 matrix.

If we take the first block as absolute positions 1, 2, then using the same phase prediction algorithm (the absolute cells of the current ciphertext block after rotation indicate the phase of the next key), as well as the same prediction of the next key’s axis, I was able to recover the following continuation:

THE THING I ASK OF YOU IS TO BE FREE.

Not only did I obtain meaningful English text using the old rules and predictions, but it also turned out to be semantically connected to the previous phrase GO DO AS I ASK DIE.

Moreover, it turned out to be connected to it numerologically as well:

### Why 17 columns and 7 rows?

The word **MAP** belongs to the [MAP LIFE block](https://github.com/2retooz270703/Liber-Primus-27x27-Map-3-Rune-Nodes-Totient-Decryption/blob/main/plaintext-i-found/28-map-life.md). The three runes of its key, **EO–X–I**, have Gematria Primus (GP) values of 41, 47, and 31.

**41 + 47 + 31 = 119 = 17 × 7**

That sum caught my attention because page 3 contains exactly 119 runes once the separators are removed. I kept the original reading order and laid out the runes in seven rows of 17.

My proposed reading of pages 0–2 is 118 runes long. I also noted a **J** at position 119 on the original map. The [node comparison](#the-shared-node-and-position-336) places the **J** of **J–OE–T** at position 120.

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

For **GO DO AS I ASK**, the *plaintext* indices add up to **128**.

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
