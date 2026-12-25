# Lec 1–5: Speech Fundamentals and Digital Speech Processing

## 0. Exam Facts

### 0.1 Past Papers

| Q1 statement, 2 marks | Asked | Key |
|---|---|---|
| frequency of the plotted sine | 2024 1.1, 2025 1.1 | ✅ 4 cycles in 20 ms → **200 Hz** |
| $F_0$ and pitch | 2024 1.2 | ✅ **higher $\boldsymbol{F_0}$ → higher pitch**<br>❌ unrelated, ❌ the same thing, ❌ higher $F_0$ → lower pitch |
| young and aged listeners perceive the same loudness | 2024 1.4 | ❌: aging raises the thresholds, most at high frequencies |
| sampling, quantization, Nyquist | 2024 1.3, 2025 1.2, 2024 final 1.10 | ✅ sampling: continuous → discrete **time** axis<br>✅ quantization: real value → one of a **finite set** of values<br>✅ content 0 to $f$ → $f_s$ **higher than $\boldsymbol{2f}$**<br>❌ "lower than 2f" |
| sampling rate for a commercial song | 2024 1.5 | ✅ **44 or 48 kHz**<br>❌ 8 kHz, ❌ 200 kHz, ❌ unrelated |
| frequency analysis, STFT | 2024 1.6, 2025 1.3, 2024 final 1.10 | ✅ similar to the human auditory system<br>✅ one promising way to analyze speech<br>✅ speech changes over time through $F_0$ and the vocal tract → STFT necessary<br>❌ "the STFT is not used" |
| source-filter model | 2024 1.7, 2025 1.4, 2024 final 1.10, 2026 1(e) | ✅ **convolution** of excitation and vocal-tract filter (its **impulse response**)<br>✅ filter = the vocal tract's **acoustic transfer function**, characterizes voiced sounds like vowels<br>✅ its resonances shape the **spectral envelope**: the formants<br>✅ vowel changed by the **vocal-tract shape**<br>✅ pitch and timbre varied **approximately independently**<br>❌ additive, ❌ only the vocal folds, ❌ vowel changed by the vocal folds<br>❌ voiced excitation = a **pure cosine** |
| masking, hearing threshold, cochlea | 2026 1(g) | ✅ frequency masking: a nearby sound below the **masked threshold** inaudible<br>✅ temporal: inaudible shortly **before** (backward) or **after** (forward)<br>✅ absolute threshold: minimum level vs frequency **in quiet**, most sensitive around **a few kHz**<br>❌ high frequencies peak near the **apex**: the **base** |

| Problem | Asked | Answer |
|---|---|---|
| number of frames | 2025 Q2a, 2024 Q2a | **211**, **148** |
| Nyquist frequency, condition, levels | 2025 Q2b, 2026 Q2a | $f_\text{Nyquist} = \frac{f_s}{2}$: 16 kHz → **8 kHz**<br>$f_s > 2B$: $16 > 2 \times 6$ kHz ✅<br>3 bits → **8** levels |
| magnitude spectrum, window size, hop size | 2026 Q2b | strengths of the frequency components<br>one frame's length, start to start ≠ overlap |
| Hamming vs rectangular window | 2025 Q2c, 2026 Q2c | tapered vs equal weights → wider main lobe, much lower side lobes, less leakage<br>windowing → **convolution** in frequency |
| convolution values | 2025 Q2d, 2026 Q2d | $(F*G)[0] = 1$, $(F*G)[1] = 3$<br>$y = [2, 5, 5, 6]$ |
| why short-time Fourier analysis | 2024 Q2b | non-stationary speech → short quasi-stationary frames → spectrogram |

### 0.2 Sound

- **Natural language**: **speech** (spoken) / **text** (written)
- **Sound**:
  - physical: a **vibration** → an **acoustic wave** (pressure variation) through a **medium** (gas / liquid / solid)
  - psychophysical: its **reception** + **perception** by the brain
  - gas, plasma, liquid: **longitudinal** waves = compression waves
  - microphone signal $x(t)$: physical → after the auditory system: perceptual
