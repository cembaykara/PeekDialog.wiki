# Installation

PeekDialog is distributed with Swift Package Manager.

## Xcode

1. **File → Add Package Dependencies…**
2. Enter the repository URL:

```
https://github.com/cembaykara/PeekDialog.git
```

3. Pick a version rule (e.g. *Up to Next Major*) and add the package to your target.

## Package.swift

```swift
dependencies: [
    .package(url: "https://github.com/cembaykara/PeekDialog.git", from: "1.0.0")
]
```

Then add `"PeekDialog"` to the target that needs it:

```swift
.target(
    name: "MyApp",
    dependencies: ["PeekDialog"]
)
```

## Import

```swift
import PeekDialog
```
