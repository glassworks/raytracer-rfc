# 1. Scene format

Status: Draft

## Questions this part must answer

- Every field: its type, its unit, required or optional, its default.
- Which way is up? Which way does the camera look?
- Colours: what range? What if a value is above 1?
- Materials: what does each field mean, and what values may it take?
- Meshes: which parts of OBJ must a reader accept, and what may it skip? How is the file found? What does `position` move?
- A field a reader doesn't know: ignore it, or refuse the file?
- How does a file say which version of the format it follows?

## Specification

### The file

- A scene file MUST be JSON, as defined by RFC 8259, encoded in UTF-8. Its top level MUST be an object.
- A reader MUST refuse a file in which a field appears twice in the same object. JSON libraries disagree on which copy they keep, and many keep one without a word: a reader MUST check for this itself if its library doesn't.
- Every number is read as an IEEE 754 double. A field defined below as an integer MUST hold a whole number.
- Distances are in *units*, the same unit everywhere in the file and in its models. A unit has no physical size.
- A field marked *required* MUST be present. A reader MUST refuse a file that misses a required field, or that holds a value of the wrong type or outside its range.
- "Refuse" means: the controller does not start the render, and it prints which field is wrong and why.

### Versions

- `version` is a string, `"MAJOR.MINOR"`. This part defines version `"1.0"`.
- `version` is optional. A file without it follows version `"1.0"`, so that the client's `set-1/set.json` stays valid.
- A reader MUST refuse a file whose major version it doesn't know.
- A reader MUST accept a file with a higher minor version of a major it knows. A minor version only adds optional fields.

### Unknown fields

- A reader MUST refuse a field it doesn't know, at any level. A misspelt field, such as `"verison"`, would otherwise be lost without a word.
- One exception: in a file whose minor version is higher than the reader knows, the reader MUST ignore a field it doesn't know, and SHOULD print a warning that names it. That is how a minor version adds optional fields.
- A reader MUST refuse an object whose `type` it doesn't know. Leaving out an object would give a wrong image without saying so.

### Axes

- The axes are fixed: `x` points right, `y` points up, `z` points away from the viewer, into the scene. They form a left-handed system.
- "Up" is always `+y`. The floor in `set-1` is the plane `y = -1`, facing `+y`.

### Vectors and colours

- A vector is an object `{ "x": number, "y": number, "z": number }`. All three fields are required.
- A colour is an object `{ "r": number, "g": number, "b": number }`. All three fields are required.
- Every colour component in a scene file MUST be between 0 and 1, inclusive. 0 is none of that colour, 1 is all of it. A reader MUST refuse a component below 0 or above 1. It MUST NOT clamp it.
- Colours computed while rendering may go above 1. Part 02 says how they become bytes.

### Top-level fields

| Field | Type | Required | Range | Meaning |
|---|---|---|---|---|
| `version` | string | no, default `"1.0"` | `"MAJOR.MINOR"` | The version of this format the file follows |
| `image` | object | yes | | The picture's size |
| `image.width` | integer | yes | ≥ 1 | Width, in pixels |
| `image.height` | integer | yes | ≥ 1 | Height, in pixels |
| `camera` | object | yes | | Where the camera stands and where it looks |
| `reflections` | integer | yes | ≥ 0 | How many times a ray may bounce off a polished surface. Part 02 says how they are counted |
| `ambient` | number | yes | 0 to 1 | How much of its colour a surface keeps where the sun doesn't reach it |
| `background` | colour | yes | | The colour of the sky (see below) |
| `sun` | object | yes | | The only light |
| `sun.direction` | vector | yes | not zero | The way the sunlight travels, from the sun towards the scene |
| `objects` | array | yes | may be empty | Everything in the scene, in any order |

### Camera

| Field | Type | Required | Range | Meaning |
|---|---|---|---|---|
| `eye` | vector | yes | | Where the camera's eye is |
| `screenCentre` | vector | yes | not equal to `eye` | The centre of the screen the camera looks through |
| `screenWidth` | number | yes | > 0 | The screen's width, in units |

- The camera looks from `eye` towards `screenCentre`.
- The screen is a rectangle centred on `screenCentre` and perpendicular to that direction. Its height is `screenWidth × image.height / image.width`, so pixels are square.
- The screen's horizontal edge is level: it is perpendicular to `y`. "Up" on the screen points towards `+y`.
- A reader MUST refuse a camera that looks straight up or straight down, when `screenCentre - eye` is parallel to `y`. There, "level" has no meaning.
- Part 02 says which ray goes through which pixel.

### Background: the sky

- `background` is the colour of the sky: one colour, for the whole sky.
- Part 02 says which rays get it, and how it becomes bytes.

### Sun

