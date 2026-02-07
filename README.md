# Atari Policy Gradient (REINFORCE) — Google Colab Notebook

A small educational project that trains an Atari agent (Gymnasium + ALE) using Policy Gradient (REINFORCE) and compares it against a random policy. The goal is to demonstrate a typical failure case of vanilla REINFORCE on sparse‑reward tasks.

## What’s inside
- Full pipeline in a single notebook: dependencies, training, evaluation, video recording.
- Trained policy vs random policy comparison on the same number of episodes.
- Best‑episode video recording and display (mp4).
- Short failure analysis explaining why REINFORCE underperforms.

## Files
- `atari_policy_gradient_colab.ipynb` — main Colab notebook.
- `best_policy.pt` — best model checkpoint (saved during evaluation).
- `best.mp4` — best recorded episode video.
- `README.md` — this file.


## How to run
1. Open `atari_policy_gradient_colab.ipynb` in Google Colab.
2. Run cells top‑to‑bottom.
3. Inspect metrics, the random baseline comparison, and the video.

## Notes
- Game: `ALE/SpaceInvaders-v5` (action space > 4).
- Training is intentionally short to show REINFORCE performing worse than random.

## License
Educational project. Free to use for demos and learning.
