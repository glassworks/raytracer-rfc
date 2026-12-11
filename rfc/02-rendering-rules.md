# 2. Rendering rules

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

This draft answers: the colour of a ray that hits nothing (2.1), shadows, `ambient` and both sides of a triangle (2.2), how a colour becomes a byte (2.3), and which ray goes through a pixel (2.5). Mirrors (2.4) are still open.

### 2.1 A ray that hits nothing: the sky

- A ray that hits nothing MUST get the scene's `background` colour (part 01), exactly as written in the file.
- This holds for every ray that is given a colour: a ray from the camera, and a ray reflected by a polished surface.
- The sky is one flat colour. A renderer MUST NOT make it depend on the ray's direction: no gradient, no horizon line, no sun disc.
- Neither the sun nor `ambient` changes the sky. A renderer MUST NOT light it or shade it.
- A shadow ray that hits nothing means the point is lit. It gives no colour of its own.

### 2.2 Shadows, ambient and both sides of a triangle

P is the hit point, and D the direction of the ray that hit it. N is the unit normal at P, turned towards the ray: if N · D > 0, use −N. L = −normalise(sun.direction) is the unit vector from P towards the sun. `c` is the material's `colour` and `a` the scene's `ambient`.

1. Every surface is seen from both sides: N is always turned towards the ray, as above. A triangle looks the same whatever the order of its corners.
2. A worker MUST trace a shadow ray from P along L. Like every ray that starts on a surface, it MUST ignore hits with t ≤ 1e-4.
3. If the shadow ray hits any shape, P is in shadow. Every shape blocks the sun: a mirror too, and a triangle whichever way it faces. If the shadow ray hits nothing, P is lit.
4. The own colour of the hit MUST be:
   - lit: `c × (a + max(0, N · L))`
   - in shadow: `c × a`

   When the sun is behind the surface (N · L < 0), the point gets `c × a`, as in shadow.
5. The colour of the hit is its own colour, plus what it reflects if it is polished (mirrors, 2.4, still open). It becomes a byte as 2.3 says.

### 2.3 From colour to byte

A pixel's colour is three numbers, red, green and blue, that may be above 1 after lighting and reflections. Each one becomes a byte from 0 to 255 in this order:

1. **Clamp** it to the range 0 to 1: below 0 becomes 0, above 1 becomes 1.
2. **Scale** it: multiply by 255.
3. **Truncate** it: keep the whole part, and drop the fraction. Don't round.

```text
byte = floor(255 × min(max(c, 0), 1))
```

- A renderer MUST do these three steps in this order, separately for red, green and blue.
- A renderer MUST NOT apply gamma correction or any other curve. The PNG holds the bytes as computed.
- Clamping happens once, on the pixel's final colour. A renderer MUST NOT clamp the colours it adds up while computing that pixel.

### 2.5 From pixel to ray

Pixel (0, 0) is the top-left pixel of the image. `column` counts to the right and `row` counts down, both from 0. `width` and `height` are the scene's `image.width` and `image.height`, and `eye`, `screenCentre` and `screenWidth` come from its `camera` (part 01).

1. A renderer MUST trace exactly one ray from the camera per pixel, through the centre of the pixel. There is no antialiasing and nothing random.
2. The ray through pixel (column, row) MUST start at `eye`, with the unit vector `direction`:

   ```text
   forward   = normalise(screenCentre − eye)
   right     = normalise((0, 1, 0) × forward)
   screenUp  = forward × right

   pixelSize = screenWidth / width
   u         = (column + 0.5 − width / 2) × pixelSize
   v         = (height / 2 − row − 0.5) × pixelSize

   direction = normalise(screenCentre + u × right + v × screenUp − eye)
   ```

   The divisions are between real numbers, and `a × b` between vectors is the cross product, `(a.y b.z − a.z b.y, a.z b.x − a.x b.z, a.x b.y − a.y b.x)`.
3. `column`, `row`, `width` and `height` are always those of the whole image. When a worker renders only a part of it (part 04), it MUST NOT count from the corner of that part, nor use that part's size.

## Examples

The sky of the client's `set-1`, `background` `{ "r": 0.45, "g": 0.62, "b": 0.85 }`:

| | Red | Green | Blue |
|---|---|---|---|
| Colour | 0.45 | 0.62 | 0.85 |
| Clamped | 0.45 | 0.62 | 0.85 |
| × 255 | 114.75 | 158.1 | 216.75 |
| Byte | **114** | **158** | **216** |

Every sky pixel of the client's `set.png` and `test-scene.png` is `(114, 158, 216)`. Rounding would give `(115, 158, 217)`.

**The floor of the client's set** (`client/set-1/set.json`): colour 0.5, reflectivity 0.3, `ambient` 0.1, sun direction (1, −1.5, 0.8). N = (0, 1, 0), so N · L = 1.5 / √3.89 = 0.7605. The floor reflects the sky, so 0.3 × sky is added:

| | Own colour | + 0.3 × sky | Bytes | Pixels in set.png |
|---|---|---|---|---|
| Lit | 0.5 × (0.1 + 0.7605) = 0.4303 | (0.5653, 0.6163, 0.6853) | (144, 157, 174) | 364,685 |
| In shadow | 0.5 × 0.1 = 0.05 | (0.185, 0.236, 0.305) | (47, 60, 77) | 27,622 |

