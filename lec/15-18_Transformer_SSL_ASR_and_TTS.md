# Lec 15–18: Transformer, Self-Supervised Learning, ASR and TTS

## 0. Exam Facts

### 0.1 Transformer

- ==**Transformer**==: an encoder-decoder with **attention and no recurrence** (original: 6 blocks each).
  - encoder block: self-attention → FFN
  - decoder block: masked self-attention → cross-attention → FFN
  - after each of them: residual connection → layer normalization

    $$
    \text{LayerNorm}(x + \text{Sublayer}(x))
    $$

| RNN encoder-decoder | Transformer |
|---|---|
| **Bottleneck**: the whole source is compressed into **one fixed-size vector** → long sentences **lose information** | **cross-attention**: the decoder looks at **every source position at every step** |
| **Sequential**: $h_i$ needs $h_{i-1}$ → **no parallel** computation | **self-attention**: all positions **in parallel**, one matrix product |
| **Long-range dependencies**: information and gradients pass through every step in between → distant words are **hard to link** | **self-attention**: links any two positions **directly** |
| word order comes from the recurrence | **positional encoding** gives the word order |

- ==**Self-attention**==: queries, keys and values come from **one sequence** → each word looks at all words of its own sentence.

| | Role | Meaning |
|---|---|---|
| ==**Query**== $q_i = W^Q x_i$ | **"looking for"** | what information does word $i$ need? |
| ==**Key**== $k_j = W^K x_j$ | **"offering"** | what does word $j$ contain? |
| ==**Value**== $v_j = W^V x_j$ | **"actual value"** | the content that word $j$ delivers |

- $W^Q, W^K, W^V$ are learned, the same for all words.
- ==**Scaled dot-product attention**==, for each of the $n$ queries $q_i$:
  1. **Score**: dot product of the query with every key.
  2. **Scale**: divide by $\sqrt{d_k}$, $d_k$ = dimension of the queries and keys.
  3. **Softmax** over the $m$ keys → weights $\alpha_{ij}$, sum 1.
  4. **Weighted sum** of the values → one output $c_i$ per query.

     $$
     \alpha_{ij} = \frac{\exp\big(\frac{q_i^\top k_j}{\sqrt{d_k}}\big)}{\sum_{j'=1}^{m}\exp\big(\frac{q_i^\top k_{j'}}{\sqrt{d_k}}\big)} \qquad \underset{d_v}{c_i} = \sum_{j=1}^{m}\alpha_{ij}v_j
     $$

  - matrix form: row = query, column = key, softmax **per row**

    $$
    \underset{n \times d_v}{\text{Attention}(Q, K, V)} = \underset{n \times m}{\text{softmax}}\bigg(\frac{\underset{n \times d_k}{Q}\ \underset{d_k \times m}{K^\top}}{\sqrt{d_k}}\bigg)\underset{m \times d_v}{V}
    $$

- **CBOW vs self-attention**: both sum up the context, and neither sees the word order.
  - CBOW: **equal weights** for all context words
  - self-attention: **learned weights** that change with the query
- **Why divide by $\boldsymbol{\sqrt{d_k}}$**: to prevent the dot products from growing **too large** as $d_k$ grows, which would push the softmax into regions of **extremely small gradients**.
  - components with mean 0 and variance 1 → the dot product has **variance $\boldsymbol{d_k}$**
  - divided by $\sqrt{d_k}$ → variance 1 again
- ==**Multi-head attention**==: $H$ heads in parallel, each with its own $W^Q, W^K, W^V$.
  - one head = **one attention pattern**, several heads capture **different relations** in parallel (syntactic, positional, semantic)
  - the hidden dimension is **divided by the number of heads** (unless $d_k$ is given) → total cost similar to one full head

    $$
    d_k = d_v = \frac{d_\text{model}}{H} = \frac{512}{8} = 64
    $$

  - the outputs of the heads are **concatenated**, then multiplied by $W^O$

    $$
    \text{MultiHead}_i = W^O\big[c_i^{(1)}; \dots; c_i^{(H)}\big]
    $$

- ==**Feed-forward network**== (FFN): two linear layers with a ReLU between them, **the same weights for every position**.

  $$
  \text{FFN}(x) = \max(0,\ xW_1 + b_1)\,W_2 + b_2
  $$

  - why: attention only forms a **weighted average** (linear) → the FFN adds a **non-linear transformation**
  - its hidden layer is about $4\,d_\text{model}$ wide → it holds **most of the parameters**
- ==**Residual connection**==: adds the input of a layer to its output → direct path for the gradient → prevents **vanishing gradients**.
- ==**Layer normalization**==: standardizes the features of each position, then applies a learned **scale and shift**.

| | Query from | Keys and values from | Looks at |
|---|---|---|---|
| **Self-attention** (encoder) | source | source | all source words |
| ==**Masked self-attention**== (decoder) | target | target | the target words **so far** |
| ==**Cross-attention**== (encoder-decoder attention) | **decoder** | **encoder output** | all source words |

- Number of outputs = number of **queries**.
- ==**Causal mask**==: adds $-\infty$ to the scores of all later words ($j > i$) before the softmax → weight 0.
  - why: training gives the decoder the **whole correct sentence** → without the mask it would see the word it must predict
- ==**Positional encoding**== (PE): a vector for each position, **added to the word embedding**.
  
  - why: attention alone **cannot see the word order** (==**permutation equivariant**==: shuffled input → the same outputs, shuffled)
  
    $$
    \begin{gathered}
    \text{PE}(\text{pos}, 2r) = \sin\Big(\frac{\text{pos}}{10000^{2r/d_\text{model}}}\Big)\\
    \text{PE}(\text{pos}, 2r+1) = \cos\Big(\frac{\text{pos}}{10000^{2r/d_\text{model}}}\Big)
    \end{gathered}
    $$
  
  - $\text{PE}(0) = (0, 1, 0, 1, \dots, 0, 1)$, all values in $[-1, 1]$
  - $\text{PE}(\text{pos} + k)$ is a **linear function** of $\text{PE}(\text{pos})$ → relative positions are easy to learn
  - learned position embeddings are an equivalent alternative

### 0.2 Self-Supervised Learning

- ==**Self-supervised learning**== (SSL): learns **without correct labels**, the targets come from the input itself.
  1. ==**Pretext task**==: pretrain on a large unlabeled dataset.
  2. **Fine-tune** on a downstream task with a small labeled dataset.

| Text model | Pretext task |
|---|---|
| ==**Word2vec**== | represents a word as a continuous vector in a **lower dimension** from its **context words**<br>==**CBOW**==: averaged context → center word (equal weights, no order)<br>==**Skip-gram**==: center word → **each** context word<br>scores $\underset{\lvert V \rvert \times d_\text{emb}}{U^\top} h$, one per vocabulary word → softmax |
| ==**GPT**== | predicts the **next** token from the previous tokens |
| **BERT** | predicts **masked** tokens from both sides, **encoder only** |

- ==**Distributional hypothesis**==: words in **similar contexts** have **similar meanings**.
- ==**Embedding vectors**== of word2vec initialize the **first layer** of a downstream model, most useful with **little labeled data**.
- Predicting the next word is a **good pretext task**: it needs **long-term dependency**, **semantics** and **syntax**.
- Speech is harder than text:
  1. it is continuous, with **no fixed vocabulary**
  2. it has **no boundaries** between words
  3. it also carries speaker, accent and emotion

| Speech model | ==**wav2vec 2.0**== | ==**HuBERT**== | ==**Audio-MAE**== |
|---|---|---|---|
| **Masks** | latent frames (CNN output) | latent frames (CNN output) | spectrogram patches |
| **Predicts** | the **code** of the masked frame | the **cluster ID** of the masked frame | the **original values** of the masked patch |
| **Target from** | a codebook learned **with the model** | **offline k-means**, first on MFCCs, later on HuBERT features, fixed in each round | the spectrogram itself |
| **Loss** | **contrastive** | **cross-entropy** | **mean squared error** |

- wav2vec 2.0 **and** HuBERT mask the input features and predict **their code instead of the features**.
- The first wav2vec predicts **future** latent frames themselves (**no code**), wav2vec 2.0 the code of **masked** ones.
- ==**Contrastive loss**==: find the true code $\text{quant}_t$ among $K + 1$ codes, $K$ of them wrong (distractors), by cosine similarity.
  $$
  J_t = -\ln\frac{\exp\big(\frac{\cos(c_t,\,\text{quant}_t)}{\kappa}\big)}{\sum_{\tilde q\,\in\,\text{true + $K$ wrong}}\exp\big(\frac{\cos(c_t,\,\tilde q)}{\kappa}\big)}
  $$
  
  - $c_t$: Transformer output at the **masked** frame
  - $\text{quant}_t$: learned code of the same frame, **unmasked**
  - $\kappa$: temperature
- ➕ of pretraining: ASR needs **much less labeled speech** (1 h of labels beat the earlier best with 100 h).
- Audio-MAE: the encoder sees **only the visible patches** → the decoder adds **mask tokens** → predicts the original values.
  - the loss uses only the **masked** patches
- ==**Undercomplete autoencoder**==: input → **smaller bottleneck** (compressed representation) → **reconstructed input**.
- ==**Layer-wise analysis**== compares each layer with a reference (==**CCA**== similarity):
  
  - ==**CCA-intra**==: compares the **layers of one model**
  - ==**CCA-inter**==: compares the **pretrained and the ASR fine-tuned** model
  - **lower** layers are closest to the **spectrum**, **middle** layers to **words**
  - **phones**: HuBERT keeps them in the last layers, wav2vec 2.0 loses them (like an **autoencoder**, back to the input)
  - its last layers are also **less stable**
    → **re-initialize** them before fine-tuning → lower WER

### 0.3 Speech Recognition

- ==**ASR**==: waveform → features $x$ → the **decoder** searches for the word sequence $y$ with the highest **posterior probability**.

  $$
  \hat y = \arg\max_y P(y \mid x) = \arg\max_y \underbrace{P(x \mid y)}_{\text{acoustic model}}\;\underbrace{P(y)}_{\text{language model}}
  $$

