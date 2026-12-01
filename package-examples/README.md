# Package examples

Source for the examples the **Build** pages embed. Mintlify ignores this folder
(`.mintignore`). Night lane DOC-2 runs each one against the final code on a local
stack and then moves them to `aomi-sdk/examples/`; until then they live here.

| Example | What it shows |
|---|---|
| `evm-lend/` | A text-only package with `[onchain]` money checks on Base (Aave V3 pool), then one Rust tool (`position`) that reads through `onchain!()` and `chain::evm`. Three fixtures. |
| `solana-stake/` | A text-only package with an Anchor IDL (Marinade) and `[onchain]` account checks, then one Rust tool (`stage_stake`) that decodes a venue's unsigned transaction with `svm::Transaction` and stages it. Three fixtures. |
| `agent-project/` | A project root with one text-only package and an agent that `extends = "aomi/main"`. |

Each folder is a project, as `aomi build init` leaves it: a root `aomi.toml` and
`packages/<name>/`. Run it with:

```sh
aomi build doctor --root evm-lend
aomi build test --root evm-lend          # builds, packs, checks, runs cargo test + the fixtures in the sandbox
(cd evm-lend/packages/evm-lend && aomi build gen && cargo test)   # the same fixtures natively
```

Notes for DOC-2:
- `aomi-sdk = "8"` resolves only once SDK 8 is on crates.io. Until then add
  `[patch.crates-io] aomi-sdk = { git = "https://github.com/aomi-labs/aomi-sdk", rev = "<rev>" }`
  (and `aomi-sdk-macros`) in a scratch copy; do not commit the patch here.
- `generated/` and `aomi.schema.json` are written by `aomi build gen` / `aomi build init`
  and are not committed.
- `solana-stake/.../idl/staking.json` is Marinade's IDL as curated in the packages repo.
  The fixture transaction was built with `@solana/web3.js` 1.98.4: an unsigned legacy
  transaction with `create_idempotent` and a 1 SOL `deposit` for wallet
  `GmaDrppBC7P5ARKV8g3djiwP89vz1jLK23V2GBjuAEGB`; its PDAs match Marinade's mainnet ones.
- The `evm-lend` fixtures encode `getUserAccountData` with `cast`.
- The `expect` key for a stage outcome is `prepared` in fixture format 1 (B1's working
  tree); change it if lane N renames it.
