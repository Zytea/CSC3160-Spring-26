# Lec 6–7: Speech Representation and Phonetics

## 0. Exam Facts

### 0.1 Past Papers

| Q1 statement, 2 marks | Asked | Key |
|---|---|---|
| vocal tract, phoneme, consonants and vowels, syllables | 2024 1.8, 2025 1.5 | ✅ phoneme: the **smallest unit of sound** distinguishing one word from another<br>✅ consonant: **complete or partial closure** of the vocal tract<br>✅ syllables: **phonological** "building blocks" of words<br>❌ vocal tract = the nasal cavity<br>❌ vocal tract without the nasal cavity<br>❌ vowel: closure<br>❌ syllables: **semantic** "building blocks" |
| DTW alignment by backtracking | 2024 final 1.10 | ✅ after the minimum distance, **backtracking** gives the optimal alignment |

| Problem | Asked | Answer |
|---|---|---|
| how the cepstrum is obtained | 2024 Q2c | convolution → FT: product → log: sum → inverse FT: $c = c_g + c_h$ |
| how the cepstrum separates source and filter | 2024 Q2d, 2026 Q3c | parts add; envelope at low quefrency, pitch peak at $q = \frac{1}{F_0}$; liftering |
| spectrum, $F_0$, spectrogram bars | 2026 Q3a, b, d | peaks = formants boosting harmonics $kF_0$<br>$F_0$ = harmonic spacing<br>dark bars = formants ⟂ $F_0$ |

### 0.2 Spectrum and DFT

- **Convolution theorem**, with $N$-point circular convolution $\circledast_N$:

  $$
  \begin{gathered}
  (x * h)[n] = \sum_{\ell=-\infty}^{\infty} x[\ell]\,h[n - \ell] \iff X(\omega)\,H(\omega) \\
  x[n]\,w[n] \iff \frac{1}{N}(X \circledast_N W)[k]
  \end{gathered}
  $$

  - **filtering** (excitation → vocal tract): convolution in time → **product** of spectra
  - **windowing** (frame selection): product in time → **convolution** with the window spectrum
    - main lobe → resolution / side lobes → leakage
- **$\boldsymbol{N}$-point DFT** (forward unscaled, inverse with $\frac{1}{N}$):
  - product of DFT coefficients → **circular** convolution
  - linear convolution without wrap-around → zero-pad both to $N \ge L_x + L_h - 1$
- **Real signal** → conjugate symmetry:

  $$
  X[(N - k) \bmod N] = X^*[k], \quad k = 0, \dots, N - 1
  $$

  - $N = 8$: bin pairs $(1, 7)$, $(2, 6)$, $(3, 5)$
  - bin $0$ (DC), bin $\frac{N}{2}$ (Nyquist, $N$ even): own partners, **real**
  - partners: conjugates ≠ equal → only magnitudes mirror → plot $0$ to $\frac{f_s}{2}$

### 0.3 Source-Filter View

- **Source-filter model**, $g$ source (glottal excitation), $h$ filter (vocal tract):

  $$
  x = g * h \qquad X = G\,H
  $$

  - source → **harmonics** at $kF_0$ (fine ripple)
  - filter → smooth **envelope**, peaks = **formants** $F_1, F_2, F_3$
  - $F_0$ ⟂ formants: a formant boosts nearby harmonics, ≠ a harmonic, ≠ $kF_0$ in general
- **$\boldsymbol{F_0}$** = vocal-fold vibration rate, period $T$ (slide: $L$):

  $$
  F_0 = \frac{1}{T}
  $$

  - typically 80–450 Hz, ← primarily vocal-fold **length**
  - $T$: repeat of the **whole** waveform ≠ the fast wiggles
  - voiced (quasi-periodic) → $F_0$ ✅
  - unvoiced (noise-like) → **no $\boldsymbol{F_0}$**: a gap in the track ≠ $F_0 = 0$

### 0.4 Cepstrum → $F_0$

- **Cepstrum** 倒谱 = inverse FT of the **log** magnitude spectrum (log: product → **sum**):

  $$
  \begin{aligned}
  x &= g * h && \text{convolution}\\
  X &= G\,H && \text{FT: product}\\
  \log\lvert X \rvert &= \log\lvert G \rvert + \log\lvert H \rvert && \text{log: sum}\\
  c(q) &= \mathcal{F}^{-1}\{\log\lvert X \rvert\} = c_g(q) + c_h(q) && \text{inverse FT}\\
  c[q] &= \text{IDFT}\{\log\lvert X[k] \rvert\} && \text{discrete}
  \end{aligned}
  $$

  - log power $\log\lvert X \rvert^2$ → values ×2, same peak locations
  - tiny magnitudes floored before the log
  - informally "the spectrum of the log spectrum"
- **Quefrency** 倒频率 $q$: the cepstrum's axis, a **time** in s or samples ≠ waveform time:
  - the period at which a pattern of the log spectrum repeats

| quefrency | low | high |
|---|---|---|
| log-spectrum variation | slow: envelope, formants | fast ripple: harmonic comb, period $F_0$ |
| part | **vocal tract** $c_h$ | **source** $c_g$: peaks at $\frac{k}{F_0}$, the first $q_0 = T = \frac{1}{F_0}$ |

- periodic in frequency ⟺ concentrated in quefrency

<img src="assets/lec06-cepstrum-quefrency.png" alt="Cepstrum against quefrency in seconds: the vocal-tract part at low quefrency left of a dashed line, an F0 peak at high quefrency" style="zoom:35%;" />

