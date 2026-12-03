# Aomi Documentation

## About this project

- This is the Aomi documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Live at aomi.dev/docs

## Terminology

- The builder surface uses **package** (what a builder writes and publishes: skills, `[onchain]` rules and, optionally, a Rust crate compiled to a WebAssembly component) and **agent** (a voice, chains and packages people chat with). "Plugin" and "App" are SDK 7 words; use them only on the migration page
- Pin `aomi-sdk` to the git revision shown on `build/packages/rust.mdx` until 8.x is on crates.io, and install the CLI as `@aomi-labs/cli@next` (or an exact 2.x version) until 2.x is npm `latest`
- Use **non-custodial** not "trustless" or "decentralized"
- Use **widget** not "chat widget" on first reference, then "widget"
- Use **headless library** not "SDK" for `@aomi-labs/react`
- Use **simulate** not "preview" or "dry-run"

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Refer to the product as "Aomi" not "the Aomi platform" on subsequent mentions

## Content boundaries

- Do not document internal infrastructure or deployment details
- Do not document feature flags or experimental features
- Focus on what users and builders can do, not how the system works internally
- Reference pages are for complete API/CLI/SDK reference; guides are for tutorials and walkthroughs
