# @tynd/host-src

This package mirrors the Rust host sources. Edit the crates in the repository root and regenerate the mirror. See the [fork guide](../../CONTRIBUTING.md#host-src-mirror) for verification steps.

This package contains the self-contained Rust host, Bun runtime, and internal
crate sources that `@tynd/cli` compiles with cargo into every app's host.

## Contents

- `native/` — standalone Cargo workspace containing `tynd-host`,
  `tynd-runtime`, and vendored internal crates. Workspace dependency references
  are flattened to explicit versions or local paths.
- `scripts/sync.ts` — regenerates `native/` from `crates/host/`,
  `crates/runtime/`, the crates they depend on, and the workspace `Cargo.toml`.

## Regenerate the mirror

Run `bun run sync:host-src` from the repository root. The script replaces generated sources and derives the mirror lockfile from the root lockfile. Save edits in the original crates before running it.

Verify the result from the repository root.

```bash
bun test scripts/host-src-lock.test.ts
git diff -- packages/host-src/native/Cargo.lock
```

`tynd create` and `tynd init` add this package to the app's `devDependencies`
(it is also a dependency of `@tynd/cli`). `tynd dev` and `tynd build` compile
this source workspace with cargo into the app's host, with only the host APIs
and native plugins the config selects.