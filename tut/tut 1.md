## Information

### Goal

The seminars are intended to **review and practise important concepts** introduced in lectures. They will focus on major topics that can be assessed through **short-answer and problem-solving questions**. I will share feedback with the instructor about students' progress and the topics covered in seminars, which may help inform the design or revision of exam questions.

However, multiple-choice questions may draw on **all material covered in lectures**. Therefore, attending seminars is not a substitute for attending lectures.

Seminars will also address concepts and techniques used in assignments. These notes are deliberately detailed so that students who cannot attend can still follow the material. After each assignment, there will be an answer session covering standard solutions and explaining how to solve the problems. Students can also raise questions about their grading during these sessions.

### Arrangements

Seminars are planned to be held **monthly**, although the schedule may be adjusted to reflect teaching progress. The detailed schedule is in the *Information* folder. An email reminder will be sent before each seminar.

If you cannot attend, seminar materials will be uploaded to Blackboard (BB). These materials cover the seminar content, but attending in person is encouraged because it provides an opportunity to ask questions and clarify the main points.

### Purpose

Many students are familiar with machine learning or large language models (LLMs), even if they have not studied them systematically. Connecting these technologies to speech may be less familiar. The seminars aim to **bridge this gap** by showing how speech processing relates to machine learning and language technologies in the LLM era.

---

# Content

> **Topics not covered in depth:** vowels, consonants, syllables, prosody, and the source–filter model. Some of these ideas are introduced briefly where they are needed to explain the topics below.

## 1. The concept of a phoneme

A **phoneme** is the **smallest abstract sound category that can distinguish meaning** in a particular language. For example, /p/ and /b/ distinguish *pat* from *bat* in English.

A phoneme is an abstract linguistic category, not one specific physical sound. The actual sounds produced by speakers are called **phones**. Different contextual or speaker-dependent realisations of the same phoneme are called **allophones** when they do not change the word's meaning.

## 2. Tone and intonation; speech and utterance

- **Tone** is the use of **pitch to distinguish words or grammatical forms**, often at the syllable level. For example, in Mandarin, changing the pitch contour of a syllable can change the word's meaning.
- **Intonation** is the pattern of pitch across a **phrase or utterance**. It can signal meanings such as whether an utterance is a statement or question, which word is in focus, or what attitude the speaker conveys.
- A **tune** is a particular pitch pattern that realises an intonation pattern.
- **Speech** can refer to the general process or ability of producing spoken language, or to the spoken signal in general.
- An **utterance** is a particular, meaningful stretch of speech produced by a speaker. It is a concrete event with a beginning and an end; it does not necessarily have to be separated from other speech by silence.

## 3. Frequency, period, and amplitude

A simple sinusoidal wave can be represented as

$$
x(t)=A\cos(2\pi ft+\phi),
$$

where:

- $A$ is the **amplitude**, the maximum displacement from the equilibrium value;
- $f$ is the **frequency**, measured in hertz (Hz);
- $t$ is time, measured in seconds;
- $\phi$ is the **phase**, which determines the wave's starting position.

The **period** $T$ is the time taken to complete one cycle. Frequency and period are reciprocals:

$$
f=\frac{1}{T},
\qquad
T=\frac{1}{f}.
$$

The **angular frequency** $\omega$, measured in radians per second, is

$$
\omega=2\pi f.
$$

A larger amplitude generally means a larger pressure variation, but perceived loudness is not determined by amplitude alone; it also depends on frequency and other perceptual factors.

## 4. Why sound waves are represented using sine and cosine; why a voiced vowel waveform repeats

### 4.1 Sines and cosines are the natural model of oscillation

An **oscillation** is a quantity that swings back and forth around an equilibrium, periodically. A **sine (or cosine) wave** is the simplest possible oscillation because it has exactly one repeating rhythm: a single smooth, symmetric up‑and‑down motion.

The key point is that this is not just a convenient drawing choice — it is *mathematically forced*. The most basic oscillating system, the **simple harmonic oscillator (SHO)**, obeys a specific equation, and the *only* elementary functions that satisfy it are sines and cosines.

The SHO follows the differential equation

$$
\frac{d^2 q}{dt^2}+\omega^2q=0,
$$

where $q(t)$ is the displacement of the system (for example, a mass on a spring) and $\omega$ is a constant tied to how stiff the system is.

