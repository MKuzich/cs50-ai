# cs50-ai

This repository is for practicing tasks from Harvard University's CS50_AI101 course.

## Heredity

A Bayesian network that estimates, for each person in a family, the probability of having 0, 1 or 2 copies of a gene (for example GJB2, linked to hearing loss) and the probability of showing the related trait.

The model uses the constants in `PROBS` in `heredity.py`: the unconditional gene distribution, the probability of the trait given a gene count, and the mutation probability.

### Requirements

- Python 3 (no third-party packages needed)

### How to run

From the repository root:

```bash
python heredity.py data/family0.csv
```

Other example datasets are `data/family1.csv` and `data/family2.csv`.

### Input format

A CSV file with the columns `name,mother,father,trait`:

- `mother` and `father` are either both empty or both names of other people in the file.
- `trait` is `1` (has the trait), `0` (does not have it) or empty (unknown).

```csv
name,mother,father,trait
Harry,Lily,James,
James,,,1
Lily,,,0
```

### Example output

```
Harry:
  Gene:
    2: 0.0092
    1: 0.4557
    0: 0.5351
  Trait:
    True: 0.2665
    False: 0.7335
...
```