- **Sinusoid**, $A$ amplitude, $\phi$ phase, $T$ period:

  $$
  x(t) = A\cos(2\pi ft + \phi) \qquad f = \frac{1}{T} = \frac{\#\text{cycles}}{\text{duration}} \qquad \omega = 2\pi f
  $$

  - **why sines and cosines**:
    1. mass on a spring: restoring force $\propto$ displacement → $\ddot q + \omega^2 q = 0$ → only $A\cos(\omega t + \phi)$
    2. sound pressure: the **wave equation** → travelling sinusoids, $f\lambda = c$
    3. periodic sound = a sum of sinusoids at $kF_0$ (**Fourier series**) → the frequency view
    4. Euler: $e^{j\theta} = \cos\theta + j\sin\theta$ → the DFT measures each sinusoid
  - voiced vowel: the folds' repeating cycles + a stable tract → **quasi-periodic**:

    $$
    x(t) = \sum_{k=1}^{\infty} A_k\cos(2\pi kF_0t + \phi_k)
    $$

- **Physical → perceptual**, arrow width = strength:

  <img src="assets/svg-physical-perceptual.svg" alt="Physical to perceptual, arrow width = strength: frequency to pitch, intensity to loudness, time variation and spectrum to timbre thick; others medium or thin" style="width:400px;" />

  - frequency → pitch, intensity → loudness: **far from linear**
  - **higher $\boldsymbol{F_0}$ → higher pitch**: related ≠ the same thing
  - pitch $\propto \log f$
- **Loudness** vs intensity, volume:
  - volume ↑ → loudness ↑, by a different degree per listener
  - equal SPL → loudest at **mid frequencies**
  - the same $F_0$ + more energy in higher harmonics → louder
  - aging: thresholds ↑, **most at high frequencies** → upper limit ↓ → young ≠ aged loudness
  - energy, power (acoustic) ≠ loudness (perceptual)

| | intensity | volume | loudness |
|---|---|---|---|
| what | power per unit area | absolute sound level | strength of the perception |
| measure | **objective** | **measured**, the same for all | **perceived** per listener, non-linear |

- **Level** in dB = a log ratio ← power spans an enormous range, perception follows relative change:

  $$
  \begin{gathered}
  \Delta L = 10\log_{10}\frac{P_2}{P_1} = 20\log_{10}\frac{A_2}{A_1}\ \text{dB} \qquad P \propto A^2 \\
  L_p = 20\log_{10}\frac{p_\text{rms}}{p_\text{ref}}\ \text{dB SPL} \qquad p_\text{ref} = 2 \times 10^{-5}\ \text{Pa}
  \end{gathered}
  $$

| ratio | 2 | 10 | 100 | $10^6$ |
|---|---|---|---|---|
| power | **+3 dB** | +10 dB | +20 dB | **+60 dB** |
| amplitude | **+6 dB** | +20 dB | +40 dB | +120 dB |

- **Harmonics**: a periodic signal's components at $kF_0$, spacing $F_0$
  - the fundamental $F_0$ → **pitch**
  - **timbre** 音色 = sound quality, independent of pitch and loudness:
    - ← the **envelope** (amplitude over time): strongly
    - ← the **spectrum** (relative harmonic strengths)
    - → two instruments, the same note and loudness → different sounds
  - relative phase: the ear is **insensitive**
- **Waveform, spectrum, spectrogram**: views of the same signal
  - formants: $F_1$ ↑ for **open** vowels, $F_2$ ↑ for **front** vowels

| | waveform | spectrum | spectrogram |
|---|---|---|---|
| axes | pressure vs **time** | magnitude vs **frequency**, one interval | frequency vs **time**, darkness = energy |
| shows | when the pressure changes<br>periodic parts hidden | how strongly each frequency is present | one spectrum per short frame, side by side |
| voiced speech | one period $T_0$ → $F_0 = \frac{1}{T_0}$<br>$T_0$: the whole pattern's repeat, fast wiggles ❌ | harmonic **spacing** = $F_0$ = GCD of the peaks<br>envelope **peaks** = formants | formants = dark horizontal bands |

### 0.3 Speech Production

- **Speech**: a **source** (vibrations) + a means of **shaping** them into words
  - the process or the signal
  - **utterance**: one concrete, meaningful stretch of speech, with a beginning and an end, silence around it not required
  - production: intention → sentence → word sequence → physiological movements → speech sounds
- **Speech organs**, energy → source → filter → radiation:

| | lungs | vocal folds (larynx 喉) | vocal tract | lips, nostrils |
|---|---|---|---|---|
| role | energy | **source** | **filter** | radiation |
| gives | airflow, **inaudible** | voiced: vibrating → quasi-periodic **pulses**, $F_0$ + harmonics<br>unvoiced: still → turbulence noise | resonances = **formants** 共振峰 | the sound, into the air |

- **Vocal folds**:
  
  - **glottis** 声门 = the opening between the folds
  - $F_0$ ← fold **tension**, **pressure difference** across the folds: intentional
  - $F_0$ ← fold **length and mass** ← body size → children, females higher
  - source → periodic or noise-like + most of the pitch information
- **Vocal tract** = oral tract (larynx + pharynx 咽 + oral cavity) + nasal tract (nasal cavity, velum 软腭 lowered):
  - shape (tongue, jaw, lips, velum) → resonances → the **vowel**, $F_0$ unchanged
  - **resonance** = a natural frequency, set by physical parameters
  - **consonant** = partial or full **obstruction**:
    - **fricative** 擦音: narrow gap → turbulence
    - **plosive** 爆破音: full, temporary closure → release
- **Source-filter model** = a **convolution**:

  <img src="assets/svg-source-filter.svg" alt="Source spectrum G (harmonics kF0) times vocal-tract filter H (formant peaks) equals output spectrum X = GH" style="width:420px;" />

  $$
  \begin{gathered}
  x = g * h * r \iff X = G\,H\,R \\
  \lvert X(kF_0) \rvert = \lvert G(kF_0)\,H(kF_0) \rvert \\
  \text{speech} = \text{source} \times \text{vocal tract} \times \text{lip radiation}
  \end{gathered}
  $$

  - additive ❌: additive only after the log
  - filter = the vocal tract's **acoustic transfer function** → characterizes voiced sounds like vowels
    - in time: its **impulse response** $h$
    - its resonances shape the **spectral envelope**: the formants
  - vowel ← **vocal-tract shape** ✅, ← vocal folds ❌
  - models the source **and** the filter
  - formant ≠ harmonic: the tract response emphasizes some harmonics, suppresses others
- **$\boldsymbol{F_0}$ vs formants**: ≈ independent → pitch and **timbre** vary ≈ independently, the model's practical value
  - slide: a resonance boosts a harmonic above the fundamental → "the perceived pitch is then the frequency of the harmonic"

| | $F_0$, harmonics $kF_0$ | formants $F_1, F_2, F_3$ |
|---|---|---|
| property of | the **source**: vocal folds | the **filter**: vocal-tract shape |
| answers | how quickly the source repeats → **pitch** | which regions are amplified → **vowel identity** |
| in the spectrum | the harmonics' **spacing** | the **envelope's peaks** |
| integer multiples of $F_0$ | ✅ | ❌ in general |
| change it → | same vowel, another pitch | another vowel, same pitch |

- **Prosody** 韵律 = intonation, rhythm, stress, timing ← pitch, duration, stress
  - intonation ← the **trajectory** of perceived pitch, one fixed $F_0$ ❌
  - the same words + another $F_0$ contour, timing → statement / question / emphasis / emotion
  - $F_0$ **semi-continuous**: absent when unvoiced
    - pitch-track gap = no reliable voicing found, $F_0 = 0$ ❌
  - **tune** = a pitch pattern realizing an intonation

| | tone | intonation |
|---|---|---|
| pitch over | a **syllable** | a **phrase or utterance** |
| signals | **word meaning**, grammatical form: Mandarin mā, má, mǎ, mà | statement vs question, focus, attitude |

### 0.4 Speech Perception

- **Speech chain**: speaker linguistic → physiological → acoustic → listener physiological → linguistic
  - **auditory feedback** to the speaker's own ear
  - listening = speaking reversed, only approximately
  - **machine speech chain**: ASR, TTS

| level | speaker | listener |
|---|---|---|
| linguistic | linguistic intention | linguistic units → the intent<br>via linguistic knowledge + context |
| physiological | motor nerves → articulatory movement | ear, auditory nerve → neural activity |
| acoustic | the wave from the lips, nostrils | the same wave, through the air |

- **Perception ≠ simple inverse**: no fixed one-to-one lookup from waveform to word
  - many waveforms (speakers, rates, accents, environments) → one message
  - one pattern → several readings (context)
- **Black box**: controlled acoustic input → listener's response (**psychophysical observations**) → thresholds, masking
  - neural mechanism: unobserved
- **Ear**: pinna 耳廓 → ear canal → eardrum → malleus 锤骨 → incus 砧骨 → stapes 镫骨 → cochlea 耳蜗 (hair cells) → auditory nerve
  - **basilar membrane** 基底膜: base → **high** $f$, apex → **low** $f$ → **frequency analysis** ≈ the auditory system
  - **auditory system**:
    1. ear: acoustic signal → **neural representation**
    2. **neural transduction** to the auditory nerve
    3. brain → the perceived sound
- **Hearing**: 20 Hz – 20 kHz
  - threshold in quiet = **absolute threshold** $T_q(f)$: lowest at **mid frequencies** ≈ a few kHz, ↑ at very low and very high $f$
- **Masking**: a strong **masker** raises the detection threshold of a weaker **maskee**:

  <img src="assets/svg-masking.svg" alt="Frequency masking over the threshold in quiet: masker at 1 kHz, masking curve wider above, a masked tone under it, a heard tone at 3.5 kHz; temporal masking: masker at 0 ms, backward maskee before, forward maskee after" style="width:420px;" />

  $$
  \text{heard} \iff L > \max\{T_q(f),\ M(f, t)\}
  $$

  - **perceptual coding**: fewer bits below the masking threshold → quantizer noise hidden
    - built on **auditory characteristics**, a source model ❌

| | frequency (simultaneous) masking | temporal masking |
|---|---|---|
| around the masker's | **frequency** | **time** |
| reach | strongest for nearby frequencies | **forward**: shortly after<br>**backward**: a short interval before |

- **Two ears**:
  1. **localization** ← loudness and time differences
  2. **cancellation**: focus on one source among many
- **Intelligibility** ←
  1. individual sounds: **distinctive features**
  2. **predictability**: digits > words in sentences > nonsense syllables

### 0.5 Digital Speech Processing

- **Processing chain**:

  $$
  \begin{gathered}
  \text{sound pressure} \to \text{voltage} \to \text{sampling, quantization} \\
  \to \text{windowed frames} \to \text{DFT per frame} \to \text{spectrogram}
  \end{gathered}
  $$

- **Digitizing**, two approximations:

| | sampling | quantization |
|---|---|---|
| discretizes | **time**: continuous → discrete time axis | **amplitude**: real value → one of a **finite set** |
| parameter | $f_s = \frac{1}{T_s}$ samples per second | $b$ bits → $2^b$ levels |
| error | aliasing | quantization error: bits ↑ → error ↓, bit rate ↑ |

- **Samples**, $D$ the duration:

  $$
  \begin{gathered}
  x[n] = x(nT_s) \qquad N_x = D \cdot f_s \\
  \text{bit rate} = f_s \cdot b \cdot \text{channels}
  \end{gathered}
  $$

  - 16 kHz, 16 bit, mono → 256,000 bit/s
- **Nyquist**, $B$ the highest frequency:

  $$
  \begin{gathered}
  f_\text{Nyquist} = \frac{f_s}{2} \qquad f_s > 2B \\
  f_\text{alias} = \lvert f - kf_s \rvert \le \frac{f_s}{2}
  \end{gathered}
  $$

  - $f_\text{Nyquist}$ = the highest frequency represented
  - $f_s > 2B$ → exact reconstruction: **more than 2 samples per cycle**
    - $f_s = 2B$ ❌: the samples may all fall on zero crossings
  - above $\frac{f_s}{2}$ → **aliasing**: a wrong lower frequency, 16 kHz → Nyquist 8 kHz → 10 kHz appears at 6 kHz
  - **anti-aliasing low-pass filter before sampling** ← real signals are not band-limited
  - **choosing $\boldsymbol{f_s}$**:
    - telephone 8 kHz, music **44.1 / 48 kHz** ($> 2 \times 20$ kHz)
    - $f_s$ ↑ → ASR accuracy ↑ automatically ❌
    - ASR training ≠ test rate → resample
- **Why short-time analysis**:
  1. speech is **non-stationary**: $F_0$ and the vocal tract change, 5–10 sounds per second
  2. one DFT of the utterance → mixes all phones and transitions, loses **when**
  3. 20–30 ms frames → **quasi-stationary**
  4. a DFT per frame → **spectrogram**: harmonics, formants over time
  - frequency analysis: promising ✅, STFT used ✅
- **Frames**, in samples (s, ms × $f_s$):

  $$
  \begin{gathered}
  x_m[n] = x[mN_h + n]\,w[n] \\
  \#\text{frames} = 1 + \left\lfloor \frac{N_x - N_w}{N_h} \right\rfloor
  \end{gathered}
  $$

  - 3 parameters:
    1. **window size** $N_w$: one frame's length
    2. **hop size** $N_h$ (frame shift): start to start ≠ the overlap $N_w - N_h$
    3. **window shape** $w[n]$: the weighting within each frame
  - $N_h < N_w$ → overlap → the spectrum updated more often, smoother
  - common: 20–30 ms window, 10 ms hop, by task and $f_s$
  - $\frac{D}{\text{hop}}$ ❌: counts frames past the end
- **Windows** $w[n]$, $0 \le n \le N - 1$:
  - rectangular → abrupt edges → **discontinuities** → extra frequency content in the DFT: **spectral leakage**
  - Hamming, Hann taper → smaller discontinuities → less leakage
  - trade-off: side lobes ↓ (less leakage) ↔ main lobe ↑ (nearby frequencies blur)
  - side-lobe level ← the **shape**, ⟂ length
  - main-lobe width ∝ $\frac{1}{\text{length}}$

| | rectangular | Hamming | Hann |
|---|---|---|---|
| $w[n]$ | 1 | $0.54 - 0.46\cos\frac{2\pi n}{N - 1}$ | $0.5 - 0.5\cos\frac{2\pi n}{N - 1}$ |
| weights | **equal**: abrupt edges | taper to 0.08 | taper to 0 |
| main lobe | **narrow**: finer frequency resolution | about 2× wider | wider |
| side lobes | **high** → strong **leakage** | **low**: −40 dB | low |

- **Window length**: a fundamental trade-off
  - frame energy, no perfect value:

    $$
    T_0 < \frac{N_w}{f_s} < \text{one sound}
    $$

    - $T_0$: 20 samples (500 Hz, child, female) to 250 (40 Hz, low male) at 10 kHz → compromise $N_w$ = **100–200 samples**
  - bigger plot, zero-padding → denser bins, the same resolution

| | long window | short window |
|---|---|---|
| frequency resolution | **fine** | coarse |
| time localization | **poor**, less likely stationary | good: follows rapid changes |
| voiced spectrum | **narrowband**: harmonics | **wideband**: formants |

- **DFT**: the frame vs $N$ complex sinusoids, bin $k$:

  $$
  \begin{gathered}
  X[k] = \sum_{n=0}^{N-1} x[n]\,e^{-j2\pi kn/N} \\
  x[n] = \frac{1}{N}\sum_{k=0}^{N-1} X[k]\,e^{j2\pi kn/N} \\
  f_k = \frac{kf_s}{N} \qquad \Delta f = \frac{f_s}{N} \qquad X[N - k] = X^*[k]
  \end{gathered}
  $$

  - $\lvert X[k] \rvert$ magnitude, $\angle X[k]$ phase, $\lvert X[k] \rvert^2$ power
  - a component → a peak at its frequency, height ∝ its amplitude
  - real frame: conjugate symmetry → bins $0, \dots, \frac{N}{2}$ suffice, DC to Nyquist
    - bins $k$ and $N - k$ hold $\pm f_k$: $\lvert X \rvert$ mirrored around $\frac{N}{2}$, the complex values conjugate
    - kernel $e^{-j2\pi kn/N}$: a conjugate analysis function, a $-f$ component ❌
  - **FFT** = a fast algorithm for **the same DFT values**: complexity, implementation
  - 25 ms at 16 kHz → $N = 400$, zero-padded to 512 → bins 31.25 Hz apart, **resolution** still 40 Hz
- **Convolution**: a linear system = its **impulse response** $h$:

  $$
  \begin{aligned}
  y[n] = (x * h)[n] &= \sum_{m=-\infty}^{\infty} x[m]\,h[n-m] \\
  &= \sum_{m=-\infty}^{\infty} h[m]\,x[n-m]
  \end{aligned}
  $$

  1. **flip** $h$
  2. **slide** it by $n$
  3. **multiply** the overlap, missing values = 0
  4. **sum**
  - output: length $\text{len}(x) + \text{len}(h) - 1$, start = $x$'s start + $h$'s start
  - 2nd form: weights $h[m]$ on the current and past inputs, $h = [1, 2]$ → $y[n] = x[n] + 2x[n-1]$
- **Convolution theorem**, $N$-point circular convolution:

  $$
  (x \circledast h)[n] = \sum_{m=0}^{N-1} x[m]\,h[(n - m) \bmod N]
  $$

  - DFT products → **circular** convolution → zero-pad to $N \ge \text{len}(x) + \text{len}(h) - 1$ for the linear one

| operation | time | frequency |
|---|---|---|
| **filtering** (source-filter) | convolution $x * h$ | multiplication $X\,H$ |
| **windowing** | multiplication $x\,w$ | convolution $\frac{1}{N}X \circledast W$ |

- **Why windowing changes the spectrum**: every component spread by the window spectrum
  - main-lobe width → nearby frequencies blur
  - side-lobe height → **leakage** into distant bins
- **STFT** = a windowed DFT of every frame → magnitude or power, usually log → **spectrogram**:

  $$
  X_m[k] = \sum_{n=0}^{N-1} x[mN_h + n]\,w[n]\,e^{-j2\pi kn/N}
  $$

  - time horizontal, frequency vertical, colour = magnitude
  - horizontal bands (voiced) → harmonics or formants, by the resolution
  - vertical changes → onsets, transitions
  - dark gaps → silence, closures
  - axes and colour scale: check first

### 0.6 Question | Method

| Question | Method |
|---|---|
| frequency of a plotted wave | $f = \frac{\#\text{cycles}}{\text{duration}} = \frac{1}{T}$<br>4 cycles in 20 ms → **200 Hz** |
| # samples, bits, bytes, levels | $N_x = D \cdot f_s$<br>bits $= N_x \cdot b \cdot \text{channels}$, bytes $= \frac{\text{bits}}{8}$<br>levels $= 2^b$: 3 bits → 8<br>fewer bits, lower $f_s$ → **lossy** |
| # frames | 1. s, ms × $f_s$ → samples: $N_x$, $N_w$, $N_h$<br>2. $1 + \lfloor\frac{N_x - N_w}{N_h}\rfloor$<br>2025: $1 + \lfloor\frac{44000 - 2000}{200}\rfloor =$ **211**<br>2024: $1 + \lfloor\frac{24000 - 480}{160}\rfloor =$ **148** |
| Nyquist frequency, minimum $f_s$ | $f_\text{Nyquist} = \frac{f_s}{2}$, $f_s > 2B$<br>$B$ = the highest frequency, the bandwidth ❌ |
| aliased frequency | $f > \frac{f_s}{2}$ → $\lvert f - kf_s \rvert \le \frac{f_s}{2}$<br>10 kHz at $f_s = 16$ kHz → **6 kHz**<br>explain: above $\frac{f_s}{2}$ → a wrong lower frequency → low-pass first |
| Hamming vs rectangular | tapered vs equal weights<br>→ main lobe 2× wider, side lobes much lower → less leakage |
| why windowing changes the spectrum, leakage | $x[n]\,w[n] \iff \frac{1}{N}X \circledast W$: each component spread by $W$<br>main lobe → blur, side lobes → leakage<br>abrupt edges → discontinuities → leakage |
| window length | long → narrowband: harmonics, $F_0$<br>short → wideband: formants, rapid transitions |
| convolution by hand | flip → slide → multiply → sum, missing values 0<br>$[1, 1, 1] * [1, 2] = [1, 3, 3, 2]$, length $3 + 2 - 1$ |
| DFT bin frequency, resolution | $f_k = \frac{kf_s}{N}$, $\Delta f = \frac{f_s}{N}$<br>$k > \frac{N}{2}$ → $\frac{(k - N)f_s}{N}$, the mirror of bin $N - k$<br>zero-padding: denser bins, the same resolution |
| dB change | power × $r$ → $+10\log_{10}r$ dB<br>amplitude × $r$ → $+20\log_{10}r$ dB<br>2 equal sources → +3 dB<br>$\Delta L$ → power × $10^{\frac{\Delta L}{10}}$ |
| why sin/cos | 1. mass-spring → $\ddot q + \omega^2 q = 0$ → sinusoids<br>2. wave equation → travelling sinusoids<br>3. periodic sound = Fourier series at $kF_0$<br>4. Euler → the DFT measures each sinusoid |
| why short-time analysis | non-stationary → 20–30 ms quasi-stationary frames<br>→ a DFT per frame → spectrogram |
| what changes $F_0$, formants | vocal folds: tension, pressure, size → $F_0$, pitch<br>tract shape, $c$ (helium) → formants, vowel, timbre |
| read $F_0$, formants off a plot | waveform: $F_0 = \frac{1}{T_0}$, the whole pattern's period<br>spectrum: peak spacing = $F_0$, envelope peaks = formants<br>spectrogram: dark horizontal bands = formants |
| same pitch, different voices | **timbre**: lines at the same $kF_0$, other relative heights |
| uniform tube, closed at one end | $F_1 = \frac{c}{4\ell}$, then odd multiples $3F_1$, $5F_1$, $7F_1$<br>$\ell$ ↑ → every formant ↓, area: no effect |
| heard or masked | $\text{heard} \iff L > \max\{T_q(f),\ M(f, t)\}$<br>outside 20 Hz – 20 kHz → ❌<br>in a louder sound's critical band → masked |
| loudest of equal-level tones | the largest $L - T_q(f)$ → the $T_q$ dip, about 3–4 kHz on the figure; of 100 Hz / 1 kHz / 10 kHz → 1 kHz |

## 1. Sound

- ==**Natural language**==: **speech** (spoken) or **text** (written)
- ==**Longitudinal waves**== (compression waves): how sound travels through gases, plasma and liquids

> [!NOTE]
>
> **Q. What is sound?** *(slide question, OpenStax University Physics 17)*
>
> ==**Sound**==:
>
> 1. **physical**: a **vibration** propagating as an **acoustic wave** through a **medium** (gas, liquid, solid)
> 2. **psychophysical**: the **reception** of such waves and their **perception** by the brain

> [!NOTE]
>
> **Q. Which of the following statements are true of sound waves? Identify all that apply.**
>
> **A. A sound wave is a mechanical wave.**
>
> **B. A sound wave carries energy without carrying matter.**
>
> C. Sound can travel through a vacuum.
>
> **D. A sound wave is a pressure wave: the pressure fluctuates over time.**
>
> E. A sound wave is a transverse wave.
>
> F. To hear a tuning fork, its tines must move air all the way to the ear.
>
> G. Most, but not all, sound waves come from a vibrating object.
>
> H. To be heard, a sound must displace the air near the ear by a lot, at least a centimetre. *(Physics Classroom review, OpenStax University Physics 17)*
>
> A ✅: it needs a medium
>
> B ✅: each particle oscillates about its own position
>
> C ❌: a vacuum has no particles
>
> D ✅: compressions and rarefactions = high and low pressure
>
> E ❌: longitudinal
>
> F ❌: only the disturbance travels
>
> G ❌: every sound comes from a vibration
>
> H ❌: everyday sounds move the particles by $\le 1$ mm

### 1.1 Sinusoids

- ==**Sinusoid**==:

  $$
  x(t) = A\cos(2\pi ft + \phi) \qquad f = \frac{1}{T} \qquad \omega = 2\pi f
  $$

  - ==**amplitude**== $A$: the largest pressure swing
  - ==**phase**== $\phi$: the starting point of the cycle
  - ==**period**== $T$: seconds per cycle
  - ==**angular frequency**== $\omega$: radians per second
- **Why sines and cosines**, the mechanism:

  $$
  \begin{gathered}
  \ddot q + \omega^2 q = 0 \implies q(t) = A\cos(\omega t + \phi) \\
  e^{j\theta} = \cos\theta + j\sin\theta
  \end{gathered}
  $$

  - a sine's second derivative reproduces itself → the oscillator's only solution
  - the pressure at one microphone oscillates the same way
  - Euler's formula → the Fourier transform measures each sinusoid

> [!NOTE]
>
> **Q. What are pitch and frequency in human speech?** *(slide question, Dartmouth Math 5 2008 final)*
>
> - pitch: **perceived** highness or lowness
> - frequency: **physical** repetition rate, in Hz: frequency ↑ → pitch ↑

> [!NOTE]
>
> **Q. In the presence of a continuous tonal drive from a distant loudspeaker, the absolute pressure at a point Q in space is plotted as a function of time:**
>
> - **for $\boldsymbol{-0.2 < t < 1.1}$ ms, a sinusoid between 99,998 and 100,002 Pa**
> - **the sound pressure is zero at $\boldsymbol{t = 0, 0.5, 1}$ ms**
>
> **What is the frequency $\boldsymbol{f}$ in Hz of the continuous tone?** *(MIT 6.551J PS1)*
>
> $$
> \frac{T}{2} = 0.5\ \text{ms} \implies T = 1\ \text{ms} \implies f = \frac{1}{T} = \boldsymbol{1000\ \textbf{Hz}}
> $$

> [!NOTE]
>
> **Q. A tuning fork vibrates at 512 Hz, and sound travels at 345 m/s. How many wave peaks reach the eardrum of a nearby person in 2 s?**
>
> About 225.
>
> About 450.
>
> Slightly over 500.
>
> **Slightly over 1,000.** *(OpenStax Physics 14)*
>
> $$
> \text{peaks} = ft = 512\ \text{Hz} \times 2\ \text{s} = \boldsymbol{1024}
> $$
>
> 345 m/s: a distractor

### 1.2 Physical and Perceptual Properties

<img src="assets/svg-physical-perceptual.svg" alt="Physical to perceptual, arrow width = strength: frequency to pitch, intensity to loudness, time variation and spectrum to timbre thick; others medium or thin" style="width:400px;" />

| Physical: measured | Perceptual: per listener |
|---|---|
| ==**frequency**==: repetition rate, Hz | ==**pitch**==: perceived highness or lowness |
| ==**intensity**==: power per unit area | ==**loudness**==: the listener's response |
| **spectrum**, **envelope** | **timbre** 音色: sound quality |

> [!NOTE]
>
> **Q. 1.2 [2] The fundamental frequency is the frequency of the vocal code/fold excitation. Which of the following statements is true?**
>
> a) The fundamental frequency and the pitch are unrelated.
>
> b) The fundamental frequency and the pitch are the same thing.
>
> **c) The higher the fundamental frequency, the higher the pitch.**
>
> d) The higher the fundamental frequency, the lower the pitch. *(2024 midterm)*
>
> a) ❌: pitch is the **perception** of $F_0$
>
> b) ❌: $F_0$ is **physical** (Hz), pitch is **perceived**
>
> c) ✅
>
> d) ❌: low pitch ⟺ low frequency

