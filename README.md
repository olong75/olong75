## Fang Zhiyuan

Graduate student at the **Communication University of China** (Beijing), working on
**speech restoration and acoustic echo cancellation** — the signal-processing side
of making real communication audio intelligible again.

My interest is the everyday failure modes of recorded and transmitted speech:
background noise, reverberant rooms, clipped loud passages, dropped VoIP packets,
and the echo a loudspeaker leaks back into a microphone. I build small, legible
toolkits that implement the classic DSP methods for these problems, pair them with
reproducible simulators and objective metrics, and keep everything **offline-first**
— no pretrained downloads, no services to call, no hidden randomness.

![Focus](https://img.shields.io/badge/focus-speech%20restoration%20%26%20AEC-1f6feb)
![Language](https://img.shields.io/badge/language-Python-3776ab?logo=python&logoColor=white)
![Core](https://img.shields.io/badge/core-NumPy-013243?logo=numpy&logoColor=white)
![Style](https://img.shields.io/badge/style-offline--first%20%C2%B7%20reproducible-2ea44f)
![License](https://img.shields.io/badge/license-MIT-green)

---

### Featured projects

| Project | What it does |
|---------|--------------|
| **[revoice](https://github.com/olong75/revoice)** | Single-channel speech restoration in Python — denoising (spectral subtraction / Wiener), dereverberation, declipping, and packet-loss concealment behind one small typed API, with simulators and SNR / segmental-SNR / LSD / STOI / PESQ-proxy evaluation. NumPy core, optional PyTorch backend. |
| **[echoquell](https://github.com/olong75/echoquell)** | An acoustic echo cancellation toolkit: NLMS / RLS / frequency-domain adaptive filters, Geigel and cross-correlation double-talk detection, a spectral residual-echo post-filter, and ERLE / misalignment evaluation on a seed-deterministic room simulator. Pure NumPy, WAV I/O from the standard library. |

Both are MIT-licensed, dependency-light, and designed so results reproduce from a
seed without any external audio.

---

### What the toolkits cover

**Speech restoration — [`revoice`](https://github.com/olong75/revoice)**

| Task | Method |
|------|--------|
| Denoising | spectral subtraction / Wiener gains |
| Dereverberation | spectral late-reverb suppression |
| Declipping | clipped-region cubic reconstruction |
| Packet-loss concealment | waveform-similarity extrapolation |
| Evaluation | SNR, segmental SNR, LSD, STOI & PESQ proxies |

**Echo cancellation — [`echoquell`](https://github.com/olong75/echoquell)**

- Adaptive filtering: normalised LMS, recursive least squares, and a
  frequency-domain (overlap-save) block filter
- Double-talk detection to freeze adaptation while the near-end talker speaks
- Residual echo suppression for what the linear stage cannot remove
- Evaluation via ERLE (global and time-varying), filter misalignment, and
  broadband echo suppression

---

### Interests

- Classical DSP for speech enhancement in real communication scenarios
- Reproducible, offline-first research code with objective, testable metrics
- Clear reference implementations that stay legible over clever ones

*Currently: extending the restoration and AEC toolkits and their evaluation harnesses.*