- `sun.direction` is the way the light travels, not the way to the sun. In `set-1`, `{ "x": 1, "y": -1.5, "z": 0.8 }` goes right, down and away from the camera. So the sun is up, on the left and behind the camera, and shadows fall to the right and away from the camera, as the client describes.
- `sun.direction` need not have length 1. A reader MUST normalise it.
- The format gives the sun no colour and no strength. Part 02 says how the sun lights a surface.

### Objects

Every object has these fields:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `type` | string | yes | `"sphere"`, `"plane"` or `"mesh"` |
| `name` | string | no | A name for people, to talk about the object. A reader MUST NOT give it any other meaning. Names SHOULD be unique in a file |
| `position` | vector | yes | Depends on `type`, see below |
| `material` | object | yes | How the surface looks |

```json
{
  "type": "sphere",
  "name": "mirror ball",
  "position": { "x": -2.7, "y": 0, "z": 8 },
  "material": { "colour": { "r": 0.1, "g": 0.6, "b": 0.6 }, "reflectivity": 0.8 }
}
```

#### Material

| Field | Type | Required | Range | Meaning |
|---|---|---|---|---|
| `colour` | colour | yes | | The surface's own colour |
| `reflectivity` | number | yes | 0 to 1 | 0: not polished at all. 1: a perfect mirror. Part 02 says how the surface's colour and the reflected colour mix |


#### Sphere

| Field | Type | Required | Range | Meaning |
|---|---|---|---|---|
| `position` | vector | yes | | The centre |
| `radius` | number | yes | > 0 | The radius, in units |


#### Plane

| Field | Type | Required | Range | Meaning |
|---|---|---|---|---|
| `position` | vector | yes | | Any point on the plane |
| `normal` | vector | yes | not zero | The way the plane faces. A reader MUST normalise it |

A plane has no edge: it goes on for ever.


#### Mesh

| Field | Type | Required | Meaning |
|---|---|---|---|
| `obj` | string | yes | The model's file, in OBJ format |
| `position` | vector | yes | Where the model's origin goes |

- `obj` is a relative path, with `/` between folders. It is resolved from the folder that holds the scene file. A reader MUST refuse an absolute path and a path with a `..` folder. A scene can only use models in its own folder or below it.
- The controller is the only program that opens the scene's files: part 04 sends the models to the workers. It MUST refuse a scene whose model it can't find or read, before it accepts any worker. A worker never looks for a model on its own disk.
- `position` moves the model and nothing else: every vertex of the model is placed at `position + vertex`. No rotation, no scale. A model is used as it was exported, in the scene's axes.
- The model's material is the scene's `material`. A reader MUST ignore the `.mtl` file.


#### What a reader takes from an OBJ file

| Line | What a reader does |
|---|---|
| `v x y z` | MUST read it: a vertex. A fourth number, if any, is ignored |
| `f` | MUST read it: a face. Only the vertex index is used, in every form: `i`, `i/t`, `i//n`, `i/t/n`. Indices start at 1. A negative index counts back from the last vertex read |
| `#`, empty line | Ignored |
| `vt`, `vn`, `o`, `g`, `s`, `mtllib`, `usemtl` | MUST be ignored |
| Any other line | SHOULD be ignored, with a warning |

- A face with more than 3 vertices is cut into triangles as a fan from its first vertex: `(1, 2, 3)`, `(1, 3, 4)`, and so on. The file's author MUST keep such faces flat and convex. The client's `cube.obj` has 6 faces of 4 vertices: 12 triangles.
- A face with fewer than 3 vertices, or an index that names no vertex, makes the reader refuse the file.
- Vertex normals (`vn`) are ignored, so every triangle is flat-shaded with its own normal, as in the client's renders. Part 02 says which way that normal points.

## Examples

The client's [`set-1/set.json`](../client/set-1/set.json) follows this format. It has no `version`, so it follows `"1.0"`.

The smallest valid scene: a sky, and nothing in it.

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
  "background": { "r": 0.45, "g": 0.62, "b": 0.85 },
  "sun": { "direction": { "x": 1, "y": -1.5, "z": 0.8 } },
  "objects": []
}
```

Every pixel of its image is the sky.

The same scene with one object of each type: a sphere, a plane and a mesh.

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
  "background": { "r": 0.45, "g": 0.62, "b": 0.85 },
  "sun": { "direction": { "x": 1, "y": -1.5, "z": 0.8 } },
  "objects": [
    {
      "type": "sphere",
      "name": "mirror ball",
      "position": { "x": -2.7, "y": 0, "z": 8 },
      "radius": 1,
      "material": { "colour": { "r": 0.1, "g": 0.6, "b": 0.6 }, "reflectivity": 0.8 }
    },
    {
      "type": "plane",
      "name": "floor",
      "position": { "x": 0, "y": -1, "z": 8 },
      "normal": { "x": 0, "y": 1, "z": 0 },
      "material": { "colour": { "r": 0.5, "g": 0.5, "b": 0.5 }, "reflectivity": 0.3 }
    },
    {
      "type": "mesh",
      "name": "red cube",
      "position": { "x": 2, "y": -1, "z": 8 },
      "obj": "models/cube.obj",
      "material": { "colour": { "r": 0.8, "g": 0.1, "b": 0.1 }, "reflectivity": 0 }
    }
  ]
}
```

