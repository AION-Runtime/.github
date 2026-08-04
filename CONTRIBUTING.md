# Contributing to AION-Runtime

Thanks for your interest in contributing to the AION-Runtime organization.

All AION repositories are Rust crates. Before opening a PR or proposing a new
module, follow the contributor checklist below — it encodes the architectural
contracts every AION component must satisfy.

## Contributor checklist

- [ ] Does this change preserve the **World Model as the single source of truth** for agent state? (No parallel, uncoordinated state stores.)
- [ ] Does this change go through the **Consistency Checker** before any action executes? (No bypass paths.)
- [ ] Is the cost of the new action type or tool integration registered with **NEURAX**, with a defined cost model? (No "free" actions that skip cost prediction.)
- [ ] Is state persisted through `aion-memory`'s tiering, not a bespoke cache?
- [ ] Does the change include a **test** demonstrating the behavior?
- [ ] Is the change documented as an **ADR** in `docs/adr/` if it affects architecture?
- [ ] Does the PR description state, plainly, any **limitation or known failure mode** introduced — not just the benefit?

## Quality gates (enforced by CI, ADR-0007)

Every repository runs on each push and PR:

```sh
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test --all
```

All three must pass locally before pushing.

## Commit conventions

- Format: `type(scope): message` in English.
- Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `style`.
- One logical change per commit; the repository must compile and tests must
  pass at every commit.
- Example: `feat(core): add consistency gate to the agent loop`

## How to contribute

1. Fork the repository or ask for access to the AION-Runtime organization.
2. Create a branch: `git checkout -b feat/your-feature`.
3. Make changes, add tests, and verify the quality gates above.
4. Open a pull request describing what you changed and why.

## Code of conduct

Participation in this organization is governed by our
[Code of Conduct](CODE_OF_CONDUCT.md). By contributing you agree to uphold it.
