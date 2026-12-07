# Signals & Systems — Weekly Coding Exercises

My work on the weekly coding problems for the Signals & Systems course. Each week has a short Jupyter notebook whose tasks go with that week's problem set: the concepts from the pen-and-paper problems are implemented in Python and checked with assert cells.

## Structure

```
Signals-Systems/
├── ex01/
│   ├── 01d_coding.ipynb                  # original exercise notebook
│   ├── 01d_coding_solutions.ipynb        # reference solutions
│   └── 01_coding_implementation.ipynb    # my implementation
├── ex02/
│   ├── 02d_coding.ipynb
│   ├── 02d_coding_solutions.ipynb
│   └── 02d_coding_implementation.ipynb
├── ex03/
│   ├── 03d_coding.ipynb
│   ├── 03d_coding_solutions.ipynb
│   └── 03d_coding_implementation.ipynb
├── ex04/
│   ├── 04d_coding.ipynb
│   ├── 04d_coding_solutions.ipynb
│   └── 04d_coding_implementation.ipynb
├── ex05/
│   ├── 05d_coding.ipynb
│   └── 05d_coding_solutions.ipynb
├── ex06/
│   ├── 06d_coding.ipynb
│   └── 06d_coding_solutions.ipynb
├── ex07/
│   ├── 07d_coding.ipynb
│   └── 07d_coding_solutions.ipynb
├── ex08/
│   ├── 08d_coding.ipynb
│   ├── 08d_coding_solutions.ipynb
│   └── data/
│       └── bidmc_03_pleth_60s.csv        # 60 s pulse (PPG) recording used in C2
├── ex09/
│   ├── 09d_coding.ipynb
│   ├── 09d_coding_solutions.ipynb
│   └── data/
│       ├── wrist_bike_32hz.csv           # wrist PPG + acceleration while cycling, used in C3
│       ├── ecg_beats.csv                 # reference heartbeats from the chest ECG
│       └── README (1).md                 # data source and license (PhysioNet, ODC-By)
├── ex10/
│   ├── 10d_coding.ipynb
│   └── 10d_coding_solutions.ipynb
├── ex11/
│   ├── 11d_coding.ipynb
│   └── 11d_coding_solutions.ipynb
├── ex12/
│   ├── 12d_coding.ipynb
│   └── 12d_coding_solutions.ipynb
├── cheatsheet/
│   ├── SaS_cheatsheet.tex                # LaTeX source of the exam cheat sheet
│   └── SaS_cheatsheet.pdf                # compiled cheat sheet
└── README.md
```

Each week gets its own `exNN/` folder with the same layout. The implementation notebook is added once I've worked through the week.

## Weeks

| Week | Folder | Topics |
|------|--------|--------|
| 1 | [ex01](ex01/) | Discrete-time signals: shifting and time reversal with an explicit origin, impulse decomposition, testing systems for linearity and time invariance |
| 2 | [ex02](ex02/) | Convolution from scratch vs. `np.convolve`, step response and causality of FIR systems, BIBO stability via partial sums of \|h[k]\|, single (FIR) vs. feedback (IIR) echo |
| 3 | [ex03](ex03/) | State-space realizations: simulating $(A,B,C,D)$ and extracting the impulse response, $h[n]=CA^{n-1}B$ with matrices and invariance under a change of state coordinates, linearization of a nonlinear tank around an equilibrium |
| 4 | [ex04](ex04/) | Discretization: forward Euler vs. exact discretization via the matrix exponential of an augmented matrix, stability of Euler across the step-size threshold $T_s = 2/\|a\|$, reconstruction error of the zero-order hold |
| 5 | [ex05](ex05/) | z-transform: pole-mode correspondence for a conjugate pole pair $r e^{\pm j\theta}$ (designing period and decay of the impulse response), magnitude of $H(z)$ over the complex plane and its peak on the unit circle |
| 6 | [ex06](ex06/) | Sampling and aliasing: folding a frequency into $[0, f_s/2]$ and checking it by sampling, building signals from sinusoidal components $(A, \Omega, \varphi)$ and their period, measuring the perceived pitch of a sampled frequency sweep (optional) |
| 7 | [ex07](ex07/) | Frequency response: evaluating $H(\Omega) = H(z)\rvert_{z=e^{j\Omega}}$ on a grid with `np.polyval`, linear phase and constant delay of the symmetric FIR filter $h = \{1, 2, 1\}$, transient vs. steady-state sinusoid response of a first-order system (optional) |
| 8 | [ex08](ex08/) | DFT and FFT: checking hand-computed DFTs with `np.fft`, reading the heart rate off the spectrum of a measured photoplethysmogram (BIDMC dataset), a simplified guitar tuner (optional): fundamental vs. strongest harmonic, bin spacing in cents, zero-padding for precise peak location and why it doesn't improve resolution |
| 9 | [ex09](ex09/) | Short-time Fourier transform: an `stft` checked against the hand results, a simplified song identifier (spectrogram, fingerprints from pairs of peaks, matching by votes, the time-frequency trade-off of the window length $N_w$), heart rate during exercise from a wrist PPG spectrogram (optional): pedalling line vs. heartbeat, frequency-range restriction and tracking |
| 10 | [ex10](ex10/) | Filter specification: checking filters against passband, stopband and delay bounds over the whole band with `signal.freqz`, choosing among three candidate filters for a drone controller, forward-backward (zero-phase) filtering with `signal.lfilter`, median vs. moving average on a signal with outliers (optional) |
| 11 | [ex11](ex11/) | FIR filter design: truncating the ideal low-pass/high-pass impulse response and checking it against a specification (shortest length, overshoot that stays at about 9 %), two filters with the same magnitude but different phase, central vs. backward difference as differentiators (accuracy vs. noise gain $\sqrt{\sum h[k]^2}$), recursive moving average and its single-precision rounding error (optional), tapering with the Hann window (optional) |
| 12 | [ex12](ex12/) | IIR filter design: a resonator that detects one telephone keypad tone (rejecting the neighbouring tones vs. settling time, range of the pole radius $r$), a Butterworth low-pass via the bilinear transform with and without pre-warping close to $f_s/2$, Euler vs. exact vs. bilinear discretization of a resonance and the Euler stability bound (optional), spacing vs. width of neighbouring equalizer bands (optional) |

## Cheat sheet

[cheatsheet/](cheatsheet/) holds my exam cheat sheet as LaTeX source and compiled PDF ([SaS_cheatsheet.pdf](cheatsheet/SaS_cheatsheet.pdf)). It's two A4 landscape pages of theory only (no worked examples), with one section per week, and currently covers weeks 1–12.

## Setup

You need Python 3 with NumPy, SciPy, Matplotlib and Jupyter.

```bash
pip install numpy scipy matplotlib jupyter
```

Open a notebook in VS Code or Jupyter and select a kernel that has these packages installed. Then run the cells from top to bottom. Each task ends with a check cell that prints a "passed" message when the implementation is correct.

## Working approach

Before running a check cell, predict its output on paper, as the notebooks suggest. Then try the problem in the exercise or implementation notebook before looking at the solutions.