> [!NOTE]
>
> **Q. Which of the following statements is correct?**
>
> <img src="assets/lec02-mid25-signal.png" alt="A sine wave with 4 cycles marked in the first 20 ms and 20 cycles in 100 ms" style="zoom:50%;" />
>
> **Which of the following statements is true?**
>
> A) Frequency of the signal is 1000Hz
>
> **B) Frequency of the signal is 200Hz**
>
> C) Frequency of the signal is 100Hz.
>
> D) Frequency of the signal is 50Hz. *(2025 midterm, 2024 midterm)*
>
> $$
> f = \frac{4\ \text{cycles}}{0.02\ \text{s}} = \boldsymbol{200\ \textbf{Hz}}
> $$
>
> 2024 midterm, same figure: c) 200 Hz.

> [!NOTE]
>
> **Q. Which of the following are measurable: amplitude, loudness, frequency, timbre, envelope, spectral content, pitch? Which are perceptions?** *(Understanding Sound 2.7)*
>
> - measurable: **amplitude, frequency, envelope, spectral content**
> - perceptions: **loudness, pitch, timbre**

> [!NOTE]
>
> **Q. What is the main physical attribute of a sound that affects our perception of its pitch? What other attributes play a role?**
>
> **What is the main physical attribute of a sound that affects our perception of its loudness? What other attributes play a role?**
>
> **What physical attributes of sound affect our perception of timbre?** *(Understanding Sound 2.7)*
>
> - main attribute: the **thick** arrow into each percept
> - others: the **thinner** arrows, thicker = stronger

> [!NOTE]
>
> **Q. A note is produced by blowing air into an organ pipe. If the player blows slightly harder, the sound wave most probably increases in ==amplitude==.**
>
> **a. amplitude**
>
> b. frequency
>
> c. pitch
>
> d. speed
>
> e. wavelength *(Physics Classroom review)*
>
> a. ✅: more energy → larger amplitude → louder
>
> b., c. ❌: the pipe sets the frequency, hence the pitch
>
> d., e. ❌: set by the air and the frequency

> [!NOTE]
>
> **Q. Musical intervals.** *(Understanding Sound 2.5, Foundations of Phonetics Ch. 14)*
>
> **(a) What is the frequency of the note two octaves above a note with a frequency of 300 Hz?**
>
> $$
> 300 \times 2^2 = \boldsymbol{1200\ \textbf{Hz}}
> $$
>
> **(b) One note is 200 Hz higher than another note. What is the musical interval between the notes?**
>
> **Unknown**: one difference, many ratios:
>
> $$
> \frac{400}{200} = 2\ \text{(octave)} \qquad \frac{2200}{2000} = 1.1
> $$
>
> **(c) Which is a larger musical interval: from 1000 Hz to 2000 Hz, or from 2000 Hz to 3000 Hz?**
>
> **1000 → 2000 Hz**:
>
> $$
> \frac{2000}{1000} = 2 > \frac{3000}{2000} = 1.5
> $$

### 1.3 Waveform, Spectrum, Spectrogram

<img src="assets/lec02-time-frequency.png" alt="Two sinusoids and their sum seen from the time axis as waveforms and from the frequency axis as two spectral lines" style="zoom:45%;" />

- the figure: **two descriptions of the same signal**
- ==**Waveform**==: amplitude or pressure vs **time**
  - shows when the pressure changes, hides periodic components
- ==**Spectrum**==: magnitude (or power) vs **frequency**, over one short interval
  - shows how strongly each frequency is present
- ==**Spectrogram**==: one spectrum per short frame, side by side, as speech changes continuously

### 1.4 Intensity, Loudness, Volume

- ==**Volume**==: an **absolute**, measurable sound level, the same for all

> [!NOTE]
>
> **Q. What are intensity and loudness?** *(slide question)*
>
> - intensity: **objective**, sound power per unit area
> - loudness: **subjective**, the ear's perception, non-linear in intensity

> [!NOTE]
>
> **Q. Young listener and aged listener perceive the same loudness.**
>
> a) True
>
> **b) False** *(2024 midterm)*
>
> b) ✅: aging raises the hearing thresholds, most at high frequencies → the same sound is less loud for the aged listener.

> [!NOTE]
>
> **Q. Loudness = volume?** *(slide question)*
>
> ❌: volume **measured**, loudness **perceived** per individual

### 1.5 Decibel

- ==**Decibel**==: a logarithmic unit for a **ratio**:

  $$
  \begin{gathered}
  \Delta L = 10\log_{10}\frac{P_2}{P_1}\ \text{dB} \\
  \Delta L = 20\log_{10}\frac{A_2}{A_1}\ \text{dB} \qquad (P \propto A^2)
  \end{gathered}
  $$

  - amplitude ×2 = power ×4 → $10\log_{10}4 \approx$ **+6 dB**
- ==**Sound pressure level**==, relative to the reference pressure in air:

  $$
  \begin{gathered}
  p_\text{rms} = \sqrt{\frac{1}{N}\sum_{n=0}^{N-1} p[n]^2} \\
  L_p = 20\log_{10}\frac{p_\text{rms}}{p_\text{ref}}\ \text{dB SPL}, \quad p_\text{ref} = 2 \times 10^{-5}\ \text{Pa}
  \end{gathered}
  $$

  - uncalibrated digital samples → no dB SPL

> [!NOTE]
>
> **Q. Two sounds compared with a 90.0-dB sound.** *(OpenStax College Physics 17)*
>
> **(a) What is the decibel level of a sound that is twice as intense as a 90.0-dB sound?**
>
> $$
> L_2 = L_1 + 10\log_{10}\frac{P_2}{P_1} = 90 + 10\log_{10}2 \approx \boldsymbol{93\ \textbf{dB}}
> $$
>
> **(b) What is the decibel level of a sound that is one-fifth as intense as a 90.0-dB sound?**
>
> $$
> L_2 = 90 + 10\log_{10}\frac{1}{5} \approx 90 - 7 = \boldsymbol{83\ \textbf{dB}}
> $$

> [!NOTE]
>
> **Q. Does a 60 dB sound have twice the intensity of a 30 dB sound?** *(Understanding Sound 6.3, OpenStax College Physics 17)*
>
> ❌:
>
> $$
> \frac{P_2}{P_1} = 10^{\frac{60 - 30}{10}} = \boldsymbol{1000}
> $$

> [!NOTE]
>
> **Q. Which is more intense: the sound from a single 80 dB source or the sound from two 40 dB sources?** *(Understanding Sound 6.4, OpenStax College Physics 17)*
>
> **The 80 dB source**:
>
> $$
> 40 + 10\log_{10}2 \approx 43\ \text{dB} < 80\ \text{dB}
> $$

> [!NOTE]
>
> **Q. Given that the lowest limit of human ear sensitivity is $\boldsymbol{20\ \mu\textbf{Pa}}$, if normal conversation is at 60 dB, how many dB would represent twice the sound pressure?** *(Penn ESE 150 2017 final)*
>
> $$
> L_2 = L_1 + 20\log_{10}\frac{p_2}{p_1} = 60 + 20\log_{10}2 \approx \boldsymbol{66\ \textbf{dB}}
> $$
>
> → $p_0$ cancels: +6 dB at any level

