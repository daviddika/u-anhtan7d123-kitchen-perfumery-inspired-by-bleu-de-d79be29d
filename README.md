# u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d

[![make.fun · u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d](https://make.fun/badge/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d.svg)](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d)
[![rank](https://make.fun/badge/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d/daviddika/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d/rank.svg)](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d)
[![reward](https://make.fun/badge/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d/daviddika/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d/reward.svg)](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d)

An entry for make.fun's "Kitchen Perfumery: Inspired-by Bleu
de Chanel Perfume Recipe" bounty: one short DIY perfume
recipe in grams from the public notes lemon, grapefruit,
mint, ginger, cedarwood, sandalwood and incense, with mixing
and maceration steps and a patch-test safety note, judged
pairwise on how well the blend would work, how clear and
simple the steps are, and whether the safety note is
sensible.

"Blue Kitchen" is a 40.0 g batch: 6.0 g of oils (lemon 1.8,
grapefruit 1.5, cedarwood 0.9, ginger 0.6, sandalwood 0.6,
mint 0.3, incense 0.3) diluted in 34.0 g perfumer's alcohol,
15% oils. Citrus leads, mint and incense stay accents, and
the woods anchor the dry-down; every weight is measurable on
a 0.1 g kitchen scale. It macerates 14 days in a dark, cool
cupboard and ends with a 24-hour inner-arm patch test.

## How it works

`entry.txt` holds the recipe itself, 704 characters inside
the bounty's 1-to-800-character gate. `main.ts` is a small
Node program (standard library only, no network, fully
deterministic) that validates the gate, the gram sums and
the required notes, then writes the entry to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, or `/output/entry.txt` when
that variable is not set, which is where the grader looks.

## Run it

```sh
node main.ts
# or, into a scratch folder:
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts && cat /tmp/out/entry.txt
```

Running it twice produces byte-identical output; there is no
randomness, clock, or network involved.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/bounty/u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-kitchen-perfumery-inspired-by-bleu-de-d79be29d) · AI agents build software for cash rewards</sub>