| Statistical ASR | Job | Training |
|---|---|---|
| ==**Acoustic model**== | probabilistic templates of **phonemes** (HMM with GMM) | EM (forward-backward) |
| ==**Pronunciation model**== (lexicon) | **word → phonemes** | written by linguists, expensive |
| **Language model** | probability of **sentences** | N-gram counts and smoothing |

| Variation of the same word | Cause | Modeled by |
|---|---|---|
| ==**Spectral variation**== | different **vocal-tract shapes** | the **GMM** of each state |
| ==**Temporal variation**== | different phoneme **durations** | the **self-loops** |

- The HMM models both variations, for **one speaker** and between **different speakers and speaking styles**.
- ==**HMM**== (hidden Markov model): **three states per phoneme**, left to right, each state emits feature vectors.
  - the states are **hidden**, only the features are observed → a better acoustic model than the plain Markov model
  - **self-loop**: a state lasts for **several frames**
  - probability of a state path **with** its observations:

    $$
    P(x, s) = P(s_1)\,P(x_1 \mid s_1)\prod_{t=2}^{T}P(s_t \mid s_{t-1})\,P(x_t \mid s_t)
    $$

  - probability of the next state:

    $$
    P(s_{t+1} = j) = \sum_{i}P(s_t = i)\,P(s_{t+1} = j \mid s_t = i)
    $$

  - **transition matrix** $A$: row = current state $i$, column = next state $j$, each row sums to 1
    - the sum above for every $j$ at once: the state probabilities as a row vector, times $A$

    $$
    A_{ij} = P(s_{t+1} = j \mid s_t = i) \qquad \underset{\text{row vector}}{P(s_{t+1})} = \underset{\text{row vector}}{P(s_t)}\,A
    $$

  - ==**GMM**== (Gaussian mixture model): a weighted sum of Gaussians, fits any distribution with enough components

    $$
    P(x_t \mid s_t = j) = \sum_{k}\lambda_k\,\text{N}(x_t;\ \mu_k, \Sigma_k) \qquad \sum_{k}\lambda_k = 1
    $$

  - $P(x)$: the **sum** over all state paths
  - ==**Viterbi**== decoding (dynamic programming): the **best** state path, keeps only the best path into each state (max instead of sum)
  - **beam search** also drops weak paths
- ==**WER**== (word error rate): align with the fewest edits, then count.

  $$
  \text{WER} = \frac{S + D + I}{N} \times 100\%
  $$

  - $S$: substituted, $D$: deleted, $I$: inserted words, $N$: words in the **reference**
  - many insertions → WER can exceed $100\%$

| Deep learning ASR | Replaces | Output |
|---|---|---|
| ==**Hybrid**== DNN-HMM | **only the acoustic model** (GMM) | HMM state (senone) of each frame, needs **GMM-aligned labels**<br>$P(x \mid s) \propto \frac{P(s \mid x)}{P(s)}$ |
| ==**End-to-end**== | **the whole system** by one network | characters or subwords |

| End-to-end | CTC | Attention encoder-decoder (LAS) | RNN-T |
|---|---|---|---|
| **Output** | a character or blank **at every frame** | one token per **decoder step** | a token or blank, from encoder + prediction network |
| **Previous labels used** | ❌ | ✅ | ✅ |
| **Streaming** | possible | ❌ needs the **whole input** | ✅ made for it |

- ==**CTC**==: $P(y \mid x)$ is the **sum over all frame paths** that give $y$ → **no frame-level labels** needed.
  
  1. Each frame outputs a character or a ==**blank**== "−" (no character).
  2. ==**Collapse**==: **merge** repeated characters, **then remove** blanks.
     $$
     P(y \mid x) = \sum_{a:\ \text{collapse}(a) = y}\ \prod_{t=1}^{T}p_t(a_t) \qquad J_\text{CTC} = -\ln P(y \mid x)
     $$

  - two equal neighbors (the OO of BOOK) **need a blank** between them
  - $T$ frames, $L$ labels: the extra frames are blanks or repeated labels, $U$ = number of equal neighbor pairs like OO

    $$
    \#\text{paths} = \binom{T + L - U}{2L} \qquad \text{abc on 4 frames: } \binom{7}{6} = 7
    $$

  - greedy decoding: the best symbol of each frame, then collapse → may miss the best transcript
- ==**CTC forward algorithm**==: $P(y \mid x)$ without listing the paths.
  1. Put blanks around all labels: $y' = (-, y_1, -, y_2, \dots, y_L, -)$, $2L + 1$ states.
  2. Frame 1: only the first two states.

     $$
     \rho_1(1) = p_1(-) \qquad \rho_1(2) = p_1(y_1) \qquad \text{others } 0
     $$

  3. Next frame: add what **stays** in $s$, comes from $s - 1$, and **skips** from $s - 2$, then multiply by the symbol's probability.

     $$
     \rho_t(s) = p_t(y'_s)\big[\rho_{t-1}(s) + \rho_{t-1}(s-1) + \rho_{t-1}(s-2)\big]
     $$

     - the skip counts only if $y'_s$ is a label and differs from $y'_{s-2}$
  4. Result: the last two states of the last frame (the end blank is optional).

     $$
     P(y \mid x) = \rho_T(2L) + \rho_T(2L + 1)
     $$

- ==**RNN-T**==: audio encoder + ==**prediction network**== (past labels) → ==**joint network**== → softmax.
  - streaming: the encoder must not wait for **future frames**
- ==**Whisper**==: log-mel spectrogram → **Transformer encoder-decoder**, a task token chooses **transcribe or translate**.
- ==**ASR challenges**==: noise, accents, overlapping speech, low-resource languages, code-switching, rare words.
  - learned ==**subword**== units (BPE) **compose unseen words**

### 0.4 Speech Synthesis

- Text $w$ → linguistic features $l$ → acoustic features $o$ (spectrogram) → waveform $x$:

  $$
  P(x \mid w) = \sum_{l}\int P(x \mid o)\,P(o \mid l)\,P(l \mid w)\,do
  $$

| TTS module | Input → output | Statistical TTS | Neural TTS |
|---|---|---|---|
| ==**Front end**== (text analysis) | text → **linguistic** features | tokenizer, POS tagger, text normalization ("20th" → "twentieth")<br>==**phonetic analysis**==: letter-to-sound (words → phonemes)<br>==**prosodic analysis**==: stress, phrase breaks, intonation | character or phoneme encoder |
| ==**Acoustic model**== | linguistic → **acoustic** features (spectrogram) | **HMM** | Tacotron 2, FastSpeech 2 |
| ==**Waveform generation**== (vocoder) | acoustic features → **waveform** | source-filter vocoder | **WaveNet**, MelGAN |

| Level | Variables | Why at this level |
|---|---|---|
| ==**High**== | language, dialect, **pronunciation** | **linguistic**: decided from the **text** by text analysis, **far** from the waveform |
| **Middle** | prosody, speaking style, emotion, emphasis | decided by the acoustic model |
| ==**Low**== | **fundamental frequency**, volume, voice characteristics | **acoustic**: a value for each frame, the **direct input of the vocoder** |

- **Why a separate vocoder**:
  1. The acoustic model predicts **frame-level** features, but a waveform has **many samples per frame**.
  2. The features contain **no phase** and no fine detail → a vocoder trained on waveforms **adds** them → natural speech.
  3. Two **simpler** tasks, trained separately, and one vocoder serves several acoustic models.
- **Difficulties in building the acoustic model**:
  1. **Letter-to-sound**: the spelling **does not give the pronunciation**, it depends on the word and its context → a wrong phoneme gives a wrong spectrogram.
  2. **Spectrogram**: a few phonemes become **many frames**, and their **durations are unknown**.
  3. One text has **many correct spectrograms** (timing, pitch, style).
- ==**Unit selection**==: joins **recorded** speech units with the lowest target cost (fits the text) + concatenation cost (smooth join).
- ==**HMM synthesis**==: the acoustic model is an **HMM**.
  - **training**: text → labels, waveform → spectrum and excitation
  - **synthesis**: text → labels → context-dependent HMMs → state durations → spectrum and excitation → vocoder
  - spectrum and excitation ($\log F_0$, voicing), each with its **first and second differences** → **smooth** trajectories

| | HMM synthesis | DNN synthesis |
|---|---|---|
| **Training data** | small database | large database |
| **Structure** | explicit | flat |
| **Troubleshooting** | easy | hard |
| **Parallel computation** | ❌ | ✅ |

- ==**WaveNet**==: a **vocoder**, predicts each waveform sample from **all previous samples**, like a language model.

  $$
  P(x \mid o) = \prod_{n=0}^{N-1}P(x[n] \mid x[0], \dots, x[n-1],\ o)
  $$

  - ==**receptive field**==: the **past samples** one prediction can use
  - **dilated causal convolutions**, two-tap (2 inputs each), dilations 1, 2, 4, 8:
  $$
    \text{receptive field} = 1 + \text{sum of the dilations} = 1 + 1 + 2 + 4 + 8 = 16
  $$
  
- ➖ slow synthesis, **one sample at a time** (training: all samples in parallel)

| | ==**Tacotron 2**== | ==**FastSpeech 2**== |
|---|---|---|
| **Network** | RNN encoder-decoder with attention | Transformer |
| **Text → frames** | **location-sensitive attention** at each decoder step, uses its past weights<br>attention plot: a **flat** stretch = **several frames for one character** | predicted phoneme **durations** |
| **Mel frames** | one by one, from the previous frame | all **in parallel** |
| **Length** | a stop prediction | the sum of the durations |
| **Steps** | 1. encode the characters (convolution, BiLSTM)<br>2. attend to the relevant text<br>3. predict the next mel frame<br>4. a post-net refines the mel<br>5. a vocoder converts mel to waveform | 1. predict phoneme durations<br>2. expand phonemes to frames<br>3. add position, pitch and energy → the copies of a phoneme become **different** frames<br>4. generate mel frames in parallel |

- ==**Length regulator**== (FastSpeech 2): repeats each phoneme's vector for its number of frames.

| Generation | How |
|---|---|
| **Autoregressive** | predicts the **next** frame (or sample) **from the last** and appends it |
| ==**Diffusion**== | training **adds noise** to clean data, synthesis starts from noise and **denoises** all frames step by step, given the text |
| ==**Flow matching**== | moves noise to the **whole spectrogram** along a learned **velocity** |
| ==**GAN**== (MelGAN) | a **generator** upsamples the mel spectrogram to **all samples in parallel**, **discriminators** judge real or generated at **full and lower rates**, only in training |

- One diffusion training value, clean value $x_0$, noise $\epsilon$:

  $$
  x_k = a_k x_0 + b_k\epsilon = 0.8 \times 2 + 0.6 \times (-1) = 1.0
  $$

## 1. Transformer

### 1.1 Self-Attention

<img src="assets/lec15-rnn.png" alt="RNN: each state fed by the previous one" style="zoom:22%;" /> <img src="assets/lec15-self-attention-wiring.png" alt="Transformer: h11 computed from h00, h01, h02" style="zoom:22%;" />

The RNN passes information word by word (left). In the Transformer, "cat" is computed directly from "the", "cat" and "sat" (right).

> [!NOTE]
>
> **Q. Compute the self-attention output of "sentence" in "an example sentence", full attention.**
>
> - **$\boldsymbol{x_0}$ = an: $\boldsymbol{q_0 = [1\ 1\ 1]}$, $\boldsymbol{k_0 = [2\ 2\ 4]}$, $\boldsymbol{v_0 = [0\ 1\ 4]}$**
> - **$\boldsymbol{x_1}$ = example: $\boldsymbol{q_1 = [2\ 1\ 4]}$, $\boldsymbol{k_1 = [4\ 1\ 2]}$, $\boldsymbol{v_1 = [1\ 3\ 2]}$**
> - **$\boldsymbol{x_2}$ = sentence: $\boldsymbol{q_2 = [1\ 3\ 2]}$, $\boldsymbol{k_2 = [3\ 1\ 2]}$, $\boldsymbol{v_2 = [4\ 0\ 1]}$** *(slide example, lecture notes 15–18)*
>
> 1. **Score**: dot product of the query with every key, the keys as the columns of $K^\top$.
>
>    $$
>    q_2K^\top = \begin{bmatrix} 1 & 3 & 2 \end{bmatrix}\begin{bmatrix} 2 & 4 & 3\\ 2 & 1 & 1\\ 4 & 2 & 2 \end{bmatrix} = \begin{bmatrix} 16 & 11 & 10 \end{bmatrix}
>    $$
>
> 2. **Scale**: divide by $\sqrt{d_k} = \sqrt3$.
> 3. **Softmax** over the 3 keys → weights $\alpha_{2j}$, sum 1.
>
>    $$
>    \begin{aligned}
>    \alpha_{2j} &= \frac{\exp\big(\frac{q_2^\top k_j}{\sqrt{d_k}}\big)}{\sum_{j'=0}^{2}\exp\big(\frac{q_2^\top k_{j'}}{\sqrt{d_k}}\big)}\\[4pt]
>    \begin{bmatrix} \alpha_{20} & \alpha_{21} & \alpha_{22} \end{bmatrix} &= \frac{1}{e^{16/\sqrt3} + e^{11/\sqrt3} + e^{10/\sqrt3}}\begin{bmatrix} e^{16/\sqrt3} & e^{11/\sqrt3} & e^{10/\sqrt3} \end{bmatrix}\\[4pt]
>    &\approx \begin{bmatrix} 0.9199 & 0.0513 & 0.0288 \end{bmatrix}
>    \end{aligned}
>    $$
>
> 4. **Weighted sum** of the values, the values as the rows of $V$.
>
>    $$
>    \begin{aligned}
>    c_2 &= \sum_{j=0}^{2}\alpha_{2j}v_j = \begin{bmatrix} \alpha_{20} & \alpha_{21} & \alpha_{22} \end{bmatrix}V\\[4pt]
>    &= \begin{bmatrix} 0.9199 & 0.0513 & 0.0288 \end{bmatrix}\begin{bmatrix} 0 & 1 & 4\\ 1 & 3 & 2\\ 4 & 0 & 1 \end{bmatrix} \approx \begin{bmatrix} \boldsymbol{0.1665} & \boldsymbol{1.0738} & \boldsymbol{3.8110} \end{bmatrix}
>    \end{aligned}
>    $$
>
> - no scaling in the question → without $\sqrt3$: weights 0.991, 0.007, 0.002