### 1.6 Harmonics and Timbre

<img src="assets/lec02-harmonics.png" alt="Harmonic spectrum: lines at F0, 2F0, 3F0 and higher multiples" style="zoom:40%;" />

- ==**Fundamental frequency**== $F_0$: the lowest component of a periodic signal
  - strongly influences **pitch**
- ==**Harmonics**==: the components at integer multiples $kF_0$
- ==**Timbre**== (tone colour, tone quality): the characteristic quality of a sound, **independent of pitch and loudness**
  - ← the **envelope** (amplitude over time): strongly
  - ← the **spectrum** (relative harmonic strengths)
- a spectrum = magnitudes + phases → the ear is **not very sensitive to relative phase**

> [!NOTE]
>
> **Q. Describe how the frequency spectrum of periodic signals differs from that of non-periodic signals, illustrating with a diagram (explain what the two axes are).** *(Dartmouth Math 5 2007 final)*
>
> ```text
> periodic                    non-periodic
> intensity                   intensity
> │  │   │   │   │            │ │       │       ████
> │  │   │   │   │            │ │  │    │ │   ████████
> └──┴───┴───┴───┴─────► f    └─┴──┴────┴─┴────────────► f
> 0  F0  2F0 3F0 4F0          0 any lines     a band
> ```
>
> - periodic: lines **only** at the harmonics $kF_0$
> - non-periodic: lines anywhere, or bands, as in noise

> [!NOTE]
>
> **Q. If a man and a woman speak (or sing) at exactly the same pitch, you can still tell the difference. Why? Show how the sounds (spectra) probably will differ.** *(Dartmouth Math 5 2007 final, 2010 midterm)*
>
> Different **timbres**:
>
> 1. same pitch → lines at the same $kF_0$
> 2. other relative heights: each vocal tract boosts other frequencies
>
> → every height $\times 2$: louder, same timbre

## 2. Speech Production

- ==**Speech**==: a **source** of sound (vibrations) + a means of **shaping** it into words
  - the process or the signal in general
- ==**Utterance**==: one particular, meaningful stretch of speech by a speaker, with a beginning and an end
- **Lungs** contract → airflow, **inaudible** alone → obstructed → **oscillation** or **turbulence**:
  - ==**voiced**==: appropriately tensioned **vocal folds** oscillate
  - ==**unvoiced**==: no such oscillation

<img src="assets/lec03-speech-organs.png" alt="Speech organs: lungs, trachea, larynx with vocal folds, pharynx, oral cavity, nasal cavity, velum, tongue, lips" style="zoom:40%;" />

> [!NOTE]
>
> **Q. What is human speech?** *(slide question)*
>
> **Speech**: natural language in **spoken** form, requiring:
>
> 1. a **source** of sound waves: **vibrations**
> 2. a means of **shaping** those vibrations into **words**

### 2.1 Vocal Folds and $F_0$

- ==**Glottis**== 声门: the opening between the vocal folds
  - **subglottal** area: between the folds and the lungs

> [!NOTE]
>
> **Q. True or false: the glottis comprises the vocal folds and the structures that support them.** *(NCVS Ch. 1 test)*
>
> ❌: glottis = only the **opening** between the folds

> [!NOTE]
>
> **Q. Young children's voices are usually recognizably different from adult's voices. Which factor is likeliest to be different between children's speech and adults' speech?**
>
> Word length.
>
> Tone.
>
> **Pitch.** *(Essentials of Linguistics 3.9, NCVS Ch. 7 test)*
>
> Word length ❌: set by the language
>
> Tone ❌: belongs to the word, same for every speaker
>
> Pitch ✅: shorter, lighter vocal folds → higher $F_0$

### 2.2 Vocal Tract

- ==**Vocal tract**==: the **larynx, pharynx and oral cavity** + the **nasal cavity** when the velum 软腭 is lowered
  - **shape** (jaw, lips, tongue) → **resonances** → the vowel and the timbre
- ==**Consonants**==: a **partial or full obstruction** in the vocal tract:
  - ==**fricatives**== 擦音: a **narrow gap** → turbulence
  - ==**plosives**== 爆破音: the airflow **fully and temporarily** blocked, then released

> [!NOTE]
>
> **Q. Consonants such as p, b, t, g are called ==plosives==, whereas those such as f, v, th, sh are called ==fricatives==. Each blank takes one of:**
>
> A. nasal
>
> **B. fricative**
>
> C. liquid
>
> **D. plosive** *(SFU CMNS Quiz 8)*
>
> A) ❌: nasals, m, n: air out through the nose
>
> B) ✅: f, v, th, sh: **narrow gap** → turbulence
>
> C) ❌: liquids, l, r: narrowing without turbulence
>
> D) ✅: p, b, t, g: **fully stopped**, then released

> [!NOTE]
>
> **Q. True or false: consonants are always unvoiced, since they are noise bands.** *(SFU CMNS Quiz 8)*
>
> ❌: voicing ← vocal folds, obstruction ← vocal tract: independent
>
> | voiced | [b] | [d] | [g] | [v] | [z] |
> |---|---|---|---|---|---|
> | unvoiced | [p] | [t] | [k] | [f] | [s] |

### 2.3 Source-Filter Model

<img src="assets/svg-source-filter.svg" alt="Source spectrum G (harmonics kF0) times vocal-tract filter H (formant peaks) equals output spectrum X = GH" style="width:420px;" />

- ==**Source-filter model**==: a **source** + the **vocal-tract filter** modifying it, a **convolution** in time, a **product** in frequency:

  $$
  x(t) = (g * h)(t) \iff X(f) = G(f)\,H(f)
  $$

  - ==**source**==: the initial sound, the input of acoustic energy
    - voiced: the vocal folds modulate the airflow into quasi-periodic **pulses**, rate $F_0$
    - unvoiced: turbulence noise at a constriction
  - ==**filter**==: the vocal tract, shaped by the articulators (tongue, teeth, lips, velum)
    - **radiation** at the lips and nose added
- ==**Resonance**==: a natural frequency of vibration, set by the object's physical parameters
- ==**Formants**== 共振峰 $F_1, F_2, F_3, \dots$: the vocal-tract resonances
  - the figure: the tract response **emphasizes some harmonics**, suppresses others → the envelope's peaks

<img src="assets/lec03-formants.png" alt="Speech spectrum with harmonics at F0 to 27 times F0 and a spectral envelope with peaks F1, F2, F3, F4, F5" style="zoom:42%;" />

| | Source | Filter |
|---|---|---|
| driven by | the **vocal-fold vibration** frequency | the **shape** of the vocal tract |
| gives | $F_0$ and its **harmonics** | **resonances** (physical), seen as **formants** (acoustic): the spectral-envelope peaks |
| cue for | **pitch** | **vowel identity**: vowels differ in formant frequencies, mainly by **tongue position** |

- ==**Independence of source and filter**==, approximate:
  - change $F_0$, keep the tract shape → **the same vowel at another pitch**
  - keep $F_0$, move tongue and lips → **another vowel**
  - → **timbre** ⟂ pitch, timbre ← the spectral envelope and its time variation

> [!NOTE]
>
> **Q. Which of the following statements is correct?**
>
> A) The source filter model assumes an additive relationship between the vocal fold/code excitation and the vocal tract filter.
>
> **B) The filter model represents the acoustic transfer function of the vocal tract and characterizes voiced sounds like vowels.**
>
> C) The speaker can change one vowel to another vowel sound by changing the vocal fold/code.
>
> D) The source filter model is a model only for the vocal fold/code behavior. *(2025 midterm)*
>
> A) ❌: **convolution** in time, a product of spectra; additive only after the log
>
> B) ✅
>
> C) ❌: the folds change $F_0$; the **vocal-tract shape** changes the vowel
>
> D) ❌: it models the source **and** the filter
>
> 2024 midterm, "which is incorrect": a) convolutional ✅, b) vowels by vocal-tract shape ✅, **c) only the vocal folds ❌**, d) transfer function ✅.

> [!NOTE]
>
> **Q. Sounds made by the vibration of the vocal folds are ==voiced== and so have a(n) ==pitch==.** *(SFU CMNS Quiz 8, NCVS Ch. 6 test)*
>
> | Blank | A | B | C | D |
> |---|---|---|---|---|
> | 1st | **voiced** | unvoiced | stopped | rolled |
> | 2nd | spectrum | **pitch** | envelope | narrow band spectrum |
>
> - voiced ✅: **periodic pulses**, period $T$
> - pitch ✅: only a periodic sound has one, from $F_0$
> - spectrum, envelope ❌: every sound has them

> [!NOTE]
>
> **Q. A uniform tube with a length of 15 cm and a cross-sectional area of $\boldsymbol{4\ \textbf{cm}^2}$ is closed at one end and open at the other. (Assume the sound pressure is zero at the open end.) What are the first four natural frequencies of this tube?**
>
> **The problem set takes $\boldsymbol{c = 35{,}400}$ cm/s.** *(MIT 6.541J PS2, UNC LING 520, Dartmouth Math 5 HW7, NCVS Ch. 6 test)*
>
> $$
> \begin{gathered}
> F_1 = \frac{c}{4\ell} = \frac{35{,}400}{4 \times 15} = \boldsymbol{590}\ \text{Hz} \\
> F_2 = 3F_1 = \boldsymbol{1770}\ \text{Hz} \qquad F_3 = 5F_1 = \boldsymbol{2950}\ \text{Hz} \\
> F_4 = 7F_1 = \boldsymbol{4130}\ \text{Hz} \qquad \text{spacing: } 2F_1 = 1180\ \text{Hz}
> \end{gathered}
> $$

> [!NOTE]
>
> **Q. A uniform tube 17 cm long, $\boldsymbol{4.52\ \textbf{cm}^2}$ in cross-section, resonates at 500, 1500, 2500 and 3500 Hz.** *(Oxford Phonetics practical, NCVS Ch. 6 test)*
>
> **(a) What happens if the area is reduced to $\boldsymbol{3.3\ \textbf{cm}^2}$?**
>
> **No change**: no area term in $F_1 = \frac{c}{4\ell}$
>
> **(b) What happens if the length is reduced to 15 cm?**
>
> $$
> \begin{gathered}
> \frac{\ell}{\ell'} = \frac{17}{15}: \quad 500,\ 1500,\ 2500,\ 3500 \\
> \to \boldsymbol{567,\ 1700,\ 2833,\ 3967}\ \text{Hz}
> \end{gathered}
> $$
>
> → rounded, protruded lips: $\ell$ ↑ → **every formant ↓**

> [!NOTE]
>
> **Q. A vowel is characterized by energy peaks called ==formants== that correspond to a specific configuration of the vocal tract.**
>
> A. harmonics
>
> **B. formants**
>
> C. bands
>
> D. partials *(SFU CMNS Quiz 8, NCVS Ch. 6 test)*
>
> A) ❌: the source's lines at $kF_0$
>
> B) ✅: the vocal tract's **resonances**, set by its shape
>
> C) ❌: any range of frequencies
>
> D) ❌: single components, like harmonics

> [!NOTE]
>
> **Q. A speaker's vocal tract is 17.5 cm long, and sound travels at 350 m/s. Which of these could the speaker produce?**
>
> **a. [ə], first 3 components at 100, 200, 300 Hz**
>
> b. [ə], first 3 components at 100, 300, 500 Hz
>
> **c. [ə], first 3 components at 120, 240, 360 Hz**
>
> d. [ə], first 3 formants at 100, 300, 500 Hz
>
> e. [ə], first 3 formants at 500, 1000, 1500 Hz *(UNC LING 520, NCVS Ch. 6 test)*
>
> Components = harmonics $kF_0$, formants:
>
> $$
> \begin{gathered}
> F_1 = \frac{c}{4\ell} = \frac{350\ \text{m/s}}{4 \times 0.175\ \text{m}} = \boldsymbol{500}\ \text{Hz} \\
> F_2 = 1500\ \text{Hz} \qquad F_3 = 2500\ \text{Hz}
> \end{gathered}
> $$
>
> a) ✅: $F_0 = 100$ Hz, every multiple present
>
> b) ❌: no $2F_0 = 200$ Hz: the tube's odd-multiple pattern
>
> c) ✅: $F_0 = 120$ Hz
>
> d) ❌: formants are 500, 1500, 2500 Hz
>
> e) ❌: formants are odd multiples of 500 Hz
>
> → a formant holds a component only where a harmonic falls

> [!NOTE]
>
> **Q. True or false: the pitch of a tone is reinforced by its harmonics and may even be heard when the fundamental is weak or missing.** *(SFU CMNS Quiz 3)*
>
> ✅: pitch = harmonic **spacing** = $F_0$

