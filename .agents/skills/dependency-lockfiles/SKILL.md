---
name: dependency-lockfiles
description: Keep dependency lockfiles synchronized with manifest changes.
---

# Dependency lockfiles

When changing dependencies, update the repository's lockfile in the same change as the dependency manifest. For Rust projects, run Cargo with the appropriate command to regenerate `Cargo.lock` (for example, `cargo update` or `cargo check`), then verify the build with `--locked` so the committed manifest and lockfile are consistent.