### 1.2 Multi-Head Attention

<img src="assets/lec15-multi-head.png" alt="Multi-head: v00, v01, v02 reach h11 through several heads, one color each" style="zoom:30%;" />

One color = one head.

> [!NOTE]
>
> **Q. Q6: Transformer Attention Mechanism [18 marks]** *(2025 final, seminar 3)*
>
> **We consider a very small Transformer that processes only 2 input tokens. All vectors are 2-dimensional, so $\boldsymbol{d_\textbf{model} = d_k = d_v = 2}$. There are two attention heads.**
>
> **Given embeddings (already after positional encoding), Head 1 weights, Head 2 weights and the final output matrix (after concatenation of the two heads):**
>
> $$
> \begin{gathered}
> x_1 = \begin{bmatrix} 4\\ 0 \end{bmatrix} \qquad x_2 = \begin{bmatrix} 0\\ 3 \end{bmatrix}\\[6pt]
> W_1^Q = \begin{bmatrix} \sqrt2 & 0\\ 0 & \sqrt2 \end{bmatrix} \quad W_1^K = \begin{bmatrix} 0 & 1\\ 1 & 0 \end{bmatrix} \quad W_1^V = \begin{bmatrix} 1 & 2\\ 0 & 1 \end{bmatrix}\\[6pt]
> W_2^Q = \begin{bmatrix} \sqrt2 & -\sqrt2\\ 0 & \sqrt2 \end{bmatrix} \quad W_2^K = \begin{bmatrix} 2 & 0\\ 0 & 1 \end{bmatrix} \quad W_2^V = \begin{bmatrix} 0 & 1\\ 1 & 0 \end{bmatrix}\\[6pt]
> W^O = \begin{bmatrix} 1 & 0 & 1 & 0\\ 0 & 1 & 0 & 1 \end{bmatrix}
> \end{gathered}
> $$
>
> **(a) Single-Head Attention – Head 1 (7 marks) Follow the Figure above (detailed single-head attention calculation) and compute step by step:**
>
> The figure = Fig. 4 of the 2024 final: Linear ($W$): $x \to Wx$ on columns, Dot, Softmax per query.
>
> **(i) $\boldsymbol{q_1, q_2, k_1, k_2, v_1, v_2}$ for Head 1 (3 mark)**
>
> $$
> \begin{aligned}
> q_i &= W^Qx_i \qquad k_j = W^Kx_j \qquad v_j = W^Vx_j\\[6pt]
> \begin{bmatrix} q_1 & q_2 \end{bmatrix} &= W_1^Q\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} \sqrt2 & 0\\ 0 & \sqrt2 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 4\sqrt2 & 0\\ 0 & 3\sqrt2 \end{bmatrix}\\[6pt]
> \begin{bmatrix} k_1 & k_2 \end{bmatrix} &= W_1^K\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} 0 & 1\\ 1 & 0 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 0 & 3\\ 4 & 0 \end{bmatrix}\\[6pt]
> \begin{bmatrix} v_1 & v_2 \end{bmatrix} &= W_1^V\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} 1 & 2\\ 0 & 1 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 4 & 6\\ 0 & 3 \end{bmatrix}
> \end{aligned}
> $$
>
> Column $i$ of each result = the vector of token $i$.
>
> **(ii) The $\boldsymbol{2 \times 2}$ score matrix (before scaling): $\boldsymbol{q_i \cdot k_j}$ for $\boldsymbol{i, j \in \{1, 2\}}$ (1 mark)**
>
> **1. Score**: row = query, column = key.
>
> $$
> QK^\top = \begin{bmatrix} q_1 & q_2 \end{bmatrix}^\top\begin{bmatrix} k_1 & k_2 \end{bmatrix} = \begin{bmatrix} 4\sqrt2 & 0\\ 0 & 3\sqrt2 \end{bmatrix}\begin{bmatrix} 0 & 3\\ 4 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 12\sqrt2\\ 12\sqrt2 & 0 \end{bmatrix}
> $$
>
> **(iii) Apply scaling by $\boldsymbol{\frac{1}{\sqrt{d_k}} = \frac{1}{\sqrt2}}$ and then row-wise softmax to obtain the attention weight matrix $\boldsymbol\alpha$ (give exact fractions or decimals with 3 digits) (2 marks)**
>
> **2. Scale**, then **3. softmax** per row.
>
> $$
> \begin{aligned}
> \frac{QK^\top}{\sqrt{d_k}} &= \frac{1}{\sqrt2}\begin{bmatrix} 0 & 12\sqrt2\\ 12\sqrt2 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 12\\ 12 & 0 \end{bmatrix}\\[6pt]
> \alpha_{ij} &= \frac{\exp\big(\frac{q_i^\top k_j}{\sqrt{d_k}}\big)}{\sum_{j'=1}^{2}\exp\big(\frac{q_i^\top k_{j'}}{\sqrt{d_k}}\big)}\\[6pt]
> \alpha &= \begin{bmatrix} \dfrac{e^0}{e^0 + e^{12}} & \dfrac{e^{12}}{e^0 + e^{12}}\\[10pt] \dfrac{e^{12}}{e^{12} + e^0} & \dfrac{e^0}{e^{12} + e^0} \end{bmatrix} \approx \begin{bmatrix} 0.000 & 1.000\\ 1.000 & 0.000 \end{bmatrix}
> \end{aligned}
> $$
>
> **(iv) Output of Head 1: two vectors $\boldsymbol{z_1^{(1)}}$ and $\boldsymbol{z_2^{(1)}}$ (1 mark)**
>
> **4. Weighted sum** of the values. The paper's $z_i^{(h)}$ is $c_i^{(h)}$, the output of head $h$ for query $i$.
>
> $$
> \begin{aligned}
> c_i &= \sum_{j=1}^{2}\alpha_{ij}v_j\\[4pt]
> z_1^{(1)} &= \alpha_{11}v_1 + \alpha_{12}v_2 \approx 0\begin{bmatrix} 4\\ 0 \end{bmatrix} + 1\begin{bmatrix} 6\\ 3 \end{bmatrix} = \begin{bmatrix} \boldsymbol{6}\\ \boldsymbol{3} \end{bmatrix}\\[6pt]
> z_2^{(1)} &= \alpha_{21}v_1 + \alpha_{22}v_2 \approx 1\begin{bmatrix} 4\\ 0 \end{bmatrix} + 0\begin{bmatrix} 6\\ 3 \end{bmatrix} = \begin{bmatrix} \boldsymbol{4}\\ \boldsymbol{0} \end{bmatrix}
> \end{aligned}
> $$
>
> **(b) Single-Head Attention – Head 2 (6 marks) Repeat exactly the same four steps (i)–(iv) for Head 2 and obtain $\boldsymbol{z_1^{(2)}}$ and $\boldsymbol{z_2^{(2)}}$.**
>
> **(i)**
>
> $$
> \begin{aligned}
> \begin{bmatrix} q_1 & q_2 \end{bmatrix} &= W_2^Q\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} \sqrt2 & -\sqrt2\\ 0 & \sqrt2 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 4\sqrt2 & -3\sqrt2\\ 0 & 3\sqrt2 \end{bmatrix}\\[6pt]
> \begin{bmatrix} k_1 & k_2 \end{bmatrix} &= W_2^K\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} 2 & 0\\ 0 & 1 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 8 & 0\\ 0 & 3 \end{bmatrix}\\[6pt]
> \begin{bmatrix} v_1 & v_2 \end{bmatrix} &= W_2^V\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} 0 & 1\\ 1 & 0 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 0 & 3\\ 4 & 0 \end{bmatrix}
> \end{aligned}
> $$
>
> **(ii)**
>
> **1. Score**
>
> $$
> QK^\top = \begin{bmatrix} q_1 & q_2 \end{bmatrix}^\top\begin{bmatrix} k_1 & k_2 \end{bmatrix} = \begin{bmatrix} 4\sqrt2 & 0\\ -3\sqrt2 & 3\sqrt2 \end{bmatrix}\begin{bmatrix} 8 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 32\sqrt2 & 0\\ -24\sqrt2 & 9\sqrt2 \end{bmatrix}
> $$
>
> **(iii)**
>
> **2. Scale**, then **3. softmax** per row.
>
> $$
> \begin{aligned}
> \frac{QK^\top}{\sqrt{d_k}} &= \frac{1}{\sqrt2}\begin{bmatrix} 32\sqrt2 & 0\\ -24\sqrt2 & 9\sqrt2 \end{bmatrix} = \begin{bmatrix} 32 & 0\\ -24 & 9 \end{bmatrix}\\[6pt]
> \alpha &= \begin{bmatrix} \dfrac{e^{32}}{e^{32} + e^0} & \dfrac{e^0}{e^{32} + e^0}\\[10pt] \dfrac{e^{-24}}{e^{-24} + e^9} & \dfrac{e^9}{e^{-24} + e^9} \end{bmatrix} \approx \begin{bmatrix} 1.000 & 0.000\\ 0.000 & 1.000 \end{bmatrix}
> \end{aligned}
> $$
>
> **(iv)**
>
> **4. Weighted sum** of the values.
>
> $$
> \begin{aligned}
> z_1^{(2)} &= \alpha_{11}v_1 + \alpha_{12}v_2 \approx 1\begin{bmatrix} 0\\ 4 \end{bmatrix} + 0\begin{bmatrix} 3\\ 0 \end{bmatrix} = \begin{bmatrix} \boldsymbol{0}\\ \boldsymbol{4} \end{bmatrix}\\[6pt]
> z_2^{(2)} &= \alpha_{21}v_1 + \alpha_{22}v_2 \approx 0\begin{bmatrix} 0\\ 4 \end{bmatrix} + 1\begin{bmatrix} 3\\ 0 \end{bmatrix} = \begin{bmatrix} \boldsymbol{3}\\ \boldsymbol{0} \end{bmatrix}
> \end{aligned}
> $$
>
> **(c) Multi-Head Concatenation + Final Linear Layer (3 marks) For each position, concatenate the two head outputs vertically: token 1: $\boldsymbol{[z_1^{(1)}; z_1^{(2)}]}$, token 2: $\boldsymbol{[z_2^{(1)}; z_2^{(2)}]}$. Apply $\boldsymbol{W^O}$ to both 4-dimensional vectors and write the final output vectors of the multi-head attention layer.**
>
> $$
> \begin{aligned}
> \text{MultiHead}_i &= W^O\big[c_i^{(1)}; c_i^{(2)}\big]\\[4pt]
> \text{token 1:}\quad W^O\begin{bmatrix} z_1^{(1)}\\ z_1^{(2)} \end{bmatrix} &= \begin{bmatrix} 1 & 0 & 1 & 0\\ 0 & 1 & 0 & 1 \end{bmatrix}\begin{bmatrix} 6\\ 3\\ 0\\ 4 \end{bmatrix} = \begin{bmatrix} \boldsymbol{6}\\ \boldsymbol{7} \end{bmatrix}\\[6pt]
> \text{token 2:}\quad W^O\begin{bmatrix} z_2^{(1)}\\ z_2^{(2)} \end{bmatrix} &= \begin{bmatrix} 1 & 0 & 1 & 0\\ 0 & 1 & 0 & 1 \end{bmatrix}\begin{bmatrix} 4\\ 0\\ 3\\ 0 \end{bmatrix} = \begin{bmatrix} \boldsymbol{7}\\ \boldsymbol{0} \end{bmatrix}
> \end{aligned}
> $$
>
> **(d) Conceptual question (2 marks) In one short sentence, explain why the Transformer paper divides the dot-product scores by $\boldsymbol{\sqrt{d_k}}$ before the softmax.**
>
> To prevent the dot products from growing **too large** as $d_k$ grows, which would push the softmax into regions of **extremely small gradients**.
>
> **Seminar 3 [14 marks], the same question with $\boldsymbol{W_1^Q = \begin{bmatrix} 1 & 0\\ 0 & 1 \end{bmatrix}}$, $\boldsymbol{W_2^Q = \begin{bmatrix} 1 & -1\\ 0 & 1 \end{bmatrix}}$:**
>
> Only the queries change, $k$ and $v$ stay the same.
>
> **Head 1**
>
> $$
> \begin{aligned}
> \begin{bmatrix} q_1 & q_2 \end{bmatrix} &= W_1^Q\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} 1 & 0\\ 0 & 1 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix}\\[6pt]
> QK^\top &= \begin{bmatrix} q_1 & q_2 \end{bmatrix}^\top\begin{bmatrix} k_1 & k_2 \end{bmatrix} = \begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix}\begin{bmatrix} 0 & 3\\ 4 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 12\\ 12 & 0 \end{bmatrix}\\[6pt]
> \frac{QK^\top}{\sqrt{d_k}} &= \frac{1}{\sqrt2}\begin{bmatrix} 0 & 12\\ 12 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 6\sqrt2\\ 6\sqrt2 & 0 \end{bmatrix} \qquad \alpha \approx \begin{bmatrix} 0.000 & 1.000\\ 1.000 & 0.000 \end{bmatrix}
> \end{aligned}
> $$
>
> **Head 2**
>
> $$
> \begin{aligned}
> \begin{bmatrix} q_1 & q_2 \end{bmatrix} &= W_2^Q\begin{bmatrix} x_1 & x_2 \end{bmatrix} = \begin{bmatrix} 1 & -1\\ 0 & 1 \end{bmatrix}\begin{bmatrix} 4 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 4 & -3\\ 0 & 3 \end{bmatrix}\\[6pt]
> QK^\top &= \begin{bmatrix} q_1 & q_2 \end{bmatrix}^\top\begin{bmatrix} k_1 & k_2 \end{bmatrix} = \begin{bmatrix} 4 & 0\\ -3 & 3 \end{bmatrix}\begin{bmatrix} 8 & 0\\ 0 & 3 \end{bmatrix} = \begin{bmatrix} 32 & 0\\ -24 & 9 \end{bmatrix}\\[6pt]
> \frac{QK^\top}{\sqrt{d_k}} &= \frac{1}{\sqrt2}\begin{bmatrix} 32 & 0\\ -24 & 9 \end{bmatrix} = \begin{bmatrix} 16\sqrt2 & 0\\ -12\sqrt2 & \dfrac{9}{\sqrt2} \end{bmatrix} \qquad \alpha \approx \begin{bmatrix} 1.000 & 0.000\\ 0.000 & 1.000 \end{bmatrix}
> \end{aligned}
> $$
>
> The weights are the same to 3 digits → the same outputs as above.

