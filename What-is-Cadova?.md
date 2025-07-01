# What is Cadova?

**Cadova** is a Swift library for constructing 3D models programmatically — primarily for 3D printing. It combines the precision and parametric nature of code-based modeling with the power and elegance of Swift as a modern programming language.

Where traditional CAD tools often rely on complex UIs and disconnected parametric workflows, Cadova lets you describe geometry entirely in Swift, making your models more flexible, maintainable, and expressive.

If you've used tools like OpenSCAD, you'll recognize the core idea — but Cadova takes it further.

---

## Why Cadova?

OpenSCAD introduced the concept of code-driven modeling, which many developers and tinkerers love. But OpenSCAD also has serious limitations:

- A primitive language with weak support for abstraction or reuse  
- Clunky syntax and lack of editor tooling  
- Limited control structures and data types  

Cadova takes the same core idea — building 3D models with code — but replaces the custom language with **Swift**, a modern language known for safety, clarity, and powerful DSL support. With Cadova, you get:

- ✅ A real programming language — no new syntax or learning curve if you already use Swift  
- ✅ Clean, readable code that mirrors the structure of your model  
- ✅ Precise, parametric control  
- ✅ Strong editor support: autocomplete, navigation, refactoring, and debugging  
- ✅ A foundation for building higher-level modeling libraries and tools  

> You could think of Cadova as a kind of “SwiftUI for CAD” — although it’s still early days.

---

## Who is it for?

Cadova is for programmers who want to design physical objects. Most users are:

- Swift developers interested in 3D printing  
- Makers and hobbyists who prefer code to GUIs  
- People building custom mechanical parts  
- Educators teaching geometry, 3D math, or manufacturing concepts  

If you know Swift (or want to learn), and you want to build 3D models in a programmable, repeatable way — Cadova is for you.

---

## How is it used?

Here’s a simple example of a parametric model:

```swift
Box(x: 10, y: 10, z: 5)
    .applyingTopEdgeProfile(.fillet(radius: 1))
    .subtracting {
        Cylinder(radius: 1, height: 10)
            .translated(x: 5, y: 5)
    }
```

Under the hood, Cadova uses Manifold3D to build real, watertight meshes. Models can be exported in 3MF format and sent straight to your slicer or viewer.

Cadova also supports a macOS viewer app (Cadova Viewer) for real-time inspection.

---

## How is it different?

Cadova is:

| Feature            | OpenSCAD      | Cadova        |
|--------------------|---------------|---------------|
| Language           | Custom        | Swift         |
| Type Safety        | ❌             | ✅             |
| Editor Support     | Limited       | Full Xcode / IDE support |
| DSL Capabilities   | Basic         | Rich, SwiftUI-style |
| Output Format      | STL           | 3MF           |
| Modeling Library   | Simple        | Extensible (e.g. `Helical`) |

---

## Platform Support

Cadova is cross-platform and runs on macOS, Linux, and Windows.

---

## What's next?

Cadova is still growing. The long-term goal is to make Cadova a strong foundation for building custom modeling libraries. For example, the `Helical` package provides high-level tools for creating threads, bolts, and other helical features. Others are encouraged to build similar packages on top of Cadova’s core.