> [!NOTE]
>
> **Q. An impulse train, a model of the voicing source, at $\boldsymbol{F_0 = 100}$ Hz passes a filter with two formants. How does the output spectrum change when the impulse train is changed to 200 Hz?** *(Edinburgh Speech Processing lab, SFU CMNS Quiz 8, speech.zone Module 4 quiz)*
>
> - harmonics → multiples of **200 Hz**: twice as far apart
> - envelope, **formants**: **stay**, the filter is unchanged
>
> → $F_0$ ← vocal folds, $F_1$ ← vocal tract: **no relationship**

> [!NOTE]
>
> **Q. Why does inhaling helium make a person's voice sound high-pitched and comical?** *(OpenStax University Physics 17.2, Dartmouth Math 5 HW7)*
>
> - $c$ ↑ → $F_1 = \frac{c}{4\ell}$ ↑: **formants** rise
> - $F_0$ ← vocal folds: **pitch** barely changes
>
> → **timbre** changes: filter changes, source stays

> [!NOTE]
>
> **Q. Two vowels are spoken, then whispered. For the whispered vowels:** *(Dartmouth Math 5 HW7, SFU CMNS Quiz 8)*
>
> - **Is there a pitch?**
>
>   ❌: **unvoiced**: noise source, no harmonics, no $F_0$
>
> - **Are there formants? If so, are their frequencies similar to the voiced case?**
>
>   ✅, **similar**: the same tract shape filters the noise → vowel still heard

### 2.4 Prosody

- ==**Prosody**== 韵律: the melody of speech
  - patterns of **intonation, rhythm, stress, timing**
  - built from 1) **pitch**, 2) **duration**, 3) **stress**
- ==**Tone**==: pitch that distinguishes **words**, at the syllable level
  - Mandarin mā 妈, má 麻, mǎ 马, mà 骂
- ==**Intonation**==: the pitch pattern across a **phrase or utterance** → statement or question, focus, attitude
- ==**Tune**==: a particular pitch pattern that realizes an intonation

> [!NOTE]
>
> **Q. English uses pitch as one factor in syllable stress. There are many English pairs of words like record (noun) and record (verb), which are spelled the same but differ in their stress patterns. Which of the following is true for this pair of words?**
>
> **The first syllable has higher pitch than the second in the noun record.**
>
> The second syllable has higher pitch than the first in the noun record. *(Essentials of Linguistics 3.9)*
>
> First ✅: noun REcord, stressed first syllable → higher
>
> Second ❌: that is the verb reCORD

> [!NOTE]
>
> **Q. In English, yes-no questions often conclude with rising pitch, whereas wh-questions often have a falling pitch on the final words. Is this pitch difference a difference in tone or in intonation?**
>
> Tone.
>
> **Intonation.**
>
> Pitch. *(Essentials of Linguistics 3.9, SFU CMNS Quiz 8)*
>
> Tone ❌: a word's own pitch contour → its meaning
>
> Intonation ✅: pitch pattern over the utterance → kind of question
>
> Pitch ❌: covers both tone and intonation

## 3. Speech Perception

### 3.1 Speech Chain

<img src="assets/lec04-speech-chain-levels.png" alt="Speech chain: speaker's brain, motor nerves and vocal muscles, sound waves to the listener's ear, sensory nerves and brain, with a feedback link to the speaker's ear" style="zoom:38%;" />

- ==**Speech chain**==: speech production → transmission → perception and understanding, + **auditory feedback** to the speaker
- ==**Machine speech chain**==: speech recognition and speech synthesis replace the listener and the speaker

> [!NOTE]
>
> **Q. What are speaking and listening?** *(slide question)*
>
> | | Speaking | Listening |
> |---|---|---|
> | levels | linguistic → physiological → acoustic | acoustic → physiological → linguistic |
> | representation | **linguistic intention**<br>→ **motor commands**, **articulatory movement**<br>→ **acoustic wave** | acoustic wave<br>→ **neural activity**<br>→ interpreted with **linguistic knowledge and context** |

> [!NOTE]
>
> **Q. For each person's work, name the level of the speech chain and the branch of phonetics.** *(Foundations of Phonetics Ch. 1)*
>
> **(a) An engineer compares the sound waves of the word yes in two recordings.**
>
> acoustic level → **acoustic phonetics**: the sound waves
>
> **(b) A speech therapist watches how a child moves the tongue and lips to say sun.**
>
> speaker's physiological level → **articulatory phonetics**: how the speech organs produce sounds
>
> **(c) A researcher tests how loud a recorded vowel must be before listeners can hear it through noise.**
>
> listener's physiological level → **auditory phonetics**: how the ear responds to sounds

### 3.2 Auditory System

<img src="assets/lec02-ear.png" alt="Human ear: outer ear with pinna and ear canal, middle ear with eardrum and the three ossicles, inner ear with cochlea and auditory nerve" style="zoom:38%;" />

- the figure, in the order sound reaches it: pinna 耳廓 → ear canal → eardrum → malleus 锤骨 → incus 砧骨 → stapes 镫骨 → cochlea 耳蜗 → auditory nerve
- ==**Basilar membrane**== 基底膜, in the cochlea: the ear's own **frequency analysis**
  - **base** → **high** frequencies, up to 20 kHz
  - **apex** → **low** frequencies, 200 Hz
- ==**Auditory system**==:
  1. the ear converts the acoustic signal to a **neural representation**
  2. **neural transduction** from the inner ear to the neural pathways
  3. the brain processes the nerve firings → the **perceived sound**

> [!NOTE]
>
> **Q. The path of sound.** *(Foundations of Phonetics Ch. 14)*
>
> **(a) Put these parts in the order in which sound reaches them: stapes, ear canal, auditory nerve, eardrum, cochlea, incus.**
>
> ear canal → eardrum → incus → stapes → cochlea → auditory nerve
>
> **(b) Name the physical form of the sound in the outer, middle and inner ear.**
>
> | Part | The sound as |
> |---|---|
> | **outer ear** | **pressure waves** in air |
> | **middle ear** | **vibration** of the eardrum and the 3 small bones |
> | **inner ear** | **waves in the cochlea's fluid** → bend the **hair cells** → nerve signals |
>
> **(c) Explain why damage to hair cells often causes permanent hearing loss.**
>
> 1. hair cells: vibration → **nerve signals**
> 2. lost hair cells **never grow back** in humans

> [!NOTE]
>
> **Q. The base of the basilar membrane is ==narrow and stiff== and therefore responds vigorously to ==high== sound frequencies.**
>
> a) wide and floppy / high
>
> b) wide and floppy / low
>
> **c) narrow and stiff / high**
>
> d) narrow and stiff / low
>
> e) canine / high barking *(MIT 9.01 practice exam, OpenStax Psychology 5.4, SFU CMNS Quiz 3, Foundations of Phonetics Ch. 14)*
>
> a) ❌: the base is narrow and stiff
>
> b) ❌: describes the apex
>
> c) ✅: narrow and stiff → high frequencies
>
> d) ❌: stiff → high frequencies
>
> e) ❌: a joke option

> [!NOTE]
>
> **Q. The audible range for humans is ==20–20,000 Hz==.**
>
> a. 380–740 Hz
>
> b. 10–20 dB
>
> c. less than 300 dB
>
> **d. 20–20,000 Hz** *(OpenStax Psychology 5.2)*
>
> a. ❌: less than an octave
>
> b., c. ❌: dB values measure a level
>
> d. ✅

### 3.3 Perception Is Not a Simple Inverse

- ==**Black box model**==: a controlled acoustic input → the listener's response (**psychophysical observations**) → the perceptual sensitivity: thresholds, masking
- ==**Speech intelligibility**==, at the same noise level, depends on:
  1. the perception of individual sounds: **distinctive features**
  2. the **predictability** of the message: digits > words in sentences > nonsense syllables

> [!NOTE]
>
> **Q. Why are input–output observations alone not enough?** *(slide question)*
>
> physical signal → **internal processing**: **not directly observable** → perceptual response
>
> 1. same acoustic signal → **different percepts**, depending on **context**
> 2. same percept ← **different acoustic cues**
> 3. same message ← **different waveforms**: speakers, speaking rates, accents, environments
>
> → perception is **no simple inverse** of production: no fixed one-to-one lookup from waveform to word
>
> → the internal representation must be **modeled**

> [!NOTE]
>
> **Q. Consider three classic findings.**
>
> **(1) A film shows a face saying [ɡa], but the sound track has a voice saying [ba]. Many adults report hearing [da], which is in neither the picture nor the sound.**
>
> **(2) The same synthetic test word is heard as bit after one carrier voice and as bet after another. Changing the preceding voice changes how listeners interpret its vowel, although the test word itself stays the same.**
>
> **(3) Synthetic syllables change in small steps from [ɹa] to [la]. American adults hear a clear change. Japanese adults, as a group, tell the syllables apart only slightly better than by guessing.**
>
> **Each time, the same sound wave follows the same path through the ear. Why do listeners report different things?** *(Foundations of Phonetics Ch. 14)*
>
> same signal → **different percepts**, by **context**:
>
> 1. what the listener **sees**: the McGurk effect
> 2. the **preceding voice**: listeners adjust to the speaker
> 3. **first-language categories**: Japanese has one where English has [ɹ] and [l]

> [!NOTE]
>
> **Q. Why do human have two ears?** *(slide question)*
>
> The brain needs input from **both ears** to **separate sounds** efficiently:
>
> | | ==**Sound localization**== | ==**Sound cancellation**== |
> |---|---|---|
> | does | spatially locate sound sources<br>in **3-dimensional** sound fields | focus attention on a **selected** sound source<br>in an array of sound sources |
> | two-ear cues, effects | **loudness differences** at the two ears<br>**delay** to each ear | ==**cocktail party effect**==: one talker followed in a noisy room<br>==**binaural masking level differences**== (BMLDs):<br>masked by noise → audible again when it differs between the ears, e.g. in phase |

> [!NOTE]
>
> **Q. Cues that require two ears are referred to as ==binaural== cues.**
>
> a. monocular
>
> b. monaural
>
> c. binocular
>
> **d. binaural** *(OpenStax Psychology 5.4)*
>
> a. ❌: one eye, a cue of vision
>
> b. ❌: one ear
>
> c. ❌: two eyes, a cue of vision
>
> d. ✅: two ears: loudness difference, delay

### 3.4 Hearing Thresholds and Masking

<img src="assets/lec04-hearing-area.png" alt="Range of human hearing: threshold in quiet, threshold of pain, contour of damage risk, and the music and speech areas, sound pressure level against frequency from 20 Hz to 20 kHz" style="zoom:35%;" />

- ==**Minimum audible level**== (threshold in quiet, absolute threshold) $T_q(f)$: the lowest level heard at frequency $f$
  - the figure: **lowest at mid frequencies**, higher at very low and very high ones
- ==**Masking**==: a **strong sound** (the ==**masker**==) raises the detection threshold of a **weaker sound** (the ==**maskee**==):

<img src="assets/svg-masking.svg" alt="Frequency masking over the threshold in quiet: masker at 1 kHz, masking curve wider above, a masked tone under it, a heard tone at 3.5 kHz; temporal masking: masker at 0 ms, backward maskee before, forward maskee after" style="width:420px;" />

| frequency masking | temporal masking |
|---|---|
| simultaneous sounds: strongest **near the masker frequency** | **forward**: sounds shortly **after** the masker<br>**backward**: a short interval **before** it |

- ==**Perceptual audio coding**==: fewer bits to components below the masking threshold
  - quantizer noise hidden by spectral shaping

> [!NOTE]
>
> **Q. Three components sound at the same time. Which has the least effect on the perceived sound quality, and why?**
>
> i. amplitude 1, frequency 1500 Hz
>
> ii. amplitude 0.3, frequency 1400 Hz
>
> **iii. amplitude 0.3, frequency 1600 Hz**
>
> **The exam's critical bands include 1270–1480 Hz and 1480–1720 Hz.** *(Penn ESE 150 2018 midterm)*
>
> i. ❌: the dominant component, the masker
>
> ii. ❌: in another band, 1270–1480 Hz → heard
>
> iii. ✅: in the masker's band 1480–1720 Hz, above it → **masked**

> [!NOTE]
>
> **Q. The following sounds occur at the same time. Which is a human likely to hear? Explain why or why not.** *(Penn ESE 150 2019 midterm)*
>
> **(a) a soft, 25 dB cat purr at 150 Hz**
>
> ✅, likely: in the hearing range, no louder sound in its critical band
>
> **(b) a loud, 80 dB mechanical squeak at 30 kHz**
>
> ❌: $30\ \text{kHz} > 20\ \text{kHz}$, above the hearing range
>
> **(c) a moderate, 60 dB child yelling at 2200 Hz**
>
> ✅: the loudest sound in its critical band
>
> **(d) a soft, 30 dB cat meow at 2100 Hz**
>
> ❌: in the yell's critical band, 30 dB weaker → **masked**

> [!NOTE]
>
> **Q. What are the three auditory properties that determine the lowest level of a sound that can be heard?** *(NYU EE3414 HW5)*
>
> $$
> \text{lowest audible level} = \max\{T_q(f),\ M(f, t)\}
> $$
>
> 1. **threshold in quiet** $T_q(f)$
> 2. **frequency masking**: $M$ raised near a louder tone's frequency
> 3. **temporal masking**: $M$ raised just before or after a louder sound