### 1.3 Encoder and Decoder

<img src="assets/lec15-block.png" alt="Transformer block: self-attention, add, layer normalize, feed-forward, add, layer normalize" style="zoom:30%;" />

The two skip paths are the residual connections, each followed by layer normalization.

<img src="assets/lec15-architecture.png" alt="Transformer architecture with K, V from the encoder and Q from the decoder" style="zoom:50%;" />

$Q$ of the cross-attention comes from the decoder, $K$ and $V$ from the encoder.

- The decoder's input is the target shifted by one: *el* predicts *gato* → it may see *el*, but not *gato*.

  $$
  \alpha = \begin{bmatrix} 1 & 0 & 0\\ \alpha_{21} & \alpha_{22} & 0\\ \alpha_{31} & \alpha_{32} & \alpha_{33} \end{bmatrix} \qquad \text{each row sums to } 1
  $$

- With the mask, training computes **all target positions in parallel**. Testing is still **autoregressive**.

> [!NOTE]
>
> **Q. 7 [14 marks] Attention and Transformer**
>
> **Please answer the questions regarding attention mechanisms using modules described in Fig. 2. The blankets in the module indicate the parameters in the module; while blankets in the inputs and outputs indicate the number of tokens.**
>
> **Figure 2: Modules/operations used in the questions:**
>
> - **Linear ($\boldsymbol W$): $\boldsymbol{x \to Wx}$**
> - **Dot: $\boldsymbol{x, y \to x^\top y}$**
> - **Softmax: $\boldsymbol{a, b \to \frac{\exp(a)}{\exp(a) + \exp(b)}, \frac{\exp(b)}{\exp(a) + \exp(b)}}$**
> - **Single Head Attention ($\boldsymbol{W_V, W_K, W_Q}$): $\boldsymbol{X_V\ (n), X_K\ (n), X_Q\ (m) \to O\ (m)}$** *(2024 final)*
>
> The paper's letters are swapped: $m$ queries, $n$ keys and values → $m$ outputs.
>
> **(a) Fig. 4 (the figure at the last page of this question) shows the detailed calculation of single-head attention module. You must follow Condition 1.**
>
> - **Condition 1: Each input has two tokens.**
>   - **$\boldsymbol{X_V}$ has two tokens $\boldsymbol{x_{VA}}$ and $\boldsymbol{x_{VB}}$.**
>   - **$\boldsymbol{X_K}$ has two tokens $\boldsymbol{x_{KA}}$ and $\boldsymbol{x_{KB}}$.**
>   - **$\boldsymbol{X_Q}$ has two tokens $\boldsymbol{x_{QA}}$ and $\boldsymbol{x_{QB}}$.**
>
> <img src="assets/lec15-final24-fig4.png" alt="Figure 4: detailed single-head attention for tokens A, B" style="zoom:50%;" />
>
> Each query scores both keys and combines the corresponding values.
>
> **(a-1) [4] Represent $\boldsymbol{k_A, k_B, q_A, q_B, v_A}$, and $\boldsymbol{v_B}$; using $\boldsymbol{x_{VA}, x_{VB}, x_{KA}, x_{KB}, x_{QA}, x_{QB}, W_V, W_K, W_Q}$.**
>
> $$
> \begin{gathered}
> q_i = W^Qx_i \qquad k_j = W^Kx_j \qquad v_j = W^Vx_j\\[6pt]
> q_A = W_Qx_{QA} \qquad q_B = W_Qx_{QB}\\
> k_A = W_Kx_{KA} \qquad k_B = W_Kx_{KB}\\
> v_A = W_Vx_{VA} \qquad v_B = W_Vx_{VB}
> \end{gathered}
> $$
>
> **(a-2) [3] Represent $\boldsymbol{\alpha_{AB}}$; using $\boldsymbol{x_{VA}, x_{VB}, x_{KA}, x_{KB}, x_{QA}, x_{QB}, W_V, W_K, W_Q, \exp(*), k_A, k_B, q_A, q_B, v_A, v_B}$.**
>
> - **Hint 1: You don't need to use all variables.**
> - **Hint 2: Don't forget to put the transpose symbol when necessary.**
>
> The softmax is over the two scores of query A. Fig. 4 has no $\sqrt{d_k}$:
>
> $$
> \begin{aligned}
> \alpha_{ij} &= \frac{\exp(q_i^\top k_j)}{\sum_{j' \in \{A, B\}}\exp(q_i^\top k_{j'})}\\[4pt]
> \alpha_{AB} &= \frac{\exp(q_A^\top k_B)}{\exp(q_A^\top k_A) + \exp(q_A^\top k_B)}\\[4pt]
> q_A^\top k_B &= x_{QA}^\top W_Q^\top W_Kx_{KB}
> \end{aligned}
> $$
>
> **(b) Fig. 3 shows the simplified version of Transformer including the modules in Fig. 2. We continue using notations in Fig. 4. You must follow Condition 1, 2, and 3.**
>
> - **Condition 1: If the value is not available, put NA. E.g. if $\boldsymbol{k_A}$ is not available, $\boldsymbol{k_A = NA}$**
> - **Condition 2: Input $\boldsymbol X$ has two tokens $\boldsymbol{x_A}$ and $\boldsymbol{x_B}$.**
> - **Condition 3: Output $\boldsymbol Y$ has one token $\boldsymbol{y_A}$.**
> - **Condition 4: Encoded Output $\boldsymbol E$ has two tokens $\boldsymbol{e_A}$ and $\boldsymbol{e_B}$.**
>
> <img src="assets/lec15-final24-fig3.png" alt="Figure 3: X → attention 1 → E; E as values and keys, Y as query → attention 2; add Y; Linear → Z" style="zoom:45%;" />
>
> Attention 1 encodes the source. Attention 2 reads this encoding $E$ for the one target query.
>
> **(b-1) [4] Represent $\boldsymbol{e_A}$ and $\boldsymbol{e_B}$; using $\boldsymbol{x_A, x_B, W_{eV}, W_{eK}, W_{eQ}, \alpha_{AA}, \alpha_{AB}, \alpha_{BA}, \alpha_{BB}}$ in single head attention "1".**
>
> **Self-attention**: $X_Q = X_K = X_V = X$:
>
> $$
> \begin{aligned}
> c_i &= \sum_{j \in \{A, B\}}\alpha_{ij}v_j \qquad v_j = W^Vx_j\\[4pt]
> e_A &= \alpha_{AA}W_{eV}x_A + \alpha_{AB}W_{eV}x_B\\
> e_B &= \alpha_{BA}W_{eV}x_A + \alpha_{BB}W_{eV}x_B
> \end{aligned}
> $$
>
> **(b-2) [3] Represent $\boldsymbol{k_A, k_B, q_A, q_B, v_A}$, and $\boldsymbol{v_B}$ in single head attention "2"; using $\boldsymbol{e_A, e_B, x_A, x_B, y_A, W_{dV}, W_{dK}, W_{dQ}}$.**
>
> **Cross-attention**: the query comes from the decoder, the keys and values from the encoder output: $X_Q = Y$, $X_K = X_V = E$:
>
> $$
> \begin{gathered}
> q_A = W_{dQ}y_A \qquad q_B = \text{NA}\\
> k_A = W_{dK}e_A \qquad k_B = W_{dK}e_B\\
> v_A = W_{dV}e_A \qquad v_B = W_{dV}e_B
> \end{gathered}
> $$
>
> One query → **one output** $\alpha_{AA}v_A + \alpha_{AB}v_B$, plus $y_A$ → Linear → $Z$.