- **$\boldsymbol{F_0}$ from the peak** $q_0$, the **first** prominent peak at high quefrency:

  $$
  F_0 = \frac{f_s}{q_0}\ (q_0 \text{ in samples}) \qquad F_0 = \frac{1}{q_0}\ (q_0 \text{ in s})
  $$

  - $q_0$ in samples → no $F_0$ without $f_s$
  - $F_0$ ↑ → $q_0$ ↓: 100 Hz → 10 ms, 200 Hz → 5 ms
- **Liftering** 倒谱滤波: keep the low / high quefrencies → filter / source
  - **approximate**: speech not perfectly periodic, noisy, changing → the parts overlap
  - useful ← approximation often good enough
  - pitch carries tone, intonation → not always discarded

### 0.5 Mel Scale and Filterbank

- **Mel scale**: perceptual, pitches **judged equal in distance** by listeners:

  $$
  \begin{gathered}
  m = 2595\log_{10}\left(1 + \frac{f}{700}\right) = 1127\ln\left(1 + \frac{f}{700}\right) \\
  f = 700\left(10^{m/2595} - 1\right) \\
  m(f_2) - m(f_1) = 1127\ln\frac{700 + f_2}{700 + f_1}
  \end{gathered}
  $$

  - equal mel steps ≈ equal **perceptual** steps
  - high frequencies **compressed**: equal Hz steps → smaller pitch steps
  - 1000 Hz = 1000 mel
- **Mel filterbank** on the power spectrum, channel $r$:

  $$
  E_r = \sum_{k=0}^{N/2} H_r[k]\,\lvert X[k] \rvert^2
  $$

  - **triangles** $H_r$, centres at **equal mel steps**
  - neighbours **overlap** → one frequency in **> 1 channel**
  - Hz axis: narrow at low $f$ / broad at high $f$
  - **above 6.5 kHz poorly modelled**
  - output: one **channel** $E_r$ per filter, often as $\log(E_r + \epsilon)$

<img src="assets/lec06-mel-filterbank.png" alt="Mel filterbank up to 8 kHz: narrow overlapping triangles at low frequencies, wide ones at high frequencies, one flat edge channel above 6.5 kHz" style="zoom:30%;" />

### 0.6 MFCC

- **Pipeline**, per frame:
  1. **frame**: pre-emphasis (optional, boosts high $f$) → framing → Hamming / Hann window
  2. **spectrum**: DFT → power spectrum $\lvert X[k] \rvert^2$
  3. **mel**: mel filterbank → $E_r$ → log
  4. **DCT** → keep 12–13 low-order coefficients
     - broad spectral shape → compacted into the low-order coefficients
     - the 0th ≈ energy
- **Mel scale ≠ filterbank ≠ MFCC** (related):
  - filterbank = one stage of MFCC
  - MFCC ≈ cepstrum of the **mel** spectrum ≠ the full real cepstrum
  - MFCC index ≠ Hz, ≠ quefrency in s
> Frame size and the extracted features (hw1, 20 → 30 → 40 ms): Lec 1–5 note, §5.3

### 0.7 Pitch, Energy, Duration

- **Acoustic → perceptual** (closely related ≠ identical):
  - $F_0$ (voiced frame) → **pitch**
  - frame energy → **loudness**
- **Pitch track**: one $F_0$ per hop
  - YIN: no voiced / unvoiced decision → unvoiced values ≠ $F_0$
- **Duration** ← **boundaries**:
  - of a phone, syllable, word or phrase
  - no per-frame value

### 0.8 Jitter and Shimmer

- **Jitter / shimmer**: cycle-to-cycle variation of the period $T_i$ / the amplitude $A_i$, over $N_p$ periods:

  $$
  \begin{gathered}
  \text{jitter} = \frac{1}{N_p - 1}\sum_{i=1}^{N_p - 1}\lvert T_i - T_{i+1} \rvert \\
  \text{shimmer} = \frac{1}{N_p - 1}\sum_{i=1}^{N_p - 1}\left\lvert 20\log_{10}\frac{A_{i+1}}{A_i} \right\rvert\ \text{dB}
  \end{gathered}
  $$

  - figure: horizontal / vertical, $A_i$ peak-to-peak

<img src="assets/lec06-jitter-shimmer.png" alt="Jitter as cycle-to-cycle variation of the period, shimmer as variation of the peak amplitude" style="zoom:35%;" />

- **Cause**: irregular vocal-fold vibration → roughness, breathiness, hoarseness → detects **voice pathologies**
  - ↑ by smoking, alcohol
- **Condition**: reliably detected cycles → a **stable voiced region**
  - noise, creaky voice, octave errors, uncertain cycle boundaries → results change substantially
- **Traps**:
  - jitter ≠ speaking-rate variation
  - shimmer ≠ slow loudness change

### 0.9 Dynamic Time Warping

- **DTW**: the **similarity** of two sequences that **vary in speed** (length, speaking rate)
  - the cheapest **monotonic** alignment, by **dynamic programming**
  - locally stretches / compresses time: a frame ↔ repeated frames
  - frame $i$ ↔ frame $i$ (Euclidean matching) ❌: timing difference counted as content difference
- **Recurrence**, input $t(1), \dots, t(I)$, reference $r(1), \dots, r(J)$, one feature vector per frame:

  $$
  \begin{aligned}
  d(i, j) &= \lVert t(i) - r(j) \rVert \\
  D(0, 0) &= 0, \quad D(i, 0) = D(0, j) = \infty \\
  D(i, j) &= d(i, j) + \min\{D(i-1, j),\ D(i, j-1), \\
  &\qquad D(i-1, j-1)\}
  \end{aligned}
  $$

  - $D(i, j)$: the minimum cumulative cost of aligning $t(1), \dots, t(i)$ with $r(1), \dots, r(j)$
  - virtual origin + $\infty$ borders → first match $(1, 1)$, no initial frame skipped
  - $O(IJ)$ time and memory → a band near the diagonal: faster, may exclude the optimum
