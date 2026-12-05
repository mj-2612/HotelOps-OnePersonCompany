# Repository Guidelines

## Project Structure & Module Organization

This checkout currently contains a prebuilt Windows executable at `opencode/opencode.exe` and its distribution archive, `opencode-windows-x64.zip`. No application source, tests, assets, or build configuration are present. Keep any future source code, tests, and documentation in clearly named directories at the repository root (for example, `src/`, `tests/`, and `docs/`), and update this guide when the project structure changes.

## Build, Test, and Development Commands

There are no repository-defined build, test, or development commands in this checkout. Do not invent a build process for the bundled binary. If source code or project manifests are added, document the actual commands here and run the relevant checks before submitting changes.

## Coding Style & Naming Conventions

No language-specific style or formatter is configured. For new contributions, use the conventions of the language and tools introduced with the source, keep filenames descriptive, and avoid adding generated binaries or dependency caches unless they are intentional release artifacts.

## Testing Guidelines

No test framework or coverage requirement is present. Add tests alongside any future source contribution using the project's selected framework, and document how to run them in this file.

## Commit & Pull Request Guidelines

Git history and commit-message conventions could not be inspected in this environment. Use concise, imperative commit subjects (for example, `Document release contents`) until established project conventions are available. Pull requests should explain the change and its motivation, list validation performed, and link related issues where applicable. Include screenshots only when a change has a visual interface.

## Security & Configuration Tips

Do not commit credentials, private configuration, or unreviewed executable artifacts. Describe the origin and purpose of any binary added to the repository, and verify its provenance before distribution.
