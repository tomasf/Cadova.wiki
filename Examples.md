<br clear="both"/>

## Chamfer
<img src="https://github.com/user-attachments/assets/a937804d-0cc1-4daf-a2b1-4df1a20eeb8a" width="527" align="right">

```swift
await Model("chamfer") {
    Circle(diameter: 12)
        .clonedAt(x: 8)
        .rounded(insideRadius: 2)
        .extruded(height: 7, topEdge: .chamfer(depth: 2))
}
```

<br clear="both"/>

## Colors and materials
<img src="https://github.com/user-attachments/assets/568c1737-c59b-483f-bda0-ddad62abd1f6" width="527" align="right">

```swift
await Model("stack-materials") {
    Stack(.x, spacing: 2, alignment: .center, .bottom) {
        Sphere(diameter: 10)
            .colored(.darkOrange)
        Cylinder(diameter: 8, height: 12)
            .withMaterial(.glossyPlastic(.mediumSeaGreen))
        Box(x: 12, y: 8, z: 15)
            .withMaterial(.steel)
    }
}
```

<br clear="both"/>

## Swept text
<img src="https://github.com/user-attachments/assets/4793a9e5-2ab5-49da-a6c3-bdf91ba62296" width="527" align="right">

```swift
await Model("swept-text") {
    Text("Cadova")
        .withFont("Futura", style: "Condensed Medium", size: 10)
        .wrappedAroundCircle(spanning: 230°..<310°)
        .aligned(at: .centerX, .bottom)
        .swept(along: BezierPath {
            curve(
                controlX: 20, controlY: 10, controlZ: 3,
                endX: 20, endY: 30, endZ: 12
            )
        })
}
```

<br clear="both"/>

## Loft
<img src="https://github.com/user-attachments/assets/734cf8c9-746d-43c4-a43a-a9c5bea17958" width="527" align="right">

```swift
await Model("loft") {
    Loft(.resampled(.easeInOut)) {
        layer(z: 0) {
            Ring(outerDiameter: 20, innerDiameter: 12)
        }
        layer(z: 30) {
            Rectangle(x: 25, y: 6)
                .aligned(at: .center)
                .cloned { $0.rotated(90°) }
                .subtracting {
                    RegularPolygon(sideCount: 8, circumradius: 2)
                }
        }
        layer(z: 35) {
            Ring(outerDiameter: 12, innerDiameter: 10)
        }
    }
}
```

<br clear="both"/>

## Circular overhang
<img src="https://github.com/user-attachments/assets/991bd745-c62c-4ea0-a202-85b352c929ee" width="527" align="right">

```swift
await Model("circular-overhang") {
    Stack(.x, spacing: 5) {
        Box(20)
            .aligned(at: .centerXY)
            .subtracting {
                Cylinder(diameter: 10, height: 20)
                    .overhangSafe(.teardrop)
            }
            .rotated(x: -90°)

        Circle(diameter: 20)
            .overhangSafe(.bridge)
            .extruded(height: 20)
            .rotated(x: -90°)
    }
    .aligned(at: .minZ)
}
```
Using `overhangSafe(_:)` makes a circle or cylinder extend its shape to work better with FDM 3D printing. The shapes are extended in the right direction automatically, using the geometry's world transform, pointing downward for additive geometry and upward for subtractive geometry (holes).