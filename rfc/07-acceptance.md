
# 7. Acceptance

Status: Draft

## Questions this part must answer

- When is a result right? On what values do you compare, with what tolerance, over how much of a tile? Why not exact equality?
- The conformance suite: at least three scenes, with their expected images. How is an expected image made, and how do you know it's right?
- One comparison tool for everyone, so that every group checks the same way?

## Specification

### 7.1 What is compared

- An image is accepted or refused by comparing it with an *expected image* of the same scene: the client's render for set 1 and for the test scene, a conformance image (7.4) for every other scene.
- The comparison is on the bytes of the final PNG: red, green and blue, each from 0 to 255, as part 02 section 2.3 produces them. An alpha channel, if any, is ignored.
- A result (part 04) is right when its pixels pass in the image they are part of. The verdict is given on the whole image, put together by the controller: every pixel belongs to exactly one result, so a wrong result makes its part of the image fail (7.3).
- A controller is not required to check results while it renders. It doesn't have the expected image of an unknown scene.

### 7.2 Definitions

For one pixel, at the same column and row in both images:

- the pixel **differs** when at least one channel is not equal;
- the pixel **mismatches** when at least one channel differs by more than `T`.

Every mismatched pixel also differs.

The image is cut into **cells** of 32 × 32 pixels, starting from its top-left pixel, the first pixel of the PNG. Cells in the last column and the last row may be smaller: at 1920 × 1080, the last row of cells is 24 pixels high. A cell's share of mismatched pixels is counted over the pixels that cell actually has.

The cells are the tool's own, fixed grid. They don't depend on how the controller cut the image into tasks.

### 7.3 When an image passes

An image passes when all of these hold, in this order:

1. It is a PNG that can be decoded, 8 bits per channel.
2. It has the same width and height as the expected image. Otherwise it fails at once, and no pixel is compared.
3. At most `P_image` of all its pixels mismatch.
4. In every cell, at most `P_cell` of the cell's pixels mismatch.
5. At most `Q` of all its pixels differ.

A scene marked *exact* in the suite (7.4) uses `T = 0`, and every pixel MUST be equal: no pixel may differ.

The values:

| Limit       | Value                   | How it was chosen   |
| ----------- | ----------------------- | ------------------- |
| `T`       | **1** per channel | Part 02 section 2.3 |
| `P_image` | *to be measured*      | 7.5                 |
| `P_cell`  | *to be measured*      | 7.5                 |
| `Q`       | *to be measured*      | 7.5                 |

The tool (7.6) and this table MUST hold the same values. Where they disagree, this text wins, and the tool is fixed.

### 7.4 The conformance suite

The suite is in `conformance/`, one folder per scene. Each folder holds:

- `scene.json`, in the format of part 01, and the models it uses;
- `expected.png`, the expected image;
- `README.md`: what the scene tests, whether it is *exact*, and its **check pixels**: a few pixels with their column, row, expected bytes, and the computation, with the rules of part 02, that gives them.

| Scene         | What it tests                                                                            | Exact |
| ------------- | ---------------------------------------------------------------------------------------- | ----- |
| `flat`      | No objects, `background` `(0.5, 0.25, 0.75)`. Every pixel MUST be `(127, 63, 191)` | yes   |
| `shadow`    | One matte sphere on a matte plane, `reflections` 0: lighting, `ambient`, the shadow  | no    |
| `mirrors-0` | Two polished spheres facing each other, and the client's cube, `reflections` 0         | no    |
| `mirrors-1` | The same scene, `reflections` 1                                                        | no    |
| `set-1`     | The client's set 1, with the client's `set.png`                                        | no    |

The test scene of the evaluation is compared the same way, with the client's `test-scene.png`. It is not exact.

How an expected image is made, and how we know it is right:

1. The client's images are right by definition: `set.png` and `test-scene.png` are not made by us, and MUST NOT be changed.
2. `flat/expected.png` is written directly, one colour for every pixel. No renderer makes it.
3. Every other expected image is rendered by one group's renderer, then checked:
   - every check pixel in its `README.md` MUST be exactly equal in the image. The check pixels are computed by hand, not read from a render, and SHOULD include at least one pixel of each kind the scene tests: sky, lit surface, shadow, reflection;
   - the renders of at least two other groups MUST pass against it, under 7.3.