- **Steps**, the local paths **0°, 45°, 90°**:

| step from | advances | frames matched |
|---|---|---|
| $D(i-1, j-1)$: diagonal | both | $t(i)$ ↔ $r(j)$ |
| $D(i, j-1)$: horizontal | $r$ | $t(i)$ ↔ several $r$ |
| $D(i-1, j)$: vertical | $t$ | several $t$ ↔ $r(j)$ |

<img src="assets/lec06-dtw-warping-restrictions.png" alt="Four warping paths violating, top to bottom, monotonicity, continuity, the boundary conditions and the warping window" style="zoom:33%;" />

- **Path restrictions** (violated top to bottom in the figure):
  1. **monotonicity**: never back in time
  2. **continuity**: no jumps
  3. **boundary**: $(1, 1) \to (I, J)$, end to end
  4. **warping window**: a band near the diagonal
     - local slope rules → no long horizontal / vertical runs
- **Backtracking** after the minimum distance $D(I, J)$:
  1. from $(I, J)$ through the minimizing predecessors to $(1, 1)$ → the **optimal alignment**
  2. a tie → another optimal path
- **Example**: $t = (1, 2, 3)$, $r = (1, 1, 2, 4)$, $d(i, j) = \lvert t(i) - r(j) \rvert$:

| $d(i, j)$, $D(i, j)$ | $r_1 = 1$ | $r_2 = 1$ | $r_3 = 2$ | $r_4 = 4$ |
|---|---|---|---|---|
| $t_1 = 1$ | 0, **0** | 0, **0** | 1, 1 | 3, 4 |
| $t_2 = 2$ | 1, 1 | 1, 1 | 0, **0** | 2, 2 |
| $t_3 = 3$ | 2, 3 | 2, 3 | 1, 1 | 1, **1** |

- **Result**: path $(1, 1) \to (1, 2) \to (2, 3) \to (3, 4)$, $D(3, 4) = 1$ → $t_1$ ↔ $r_1, r_2$; $K = 4$ pairs → mean cost $\frac{1}{4}$:

  $$
  \begin{aligned}
  D(2, 3) &= d(2, 3) + \min\{D(1, 3), D(2, 2), D(1, 2)\}\\
  &= 0 + \min\{1, 1, 0\} = 0\\
  D(3, 4) &= d(3, 4) + \min\{D(2, 4), D(3, 3), D(2, 3)\}\\
  &= 1 + \min\{2, 1, 0\} = 1
  \end{aligned}
  $$

- **Template matching**: input vs each stored reference → the **lowest** normalized score, $K$ matched pairs:

  $$
  \text{mean cost} = \frac{D(I, J)}{K}
  $$

  - comparable across lengths
  - dividing after backtracking ≠ the recurrence optimizing the mean
  - absorbs **timing** only ≠ speaker, pronunciation, recording conditions → feature quality matters

### 0.10 Phonetics

- **Articulatory phonetics**: how the vocal organs **modify the airflow from the lungs**
  - lungs → larynx → pharynx → oral cavity (+ nasal cavity: velum 软腭 **lowered**)
  - tongue, lips, jaw, palate → constrictions, resonant cavities
- **Vocal tract** = oral tract + **nasal tract**:
  - velum raised → mouth only / lowered → nasal cavity coupled
  - nasals [m] [n] [ŋ]: oral closure + nasal path → nasal cavity = part of the **filter**
- **Source / filter**: voicing (larynx) = **source** / place, manner (above the larynx) = **filter**
  - tongue, lips move → filter, spectral envelope change
  - glottal [h] [ʔ]: at the glottis

<img src="assets/lec07-places-of-articulation.png" alt="Vocal tract with places of articulation: lips, teeth, alveolar ridge, hard palate, velum, uvula, pharynx, glottis" style="zoom:35%;" />

| | consonant | vowel |
|---|---|---|
| airflow | **complete or partial closure** of the vocal tract | no closure, no turbulent noise |
| vocal folds | voiced or unvoiced | usually voiced |
| loudness, length | quieter, shorter | louder, longer |
| described by | **voicing + place + manner** | **height + backness + roundedness** |

- **Consonant** = voicing + place + manner, each changeable alone:
  - **voicing**: vocal-fold vibration ✅ / ❌
  - **place**: where the main constriction is: bilabial 双唇, labiodental 唇齿, dental, alveolar 齿龈, postalveolar, palatal 硬腭, velar 软腭, glottal 声门
  - **manner**: how the airflow is modified:
    - **stop**: complete closure, release burst (audible / weak / absent)
    - **fricative** 擦音: narrow channel → turbulence
    - **nasal**: through the nose
    - affricate 塞擦音, approximant 近音, lateral 边音, tap 闪音
- **IPA chart**: columns = place, rows = manner, a cell pair: left voiceless / right voiced
  - [p] / [b]: voiceless / voiced bilabial stop (voicing only differs)
  - [f]: voiceless labiodental fricative ([p] → [f]: place + manner)
  - [m]: voiced bilabial nasal
  - [k]: voiceless velar stop

<img src="assets/lec07-ipa-consonants.png" alt="IPA pulmonic consonant chart: places of articulation as columns, manners as rows, voiceless symbols left and voiced right in each cell" style="zoom:38%;" />