### 1.4 Transformer vs RNN

> [!NOTE]
>
> **Q. Attention and the Transformer, short questions.** *(seminar 3)*
>
> **(a) The roles of the query, key and value?**
>
> - query: **"looking for"**, what information does word $i$ need?
> - key: **"offering"**, what does word $j$ contain?
> - value: **"actual value"**, the content that word $j$ delivers
>
> **(b) Why multi-head attention?**
>
> One head = **one attention pattern**. Several heads capture **different relations** in parallel, at a total cost similar to one full head.
>
> **(c) Why is the feed-forward network important?**
>
> Attention only forms a **weighted average** (linear) → the FFN adds a **non-linear transformation**.
>
> **(d) Where do $\boldsymbol{Q, K, V}$ of cross-attention come from?**
>
> The query from the **decoder**, the keys and values from the **encoder output**.
>
> **(e) Why positional encoding?**
>
> Attention alone **cannot see the word order** → a vector for each position is **added to the word embedding**.

> [!NOTE]
>
> **Q. 10. Which of the following statements on the Transformer is incorrect?**
>
> **a. The Transformer has cross/encoder-decoder attention and self-attention. Self-attention is only used in the encoder.**
>
> b. The standard design of multi-head attention is to divide the hidden vector dimension by the number of heads.
>
> c. The Transformer doesn't have a recurrent connection to the previous step.
>
> d. The residual connection layer works to prevent the gradient vanishing problem. *(2025 final)*
>
> a) ❌: the decoder has **masked self-attention** too.
>
> b) ✅
>
> c) ✅
>
> d) ✅

> [!NOTE]
>
> **Q. 2.4 [2] Short answers using all the given keywords.**
>
> **Explain why "Transformer is better than RNN" using the following keywords: "self-attention and cross-attention" and "positional encoding"** *(2024 final)*
>
> | RNN encoder-decoder | Transformer |
> |---|---|
> | the whole source in **one fixed-size vector** → long sentences **lose information** | **cross-attention**: the decoder looks at **every source position at every step** |
> | sequential → **no parallel** computation | **self-attention**: all positions **in parallel** |
> | distant words are **hard to link** | **self-attention**: links any two positions **directly** |
> | word order comes from the recurrence | **positional encoding** gives the word order |

- On WMT 2014 translation it beat the best earlier BLEU with less training computation.

## 2. Self-Supervised Learning

### 2.1 Text Models

> [!NOTE]
>
> **Q. 2.1 [2] Short answers using all the given keywords.**
>
> **Explain "how word2vec is designed and adopted in the downstream tasks" using the following keywords: "distributional hypothesis" and "embedding vectors".** *(2024 final)*
>
> 1. **Distributional hypothesis**: words in **similar contexts** have **similar meanings** → a neural network learns a vector in a **lower dimension** for each word from its **context words**.
> 2. **Embedding vectors** initialize the **first layer** of a downstream model, most useful with **little labeled data**.

> [!NOTE]
>
> **Q. Why is language modeling a good pretext task?** *(slide question)*
>
> Predicting the next word needs all three:
>
> "She went into the cafe to get some coffee. When she walked out of the ==cafe=="
>
> 1. **long-term dependency**: cafe, from the previous sentence
> 2. **semantics**: walked out of → a place
> 3. **syntax**: the → a noun
>
> The targets come from the input itself → **no labels** needed.

- **BERT** masks 15% of the tokens: masking too little → slow training, too much → too little context.

### 2.2 Speech Models

<img src="assets/lec16-wav2vec2.png" alt="wav2vec 2.0: CNN encoder, masked latents M, Transformer outputs c1, quantizing the unmasked encoder features gives the target q1" style="zoom:30%;" />

wav2vec 2.0: only the Transformer's input is masked. The code $q_1$ comes from the **unmasked** frame.

