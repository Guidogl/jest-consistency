# jest-consistency

[![skills.sh](https://skills.sh/b/guidogl/jest-consistency)](https://skills.sh/guidogl/jest-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![Jest](https://img.shields.io/badge/Jest-29-C21325?logo=jest&logoColor=white)](https://jestjs.io)

An agent skill that makes generated jest code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

Jest is stable, but generated tests trip the same wires: `jest.mock` factories capturing out-of-scope variables (hoisting), state bleeding between tests without `clearMocks`, unawaited async assertions that pass vacuously, and `toEqual` where `toStrictEqual` was meant. This skill pins the canonical mock, async, timer, and matcher idioms and catalogs the false-green traps.

## Install

**skills.sh**

```bash
npx skills add guidogl/jest-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/jest-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/jest-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