- **Vowel** = height + backness + roundedness, a continuous space:
  - **height**: close = high [i] [u] / open = low [ɑ], near-open [æ]
  - **backness**: front / central / back
  - **roundedness**: lip rounding
  - [i] close front unrounded / [u] close back rounded
- **IPA vowel chart**: rows = height (close → open), columns = backness, a pair: left unrounded / right rounded

<img src="assets/lec07-ipa-vowels.png" alt="IPA vowel chart" style="zoom:52%;" />

- **Monophthong** 单元音: one stable quality / **diphthong** 双元音: a glide between two targets **within one syllable**
  - chart arrow = a trajectory ≠ two syllables
  - realization, even the class ← accent

<img src="assets/svg-vowel-space.svg" alt="English vowel space: front to back against high to low, with ARPAbet vowels and diphthong arrows" style="width:300px;" />

| | phone 音素 | phoneme 音位 | grapheme 字素 |
|---|---|---|---|
| is | a concrete produced sound<br>narrow transcription: aspiration, unreleased closure | the **smallest unit of sound that can distinguish one word from another** in a particular language<br>abstract, contrastive | a **letter or group of letters** representing **a single phoneme**<br>↔ phoneme ≠ 1:1 |
| notation | [tʰ], [ɾ] | /t/ | ⟨t⟩, ⟨th⟩ |
| answers | which sound was produced? | which contrastive category is intended? | which unit is in the spelling? |

- **Minimal pair** → **2 phonemes**:
  - two words differing in **one sound**, same position
  - pin / bin, pie / buy
- **Allophones** 音位变体: phones of one phoneme, context- or speaker-dependent, **no meaning change**, ← language, accent
  - /t/: [tʰ] top (stressed onset) / [t] stop (after /s/) / [ɾ] water (American flap) / [t̚] cat (unreleased, word-final)
  - **language-specific**: one phone → different phonemes in different languages
- **Transcription**:
  - **G2P**: written word → graphemes → phonemes → context-dependent phones (coarticulation, allophonic rules)
  - G2P by dictionaries / hand-written rules / statistical / neural models
  - English needs context: ⟨c⟩ = /k/ cougar, /s/ cell, ⟨sh⟩ ⟨tion⟩ ≠ letter by letter
  - **IPA**: all languages / **ARPAbet**: ASCII, American English speech technology, a convention ≠ a spelling rule
  - ARPAbet stress digits on vowels: 0 none, 1 primary, 2 secondary
- **Coarticulation**: neighbouring gestures overlap → no sharp phone boundaries
  - cues: formant transitions, bursts, frication noise, voicing onset, amplitude changes
  - automatic phone alignment = estimation → boundaries shift between annotators
  - waveform: regular cycles → vowel / silence + burst → stop / noise → fricative
- **Syllable** = (onset) + **nucleus** + (coda), rhyme = nucleus + coda, cat /kæt/ = /k/ + /æ/ + /t/:
  - nucleus: usually a vowel, **one sonority peak**
  - onset, coda: optional, cluster complexity ← language
  - the **phonological "building blocks"** of words ✅ / semantic ❌: a unit of stress, rhythm, prosody above the phone
  - #syllables = #vowel sounds: water 2, group 1, congratulation 5, international 5, categorization 6
  - **Mandarin**: initial 声母 (zero possible) + final 韵母 (medial + nucleus + coda) + **tone** (lexical)

### 0.11 Question | Method

| Question | Method |
|---|---|
| $F_0$ from a cepstral peak | the **first** peak $q_0$ at high quefrency<br>$F_0 = \frac{f_s}{q_0}$ ($q_0$ in samples) / $\frac{1}{q_0}$ ($q_0$ in s)<br>10 ms → 100 Hz, 5 ms → 200 Hz |
| hertz ↔ mel | $m = 2595\log_{10}(1 + \frac{f}{700}) = 1127\ln(1 + \frac{f}{700})$<br>$f = 700(10^{m/2595} - 1)$<br>1000 Hz ↔ 1000 mel |
| mel filter edges $k_r$, $M$ filters | 1. $M + 1$ equal mel steps from 0 to $m(\frac{f_s}{2})$<br>2. back to hertz, then bin $k = \frac{N}{f_s}f$<br>→ $k_r = \frac{700N}{f_s}\left[\left(1 + \frac{f_s}{1400}\right)^{\frac{r}{M+1}} - 1\right]$ |
| MFCC steps | 1. pre-emphasis → framing → window<br>2. DFT → $\lvert X[k] \rvert^2$<br>3. mel filterbank → log<br>4. DCT → 12–13 low-order coefficients |
| why DTW, its steps | different durations, speaking rates → frame $i$ ↔ frame $i$ ❌<br>diagonal: 1 ↔ 1 / horizontal, vertical: a frame ↔ repeated frames |
| DTW table and path | 1. $d(i, j)$ per cell<br>2. row 1, column 1: running sums<br>3. $D(i, j) = d(i, j) + \min\{D(i-1, j), D(i, j-1), D(i-1, j-1)\}$<br>4. $\text{DTW} = D(I, J)$<br>5. backtrack $(I, J) \to (1, 1)$ via the minimizing predecessor<br>steps: left / up / diagonal only (monotonic, continuous)<br>6. a tie → another optimal path<br>$X = (1, 7, 4, 4, 6)$, $Y = (1, 2, 2, 7)$ → $9$, one optimal path |
| time stamp via a DTW path | frame $n$ at $\frac{nN_h}{f_s}$ s, $n$ from 0<br>1. the word's reference frames $J$<br>2. matched input frames $I = \{i : (i, j) \in \text{path},\ j \in J\}$<br>3. $[\min I, \max I] \times \frac{N_h}{f_s}$<br>aligned plot: input frames placed by the path |
| reading a waveform | regular cycles → voiced, $F_0 = \frac{1}{T}$<br>$T$: the repeat of the whole pattern ≠ wiggles<br>noise → unvoiced, fricative<br>silence + burst → stop |
| reading a spectrum, spectrogram | peak position = frequency, height = amplitude<br>fine ripple → harmonics $kF_0$: $F_0$ = their spacing<br>envelope peaks → formants $F_1, F_2, F_3$<br>spectrogram: the same over time, broad dark horizontal bands = formants ⟂ $F_0$ |
| reading a cepstrum | low $q$ → vocal-tract envelope<br>first high-$q$ peak $q_0$ → $F_0$, again at $2q_0, 3q_0$ |
| jitter, shimmer | the two sums over the $N_p - 1$ neighbouring pairs |
| minimal pairs | one sound changed, same position, both real words → 2 phonemes |
| syllable count | one per vowel sound, a diphthong once<br>water 2, categorization 6 |

