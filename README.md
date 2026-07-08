### Fang Zhiyuan

CUC · I clean up broken audio — noise, reverb, clipping, dropouts, and echo.

| the problem | the tool |
| :-- | :-- |
| noisy / reverberant / clipped / gapped speech | [revoice](https://github.com/olong75/revoice) |
| echo & double-talk on a live call | [echoquell](https://github.com/olong75/echoquell) |

- **revoice** — speech restoration: denoising, dereverberation, declipping, and packet-loss concealment, with PESQ / STOI-style evaluation.
- **echoquell** — acoustic echo cancellation: adaptive NLMS / RLS filtering + residual echo suppression, with double-talk detection and ERLE evaluation.

NumPy core, optional PyTorch backend — offline-first, CI green.
