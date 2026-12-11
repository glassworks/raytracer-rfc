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

This draft answers three questions: the colour of a ray that hits nothing (2.1), how a colour becomes a byte (2.3), and which ray goes through a pixel (2.5). Section 2.2 is for shadows and ambient. The other questions are still open.

### 2.1 A ray that hits nothing: the sky

- A ray that hits nothing MUST get the scene's `background` colour (part 01), exactly as written in the file.
- This holds for every ray that is given a colour: a ray from the camera, and a ray reflected by a polished surface.
- The sky is one flat colour. A renderer MUST NOT make it depend on the ray's direction: no gradient, no horizon line, no sun disc.
- Neither the sun nor `ambient` changes the sky. A renderer MUST NOT light it or shade it.
- A shadow ray that hits nothing means the point is lit. It gives no colour of its own.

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