## 1. $F_0$, Energy, Duration

- ==**Fundamental frequency**== $F_0$: the **lowest frequency** of a periodic waveform = the vocal-fold vibration rate
  - harmonics at $kF_0$ → shaped by the vocal-tract formants
- ==**Energy**==, ==**power**==: acoustic measurements of a frame / ==**loudness**==: the perceptual response
- ==**Duration**==: of a phone, syllable, word or phrase → located by its **boundaries**

## 2. Cepstrum

<img src="assets/lec06-cepstrum-quefrency.png" alt="Cepstrum against quefrency in seconds: the vocal-tract part at low quefrency left of a dashed line, an F0 peak at high quefrency" style="zoom:35%;" />

- **Figure**: vocal-tract part left of the dashed line (low $q$) / $F_0$ peak at high $q$
- ==**Cepstrum**== 倒谱: the inverse Fourier transform of the **log magnitude spectrum**
  - why the log: source and filter **multiply** in the spectrum → the log makes a **sum** → the parts separate by how fast they vary across frequency
- ==**Quefrency**== $q$: the cepstrum's axis, a delay in seconds or samples
- ==**Liftering**== 倒谱滤波: keeping the low or the high quefrencies → filter or source

> [!NOTE]
>
> **Q. 2 [10 marks] Speech signal processing.** *(2024 midterm)*
>
> **c) [3] How is the Cepstrum of the speech spectrum obtained?**
>
> $$
> \begin{aligned}
> x(t) &= (g * h)(t) && \text{1. convolution}\\
> X(f) &= G(f)\,H(f) && \text{2. FT: product}\\
> \log\lvert X(f) \rvert &= \log\lvert G(f) \rvert + \log\lvert H(f) \rvert && \text{3. log: sum}\\
> c(q) &= \mathcal{F}^{-1}\{\log\lvert X(f) \rvert\} && \text{4. inverse FT}\\
> &= c_g(q) + c_h(q)
> \end{aligned}
> $$
>
> - $g$: glottal excitation (source), $h$: vocal tract (filter)
>
> **d) [3] How does the Cepstrum separate the speech source signal and vocal tract filter factors?**
>
> | Quefrency | low | high |
> |---|---|---|
> | factor | **vocal tract filter** $c_h(q)$ | **source** $c_g(q)$ |
> | log spectrum | slow envelope, formants | harmonic ripple, $F_0$ apart |
> | read off | envelope | **peak at $\boldsymbol{q = T = \frac{1}{F_0}}$** |
>
> - $c(q) = c_h(q) + c_g(q)$, a **sum** → **liftering** keeps one range → the filter or the source alone

> [!NOTE]
>
> **Q. 3 [15 points] Speech Analysis.** *(2026 midterm)*
>
> **The figure below shows four panels: (a) waveform; (b) magnitude spectrum; (c) spectrogram; (d) cepstrum of the same (voiced) audio segment. The methods asked about hold for any voiced speech signal.**
>
> <img src="assets/lec06-mid26-panels.png" alt="Four panels of one voiced segment" style="zoom:33%;" />
>
> **Hint: spectrum = $\boldsymbol{\lvert \textbf{FFT}(x(t)) \rvert}$; spectrogram = short-time spectra over time; cepstrum = IFFT of the log-magnitude spectrum. Source–filter model: $\boldsymbol{x(t) = s(t) * h(t)}$.**
>
> **(a) [3 points] (waveform → spectrum, (a) & (b)). Explain how the magnitude spectrum is computed from the waveform using the Fourier transform. Discuss how the frequencies and amplitudes of spectral components determine the positions and heights of spectral peaks (around at 600Hz, 2250Hz and 3700 Hz), and explain the roles of harmonics and vocal-tract resonances.**
>
> - $\lvert X(f) \rvert$, $X$ = the DFT of the windowed waveform
> - a component $A_i\cos(2\pi f_it + \phi_i)$ → a peak at $f_i$, height ∝ $A_i$
> - the peaks = **formants**: vocal-tract resonances boosting the source's **harmonics** $kF_0$ near them
>
> **(b) [3 points] (spectrum → $\boldsymbol{F_0}$, (b)). Explain how the fundamental frequency $\boldsymbol{F_0}$ can be estimated from the magnitude spectrum alone. State explicitly which property of the spectrum you use.**
>
> - the **harmonic series** $F_0, 2F_0, 3F_0, \dots$ → $F_0$ = the **spacing of adjacent peaks** (their GCD)
>
> **(c) [5 points] (cepstrum → $\boldsymbol{F_0}$, (d)).**
>
> **(i) [2 points] For a voiced speech signal, explain how one extracts $\boldsymbol{F_0}$ from the cepstrum (state which feature you read and how $\boldsymbol{F_0}$ is computed from it).**
>
> - the **first prominent peak in the high-quefrency region**, at $q_0$:
>
>   $$
>   F_0 = \frac{1}{q_0}\ (q_0 \text{ in s}) \qquad F_0 = \frac{f_s}{q_0}\ (q_0 \text{ in samples})
>   $$
>
> **(ii) [3 points] From a source–filter model perspective, explain why this works, and state what information each part of the cepstrum carries.**
>
> - $x = s * h$ → $\log\lvert X \rvert = \log\lvert S \rvert + \log\lvert H \rvert$: a **sum**
> - source: harmonic comb, period $F_0$ in $f$ → peaks at $q = \frac{k}{F_0}$ → the **pitch** (excitation)
> - filter: a smooth envelope → near $q = 0$, **low quefrency** → the **vocal tract**
> - periodic in frequency ⟺ concentrated in quefrency
>
> **(d) [4 points] (spectrogram, (c)).**
>
> **(i) [2 points] In the middle part of the spectrogram, what do the dense dark horizontal bars convey?**
>
> - the **formants** $F_1, F_2, F_3$: vocal-tract resonances, most of the energy, stable over the voiced segment
>
> **(ii) [2 points] What is their relationship to $\boldsymbol{F_0}$?**
>
> - **independent**: formants ← vocal-tract shape / $F_0$ ← vocal-fold rate
> - $F_0$ sets only the harmonic spacing → the bands stay put whatever $F_0$