4. An expected image is added or changed only by a pull request that shows both checks. Agreement between groups alone is not enough: groups can share a mistake. The check pixels are the authority.

### 7.5 Measuring the limits

`P_image`, `P_cell` and `Q` are measured once, before version 1.0, and written in 7.3 and in the tool:

1. Take the renders of set 1 from at least three groups whose renderers pass `flat` exactly and match every check pixel of `shadow` and `mirrors-1`.
2. Run the tool on each one against `set.png`. It prints, for each, the share of pixels that mismatch, the worst cell's share, and the share of pixels that differ.
3. Each limit is the largest value seen, doubled, then rounded up to the next 0.1 %.

A renderer is never made to pass by raising a limit after it fails. A new measurement takes a pull request, with the tool's output for every render used.

### 7.6 The tool

One tool checks every image, for every group and for the client: `conformance/compare.mjs`.

- It runs with Node.js 20 or later, the same as the client's gateway, with no dependency outside Node itself, and no network.
- Usage: `node conformance/compare.mjs <expected.png> <image.png> [--exact]`.
- It prints, in this order:
  1. `size <width>x<height>`, or `size mismatch <expected> <actual>` and stops;
  2. for each of the three most frequent colours of the expected image: the colour, how many pixels have it there, and how many of those are exactly equal in the image;
  3. `differ <count> <share>`, `mismatch <count> <share>`, the largest difference seen in one channel, and the worst cell with its column, row and share;
  4. `PASS` or `FAIL`, and for a failure, the first rule of 7.3 that failed.
- Exit status: 0 for `PASS`, 1 for `FAIL`, 2 when a file can't be read or decoded.
- Shares are printed as percentages with three decimals.

A group MAY compare images with its own code, but only the tool's verdict counts.

## Examples

The `flat` scene, the smallest scene of part 01 with another sky:

```json
{
  "version": "1.0",
  "image": { "width": 320, "height": 180 },
  "camera": {
    "eye": { "x": 0, "y": 0, "z": -1 },
    "screenCentre": { "x": 0, "y": 0, "z": 0 },
    "screenWidth": 1
  },
  "reflections": 0,
  "ambient": 0.1,
  "background": { "r": 0.5, "g": 0.25, "b": 0.75 },
  "sun": { "direction": { "x": 1, "y": -1.5, "z": 0.8 } },
  "objects": []
}
```

|                     | Red           | Green        | Blue          |
| ------------------- | ------------- | ------------ | ------------- |
| × 255              | 127.5         | 63.75        | 191.25        |
| Truncated (part 02) | **127** | **63** | **191** |
| Rounded             | 128           | 64           | 191           |

A renderer that rounds is off by 1 on red and green, in every pixel. With `T = 1` it would pass. Here it fails: `flat` is exact.

Check pixels of `set-1`, read from `set.png` and computed with part 02:

| Column, row | Kind      | Bytes               |
| ----------- | --------- | ------------------- |
| 0, 0        | Sky       | `(114, 158, 216)` |
| 0, 1079     | Lit floor | `(144, 157, 174)` |

Output of the tool for a render of set 1. The colour counts are those of `set.png`; the other numbers are made up, to show the format:

```text
size 1920x1080
colour 114,158,216  expected 746194  equal 746194
colour 144,157,174  expected 364685  equal 364685
colour 116,15,12    expected 230400  equal 230400
differ 1532 0.074%
mismatch 212 0.010%
max channel difference 87
worst cell 58,9 3.418%
PASS
```

A render at 1280 × 720 prints `size mismatch 1920x1080 1280x720`, then `FAIL rule 2`, and compares no pixel.

## Rationale

**The client's images are the reference.** The client compares with its own renders, `set.png` and, at the evaluation, `test-scene.png`. A rule that our own images pass but the client's don't would be useless (issue #7).

