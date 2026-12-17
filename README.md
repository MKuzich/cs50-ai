# cs50-ai

This repository is for practicing tasks from Harvard University's CS50_AI101 course.

## Knights

Solves "Knights and Knaves" logic puzzles. Every character is either a knight, who always tells the truth, or a knave, who always lies. Given what the characters say, the program works out who is who using propositional logic and model checking.

### Run

You need Python 3. There are no packages to install.

```bash
python3 puzzle.py
```

Output:

```
Puzzle 0
    A is a Knave
Puzzle 1
    A is a Knave
    B is a Knight
Puzzle 2
    A is a Knave
    B is a Knight
Puzzle 3
    A is a Knight
    B is a Knave
    C is a Knight
```

Only conclusions that follow from the puzzle are printed. If a character's role can't be determined, they are left out.

### Files

- `puzzle.py`: the puzzles, their knowledge bases, and the code that prints the solutions.
- `logic.py`: logical connectives (`And`, `Or`, `Not`, `Implication`, `Biconditional`) and `model_check`. Provided by the course; no changes needed.

### Add your own puzzle

Describe the puzzle in `puzzle.py` with two helpers:

- `one_role(knight, knave)`: the character is a knight or a knave, but not both. Add one for each character.
- `says(knight, statement)`: the character made this statement. It is true if they are a knight and false if they are a knave.

For example, A says "B is a knave" and B says "We are both knights":

```python
knowledge4 = And(
    one_role(AKnight, AKnave),
    one_role(BKnight, BKnave),
    says(AKnight, BKnave),
    says(BKnight, And(AKnight, BKnight))
)
```

Then add `("Puzzle 4", knowledge4)` to the `puzzles` list in `main()` and run the program again. It should report that A is a knight and B is a knave.

For a fourth character, also create its symbols and add them to the `symbols` list in `main()`.
