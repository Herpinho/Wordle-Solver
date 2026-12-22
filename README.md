# Wordle Solver

**A Wordle bot that learned which letters to play by playing millions of games against itself.** On all 2,315 original Wordle answers, the trained model wins 99.1% of games, in 3.72 guesses on average.

```
TYING   salet → crony → tying
HEADY   salet → crony → beady → heady
FLUKE   salet → clone → glide → fluke
```

## How it works

- **It tracks every answer that is still possible.** It starts with all 2,315 answers. After each guess it keeps only those that would have produced the same colours. `words_matrix.npy` holds the colour pattern of each of the 14,855 allowed guesses against each answer, so this filtering is a single lookup.
- **It explores first.** For the first three guesses, while more than 50 answers are left, it plays the word from the full list whose letters score highest. Letters it has already tried count for a fifth. Words with repeated letters are worth less. If every remaining answer ends the same way (`_ight`, `_ound`…), it plays the word that tests as many of their letters as it can.
- **Then it goes for the answer.** From there it plays the remaining answer with the highest score.
- **The scores are learned.** The model is 130 weights, one for each letter in each of the five positions. The trainer plays random games and moves the weights of every guess up or down. The reward grows with how many answers the guess ruled out and how early the game was won.
- **It runs many generations.** `mass_gens.py` trains generation after generation from scratch. It keeps the best by win rate and by average guesses.

Letter-pair weights (`pair_weights.npy`) are trained alongside, but guessing doesn't use them yet.

## Results

With the weights in this repo, over every answer:

| Guesses | 1 | 2 | 3 | 4 | 5 | 6 | Lost |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Games | 0 | 138 | 880 | 902 | 306 | 68 | 21 |

That is 2,294 wins out of 2,315 (99.1%), and 3.72 guesses on average when a loss counts as 7.

## Run it

You need Python 3.10 or newer and NumPy 1.x. With NumPy 2 the solver stops with an `OverflowError`, because the letter-position indices are stored as `int8`.

```bash
pip install "numpy<2"
python wordle_solver.py   # 1) benchmark  2) train  3) watch it play
python wordle.py          # play it yourself in the terminal
python mass_gens.py       # train generations from scratch, keep the best ones
```

Training settings are in `config.py`: the learning rate, and the number of games per run (25,000,000 by default).

## Files

| File | What's in it |
| --- | --- |
| `model.py` | `WordleSolver`: answer filtering, guess choice, weight updates |
| `wordle_solver.py` | Menu: benchmark, training, and watching the model play |
| `trainer.py` | Training loop with a decaying learning rate |
| `mass_gens.py` | Trains generation after generation and saves the best weights |
| `wordle.py` | The game in the terminal, with coloured tiles |
| `data_loader.py`, `config.py` | Word lists and settings |
| `valid-wordle-words.txt` | The 14,855 allowed guesses |
| `shuffled_real_wordles.txt` | The 2,315 answers |
| `wordle_weights.npy`, `pair_weights.npy` | Trained weights |
| `words_matrix.npy` | Every guess's colour pattern against every answer |
