For simple cases, use `Model("filename") { ... }`:

```swift
await Model("pie") {
    Circle(diameter: 5)
        .subtracting {
            Rectangle(5)
                .aligned(at: .top, .right)
        }
}
```

This writes a 2D or 3D model to disk. The string `pie` is used to name the model file: If the name is a simple string (no path), the file is written to the current working directory. If it's a full path or URL, the model is saved there.

## Using Projects

For multiple model files, wrap them in a `Project`:

```swift
await Project {
    await Model("pie") {
        Circle(diameter: 5)
            .subtracting {
                Rectangle(5).aligned(at: .top, .right)
            }
    }

    await Model("squished") {
        Sphere(diameter: 10)
            .scaled(z: 0.6)
    }
}
```

This offers several benefits:

- Models are evaluated in parallel, speeding up builds.
- You can set a common *root directory* for the models.
- You can apply default *environment values* to all models by passing an `environment` block after the project body.

```swift
await Project(root: "~/Desktop/Garden Tools") {
    await Model("spade") { ... }
    await Model("flashlight") { ... }
} environment: {
    $0.tolerance = 0.2
}
```

## Model Options

Both `Model` and `Project` accept options to customize output:

### Format
Choose the output file format:

- 2D: `.svg` or `.threeMF` (a 3D model created from thin extrusion)
- 3D: `.stl` or `.threeMF`

`.threeMF` is the default and preferred format due to its versatility. It supports materials and part metadata, stores multiple parts in one file and enables better integration with slicers and 3D printing tools. STL is supported for broader compatibility but lacks these features.

```swift
await Model("spade", options: .format3D(.stl)) { ... }
```

### Metadata
Add metadata like title, description, and author, supported by 3MF:

```swift
await Model("spade", options: .metadata(title: "Spade", description: "A nice spade for garden work")) { ... }
```

### Compression
Control compression level for 3MF files. Higher compression reduces file size but increases export time.
```swift
await Model("spade", options: .compression(.smallest)) { ... }
```

## Cadova Viewer
[Cadova Viewer](https://github.com/tomasf/CadovaViewer) is a macOS-native application designed to preview models created in Cadova. It watches your files and reloads automatically as they are regenerated. This makes it ideal for iterative modeling.