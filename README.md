# cs50-ai

This repository is for practicing tasks from Harvard University's CS50_AI101 course.

## Minesweeper

Play Minesweeper yourself or let an AI play it. The AI stores what it knows as sentences such as `{A, B, C} = 1` ("exactly one of these cells is a mine") and combines them to work out which cells are safe and which are mines.

- `minesweeper.py`: the game logic and the AI
- `runner.py`: the graphical interface (pygame)

### Setup

You need Python 3. Create a virtual environment and install pygame:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Test it in the game

```bash
python runner.py
```

1. Click **Play Game**.
2. Click **AI Move** repeatedly. The terminal shows what kind of move each one was:

   | Message                                        | Meaning                                              |
   |------------------------------------------------|------------------------------------------------------|
   | `AI making safe move.`                         | The AI has proved that the cell is safe.             |
   | `No known safe moves, AI making random move.`  | Nothing can be proved, so the AI guesses.            |
   | `No moves left to make.`                       | Only mines are left. The AI flags them and wins.     |

3. Click **Reset** to start a new game.

You can also make moves yourself: left-click reveals a cell, right-click flags it as a mine. The AI learns from the cells you reveal too.

The AI does not win every game, because sometimes it has to guess. The first move is always a guess. It should only ever lose on a random move: if it hits a mine right after `AI making safe move.`, there is a bug.

### Test it without the window

This plays 1000 games on the default 8x8 board with 8 mines and stops with an error if a "safe" move hits a mine. It does not need pygame.

```bash
python3 -c "
from minesweeper import Minesweeper, MinesweeperAI

games, wins = 1000, 0
for _ in range(games):
    game, ai = Minesweeper(), MinesweeperAI()
    while True:
        safe = ai.make_safe_move()
        move = safe or ai.make_random_move()
        if move is None:
            assert ai.mines == game.mines, 'wrong mines found'
            wins += 1
            break
        if game.is_mine(move):
            assert safe is None, 'safe move hit a mine'
            break
        ai.add_knowledge(move, game.nearby_mines(move))
print(f'Won {wins} of {games} games')
"
```

Expect it to win roughly two thirds of the games. The exact number changes from run to run because the boards are random.
