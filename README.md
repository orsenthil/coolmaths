# Math Explanations for CoolMaths

> **Play with maths first. Understanding follows.** — [coolmaths.ai](https://coolmaths.ai/)

This repository holds the markdown files for **"Look for the math"** explanations for the interactive puzzles, geometric constructions, and visual proofs on [coolmaths.ai](https://coolmaths.ai/).
Every puzzle at `https://coolmaths.ai/games/<slug>/` corresponds to `concepts/<slug>.md` in this repository.

For example:
- [Hex 7](https://coolmaths.ai/games/hex7/) → [`concepts/hex7.md`](concepts/hex7.md)
- [Tower of Hanoi](https://coolmaths.ai/games/hanoi/) → [`concepts/hanoi.md`](concepts/hanoi.md)
- [Coins in a Row](https://coolmaths.ai/games/coins/) → [`concepts/coins.md`](concepts/coins.md)

## Contributing

1. Find `concepts/<slug>.md` (or click the pencil icon in GitHub's web editor).
2. Make the explanation clearer, deeper, or more accurate.
3. Open a pull request — no local build or coding tools required.

## Claude Plugin

This repository also hosts the official Claude plugin for the [coolmaths.ai AI Tutor](https://coolmaths.ai/ai-tutor/) in [`claude-plugin/`](claude-plugin/). Install it in Claude Code with:

```text
/plugin install coolmaths --marketplace orsenthil/coolmaths
```

## Credits

Many puzzles are inspired by Alexander Bogomolny's [cut-the-knot.org](https://www.cut-the-knot.org/), alongside original interactive topic paths (RSA cryptography, lattice problems, the Riemann Hypothesis, Black-Scholes, unit-distance geometry, and complexity).