## 3. Mel Scale, Mel Filterbank, MFCC

<img src="assets/lec06-mel-filterbank.png" alt="Mel filterbank up to 8 kHz: narrow overlapping triangles at low frequencies, wide ones at high frequencies, one flat edge channel above 6.5 kHz" style="zoom:30%;" />

- **Figure**: narrow, dense triangles at low $f$ → wide, sparse ones at high $f$ → one flat edge channel above 6.5 kHz
- ==**Mel scale**==: a **perceptual scale of pitches judged by listeners to be equal in distance**
- ==**Mel filterbank**==: overlapping triangles $H_r[k]$ on $\lvert X[k] \rvert^2$ at **equal mel steps** → one channel energy $E_r$ each
- ==**MFCC**==: the DCT of the log mel energies, low-order coefficients kept

> [!NOTE]
>
> **Q. A speech signal $\boldsymbol{x[n]}$ has been sampled at $\boldsymbol{F_s}$ samples/second. Suppose the signal is only $\boldsymbol{N}$ samples long, so we can compute its $\boldsymbol{N}$-sample DFT, $\boldsymbol{X[k]}$. The mel-frequency spectrum is then defined to be**
>
> $$
> \tilde{X}[m] = \sum_{k=0}^{N/2} H_m[k]\,\lvert X[k] \rvert, \qquad 1 \le m \le M
> $$
>
> **where the filters are given by**
>
> $$
> H_m[k] = \begin{cases}
> \frac{k - k_{m-1}}{k_m - k_{m-1}} & k_{m-1} \le k \le k_m\\
> \frac{k_{m+1} - k}{k_{m+1} - k_m} & k_m \le k \le k_{m+1}\\
> 0 & \text{otherwise}
> \end{cases}
> $$
>
> **where $\boldsymbol{k_0 = 0}$ and $\boldsymbol{k_{M+1} = \frac{N}{2}}$. The hertz-to-mel conversion is**
>
> $$
> \begin{gathered}
> \text{mel} = G\ln\left(1 + \frac{f}{700}\right), \\
> G = \frac{1000}{\ln\left(1 + \frac{1000}{700}\right)}
> \end{gathered}
> $$
>
> **Find a formula for $\boldsymbol{k_m}$, $\boldsymbol{1 \le m \le M}$. Your formula should depend on $\boldsymbol{m}$, $\boldsymbol{M}$, $\boldsymbol{N}$, and/or $\boldsymbol{F_s}$.** *(UIUC ECE 417 2016 exam 1)*
>
> - $G\ln(\cdot) = 2595\log_{10}(\cdot)$: the same mel scale
> - $k_0, \dots, k_{M+1}$: **equal mel steps** from 0 to $\frac{F_s}{2}$ → $M + 1$ steps:
>
>   $$
>   \begin{aligned}
>   \text{mel}_m &= \frac{m}{M+1}\,\text{mel}\left(\frac{F_s}{2}\right) = \frac{m}{M+1}\,G\ln\left(1 + \frac{F_s}{1400}\right)\\
>   f_m &= 700\left(e^{\text{mel}_m/G} - 1\right) = 700\left[\left(1 + \frac{F_s}{1400}\right)^{\frac{m}{M+1}} - 1\right] && G \text{ cancels}\\
>   k_m &= \frac{N}{F_s}\,f_m = \boldsymbol{\frac{700N}{F_s}\left[\left(1 + \frac{F_s}{1400}\right)^{\frac{m}{M+1}} - 1\right]} && \text{bin } k \text{ at } \frac{kF_s}{N}
>   \end{aligned}
>   $$
>
> - $k_m$ rounded to an integer bin
> - the official answer's exponent $\frac{m}{M}$ ❌: $k_M = \frac{N}{2} = k_{M+1}$ → filter $M$ loses its falling half

## 4. Jitter and Shimmer