> [!NOTE]
>
> **Q. Assuming the following tones all occur at 40 dB, which will sound the loudest?**
>
> i. 100 Hz
>
> **ii. 1,000 Hz**
>
> iii. 10,000 Hz *(Penn ESE 150 2018 midterm)*
>
> $$
> \begin{gathered}
> \text{loudest} = \arg\max_{f \in \{0.1,\ 1,\ 10\}\ \text{kHz}} \bigl(40 - T_q(f)\bigr) \\
> T_q(f) \text{ off the figure}
> \end{gathered}
> $$
>
> i. ❌: $40 - 25 = 15$ dB
>
> ii. ✅: $40 - 3 =$ **$\boldsymbol{37}$ dB**
>
> iii. ❌: $40 - 10 = 30$ dB

> [!NOTE]
>
> **Q. Why do you think humans are especially sensitive to sounds with frequencies that fall in the middle portion of the audible range?** *(OpenStax Psychology 5.2)*
>
> speech area around the lowest $T_q(f)$ → we hear best the sounds we communicate with

## 4. Digitizing Speech

- microphone: pressure variations → a **continuous voltage** → digital processing needs a **sequence of numbers** → two approximations:

| | ==**Sampling**== | ==**Quantization**== |
|---|---|---|
| does | measures the waveform at regular intervals: **continuous → discrete time axis** | replaces each real value by the nearest of a **finite set of discrete values** |
| parameter | sampling period $T_s$, rate $f_s = \frac{1}{T_s}$ | $b$ bits per sample → $2^b$ levels |
| error | aliasing | **quantization error**: ↓ with more bits, at a higher bit rate |

$$
x[n] = x(nT_s) = x\left(\frac{n}{f_s}\right)
$$

<img src="assets/lec05-quantization.png" alt="The same sine quantized with 2-bit codes 00 to 11 (4 levels) and with 3-bit codes 000 to 111 (8 levels)" style="zoom:28%;" />

- ==**Bit rate**== of uncompressed audio:

  $$
  \text{bit rate} = f_s \cdot b \cdot \text{channels}
  $$

> [!NOTE]
>
> **Q. Given: $f(t) = 0.5\cos(2\pi \cdot 800t) + \sin(2\pi \cdot 1000t)$, give the first 5 time-sample values of $f(t)$ for a 4 kHz sample rate.** *(Penn ESE 150 2018 midterm)*
>
> $$
> \begin{aligned}
> x[n] &= f(nT_s) = 0.5\cos\frac{2\pi n}{5} + \sin\frac{\pi n}{2} && T_s = 0.25\ \text{ms}\\
> x[0], \dots, x[4] &= 0.5 + 0,\ 0.15 + 1,\ -0.40 + 0,\\
> &\quad\ -0.40 - 1,\ 0.15 + 0\\
> &= \boldsymbol{0.50,\ 1.15,\ -0.40,\ -1.40,\ 0.15}
> \end{aligned}
> $$

### 4.1 Nyquist and Aliasing

- ==**Nyquist frequency**==: half the sampling rate, the highest frequency represented without ambiguity:

  $$
  f_\text{Nyquist} = \frac{f_s}{2}
  $$

- ==**Sampling theorem**==: content below $B$ → reconstructable from the samples when:

  $$
  f_s > 2B
  $$

  - more than **two samples per cycle**: at $f_s = 2B$ the samples may all hit zero crossings
- **Why**: sampling = $x(t)$ times an impulse train → $X$ convolved with a comb → copies every $f_s$:

  $$
  X_s(f) = \frac{1}{T_s}\sum_{k=-\infty}^{\infty} X(f - kf_s)
  $$

  - $f_s > 2B$ → copies apart → an ideal low-pass filter, $\lvert f \rvert \le B$, recovers $x$ exactly:

    $$
    x(t) = \sum_{n=-\infty}^{\infty} x(nT_s)\,\text{sinc}\frac{t - nT_s}{T_s}
    $$

  - $f_s \le 2B$ → copies overlap → **aliasing**
- ==**Aliasing**==: content above $\frac{f_s}{2}$ → after sampling, a **lower frequency**:

  $$
  f_\text{alias} = \lvert f - kf_s \rvert
  $$

- ==**Anti-aliasing filter**==: a low-pass filter **before** sampling
  - real signals are not perfectly band-limited
- **ASR**: training and test audio need **compatible sampling rates**

> [!NOTE]
>
> **Q. Which of the following statements is incorrect?**
>
> A) The sampling is a process to convert continuous time axis to discrete time axis to sample voltage signal from the microphone.
>
> B) The quantization is a process to replace real number of the signal voltage with approximation from a finite set of discrete values.
>
> **C) If the speech signal has a frequency range from 0 to f, the sampling frequency needs lower than 2f**
>
> D) If the speech signal has a frequency range from 0 to f, the sampling frequency needs to be higher than 2f. *(2025 midterm, 2024 midterm)*
>
> A) ✅
>
> B) ✅
>
> C) ❌: $f_s < 2f$ → aliasing
>
> D) ✅: the Nyquist condition

> [!NOTE]
>
> **Q. Which of the following statement is correct?**
>
> a) The sampling rate is not related for digital recording of the song.
>
> b) 8 kHz sampling rate is appropriate for digital recording someone's song in commercial quality.
>
> c) 200 kHz sampling rate is appropriate for commercial digital recording since music instruments has higher frequency.
>
> **d) 44 kHz or 48kHz sampling rate is appropriate for digital recording someone's song in commercial quality.** *(2024 midterm)*
>
> a) ❌: $f_s$ fixes the highest recorded frequency $\frac{f_s}{2}$
>
> b) ❌: telephone quality, music above 4 kHz lost
>
> c) ❌: above 20 kHz inaudible, over 4× the data
>
> d) ✅: $f_s > 2 \times 20$ kHz

> [!NOTE]
>
> **Q. (a) [8 points] Sampling and quantization. The highest frequency component of an analogue speech signal is 6 kHz. The signal is sampled at $\boldsymbol{F_s = 16}$ kHz.** *(2026 midterm, 2025 midterm, seminar 1)*
>
> **(i) [3 points] State the Nyquist frequency for this sampling rate.**
>
> $$
> f_\text{Nyquist} = \frac{F_s}{2} = \frac{16}{2} = \boldsymbol{8}\ \text{kHz}
> $$
>
> **Half the sampling rate**: the highest frequency represented, content above it is **aliased**.
>
> **(ii) [2 points] State the condition relating the sampling frequency to the highest signal frequency. Does 16 kHz satisfy this condition for the signal above? Show the comparison.**
>
> $$
> F_s > 2f_\text{max}: \quad 16 > 2 \times 6 = 12\ \text{kHz}
> $$
>
> ✅: no aliasing
>
> **(iii) [3 points] A sampled signal is quantized using 3 bits per sample. How many distinct amplitude levels can be represented? Briefly explain the difference between sampling and quantization.**
>
> $$
> 2^3 = \boldsymbol{8} \text{ levels}
> $$
>
> - sampling discretizes the **time** axis: amplitudes recorded only at discrete instants
> - quantization discretizes the **amplitude**: each sample → one of a finite set of levels

> [!NOTE]
>
> **Q. Sample period and frequencies: The time for `analogRead` on the Arduino is $125\ \mu\text{s}$.** *(Penn ESE 150 2018 midterm)*
>
> - **Based on this, what is the upper bound for the achievable sample rate on the Arduino?**
>
>   $$
>   f_s \le \frac{1}{125\ \mu\text{s}} = \boldsymbol{8}\ \text{kHz}
>   $$
>
> - **What is the upper bound on the highest frequency the Arduino sampling can accurately capture?**
>
>   $$
>   \frac{f_s}{2} = \boldsymbol{4}\ \text{kHz} \qquad \text{the Nyquist frequency}
>   $$
>
> - **Assuming no external filtering, what happens to a 6000 Hz tone?**
>
>   $$
>   6\ \text{kHz} > \frac{f_s}{2} \implies \text{aliased: } \lvert 6 - 8 \rvert = \boldsymbol{2}\ \text{kHz tone}
>   $$

> [!NOTE]
>
> **Q. Consider the following sampling cases, complete the table entries: Waveform Frequency (Hz), Sample Frequency (Hz), Inferred Frequency (Hz) from Samples, Properly Sampled?** *(Penn ESE 150 2020 midterm)*
>
> <img src="assets/lec05-penn20-sampling-a.png" alt="Case 1: a sine of amplitude 0.7 V over 5 ms with dots marking a sample every 0.5 ms" style="zoom:40%;" />
>
> <img src="assets/lec05-penn20-sampling-b.png" alt="Case 2: a sine of amplitude 1 V over 2.5 ms with dots marking a sample every 1 ms" style="zoom:40%;" />
>
> $$
> \begin{gathered}
> f = \frac{\text{cycles}}{\text{duration}} \qquad f_s = \frac{1}{\text{sample spacing}} \\
> f_\text{alias} = \lvert f - kf_s \rvert \le \frac{f_s}{2}
> \end{gathered}
> $$
>
> | Case | Waveform frequency | Sample frequency | Inferred frequency | Properly sampled? |
> |---|---|---|---|---|
> | 1 | 2 cycles in 5 ms: **400 Hz** | every 0.5 ms: **2000 Hz** | **400 Hz** | ✅: $400 < \frac{2000}{2}$ |
> | 2 | 4 cycles in 2.5 ms: **1600 Hz** | every 1 ms: **1000 Hz** | $\lvert 1600 - 2 \cdot 1000 \rvert =$ **400 Hz** | ❌: $1600 > \frac{1000}{2}$ |

> [!NOTE]
>
> **Q. In a certain recording studio, the analog filter prior to the ADC has malfunctioned and is not working. A vibration in the studio at 28 kHz has produced an audible noise in the recorded music at which frequency:**
>
> a. 28 kHz
>
> **b. 16 kHz**
>
> c. 8 kHz
>
> d. 4 kHz
>
> e. There will be no noise as 28 kHz is beyond the limit of human hearing *(Penn ESE 150 2017 final)*
>
> Broken filter = **anti-aliasing filter**. No $f_s$ given → the CD rate, $f_s = 44.1 \approx 44$ kHz:
>
> $$
> \frac{f_s}{2} = 22\ \text{kHz} < 28\ \text{kHz} \implies f_\text{alias} = \lvert 28 - 44 \rvert = \boldsymbol{16}\ \text{kHz}
> $$
>
> a) ❌: above $\frac{f_s}{2}$, never at its own frequency
>
> b) ✅: the alias
>
> c) ❌, d) ❌: no $\lvert 28 - 44k \rvert$ gives them
>
> e) ❌: same samples as an audible 16 kHz tone

> [!NOTE]
>
> **Q. While human hearing is limited to 20 kHz, the phone company inserts a filter before their ADCs, that cuts off frequencies above ==4000== Hz.**
>
> a) 1000 Hz
>
> **b) 4000 Hz**
>
> c) 8000 Hz
>
> d) 12000 Hz
>
> e) 20000 Hz *(Penn ESE 150 2017 final)*
>
> a) ❌: also removes speech from 1 to 4 kHz
>
> b) ✅: anti-aliasing filter at $\frac{f_s}{2}$, telephone $f_s = 8$ kHz
>
> c) ❌, d) ❌, e) ❌: components above 4 kHz would alias

> [!NOTE]
>
> **Q. A sampling rate of ==200== million samples per second is needed for a signal with components ranging from 10 MHz to 100 MHz.**
>
> a. 10
>
> b. 90
>
> c. 100
>
> **d. 200** *(TCET Mumbai, Audio Processing mock paper)*
>
> $$
> f_s = 2B = 2 \cdot 100\ \text{MHz} = \boldsymbol{200} \cdot 10^6 \text{ samples/s}
> $$
>
> a) ❌: the lowest component
>
> b) ❌: the bandwidth $100 - 10$: $B$ is the highest frequency
>
> c) ❌: $f_s = B$ aliases everything above 50 MHz
>
> d) ✅: the Nyquist rate $2B$

> [!NOTE]
>
> **Q. In lab, you used the Arduino to sample music: it returned values from 0–1023. Are those numbers an example of sampling or quantization?** *(Penn ESE 150 2017 final)*
>
> **Quantization**: a finite set of levels:
>
> $$
> 1024 = 2^{10} \text{ levels} \implies b = \boldsymbol{10} \text{ bits per sample}
> $$

