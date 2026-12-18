# Maintain a fork of Tynd

Tynd no longer accepts changes upstream. Use this guide to build a fork, verify generated files and prepare an independent release.

## Set up your fork

Clone your fork and run the commands below from the repository root.

1. Install the versions in [`.bun-version`](.bun-version), [`.node-version`](.node-version) and [`rust-toolchain.toml`](rust-toolchain.toml). The workspace pins Rust 1.100.0. CI also checks the minimum supported compiler, Rust 1.95.
2. Install the [native build tools for your platform](apps/docs/src/content/docs/docs/v1.0/getting-started/installation.mdx). On Ubuntu, run `bash scripts/install-linux-ci-deps.sh xvfb xauth libasound2-dev` to match the test runner.
3. Run `bun install --frozen-lockfile`. Keep the committed lockfiles for your first build.

Build the command-line tools and verify that the local executable prints its version.

```bash
cargo build --locked -p tynd-cli --bins -p tynd-bundler
cargo run --locked -p tynd-cli --bin tynd -- --version
```

Run the [workspace checks](#verify-commands) and [dependency audits](SECURITY.md) before updating packages. Record the commit, tool versions and any failing commands so you can reproduce the starting point.

## Prepare the fork for contributors

- Set reviewers in [CODEOWNERS](.github/CODEOWNERS). Publish private reporting contacts in [SECURITY.md](SECURITY.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Update repository links, package metadata and [site settings](apps/docs/src/lib/site.ts). Review the Pages workflow before deploying.
- Document which versions you support. Update the README and site notice when you start providing updates.
- Review the [license](LICENSE) and [notices](NOTICE) before distributing modified copies.

## Repository layout

Hybrid Bun + Cargo monorepo:

| Directory | What |
|---|---|
| `crates/host` | Rust lib (`tynd-host`) — wry event loop, IPC, all OS APIs |
| `crates/runtime` | Rust bin (`tynd-runtime`) — spawns Bun application backend |
| `crates/cli` | Native Rust `tynd` + `tynd-mcp` command/protocol implementation |
| `crates/plugin-sdk`, `crates/plugin-macros` | Rust plugin SDK (`tynd-plugin-sdk`) and its proc macros (`tynd-plugin-macros`) |
| `crates/bundler`, `crates/bundle-contract` | Rust bin (`tynd-bundler`) — installers, signing, packs — and the request types the CLI sends it |
| `crates/*` | Shared Rust-only libraries and protocol crates |
| `packages/host-src` | `@tynd/host-src` npm — generated Rust source mirror for app-specific host builds |
| `packages/core` | `@tynd/core` — backend + `/client` frontend APIs |
| `packages/cli` | `@tynd/cli` — tiny native launcher, TypeScript config facade, schema/templates |
| `npm/tooling*` | `@tynd/tooling` resolver plus six `@tynd/tooling-<os>-<arch>` binary-carrier packages |
| `packages/plugin-sdk` | `@tynd/plugin-sdk` — TypeScript helpers; ships a generated mirror of the Rust SDK crates |
| `packages/mcp` | `@tynd/mcp` — tiny launcher plus static MCP catalog; server runs in `crates/cli` |
| `packages/test` | `@tynd/test` — end-to-end test harness driving an app over the debug protocol |
| `plugins/host` | Host-backed official plugins (`tynd.kind: "host"`): thin packages exposing host APIs |
| `plugins/standalone` | Standalone official plugins (`tynd.kind: "standalone"`): own native crate or pure Bun |
| `plugins/catalog.json` | Catalog of official plugins (`tynd add` names, aliases, packages) |
| `scripts` | Workspace generators and checks (API catalog, MCP catalog, release checks) |
| `apps/docs` | Documentation site |

### Shared configuration

The workspace owns the baseline config:

- TypeScript packages extend [`tsconfig.base.json`](./tsconfig.base.json).
- Biome packages extend [`biome.json`](./biome.json).
- Rust crates use root [`rust-toolchain.toml`](./rust-toolchain.toml), [`rustfmt.toml`](./rustfmt.toml), and [`clippy.toml`](./clippy.toml).

Keep package-level config only when it changes behavior for that package. Current examples are package `tsconfig.json` path aliases, package `biome.json` include/exclude lists, and the plugin SDK `clippy.toml` files that enable published-API linting.

## Develop and verify a change

Trace the affected API through the TypeScript and Rust code. Rebuild the relevant tools, test the change in an app and document the behavior in the same commit.

### Verify commands

Run the workspace checks and plugin tests. Use `bun run fix` separately to apply formatting changes.

```bash
bun run check
bun run test:plugins
```

Run the native checks for changes to Rust code. Install the version of `cargo-deny` in the [audit workflow](.github/workflows/supply-chain.yml). Run `actionlint` after editing a workflow.

```bash
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo clippy --locked -p tynd-host --features api-all --all-targets -- -D warnings
cargo test --locked --workspace --features tynd-host/api-all,tynd-plugin-audio/capture
cargo deny --locked check
```

### Regenerate derived files

Edit the source files first. Run the corresponding generator when changing APIs, documentation, host dependencies or plugin SDK crates. The docs build also refreshes the text exports.

```bash
bun run gen:api-catalog
bun run gen:mcp-catalog
bun run sync:host-src
bun run --cwd packages/plugin-sdk sync
bun run --cwd apps/docs build
```

### Test a local build

Build the runtime separately when you change the host. The CLI and Model Context Protocol (MCP) server live in `crates/cli`. Their npm packages contain launchers.

```bash
cargo build --locked -p tynd-runtime --release
```

Create a sample app outside the workspace with the local CLI. Run these commands from the repository root with Cargo's default target directory. Choose an unused directory for the sample.

```bash
cli="$PWD/target/debug/tynd"
cd ..
"$cli" create tynd-sample
cd tynd-sample
"$cli" dev
```

Check the sample's dependencies before testing local package changes. Scaffolding with a local CLI can still resolve published packages.

## Update the documentation

Use this table to find the documentation affected by your change.

| File | Update when |
|---|---|
| [`README.md`](./README.md) | Pitch, quickstart, API summary table, or headline comparison changed. |
| `packages/<pkg>/README.md` | That package's public API surface changed. |
| [`NOTICE`](./NOTICE) | Added or removed a significant third-party dep. |
| Docs site — [API reference](https://kvnpetit.github.io/tynd/docs/v1.0/api) | Public OS API, backend API, or frontend RPC surface changed. |
| Docs site — [runtime](https://kvnpetit.github.io/tynd/docs/v1.0/concepts/runtimes) | Bun or host behavior changed. |
| Docs site — [frontend frameworks](https://kvnpetit.github.io/tynd/docs/v1.0/guides/frontend-frameworks) | Frontend framework support / detection / scaffolding changed. |
| Docs site — [getting started](https://kvnpetit.github.io/tynd/docs/v1.0/getting-started) | Quickstart flow, CLI command names, first-app sample changed. |
| Docs site — [troubleshooting](https://kvnpetit.github.io/tynd/docs/v1.0/troubleshooting) | New user-facing failure mode or error message. |
| Docs site — [code signing](https://kvnpetit.github.io/tynd/docs/v1.0/guides/code-signing) | Signing / notarization workflow changed. |

Build the docs and check internal links before submitting changes. See [Docs site](#docs-site-appsdocs).

## Code style

- **Keep it simple.** No abstractions for hypothetical future needs.
- **Comments earn their place.** Default to none. Write only when the *why* is non-obvious. Don't narrate *what* the code does.
- **No rot-prone comments.** No "added for X", "see issue #123", "used by Y". Those go in commit messages / PR descriptions.
- **No speculative error handling.** Validate at system boundaries only. Trust internal code.
- **Grep before adding a helper.** Check `packages/core`, `crates/host/src`, and `crates/cli/src` when CLI work is involved for an existing equivalent.
- **File-size discipline.** Crossing ~300 LOC is a smell. Split by concern.
- **Application TypeScript stays Bun-first.** Native CLI/MCP/build orchestration belongs in Rust. Tiny npm launchers may use portable JavaScript/Node primitives needed to locate and spawn platform binaries.

## Module and crate boundaries

Tynd already has internal Rust crate boundaries. Keep dependency direction explicit:

| Crate / package | Owns | May depend on |
|---|---|---|
| Rust leaf crates (`host-macros`, `capabilities`, `debug-protocol`, `pack-format`, `protocol`, `security-policy`, `update-core`) | narrow shared contracts | no other Tynd workspace crate |
| `crates/host` | event loop, WebView, IPC, OS APIs, plugin bridge | Rust leaf crates + native plugin SDK |
| `crates/runtime` | Bun-backed executable | `host`, `pack-format`, `protocol` |
| `crates/plugin-sdk` | public native plugin contract | `plugin-macros` |
| `crates/plugin-macros` | plugin proc macros | native SDK as a dev-only compile-fixture dependency |
| `plugins/standalone/*/native` | optional native workloads | native plugin SDK only |
| `packages/core` | public TypeScript runtime/client API | no other Tynd workspace package |
| `packages/host-src` | generated source mirror for app-specific hosts | generated from `crates/host`; edit source first |
| `crates/cli` | native CLI/MCP orchestration, config resolution, diagnostics, plugins, releases | narrow Rust dependencies + `@tynd/host-src` inputs for app hosts |
| `packages/cli` | launcher, dependency-free config types/schema/templates | `@tynd/tooling`, `@tynd/host-src` |
| `npm/tooling*` | resolve/distribute three native developer executables | six optional platform packages only |
| `packages/mcp` | MCP launcher and bounded static catalog | `@tynd/tooling` |
| `packages/plugin-sdk` | public TypeScript/native plugin contracts | `@tynd/core` as a peer |
| `plugins/host/*` | optional typed facades over host-native APIs | `@tynd/core` as a peer; no native implementation |
| `plugins/standalone/*` | optional Bun or native workloads | `@tynd/core` and, when needed, `@tynd/plugin-sdk` as peers |
| `apps/docs` | documentation application | no Tynd runtime workspace dependency |

`plugins/catalog.json` is the canonical first-party catalog. The CLI embeds it
at bundle time; packages must not import source from sibling workspaces. Keep
these dependency rules intact when moving code across workspace boundaries.

Create a new internal crate only when at least two of these are true:

- The code is used by more than one Rust binary/crate today, not "maybe later".
- The crate can expose a narrow, documented API with a stable ownership boundary.
- Splitting reduces compile time or feature-flag pressure for common builds.
- The code has a different safety or dependency profile than `crates/host` (for example crypto/signing, updater patching, or IPC framing).
- The split does not make `packages/host-src` synchronization more fragile.

Do not create a crate just because a file is large. First split a large module into private submodules under the same crate. Promote it to a crate after the boundary proves stable.

Current likely extraction candidates, if they continue growing:

- `host-security`: live policy, persisted grants, process/shell gates.
- `host-updater`: manifest parsing, patch/full download, signature verification, install strategy.
- `host-ipc`: JSON/binary framing and streaming protocol shared by host, runtime, and future tooling.

Each extraction must document its dependency direction and regenerate the `host-src` source mirror.

### Banned characters

No smart quotes (`"` `"` `'` `'`), no Unicode arrows (`→`, `←`, `⇒`). Use ASCII (`->`, `<-`, `=>`). Em-dash `—` is fine as prose punctuation; banned as a `:`/`-` replacement in tables or headers.

## Commit style

Conventional Commits — used to structure the changelog at release time:

| Prefix | Meaning |
|---|---|
| `feat:` | new feature (minor version bump) |
| `fix:` | bug fix (patch version bump) |
| `feat!:` or `BREAKING CHANGE:` footer | major version bump |
| `chore:`, `docs:`, `refactor:`, `perf:`, `ci:`, `build:` | no version change |

Scope when useful: `feat(cli): …`, `fix(core): …`, `fix(host): …`.

**One logical change per commit.** Don't squash unrelated fixes — release notes are cut straight from subjects.

**Never push without explicit authorization.** Local commits are fine; `git push` / `--force` / tag push / PR creation / release publish all require a direct ask.

## Review changes in your fork

Open pull requests against your fork's default branch. List the checks you ran and platforms you could not test. For streaming, terminal or worker changes, include steps to reproduce the behavior in an app.

### GitHub Actions

| Workflow | Run conditions and checks |
| --- | --- |
| [CI](.github/workflows/ci.yml) | Pull requests and pushes to `main`. Checks formatting, lints, tests, host feature combinations, package mirrors and the Rust 1.95 minimum. PRs build the docs and check links. Pushes build and launch a packaged app on Linux, macOS and Windows, including native menu and tray checks on macOS and Windows. |
| [Supply chain](.github/workflows/supply-chain.yml) | Runs `cargo deny` on relevant changes and manual requests. Add a schedule to this workflow to resume periodic audits. Checks RustSec advisories, licenses, dependency bans and sources. Dependabot version updates are disabled. |
| [Docs deploy](.github/workflows/docs-deploy.yml) | Builds the site, checks links and deploys to GitHub Pages after relevant pushes to `main` or a manual run. |
| [Release validation](.github/workflows/release-validation.yml) | Builds the six native tooling targets after relevant pushes to `main` or a manual run. Checks distribution packages, bundler checksums and GitHub build attestations. |

New updates supersede older CI runs for the same PR. Each `main` commit has its own run so it can qualify independently for release. PRs can restore compiled Rust dependencies from `main`. Only successful jobs on `main` save the Rust caches. CI omits Rust development and test debug symbols to reduce compile time and cache size.

### What reviewers check

- Diff is minimal and focused — no unrelated cleanups mixed in.
- Docs updated in the same commit.
- No banned characters (smart quotes, Unicode arrows).
- No speculative error handling or dead abstraction layers.
- Bun-first primitives used when available.

## `host-src` mirror

`packages/host-src/native/` is a generated mirror of `crates/host/`, `crates/runtime/` and the Rust crates they depend on (under `native/vendor/`), published as `@tynd/host-src` for out-of-workspace app-specific host builds. Edits go to the crates; the sync script regenerates the mirror. Git tracks only `native/Cargo.lock` inside the mirror.

```bash
bun run sync:host-src  # regenerate packages/host-src/native/ from crates/
```

When changing shared dependency versions, check the [CLI manifest generator](crates/cli/src/project/custom_host/manifest.rs). Run `cargo test --locked -p tynd-cli workspace_dependencies_match_root_manifest` and `bun test scripts/host-src-lock.test.ts` to verify both copies.

The sync script (`packages/host-src/scripts/sync.ts`) flattens `workspace = true` references to concrete versions read from the root `Cargo.toml`, since the published crate has no workspace ancestor.

## Area notes

### CLI (`packages/cli`, `crates/cli`, `crates/bundler`)

Command behavior lives in Rust; `packages/cli/bin/index.js` is a platform launcher only and carries no command logic. `packages/cli/src/lib/config.ts` holds the dependency-free `defineConfig` facade; its types (`src/lib/config/types.generated.ts`) and `schemas/tynd.config.json` are generated from `crates/cli/src/config/model.rs` by `bun scripts/gen-api-catalog.ts`.

| Area | Owns |
|---|---|
| `crates/cli/src/bin/tynd.rs` | native CLI entry point |
| `crates/cli/src/args.rs` | public Clap commands and arguments |
| `crates/cli/src/commands/` | project, plugin, release, test and tooling commands |
| `crates/cli/src/project/` | project discovery, custom-host resolution, platform binaries |
| `crates/bundler/src` | installers, signing, patches, packs (`tynd-bundler`) |
| `crates/bundle-contract/src` | JSON requests the CLI sends to `tynd-bundler` |

Update `packages/cli/README.md` whenever a public command or flag changes.

```bash
cargo check -p tynd-cli --bins
cargo check -p tynd-bundler
```

### MCP (`packages/mcp`, `crates/cli/src/mcp`)

The server is native Rust (`crates/cli/src/bin/tynd-mcp.rs` plus `crates/cli/src/mcp/`). Do not add a parallel TypeScript implementation. The npm package ships only `bin/index.js`; `crates/cli/build.rs` compiles the static catalog into the binary.

```bash
cargo run -p tynd-cli --bin tynd-mcp -- serve
cargo check -p tynd-cli --bin tynd-mcp
cargo test -p tynd-cli mcp::catalog  # validates the embedded catalog
bun run gen:mcp-catalog    # regenerate packages/mcp/catalog/ from its sources
bun run check:mcp-catalog  # fail when the catalog drifted (part of `bun run check`)
```

The catalog is generated by `scripts/gen-mcp-catalog.ts`; never edit it by hand. `framework-docs/*.md` come from the v1.0 docs pages (`apps/docs/src/content/docs/docs/v1.0/`, MDX converted to markdown) and `plugin-schemas/*.gen.ts` from `plugins/standalone/<name>/<name>.gen.ts`. After editing a mapped docs page or regenerating a plugin schema, run `bun run gen:mcp-catalog` and commit the result.

Catalog rules (`packages/mcp/catalog/`), enforced by the `mcp::catalog` tests:

- `framework-docs/*.md` filenames are resource slugs; keep them stable. Each needs YAML frontmatter with `title` and `description`, and a level-one heading.
- `plugin-schemas/*.gen.ts` must contain an exported TypeScript declaration.
- Each asset must be non-empty and at most 2 MiB.
- Adding or removing an asset means updating `FRAMEWORK_DOCS` / `PLUGIN_SCHEMAS` in `scripts/gen-mcp-catalog.ts`, then regenerating; `build.rs` embeds whatever it generated.

Update `packages/mcp/README.md` whenever a public command, flag, tool, resource, prompt, or security default changes.

### Plugin SDK (`packages/plugin-sdk`, `crates/plugin-sdk`, `crates/plugin-macros`)

Two surfaces: the `@tynd/plugin-sdk` TypeScript helpers and the `tynd-plugin-sdk` Rust crate (`crates/plugin-sdk`, with proc macros in `crates/plugin-macros`). The SDK is the contract between hosts and third-party plugins, so it is semver-bound:

- Breaking changes to the `TyndPlugin` trait, the event wire format, or the `definePlugin` shape are major (`feat!:`); call them out explicitly in the PR.
- Additive helpers or types are minor; fixes are patch.
- The npm package and the Rust crate versions move in lockstep.

Public APIs need `///` doc comments (Rust) and JSDoc (TypeScript). `packages/plugin-sdk/docs/` is generated output and gitignored; never commit it. The npm tarball ships the Rust crates as `native/` and `native-macros/`: standalone mirrors generated at `prepack` by `bun run --cwd packages/plugin-sdk sync` and gitignored; edit the crates, never the mirrors.

```bash
bun run --cwd packages/plugin-sdk build
cargo clippy -p tynd-plugin-sdk -- -D warnings
```

### Standalone plugins (`plugins/standalone`)

Each plugin is `<plugin>/` (npm `@tynd/plugin-<plugin>`) plus, for native plugins, `<plugin>/native/` (Rust crate `tynd-plugin-<plugin>`, a member of the root Cargo workspace). Bun/TypeScript-only plugins such as `sql` have no `native/`.

```bash
cargo build --release -p tynd-plugin-terminal  # one native plugin
```

- A native crate depends only on the plugin SDK; shared workspace dependencies are version pins, not shared logic. Extract a shared helper crate only when the same logic is duplicated in at least three plugins.
- Put heavy optional backends behind features (for example, `capture` for audio) so default builds stay portable and fast.
- Touch one plugin per PR when possible, and update that plugin's `README.md` and `CHANGELOG.md` for public API or behavior changes.

### Docs site (`apps/docs`)

An Astro + Starlight site published to GitHub Pages; content is MDX under `apps/docs/src/content/docs/docs`. `prebuild` regenerates the `llms*.txt` files under `public/` (gitignored).

```bash
cd apps/docs
bun run dev          # local server
bun run typecheck    # astro check + scripts
bun run build        # static site and Pagefind index in ./dist
bun run check:links  # after a build: verify internal links
```

Content style: English only, active voice, code samples that run as written, valid cross-links and anchors, compressed screenshots, and no formatting churn in content-only PRs.

## Publish from a fork

The workflows target the original `@tynd` npm scope. Choose a scope you control. Update package names, dependency pins, launchers, templates and release checks together. Configure your own `release` environment and npm credentials.

Run Release validation before publishing. Trigger publication manually from GitHub Actions. The release workflows pin the npm CLI separately from the Node.js runtime. [Framework workflow](.github/workflows/release.yml) · [Standalone plugins workflow](.github/workflows/release-plugins.yml)

1. Update the package versions, exact tooling pins, Cargo versions, lockfiles and changelog for the scope being released.
2. Push the release commit to `main` and wait for CI on that exact commit.
3. Create and push `vX.Y.Z` for the framework or `plugins-vX.Y.Z` for standalone plugins. Run the corresponding workflow and supply the tag.
4. For a framework release, select the tag as the workflow ref, or select `main` while it still points to the tagged commit. Approve publication in the `release` environment. The workflow uses the configured `NPM_TOKEN` to publish public packages with provenance.

Release workflows build the three native developer executables for macOS, Linux, and Windows on x64/ARM64. No prebuilt application host is published: every app compiles its own host with cargo from `@tynd/host-src`. Published npm packages include `@tynd/tooling` plus six platform packages, `@tynd/cli`, `@tynd/mcp`, `@tynd/core`, `@tynd/host-src`, and plugin SDK/packages in release scope.

CLI, MCP and tooling versions move together. The release stages `tynd`, `tynd-mcp` and `tynd-bundler` into the six `@tynd/tooling-<os>-<arch>` packages. `@tynd/mcp` ships with the framework version and an exact `@tynd/tooling` pin. `scripts/check-release-version.ts` rejects versions and pins that differ from the tag.

Changes to the framework release build configuration on `main` trigger **Release validation**, which compiles all six native targets and verifies the bundler assets and attestations without publishing to npm or GitHub Releases. The manual framework workflow uses the same build and verifies the remote tag again before publishing. Enable `verify_reproducibility` for a clean rebuild and digest comparison before publication.

Both Linux tooling targets use Ubuntu 24.04 runners, with a native ARM64 runner for Linux ARM64. The x64 Windows runner uses Visual Studio Developer PowerShell to cross-compile the Windows ARM64 tooling. Standalone plugin validation also uses Ubuntu 24.04 and the shared CI system dependencies, including the ALSA headers required by the audio plugin's published features.

See the [architecture guide](apps/docs/src/content/docs/docs/v1.0/concepts/architecture.mdx) for host startup and communication between processes.