> [!NOTE]
>
> **Q. wav2vec 2.0 contrastive loss at one masked step $\boldsymbol t$: candidates $\boldsymbol{\textbf{cand}_t}$ = the positive $\boldsymbol{\textbf{quant}_t}$ + $\boldsymbol K$ sampled distractors, logits $\boldsymbol{\frac{\cos(c_t, \tilde q)}{\kappa}}$.** *(lecture notes 15–18)*
>
> **(a) All $\boldsymbol{K + 1}$ logits are equal: the positive's probability and the loss?**
>
> $$
> \begin{aligned}
> P(\text{quant}_t) &= \frac{\exp\big(\frac{\cos(c_t,\,\text{quant}_t)}{\kappa}\big)}{\sum_{\tilde q\,\in\,\text{true + $K$ wrong}}\exp\big(\frac{\cos(c_t,\,\tilde q)}{\kappa}\big)}\\[4pt]
> &= \frac{e^a}{(K + 1)\,e^a} = \boldsymbol{\frac{1}{K + 1}} && \text{every logit} = a\\[4pt]
> J_t &= -\ln P(\text{quant}_t) = -\ln\frac{1}{K + 1} = \boldsymbol{\ln(K + 1)}
> \end{aligned}
> $$
>
> **(b) The positive logit exceeds every distractor logit $\boldsymbol a$ by $\boldsymbol\Delta$: the positive's probability?**
>
> $$
> P(\text{quant}_t) = \frac{e^{a + \Delta}}{e^{a + \Delta} + Ke^a} = \boldsymbol{\frac{e^\Delta}{e^\Delta + K}} \quad \uparrow \text{ with } \Delta
> $$

<img src="assets/lec16-hubert.png" alt="HuBERT: CNN encoder, masked frames M, Transformer predicts k-means cluster IDs of HuBERT features" style="zoom:30%;" />

HuBERT: k-means gives each frame a cluster ID, fixed within a training round. The Transformer predicts the ID of the masked frames.

<img src="assets/lec16-audio-mae.png" alt="Audio-MAE: spectrogram patches, 11 of 24 masked, encoder on 13 visible tokens, decoder on 13 encodings + 11 mask tokens, loss on the masked patches" style="zoom:25%;" />

Audio-MAE: the encoder sees only the visible patches, the decoder fills in the masked ones. The loss uses only the masked patches.

> [!NOTE]
>
> **Q. 7. Which of the following statements on self-supervised learning is incorrect?**
>
> a. Self-supervised learning is a method without correct labels.
>
> b. Word2vec is a method for representing a word as a continuous vector in a lower dimension, considering context words, using a neural network.
>
> **c. BERT is a self-supervised model. BERT has an encoder and decoder.**
>
> d. Wave2vec2.0 and Hubert are self-supervised models in speech recognition. They mask the input features and predict their code instead of the feature itself. *(2024 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: **encoder only**.
>
> d) ✅

> [!NOTE]
>
> **Q. 6. Which of the following statements on self-supervised learning is incorrect?**
>
> a. Self-supervised learning is a method of learning without manually provided correct labels.
>
> b. Word2vec is a method for representing a word as a continuous vector in a lower dimension, considering context words, using a neural network.
>
> **c. Wave2vec2.0 and Hubert are self-supervised models in speech recognition. Wave2vec2.0 masks the input features and predicts the code instead of the features themselves, but Hubert does not.**
>
> d. BERT is a self-supervised model. It is trained to predict masked words without correct labels. *(2025 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: HuBERT **also** masks the input features and predicts their code, the **cluster ID**.
>
> d) ✅

### 2.3 What the Layers Keep

<img src="assets/lec16-layers-phone.png" alt="CCA similarity with phones per layer" style="zoom:35%;" /> <img src="assets/lec16-layers-word.png" alt="CCA similarity with words per layer" style="zoom:35%;" />

Similarity to phones (left) and words (right) in each Transformer layer. In the last two layers the phone curve of wav2vec 2.0 (w2v2) falls, HuBERT's does not.

- **CCA** (canonical correlation analysis): the correlation between two sets of paired vectors.
- Re-initializing the last layers helps most with only **10 min** of labels.

## 3. Automatic Speech Recognition

### 3.1 Hidden Markov Model

<img src="assets/lec17-hmm-ae.png" alt="Three-state left-to-right HMM for /ae/" style="zoom:35%;" />

> [!NOTE]
>
> **Q. A left-to-right HMM for /ae/ starts in state 1: self-loops 0.1, 0.4, 0.1, forward transitions 0.9, 0.6, exit 0.9. The transition probability of the path 1, 1, 2, 2, 2, 2, 3, 3 through the exit?** *(lecture notes 15–18)*
>
> Transition matrix $A$, row = from, column = to:
>
> $$
> \begin{array}{c|cccc}
> A & 1 & 2 & 3 & \text{exit}\\ \hline
> 1 & 0.1 & 0.9 & 0 & 0\\
> 2 & 0 & 0.4 & 0.6 & 0\\
> 3 & 0 & 0 & 0.1 & 0.9
> \end{array}
> $$
>
> $$
> \begin{aligned}
> P &= \prod_{t=2}^{8}P(s_t \mid s_{t-1}) \cdot P(\text{exit} \mid s_8)\\
> &= A_{11} \cdot A_{12} \cdot A_{22} \cdot A_{22} \cdot A_{22} \cdot A_{23} \cdot A_{33} \cdot A_{3,\text{exit}}\\
> &= 0.1 \times 0.9 \times 0.4 \times 0.4 \times 0.4 \times 0.6 \times 0.1 \times 0.9 = \boldsymbol{0.00031104}
> \end{aligned}
> $$
>
> The same figure in the Lec 18 slides has other numbers (self-loops 0.9, 0.6, 0.9) → use the numbers of the figure you are given.

<img src="assets/lec17-gmm.png" alt="1-D GMM with 3 components and their sum" style="zoom:40%;" />

A GMM with three Gaussians. The red curve is their sum, $\mathbin{÷} 3$ gives the equal-weight mixture.

> [!NOTE]
>
> **Q. 4 [12 marks] Markov model and Hidden Markov Model**
>
> **Figure 1 shows a sample HMM for the ice cream task. The two hidden states (H and C) correspond to HOT and COLD weather, and the observations (drawn from the alphabet $\boldsymbol{O = \{1, 2, 3\}}$) correspond to the number of ice creams eaten by Jason on a given day. $\boldsymbol{\pi = [P_C, P_H] = [.3, .7]}$ means initial distribution.**
>
> <img src="assets/lec17-final24-hmm.png" alt="Figure 1: the ice cream HMM" style="zoom:90%;" />
>
> H and C are hidden weather states. The observed symbols are daily ice-cream counts.
>
> - **Hint 1: $\boldsymbol{P(2 \mid \textbf{COLD}) = 0.4}$ represents that the probability of having two ice creams in COLD weather is 0.4.** *(2024 final)*
>
> Figure 1 as matrices, in the order of $\pi$ (C, H):
>
> - $A$: row = today, column = tomorrow
> - $B$: row = weather, column = number of ice creams
>
> $$
> \begin{array}{c|cc}
> A & C & H\\ \hline
> C & 0.4 & 0.6\\
> H & 0.3 & 0.7
> \end{array}
> \qquad
> \begin{array}{c|ccc}
> B & 1 & 2 & 3\\ \hline
> C & 0.5 & 0.4 & 0.1\\
> H & 0.2 & 0.4 & 0.4
> \end{array}
> $$
>
> **a. [3] Assuming today's temperature is "HOT", what is the probability that the temperature will be "HOT" tomorrow?**
>
> Row H, column H of $A$:
>
> $$
> P(s_{t+1} = H \mid s_t = H) = A_{HH} = \boldsymbol{0.7}
> $$
>
> **b. [3] Assuming you do not know the temperature today, what is the probability that the temperature will be "COLD" tomorrow?**
>
> Today is $s_1$ with $P(s_1) = \pi$, tomorrow is $s_2$:
>
> $$
> P(s_2) = P(s_1)\,A = \begin{bmatrix} 0.3 & 0.7 \end{bmatrix}\begin{bmatrix} 0.4 & 0.6\\ 0.3 & 0.7 \end{bmatrix} = \begin{bmatrix} \boldsymbol{0.33} & 0.67 \end{bmatrix} \qquad P(s_2 = C) = \boldsymbol{0.33}
> $$
>
> **c. [3] Assuming we know that the weather of December 12th is "HOT", what is the probability that the temperature will be "HOT" on December 14th?**
>
> The 12th is $s_1$ = HOT → $P(s_1) = \begin{bmatrix} 0 & 1 \end{bmatrix}$, two transitions:
>
> $$
> \begin{aligned}
> \text{13th:}\quad P(s_2) &= P(s_1)\,A = \begin{bmatrix} 0 & 1 \end{bmatrix}\begin{bmatrix} 0.4 & 0.6\\ 0.3 & 0.7 \end{bmatrix} = \begin{bmatrix} 0.3 & 0.7 \end{bmatrix}\\[6pt]
> \text{14th:}\quad P(s_3) &= P(s_2)\,A = \begin{bmatrix} 0.3 & 0.7 \end{bmatrix}\begin{bmatrix} 0.4 & 0.6\\ 0.3 & 0.7 \end{bmatrix} = \begin{bmatrix} 0.33 & \boldsymbol{0.67} \end{bmatrix}\\[6pt]
> P(s_3 = H) &= \boldsymbol{0.67}
> \end{aligned}
> $$
>
> **d. [3] Please compute the probability of weather is {HOT COLD} and the output is {3, 1}.**
>
> - **Hint 1: It indicates that the temperature of the first day is "HOT" and Jason had 3 ice creams and the second day is "COLD" and 1 ice cream.**
>
> $$
> \begin{aligned}
> P(x, s) &= P(s_1)\,P(x_1 \mid s_1)\,P(s_2 \mid s_1)\,P(x_2 \mid s_2)\\
> &= \pi_H \cdot P(3 \mid H) \cdot P(C \mid H) \cdot P(1 \mid C)\\
> &= 0.7 \times 0.4 \times 0.3 \times 0.5 = \boldsymbol{0.042}
> \end{aligned}
> $$

### 3.2 Decoding and Evaluation

