# Build198x docs

> Read [`PRINCIPLES.md`](PRINCIPLES.md) first. [`MANIFESTO.md`](MANIFESTO.md) is why the project exists.

Documentation repo for Build198x. Part of the `build198x` org container; see [`../AGENTS.md`](../AGENTS.md) for org layout and the 198x family's shared project context (private; not part of this repository) for the 198x family as a whole.

Build198x is active. The flagship workspace is `../build198x/`; this repo holds design notes and documentation that are not specific to one crate.

## Working rules

- Put Build198x-wide docs here.
- Put implementation-specific decisions and docs in `../build198x/` when they belong to the flagship workspace.
- Put hardware facts in the project's private reference library, which is never cited by path; cite the published source by name (title, publisher or author, year, page or section) first.
- Link cross-project scope decisions rather than restating their history.

## Not here

- Binding family-wide scope: the 198x family's decision *Build198x is a sibling — the build-tools pipeline (asset conversion, packing, media mastering)* (private; not part of this repository).
- The inherited output-format model: [`../../Asm198x/asm198x/decisions/assemble-io-model.md`](../../Asm198x/asm198x/decisions/assemble-io-model.md).
- Hardware facts: the project's private reference library, which is never cited by path; cite the published source by name (title, publisher or author, year, page or section).
