# Core Concepts in Cadova

To use Cadova effectively, it helps to understand how it models geometry, how you build and combine shapes, and how to think about units and dimensions. If you’re familiar with SwiftUI, you’ll find that Cadova shares a similar declarative and compositional style.

---

## Geometry: The Building Block

At the heart of Cadova is the `Geometry` protocol. This protocol is generic over a type called `Dimensionality`, which distinguishes between 2D and 3D geometries. Most of the time, though, you’ll interact with the type aliases:

- `Geometry2D` – for two-dimensional geometry
- `Geometry3D` – for three-dimensional geometry

When you create your own geometry types, you typically conform to either `Shape2D` or `Shape3D`, which conform to `Geometry`, and implement the `body` property:

```swift
struct MyThing: Shape3D {
    var body: any Geometry3D {
        // Your shape composition here
    }
}
```

Just like `View` in SwiftUI, a `Shape` is a lightweight value type that acts as a description of how geometry should be built. Instances can be composed, transformed, passed around, and reused.

---

## Composition and Transformation

Cadova models are typically constructed by combining and transforming simpler shapes. You’ll use methods like:

- `.adding { ... }`
- `.subtracting { ... }`
- `.intersecting { ... }`

…or their freestanding equivalents:

```swift
Union {
    shapeA
    shapeB
}

Intersection {
    shapeA
    shapeB
}
```

You can apply transformations to geometry:

- `.translated(x:y:)`, `.translated(x:y:z:)`
- `.rotated(x:y:z:)` (Euler angles)
- `.scaled(...)`
- `.transformed(...)`

Cadova includes a standard library of primitive shapes: `Circle`, `Rectangle`, `Sphere`, `Box`, `Cylinder`, and more.

To export your model, wrap it in a `Model`:

```swift
Model("myModel") {
    Cylinder(diameter: 5, height: 10)
        .adding { ... }
}
```

---

## Reuse and Abstraction

The recommended way to build reusable components is by defining new types that conform to `Shape2D` or `Shape3D`. This makes your geometry composable and clean:

```swift
struct Bracket: Shape3D {
    let size: Double

    var body: any Geometry3D {
        Box(x: size, y: size / 2, z: size / 4)
    }
}
```

However, this isn't always necessary. Because geometries are just values, it's often fine to use functions that return geometry, especially for small or parameterized components. The system is flexible — use whatever feels practical.

---

## 2D vs 3D Modeling

Cadova supports both 2D and 3D workflows. You can:

- Start in 2D (e.g. `Rectangle`, `Polygon`) and:
  - `.extruded(height:)` into 3D
  - `.revolve(in:)` around the Z axis, over a range of angles (e.g. `0°..<90°`)
  - `.swept(...)` along a 3D path

- Model directly in 3D using primitives like `Sphere`, `Box`, `Cylinder`

You can also convert 3D shapes into 2D via slicing or projection, but this is less common. The choice depends on your use case — both approaches are fully supported and can be combined as needed.

---

## Vectors and Positioning

Cadova uses `Vector2D` and `Vector3D` types to represent positions, sizes, and displacements in 2D and 3D space. These are used in many APIs, for example:

```swift
Box(size: Vector3D(10, 20, 30))
```

They support familiar arithmetic operations like addition, subtraction, and scaling, and can be passed to `.transformed(...)` and other methods for convenience.

Other geometric types like `Direction`, `Line`, and `Plane` are also available, though not typically needed in everyday modeling.

---

## Units and Precision

Cadova uses **millimeters** as its universal unit of length. All distances and coordinates are represented using `Double`.

Angles are represented by the `Angle` type, which includes:

- The `°` suffix (e.g. `90°`, `180°`)
- Initializers from degrees, radians, or turns
- Arithmetic operators (`+`, `-`, `*`, `/`)
- Trigonometric functions like `sin`, `cos`, `atan2` that accept and return `Angle`

It’s important to understand that `Angle` represents an abstract angle — not degrees specifically.

---

Want to learn more about how to create a full model and write it to disk? Check out [Exporting Models](ExportingModels.md) or explore advanced tools like [`swept(...)`](./) and `Helical` for threaded geometry.