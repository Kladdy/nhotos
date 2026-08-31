# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

`nhotos` is a Swift command-line tool (Swift Package Manager executable). It is a
new project: source currently lives in a single entry point at
`Sources/nhotos/nhotos.swift` (a `@main struct` with a `static func main()`).

## Toolchain

- **Swift 6.3+**, language mode **v6** (see `swiftLanguageModes: [.v6]` in `Package.swift`).
  Strict concurrency is on — avoid data-race footguns (no un-protected shared
  mutable state across actors/tasks).
- Build target is Apple Silicon macOS (`arm64-apple-macosx`).

## Build, run, test

Run these from the package root:

- Build: `swift build`
- Run: `swift run`
- Test: `swift test`

The test target uses the **new Swift Testing framework** (`import Testing`,
`@Test`, `#expect(...)`), **not** XCTest. Write new tests that way.

## Layout

- `Package.swift` — package manifest (executable + test targets, no external deps yet).
- `Sources/nhotos/` — the executable's source.
- `Tests/nhotosTests/` — tests (`@testable import nhotos`).
- `.vscode/launch.json` — Debug/Release launch configs (preLaunch builds the target).

## Conventions

- Keep the executable entry point as a single `@main` struct; add subcommands or
  modules under `Sources/nhotos/` as the tool grows rather than expanding one file.
- Don't add external SwiftPM dependencies without updating `Package.swift`.
- `.build/`, `xcuserdata/`, and `DerivedData/` are gitignored — never commit them.