**Both sides.** The same triangle written with its corners (A, B, C) or (A, C, B) MUST give the same image.

A colour out of range, `(1.2, 0.5, -0.1)`:

| | Red | Green | Blue |
|---|---|---|---|
| Colour | 1.2 | 0.5 | -0.1 |
| Clamped | 1 | 0.5 | 0 |
| × 255 | 255 | 127.5 | 0 |
| Byte | **255** | **127** | **0** |

Rays of the client's `set-1`: 1920 × 1080, `eye` (0, 0, −1), `screenCentre` (0, 0, 0), `screenWidth` 1. So `forward` is (0, 0, 1), `right` is (1, 0, 0) and `screenUp` is (0, 1, 0). Before it is normalised, the direction is (u, v, 1):

| Column, row | u | v |
|---|---|---|
| 0, 0 | −0.499740 | 0.280990 |
| 1919, 1079 | 0.499740 | −0.280990 |
| 1368, 300 | 0.212760 | 0.124740 |

The last one is the top-left pixel of the red cube's front face. The face is 8 units from the eye, so the ray meets it at x = 8u = 1.702 and y = 8v = 0.998, just inside its corner (1.7, 1).

## Rationale

**The client's renders are the evidence.** We read the pixels of `client/set-1/set.png` and `client/test-scene.png`:

- Every sky pixel in both images is `(114, 158, 216)`: the same value from the top of the image to the horizon, and from left to right. The sky has no gradient and no lighting.
- `(114, 158, 216)` is the `background` times 255, truncated. Rounding would give `(115, 158, 217)`, and a gamma of 2.2 a much lighter `(177, 205, 236)`.
- Both images hold bytes of 255, on the polished teal ball, where the ball's colour and the sky it reflects add up to more than 1. So the client clamps before converting: values above 1 don't wrap round to small bytes.
- A lit point of the polished floor in `set.png` is `(144, 157, 174)`. With `colour × (ambient + n·l) + reflectivity × sky`, the values before conversion are 144.1, 157.1 and 174.7, and truncation gives exactly these three bytes. Section 2.2 states this formula, and checks it on the shadowed floor, `(47, 60, 77)`, too.

**Ambient: the client's render decides.** Three options were compared in issue #2:

| Option | Lit floor | Pixels in set.png |
|---|---|---|
| A. `a × c + (1 − a) × c × N · L` | (134, 147, 165) | 0 |
| B. `c × (a + N · L)` | (144, 157, 174) | 364,685 |
| C. No ambient: shadow is black | shadow (34, 47, 65) | 0 |

Only B gives the client's pixels.

**Every shape blocks the sun.** The client's README says "every object casts a shadow". A triangle that blocked the sun from one side only would make a mesh with its corners in the "wrong" order cast no shadow.

**Both sides of a triangle.** The corner order of an OBJ file isn't guaranteed (issues #1 and #2). Hiding the faces that point away from the camera would also need a second rule for shadow and reflected rays, where "facing the camera" means nothing (issue #23).

**t > 1e-4 rather than starting at P + εN** (issue #2): most groups already do it, and it is the same rule for shadow and reflected rays. L is a unit vector, so 1e-4 is a distance.

**A flat sky, not a gradient.** *Ray Tracing in One Weekend* blends white and blue by the ray's height. That looks better, but the client's images don't show it, and `background` is a single colour in the file. A gradient would also need new fields and new rules.

**Truncate, not round.** Rounding is a little more accurate on average, but every group's image must match the client's reference. Truncation is what the client does. It is also what a C++ cast to an integer does with a positive number.

**Clamp the final colour only.** Clamping each light or reflection on its own would darken bright mirrors. The 255 bytes on the client's teal ball show that the sum goes above 1 before clamping.

**Floating point.** Truncation makes a tiny error visible. With IEEE 754 doubles, `(0.1 + 0.7) × 255` gives `203.99999999999997`, truncated to 203, while `0.8 × 255` gives exactly 204 (example from Makhtar99, issue #2). Two renderers that add up the same colours in a different order can differ by 1 in a channel. Part 07's tolerance must allow a difference of 1 per channel.

**The centre of the pixel, and a left-handed `right`.** We predicted from the scene which pixels of `set.png` are sky, in columns 0 to 559 (sky, floor and mirror ball): 604,800 pixels.

| Rule | Pixels predicted wrong |
|---|---|
| Through the pixel's centre, as in 2.5 | 0 |
| Through its top-left corner | 270 |
| Through its bottom-right corner | 421 |

The centre also puts the cube's front face on columns 1368 to 1847 and rows 300 to 779: 230,400 pixels, exactly those that have its colour, `(116, 15, 12)`, in `set.png`. `forward × (0, 1, 0)` for `right` would mirror the image: the ball would be on the right (issue #2).

**One ray per pixel.** In `set.png`, row 539 of column 0 is exactly sky and row 540 exactly floor, with no mixed colour between. Several rays per pixel would look smoother, but wouldn't match the client's image, and random ones would differ from one worker to the next.

**The whole image's coordinates.** A worker that counted from the corner of its own tile would render the top-left of the image in every tile.