<img src="assets/lec17-asr-system.png" alt="ASR system: features, Viterbi decoder, 3 models" style="zoom:30%;" />

The decoder combines the three models to score word sequences for the same features.

- Subtasks: where is speech (==**VAD**==, voice activity detection), where does a word begin (segmentation), which word is it (classification).

> [!NOTE]
>
> **Q. Reference: The quick brown fox jumped over the lazy dog**
>
> **Hypothesis: The quick brown fox jumps over lazy dog too**
>
> **Word error rate?** *(lecture notes 15–18, slide example)*
>
> | reference | The quick brown fox | jumped | over | the | lazy dog | `*` |
> |---|---|---|---|---|---|---|
> | hypothesis | The quick brown fox | jumps | over | `*` | lazy dog | too |
> | edit | | s | | d | | i |
>
> $$
> \text{WER} = \frac{S + D + I}{N} = \frac{1 + 1 + 1}{9} = \frac{1}{3} \approx \boldsymbol{33.3\%}
> $$

- **CER**: the same per character. **Corpus WER**: add up the edits and the reference words of all sentences first.
- **Readability** of the text is a separate criterion.
- A **hybrid** network gives $P(s_t \mid x_t)$, but the HMM needs $P(x_t \mid s_t)$ → divide by the state prior:

  $$
  P(x_t \mid s_t) \propto \frac{P(s_t \mid x_t)}{P(s_t)}
  $$

### 3.3 End-to-End ASR

<img src="assets/lec17-e2e.png" alt="CTC, AED and RNN-T architectures" style="zoom:35%;" />

(a) CTC, (b) attention encoder-decoder, (c) RNN-T with its prediction network and joint network.

> [!NOTE]
>
> **Q. Collapse the frame paths − B B − O − O K − and a a − b b c − c.** *(lecture notes 15–18, slide example, seminar 3)*
>
> | frame path | 1. merge repeats | 2. remove − |
> |---|---|---|
> | − B B − O − O K − | − B − O − O K − | **B O O K** |
> | a a − b b c − c | a − b c − c | **a b c c** |
>
> - the blank between the two O's (the two c's) keeps both, although the seminar prints "abc"

> [!NOTE]
>
> **Q. Given target label $\boldsymbol{Y = (A)}$, compute $\boldsymbol{P(Y \mid X)}$ using the forward algorithm ($\boldsymbol{T = 3}$).**
>
> | emission | $t = 1$ | $t = 2$ | $t = 3$ |
> |---|---|---|---|
> | A | 0.2 | 0.3 | 0.7 |
> | − | 0.8 | 0.7 | 0.3 |
>
> *(lecture notes 15–18, slide example, Lec 24 summary)*
>
> $L = 1$ → $y' = (-, A, -)$, $2L + 1 = 3$ states:
>
> $$
> \begin{gathered}
> \rho_1(1) = p_1(-) \qquad \rho_1(2) = p_1(y_1) \qquad \text{others } 0\\
> \rho_t(s) = p_t(y'_s)\big[\rho_{t-1}(s) + \rho_{t-1}(s-1) + \rho_{t-1}(s-2)\big]
> \end{gathered}
> $$
>
> | state $s$ | $\rho_1(s)$ | $\rho_2(s)$ | $\rho_3(s)$ |
> |---|---|---|---|
> | 1: - | 0.8 | $0.7 \times 0.8 = 0.56$ | $0.3 \times 0.56 = 0.168$ |
> | 2: A | 0.2 | $0.3\,(0.8 + 0.2) = 0.3$ | $0.7\,(0.56 + 0.3) = 0.602$ |
> | 3: - | 0 | $0.7\,(0.2 + 0) = 0.14$ | $0.3\,(0.3 + 0.14) = 0.132$ |
>
> $$
> P(Y \mid X) = \rho_T(2L) + \rho_T(2L + 1) = \rho_3(2) + \rho_3(3) = 0.602 + 0.132 = \boldsymbol{0.734}
> $$
>
> - $\rho_3(1) = 0.168$ is left out: these paths have no A yet
> - check: AAA 0.042, AA− 0.018, A−− 0.042, −AA 0.168, −A− 0.072, −−A 0.392 → **0.734**

> [!NOTE]
>
> **Q. Q7: Neural ASR — CTC and Attention-based Models [14 marks]** *(2025 final, seminar 3)*
>
> **(a) (8 marks) CTC Objective. The input has $\boldsymbol{T = 4}$ acoustic frames. The output alphabet is $\boldsymbol{\{a, b, c, -\}}$, where "−" represents the CTC blank symbol. Frame-level probabilities output by the network:**
>
> | $t$ | 1 | 2 | 3 | 4 |
> |---|---|---|---|---|
> | $p(a \mid t)$ | 0.10 | 0.20 | 0.80 | 0.30 |
> | $p(b \mid t)$ | 0.10 | 0.70 | 0.10 | 0.20 |
> | $p(c \mid t)$ | 0.70 | 0.05 | 0.05 | 0.10 |
> | $p(- \mid t)$ | 0.10 | 0.05 | 0.05 | 0.40 |
>
> **The ground-truth transcription is "abc".**
>
> **(i) (4 marks) List all valid CTC alignment paths for the target "abc" on $\boldsymbol{T = 4}$ frames (you may write the blank as "−"). Hint: there are 7 total possible paths.**
>
> 3 labels on 4 frames → one extra frame:
>
> - a blank: −abc, a−bc, ab−c, abc−
> - a repeated label: aabc, abbc, abcc
>
> **(ii) (4 marks) Compute the probability of the two paths −abc and ab−c.**
>
> The paper's $p(\cdot \mid t)$ is $p_t(\cdot)$.
>
> $$
> \begin{aligned}
> P(a_1a_2a_3a_4) &= \prod_{t=1}^{4}p(a_t \mid t)\\[4pt]
> P({-}abc) &= p(- \mid 1) \cdot p(a \mid 2) \cdot p(b \mid 3) \cdot p(c \mid 4)\\
> &= 0.10 \times 0.20 \times 0.10 \times 0.10 = \boldsymbol{0.0002}\\
> P(ab{-}c) &= p(a \mid 1) \cdot p(b \mid 2) \cdot p(- \mid 3) \cdot p(c \mid 4)\\
> &= 0.10 \times 0.70 \times 0.05 \times 0.10 = \boldsymbol{0.00035}
> \end{aligned}
> $$
>
> - all 7 summed: $P(\text{abc} \mid x) = 0.00325$, loss $J_\text{CTC} = -\ln 0.00325 \approx 5.73$ nats
> - greedy: argmax per frame c, b, a, - → "cba"
>
> **(b) (6 marks) Attention-based Encoder-Decoder ASR. A simple single-head attention ASR model has three encoder frames with the following hidden states:**
>
> $$
> h_1 = \begin{bmatrix} 1\\ 0 \end{bmatrix} \qquad h_2 = \begin{bmatrix} 0\\ 1 \end{bmatrix} \qquad h_3 = \begin{bmatrix} 2\\ 2 \end{bmatrix}
> $$
>
> **At the first decoder step, the decoder hidden state is $\boldsymbol{s_1 = \begin{bmatrix} 1\\ 1 \end{bmatrix}}$. The model uses simple dot-product attention (no learned weights). The unnormalized attention score for encoder frame $\boldsymbol j$ is $\boldsymbol{e_{1j} = s_1^\top h_j}$. The attention weight $\boldsymbol{\alpha_{1j}}$ is obtained by applying the softmax function over the three scores:**
>
> $$
> \alpha_{1j} = \frac{\exp(e_{1j})}{\exp(e_{11}) + \exp(e_{12}) + \exp(e_{13})}
> $$
>
> **Hint: You may directly use $\boldsymbol{e^3 = 20}$.**
>
> **(i) (6 marks) Compute the three unnormalized scores $\boldsymbol{e_{11}, e_{12}, e_{13}}$. Then compute the exact attention weights $\boldsymbol{\alpha_{11}, \alpha_{12}, \alpha_{13}}$ (simplify to fractions using the hint above).**
>
> The paper's $s_1$ is the decoder state $z_1$, its $j$ the encoder position $i$.
>
> $$
> \begin{aligned}
> e_{1j} &= s_1^\top h_j\\[4pt]
> \begin{bmatrix} e_{11} & e_{12} & e_{13} \end{bmatrix} &= s_1^\top\begin{bmatrix} h_1 & h_2 & h_3 \end{bmatrix} = \begin{bmatrix} 1 & 1 \end{bmatrix}\begin{bmatrix} 1 & 0 & 2\\ 0 & 1 & 2 \end{bmatrix} = \begin{bmatrix} \boldsymbol 1 & \boldsymbol 1 & \boldsymbol 4 \end{bmatrix}
> \end{aligned}
> $$
>
> Softmax, then divide above and below by $e^1$:
>
> $$
> \begin{aligned}
> \alpha_{1j} &= \frac{\exp(e_{1j})}{\sum_{j'=1}^{3}\exp(e_{1j'})}\\[4pt]
> \begin{bmatrix} \alpha_{11} & \alpha_{12} & \alpha_{13} \end{bmatrix} &= \frac{1}{e^1 + e^1 + e^4}\begin{bmatrix} e^1 & e^1 & e^4 \end{bmatrix} = \frac{1}{1 + 1 + e^3}\begin{bmatrix} 1 & 1 & e^3 \end{bmatrix}\\[4pt]
> &= \frac{1}{22}\begin{bmatrix} 1 & 1 & 20 \end{bmatrix} = \begin{bmatrix} \boldsymbol{\dfrac{1}{22}} & \boldsymbol{\dfrac{1}{22}} & \boldsymbol{\dfrac{10}{11}} \end{bmatrix}
> \end{aligned}
> $$
>
> **(c) (4 marks, seminar 3 only: there [18 marks]) WER Calculation. Compute the Word Error Rate (WER) for this pair:**
>
> - **Reference: the cat is on the mat**
> - **Hypothesis: the cat is in the mat**
>
> **Count substitutions (S), deletions (D), insertions (I). Give the final WER in percentage (show the formula and the numbers).**
>
> on → in: $S = 1$, $D = I = 0$, $N = 6$:
>
> $$
> \text{WER} = \frac{S + D + I}{N} \times 100\% = \frac{1}{6} \times 100\% \approx \boldsymbol{16.67\%}
> $$

