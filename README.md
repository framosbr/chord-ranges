# What does a chord histogram tell you about particle sizes?

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/framosbr/chord-ranges/blob/main/chord_ranges.ipynb)

A chord-length probe does not measure particles. It records the pieces of a line that lie inside them, and many size distributions produce the same record. A program that returns a single distribution has therefore made a choice that the data did not make.

This notebook takes your histogram of chord lengths and returns **guaranteed ranges** instead:

- the share of the particles above any size, by number, area or volume;
- the share in each size class, D10, D50 and D90, and the mean sizes;
- whether a specification such as "at most 15% above size 5" is met, not met or still undecided, and about how many chords would decide it.

All the ranges contain the true values at once, with the confidence that you choose and whatever the size distribution is.

![Two populations with very different shares of large particles, and their histograms, which both agree with the same data](two_populations.png)

*Two size distributions that explain the same 6,000 chords. One has 4.2% of its particles above radius 5, and the other has 22.5%. The histogram cannot tell them apart.*

## Try it

**In the browser.** Press the *Open in Colab* button and choose *Runtime*, *Run all*. Nothing needs to be installed.

**On your computer.** Python 3.9 or later is needed.

```
python3 -m pip install -r requirements.txt
python3 -m notebook chord_ranges.ipynb
```

Then run all the cells and read the results in Section 9. An example takes about ten seconds.

## Choose an example, or use your own data

One number in Section 1 of the notebook selects the case:

| `EXAMPLE` | Case | Result |
|:---:|:---|:---|
| 1 | 6,000 chords of spheres, the main example of the article | Undecided; more chords would probably settle it |
| 2 | Crystals, by number | Specification met |
| 3 | Bubbles, by volume | Specification not met |
| 4 | Discs in a flat image | Undecided; more chords would probably not settle it |
| 5 | Droplets, with a probe that misses the short chords | Size classes and quantiles only |
| 0 | **Your own data** | |

All the examples are simulated, so that the true values are known. Each case has a cell of its own that you can change. For your own data you need the bin edges, the **raw number of chords** in each bin, and the smallest and the largest size that can be present. The numbers can be typed in the cell or read from a file such as `example_histogram.csv`.

![Range of the share of particles above each size, and range of the share in each size class](summary.png)

*The summary figure of Example 1.*

## How it works

Each count gives an interval for the probability of its bin, with the binomial distribution and a joint confidence for all the bins. The size distributions that respect these intervals form a convex set, and the smallest and the largest value of each quantity over this set are found by linear programming. For the quantities that need it, a dual bound extends the result to every possible particle size. The notebook explains each step next to the code that carries it out.

## What the guarantee assumes

- The particles are spheres crossed at random by a line in space, or discs crossed at random by a line in a plane.
- The readings are independent, and the counts are raw. Percentages and counts that the instrument has smoothed or weighted cannot be used.
- No chord between the first and the last bin edge was lost.
- No particle is smaller or larger than the size limits that you state.

If one of these conditions fails, so may the guarantee, and the notebook cannot detect it from the histogram. The number of chords suggested for an undecided specification is a planning estimate and carries no guarantee.

## Files

| File | Content |
|:---|:---|
| `chord_ranges.ipynb` | The notebook: the program, the explanations and the examples |
| `example_histogram.csv` | The histogram of Example 1, as a model for your own file |
| `requirements.txt` | The Python packages |
| `CITATION.cff` | How to cite this work |

## Citation

The theory and the proofs are in

> F. Ramos, H. W. N. Leal and P. H. A. de Oliveira, *Particle sizing from chord lengths: what is identified, and guaranteed bounds for what is not*, manuscript, 2026.

## Authors

[Fabio Ramos](https://fabioramos.net/) (Universidade Federal do Paraná), Henry W. N. Leal (FGV EMAp and Universidade Federal do Rio de Janeiro) and Pedro H. A. de Oliveira (Universidade Federal do Paraná). Questions and reports of problems: ramos.fabio@ufpr.br.

This work was supported by the Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP), grant no. 21609-3. Claude (Anthropic) assisted in writing the code and the explanations of the notebook, for which the authors are responsible.

## License

MIT. See `LICENSE`.