> [!NOTE]
>
> **Q. Time-domain data samples:** *(Penn ESE 150 2018 midterm)*
>
> **(a) How many bits are required to encode a single (mono) track of 4 minutes of 44 kHz sample audio with 16b samples?**
>
> $$
> \begin{gathered}
> Df_s b = 4 \cdot 60 \cdot 44{,}000 \cdot 16 \\
> = \boldsymbol{168{,}960{,}000} \approx 1.7 \times 10^8 \text{ bits}
> \end{gathered}
> $$
>
> **(b) If we reduce the sample rate to 32 kHz, how much will we also need to reduce the per sample quantization to halve the bits required for encoding?**
>
> $$
> \begin{gathered}
> \frac{32{,}000}{44{,}000} \cdot \alpha = \frac{1}{2} \implies \alpha = 0.6875 \\
> b = 0.6875 \cdot 16 = \boldsymbol{11} \text{ bits}
> \end{gathered}
> $$
>
> **(c) What kind of compression is this and why?**
>
> **Lossy**: the original samples are unrecoverable:
>
> - 16 → 11 bits: $2^{11}$ levels → larger quantization error
> - 44 → 32 kHz: Nyquist frequency 16 kHz → 16–22 kHz lost

> [!NOTE]
>
> **Q. Cat hearing ranges from 45 Hz to 64 kHz. Consider performing sound capture for cats.** *(Penn ESE 150 2019 midterm)*
>
> **(a) What is the minimum sample rate you should use to capture the full range of frequencies the cat can hear?**
>
> $$
> 2B = 2 \cdot 64 = \boldsymbol{128}\ \text{kHz} \qquad \text{the Nyquist rate}
> $$
>
> **(b) What is the minimum period between samples at this rate?**
>
> $$
> T_s = \frac{1}{128{,}000}\ \text{s} = \boldsymbol{7.8}\ \mu\text{s}
> $$
>
> **(c) How many Bytes will it take to encode a 3-minute, single-channel (mono) "cat" song with 16b PCM samples?**
>
> $$
> \begin{gathered}
> f_s \cdot \frac{b}{8} \cdot D = 128{,}000 \cdot \frac{16}{8} \cdot 180 \\
> = \boldsymbol{46{,}080{,}000} \text{ bytes} \approx 46 \text{ MB}
> \end{gathered}
> $$
>
> **(d) Given that human hearing goes to 22 kHz, how much more PCM data is required for a "cat" song than a human song? (State as a ratio.)**
>
> $$
> \frac{128}{44} = \frac{64}{22} \approx \boldsymbol{2.9}
> $$
>
> **(e) Staying with PCM audio, how could you compress the cat song to guarantee to achieve the same data rate (bits/second) as human PCM audio? Is this lossy or lossless compression?**
>
> $$
> \begin{gathered}
> 128{,}000 \cdot b = 44{,}000 \cdot 16 \\
> \implies b = 16 \cdot \frac{44}{128} = \boldsymbol{5.5} \text{ bits per sample}
> \end{gathered}
> $$
>
> - 5.5 bits per sample on average, or 5 bits to stay below the rate
> - **lossy**: fewer levels → larger quantization error, irreversible
>
> The official answer, "lossless, since we are discarding information", is wrong: discarding information is lossy.

## 5. Short-Time Analysis

- ==**Short-time processing**==:
  1. cut the signal into short segments
  2. process each as a sustained sound with fixed properties
  3. repeat over the whole waveform → a new, time-varying representation
- every short-time estimate is **uncertain**, by the interval:

| interval | short 5–20 ms | medium 20–100 ms | long 100–500 ms |
|---|---|---|---|
| uncertainty from | little data, varying pitch, amplitude | sound-quality changes, transitions, rapid transients | many sound changes |

> [!NOTE]
>
> **Q. 2 b) [2] Why is short-time Fourier analysis necessary for speech analysis?** *(2024 midterm)*
>
> Speech is **non-stationary**: its properties change with $F_0$ and the **vocal-tract shape**, 5–10 sounds per second.
>
> 1. one FT of the whole utterance → mixes the sounds, loses **when** each frequency occurs
> 2. within **20–30 ms** → approximately **stationary**
> 3. a DFT of each short windowed frame, e.g. every 10 ms → the **spectrogram**: how the harmonics and formants change

> [!NOTE]
>
> **Q. Which of the following statements is incorrect?**
>
> A) Frequency analysis is a process similar to the human auditory system.
>
> **B) Short-time Fourier transform is not used in speech signal processing.**
>
> C) Frequency analysis is one promising way to analyze speech signals.
>
> D) Speech signals change their characteristics over time by changing fundamental frequency and the vocal tract. *(2025 midterm, 2024 midterm)*
>
> A) ✅: the basilar membrane separates frequencies
>
> B) ❌: the STFT gives the spectrogram, the standard analysis
>
> C) ✅
>
> D) ✅

### 5.1 Frames, Window Size, Hop Size

```text
           ├─ hop N_h ─┤
frame 0    ├─────── window N_w ───────┤
frame 1                ├─────── window N_w ───────┤
```

- ==**Frame**== $m$: a short segment selected for analysis, weighted by the window $w[n]$:

  $$
  x_m[n] = x[mN_h + n]\,w[n], \quad 0 \le n \le N_w - 1
  $$

- ==**Window size**== $N_w$: the length of each frame
- ==**Hop size**== $N_h$ (frame shift, stride): the distance between the starts of successive frames
- **Number of complete frames**: the last frame must end inside the signal:

  $$
  mN_h + N_w \le N_x \implies \#\text{frames} = 1 + \left\lfloor \frac{N_x - N_w}{N_h} \right\rfloor
  $$

> [!NOTE]
>
> **Q. (a) (3 points) An audio recording lasts 2 seconds with a sampling frequency of 22 kHz. If the window size is 2000 samples and the frame shift is 200 samples, how many frames are extracted from this audio file?** *(2025 midterm)*
>
> $$
> \begin{aligned}
> N_x &= 2 \times 22000 = 44000\\
> \#\text{frames} &= 1 + \left\lfloor \frac{44000 - 2000}{200} \right\rfloor = 1 + 210 = \boldsymbol{211}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. 2 a) [2] There is an audio of 1.5 seconds. The sampling rate is 16 kHz. Given that the frame shift is 0.01 seconds and the window size is 0.03 seconds, how many frames are from this file?** *(2024 midterm)*
>
> $$
> \begin{aligned}
> N_x &= 1.5 \times 16000 = 24000\\
> N_w &= 0.03 \times 16000 = 480 \qquad N_h = 0.01 \times 16000 = 160\\
> \#\text{frames} &= 1 + \left\lfloor \frac{24000 - 480}{160} \right\rfloor = 1 + 147 = \boldsymbol{148}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. (b) [5 points] Speech Spectrum and Framing.** *(2026 midterm)*
>
> **(i) [3 points] What information does the magnitude spectrum of a speech frame provide about the signal?**
>
> The **strengths** of the signal's **frequency components**: how much of each frequency is present, with **peaks at the dominant frequencies**.
>
> **(ii) [2 points] In frame-based speech analysis, what is meant by window size, and what is meant by frame shift (hop size)?**
>
> - window size: the duration (number of samples) of **each analysis frame**
> - frame shift: the interval (number of samples) between the **starts of successive frames** ≠ the overlap length

### 5.2 Window Shapes

<img src="assets/lec05-hamming-hann.png" alt="Hamming and Hann windows of about 512 samples: Hann falls to 0 at both ends, Hamming stays above 0" style="zoom:33%;" />

- ==**Rectangular window**==: keeps every sample equally → **abrupt discontinuities** at the frame borders, unless the waveform joins smoothly
- ==**Spectral leakage**==: the DFT reads those discontinuities as **additional frequency content** → one frequency's energy in nearby and distant bins
- ==**Hamming**== and ==**Hann**== windows: taper toward the edges → smaller discontinuity → less leakage:

  $$
  \begin{gathered}
  w_\text{Hamming}[n] = 0.54 - 0.46\cos\frac{2\pi n}{N - 1} \\
  w_\text{Hann}[n] = 0.5 - 0.5\cos\frac{2\pi n}{N - 1}
  \end{gathered}
  $$

  - the figure: Hamming ends at 0.08, Hann at 0

> [!NOTE]
>
> **Q. (c) (4 points) Briefly explain: what's the difference between a Hamming window and rectangular window?** *(2025 midterm)*
>
> | | Rectangular | Hamming |
> |---|---|---|
> | $w[n]$ | $1$ | $0.54 - 0.46\cos\frac{2\pi n}{N - 1}$ |
> | shape | **equal weight**, abrupt cut | **tapers** smoothly toward the edges (0.08) |
> | frame edges | **discontinuities** | nearly continuous |
> | main lobe | **narrow**: better frequency resolution | about **twice as wide** |
> | side lobes | **high**, 14 dB down: strong **spectral leakage** | **low**, more than 40 dB down: little leakage |
>
> The Hamming window trades a little frequency resolution for much less leakage → the standard window for speech frames.

### 5.3 Window Length

<img src="assets/lec05-window-length.png" alt="Voiced speech with a 251-point and an 81-point Hamming window, and the narrowband and wideband spectra they give" style="zoom:38%;" />

- the figure: a 251-point window → narrowband spectrum, an 81-point one → wideband

> [!NOTE]
>
> **Q. Compare wide band and narrowband spectrograms.** *(K. J. Somaiya speech processing exam 2025)*
>
> | | ==**Narrowband**== | ==**Wideband**== |
> |---|---|---|
> | window | **long**: several $T_0$ | **short**: under one $T_0$ |
> | frequency resolution | **fine**: $\Delta f \ll F_0$ | **coarse**: $\Delta f > F_0$ |
> | time resolution | **poor**, less stationary | **good**, follows rapid changes |
> | voiced spectrum | **harmonics** $kF_0$ | **envelope, formants** |
> | on the spectrogram | horizontal harmonic lines | formant bands<br>a vertical striation per glottal pulse |
> | measures | $F_0$, intonation | formants, rapid transitions |

> [!NOTE]
>
> **Q. In STFT, a wide window ensures**
>
> a. Good time resolution
>
> b. Good Frequency resolution
>
> c. Poor Time resolution
>
> **d. good frequency resolution, poor time resolution** *(TCET Mumbai, Audio Processing mock paper)*
>
> a) ❌: a wide window averages a long stretch
>
> b) ✅: half of the trade-off
>
> c) ✅: the other half
>
> d) ✅: the whole trade-off

> [!NOTE]
>
> **Q. The speech signal is at a 16 kHz sampling rate. Discuss how changing the frame size from 20 ms to 30 ms and 40 ms may affect the extracted features.** *(HW1)*
>
> $$
> N_w = 320,\ 480,\ 640 \implies \Delta f = \frac{f_s}{N_w} = 50,\ 33,\ 25\ \text{Hz}
> $$
>
> - longer → **finer frequency resolution**, **poorer time localization**
> - rapid transitions smoothed, adjacent phones mixed

## 6. Fourier Transform and Convolution

- ==**Fourier transform**==: a signal as a combination of sinusoids:

  $$
  X(f) = \int_{-\infty}^{\infty} x(t)\,e^{-j2\pi ft}\,dt
  $$

  - why: harmonic spacing, spectral peaks, formants → easier to examine in frequency
  - ==**magnitude spectrum**== $\lvert X(f) \rvert$
  - ==**power spectrum**== $\lvert X(f) \rvert^2$
- ==**DFT**== of $N$ samples and its inverse:

  $$
  \begin{gathered}
  X[k] = \sum_{n=0}^{N-1} x[n]\,e^{-j2\pi kn/N} \\
  x[n] = \frac{1}{N}\sum_{k=0}^{N-1} X[k]\,e^{j2\pi kn/N}
  \end{gathered}
  $$

  - $X[k]$: the frame's **correlation** with $e^{-j2\pi kn/N}$
  - assumes the $N$ samples **repeat periodically**
- ==**Conjugate symmetry**== of a real frame: bins $0, \dots, \frac{N}{2}$, 0 to $\frac{f_s}{2}$, carry all the magnitudes:

  $$
  \begin{gathered}
  X[N-k] = X^*[k] \\
  \lvert X[N-k] \rvert = \lvert X[k] \rvert \qquad \angle X[N-k] = -\angle X[k]
  \end{gathered}
  $$

  - ← $\cos\theta = \frac{1}{2}e^{j\theta} + \frac{1}{2}e^{-j\theta}$: a real signal needs $+f$ and $-f$ as a conjugate pair
    - $\theta = 2\pi fn$: 1st term $+f$, 2nd term $-f$, each a rotating vector, complex by itself
    - **same magnitude**, **opposite rotations** → the imaginary parts cancel
    - the DFT kernel $e^{-j2\pi kn/N}$: a conjugate analysis function, a $-f$ signal component ❌
  - bins $0, \dots, N - 1$ on a circle, the second half negative → bin $k$ pairs with bin $N - k$, $N = 8$:

    $$
    \begin{array}{c|cccccccc}
    k & 0 & 1 & 2 & 3 & 4 & 5 & 6 & 7 \\
    f & 0 & \frac{f_s}{8} & \frac{2f_s}{8} & \frac{3f_s}{8} & \frac{f_s}{2} & -\frac{3f_s}{8} & -\frac{2f_s}{8} & -\frac{f_s}{8}
    \end{array}
    $$

  - from the DFT definition:

    $$
    \begin{aligned}
    X[N-k] &= \sum_{n=0}^{N-1} x[n]\,e^{-j2\pi(N-k)n/N}\\
    &= \sum_{n=0}^{N-1} x[n]\,\underbrace{e^{-j2\pi n}}_{1}\,e^{+j2\pi kn/N}\\
    &= X^*[k] && (x[n] \text{ real})
    \end{aligned}
    $$

  - plotted 0 to $N - 1$ → $\lvert X \rvert$ mirrored around $k = \frac{N}{2}$, the midpoint of each pair
  - self-paired: $k = 0$ DC, $k = \frac{N}{2}$ Nyquist ($N$ even)
  - the mirror is exact for the **magnitude** only: the complex spectrum is **conjugate** symmetric