<img src="assets/lec06-jitter-shimmer.png" alt="Jitter as cycle-to-cycle variation of the period, shimmer as variation of the peak amplitude" style="zoom:35%;" />

- **Figure**: jitter → horizontal, the period $T_i$ / shimmer → vertical, the amplitude $A_i$
- ==**Jitter**==: cycle-to-cycle variation of the **period**
- ==**Shimmer**==: cycle-to-cycle variation of the **amplitude**

## 5. Dynamic Time Warping

<img src="assets/lec06-dtw-matching.png" alt="Direct frame-by-frame matching vs time-warped matching between two sequences" style="zoom:35%;" />

- **Figure**: direct matching pairs frame $i$ with frame $i$ / warped matching stretches and compresses time
- ==**DTW**==: **similarity** by the cheapest **monotonic alignment**, by **dynamic programming**, $D(I, J)$ = the minimum total cost

<img src="assets/lec06-dtw-warping-restrictions.png" alt="Four warping paths violating, top to bottom, monotonicity, continuity, the boundary conditions and the warping window" style="zoom:33%;" />

- **Figure**: top to bottom, paths violating each restriction:
  1. ==**monotonicity**==: never goes back in time
  2. ==**continuity**==: no jumps
  3. ==**boundary conditions**==: starts at $(1, 1)$, ends at $(I, J)$
  4. ==**warping window**==: not too far from the diagonal
- ==**Backtracking**==: from $(I, J)$ to $(1, 1)$ through the minimizing predecessor at each cell → the **optimal alignment**

> [!NOTE]
>
> **Q. Let the local cost measure be $\boldsymbol{c(x, y) = \lvert x - y \rvert}$ for real features $\boldsymbol{x, y}$, and let $\boldsymbol{X = (1, 7, 4, 4, 6)}$ and $\boldsymbol{Y = (1, 2, 2, 7)}$.**
>
> **Execute the algorithm by hand to compute $\boldsymbol{\textbf{DTW}(X, Y)}$: specify the cost matrix $\boldsymbol{C}$ and the accumulated cost matrix $\boldsymbol{D}$.**
>
> **Specify an optimal warping path. Is there another optimal warping path?** *(Erlangen Music Processing, DTW exercise 2)*
>
> Cells $C$, $D$, rows: input $X$, columns: reference $Y$, the path in bold:
>
> | | $y_1 = 1$ | $y_2 = 2$ | $y_3 = 2$ | $y_4 = 7$ |
> |---|---|---|---|---|
> | $x_1 = 1$ | 0, **0** | 1, **1** | 1, **2** | 6, 8 |
> | $x_2 = 7$ | 6, 6 | 5, 5 | 5, 6 | 0, **2** |
> | $x_3 = 4$ | 3, 9 | 2, 7 | 2, 7 | 3, **5** |
> | $x_4 = 4$ | 3, 12 | 2, 9 | 2, 9 | 3, **8** |
> | $x_5 = 6$ | 5, 17 | 4, 13 | 4, 13 | 1, **9** |
>
> - row 1, column 1: running sums
>
> $$
> \textbf{DTW}(X, Y) = D(5, 4) = 1 + \min\{8, 13, 9\} = \boldsymbol{9}
> $$
>
> ```text
> (5,4) ← (4,4)    min{D(4,4)=8, D(5,3)=13, D(4,3)=9}
> (4,4) ← (3,4)    min{D(3,4)=5, D(4,3)=9, D(3,3)=7}
> (3,4) ← (2,4)    min{D(2,4)=2, D(3,3)=7, D(2,3)=6}
> (2,4) ← (1,3)    min{D(1,4)=8, D(2,3)=6, D(1,3)=2}
> (1,3) ← (1,2) ← (1,1)    row 1: one finite predecessor
> ```
>
> $$
> \begin{gathered}
> (1, 1), (1, 2), (1, 3), (2, 4), (3, 4), (4, 4), (5, 4) \\
> 0 + 1 + 1 + 0 + 3 + 3 + 1 = 9
> \end{gathered}
> $$
>
> Another optimal path ❌: every backtracking step has a **unique** minimum.

## 6. Articulatory Phonetics

<img src="assets/lec07-places-of-articulation.png" alt="Vocal tract with places of articulation: lips, teeth, alveolar ridge, hard palate, velum, uvula, pharynx, glottis" style="zoom:35%;" />

- **Figure**: places of articulation from the lips back to the glottis
- ==**Articulatory phonetics**==: speech sounds by how the vocal organs **shape the airflow from the lungs**
- ==**Vocal tract**== = the **oral tract** + the **nasal tract**
  - velum **lowered** → the nasal cavity joins → nasal sounds resonate in both

## 7. Consonants and Vowels

<img src="assets/lec07-ipa-consonants.png" alt="IPA pulmonic consonant chart: places of articulation as columns, manners as rows, voiceless symbols left and voiced right in each cell" style="zoom:38%;" />

- **Figure**: columns = place, rows = manner, left = voiceless / right = voiced → a coordinate system for articulation
- ==**Consonant**==: a **complete or partial closure** of the vocal tract, three dimensions each changeable alone
  - ==**stop**==: complete closure / ==**fricative**==: narrow channel → turbulence / ==**nasal**==: through the nose
- ==**Vowel**==: no constriction narrow enough for closure or turbulence → height, backness, roundedness, a continuous space

<img src="assets/svg-vowel-space.svg" alt="English vowel space: front to back against high to low, with ARPAbet vowels and diphthong arrows" style="width:300px;" />

