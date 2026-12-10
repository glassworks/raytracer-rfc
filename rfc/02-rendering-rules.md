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

This draft answers three questions: the colour of a ray that hits nothing (2.1), how a colour becomes a byte (2.3), and which ray goes through a pixel (2.4). Section 2.2 is for shadows and ambient. The other questions are still open.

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

### 2.4 From pixel to ray

Pixel (0, 0) is the top-left pixel of the image. The column grows to the right, the row grows downwards.

The camera of part 01 gives three unit vectors. Write `f = (fx, fy, fz)` for `forward`:

```text
forward  = normalise(screenCentre - eye)
right    = (fz, 0, -fx) / sqrt(fx² + fz²)
screenUp = (-fx × fy, fx² + fz², -fy × fz) / sqrt(fx² + fz²)
```

`right` is `normalise(up × forward)` and `screenUp` is `forward × right`, with `up = (0, 1, 0)`. They are written out in full so that nobody has to choose a hand for the cross product. `right` is level, and `screenUp` always has a positive `y`, as part 01 requires.

The ray of pixel (column, row) goes through the centre of that pixel on the screen:

```text
pixelSize   = screenWidth / image.width
u           = (column + 0.5 - image.width / 2) × pixelSize
v           = (image.height / 2 - row - 0.5) × pixelSize
pixelCentre = screenCentre + u × right + v × screenUp
origin      = eye
direction   = normalise(pixelCentre - eye)
```

- A renderer MUST trace exactly one ray from the camera for each pixel, through its centre, as above. It MUST NOT add rays at other points of the pixel (no anti-aliasing) or move them at random.
- The direction MUST be a unit vector.
- The divisions by 2 are on real numbers: `image.width / 2` is 960.0 for 1920, and 1.5 for 3. Integer division would move every ray by half a pixel when the size is odd.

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

The camera of the client's `set-1`: `eye` `(0, 0, -1)`, `screenCentre` `(0, 0, 0)`, `screenWidth` 1, image 1920 × 1080:

- `forward = (0, 0, 1)`, `right = (1, 0, 0)`, `screenUp = (0, 1, 0)`, `pixelSize = 1 / 1920`.
- Pixel (0, 0), top left: `u = (0.5 - 960) / 1920 = -0.499740`, `v = (540 - 0.5) / 1920 = 0.280990`. The ray starts at `(0, 0, -1)` with direction `(-0.433542, 0.243769, 0.867536)`.
- Pixel (1919, 1079), bottom right: direction `(0.433542, -0.243769, 0.867536)`.
- The screen's centre falls between four pixels, because 1920 and 1080 are even. Pixel (959, 539) has `u = -0.000260` and `v = 0.000260`.
- The centre of the mirror ball, `(-2.7, 0, 8)`, is 9 units in front of the eye, so it crosses the screen at `u = -2.7 / 9 = -0.3`: between columns 383 and 384, on the left of the image, as in `set.png`.

A camera that looks down, `forward = (0, -0.6, 0.8)`: `right = (0.8, 0, 0) / 0.8 = (1, 0, 0)` and `screenUp = (0, 0.64, 0.48) / 0.8 = (0, 0.8, 0.6)`. The top of the screen leans away from the eye.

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

**From pixel to ray: checked on the client's image.** In the top half of `set.png`, a ray that misses the mirror ball meets only sky. We traced the ray of each of those pixels with 2.4 and asked whether it hits the ball. Each pixel whose ray hits it is not sky, and each pixel whose ray misses it is sky: 0 pixels wrong on the ball's outline. The other choices:

| Option | Pixels wrong on the ball's outline |
|---|---|
| **2.4: `right = up × forward`, through the pixel's centre** | **0** |
| Through the pixel's top-left corner (no `+ 0.5`) | 174 |
| Through its bottom-right corner (`+ 1`) | 268 |
| `right = forward × up`: the image mirrored | 52,645 |

**One ray per pixel.** Several rays per pixel (anti-aliasing) give smoother edges, but every group would have to use the same points and the same average, and an edge pixel would get a blend of colours. The client's image has no blend there: no pixel just outside the outline takes any colour from the ball, as one ray through the centre gives.

**Components, not a cross product.** Part 01 calls the axes left-handed, and picturing a cross product with the wrong hand is an easy mistake. Writing the components out removes that doubt: for `set-1`, `right` is `(1, 0, 0)`, `+x`, which part 01 says is right.

The formula for `u` and `v` was proposed by @peughouia in issue #2.