- ==**FFT**==: an efficient algorithm for **the same DFT values**

> [!NOTE]
>
> **Q. 1024 samples of a cello note, sampled at $f_s = 44{,}100$ Hz, are extracted and their DFT is calculated. The magnitude of the DFT is largest at $k = 7$. What is the corresponding frequency in Hz?**
>
> (1) 293.66 Hz
>
> **(2) 301.46 Hz**
>
> (3) 146.83 Hz
>
> (4) 150.73 Hz
>
> (5) None of the above *(MIT 6.3000 2026, DFT lecture)*
>
> $$
> \frac{kf_s}{N} = \frac{7 \cdot 44{,}100}{1024} = \boldsymbol{301.46}\ \text{Hz}
> $$
>
> (1) ❌: the note D, within half a bin, $\pm 21.5$ Hz
>
> (2) ✅: the frequency of bin 7
>
> (3) ❌: half of (1), D an octave lower
>
> (4) ❌: half of (2), $\frac{f_s}{2}$ in place of $f_s$
>
> (5) ❌: (2) is listed

> [!NOTE]
>
> **Q. If we take 2048-point DFT and the sampling frequency is 22100 Hz, then the resolution is given by**
>
> a. 107.9 Hz
>
> **b. 10.79 Hz**
>
> c. 0.0927 Hz
>
> d. 9.27 Hz *(TCET Mumbai, Audio Processing mock paper)*
>
> $$
> \Delta f = \frac{f_s}{N_w} = \frac{22{,}100}{2048} = \boldsymbol{10.79}\ \text{Hz} \qquad N_w = N = 2048
> $$
>
> a) ❌: ten times too large
>
> b) ✅: $\frac{f_s}{N}$
>
> c) ❌: $\frac{N}{f_s} = 0.0927$ s, the frame duration
>
> d) ❌: 100 times $\frac{N}{f_s}$

> [!NOTE]
>
> **Q. A frame is windowed, $x_w[n] = x[n]\,w[n]$ for $0 \le n \le N_w - 1$. Its DTFT $X_w(\Omega)$ is a continuous function of frequency, and the $N$-point DFT samples it at $\Omega = \frac{2\pi k}{N}$. Which of the following is/are true?**
>
> **(1) Zero-padding has no effect on the DTFT of $x_w[n]$.**
>
> (2) Zero-padding decreases spectral smear in the DTFT.
>
> (3) Zero-padding has no effect on the sampled version of $X_w(\Omega)$.
>
> **(4) Zero-padding decreases frequency (Hz) separation of DFT samples.** *(MIT 6.3000 2026, DFT lecture)*
>
> (1) ✅: appended zeros add only zero terms
>
> (2) ❌: smear = main-lobe width, set by $N_w$
>
> (3) ❌: a longer DFT samples $X_w(\Omega)$ more densely
>
> (4) ✅: bin spacing $\frac{f_s}{N}$ shrinks as $N$ grows

> [!NOTE]
>
> **Q. A real continuous-time signal $x_c(t)$ is bandlimited to frequencies below 5 kHz. It is sampled at 10,000 samples per second (10 kHz) to produce $x[n] = x_c(nT)$ with $T = 10^{-4}$. Let $X[k]$ be the 1000-point DFT of $x[n]$.** *(Oppenheim & Schafer DTSP, Ch. 10 problem)*
>
> **(a) To what continuous-time frequency does the index $k = 150$ in $X[k]$ correspond?**
>
> $$
> \frac{kf_s}{N} = \frac{150 \cdot 10{,}000}{1000} = \boldsymbol{1500}\ \text{Hz}
> $$
>
> **(b) To what continuous-time frequency does the index $k = 800$ in $X[k]$ correspond?**
>
> $$
> \begin{aligned}
> k = 800 > \frac{N}{2} \implies f &= \frac{(k - N)f_s}{N}\\
> &= \frac{(800 - 1000) \cdot 10{,}000}{1000} = \boldsymbol{-2000}\ \text{Hz}
> \end{aligned}
> $$
>
> - real $x[n]$ → $X[800] = X^*[200]$, the mirror of the 2000 Hz bin

> [!NOTE]
>
> **Q. The magnitude spectrum of the Fourier transform of a single tone sine wave of 10 Hz sampled using a sampling frequency of 1000 Hz will have**
>
> a. A single peak of energy at 1000 Hz
>
> b. Two peaks of energy at 10 Hz and 1000 Hz
>
> **c. A single peak of energy at 10 Hz**
>
> d. A single peak of energy at 1010 Hz *(TCET Mumbai, Audio Processing mock paper)*
>
> a) ❌: $f_s$ is the sampling rate, no signal component
>
> b) ❌: the partner bin, $f_s - 10 = 990$ Hz, is $-10$ Hz
>
> c) ✅: the only frequency in 0 to $\frac{f_s}{2} = 500$ Hz
>
> d) ❌: $f_s + 10$ is a spectral copy

### 6.1 Convolution

- ==**Convolution**==: how a linear system (a filter) transforms a signal:

  $$
  y[n] = (x * h)[n] = \sum_{m=-\infty}^{\infty} x[m]\,h[n-m]
  $$

  - ==**impulse response**== $h$: describes the system
  - ← **impulse decomposition**: $x$ = scaled, shifted impulses → $y$ = the same sum of shifted $h$
- ==**Convolution theorem**==:

| operation | time domain | frequency domain |
|---|---|---|
| **filtering** (source-filter) | convolution $x * h$ | multiplication $X[k]\,H[k]$ |
| **windowing** | multiplication $x[n]\,w[n]$ | convolution $\frac{1}{N}(X \circledast W)[k]$ |

> [!NOTE]
>
> **Q. (c) [5 points] Windowing. A frame $\boldsymbol{x[n]}$ is multiplied by a window $\boldsymbol{w[n]}$ before taking the DFT.** *(2026 midterm)*
>
> **(i) [3 points] Does this time-domain multiplication correspond to multiplication or convolution in the frequency domain?**
>
> **Convolution** with the window's spectrum, scaled by $\frac{1}{N}$.
>
> **(ii) [2 points] Compared with a rectangular window of the same length, does a Hamming window have higher or lower side lobes, and a wider or narrower main lobe?**
>
> **Lower** side lobes, a **wider** main lobe.

> [!NOTE]
>
> **Q. (d) (5 points) Convolution is a mathematical way of combining two signals to form a third signal. Its equation is:**
>
> $$
> (F * G)[k] = \sum_{m=0}^{\infty} F[m] \cdot G[k-m]
> $$
>
> **Given two discrete signals $\boldsymbol{F}$ and $\boldsymbol{G}$ as shown in below figure, compute the convolution of $\boldsymbol{F}$ and $\boldsymbol{G}$ at $\boldsymbol{k = 0}$ and $\boldsymbol{k = 1}$. i.e., compute $\boldsymbol{(F * G)[0]}$ and $\boldsymbol{(F * G)[1]}$.** *(2025 midterm)*
>
> <img src="assets/lec05-mid25-convolution.png" alt="Stem plots: F[n] = 1 at n = 0, 1, 2; G[n] = 1 at n = 0 and 2 at n = 1" style="zoom:45%;" />
>
> $F = [1, 1, 1]$, $G = [1, 2]$, both from $n = 0$; $G[k - m] = 0$ for $k - m < 0$:
>
> $$
> \begin{aligned}
> (F * G)[0] &= F[0]\,G[0] = 1 \cdot 1 = \boldsymbol{1}\\
> (F * G)[1] &= F[0]\,G[1] + F[1]\,G[0] = 1 \cdot 2 + 1 \cdot 1 = \boldsymbol{3}
> \end{aligned}
> $$
>
> - all values: $F * G = [1, 3, 3, 2]$, length $3 + 2 - 1 = 4$

> [!NOTE]
>
> **Q. (d) [4 points] Convolution as filtering. Let $\boldsymbol{x[0] = 2}$, $\boldsymbol{x[1] = 1}$, $\boldsymbol{x[2] = 3}$, and $\boldsymbol{x[n] = 0}$ for all other indices $\boldsymbol{n}$. Let $\boldsymbol{h[0] = 1}$, $\boldsymbol{h[1] = 2}$, and $\boldsymbol{h[n] = 0}$ for all other indices. Their linear convolution is**
>
> $$
> y[n] = \sum_{m=0}^{1} h[m]\,x[n-m]
> $$
>
> **Compute $\boldsymbol{y[0]}$, $\boldsymbol{y[1]}$, $\boldsymbol{y[2]}$, $\boldsymbol{y[3]}$, showing the calculation for each output. Each output is worth 1 point.** *(2026 midterm)*
>
> $$
> \begin{aligned}
> y[n] &= x[n] + 2x[n-1] && x[-1] = x[3] = 0\\
> y[0] &= 2 + 2 \cdot 0 = \boldsymbol{2}\\
> y[1] &= 1 + 2 \cdot 2 = \boldsymbol{5}\\
> y[2] &= 3 + 2 \cdot 1 = \boldsymbol{5}\\
> y[3] &= 0 + 2 \cdot 3 = \boldsymbol{6}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. The impulse response of a linear time-invariant system is $h(n) = \{1, \underset{\uparrow}{2}, 1, -1\}$. Determine the response of the system to the input signal $x(n) = \{\underset{\uparrow}{1}, 2, 3, 1\}$.** *(Proakis & Manolakis DSP, Ch. 2 example)*
>
> $\uparrow$ marks $n = 0$: $h$ starts at $n = -1$, $x$ at $n = 0$.
>
> $$
> \begin{gathered}
> y[n] = \sum_{m=0}^{3} x[m]\,h[n-m] \\
> \text{start } 0 + (-1) = -1 \qquad \text{length } 4 + 4 - 1 = 7
> \end{gathered}
> $$
>
> Long multiplication without carries, row $h[j]\,x$ one column further right per step of $j$:
>
> $$
> \begin{array}{rrrrrrrl}
> 1 & 2 & 3 & 1 & & & & h[-1] = 1 \\
>  & 2 & 4 & 6 & 2 & & & h[0] = 2 \\
>  & & 1 & 2 & 3 & 1 & & h[1] = 1 \\
>  & & & -1 & -2 & -3 & -1 & h[2] = -1 \\
> \hline
> 1 & 4 & 8 & 8 & 3 & -2 & -1 & y
> \end{array}
> $$
>
> $$
> y(n) = \{1, \underset{\uparrow}{4}, 8, 8, 3, -2, -1\}
> $$

### 6.2 STFT and Spectrogram

- ==**Short-time Fourier transform (STFT)**==: the DFT of every windowed frame:

  $$
  X_m[k] = \sum_{n=0}^{N-1} x[mN_h + n]\,w[n]\,e^{-j2\pi kn/N}
  $$

- **Spectrogram** = the STFT magnitude or power, usually in log, frames side by side

<img src="assets/lec02-spectrogram.png" alt="Spectrogram: frequency bins 0 to 125 against time frames 0 to 330, bright horizontal harmonic stripes" style="zoom:38%;" />

- Reading it:
  - horizontal bands in voiced regions → **harmonics** or **formants**, depending on the window length
  - rapid vertical changes → **onsets**, transitions
  - dark low-energy gaps → **silence**, closures

> [!NOTE]
>
> **Q. In music video games (e.g., RockBand, Karaoke, or Guitar Hero), a singer earns points by matching the tune for a lyric track.** *(Penn ESE 150 2018 midterm)*
>
> **(a) Using what you know from this course, how can the game process recorded sound input to identify how well the singer is performing? (quality of singing = ability to sing the right notes at the right time)**
>
> The STFT:
>
> 1. short overlapping windowed frames, e.g. 25 ms every 10 ms
> 2. DFT of each frame
> 3. per frame $i$: sung $F_0$ = spacing of the harmonic peaks
> 4. score: compare with the note expected at $\frac{iN_h}{f_s}$
>
> **(b) The singer will typically be singing along with background instrument tracks played by the game. The sound from these tracks will also be picked up by the microphone into which the singer sings. How can the game cope with the composite sound that includes both the background instruments and the singers input?**
>
> 1. known instrument tracks → their frequencies, amplitudes per frame
> 2. subtract them from each frame's spectrum → the voice remains
> 3. best: accompaniment frequencies avoid the sung notes
