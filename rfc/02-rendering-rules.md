# N. Title

Status: Draft

## Questions this part must answer

- Which ray goes through pixel (column, row)? Where is pixel (0, 0)?
- How does a polished surface mix its colour with what it reflects? What does `reflections` count, and what colour does a ray get when it runs out?
- Where does a reflected ray or a shadow ray start, so that it doesn't hit its own surface?
- When is a point in shadow: does a mirror block the sun too? What colour is a point in shadow, and what does `ambient` add where the sun shines?
- Is a triangle seen from both sides?
- What colour is a ray that hits nothing?
- From colour to byte: clamp, round, and in which order?

## Specification

The rules, with MUST, SHOULD and MAY.

### 2.2 Shadows and ambient

P is the hit point. N is the unit normal at P, turned towards the ray: if N · D > 0, use −N. L = −normalise(sun.direction) is the unit vector from P towards the sun. `c` is the material's `colour` and `a` the scene's `ambient`.

1. A worker MUST trace a shadow ray from P along L. Like every ray that starts on a surface, it MUST ignore hits with t ≤ 1e-4.
2. If the shadow ray hits any shape, mirrors included, P is in shadow. If it hits nothing, P is lit.
3. The own colour of the hit MUST be:
   - lit: `c × (a + max(0, N · L))`
   - in shadow: `c × a`
4. The own colour MUST NOT be clamped. Only the final pixel is.

## Examples

**The floor of the client's set** (`client/set-1/set.json`): colour 0.5, reflectivity 0.3, `ambient` 0.1, sun direction (1, −1.5, 0.8). N = (0, 1, 0), so N · L = 1.5 / √3.89 = 0.7605. With the reflected sky (2.1) added:

| | Own colour | + 0.3 × sky | Bytes | Pixels in set.png |
|---|---|---|---|---|
| Lit | 0.5 × (0.1 + 0.7605) = 0.4303 | (0.5653, 0.6163, 0.6853) | (144, 157, 174) | 364,685 |
| In shadow | 0.5 × 0.1 = 0.05 | (0.185, 0.236, 0.305) | (47, 60, 77) | 27,622 |

## Rationale

Why these choices, and what else was considered.

**Ambient: the client's render decides.** Three options were compared in issue #2:

| Option | Lit floor | Pixels in set.png |
|---|---|---|
| A. `a × c + (1 − a) × c × N · L` | (134, 147, 165) | 0 |
| B. `c × (a + N · L)` | (144, 157, 174) | 364,685 |
| C. No ambient: shadow is black | shadow (34, 47, 65) | 0 |

Only B gives the client's pixels.

**Every shape blocks the sun.** The client's README says "every object casts a shadow", and a single rule is simpler to test.

**t > 1e-4 rather than starting at P + εN** (issue #2): most groups already do it, and it is the same rule for shadow and reflected rays. L is a unit vector, so 1e-4 is a distance.
