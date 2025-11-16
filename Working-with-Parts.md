Cadova supports splitting a model into *named parts*, which appear as separate objects in the exported 3MF file. This is useful in several contexts:

- In *Cadova Viewer*, individual parts can be shown or hidden for focused inspection.
- In slicers like *PrusaSlicer* or *Bambu Studio*, different print settings (such as infill, speed, or supports) can be applied to each part independently.

## Using `.inPart(named:)`

To define a part, apply `.inPart(named:)` to any geometry:

```swift
Box(x: 20, y: 20, z: 5)
    .inPart(named: "base")
```

This registers the geometry as a **separate part** in the output model using the given name.

You can call `.inPart(named:)` multiple times with the **same part name** to group multiple shapes into a single part:

```swift
Box(x: 20, y: 20, z: 5)
    .inPart(named: "base")

Cylinder(radius: 5, height: 10)
    .translated(x: 10, y: 10)
    .inPart(named: "base")
```

In this example, both the box and the cylinder will be included in a single part named `base`.

## How It Works

Calling `.inPart(named:)` **detaches the geometry from the main model**. It does not return the original shape — instead, it returns an *empty geometry placeholder*. This means:

- The part will *not participate in subsequent modeling operations*
- You *cannot union, subtract, or modify* the part further after applying `.inPart(named:)`
- The geometry is extracted and stored in an out-of-band registry of named parts

This behavior is by design, ensuring that parts remain isolated and well-defined in the output. Note that using measurement methods *will* include separated parts by default. There are also a number of methods to work with parts, for operations such as modification and removal.

## Transform Propagation

Although parts are detached from the main geometry tree, they do *follow transformations* applied before or after `.inPart(named:)`:

```swift
Box(x: 20, y: 20, z: 5)
    .inPart(named: "cover")
    .translated(x: 10)
```

In this example:
- The box will be included in a part named `cover`
- The part will be placed at `x = 10` in the final model

Transforms are preserved. Further modeling operations are not applied.