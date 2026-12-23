# coolmaths — Mathematical Explanations

> **Play with maths first. Understanding follows.** — [coolmaths.ai](https://coolmaths.ai/)

This repository holds the plain-Markdown rules and **"Look for the math"** explanations for all **1,276** interactive puzzles, geometric constructions, and visual proofs on [coolmaths.ai](https://coolmaths.ai/).

There is no JavaScript, HTML, or app infrastructure here — just clear mathematical writing. If you spot a sharper intuition, a cleaner proof, a helpful example, or a typo while playing a puzzle, you can edit its Markdown file directly and open a pull request.

## Finding a puzzle's explanation

Every puzzle at `https://coolmaths.ai/games/<slug>/` corresponds to `concepts/<slug>.md` in this repository.

For example:
- [Hex 7](https://coolmaths.ai/games/hex7/) → [`concepts/hex7.md`](concepts/hex7.md)
- [Tower of Hanoi](https://coolmaths.ai/games/hanoi/) → [`concepts/hanoi.md`](concepts/hanoi.md)
- [Coins in a Row](https://coolmaths.ai/games/coins/) → [`concepts/coins.md`](concepts/coins.md)

## File format

Each file has two parts:

1. **Frontmatter (`---` … `---`)** — two short, jargon-free lines shown above the board so anyone can start playing right away:
   - `game:` (or `whatItShows:` for non-game visual simulations)
   - `howToPlay:`
2. **Markdown body** — the **"Look for the math"** explanation shown below the board.

```markdown
---
game: You and the computer take turns colouring hexagons to connect opposite edges.
howToPlay: Click an empty hexagon to claim it. White goes first.
---

[Hex](wiki:Hex_(board_game)) was invented by Piet Hein and John Nash.

## Nobody can draw

Fill the entire board and exactly one player has a winning chain. This is equivalent
to the two-dimensional [Brouwer fixed-point theorem](wiki:Brouwer_fixed-point_theorem).

> Key invariant or formula goes in a blockquote.

:::tip
Optional suggestion for something the player can try on the board.
:::
```

### Writing conventions
- **Section headings**: Use `##` (2–5 short sections that build the insight step by step).
- **Wikipedia previews**: Write `[display text](wiki:Wikipedia_Page_Title)` — on coolmaths.ai this turns into a hover/focus preview card.
- **Formulas & notation**: Put expressions in backticks (`` `2^n - 1` ``) or blockquotes (`>`). Subscripts and superscripts (`<sub>`, `<sup>`) are supported.
- **Try-this tip**: Wrap an optional closing suggestion in `:::tip` … `:::`.
- **Honest mathematics**: If a classic puzzle claim has an edge case or exception, state it plainly.

## Contributing

1. Find `concepts/<slug>.md` (or click the pencil icon in GitHub's web editor).
2. Make the explanation clearer, deeper, or more accurate.
3. Open a pull request — no local build or coding tools required.

## Credits

Many puzzles are inspired by Alexander Bogomolny's [cut-the-knot.org](https://www.cut-the-knot.org/), alongside original interactive topic paths (RSA cryptography, lattice problems, the Riemann Hypothesis, Black-Scholes, unit-distance geometry, and complexity).
