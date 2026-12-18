# Security policy

Tynd no longer receives security fixes. No upstream version has active support or a response deadline.

## Report a vulnerability in a fork

Use the private reporting channel for the fork or application you use. Include the affected commit, platform, plugin versions, impact and reproduction steps. Remove credentials and personal data from logs.

## Review dependencies before a release

The [supply chain workflow](.github/workflows/supply-chain.yml) runs on relevant changes and manual requests. It has no scheduled run. Install the version of `cargo-deny` pinned in that workflow and run these commands from the repository root.

```bash
cargo deny --locked check
bun run sync:host-src
cargo deny --manifest-path packages/host-src/native/Cargo.toml --locked --config deny.toml check
```

The first audit covers the workspace, including packaging and signing tools. The second covers the Rust sources distributed to applications. Both use [deny.toml](deny.toml). The smaller graph can report unused exceptions for bundler dependencies.

Review each exception against the current dependency graph. For example, inspect the older Curve25519 dependency across all platforms and features.

```bash
cargo tree --locked --workspace --all-features --target all -i curve25519-dalek@4.1.3
```

Reassess the AVX-512 exception if you change the compiler channel or signing dependencies. The exception assumes stable Rust. Remove it when the affected dependency leaves the graph.

## Areas to inspect

Check these boundaries when reviewing a fork.

- Path traversal in the host runtime, IPC handlers, or build-time bundling
  (escaping `app.tyndpkg`, project root, cache directories).
- IPC injection or command-injection across the host -> backend channel.
- Code-signing bypass or signature verification flaws in the bundler / host.
- Updater MITM, downgrade attacks, or signature-verification bypass on
  update channels.
- Arbitrary code execution triggered by malicious project config
  (`tynd.config.ts`, plugin manifests, fixture files) or by a malicious
  `app.tyndpkg`.
- Privilege escalation via the host's elevated APIs.
- WebView sandbox escapes or content-isolation bypass.
- **MCP server (`@tynd/mcp`)**: JSON-RPC framing or injection over stdio;
  path traversal in tool arguments; crafted tool responses (file contents,
  logs) that steer an agent beyond the user's intent; a non-Tynd local
  process impersonating a running app during discovery; secrets or tokens
  leaked into agent-visible output.
- **Plugin SDK (`@tynd/plugin-sdk`, `tynd-plugin-sdk`)**: `unsafe` boundaries
  that allow memory corruption from plugin input; injection across the
  host <-> plugin event channel; SDK APIs that let a plugin break host
  isolation beyond the documented capability model.
- **Official plugins**: path traversal in plugin file APIs, SQL injection in
  `@tynd/plugin-sql` helpers, privilege escalation from malicious plugin input.
- **Docs site**: XSS in rendered MDX content, workflow misconfigurations that
  expose secrets, open redirects on documentation links.

When reporting against the plugin SDK or a plugin, name the package
(npm package or Rust crate) and its version.

## Trust boundaries

Plugins and local development agents run with the developer's permissions. The plugin SDK does not sandbox third-party code. Document the access each plugin requires and review its dependencies before enabling it.