**A tolerance, not exact equality.** Part 02 truncates, and truncation turns a tiny floating-point error into a whole byte: `(0.1 + 0.7) × 255` gives 203, `0.8 × 255` gives 204 (issue #2). Two correct renderers that add colours in a different order, or that are built by another compiler, can differ by 1. Along edges, a ray that grazes a triangle can hit it in one renderer and miss it in the other, so a few pixels can be wholly different. `T = 1` covers the first, `P_image` and `P_cell` the second.

**`T = 1`, not more.** Part 02 and issue #2 accepted a difference of 1, and nothing else gives a reason for more. A larger `T` would hide a wrong lighting formula: part 02's floor and the other formulas of issue #2 differ by much more than 1.

**But `T = 1` alone lets rounding pass.** Rounding and truncating differ by at most 1, so a renderer that rounds would pass on set 1 with no mismatch (issue #7, Warisaremou). Two rules catch it:

- the `flat` scene is exact. It has no intersections, so no edge and no floating-point excuse: `(0.5, 0.25, 0.75)` gives `(127, 63, 191)`, and rounding `(128, 64, 191)` (issue #7, estellekafechina). It costs one file, and needs no measurement;
- `Q` limits how many pixels may differ at all. A rounding renderer differs on more than half the pixels of set 1: on the sky, `(115, 158, 217)`, and on the lit floor, where blue is 174.7, which alone make 53.6 % of `set.png`. A correct one differs only where floating point lands on a boundary. `Q` also catches other small, systematic errors that `flat` can't see, such as a lighting formula off by a fraction of a byte.

**`P_cell` as well as `P_image`.** A tile left black, or rendered from the wrong rows, can be small next to a 1920 × 1080 image and still pass a limit on the whole image. A limit per cell catches it. The two limits are measured separately: mismatches gather along edges, so a correct render's worst cell has a much higher share than the whole image.

**Cells of the tool, not the controller's tasks.** A limit per task would make the verdict depend on how a controller cuts the image: the same pixels could pass with large tasks and fail with small ones (issue #7, berol24). 32 × 32 is small enough to catch one bad task of any reasonable size. Edge cells count over the pixels they have, so the last row of 24-pixel cells isn't treated more leniently than the others (issue #7, Warisaremou).

**Size first.** An image of the wrong size has a wrong camera or a wrong scene. Comparing its pixels would mean nothing, and could even pass when the corner pixels happen to be sky.

**The three most frequent colours, printed first.** Sky `(114, 158, 216)`, lit floor `(144, 157, 174)` and floor in shadow `(47, 60, 77)` cover 54.9 % of `set.png` (35.99 %, 17.59 % and 1.33 %), and they are large flat areas, away from edges. A renderer that gets them wrong has a mistake in part 02's rules, not in floating point. Printing their counts first tells a group where to look (issue #7, Mathis-brgs). They are information, not a rule: near an edge, a correct renderer can find sky where the expected image has floor. The tool takes the three most frequent colours, so it works for any scene without a list to keep.

**Expected images checked by hand.** If the expected images were simply the renders on which several groups agree, a mistake they share would become the rule (issue #7, berol24). Check pixels computed by hand from part 02 tie each image to the text. The other groups' renders then check the pixels nobody computed.

**Limits measured, then fixed.** Choosing `P` and `Q` before seeing a correct render would be a guess. Measuring them on renders that already pass the exact and hand-checked tests, then doubling them, leaves room for other compilers without letting a wrong renderer through. Fixing them before version 1.0 means no limit is raised for one group.

**One tool, in Node.js.** Several comparison scripts would disagree on edge cases: how cells are cut, how a share is rounded, how an alpha channel is read. The client's gateway already runs on Node.js, so the client already has it. Node.js can decode a PNG with its own `zlib`, so the tool needs no package and no network. A C++ tool was considered: every group can build it, but the client would have to build it too.

**Considered and not kept.**

- *Exact equality everywhere.* Correct renderers would fail, for reasons that have nothing to do with the rules.
- *A distance on the whole image, such as PSNR or a mean error.* One number hides where the error is: a missing tile and noise spread over the image can give the same value.
- *Comparing in floating point, before truncation.* The client's images are PNG bytes. The values before truncation are not in them.