**Why this equation?** A simple oscillator is defined by a *restoring force* that is proportional to displacement and opposite in direction (Hooke's law, $F=-kq$). By Newton's second law, $F=m\ddot q$:

$$
m\frac{d^2q}{dt^2}=-kq
\;\;\Rightarrow\;\;
\frac{d^2q}{dt^2}+\frac{k}{m}q=0.
$$

Writing $\omega^2=k/m$ gives the equation above, so the SHO equation is simply Newton's law applied to a linear restoring force.

**Why do sines and cosines solve it?** The equation says that the acceleration is proportional to the displacement, but opposite in sign. Take $q(t)=\cos(\omega t)$. Its second derivative is

$$
\frac{d^2q}{dt^2}=-\omega^2\cos(\omega t)=-\omega^2q.
$$

Substituting gives $\frac{d^2q}{dt^2}+\omega^2q=-\omega^2q+\omega^2q=0$. Two facts matter here:

- The second derivative of a sine or cosine **reproduces itself** (up to a sign). No other elementary function has this self‑similar property, which is what makes them the unique natural solution.
- Because the equation is **linear and second order**, the most general solution is a combination of the two independent solutions $\cos(\omega t)$ and $\sin(\omega t)$. Using a phase shift, that combination collapses into one clean form:

$$
q(t)=A\cos(\omega t+\phi).
$$

### 4.2 From a mass on a spring to sound pressure

A **sound** in air is a small, periodic variation in pressure. When a speaker cone (or the vocal folds) vibrates, it pushes and pulls on the air, and the pressure at a fixed point rises and falls. If that vibration is simple — a single pure pitch — the pressure at that point does the same back‑and‑forth motion as the mass on the spring. A single sinusoidal component of sound pressure can therefore be written as

$$
p(t)=A\cos(\omega t+\phi),
$$

where

- $A$ is the **amplitude** — the size of the pressure swing (larger $A$ is generally louder);
- $\omega=2\pi f$ is the **angular frequency** — how fast it oscillates (determines pitch);
- $\phi$ is the **phase** — where in the cycle it starts (for example, at its maximum, or crossing zero going up).

A single pure tone (such as a tuning fork) corresponds almost exactly to this one sinusoid, which is why the sine wave is the simplest model of sound.

### 4.3 The wave equation, and where the term $c^2\,\partial^2 p/\partial x^2$ comes from

The SHO describes oscillation at **one fixed place**. Real sound also **propagates**: the pressure disturbance moves outward from its source. We need an equation in two variables — position $x$ and time $t$ — giving $p(x,t)$. In one dimension the sound‑pressure wave is modelled by the **wave equation**

$$
\frac{\partial^2p}{\partial t^2}
=
c^2\frac{\partial^2p}{\partial x^2},
$$

where $c$ is the speed of sound. The left side is how the pressure at a point accelerates in time (the same role as $d^2q/dt^2$ in the SHO); the right side is the **curvature of the pressure in space**, scaled by $c^2$. That right‑hand term is the part worth deriving, so here is where it comes from.

**Set up a thin slice of air.** Take a short segment of a tube between $x$ and $x+dx$, with cross‑sectional area $S$ and density $\rho$. Its mass is $\rho\,S\,dx$. Let $\xi(x,t)$ be the back‑and‑forth displacement of the slice at position $x$, and $p(x,t)$ the small pressure variation due to the sound.

**Strain from displacement.** The slice's left face moves by $\xi(x,t)$ and its right face by $\xi(x+dx,t)$, so its fractional change in length (the **strain**) is

$$
\text{strain}\approx\frac{\partial \xi}{\partial x}.
$$

**Strain to pressure.** For an elastic material, the pressure change is proportional to the compression, with proportionality constant equal to the **bulk modulus** $B$ (a measure of stiffness):

$$
p(x,t)=-B\,\frac{\partial \xi}{\partial x}.
$$

The minus sign says that compression ($\partial\xi/\partial x<0$) raises the pressure. This is the elastic analogue of Hooke's law, with $B$ playing the role of the spring stiffness.

**Force from the pressure difference.** Pressure pushes on each face, and the net force is the difference in pressure across the slice:

$$
F=S\,p(x,t)-S\,p(x+dx,t)\approx-S\,\frac{\partial p}{\partial x}\,dx.
$$

Substituting $p=-B\,\partial\xi/\partial x$ gives

$$
F\approx-S\,\frac{\partial}{\partial x}\!\left(-B\frac{\partial \xi}{\partial x}\right)dx
=S\,B\,\frac{\partial^2 \xi}{\partial x^2}\,dx.
$$

**This is where the second spatial derivative appears.** It comes from taking *two* spatial derivatives: the first, $\partial\xi/\partial x$, gave the strain (how the slice differs from its neighbour); the second, $\partial^2\xi/\partial x^2$, is the difference between the pressures on the two faces — that is, the local curvature of the displacement field.

**Newton's second law.** Setting force equal to mass times acceleration,

$$
\rho\,S\,dx\cdot\frac{\partial^2 \xi}{\partial t^2}
=
S\,B\,\frac{\partial^2 \xi}{\partial x^2}\,dx,
$$

and cancelling $S\,dx$,

$$
\rho\,\frac{\partial^2 \xi}{\partial t^2}
=
B\,\frac{\partial^2 \xi}{\partial x^2}.
$$

Dividing by $\rho$ and defining $c^2\equiv B/\rho$ gives the wave equation for the displacement,

$$
\frac{\partial^2 \xi}{\partial t^2}=c^2\,\frac{\partial^2 \xi}{\partial x^2}.
$$

**From displacement to pressure.** Because $p=-B\,\partial\xi/\partial x$ with $B$ constant, $p$ is a constant times the *spatial derivative* of $\xi$. Since $c$ and $\rho$ are constants, taking $\partial/\partial x$ of the whole displacement equation commutes with the other derivatives, so the same equation holds for $p$:

$$
\boxed{\frac{\partial^2 p}{\partial t^2}=c^2\,\frac{\partial^2 p}{\partial x^2}.}
$$

**What the two pieces mean.** The right‑hand side $c^2\,\partial^2p/\partial x^2$ splits into a *material property* and a *shape* term.

- $c^2=B/\rho$ is **stiffness over inertia**. $B$ is how hard it is to compress the air (springiness); $\rho$ is how much mass must be moved (inertia). A stiffer medium pushes neighbours back harder, so the wave travels faster; a denser medium resists acceleration, so it travels slower, giving $c=\sqrt{B/\rho}$. (For air, $B=\gamma p_{\text{atm}}\approx1.4\times10^{5}$ Pa and $\rho\approx1.2$ kg/m$^3$, giving $c\approx343$ m/s.)
- $\partial^2p/\partial x^2$ is the **spatial curvature** of the pressure — how the pressure at a point differs from its neighbours, roughly $[p(x-\Delta x)-2p(x)+p(x+\Delta x)]/(\Delta x)^2$. If the pressure is flat in space this term is zero, there is no net force, and nothing propagates.

**The message of the whole equation:** the pressure accelerates in time in direct proportion to its spatial curvature. A bump in pressure pushes on its neighbours, flattens out, and spreads — which is precisely a wave travelling along at speed $c$.

### 4.4 Sinusoidal travelling waves solve the wave equation

A **travelling sinusoidal wave** has the form

$$
p(x,t)=A\cos(kx-\omega t+\phi),
$$

where $k=2\pi/\lambda$ is the **spatial** wavenumber and $\omega$ is the **temporal** angular frequency. It is a fixed sine shape that slides along $x$ as time advances.

Verifying it against the wave equation:

$$
\frac{\partial^2 p}{\partial t^2}=-\omega^2\,p,
\qquad
\frac{\partial^2 p}{\partial x^2}=-k^2\,p.
$$

Substituting gives $-\omega^2 p=c^2(-k^2 p)$, i.e. $\omega^2=c^2k^2$, or

$$
\omega=ck
\quad\Longleftrightarrow\quad
f\lambda=c.
$$

So the travelling sinusoid is a solution **provided the frequency and wavelength obey $f\lambda=c$**, the usual speed‑equals‑frequency‑times‑wavelength relation.

**Connecting the two pictures.** Fix a single point $x=x_0$. The travelling wave becomes

$$
p(x_0,t)=A\cos\big((kx_0+\phi)-\omega t\big),
$$

which is just a simple cosine in $t$ — exactly the SHO / single‑pitch form $A\cos(\omega t+\phi)$, with the spatial part absorbed into the phase. The two descriptions are the same physics seen two ways:

| View | Equation | What oscillates |
|---|---|---|
| One point in time | $\ddot q+\omega^2q=0$ $\Rightarrow A\cos(\omega t+\phi)$ | pressure at a fixed spot |
| Whole medium | $\partial^2p/\partial t^2=c^2\,\partial^2p/\partial x^2$ | a wave sliding through space |

In short: a mass on a spring must move as a sine/cosine because its restoring force is linear; sound at one microphone is that same oscillation (pressure instead of position); when the disturbance is allowed to move through space, the governing equation becomes the wave equation, whose travelling‑wave solutions are still sinusoidal; and freezing the wave at one place returns the simple cosine.

Sine and cosine are the same kind of wave with a phase shift:

$$
\cos(\theta)=\sin\left(\theta+\frac{\pi}{2}\right).
$$

**Euler's formula** connects sinusoidal functions to complex exponentials:

$$
e^{j\theta}=\cos\theta+j\sin\theta,
$$

where $j=\sqrt{-1}$. This connection is useful because Fourier analysis represents a signal using complex exponentials.

### 4.5 Why a voiced vowel waveform repeats

A voiced speech sound is usually **not a single sinusoid**. It is a complex signal that can be represented as a sum of sinusoidal components. For a periodic signal, this can be written as a Fourier series:

$$
x(t)=\sum_{k=1}^{\infty} A_k\cos(2\pi kF_0t+\phi_k).
$$

The waveform of a voiced vowel such as [iy] looks repetitive because the vocal folds vibrate in **nearly repeating cycles**. Each cycle produces a similar glottal pulse. While the vowel is being held, the vocal tract also remains relatively stable, so similar cycles continue over the vowel's duration. Speech is usually **quasi-periodic**, rather than perfectly periodic, because the vocal‑fold vibration and articulator positions change slightly over time.
## 5. Analog-to-digital conversion: sampling and quantization

**Analog-to-digital conversion** turns a continuous sound-pressure signal into a sequence of digital values. It has two main steps:

1. **Sampling** measures the waveform at regular time intervals. If the sample rate is $f_s$ samples per second, the sampling interval is

   $$
   T_s=\frac{1}{f_s}.
   $$

   If the continuous signal is $x(t)$, its sampled version is

   $$
   x[n]=x(nT_s)=x\left(\frac{n}{f_s}\right).
   $$

2. **Quantization** maps each sample value to one of a finite set of allowed amplitude levels. For example, a $B$-bit quantizer can represent up to

   $$
   2^B
   $$

   distinct levels.

Sampling discretises **time**; quantization discretises **amplitude**.

## 6. Nyquist frequency and aliasing

The **Nyquist frequency** is half the sampling rate:

$$
f_{\text{Nyquist}}=\frac{f_s}{2}.
$$

The sampling theorem says that a signal whose frequency content is limited to below $f_s/2$ can, in principle, be reconstructed from its samples, provided it is sampled appropriately. This is often introduced as requiring at least **two samples per cycle** of the highest frequency. In practice, sampling exactly at the two-samples-per-cycle limit is not sufficient for reliable measurements in all cases, so signals are usually low-pass filtered before sampling.

If a signal contains frequencies above the Nyquist frequency, those frequencies can appear as incorrect lower frequencies in the sampled signal. This effect is called **aliasing**. An **anti-aliasing filter** is therefore commonly applied before sampling.

For example, a sampling rate of $16{,}000$ Hz has a Nyquist frequency of

$$
\frac{16{,}000}{2}=8{,}000\text{ Hz}.
$$

## 7. Fundamental frequency ($F_0$)

The **fundamental frequency**, written $F_0$, is the repetition rate of the vocal-fold vibration in a voiced sound. If one vocal-fold cycle takes $T_0$ seconds, then

$$
F_0=\frac{1}{T_0}.
$$

In the spectrum of a voiced sound, harmonics typically occur at

$$
F_0,\;2F_0,\;3F_0,\;4F_0,\ldots
$$

so the spacing between adjacent harmonics is approximately $F_0$. The closely spaced wiggles visible in a waveform should not be confused with the slower repetition rate of the whole waveform.

The perceived **pitch** is closely related to $F_0$, although pitch is a perceptual property and does not always correspond to a single spectral component in a simple way.

![](assets/pitch_track.png)

*The figure shows a waveform and an estimated $F_0$ track for "Three o'clock?" The $F_0$ track is present only in voiced regions. A missing part of the track means that the pitch tracker did not find reliable voicing there; it does not mean that $F_0$ is zero.*

## 8. Relationship between $F_0$ and $F_1,F_2,\ldots$

$F_0$ and the formant frequencies $F_1,F_2,\ldots$ describe different aspects of voiced speech:

- **$F_0$** is determined mainly by the rate of vocal-fold vibration. It sets the spacing of the harmonics.
- **Formants** are resonances of the vocal tract. $F_1,F_2,\ldots$ depend mainly on the shape of the vocal tract, including the positions of the tongue, lips, and jaw.

Formant frequencies are **not generally integer multiples of $F_0$**. They describe the broad resonant shape of the vocal tract's frequency response, while the harmonics are discrete frequencies generated by the periodic source.

A simplified source–filter description writes the frequency-domain speech signal as

$$
X(f)=G(f)H(f),
$$

where $G(f)$ is the spectrum of the glottal source and $H(f)$ is the vocal-tract filter. The output contains harmonics at frequencies near $nF_0$, with amplitudes shaped by both source and filter:

$$
|X(nF_0)|=|G(nF_0)H(nF_0)|.
$$

A harmonic near a formant resonance may be amplified. The formant itself is not the harmonic; it is a resonance that shapes the amplitudes of nearby harmonics. This is why $F_0$ and formant frequencies are conceptually distinct, even though both affect the measured spectrum.

## 9. Power, intensity, and decibels

For a discrete signal with $N$ samples $x[n]$, the **mean-square value** is

$$
P_{\text{mean}}=\frac{1}{N}\sum_{n=0}^{N-1}x[n]^2.
$$

If the samples represent sound pressure $p[n]$ measured in pascals, the root-mean-square pressure is

$$
p_{\text{rms}}
=
\sqrt{\frac{1}{N}\sum_{n=0}^{N-1}p[n]^2}.
$$

Sound pressure level is commonly measured in **decibels relative to a reference pressure**:

$$
L_p
=
20\log_{10}\left(\frac{p_{\text{rms}}}{p_{\text{ref}}}\right)
=
10\log_{10}\left(
\frac{\frac{1}{N}\sum_{n=0}^{N-1}p[n]^2}{p_{\text{ref}}^2}
\right)
\text{ dB SPL},
$$

where the reference pressure in air is conventionally

$$
p_{\text{ref}}=2\times10^{-5}\text{ Pa}.
$$

The denominator is $p_{\text{ref}}^2$ when the formula uses mean-square pressure. If the signal is stored as uncalibrated digital samples, its values cannot be converted directly to dB SPL without knowing how the digital values relate to physical pressure.

A **decibel (dB)** is a logarithmic ratio, not an absolute measure by itself. For power or intensity ratios, the formula uses $10\log_{10}$; for amplitude or pressure ratios, it uses $20\log_{10}$, because power is proportional to amplitude squared.

Physical **intensity** is power per unit area. In speech analysis, sound pressure level is often the more directly measured quantity. Neither sound level nor amplitude is identical to perceived loudness.

## 10. Pitch, loudness, the mel scale, filterbank channels, and dB

- **Pitch** is the perceptual correlate of $F_0$: a higher $F_0$ is generally heard as a higher pitch.
- **Loudness** is the perceptual correlate of sound level. A higher sound pressure level is generally heard as louder, but the relationship is not linear. Perceived loudness also depends on frequency and listening conditions.

The **mel scale** is a perceptual frequency scale that approximates how listeners judge pitch-related frequency distances. Under this scale, equal differences in mel correspond approximately to equal perceptual steps. One common conversion from frequency $f$, in hertz, to mel frequency $m$ is

$$
m(f)=1127\ln\left(1+\frac{f}{700}\right).
$$

The logarithmic form means that equal mel intervals do not correspond to equal differences in hertz. For two frequencies $f_1$ and $f_2$,

$$
m(f_2)-m(f_1)
=
1127\ln\left(\frac{700+f_2}{700+f_1}\right).
$$

Thus, equal mel differences correspond to equal ratios of $700+f$, so larger differences in hertz are generally needed at higher frequencies to produce the same mel difference. The inverse conversion is

$$
f=700\left(e^{m/1127}-1\right).
$$

A **mel filterbank** applies a set of filters whose centre frequencies are spaced on the mel scale. Each filter produces one scalar output, called a **channel**. A channel typically represents the energy in one mel-spaced frequency band; it is often converted to log energy.

If $H_r[k]$ is the weight of filter $r$ at frequency bin $k$, a typical filterbank energy is

$$
E_r=\sum_k H_r[k]|X[k]|^2,
$$

and its log energy may be written as

$$
z_r=\ln(E_r+\epsilon),
$$

where $\epsilon$ is a small value used to avoid taking the logarithm of zero. For one frame, a filterbank with $M$ filters produces a vector such as

$$
\mathbf{z}=[z_1,z_2,\ldots,z_M]\in\mathbb{R}^M.
$$

For example, a filterbank may have $80$ or $128$ channels.

## 11. The spectrum

The **spectrum** represents the frequency components in a signal and their magnitudes or powers. It is an alternative representation of the waveform: instead of showing amplitude over time, it shows frequency content over a short interval of time.

For a continuous signal $x(t)$, its Fourier transform is

$$
X(f)=\int_{-\infty}^{\infty}x(t)e^{-j2\pi ft}\,dt.
$$

The **magnitude spectrum** is $|X(f)|$, while the **power spectrum** is commonly represented by $|X(f)|^2$.

A spectrum is useful because its peaks and overall shape reveal acoustic properties of speech. For voiced speech, the fine, regularly spaced spectral peaks correspond to harmonics; the broader spectral envelope is shaped by vocal-tract resonances. These patterns help characterise different speech sounds.

**Relationship between Figures 15.19 and 15.20:** Figure 15.19 shows a time-domain waveform of the vowel [ae]. Figure 15.20 shows a spectrum calculated from a short section of that waveform. The repeated cycles in the waveform correspond to regularly spaced harmonics in the spectrum. The broad peaks in the spectrum reflect the resonant shaping of the vocal tract. The spectrum therefore makes frequency structure visible that is difficult to identify from the waveform alone.

![](assets/ae_waveform.png)

![](assets/ae_spectrum.png)

## 12. The spectrogram and formants

A **spectrogram** shows how the frequency content of a signal changes over time. Its axes and shading typically represent:

- horizontal axis: **time**;
- vertical axis: **frequency**, usually in hertz;
- darkness or colour: **signal strength**, often related to magnitude or power.

A spectrogram can therefore visualise **time, frequency, and amplitude/power** together. It is commonly calculated from a sequence of short-time Fourier transforms.

A **formant** is a resonance of the vocal tract that creates a broad region of increased spectral energy. In a spectrogram of a vowel, formants often appear as horizontal dark bands. They are not individual harmonics; rather, they are resonances that shape the amplitudes of the harmonics.

The first two formants are called **$F_1$** and **$F_2$**:

- $F_1$ is generally related to vowel height: more open vowels tend to have a higher $F_1$.
- $F_2$ is generally related to vowel frontness: front vowels tend to have a higher $F_2$ than back vowels.

In the figure, $F_1$ is relatively low for [ih] (about $470$ Hz in this example) and higher for [ae] and [uh]. $F_2$ is highest for [ih], intermediate for [ae], and lowest for [uh]. These values are approximate and depend on the speaker and context.

![](assets/spectrogram.png)

## 13. Sampling rate and digital speech

The sample rate determines how many waveform samples are recorded per second and therefore the highest frequency that can be represented without aliasing. A higher sample rate can preserve a wider frequency range, but **it does not automatically produce higher ASR accuracy**.

An ASR system's training and test audio should use compatible sampling rates and preprocessing. If the rates differ, the audio should normally be resampled appropriately; simply treating samples from different rates as if they had the same rate changes the represented timing and frequency content.

We denote the digital sample at time index $n$ by

$$
x[n].
$$

## 14. Windowing and framing

Speech is **non-stationary**: its statistical and acoustic properties change over time. However, within a short interval—often around $20$–$30$ ms—the signal can be treated approximately as **stationary**. Short-time analysis uses these intervals to estimate how the spectrum changes through speech.

A short segment of the signal is called a **frame**. Suppose the frame has length $L$ samples and successive frames are separated by a **hop size** $H$ samples. The frame starting at position $mH$ is

$$
x_m[n]=x[mH+n]w[n],
\qquad 0\le n\le L-1,
$$

where $w[n]$ is a **window function**.

The main framing parameters are:

- **Frame size** or **window size**: the frame's duration or number of samples.
- **Frame stride**, **hop size**, or **shift**: the distance between the starts of successive frames.
- **Window shape**: the weighting applied within each frame.

For a signal of $N$ samples, the number of complete frames without padding is

$$
1+\left\lfloor\frac{N-L}{H}\right\rfloor,
$$

provided $N\ge L$.

A **rectangular window** retains every sample in the frame equally:

$$
w_{\text{rect}}[n]
=
\begin{cases}
1, & 0\le n\le L-1,\\
0, & \text{otherwise}.
\end{cases}
$$

A common symmetric **Hamming window** is

$$
w_{\text{Hamming}}[n]
=
\begin{cases}
0.54-0.46\cos\left(\dfrac{2\pi n}{L-1}\right),
& 0\le n\le L-1,\\
0, & \text{otherwise}.
\end{cases}
$$

Some software uses a periodic form with $L$ rather than $L-1$ in the denominator.

The rectangular window cuts a frame off abruptly. This can introduce strong boundary effects in Fourier analysis. The Hamming window tapers the signal toward smaller values near the edges, reducing these effects. A Hamming window does not reach exactly zero at its endpoints; a **Hann window** does:

$$
w_{\text{Hann}}[n]
=
\begin{cases}
0.5-0.5\cos\left(\dfrac{2\pi n}{L-1}\right),
& 0\le n\le L-1,\\
0, & \text{otherwise}.
\end{cases}
$$

![](assets/window.png)

![](assets/dft_hann.png)

*The second figure illustrates the effect of applying a tapered window before calculating the DFT.*

## 15. Fourier transform, convolution, and their relationship to windowing

### a. Why use the Fourier transform?

The waveform shows how signal amplitude changes over time. The **Fourier transform** gives another view: how much of each frequency is present. This is useful in speech because harmonic spacing, spectral peaks, and formant structure are more readily examined in the frequency domain.

The Fourier transform represents a signal as a combination of sinusoidal components. For sampled data, the **discrete Fourier transform (DFT)** of $N$ samples is

$$
X[k]
=
\sum_{n=0}^{N-1}
x[n]e^{-j2\pi kn/N},
\qquad 0\le k\le N-1.
$$

The inverse DFT is

$$
x[n]
=
\frac{1}{N}
\sum_{k=0}^{N-1}
X[k]e^{j2\pi kn/N}.
$$

Using Euler's formula, each complex exponential in the DFT corresponds to a combination of sine and cosine waves. The DFT measures how strongly each such frequency component is present in the sampled signal.

### b. Convolution

The **discrete convolution** of two sequences $x[n]$ and $w[n]$ is

$$
(x*w)[n]
=
\sum_{m=-\infty}^{\infty}x[m]w[n-m].
$$

One way to calculate convolution is to **flip** one sequence, **slide** it across the other, multiply overlapping values, and sum the products at each position. Convolution describes how a signal is transformed by a linear filter.

For finite sequences, the DFT naturally describes **circular convolution**. For sequences of length $N$, define

$$
(x\circledast_N w)[n]
=
\sum_{m=0}^{N-1}
x[m]w[(n-m)\bmod N].
$$

### c. The convolution theorem

With the DFT convention above, the convolution theorem has two forms:

$$
\operatorname{DFT}\{x\circledast_N w\}[k]
=
X[k]W[k].
$$

Thus, **convolution in time corresponds to multiplication in frequency**.

For pointwise multiplication in time,

$$
\operatorname{DFT}\{x[n]w[n]\}[k]
=
\frac{1}{N}
\sum_{\ell=0}^{N-1}
X[\ell]W[(k-\ell)\bmod N].
$$

Thus, **multiplication in time corresponds to convolution in frequency**. The sum on the right is a circular convolution over frequency bins.

For linear convolution, the sequences can be zero-padded to a sufficiently large DFT length—at least the length of the linear convolution—so that circular wrap-around does not affect the result.

### d. Why convolution in time becomes multiplication in frequency

Let

$$
y[n]=(x\circledast_N w)[n]
=
\sum_{m=0}^{N-1}x[m]w[(n-m)\bmod N].
$$

Take the DFT of $y[n]$:

$$
Y[k]
=
\sum_{n=0}^{N-1}
\left(
\sum_{m=0}^{N-1}x[m]w[(n-m)\bmod N]
\right)
e^{-j2\pi kn/N}.
$$

Swap the order of summation and set $r=(n-m)\bmod N$, so that $n=r+m$ modulo $N$:

$$
Y[k]
=
\sum_{m=0}^{N-1}x[m]
\sum_{r=0}^{N-1}w[r]e^{-j2\pi k(r+m)/N}.
$$

The exponential separates into two factors:

$$
e^{-j2\pi k(r+m)/N}
=
e^{-j2\pi kr/N}e^{-j2\pi km/N}.
$$

Therefore,

$$
\begin{aligned}
Y[k]
&=
\left(
\sum_{m=0}^{N-1}x[m]e^{-j2\pi km/N}
\right)
\left(
\sum_{r=0}^{N-1}w[r]e^{-j2\pi kr/N}
\right)\\
&=X[k]W[k].
\end{aligned}
$$

**Intuition:** convolution combines shifted copies of a signal. In the frequency domain, the effect of a linear filter is simpler to describe: each frequency component is multiplied by the filter's gain at that frequency.

### e. Why multiplication in time becomes convolution in frequency

Let

$$
y[n]=x[n]w[n].
$$

Its DFT is

$$
Y[k]
=
\sum_{n=0}^{N-1}x[n]w[n]e^{-j2\pi kn/N}.
$$

Use the inverse DFT to express $w[n]$:

$$
w[n]
=
\frac{1}{N}
\sum_{\ell=0}^{N-1}
W[\ell]e^{j2\pi \ell n/N}.
$$

Substituting this into $Y[k]$ gives

$$
\begin{aligned}
Y[k]
&=
\frac{1}{N}
\sum_{n=0}^{N-1}
x[n]
\left(
\sum_{\ell=0}^{N-1}
W[\ell]e^{j2\pi\ell n/N}
\right)
e^{-j2\pi kn/N}\\
&=
\frac{1}{N}
\sum_{\ell=0}^{N-1}
W[\ell]
\sum_{n=0}^{N-1}
x[n]e^{-j2\pi(k-\ell)n/N}.
\end{aligned}
$$

The inner sum is $X[(k-\ell)\bmod N]$. Therefore,

$$
Y[k]
=
\frac{1}{N}
\sum_{\ell=0}^{N-1}
X[(k-\ell)\bmod N]W[\ell].
$$

This is a circular convolution of the two spectra, scaled by $1/N$.

**Intuition:** windowing multiplies the waveform sample by sample in time. In the frequency domain, that multiplication spreads or **smears** spectral energy according to the spectrum of the window. This is why the window shape affects the spectrum we measure.

### f. Windowing and spectral leakage

Windowing a frame is pointwise multiplication:

$$
y[n]=x[n]w[n].
$$

By the convolution theorem, the spectrum of the windowed frame is

$$
Y[k]
=
\frac{1}{N}
\sum_{\ell=0}^{N-1}
X[(k-\ell)\bmod N]W[\ell].
$$

A frequency component in the original signal is therefore spread according to the window's frequency response. This spreading is related to **spectral leakage**: energy from a frequency component appears in nearby frequency bins rather than only at a single bin.

- A **rectangular window** has a narrow main lobe but relatively large side lobes, so energy can leak substantially into more distant bins.
- A **Hamming or Hann window** reduces side-lobe levels, usually at the cost of a wider main lobe. This reduces leakage but can make nearby frequencies harder to distinguish.

In short:

$$
\text{multiplication by a window in time}
\quad\Longleftrightarrow\quad
\text{convolution with the window spectrum in frequency}.
$$

## 16. MFCCs: Mel-frequency cepstral coefficients

**Mel-frequency cepstral coefficients (MFCCs)** are a widely used representation of short-time speech spectra. They are designed to represent the broad spectral shape in a compact form.

### Source, filter, and the cepstrum

A simplified source–filter model represents speech as a glottal source passed through the vocal-tract filter. In the time domain, this can be written as

$$
x[n]=g[n]*h[n],
$$

where $g[n]$ is the source and $h[n]$ is the vocal-tract response. In the frequency domain,

$$
X(f)=G(f)H(f).
$$

Taking the log magnitude turns this product into a sum:

$$
\ln|X(f)|
=
\ln|G(f)|+\ln|H(f)|.
$$

The source contributes harmonic structure related to $F_0$; the vocal tract contributes a smoother spectral envelope with resonances, or formants. This difference in spectral shape makes it possible to separate aspects of the source and filter approximately.

The **real cepstrum** is the inverse Fourier transform of the log magnitude spectrum. In discrete form, it can be written as

$$
c[q]
=
\operatorname{IDFT}\{\ln|X[k]|\}.
$$

The informal description "spectrum of the log spectrum" is useful, although more precisely the real cepstrum is the **inverse Fourier transform** of the log magnitude spectrum. 

#### Side-by-side comparison

**Ordinary IDFT** (reconstruct a waveform from its spectrum):

$$
x[n] = \sum_{k=0}^{N-1} X[k]\, e^{j2\pi kn/N}, \qquad n = 0,1,\ldots,N-1
$$

**Cepstrum** (IDFT of the log magnitude spectrum):

$$
c[q] = \sum_{k=0}^{N-1} \ln|X[k]|\, e^{j2\pi kq/N}, \qquad q = 0,1,\ldots,N-1
$$

The only difference is what you feed into the sum:
- Ordinary IDFT: the spectrum $X[k]$ → output $x[n]$ = **time samples**
- Cepstrum: the log spectrum $\ln|X[k]|$ → output $c[q]$ = **quefrency samples**

The formula is *the same*. The index structure is *the same*. So $q$ has exactly the same algebraic status as $n$: it's a discrete index counting output points.

![](assets/cepstrum.png)

### Understanding the log spectrum as a "pseudo-signal"

In Figure 15.30, panel (a) shows a magnitude spectrum. Panel (b) shows its log magnitude spectrum. If we temporarily ignore the axis labels and treat frequency as though it were time, the log spectrum looks like a signal with two kinds of variation:

- **Fast, repeated ripples** correspond to the regularly spaced harmonics. Their spacing in frequency is approximately $F_0$.
- **Slow, broad changes** correspond to the spectral envelope, including the broad formant structure.

The inverse Fourier transform of this log spectrum produces the cepstrum, shown in panel (c). Its horizontal axis is called **quefrency**. In the discrete case it is shown in samples; it can also be expressed in seconds.

The harmonic pattern creates a cepstral peak at the period corresponding to its frequency spacing:

$$
\tau_0=\frac{1}{F_0}.
$$

If the peak is at sample index $q_0$ and the sample rate is $f_s$, then

$$
\tau_0=\frac{q_0}{f_s},
\qquad
F_0\approx\frac{f_s}{q_0}.
$$

(The left formula is the definition of $\tau_0$, and the right one is our intended answer )
Thus, a cepstral peak at, for example, $120$ samples cannot be converted to $F_0$ without knowing the sample rate. Lower quefrencies tend to represent smooth spectral-envelope information; higher quefrencies can capture the periodic harmonic structure associated with pitch.

The cepstrum is a useful way to analyse source and filter structure, but it is **not a perfect separation**. The two components can overlap, and real speech includes noise and changes over time. Also, pitch can be linguistically important—for example, in tonal languages or intonation—so it should not always be discarded.

### The MFCC pipeline

MFCC extraction applies a mel filterbank and a discrete cosine transform (DCT) to each short-time frame. A typical pipeline is:

1. **Pre-emphasis** (optional): boost higher frequencies slightly.
2. **Framing**: divide the signal into short, often overlapping frames.
3. **Windowing**: apply a Hamming or Hann window.
4. **DFT/FFT**: calculate the frame's frequency representation.
5. **Power spectrum**: calculate the energy at each frequency bin.
6. **Mel filterbank**: combine frequency-bin energies into mel-spaced bands.
7. **Logarithm**: take the log of each filterbank energy.
8. **DCT**: transform the log mel energies into cepstral coefficients.
9. **Coefficient selection**: retain a chosen number of low-order coefficients.

For $M$ mel-filterbank log energies $L_m$, a common DCT-II form is

$$
c_r
=
\alpha_r
\sum_{m=0}^{M-1}
L_m
\cos\left[
\frac{\pi r}{M}
\left(m+\frac{1}{2}\right)
\right],
$$

where $r$ is the coefficient index and $\alpha_r$ is a normalisation factor.

The DCT compacts broad spectral-shape information into the lower-order coefficients. MFCCs are **related to**, but not identical to, the full real cepstrum: they use mel-filterbank energies and a DCT rather than applying an inverse Fourier transform to the full log magnitude spectrum. The coefficient index is not a frequency in hertz, and in standard MFCCs it is not directly a quefrency in seconds.

Many systems retain around $12$ or $13$ coefficients, sometimes treating the zeroth coefficient separately as an energy measure. The precise choices vary by system.

## 17. DTW: Dynamic Time Warping

**Dynamic Time Warping (DTW)** compares two sequences that may have different lengths or speaking rates. For example, the same word may be spoken quickly in one recording and slowly in another. DTW finds a low-cost alignment by allowing parts of one sequence to correspond to repeated frames in the other.

Let the two sequences be

$$
A=(a_1,a_2,\ldots,a_M),
\qquad
B=(b_1,b_2,\ldots,b_N).
$$

Each element may be a scalar or a feature vector, such as a frame of MFCCs. Let $d(i,j)$ be the **local distance** between $a_i$ and $b_j$. For feature vectors, this might be Euclidean distance.

Define $D(i,j)$ as the minimum cumulative cost of aligning the first $i$ elements of $A$ with the first $j$ elements of $B$. The recurrence is

$$
D(i,j)
=
d(i,j)+
\min
\begin{cases}
D(i-1,j),\\
D(i,j-1),\\
D(i-1,j-1).
\end{cases}
$$

The three choices correspond to a vertical, horizontal, or diagonal step in the cost matrix. The usual initialisation is

$$
D(0,0)=0,
\qquad
D(i,0)=\infty\ \text{for }i>0,
\qquad
D(0,j)=\infty\ \text{for }j>0.
$$

The **optimal warping path** is traced back from $D(M,N)$ to $D(1,1)$. It must move forward through both sequences and cannot move backwards. The final cumulative cost $D(M,N)$ is the DTW cost; it is sometimes normalised by the path length when comparing sequences.

### Worked example

For simplicity, use scalar sequences

$$
A=[1,2,3],
\qquad
B=[1,1,2,3],
$$

with local distance

$$
d(i,j)=|a_i-b_j|.
$$

The local distance matrix is

| $d(i,j)$ | $b_1=1$ | $b_2=1$ | $b_3=2$ | $b_4=3$ |
|---|---:|---:|---:|---:|
| $a_1=1$ | 0 | 0 | 1 | 2 |
| $a_2=2$ | 1 | 1 | 0 | 1 |
| $a_3=3$ | 2 | 2 | 1 | 0 |

Applying the recurrence gives the cumulative-cost matrix:

| $D(i,j)$ | $b_1=1$ | $b_2=1$ | $b_3=2$ | $b_4=3$ |
|---|---:|---:|---:|---:|
| $a_1=1$ | **0** | **0** | 1 | 3 |
| $a_2=2$ | 1 | 1 | **0** | 1 |
| $a_3=3$ | 3 | 3 | 1 | **0** |

For example,

$$
D(2,3)
=
d(2,3)+\min\{D(1,3),D(2,2),D(1,2)\}
=
0+\min\{1,1,0\}
=
0.
$$

The optimal path is

$$
(1,1)\rightarrow(1,2)\rightarrow(2,3)\rightarrow(3,4).
$$

This path aligns the first element of $A$ with both of the repeated first elements of $B$, then aligns the remaining elements in order. The total cost is

$$
D(3,4)=0.
$$

The path's moves mean:

| Move | Interpretation |
|---|---|
| Diagonal | Advance in both sequences; match the two current frames. |
| Horizontal | Advance in one sequence while keeping the other at its current element. |
| Vertical | Advance in the other sequence while keeping the first at its current element. |

In speech, horizontal or vertical steps allow one frame to align with multiple frames in the other recording. This lets DTW accommodate **different speaking rates**. In practice, path constraints may be added to prevent excessively distorted alignments.

---

# Checklist: Important Concepts and Self-Test Questions

Expectations:
1. From the bottom of the heart, can student understand why speech signal is represented by sin/cos functions and eventually FT. 
2. Can extract important information (F0,F1, resonant, etc) from (read) waveform, spectrum, spectrogram, and cepstrum. And transfrom between tgem flexibly and fluently.

## 1. Frequency, samples, frames, and Nyquist frequency

- [ ] Given a period $T$, calculate frequency using $f=1/T$, and vice versa.
- [ ] Given a duration $D$ and sample rate $f_s$, estimate the number of samples using $N\approx Df_s$.
- [ ] Given $f_s$, calculate the Nyquist frequency $f_{\text{Nyquist}}=f_s/2$, and explain aliasing.
- [ ] Convert a frame duration in milliseconds into a number of samples using the sample rate.
- [ ] Calculate the number of frames from a signal length, frame length, and hop size.

## 2. Window differences

- [ ] Write the formulas for rectangular, Hamming, and Hann windows.
- [ ] Explain how abrupt frame boundaries can cause **spectral leakage**.
- [ ] Explain the trade-off between a window's main-lobe width and side-lobe level.
- [ ] State the windowing equation $y[n]=x[n]w[n]$.

## 3. Convolution

- [ ] Define discrete convolution:

  $$
  (x*w)[n]=\sum_m x[m]w[n-m].
  $$

- [ ] Calculate a small convolution by hand using the flip–slide–multiply–sum method.
- [ ] State both forms of the convolution theorem:
  - convolution in time corresponds to multiplication in frequency;
  - multiplication in time corresponds to convolution in frequency.
- [ ] Explain why windowing the signal changes its measured spectrum.

## 4. DTW

- [ ] Explain why DTW is useful for comparing sequences with different durations or speaking rates.
- [ ] Calculate a small DTW cumulative-cost matrix using

  $$
  D(i,j)
  =
  d(i,j)+
  \min\{D(i-1,j),D(i,j-1),D(i-1,j-1)\}.
  $$

- [ ] Trace the optimal warping path and explain diagonal, horizontal, and vertical steps.

## 5. Waveform, spectrum, spectrogram, and cepstrum

- [ ] **Waveform:** amplitude or pressure versus time.
- [ ] **Spectrum:** frequency components and their magnitudes or powers for a short signal segment.
- [ ] **Spectrogram:** frequency content over time, with signal strength shown by darkness or colour.
- [ ] **Cepstrum:** inverse Fourier transform of the log magnitude spectrum; its horizontal axis is quefrency.
- [ ] Explain how harmonic spacing relates to $F_0$, how formants shape the spectral envelope, and how the cepstrum can help distinguish these patterns.
- [ ] Describe the MFCC pipeline: framing and windowing, spectrum, mel filterbank energies, logarithm, DCT, and coefficient selection.

---

# References

1. Daniel Jurafsky and James H. Martin. 2026. *Speech and Language Processing: An Introduction to Natural Language Processing, Computational Linguistics, and Speech Recognition with Language Models*, 3rd edition. Online manuscript released August 19, 2026. <https://web.stanford.edu/~jurafsky/slp3>.

2. Teaching materials by Satoshi Nakamura for CSC3160: *Fundamentals of Speech and Language Processing*, Autumn 2026. Related images are included with the course materials; two images were omitted because of upload limits, but their absence does not affect the explanations in these notes.
---

> Note: The .md file is uploaded for your conveience. Please don't distribute them online or to students not enrolled in our course.

Prepared by Wenjie Feng (122090112@link.cuhk.edu.cn)
Edited at 2026.9.24