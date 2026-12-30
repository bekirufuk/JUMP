# JUMP — A $2^3$ Factorial Mockperiment

*Can screaming at the top of your lungs compensate for jumping forward blindfolded with your hands tied behind your back?*

**JUMP** is a deliberately absurd **mockperiment**: an exercise built to practice rigorous experimental design, variable control, randomized trial execution, hypothesis testing, and scientific reporting on a physical setup ridiculous enough to stay memorable.

---

## Experimental Design ($2 \times 2 \times 2$ Full Factorial, $N = 80$)

To isolate treatment effects from inter-subject athleticism and environmental drift, a single jumper executed **80 standing forward jumps** in randomized order (`jump id` `0`–`79`, 10 replicates per cell) across three binary factors:

- **`s` — Security (Vision):** Eyes open (`eyes closed = 0`) vs. blindfolded (`eyes closed = 1`)
- **`b` — Balance (Arm Swing):** Hands free (`hands tied = 0`) vs. hands tied (`hands tied = 1`)
- **`m` — Motivation (Battle Cry):** Screaming mid-jump (`screaming = 1`) vs. silent (`screaming = 0`)

A standard, unassisted, quiet standing jump (`sb`: eyes open, hands free, no screaming) serves as the control baseline (**151.3 cm**).

![JUMP 2x2x2 Factorial Results and Marginal Main Effects](assets/factorial_overview.png)

---

## Results Across All Eight Conditions

| Code | Setup | $n$ | Mean (cm) | SD (cm) | $\Delta$ vs. `sb` | Welch $p$-value (vs. `sb`) |
| :---: | :--- | :---: | ---: | ---: | ---: | ---: |
| **`sbm`** | Eyes open · Hands free · **Screaming** | 10 | **162.9** | 4.91 | **+11.6** | `0.0026` |
| **`sm`** | Eyes open · Hands tied · **Screaming** | 10 | **154.6** | 7.07 | +3.3 | `0.3675` *(n.s.)* |
| **`sb`** | **Control Baseline** *(Eyes open · Hands free · Silent)* | 10 | **151.3** | 8.78 | 0.0 | — |
| **`bm`** | Blindfolded · Hands free · **Screaming** | 10 | **146.0** | 8.96 | -5.3 | `0.1982` *(n.s.)* |
| **`m`** | Blindfolded · Hands tied · **Screaming** | 10 | **138.9** | 7.09 | -12.4 | `0.0029` |
| **`b`** | Blindfolded · Hands free · Silent | 10 | **134.7** | 6.17 | -16.6 | `0.0002` |
| **`s`** | Eyes open · Hands tied · Silent | 10 | **134.5** | 4.81 | -16.8 | `0.0001` |
| **`none`** | Blindfolded · Hands tied · Silent | 10 | **131.5** | 6.19 | **-19.8** | `< 0.0001` |

### What the Data Says (With a Straight Face)

1. **Both physical constraints hurt almost equally in silence:** Losing vision alone (`b`: `-16.6 cm`) or losing arm swing alone (`s`: `-16.8 cm`) drops standing jump distance by roughly 11%. Combining both (`none`: `-19.8 cm`) is slightly sub-additive rather than doubling the penalty.
2. **Screaming adds +12.6 cm on average across the entire 80-jump matrix** ($150.6\text{ cm}$ vs. $138.0\text{ cm}$, $p = 2 \times 10^{-6}$)—enough to push an unconstrained jump to **162.9 cm** and statistically neutralize *either* tied hands (`sm`: `154.6 cm`, indistinguishable from silent baseline) *or* a blindfold (`bm`: `146.0 cm`, $p = 0.20$).
3. Even loud vocal commitment cannot fully rescue simultaneous blindfolding *and* tied hands (`m`: `138.9 cm`), though it still recovers `+7.4 cm` over suffering in silence (`131.5 cm`).

---

## Repository Contents

- [`jump_data.csv`](jump_data.csv) — Raw randomized trial log (`80` jumps across `8` treatments).
- [`experiment_report.ipynb`](experiment_report.ipynb) — Exploratory distributions, correlation heatmap, violin/box comparisons, and hypothesis tests.
- [`JUMP.pdf`](JUMP.pdf) — Full written mockperiment paper formatted as a scientific report.

```bash
pip install -r requirements.txt
jupyter notebook experiment_report.ipynb
```