Files a reader MUST refuse:

| Change to `set-1/set.json` | Why it is refused |
|---|---|
| `"background": { "r": 1.2, "g": 0.62, "b": 0.85 }` | A colour component above 1 |
| `"version": "2.0"` | An unknown major version |
| `{ "type": "cone", … }` in `objects` | An unknown object type |
| `"obj": "C:/models/monkey.obj"` | An absolute path |
| `"obj": "../models/monkey.obj"` | A path that leaves the scene's folder |
| `"radius": 0` | A radius must be above 0 |
| `"raduis": 1` added to the sphere | An unknown field in a `"1.0"` file |
| `"obj": "models/chair.obj"`, with no such file | The model can't be found: the controller refuses the scene |
| `"radius": 1` twice in the same sphere | A repeated field |

A file a version `"1.0"` reader MUST accept: `"version": "1.3"`, with a field `"fog": 0.2` at the top level. The minor version is higher than the reader knows, so it ignores `fog` and warns about it.

### JSON Schema

[`01-scene-format.schema.json`](01-scene-format.schema.json) describes version `"1.0"` in JSON Schema (draft 2020-12). A group MAY use it to check files. It is informative: where it and this text disagree, this text wins. It accepts the client's `set-1/set.json` and refuses every file in the table above except the missing model and the repeated field. It cannot check everything this part asks for: repeated fields, `screenCentre` equal to `eye`, a camera looking straight up or down, and whether the model file exists.

The schema checks version `"1.0"` only. A file with a higher minor version of major 1, such as the `"1.3"` file above, fails it. A reader MUST NOT refuse such a file because the schema fails on it.

## Rationale

**JSON.** The client already writes its scenes in JSON, and every C++ project can read it with a common library. YAML was considered: it is easier to write by hand, but its parsers differ more, and the client would have to change its files. A format of our own would mean writing and testing a parser in every group, for nothing.

**Refuse a colour above 1, don't clamp it.** A value above 1 in a file is almost always a mistake, such as `255` for "full". If one reader clamps and another refuses, the two images differ, and nobody is told. Refusing at the controller, before the render starts, makes the mistake visible at once.

**Refuse unknown fields, except from a newer minor version.** A typo such as `"verison"` or `"nmae"` would be ignored without a word if readers skipped unknown fields, and the scene would quietly change. Refusing them catches it before the render. A file from a newer minor version is the only case where an unknown field is expected, so only there is it ignored. An unknown object type is always refused: leaving it out changes the image.

**`version` optional.** The client's own file has none, and the client doesn't adapt. A missing `version` meaning `"1.0"` keeps that file valid.

**No other defaults.** Every field except `version` and `name` is required. A default is a hidden rule: one reader may forget it, and its image changes without a warning. The client's file gives every field anyway.

**One colour for the sky.** The client's renders show the sky as one flat colour, `(114, 158, 216)` in every sky pixel. Part 02 gives the evidence and the rules. This part only defines the field.

**Axes.** The client's camera is at `z = -1`, looks through `z = 0`, and the objects are at `z = 8`, so the camera looks towards `+z`. The mirror ball, at `x = -2.7`, is on the left of the client's render, so `+x` is right. The floor faces `+y`, so `+y` is up. As a check, these axes and the camera rule put the red cube on the same pixels as the client's render: counting rows and columns from 0, as part 02 does, its first red row is 300 and its last red column is 1847.

**A level screen, no `up` field.** The client's file has no `up` vector. A level screen is what a camera on a tripod does, and needs no new field. A later minor version can add an optional `up`.

**No `..` in model paths.** A scene is sent to the workers with its models. A `..` path could make a worker read a file outside the scene's folder. Keeping models in the scene's folder, or below it, also means the folder can be moved or copied as a whole.

**Faces cut as a fan.** A fan accepts any flat, convex face, whatever its number of corners, so a model exported with 5-corner faces still works. Refusing faces that are not 3 or 4 corners, as suggested in #1, was considered. Both give the same triangles on the client's models: `cube.obj` 12, `monkey.obj` 967, `sphere.obj` 80. A reader that refuses faces of 5 or more corners must change.

**Only translation for meshes.** The client's models are exported already turned the right way: `monkey.obj` says it was "turned half a turn about y, to face the camera". Rotation and scale would be new rules that the client hasn't asked for.
