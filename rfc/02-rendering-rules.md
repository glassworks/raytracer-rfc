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

This draft answers one question: how a polished surface reflects (2.1). P is the hit point, D the direction of the ray that hit it (not necessarily a unit vector), and N the unit normal at P. "Own colour" is the colour of the hit without any reflection, as the rules on shadows and `ambient` will define it.

### 2.1 Mirrors

1. `r` is the material's `reflectivity`, from 0 (matte) to 1 (perfect mirror).
2. A ray from the camera starts with `reflections` bounces left. A reflected ray has one bounce fewer than the ray that made it.
3. If `r > 0` and the ray has at least one bounce left, a worker MUST trace a reflected ray:
   - it starts at P, moved off the surface so that it doesn't hit it again (how is still open: see issue #2);
   - its direction is `R = D − 2 (D · N) N`;
   - it follows every rule of this part, like a ray from the camera.
4. The colour of the hit MUST then be: **own colour + r × colour of the reflected ray**. The two are added. The reflection does not replace part of the own colour, and is not tinted by the material's colour.
5. With no bounce left, or with r = 0, the colour of the hit MUST be its own colour only. No reflected ray is traced.
6. `reflections` therefore counts the bounces after the ray from the camera. With `reflections: 0`, no surface reflects anything.
7. A colour MUST keep values above 1 until it becomes a byte.

## Examples

**A polished floor reflecting the sky, in the client's set** (`client/set-1/set.json`). The floor has colour 0.5 and reflectivity 0.3, and the sky is (0.45, 0.62, 0.85). On a lit point of the floor, the own colour is (0.1 + 0.7605) × 0.5 = 0.4303. The reflected ray goes up and hits nothing, so it gets the sky:

| Step | Value |
|---|---|
| own colour | 0.4303 |
| plus 0.3 × (0.45, 0.62, 0.85) | (0.5653, 0.6163, 0.6853) |

The client's `set.png` has (144, 157, 174) there: these values × 255, truncated.

**Two mirrors facing each other.** A floor and a ceiling, both with reflectivity 0.5 and an own colour of 0.5. A ray going straight down onto the floor gets:

| `reflections` | Colour |
|---|---|
| 0 | 0.5 |
| 1 | 0.5 + 0.5 × 0.5 = 0.75 |
| 2 | 0.5 + 0.5 × 0.75 = 0.875 |
| 3 | 0.5 + 0.5 × 0.875 = 0.9375 |

## Rationale

**Mixing a reflection (2.1.4).** The set's README says only that the floor is polished: "everything shows in it, faintly". We compared three rules on the lit floor pixel above:

| Rule | Bytes |
|---|---|
| add: own + r × reflected | (144, 157, 174), the client's bytes |
| blend: (1 − r) × own + r × reflected (Scratchapixel) | (111, 124, 141) |
| tint: r × colour × reflected ("Metal", *Ray Tracing in One Weekend*) | far too dark |

Adding is the only rule that gives the client's picture. Its cost is that a colour can go above 1, so it must be clamped when it becomes a byte (2.1.7).

**What `reflections` counts (2.1.6).** The README says "how many times a ray may bounce off a polished surface". The ray from the camera has not bounced yet, so it is not counted. A ray that runs out keeps its own colour. Other options were black, which darkens every mirror at the last bounce, or the background colour, which would show sky inside closed rooms. This was agreed in issues #2 and #9.