- **Figure**: front → back across, high → low down, ARPAbet labels, arrows = diphthongs
- ==**Monophthong**==: one stable vowel quality / ==**Diphthong**==: a movement from one target toward another **within one syllable**

## 8. Phones, Phonemes and Graphemes

- **Three levels**:
  - ==**phone**== 音素: an actually produced sound, [tʰ]
  - ==**phoneme**== 音位: the **smallest unit of sound that can distinguish one word from another** in a particular language, /t/
  - ==**grapheme**== 字素: a letter or group of letters for one phoneme, ⟨th⟩
- ==**Allophones**== 音位变体: phones realizing one phoneme without a meaning contrast
- ==**G2P**==: written word → graphemes → phonemes → context-dependent phones
- ==**Coarticulation**==: gestures of neighbouring phones overlap → boundaries estimated

> [!NOTE]
>
> **Q. Illustrate the English phonemic contrasts below with minimal pairs, one exhibiting the contrast in initial position and the other in final position, if possible.**
>
> **The first is done for you: 1) /p, b/: pie, buy and rope, robe.**
>
> **2) /t, d/, 3) /k, g/, 4) /f, v/, 5) /θ, ð/, 6) /s, z/, 7) /m, n/, 8) /n, ŋ/, 9) /r, l/, 10) /tʃ, dʒ/, 11) /ʃ, ʒ/, 12) /p, f/, 13) /d, z/, 14) /t, θ/, 15) /d, ð/, 16) /ʃ, tʃ/, 17) /h, w/, 18) /s, θ/** *(Halle & Clements, Problem Book in Phonology)*
>
> | | Contrast | Initial | Final |
> |---|---|---|---|
> | 1 | /p, b/ | pie, buy | rope, robe |
> | 2 | /t, d/ | tie, die | bat, bad |
> | 3 | /k, g/ | coat, goat | back, bag |
> | 4 | /f, v/ | fan, van | safe, save |
> | 5 | /θ, ð/ | thigh, thy | teeth, teethe |
> | 6 | /s, z/ | sip, zip | bus, buzz |
> | 7 | /m, n/ | map, nap | some, sun |
> | 8 | /n, ŋ/ | ❌: no English word begins with /ŋ/ | sin, sing |
> | 9 | /r, l/ | right, light | bear, bell |
> | 10 | /tʃ, dʒ/ | chin, gin | rich, ridge |
> | 11 | /ʃ, ʒ/ | ❌: only loanwords such as genre begin with /ʒ/ | ruche, rouge |
> | 12 | /p, f/ | pan, fan | cup, cuff |
> | 13 | /d, z/ | dip, zip | bud, buzz |
> | 14 | /t, θ/ | tin, thin | boot, booth |
> | 15 | /d, ð/ | dough, though | breed, breathe |
> | 16 | /ʃ, tʃ/ | shin, chin | wish, witch |
> | 17 | /h, w/ | hit, wit | ❌: no English word ends in /h/ or /w/ |
> | 18 | /s, θ/ | sink, think | mass, math |
>
> - each pair: **one sound differs, in the same position** → **2 phonemes**
> - ❌: English never puts one of the two sounds there

## 9. Syllables

- ==**Syllable**==: a phonological unit around **one nucleus** (usually a vowel), optional **onset** before, **coda** after
  - cat /kæt/: onset /k/, nucleus /æ/, coda /t/
  - Mandarin: nǐ = n + i + 3rd tone, hǎo = h + ao + 3rd tone

> [!NOTE]
>
> **Q. Syllable examples: Congratulation, International, Water, Group, Categorization.** *(slide exercise)*
>
> One syllable per vowel sound, a diphthong once:
>
> | Word | IPA, American | Syllables | Split |
> |---|---|---|---|
> | Congratulation | /kənˌɡrætʃəˈleɪʃən/ | 5 | con-grat-u-la-tion |
> | International | /ˌɪntɚˈnæʃənəl/ | 5 | in-ter-na-tion-al |
> | Water | /ˈwɔːtɚ/ | 2 | wa-ter |
> | Group | /ɡruːp/ | 1 | group |
> | Categorization | /ˌkætəɡərəˈzeɪʃən/ | 6 | cat-e-gor-i-za-tion |
>
> - ⟨ou⟩ of group, ⟨io⟩ of -tion: one vowel each
> - group: onset /ɡr/, nucleus /uː/, coda /p/

> [!NOTE]
>
> **Q. 1.5 [2] Which statement is correct?**
>
> A) The vocal tract is the nasal cavity.
>
> **B) A phoneme is the smallest unit of sound that can distinguish one word from another in a particular language.**
>
> C) Vowels are speech sounds articulated with a complete or partial closure of the vocal tract.
>
> D) Syllables are considered the semantic "building blocks" of words. *(2025 midterm)*
>
> A) ❌: vocal tract = oral tract + nasal tract
>
> B) ✅: the slide's phoneme definition
>
> C) ❌: the slide's **consonant** definition
>
> D) ❌: **phonological** "building blocks", units of sound

> [!NOTE]
>
> **Q. 1.8 [2] Which statement is incorrect?**
>
> a) Consonants are speech sounds articulated with a complete or partial closure of the vocal tract.
>
> **b) The vocal tract does not include the nasal cavity.**
>
> c) Phoneme is the smallest unit of sound that can distinguish one word from another in a particular language.
>
> d) Syllables are considered the phonological "building blocks" of words. *(2024 midterm)*
>
> a) ✅: the slide's consonant definition
>
> b) ❌: vocal tract = oral tract + **nasal tract**
>
> c) ✅: the slide's phoneme definition
>
> d) ✅: the slide's syllable wording