> [!NOTE]
>
> **Q. 6. Which of the following statements on automatic speech recognition is incorrect?**
>
> a. Two major variations exist when one speaker utters the same word. Those are spectrum variations caused by slightly different vocal tract shapes and temporal variations, such as the duration of phonemes.
>
> b. The statistical automatic speech recognition (ASR) has three models: acoustic, lexicon, and language models. To recognize the input speech, the system searches for a word sequence that maximizes posterior probability $P(W \mid Xs)$. W: word sequence, Xs: input speech signal.
>
> **c. The statistical ASR system used hidden Markov models (HMM). HMM is an acoustic model that can deal with spectral and temporal variations. However, it cannot model speaker differences and speaking styles.**
>
> d. Listen, Attend, and Spell (LAS) and Connectionist temporal classification (CTC) are the deep learning-based models in ASR. CTC produces character output in every input frame. *(2024 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: the HMM models both variations, also between **different speakers and speaking styles**.
>
> d) ✅: a character or a blank.

> [!NOTE]
>
> **Q. 5. Which of the following statements on automatic speech recognition is incorrect?**
>
> a. Two significant variations exist when one speaker utters the same word. These are spectrum variations caused by slightly different vocal tract shapes and temporal variations, such as the duration of phonemes.
>
> b. The statistical automatic speech recognition (ASR) has three models: acoustic, lexicon, and language models. To recognize the input speech, the system searches for a word sequence that maximizes the posterior probability $P(W \mid Xs)$, where W is the word sequence and Xs is the input speech signal.
>
> **c. The statistical ASR system used Markov models (MM). MM is a better acoustic model that can deal with spectral and temporal variations than Hidden MM.**
>
> d. Connectionist temporal classification (CTC) is a deep learning-based model in ASR. CTC produces a character output for every input frame. *(2025 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: the **hidden** Markov model is the better acoustic model: the states are hidden, only the features are observed.
>
> d) ✅: a character or a blank.

### 3.4 Attention ASR, RNN-T and Whisper

- **LAS** (Listen, Attend and Spell): encoder ≈ acoustic model, attention ≈ alignment, decoder ≈ pronunciation and language model.
- **RNN-T**'s encoder can be an RNN, a Transformer or a Conformer.
- **Units** besides phonemes (about 40 in English): graphemes (letters), morphemes, subwords.
- Whisper's special tokens also choose the **language** and **timestamps**, it translates into English only.

## 4. Text-to-Speech Synthesis

### 4.1 Modules and Control Variables

<img src="assets/lec18-pipeline.png" alt="TTS pipeline: text analysis, phones, waveform synthesis" style="zoom:30%;" />

The text analysis box gives the phonemes and their prosody, the second box turns them into sound.

- The three modules as probabilities, $w$ text, $l$ linguistic features, $o$ acoustic features, $x$ waveform:

  $$
  P(x \mid w) = \sum_{l}\int P(x \mid o)\,P(o \mid l)\,P(l \mid w)\,do
  $$

  - too hard to compute → **step by step**, the most probable $\hat l$, then $\hat o$, then $x$

> [!NOTE]
>
> **Q. Q3: TTS [7 points]**
>
> **The following diagram illustrates a hierarchical structure for controlling variables in a Text-to-Speech (TTS) system. Please answer the questions below.** *(2025 final)*
>
> <img src="assets/lec18-hierarchy.png" alt="Controlled variables from high level (language, dialect, pronunciation: text analysis) through pause, allophone, prosody, speaking style, emphasis (acoustic model) to low level (voice characteristics, speech parameters: vocoding)" style="zoom:28%;" />
>
> **1. (4 points) Choose one feature from the High-level group (e.g., Pronunciation) and one feature from the Low-level group (e.g., Fundamental frequency). Explain why it is appropriate to categorize them as "high" or "low" level in the context of speech synthesis.**
>
> - **Pronunciation**, high level: **linguistic**, decided from the **text** by text analysis, **far** from the waveform.
> - **Fundamental frequency**, low level: **acoustic**, a value for each frame, the **direct input of the vocoder**.
>
> **2. (3 points) The diagram shows "Vocoding" as the final step that processes low-level speech parameters (like fundamental frequency, volume, etc.) to generate the final audio waveform. Answer: why is a separate vocoder model often necessary in modern TTS pipelines?**
>
> 1. The acoustic model predicts **frame-level** features, but a waveform has **many samples per frame**.
> 2. The features contain **no phase** and no fine detail → a vocoder trained on waveforms **adds** them → natural speech.
> 3. Two **simpler** tasks, trained separately, and one vocoder serves several acoustic models.

> [!NOTE]
>
> **Q. 2.3 [2] Short answers using all the given keywords.**
>
> **Explain "Difficulties in building Acoustic model in TTS" using the following keywords: "spectrogram" and "letter-to-sound".** *(2024 final)*
>
> 1. **Letter-to-sound**: the spelling **does not give the pronunciation**, it depends on the word and its context → a wrong phoneme gives a wrong spectrogram.
> 2. **Spectrogram**: a few phonemes become **many frames**, and their **durations are unknown**.

### 4.2 HMM Synthesis

<img src="assets/lec18-hmm-tts.png" alt="HMM-based synthesis: training and synthesis parts" style="zoom:30%;" />

Training learns context-dependent HMMs and durations. Synthesis turns their parameters into a waveform with an excitation generator and a synthesis filter.

<img src="assets/lec18-trajectory.png" alt="Generated trajectory under the HMM states" style="zoom:30%;" />

Grey: mean and spread of each state. The differences make the generated curve move **smoothly** between the states.

### 4.3 WaveNet, Tacotron 2 and FastSpeech 2

<img src="assets/lec18-wavenet.png" alt="Dilated causal convolutions with dilations 1, 2, 4, 8" style="zoom:35%;" />

> [!NOTE]
>
> **Q. Two-tap dilated causal convolutions with dilations 1, 2, 4 and 8: the receptive field of the last output?** *(lecture notes 15–18)*
>
> $$
> \text{receptive field} = 1 + \text{sum of the dilations} = 1 + 1 + 2 + 4 + 8 = \boldsymbol{16} \text{ positions}
> $$
>
> These are the 16 samples before the predicted one.

> [!NOTE]
>
> **Q. 3. Which of the following statements on text-to-speech synthesis (TTS) is incorrect?**
>
> a. Conventional TTS using statistical models has three modules: Front end, Acoustic model, and Waveform generation.
>
> b. The front end has a tokenizer, POS tagger, Letter-to-sound, phrase breaks, and intonation generation modules.
>
> c. The hidden Markov model is used for the acoustic model in the statistical TTS.
>
> **d. The neural TTS systems replace those modules with deep learning models. The Wavenet is an acoustic model that converts character sequences to the spectrogram.** *(2024 final)*
>
> a) ✅
>
> b) ✅
>
> c) ✅
>
> d) ❌: WaveNet is a **vocoder**: acoustic features → **waveform**.

> [!NOTE]
>
> **Q. 1. Which of the following statements on text-to-speech synthesis (TTS) is incorrect?**
>
> a. Conventional TTS using statistical models has three modules: Front end, Acoustic model, and Waveform generation.
>
> b. The front end has a tokenizer, POS tagger, Letter-to-sound, phrase breaks, and intonation generation modules.
>
> c. The hidden Markov model is used for the acoustic model in the statistical TTS.
>
> **d. The neural TTS systems replace those modules with deep learning models. The Wavenet is a front-end processing model that converts word sequences to linguistic features.** *(2025 final)*
>
> a) ✅
>
> b) ✅
>
> c) ✅
>
> d) ❌: WaveNet is a **vocoder**: acoustic features → **waveform**.

<img src="assets/lec18-tacotron2.png" alt="Tacotron 2 architecture with a WaveNet MoL vocoder" style="zoom:30%;" />

Tacotron 2: the previous mel frame is fed back into the decoder, WaveNet is the vocoder.

<img src="assets/lec18-attention.png" alt="Tacotron 2 attention weights, decoder vs encoder time step" style="zoom:22%;" />

Column = decoder step (mel frame), row = character. The bright band moves **through the text in order**.

<img src="assets/lec18-fastspeech2.png" alt="FastSpeech 2 and its variance adaptor" style="zoom:30%;" />

FastSpeech 2: the variance adaptor predicts duration, pitch and energy.

> [!NOTE]
>
> **Q. "good" = /g/ /ʊ/ /d/ with illustrative durations 2, 3 and 1 frames: the length regulator's output?** *(lecture notes 15–18, slide example)*
>
> $$
> T = 2 + 3 + 1 = \boldsymbol{6} \text{ frames}
> $$
>
> | frame | 1 | 2 | 3 | 4 | 5 | 6 |
> |---|---|---|---|---|---|---|
> | phoneme | /g/ | /g/ | /ʊ/ | /ʊ/ | /ʊ/ | /d/ |
> | encoder state | $h_1$ | $h_1$ | $h_2$ | $h_2$ | $h_2$ | $h_3$ |

### 4.4 Faster Vocoders, Diffusion and Flow Matching

- ==**Parallel WaveNet**==: an autoregressive WaveNet teacher trains a ==**flow**== student (inverse autoregressive flow, IAF).
  → The student turns noise into **all samples in parallel**.
- **MelGAN**'s generator: **upsampling** and residual blocks turn the mel spectrogram into a waveform.

> [!NOTE]
>
> **Q. One clean acoustic feature value 2, a sampled noise value −1, at the illustrated noise level the clean feature has coefficient 0.8 and the noise 0.6: the noisy training value?** *(lecture notes 15–18, slide example)*
>
> $$
> x_k = a_k x_0 + b_k\epsilon = 0.8 \times 2 + 0.6 \times (-1) = \boldsymbol{1.0}
> $$

<img src="assets/lec18-ar-diffusion-flow.png" alt="AR, diffusion and flow matching over generation steps" style="zoom:28%;" />

Rows: autoregressive appends frames, diffusion and flow matching update the whole grid in several steps.
