# cs50-ai

## Tic-Tac-Toe

Play Tic-Tac-Toe against an AI that picks the best move using minimax with alpha-beta pruning. With perfect play on both sides the game is a draw, so you can't beat the AI. If you make a mistake, it will beat you.

- `tictactoe.py`: the game logic and the minimax AI
- `runner.py`: the graphical interface (pygame)

### Requirements

- Python 3
- pygame

### How to run

1. (Optional) Create and activate a virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Start the game:

   ```bash
   python runner.py
   ```

4. In the window that opens, choose **Play as X** or **Play as O**. X always moves first. When the game ends, click **Play Again** to start a new one.
