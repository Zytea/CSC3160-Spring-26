# Lec 12–14: Language Models and Machine Translation

## 0. Exam Facts

### 0.1 N-gram Language Models

- ==**Language model**==: computes the **probability of a word sequence** or of the **next word**, by the chain rule.

  $$
  P(w_{1:T}) = \prod_{i=1}^{T} P(w_i \mid w_{1:i-1})
  $$

  - **autoregressive** (N-gram, GPT): predicts the next word from the **left** context
  - **bidirectional** (BERT): predicts a masked word from the **left and right** context
  - used in speech recognition, machine translation, natural language generation
- ==**Markov assumption**==: a word depends only on a **fixed number of preceding words**.
  - ==**N-gram**== model: on the previous $N-1$ words
    $$
    P(w_{1:T}) \approx \prod_{i=1}^{T} P(w_i \mid w_{i-N+1:i-1})
    $$

  - ==**bigram**== model (first-order): on the **previous word** only
    $$
    P(w_{1:T}) \approx \prod_{i=1}^{T} P(w_i \mid w_{i-1})
    $$
    
  - $N$ ↑ → more context, but **sparser** counts
  - works well only if the test text **looks like the training text** 
- ==**MLE**== (maximum-likelihood estimation): count of the word pair, divided by how many words **follow** $v$.

  $$
  P(w \mid v) = \frac{C(v, w)}{C(v)}
  $$

  - count table: row = previous word $v$, column = next word $w$, $C(v)$ = **row total**
  - count inside each sentence only
  - BOS (`<s>`, `<START>`) is given, EOS (`</s>`, `<END>`) is predicted
  - ==**unigram**== probability: the count of $w$ divided by **all words**
- ==**Perplexity**== (PP): the **inverse probability of the test set, normalized by the number of words**.
  $$
  \text{PP} = P(w_{1:T})^{-\frac{1}{T}} = \exp\Big(-\frac{1}{T}\sum_{i=1}^{T}\ln P(w_i \mid w_{1:i-1})\Big) = e^J
  $$
  
  - $J$: the **mean loss** = the average negative log-likelihood (**cross-entropy**), in nats
  - measures the **uncertainty** in predicting the next word
  - better predictions → **lower** perplexity
  - $T$ counts EOS, not BOS
  - a question without BOS and EOS: the sum starts at the **2nd word**, still divided by all $T$ words
  - one zero probability → **infinite** perplexity
  - $\lvert V \rvert$ equally likely words → $\text{PP} = \lvert V \rvert$
  - a corpus: **one** perplexity from the **summed** loss and the total $T$, no average of the sentence perplexities
  - compare only on the **same test data, vocabulary and tokenization**
  - training data → probabilities, **development** data → settings, **test** data → final score
- ==**Smoothing**==: used when some words **don't appear in the corpus**.
  - moves probability from seen to **unseen** N-grams, the total stays 1
  - ==**Laplace**== (add-one) smoothing: assumes every event occurred **once more** than it did

    $$
    P_\text{laplace}(w \mid v) = \frac{C(v, w) + 1}{C(v) + \lvert V \rvert}
    $$

  - add-$k$ smoothing: $+k$ above, $+k\lvert V \rvert$ below
  - $\lvert V \rvert$: as given, else all words that can be predicted: word types + EOS (+ `<UNK>`), not BOS
  - $C(v) = 0$ → every word gets $\frac{1}{\lvert V \rvert}$
  - large $\lvert V \rvert$ → add-one takes **too much** probability from seen words
  - ==**`<UNK>`**==: replaces every word outside a **fixed vocabulary**, in training **before counting**, and in testing
- ==**Backoff**==: combines **$\boldsymbol{N-k}$ gram probabilities to extrapolate the N-gram probability**.
  - the trigram if it was **seen**, otherwise the bigram, otherwise the unigram

    $$
    P_\text{bo}(w \mid u, v) = \begin{cases} P^*(w \mid u, v) & C(u, v, w) > 0\\ \alpha(u, v)\,P_\text{bo}(w \mid v) & \text{otherwise} \end{cases}
    $$

  - $P^*$: **discounted** probability, leaves some probability for unseen words

    $$
    P^*(w \mid u, v) = \frac{C(u, v, w) - d}{C(u, v)} \qquad d\text{: discount per seen word}
    $$

  - $\alpha$: **backoff weight**, shares it out among the unseen words so that the total is 1

    $$
    \alpha(u, v) = \frac{1 - \sum_{\text{seen } w} P^*(w \mid u, v)}{\sum_{\text{unseen } w} P_\text{bo}(w \mid v)}
    $$

- ==**Interpolation**==: **always mixes** the trigram, bigram and unigram, even when the trigram was seen.
$$
  P_\text{int}(w \mid u, v) = \lambda_3 P(w \mid u, v) + \lambda_2 P(w \mid v) + \lambda_1 P(w)
$$

- $\lambda_1 + \lambda_2 + \lambda_3 = 1$, each $\ge 0$, tuned on **development** data

### 0.2 BERT

- ==**BERT**==: the **encoder** of the Transformer, no decoder, a **masked language model**.
  - **bidirectional**: every token sees its left and right context
  - **self-supervised**: trained to predict masked words **without correct labels**
  - input: token + position + **segment** (A or B) embeddings
  - output: one **contextual** vector per token (word2vec: one fixed vector per word)
- ==**Mask**== (masked language modeling): hide some tokens, **predict the originals from both sides**.
  - why: both sides are visible → **unmasked, it would see** the word it must predict
  - select **15%** of the tokens: 80% become `[MASK]`, 10% a random token, 10% stay unchanged
  - loss **only at the selected** positions:

    $$
    J_\text{MLM} = -\sum_{i\,\in\,\text{selected}}\ln P(w_i \mid \text{masked input})
    $$

- ==**Next sentence prediction**==: `[CLS] A [SEP] B [SEP]` → does B **follow** A?
  - yes in 50% of the pairs, else B is a random sentence
  - a binary classifier on the `[CLS]` vector
- ==**Fine-tuning**==: add a new classifier, train it **together with** BERT on labeled data.
  - `[CLS]` vector → one label per **sentence**: sentiment analysis, document classification
  - each token's vector → one label per **token**: slot filling

| | N-gram model | BERT |
|---|---|---|
| **Model** | **counts** of word sequences | **trained** Transformer encoder |
| **Context** | the previous $N-1$ words | the **left and right** context |

### 0.3 Machine Translation and BLEU

- ==**Machine translation**== (MT) of a source sentence $x$ into a target sentence $y$ is difficult:
  1. one word may become a **multi-word phrase**: *apples* → *les pommes*
  2. phrases are **reordered**: *red apples* → *pommes rouges*
  3. the **context** matters: *les* → *the*, but *les pommes* → *apples*
- ==**Interlingua**==: a **language-independent meaning** representation.
- ==**BLEU**==: correct n-gram translations found in the **hypothesis** (= candidate), a **precision**-based metric.

  $$
  \text{BLEU} = \text{BP} \cdot \Big(\prod_{n=1}^{4}p_n\Big)^{\frac{1}{4}} = \text{BP} \cdot \exp\Big(\frac{1}{4}\sum_{n=1}^{4}\ln p_n\Big)
  $$

  1. ==**Modified precision**== $p_n$: each n-gram counts at most as often as in any one **reference** (clipping).

     $$
     p_n = \frac{\sum \min(\text{count in hypothesis},\ \text{count in reference})}{\text{number of n-grams in the hypothesis}}
     $$

  2. ==**Brevity penalty**== (BP): precision favors short translations → punishes a hypothesis $\hat y$ **shorter** than the reference $y^*$.

     $$
     \text{BP} = \begin{cases} 1 & \lvert \hat y \rvert \ge \lvert y^* \rvert\\ \exp\big(1 - \frac{\lvert y^* \rvert}{\lvert \hat y \rvert}\big) & \lvert \hat y \rvert < \lvert y^* \rvert \end{cases}
     $$

     - several references: the length **closest** to $\lvert \hat y \rvert$

  - any $p_n = 0$ → BLEU $= 0$ → sentence BLEU: $+1$ above and below for $n = 2, 3, 4$, not for $p_1$
  - corpus BLEU: clip **per sentence**, then add up all counts and lengths, then one score
  - only measures overlap: a high BLEU **does not prove the same meaning**
- ==**METEOR**==: precision **and recall**, with a fragmentation penalty.
- ==**TER**==: edits (block shifts included) divided by the number of **reference words**, **lower** is better.

### 0.4 Statistical MT

- ==**Statistical MT**==: a **search** for the target word sequence with the **maximum joint probability** or a similar score.
  $$
  \hat y = \arg\max_y P(y \mid x) = \arg\max_y \underbrace{P(x \mid y)}_{\text{adequacy}}\;\underbrace{P(y)}_{\text{fluency}}
  $$
  
  - ==**noisy channel**==: Bayes' rule, $P(x)$ is dropped because it is the same for every $y$
  - **training** estimates the probabilities, **decoding** searches for the best $y$

| | Meaning | Probability | Learned from |
|---|---|---|---|
| ==**Adequacy**== | the translation reflects the **source content** | of the **aligned source and target words**: $P(x \mid y)$ | **parallel** corpora |
| ==**Fluency**== | the translation is **natural** in the target language | **N-gram probability** of the translated sequence: $P(y)$ | **monolingual** target corpora |

- ==**Alignment**== $a_m = j$: source word $m$ is linked to target word $j$.
  
  - $j = 0$: **NULL**, the source word has no counterpart
  - several source words may share one target word
  - **hidden**: a parallel corpus gives sentence pairs, not word links
- ==**IBM models**==: multiply an **alignment** probability $q$ and a **translation** probability $\tau$ for each source word.

  $$
  P(x, A \mid y, M) = \prod_{m=1}^{M} q(a_m \mid m, M, L)\;\tau(x_m \mid y_{a_m})
  $$

  - $M$ source words, $L$ target words
  - ==**IBM Model 1**==: **uniform** prior $q = \frac{1}{L + 1}$ → word order is **ignored**
  - ==**IBM Model 2**==: $q$ is **learned** and depends on the positions
  - the alignment is unknown → sum over all $(L + 1)^M$ alignments (or take only the best one: **Viterbi** approximation)

    $$
    P(x \mid y, M) = \prod_{m=1}^{M}\sum_{j=0}^{L} q(j \mid m, M, L)\;\tau(x_m \mid y_j)
    $$

- ==**EM**== (expectation-maximization): learns $\tau$ **without observed alignments**, the likelihood never decreases.
  1. Start with equal $\tau$ (Model 2: with Model 1's $\tau$).
  2. **E step**: the **posterior** probability of each link (Model 2: each $\tau$ times its $q$).

     $$
     \gamma_m(j) = \frac{\tau(x_m \mid y_j)}{\sum_{j'=0}^{L}\tau(x_m \mid y_{j'})}
     $$

     - the prior $q$ may be uniform, the posterior $\gamma$ **need not be**
  3. Add up $\gamma$ for each word pair → expected counts $C(t, s)$ ($t$: target word, $s$: source word).
  4. **M step**: divide by the target word's total, then repeat from 2.

     $$
     \tau(s \mid t) = \frac{C(t, s)}{\sum_{s'} C(t, s')}
     $$

- ==**Phrase-based MT**==: translates **contiguous spans** ("phrases") of one word or more, instead of single words.
  
  - word by word fails on **idioms**: *prendre un verre* is *have a drink*, not *take a glass*
  - a phrase need not be a syntactic constituent
  - ==**phrase table**==: the phrase pairs with their probabilities, taken from the **word alignments**
- ==**Syntactic MT**==: a ==**synchronous context-free grammar**== builds **both trees at once, with linked nodes** → reorders constituents.
  $$
  \text{NP} \to \langle \text{DT}_1\ \text{JJ}_2\ \text{NN}_3,\ \ \text{DT}_1\ \text{NN}_3\ \text{JJ}_2 \rangle
  $$

### 0.5 Neural MT

- ==**Neural MT**== (NMT): one encoder-decoder network, a language model **conditioned on the source sentence**.

  $$
  P(y \mid x) = \prod_{t=1}^{T} P(y_t \mid y_{<t}, x)
  $$

  - $y_{<t} = y_{1:t-1}$: the target words before $y_t$

| | Statistical MT | Neural MT |
|---|---|---|
| **Training** | translation model and language model separately | one network, **end-to-end** |
| ➕ | needs less data<br>errors are easier to find | **fluent** output<br>**longer context**<br>less manual feature design |
| ➖ | shorter context<br>manual feature design | needs **more data**<br>**hard to debug**<br>may be fluent but incorrect |

- ==**RNN encoder-decoder**==: a combination of **two RNNs**.
  1. **Encoder**: reads the source word by word, starting from $h_0 = \mathbf 0$.

     $$
     h_i = f(\underset{d_h \times d_\text{emb}}{W_{xh}}\,\text{emb}(x_i) + \underset{d_h \times d_h}{W_{hh}}\,h_{i-1} + \underset{d_h}{b_h})
     $$

     - $\text{emb}(x_i)$: embedding of source word $i$, $h_i$: hidden state after words $1$ to $i$
     - $W_{xh}, W_{hh}, b_h$: learned, the same at every step, $f$: activation function
  2. ==**Context vector**==: the encoder's **final state** $h_M$, it becomes the decoder's initial state $z_0$.
  3. **Decoder**: writes the target word by word, with its **own** $W$ and $b$ (unless given as shared), the first input is BOS.

     $$
     z_t = f(W_{xh}\,\text{emb}(y_{t-1}) + W_{hh}\,z_{t-1} + b_h) \qquad o_t = \underset{\lvert V \rvert \times d_h}{W_{hy}}\,z_t + \underset{\lvert V \rvert}{b_y}
     $$

  4. **Softmax**: turns the logits $o_t$ into probabilities over the target vocabulary, each positive, sum 1.

     $$
     P(y_t = k \mid y_{<t}, x) = \frac{\exp(o_{t,k})}{\sum_{k'=1}^{\lvert V \rvert}\exp(o_{t,k'})}
     $$

  5. ==**Autoregressive**==: the **output word** in the current step is the **input word** for the next step, until EOS.
- Encoder and decoder use the **same RNN structure**, the decoder differs in three ways:
  1. its **input** is the target words, shifted by one
  2. its **initial state** is the encoder's final state
  3. it has an **output layer**
- **Training**: minimize the **mean loss** $J$ of the correct words, EOS included.

  $$
  J = -\frac{1}{T}\sum_{t=1}^{T}\ln P(y^*_t \mid y^*_{<t}, x)
  $$

- **Backpropagation**: loss → decoder → $h_M$ → encoder, **updates both**.
- ==**Teacher forcing**==: in training, the decoder's input is the **correct previous word**, not its own prediction.
  - ➕
    - stable, fast training
    - errors don't compound
  - ➖
    - in testing it gets its own predictions: train/test mismatch (==**exposure bias**==)
- ==**Exhaustive search**==: all $\lvert V \rvert^T$ sequences → too many.

| | ==**Greedy decoding**== | ==**Beam search**== |
|---|---|---|
| **Each step** | takes the **single most probable** word | keeps the **$\boldsymbol{B}$ best** partial sequences, by cumulative log probability |
| **Then** | never revises it | extends each of them, keeps the $B$ best again |
| **Stops** | at EOS | each sequence at its own EOS, the others continue |
| ➕ | fastest | recovers from a locally worse word → usually a more probable sentence |
| ➖ | a locally best word may lead to a worse sentence | about $B$ times the computation and memory<br>the best sentence is not guaranteed |

- Beam **score** of a partial sequence = its **cumulative log probability**:

  $$
  \text{score}(y_{1:j}) = \sum_{t=1}^{j}\ln P(y_t \mid y_{<t}, x)
  $$

- Cumulative log probability favors **short** sentences → it may be divided by the length $T$.

**Cons of the RNN encoder-decoder**

1. ==**Bottleneck**==: the whole source is compressed into **one fixed-size vector** → long sentences **lose information**.
2. **Sequential**: $h_i$ needs $h_{i-1}$ → **no parallel** computation.
3. **Long-range dependencies**: information and gradients pass through every step in between → distant words are **hard to link**.

- ==**Attention**==: at **each decoder step**, attends to the source words by the **similarity of the hidden vectors**.
  1. **Score** every encoder state $h_i$ against the decoder state $z_t$: $e_{ti} = g(h_i, z_t)$.
  2. **Softmax** over the source words → weights $\alpha_{ti}$, sum 1.
  3. **Weighted sum** of the encoder states → a **new context vector** $c_t$ for every target word.

     $$
     \alpha_{ti} = \frac{\exp(e_{ti})}{\sum_{i'=1}^{M}\exp(e_{ti'})} \qquad \underset{d_\text{enc}}{c_t} = \sum_{i=1}^{M}\alpha_{ti}h_i
     $$

  4. Concatenate $\underset{d_\text{enc} + d_\text{dec}}{[c_t; z_t]}$ → output layer → next word.
     - the output softmax is over the **target vocabulary**, the attention softmax over the **source positions**
  - **no bottleneck**: the decoder looks at **every source position at every step**
  - the weights resemble a word alignment, **not guaranteed or causal**

| Attention score | $\boldsymbol{e_{ti}}$ | |
|---|---|---|
| ==**Dot product**== | $z_t^\top h_i$ | both states need the **same size** |
| ==**Multiplicative**== (general) | $z_t^\top \underset{d_\text{dec} \times d_\text{enc}}{W} h_i$ | $W$ learned |
| ==**Additive**== | $\underset{d_a}{v^\top} \tanh(\underset{d_a \times d_\text{enc}}{W_1} h_i + \underset{d_a \times d_\text{dec}}{W_2} z_t + \underset{d_a}{b})$ | $v, W_1, W_2, b$ learned |

- ==**Back-translation**==: makes more training data from **monolingual target** text.
  - real target sentence $y$ → reverse model (target to source) → synthetic source $\tilde x$ → train on $(\tilde x, y)$
- ==**Multilingual NMT**==: one model for many language pairs, **shared weights** help **low-resource** pairs.

## 1. N-gram Language Models

### 1.1 Counting and Perplexity

> [!NOTE]
>
> **Q. The mini corpus from the lecture:**
>
> **`<s> I am Sam </s>`**
>
> **`<s> Sam I am </s>`**
>
> **`<s> I do not like green eggs and ham </s>`** *(lecture notes 12–14, slide example)*
>
> **(a) Estimate the bigram probabilities.**
>
> $$
> P(w \mid v) = \frac{C(v, w)}{C(v)}
> $$
>
> Count table: row = previous word $v$, column = next word $w$, each cell ÷ its **row total** $C(v)$.
>
> | $v$ → $w$ | I | am | Sam | do | `</s>` |
> |---|---|---|---|---|---|
> | **`<s>`** | $\frac{2}{3}$ | 0 | $\frac{1}{3}$ | 0 | 0 |
> | **I** | 0 | $\frac{2}{3}$ | 0 | $\frac{1}{3}$ | 0 |
> | **am** | 0 | 0 | $\frac{1}{2}$ | 0 | $\frac{1}{2}$ |
> | **Sam** | $\frac{1}{2}$ | 0 | 0 | 0 | $\frac{1}{2}$ |
>
> - do, not, like, green, eggs, and, ham: one next word each → probability 1
>
> **(b) The probability of the first sentence, given its beginning symbol?**
>
> $$
> \begin{aligned}
> P(w_{1:T}) &\approx \prod_{i=1}^{T} P(w_i \mid w_{i-1})\\
> &= P(\text{I} \mid \langle s \rangle) \cdot P(\text{am} \mid \text{I}) \cdot P(\text{Sam} \mid \text{am}) \cdot P(\langle /s \rangle \mid \text{Sam})\\
> &= \frac{2}{3} \cdot \frac{2}{3} \cdot \frac{1}{2} \cdot \frac{1}{2} = \boldsymbol{\frac{1}{9}}
> \end{aligned}
> $$
>
> **(c) Its perplexity and mean loss?**
>
> $T = 4$ predicted tokens: I, am, Sam, `</s>`, not `<s>`:
>
> $$
> \begin{aligned}
> \text{PP} &= P(w_{1:T})^{-\frac{1}{T}} = \Big(\frac{1}{9}\Big)^{-\frac{1}{4}} = 9^{\frac{1}{4}} \approx \boldsymbol{1.7321}\\
> J &= -\frac{1}{T}\sum_{i=1}^{T}\ln P(w_i \mid w_{i-1}) = -\frac{1}{4}\ln\frac{1}{9} = \frac{\ln 9}{4} \approx \boldsymbol{0.5493} \text{ nats}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Calculate the probability of sentences like "I want English food".**
>
> **Given $\boldsymbol{P(\textbf{i} \mid \langle s \rangle) = 0.25}$, $\boldsymbol{P(\textbf{english} \mid \textbf{want}) = 0.0011}$, $\boldsymbol{P(\textbf{food} \mid \textbf{english}) = 0.5}$, $\boldsymbol{P(\langle /s \rangle \mid \textbf{food}) = 0.68}$, and from the 8-word count tables $\boldsymbol{C(\textbf{i, want}) = 827}$, $\boldsymbol{C(\textbf{i}) = 2533}$.** *(slide question, lecture notes 12–14)*
>
> $$
> \begin{aligned}
> P(\text{want} \mid \text{i}) &= \frac{C(\text{i, want})}{C(\text{i})} = \frac{827}{2533} \approx 0.3265 \approx 0.33\\
> P(w_{1:T}) &\approx \prod_{i=1}^{T} P(w_i \mid w_{i-1})\\
> &= P(\text{i} \mid \langle s \rangle) \cdot P(\text{want} \mid \text{i}) \cdot P(\text{english} \mid \text{want})\\
> &\qquad \cdot P(\text{food} \mid \text{english}) \cdot P(\langle /s \rangle \mid \text{food})\\
> &= 0.25 \times 0.33 \times 0.0011 \times 0.5 \times 0.68 = 0.000030855 \approx \boldsymbol{0.000031}
> \end{aligned}
> $$
>
> - the full row total 2533 is the denominator, not the sum of the 8 visible columns

> [!NOTE]
>
> **Q. One model scores two passages: passage 1 has 2 tokens and a summed loss of $\boldsymbol{2\ln 2}$ nats, passage 2 has 4 tokens and a summed loss of $\boldsymbol{16\ln 2}$ nats.** *(Waterloo CS 489 practice final)*
>
> **(a) Corpus mean loss and perplexity?**
>
> $$
> \begin{aligned}
> J &= \frac{\text{summed loss}}{T} = \frac{2\ln 2 + 16\ln 2}{2 + 4} = 3\ln 2 = \ln 8 \text{ nats}\\
> \text{PP} &= e^J = e^{\ln 8} = \boldsymbol{8}
> \end{aligned}
> $$
>
> **(b) The arithmetic mean of the two passage perplexities?**
>
> $$
> \begin{aligned}
> \text{PP}_1 &= e^{J_1} = e^{\frac{2\ln 2}{2}} = e^{\ln 2} = 2\\
> \text{PP}_2 &= e^{J_2} = e^{\frac{16\ln 2}{4}} = e^{\ln 16} = 16\\
> \frac{\text{PP}_1 + \text{PP}_2}{2} &= \frac{2 + 16}{2} = 9
> \end{aligned}
> $$
>
> **One** perplexity from the **summed** loss and the total $T$, no average of the passage perplexities: (a), not (b).

### 1.2 Smoothing

Other smoothing methods: Good-Turing, Kneser-Ney, Katz backoff, Church-Gale.

> [!NOTE]
>
> **Q. A corpus has 10 word types and no `<UNK>`. The word I is followed by am twice and by do once. With add-one smoothing, the next token is a word or EOS: the complete row of I?** *(lecture notes 12–14)*
>
> $\lvert V \rvert = 10 + 1 = 11$ (EOS in, BOS out), $C(\text{I}) = 2 + 1 = 3$:
>
> $$
> P_\text{laplace}(w \mid \text{I}) = \frac{C(\text{I}, w) + 1}{C(\text{I}) + \lvert V \rvert} = \frac{C(\text{I}, w) + 1}{3 + 11}
> $$
>
> | successor | count | +1 | $P_\text{laplace}$ |
> |---|---|---|---|
> | am | 2 | 3 | $\frac{3}{14}$ (MLE $\frac{2}{3}$) |
> | do | 1 | 2 | $\frac{2}{14}$ (MLE $\frac{1}{3}$) |
> | each of 9 unseen | 0 | 1 | $\frac{1}{14}$ (MLE 0) |
>
> $$
> \frac{3}{14} + \frac{2}{14} + 9 \times \frac{1}{14} = 1
> $$

> [!NOTE]
>
> **Q. 3 [15 marks] Language Modeling**
>
> **Consider the following mini-corpus consisting of three sentences:**
>
> - **"I enjoy reading books."**
> - **"Books are fascinating."**
> - **"Reading books is relaxing."**
>
> **Hint: Capitalization and some special symbols should be ignored. And you can keep the "log" in the result. No beginning symbol and ending symbol here. You must use this formula to calculate the perplexity.**
>
> $$
> \text{Perplexity} = \exp\Big(-\frac{1}{N}\sum_{i=2}^{N}\log P(w_i \mid w_{1:i-1})\Big)
> $$
>
> *(2024 final)*
>
> **a. [1] Calculate the vocabulary size of this mini-corpus.**
>
> {i, enjoy, reading, books, are, fascinating, is, relaxing}: $\lvert V \rvert = \boldsymbol 8$
>
> **b. [2] Calculate the unigram probabilities for all words in the vocabulary.**
>
> The count divided by all 11 words: books $\frac{3}{11}$, reading $\frac{2}{11}$, each other word $\frac{1}{11}$
>
> **c. [2] Create a word-level bigram language model based on this mini-corpus (i.e., list all the bigrams and corresponding counts, e.g., ["a b" 10]).**
>
> Count table, row = previous word $v$, column = next word $w$, empty = 0:
>
> | $v$ → $w$ | i | enjoy | reading | books | are | fascinating | is | relaxing | $C(v)$ |
> |---|---|---|---|---|---|---|---|---|---|
> | **i** | | 1 | | | | | | | 1 |
> | **enjoy** | | | 1 | | | | | | 1 |
> | **reading** | | | | 2 | | | | | 2 |
> | **books** | | | | | 1 | | 1 | | 2 |
> | **are** | | | | | | 1 | | | 1 |
> | **fascinating** | | | | | | | | | 0 |
> | **is** | | | | | | | | 1 | 1 |
> | **relaxing** | | | | | | | | | 0 |
>
> ["i enjoy" 1], ["enjoy reading" 1], ["reading books" 2], ["books are" 1], ["are fascinating" 1], ["books is" 1], ["is relaxing" 1]
>
> **d. [2] Calculate the bigram probabilities for the following word pairs: "enjoy reading", "reading books", "books are", and "reading is".**
>
> $C(v)$ = the **row total** = how many words **follow** $v$: *books* occurs 3 times, but a word follows it only twice.
>
> $$
> \begin{aligned}
> P(w \mid v) &= \frac{C(v, w)}{C(v)}\\[4pt]
> P(\text{reading} \mid \text{enjoy}) &= \frac{1}{1} = \boldsymbol 1\\[4pt]
> P(\text{books} \mid \text{reading}) &= \frac{2}{2} = \boldsymbol 1\\[4pt]
> P(\text{are} \mid \text{books}) &= \frac{1}{2} = \boldsymbol{0.5}\\[4pt]
> P(\text{is} \mid \text{reading}) &= \frac{0}{2} = \boldsymbol 0
> \end{aligned}
> $$
>
> **e. [3] Calculate the perplexity for the following sentence: "I enjoy reading books.".**
>
> The paper's $N$ is the number of words $T$, its $\log$ is $\ln$.
>
> $N = 4$, i enjoy, enjoy reading, reading books: each probability 1:
>
> $$
> \begin{aligned}
> \text{PP} &= \exp\Big(-\frac{1}{N}\sum_{i=2}^{N}\ln P(w_i \mid w_{i-1})\Big)\\
> &= \exp\Big(-\frac{1}{4}(\ln 1 + \ln 1 + \ln 1)\Big) = \boldsymbol 1
> \end{aligned}
> $$
>
> **f. [2] Apply Laplace Smoothing and provide the answers for question e) again.**
>
> $$
> \begin{aligned}
> P_\text{laplace}(w \mid v) &= \frac{C(v, w) + 1}{C(v) + \lvert V \rvert} \qquad \lvert V \rvert = 8\\[4pt]
> P_\text{laplace}(\text{enjoy} \mid \text{i}) &= \frac{1 + 1}{1 + 8} = \frac{2}{9}\\
> P_\text{laplace}(\text{reading} \mid \text{enjoy}) &= \frac{1 + 1}{1 + 8} = \frac{2}{9}\\
> P_\text{laplace}(\text{books} \mid \text{reading}) &= \frac{2 + 1}{2 + 8} = \frac{3}{10}\\
> \text{PP} &= \exp\Big(-\frac{1}{4}\Big(\ln\frac{2}{9} + \ln\frac{2}{9} + \ln\frac{3}{10}\Big)\Big) \approx \boldsymbol{2.87}
> \end{aligned}
> $$
>
> **g. [3] Based on results from question (f), calculate the perplexity for the following sentence: "Reading fascinating books is relaxing."**
>
> $N = 5$. No word follows *fascinating* → $C(\text{fascinating}) = 0$ → every word gets $\frac{1}{8}$.
>
> $$
> \begin{aligned}
> P_\text{laplace}(\text{fascinating} \mid \text{reading}) &= \frac{0 + 1}{2 + 8} = \frac{1}{10}\\
> P_\text{laplace}(\text{books} \mid \text{fascinating}) &= \frac{0 + 1}{0 + 8} = \frac{1}{8}\\
> P_\text{laplace}(\text{is} \mid \text{books}) &= \frac{1 + 1}{2 + 8} = \frac{2}{10}\\
> P_\text{laplace}(\text{relaxing} \mid \text{is}) &= \frac{1 + 1}{1 + 8} = \frac{2}{9}\\
> \text{PP} &= \exp\Big(-\frac{1}{5}\Big(\ln\frac{1}{10} + \ln\frac{1}{8} + \ln\frac{2}{10} + \ln\frac{2}{9}\Big)\Big)\\
> &\approx \boldsymbol{4.48}
> \end{aligned}
> $$
>
> If $C(v)$ counts every occurrence of $v$ instead: d) $P(\text{are} \mid \text{books}) = \frac{1}{3}$, g) $\frac{1}{10}, \frac{1}{9}, \frac{2}{11}, \frac{2}{9}$ → $\text{PP} \approx 4.67$.

### 1.3 Backoff and Interpolation

> [!NOTE]
>
> **Q. The complete next-word counts after "denied the", and the bigram probabilities after "the":**
>
> | next word $w$ | allegations | reports | claims | request | offer | loan |
> |---|---|---|---|---|---|---|
> | $C(\text{denied the}, w)$ | 3 | 2 | 1 | 1 | 0 | 0 |
> | $P(w \mid \text{the})$ | 0.2 | 0.2 | 0.1 | 0.1 | 0.3 | 0.1 |
>
> **Back off from trigram to bigram, discount 0.5 per seen word: $\boldsymbol{\alpha(\textbf{denied the})}$ and the six probabilities?** *(lecture notes 12–14)*
>
> $u$ = denied, $v$ = the, $d = 0.5$, $P_\text{bo}(w \mid v)$ = the given $P(w \mid \text{the})$.
>
> $$
> P_\text{bo}(w \mid u, v) = \begin{cases} P^*(w \mid u, v) & C(u, v, w) > 0\\ \alpha(u, v)\,P_\text{bo}(w \mid v) & \text{otherwise} \end{cases}
> $$
>
> 1. **Seen** words: $C(u, v) = 3 + 2 + 1 + 1 = 7$.
>
>    $$
>    \begin{aligned}
>    P^*(w \mid u, v) &= \frac{C(u, v, w) - d}{C(u, v)} = \frac{C(u, v, w) - 0.5}{7}\\[4pt]
>    \sum_{\text{seen } w} P^*(w \mid u, v) &= \frac{2.5 + 1.5 + 0.5 + 0.5}{7} = \frac{5}{7}
>    \end{aligned}
>    $$
>
> 2. The **unseen** words offer and loan share the rest, $\frac{2}{7}$.
>
>    $$
>    \begin{aligned}
>    \alpha(u, v) &= \frac{1 - \sum_{\text{seen } w} P^*(w \mid u, v)}{\sum_{\text{unseen } w} P_\text{bo}(w \mid v)}\\[4pt]
>    &= \Big(1 - \frac{5}{7}\Big) \mathbin{÷} (0.3 + 0.1) = \frac{2}{7} \mathbin{÷} \frac{2}{5} = \boldsymbol{\frac{5}{7}}
>    \end{aligned}
>    $$
>
> 3. Unseen words: $\alpha(u, v)\,P_\text{bo}(w \mid v) = \frac{5}{7}\,P(w \mid \text{the})$.
>
> | next word $w$ | $C$ | $P_\text{bo}(w \mid \text{denied the})$ |
> |---|---|---|
> | allegations | 3 | $\frac{3 - 0.5}{7} = \frac{5}{14}$ |
> | reports | 2 | $\frac{2 - 0.5}{7} = \frac{3}{14}$ |
> | claims | 1 | $\frac{1 - 0.5}{7} = \frac{1}{14}$ |
> | request | 1 | $\frac{1 - 0.5}{7} = \frac{1}{14}$ |
> | offer | 0 | $\frac{5}{7} \times 0.3 = \frac{3}{14}$ |
> | loan | 0 | $\frac{5}{7} \times 0.1 = \frac{1}{14}$ |
>
> - check: the six probabilities sum to 1
> - a seen word keeps $P^*$ alone, the bigram is not added

> [!NOTE]
>
> **Q. Train a trigram LM on three lines: lowercase, no start or end tokens, no N-gram across lines, no smoothing.**
>
> - **i enjoy reading books**
> - **books are fascinating**
> - **reading books is relaxing**
>
> **For each two-word context in "i enjoy reading fascinating books", predict the next word:**
>
> - **(i) the context's most frequent following word, if it has one (trigram)**
> - **(ii) otherwise the most frequent word following the second context word (bigram backoff)**
> - **(iii) if that word was never followed, the most frequent unigram**
> - **(iv) ties → the alphabetically first word** *(hw3, small corpus)*
>
> | context | trigram | bigram | unigram | next |
> |---|---|---|---|---|
> | i enjoy | reading 1 | | | **reading** |
> | enjoy reading | books 1 | | | **books** |
> | reading fascinating | none | none: fascinating ends its line | books 3 of 11 | **books** |
> | fascinating books | none | are 1 = is 1 → alphabetical | | **are** |
>
> - This rule only ranks the words. For probabilities, $P^*$ and $\alpha$ are needed.

> [!NOTE]
>
> **Q. Interpolate a trigram probability 0, a bigram probability 0.10 and a unigram probability 0.02 with weights 0.6, 0.3, 0.1.** *(lecture notes 12–14)*
>
> $$
> \begin{aligned}
> P_\text{int}(w \mid u, v) &= \lambda_3 P(w \mid u, v) + \lambda_2 P(w \mid v) + \lambda_1 P(w)\\
> &= 0.6 \times 0 + 0.3 \times 0.10 + 0.1 \times 0.02 = \boldsymbol{0.032}
> \end{aligned}
> $$

## 2. BERT

<img src="assets/lec12-bert.png" alt="BERT encoder stack" style="zoom:35%;" />

`[CLS] I love NLP [SEP]` goes in, one vector per position comes out.

<img src="assets/lec12-mlm.png" alt="BERT masked language model" style="zoom:35%;" />

The vector at the masked position goes through a feed-forward layer and a softmax over the vocabulary.

> [!NOTE]
>
> **Q. At a masked position, the softmax gives the original word *improvisation* 10%. What does this position add to the summed MLM loss?** *(lecture notes 15–18)*
>
> $$
> \begin{aligned}
> J_\text{MLM} &= -\sum_{i\,\in\,\text{selected}}\ln P(w_i \mid \text{masked input})\\[4pt]
> \text{this position:}\quad &-\ln P(\text{improvisation} \mid \text{masked input}) = -\ln 0.10 \approx \boldsymbol{2.303} \text{ nats}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. 2.2 [2] Short answers using all the given keywords.**
>
> **Explain "how BERT works" using the following keywords: "Mask" and "Next sentence prediction"** *(2024 final)*
>
> **BERT**: the **encoder** of the Transformer, trained **without correct labels** on two tasks:
>
> 1. **Mask**: hide 15% of the tokens, **predict the originals from both sides**.
> 2. **Next sentence prediction**: `[CLS] A [SEP] B [SEP]` → does B **follow** A?
>
> **Fine-tuning**: add a new classifier, train it **together with** BERT on labeled data.

> [!NOTE]
>
> **Q. Question 5 (N-gram Language Model and BERT (15 points)): Consider a user's typing history (each sentence has start/end tokens ⟨s⟩/⟨/s⟩). We have built a bigram count table. Here the vocabulary size is $\boldsymbol{\lvert V \rvert = 9}$. Laplace smoothing is also known as "add-1" smoothing.**
>
> **Bigram Count Table (all empty cells have 0 value):**
>
> | previous - next | ⟨s⟩ | thank | you | for | your | help | so | much | ⟨/s⟩ |
> |---|---|---|---|---|---|---|---|---|---|
> | ⟨s⟩ | | 3 | 10 | | 9 | | | | |
> | thank | | | 8 | | | | | | |
> | you | | | | 3 | | | 2 | | 3 |
> | for | | | 3 | | 4 | | | | |
> | your | | | | | | 8 | | | |
> | help | | | | | | | | | 2 |
> | so | | | | | | | 1 | 8 | |
> | much | | | | | | 1 | | | 1 |
>
> *(2025 midterm)*
>
> **(a) There is an incoming datapoint "⟨s⟩ thank you for your help ⟨/s⟩." Update the bigram table with the incoming data (you don't need to draw the table on your answer book because we will not score it). Using the updated table, compute:**
>
> - **$\boldsymbol{P(\textbf{for} \mid \textbf{you})}$**
> - **The sentence probability (without smoothing) for P("⟨s⟩ thank you so much ⟨/s⟩.")**
> - **The Laplace-smoothed probability for: $\boldsymbol{P_\textbf{laplace}(\textbf{for} \mid \textbf{you})}$**
>
> The updated table: the six bigrams of the new sentence + 1 (bold), then the row totals $C(v)$:
>
> | previous - next | ⟨s⟩ | thank | you | for | your | help | so | much | ⟨/s⟩ | $C(v)$ |
> |---|---|---|---|---|---|---|---|---|---|---|
> | ⟨s⟩ | | **4** | 10 | | 9 | | | | | 23 |
> | thank | | | **9** | | | | | | | 9 |
> | you | | | | **4** | | | 2 | | 3 | 9 |
> | for | | | 3 | | **5** | | | | | 8 |
> | your | | | | | | **9** | | | | 9 |
> | help | | | | | | | | | **3** | 3 |
> | so | | | | | | | 1 | 8 | | 9 |
> | much | | | | | | 1 | | | 1 | 2 |
>
> $$
> \begin{aligned}
> P(\text{for} \mid \text{you}) &= \frac{C(\text{you, for})}{C(\text{you})} = \frac{4}{9} \approx \boldsymbol{0.444}\\
> P(w_{1:T}) &\approx \prod_{i=1}^{T} P(w_i \mid w_{i-1})\\
> &= P(\text{thank} \mid \langle s \rangle) \cdot P(\text{you} \mid \text{thank}) \cdot P(\text{so} \mid \text{you})\\
> &\qquad \cdot P(\text{much} \mid \text{so}) \cdot P(\langle /s \rangle \mid \text{much})\\
> &= \frac{4}{23} \cdot \frac{9}{9} \cdot \frac{2}{9} \cdot \frac{8}{9} \cdot \frac{1}{2} \approx \boldsymbol{0.0172}\\
> P_\text{laplace}(\text{for} \mid \text{you}) &= \frac{C(\text{you, for}) + 1}{C(\text{you}) + \lvert V \rvert} = \frac{4 + 1}{9 + 9} = \frac{5}{18} \approx \boldsymbol{0.278}
> \end{aligned}
> $$
>
> - $\lvert V \rvert$: as given, 9
>
> **(b) Write down two differences between BERT and our n-gram language model. You will get points as long as your answers are reasonable.**
>
> | | N-gram model | BERT |
> |---|---|---|
> | **Model** | **counts** of word sequences | **trained** Transformer encoder |
> | **Context** | the previous $N-1$ words | the **left and right** context |
>
> **(c) List two natural language processing (NLP) classification tasks that can be done by the BERT model, and briefly explain what each task does. Note: do not answer "text generation" or "AI chatbot" because they are not classification tasks.**
>
> 1. **Sentiment analysis**: one label per **sentence**, positive or negative.
> 2. **Slot filling**: one label per **token**, e.g. *arrive Taipei on November 2nd* → *Taipei*: destination, *November*, *2nd*: time.

> [!NOTE]
>
> **Q. 1. Which of the following statements on statistical N-gram models is incorrect?**
>
> a. Smoothing of the statistical N-gram model is used when some words don't appear in the corpus.
>
> b. N-gram backoff is a method to combine N -k gram probabilities to extrapolate N-gram probability.
>
> c. Statistical bi-gram language model predicts the next word based on a conditional probability of the previous words.
>
> **d. BERT cannot be used as a language model.** *(2024 final)*
>
> a) ✅
>
> b) ✅
>
> c) ✅
>
> d) ❌: BERT is a **masked language model**.

> [!NOTE]
>
> **Q. 1.10 [2] Which statement is incorrect?**
>
> A) The Markov assumption states that the probability of a word depends only on a fixed number of preceding words. The bigram model corresponds to a first-order Markov assumption.
>
> **B) Perplexity is a metric that evaluates how well a language model predicts a sample; the better the predictions, the higher the perplexity. (Equivalently, perplexity is the exponential of the average negative log-likelihood.)**
>
> C) In statistical language modeling, some words may be unseen in the training corpus but appear in the test set; smoothing is applied to handle such cases.
>
> D) A bidirectional language model conditions on both left (previous) and right (future) context to model a target word. *(2025 midterm)*
>
> A) ✅
>
> B) ❌: better predictions → **lower** perplexity.
>
> C) ✅
>
> D) ✅

## 3. Statistical Machine Translation

### 3.1 Translation Quality

<img src="assets/lec13-vauquois.png" alt="Vauquois pyramid" style="zoom:35%;" />

The higher the level (words, syntax, semantics), the less transfer is left. The interlingua at the top needs none.

> [!NOTE]
>
> **Q. Translations of *A Vinay le gusta Python*: which are adequate, which are fluent?** *(slide example)*
>
> | translation | adequate | fluent |
> |---|---|---|
> | To Vinay it like Python | ✅ | ❌ |
> | Vinay debugs memory leaks | ❌ | ✅ |
> | Vinay likes Python | ✅ | ✅ |

### 3.2 BLEU

> [!NOTE]
>
> **Q. Candidate "to to to to", reference "to be or not to be": unigram precision?** *(slide example, lecture notes 12–14)*
>$$
> p_1 = \frac{\min(4 \text{ in the candidate},\ 2 \text{ in the reference})}{4 \text{ unigrams in the candidate}} = \boldsymbol{\frac{2}{4}}
> $$
> 
>- unclipped: $\frac{4}{4} = 1$ for one repeated word

> [!NOTE]
>
> **Q. Reference "Vinay likes programming in Python". Compute $\boldsymbol{p_1, \dots, p_4}$, BP and sentence BLEU-4 (unigrams unsmoothed, add one for orders 2–4) of:**
>
> - **To Vinay it like to program Python**
> - **Vinay likes programming Python**
> - **Vinay likes programming in his pajamas** *(slide exercise, lecture notes 12–14, seminar 3)*
>
> Split on spaces. Words must match exactly: *like* is not *likes*, *program* is not *programming*.
>
> $$
> \begin{gathered}
> p_n = \frac{\sum \min(\text{count in hypothesis},\ \text{count in reference})}{\text{number of n-grams in the hypothesis}} = \frac{\text{clipped}}{\text{total}}\\[4pt]
> n = 2, 3, 4\text{:}\quad p_n = \frac{\text{clipped} + 1}{\text{total} + 1}
> \end{gathered}
> $$
>
> Candidate *Vinay likes programming Python* against the five-token reference:
>
> | $n$ | candidate n-grams | clipped | total | $p_n$ |
> |---|---|---|---|---|
> | 1 | Vinay, likes, programming, Python | 4 | 4 | $\frac{4}{4} = 1$ |
> | 2 | Vinay likes, likes programming, programming Python | 2 | 3 | $\frac{2 + 1}{3 + 1} = \frac{3}{4}$ |
> | 3 | Vinay likes programming, likes programming Python | 1 | 2 | $\frac{1 + 1}{2 + 1} = \frac{2}{3}$ |
> | 4 | Vinay likes programming Python | 0 | 1 | $\frac{0 + 1}{1 + 1} = \frac{1}{2}$ |
>
> $$
> \begin{aligned}
> \lvert \hat y \rvert = 4 &< \lvert y^* \rvert = 5\\
> \text{BP} &= \exp\Big(1 - \frac{\lvert y^* \rvert}{\lvert \hat y \rvert}\Big) = \exp\Big(1 - \frac{5}{4}\Big) = e^{-0.25} \approx 0.7788\\
> \text{BLEU} &= \text{BP} \cdot \Big(\prod_{n=1}^{4}p_n\Big)^{\frac{1}{4}}\\
> &= 0.7788 \times \Big(1 \cdot \frac{3}{4} \cdot \frac{2}{3} \cdot \frac{1}{2}\Big)^{\frac{1}{4}} \approx \boldsymbol{0.5507}
> \end{aligned}
> $$
>
> | candidate | $\lvert \hat y \rvert$ | $p_1, p_2, p_3, p_4$ | BP | BLEU |
> |---|---|---|---|---|
> | To Vinay it like to program Python | 7 | $\frac{2}{7}, \frac{1}{7}, \frac{1}{6}, \frac{1}{5}$ | 1 | **0.1921** |
> | Vinay likes programming Python | 4 | $1, \frac{3}{4}, \frac{2}{3}, \frac{1}{2}$ | 0.7788 | **0.5507** |
> | Vinay likes programming in his pajamas | 6 | $\frac{4}{6}, \frac{4}{6}, \frac{3}{5}, \frac{2}{4}$ | 1 | **0.6043** |
>
> - *Vinay likes programming in his pajamas* has the highest BLEU and the wrong content: a high BLEU **does not prove the same meaning**.

> [!NOTE]
>
> **Q. Q2: Statistical Machine Translation and BLEU Score [12 marks]**
>
> **Consider a very small English-to-French phrase-based SMT system. Given information:**
>
> - **Source sentence (English): the cat is small**
> - **Reference translation (French): le chat est petit**
> - **Candidate 1: le chat est petit**
> - **Candidate 2: le petit chat est petit**
> - **Candidate 3: le chat petit** *(2025 final, seminar 3)*
>
> **(a) (4 marks) Manually compute the modified unigram precision (with clipping) of Candidate 2 with respect to the single reference. Show every step clearly.**
>
> | unigram | in hypothesis | in reference | clipped (min) |
> |---|---|---|---|
> | le | 1 | 1 | 1 |
> | petit | 2 | 1 | 1 |
> | chat | 1 | 1 | 1 |
> | est | 1 | 1 | 1 |
>
> $$
> \begin{aligned}
> p_1 &= \frac{\sum \min(\text{count in hypothesis},\ \text{count in reference})}{\text{number of unigrams in the hypothesis}}\\[4pt]
> &= \frac{1 + 1 + 1 + 1}{1 + 2 + 1 + 1} = \frac{4}{5} = \boldsymbol{0.8}
> \end{aligned}
> $$
>
> **(b) (4 marks) Manually compute the 2-gram precision (with clipping) of Candidate 2 with respect to the same reference.**
>
> | bigram | in hypothesis | in reference | clipped (min) |
> |---|---|---|---|
> | le petit | 1 | 0 | 0 |
> | petit chat | 1 | 0 | 0 |
> | chat est | 1 | 1 | 1 |
> | est petit | 1 | 1 | 1 |
>
> $$
> \begin{aligned}
> p_2 &= \frac{\sum \min(\text{count in hypothesis},\ \text{count in reference})}{\text{number of bigrams in the hypothesis}}\\[4pt]
> &= \frac{0 + 0 + 1 + 1}{1 + 1 + 1 + 1} = \frac{2}{4} = \boldsymbol{0.5}
> \end{aligned}
> $$
>
> **(c) (4 marks) Compute the brevity penalty (BP) for Candidate 2.**
>
> Candidate 2 has $\lvert \hat y \rvert = 5$ words, the reference $\lvert y^* \rvert = 4$. It is not shorter than the reference:
>
> $$
> \lvert \hat y \rvert \ge \lvert y^* \rvert \qquad \text{BP} = \boldsymbol 1
> $$
>
> | candidate | $\lvert \hat y \rvert$ | $p_1$ | $p_2$ | BP |
> |---|---|---|---|---|
> | 1. le chat est petit | 4 | $\frac{4}{4}$ | $\frac{3}{3}$ | 1 |
> | 2. le petit chat est petit | 5 | $\frac{4}{5}$ | $\frac{2}{4}$ | 1 |
> | 3. le chat petit | 3 | $\frac{3}{3}$ | $\frac{1}{2}$ | $e^{1 - \frac{4}{3}} \approx 0.7165$ |

### 3.3 Noisy Channel and Alignments

> [!NOTE]
>
> **Q. Two illustrative candidates: A with $\boldsymbol{P(x \mid y) = 0.02}$, $\boldsymbol{P(y) = 0.04}$; B with $\boldsymbol{P(x \mid y) = 0.06}$, $\boldsymbol{P(y) = 0.01}$. Which does the noisy channel choose?** *(lecture notes 12–14)*
>
> $$
> \begin{aligned}
> \hat y &= \arg\max_y P(x \mid y)\,P(y)\\
> \text{A:}\quad P(x \mid y)\,P(y) &= 0.02 \times 0.04 = \boldsymbol{0.0008}\\
> \text{B:}\quad P(x \mid y)\,P(y) &= 0.06 \times 0.01 = 0.0006
> \end{aligned}
> $$
>
> **A** has the higher product, although B has the higher $P(x \mid y)$.

<img src="assets/lec13-alignment.png" alt="Word alignments with NULL" style="zoom:35%;" />

English source, German target: $a_1 = 3$ links *the* to *das*. The word *just* has no counterpart → $a_4 = 0$.

> [!NOTE]
>
> **Q. IBM Model 1 uses a uniform alignment prior (including NULL), $\boldsymbol{q(a_m \mid m, M, L) = \frac{1}{L + 1}}$. Is this a good assumption?**
>
> **naturalnie dom jest mały ↔ "of course the house is small" vs the same words as "the course small is of house".** *(slide question)*
>
> ❌: **uniform** $q$ → word order is **ignored**: $P(x \mid y)$ is the same for both target sentences.
>
> **IBM Model 2** fixes this: $q$ is **learned** and depends on the positions.

> [!NOTE]
>
> **Q. One-token source *maison*, target *house*, $\boldsymbol{\tau(\textit{maison} \mid \text{NULL}) = 0.2}$, $\boldsymbol{\tau(\textit{maison} \mid \textit{house}) = 0.8}$ (the rest to *la*). Joint, marginal and posterior alignment probabilities under Model 1?** *(lecture notes 12–14)*
>
> $M = 1$ source word, $L = 1$ target word → $a_1 = 0$ (NULL) or $a_1 = 1$ (*house*).
>
> $$
> \begin{aligned}
> \text{Model 1:}\quad q(a_1 \mid 1, M, L) &= \frac{1}{L + 1} = \frac{1}{2}\\[6pt]
> \text{joint:}\quad P(x, A \mid y, M) &= q(a_1 \mid 1, M, L)\;\tau(x_1 \mid y_{a_1})\\[2pt]
> P(x, a_1 = 0 \mid y, M) &= \frac{1}{2} \times 0.2 = \boldsymbol{0.1}\\[2pt]
> P(x, a_1 = 1 \mid y, M) &= \frac{1}{2} \times 0.8 = \boldsymbol{0.4}\\[6pt]
> \text{marginal:}\quad P(x \mid y, M) &= \sum_{j=0}^{L} q(j \mid 1, M, L)\;\tau(x_1 \mid y_j) = 0.1 + 0.4 = \boldsymbol{0.5}\\[6pt]
> \text{posterior:}\quad \gamma_1(j) &= \frac{\tau(x_1 \mid y_j)}{\sum_{j'=0}^{L}\tau(x_1 \mid y_{j'})}\\[2pt]
> \gamma_1(0) &= \frac{0.2}{0.2 + 0.8} = \boldsymbol{0.2} \qquad \gamma_1(1) = \frac{0.8}{0.2 + 0.8} = \boldsymbol{0.8}
> \end{aligned}
> $$
>
> The **Viterbi** approximation takes only the best alignment, 0.4.

> [!NOTE]
>
> **Q. One complete EM iteration: source vocabulary {la, maison}, pairs (maison \| house), (la \| the), (la maison \| the house), initial $\boldsymbol{\tau(\textit{la} \mid \cdot) = \tau(\textit{maison} \mid \cdot) = \frac{1}{2}}$ for NULL, the, house.** *(lecture notes 12–14)*
>
> 1. Start: every $\tau = \frac{1}{2}$.
> 2. **E step**: the posterior probability of each link.
>
>    $$
>    \begin{aligned}
>    \gamma_m(j) &= \frac{\tau(x_m \mid y_j)}{\sum_{j'=0}^{L}\tau(x_m \mid y_{j'})}\\[4pt]
>    \text{pairs 1 and 2 } (L = 1\text{: NULL, 1 word):}\quad \gamma_m(j) &= \frac{0.5}{0.5 + 0.5} = \frac{1}{2}\\[4pt]
>    \text{pair 3 } (L = 2\text{: NULL, the, house):}\quad \gamma_m(j) &= \frac{0.5}{0.5 + 0.5 + 0.5} = \frac{1}{3}
>    \end{aligned}
>    $$
>
> 3. Add up $\gamma$ for each word pair → expected counts $C(t, s)$.
> 4. **M step**: divide by the target word's total.
>
>    $$
>    \tau(s \mid t) = \frac{C(t, s)}{\sum_{s'} C(t, s')}
>    $$
>
> | target $t$ | $C(t, \textit{la})$ | $C(t, \textit{maison})$ | total | new $\tau(\textit{la} \mid t)$ | new $\tau(\textit{maison} \mid t)$ |
> |---|---|---|---|---|---|
> | NULL | $\frac{1}{2} + \frac{1}{3} = \frac{5}{6}$ | $\frac{1}{2} + \frac{1}{3} = \frac{5}{6}$ | $\frac{5}{3}$ | $\frac{5}{6} \mathbin{÷} \frac{5}{3} = \frac{1}{2}$ | $\frac{5}{6} \mathbin{÷} \frac{5}{3} = \frac{1}{2}$ |
> | the | $\frac{1}{2} + \frac{1}{3} = \frac{5}{6}$ | $\frac{1}{3}$ | $\frac{7}{6}$ | $\frac{5}{6} \mathbin{÷} \frac{7}{6} = \frac{5}{7}$ | $\frac{1}{3} \mathbin{÷} \frac{7}{6} = \frac{2}{7}$ |
> | house | $\frac{1}{3}$ | $\frac{1}{2} + \frac{1}{3} = \frac{5}{6}$ | $\frac{7}{6}$ | $\frac{1}{3} \mathbin{÷} \frac{7}{6} = \frac{2}{7}$ | $\frac{5}{6} \mathbin{÷} \frac{7}{6} = \frac{5}{7}$ |
>
> - check: $\frac{5}{3} + \frac{7}{6} + \frac{7}{6} = 4$ source tokens
> - divide by the expected total $\frac{7}{6}$, not by the 2 occurrences of *the*

> [!NOTE]
>
> **Q. 4. Which of the following statements on the statistical machine translation is incorrect?**
>
> a. In statistical machine translation, a translation is defined as a search problem of an optimal word sequence in the target language with maximum joint probability or similar score function.
>
> **b. The BLEU score is a score of correct n-gram translations found in the reference word sequence or, in other words, the recall-based metrics.**
>
> c. The joint probability of the aligned source word and target word is called adequacy, and the N-gram probability of the translated word sequence is called fluency.
>
> d. In IBM model 2, the translation is not based on the translation probability only since the alignment probability is used. *(2024 final)*
>
> a) ✅
>
> b) ❌: BLEU counts the correct n-grams found in the **hypothesis**, a **precision**-based metric.
>
> c) ✅
>
> d) ✅: the **alignment** probability $q$ times the **translation** probability $\tau$.

> [!NOTE]
>
> **Q. 2. Which of the following statements on statistical machine translation is incorrect?**
>
> a. In statistical machine translation, a translation is defined as a search problem of an optimal word sequence in the target language with maximum joint probability or a similar score function.
>
> b. The BLEU score is a score of correct n-gram translations found in the hypothesis word sequence or, in other words, a precision-based metric.
>
> **c. The joint probability of the aligned source word and target word is called fluency, and the N-gram probability of the translated word sequence is called adequacy.**
>
> d. In IBM model 2, the translation is not based on the translation probability only, since the alignment probability is also used. *(2025 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: swapped. **Adequacy**: the aligned source and target words. **Fluency**: the N-gram probability.
>
> d) ✅: the **alignment** probability $q$ times the **translation** probability $\tau$.

### 3.4 Phrases and Syntax

- The word alignments of **both directions** (source to target, target to source) are combined before the phrases are extracted.
- Phrase-based decoding also uses the language model, reordering and length.
- Later IBM models add **fertility**: how many source words one target word generates.

> [!NOTE]
>
> **Q. Generate the sentence pair of "the yellow car" with this synchronous grammar.** *(slide example)*
>$$
> \begin{aligned}
> \text{NP} &\to \langle \text{DT}_1\,\text{JJ}_2\,\text{NN}_3,\ \text{DT}_1\,\text{NN}_3\,\text{JJ}_2 \rangle\\
> \text{DT} &\to \langle \text{the}, \text{la} \rangle \qquad \text{JJ} \to \langle \text{yellow}, \text{jaune} \rangle \qquad \text{NN} \to \langle \text{car}, \text{voiture} \rangle
> \end{aligned}
> $$
> 
>Equal subscripts are **linked nodes**, each pair is expanded together:
> 
>$$
> \begin{aligned}
> \text{NP} &\Rightarrow \langle \text{DT}_1\,\text{JJ}_2\,\text{NN}_3,\ \text{DT}_1\,\text{NN}_3\,\text{JJ}_2 \rangle\\
> &\Rightarrow \langle \text{the}\ \text{JJ}_2\,\text{NN}_3,\ \text{la}\ \text{NN}_3\,\text{JJ}_2 \rangle\\
> &\Rightarrow \langle \text{the yellow}\ \text{NN}_3,\ \text{la}\ \text{NN}_3\ \text{jaune} \rangle\\
> &\Rightarrow \langle \textbf{the yellow car},\ \textbf{la voiture jaune} \rangle
> \end{aligned}
> $$

## 4. Neural Machine Translation

### 4.1 Encoder and Decoder

<img src="assets/lec14-seq2seq.png" alt="RNN encoder-decoder" style="zoom:35%;" />

The decoder's input is the output shifted by one: `<s>` → *hallo*, *hallo* → *wie*, …, *dir* → `</s>`.

> [!NOTE]
>
> **Q. Q6: [15 marks] RNN and Encoder-Decoder Inference Calculation** *(2024 final)*
>
> **a) Encoder-Decoder Model [8 marks]: Consider a simple encoder-decoder model used for machine translation with the input sequence "I like apples."**
>
> **i) [3] Encoder Process: You need to explain how the encoder processes the sequence "I like apples" and generates the context vector $\boldsymbol{h_{enc}}$ using equations and define the variables.**
>
> $x_1, x_2, x_3$ = I, like, apples. The encoder reads them word by word, starting from $h_0 = \mathbf 0$:
>
> $$
> \begin{aligned}
> h_1 &= f(W_{xh}\,\text{emb}(\text{I}) + W_{hh}\,h_0 + b_h)\\
> h_2 &= f(W_{xh}\,\text{emb}(\text{like}) + W_{hh}\,h_1 + b_h)\\
> h_3 &= f(W_{xh}\,\text{emb}(\text{apples}) + W_{hh}\,h_2 + b_h) = \boldsymbol{h_{enc}}
> \end{aligned}
> $$
>
> - $\text{emb}(x_i)$: embedding of source word $i$, $h_i$: hidden state after words $1$ to $i$
> - $W_{xh}, W_{hh}, b_h$: learned, the same at every step, $f$: activation function
> - **context vector** $h_{enc}$: the encoder's **final state**
>
> **ii) [5] Decoder Initialization and Decoding the First Word: The encoder encodes the entire sequence into a context vector, and the decoder uses that context vector to generate the translation. The target sequence is "Ich mag Äpfel.". You need to calculate and explain the process of decoding the first target word "Ich".**
>
> **Hint: You may use simplified formulas to describe the processes.**
>
> 1. The context vector becomes the decoder's **initial state**: $z_0 = h_{enc}$.
> 2. The first **input is BOS** (the decoder has its own weights):
>
>    $$
>    z_1 = f(W_{xh}\,\text{emb}(\text{BOS}) + W_{hh}\,z_0 + b_h) \qquad o_1 = W_{hy}\,z_1 + b_y
>    $$
>
> 3. **Softmax** turns the logits into probabilities over the target vocabulary, each positive, sum 1:
>
>    $$
>    P(y_1 = \text{Ich} \mid x) = \frac{\exp(o_{1,\text{Ich}})}{\sum_{k'=1}^{\lvert V \rvert}\exp(o_{1,k'})}
>    $$
>
> 4. **Greedy decoding** takes the single most probable word, *Ich*.
> 5. **Autoregressive**: *Ich* is the input word for the next step, until EOS.
>
> **b) RNN Inference [7 marks]: Consider the following input sequence: "I like apple". You are tasked with performing inference for a simple Recurrent Neural Network (RNN) using the given sequence.**
>
> - **Input vectors: $\boldsymbol{X_1}$ for "I", $\boldsymbol{X_2}$ for "like", $\boldsymbol{X_3}$ for "apple"; $\boldsymbol{h_0}$: initial hidden state**
> - **$\boldsymbol{W_h}$ (hidden state), $\boldsymbol{W_x}$ (input vector): 3x3 weight matrices; $\boldsymbol{b}$: bias; $\boldsymbol{f}$ = ReLU, $\boldsymbol{\textbf{ReLU}(x) = \max(0, x)}$:**
>
> $$
> \begin{gathered}
> X_1 = \begin{bmatrix} 0\\ 0\\ 1 \end{bmatrix} \quad X_2 = \begin{bmatrix} 0\\ 1\\ 0 \end{bmatrix} \quad X_3 = \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix} \quad h_0 = \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix} \quad b = \begin{bmatrix} 0.1\\ -0.2\\ 0.3 \end{bmatrix}\\[6pt]
> W_h = \begin{bmatrix} 0.5 & 0.1 & -0.3\\ -0.2 & 0.4 & 0.2\\ 0.3 & -0.5 & 0.1 \end{bmatrix} \qquad W_x = \begin{bmatrix} 0.1 & -0.1 & 0.2\\ -0.3 & 0.3 & 0.1\\ 0.2 & 0.1 & -0.1 \end{bmatrix}
> \end{gathered}
> $$
>
> **i) [3] Write a figure to represent the calculation process at each time step for the input sequence "I like apple" using a simple RNN.**
>
> ```text
>          h1            h2            h3
>          ▲             ▲             ▲
> h0 ──► [RNN] ──h1──► [RNN] ──h2──► [RNN]
>          ▲             ▲             ▲
>       X1 "I"       X2 "like"     X3 "apple"
> ```
>
> Every box: $h_t = \text{ReLU}(W_xX_t + W_hh_{t-1} + b)$, the same $W_x, W_h, b$.
>
> **ii) [4] You need to calculate $\boldsymbol{h_t}$ for $\boldsymbol{t = 1}$ and $\boldsymbol{t = 2}$ based on the given input sequence. Provide the hidden state updates for each time step of the calculation and explain the key steps and formulas used in the update process.**
>
> $t = 1$, "I":
>
> $$
> \begin{aligned}
> h_1 &= \text{ReLU}(W_xX_1 + W_hh_0 + b)\\[4pt]
> W_xX_1 &= \begin{bmatrix} 0.1 & -0.1 & 0.2\\ -0.3 & 0.3 & 0.1\\ 0.2 & 0.1 & -0.1 \end{bmatrix}\begin{bmatrix} 0\\ 0\\ 1 \end{bmatrix} = \begin{bmatrix} 0.2\\ 0.1\\ -0.1 \end{bmatrix}\\[6pt]
> h_1 &= \text{ReLU}\left(\begin{bmatrix} 0.2\\ 0.1\\ -0.1 \end{bmatrix} + \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix} + \begin{bmatrix} 0.1\\ -0.2\\ 0.3 \end{bmatrix}\right) = \text{ReLU}\left(\begin{bmatrix} 0.3\\ -0.1\\ 0.2 \end{bmatrix}\right) = \begin{bmatrix} \boldsymbol{0.3}\\ \boldsymbol{0}\\ \boldsymbol{0.2} \end{bmatrix}
> \end{aligned}
> $$
>
> $t = 2$, "like":
>
> $$
> \begin{aligned}
> h_2 &= \text{ReLU}(W_xX_2 + W_hh_1 + b)\\[4pt]
> W_xX_2 &= \begin{bmatrix} 0.1 & -0.1 & 0.2\\ -0.3 & 0.3 & 0.1\\ 0.2 & 0.1 & -0.1 \end{bmatrix}\begin{bmatrix} 0\\ 1\\ 0 \end{bmatrix} = \begin{bmatrix} -0.1\\ 0.3\\ 0.1 \end{bmatrix}\\[6pt]
> W_hh_1 &= \begin{bmatrix} 0.5 & 0.1 & -0.3\\ -0.2 & 0.4 & 0.2\\ 0.3 & -0.5 & 0.1 \end{bmatrix}\begin{bmatrix} 0.3\\ 0\\ 0.2 \end{bmatrix} = \begin{bmatrix} 0.09\\ -0.02\\ 0.11 \end{bmatrix}\\[6pt]
> h_2 &= \text{ReLU}\left(\begin{bmatrix} -0.1\\ 0.3\\ 0.1 \end{bmatrix} + \begin{bmatrix} 0.09\\ -0.02\\ 0.11 \end{bmatrix} + \begin{bmatrix} 0.1\\ -0.2\\ 0.3 \end{bmatrix}\right) = \begin{bmatrix} \boldsymbol{0.09}\\ \boldsymbol{0.08}\\ \boldsymbol{0.51} \end{bmatrix}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Encoder and decoder use the same RNN structure. What are the only differences?** *(seminar 3)*
>
> 1. The decoder's **input** is the target words, shifted by one.
> 2. Its **initial state** is the encoder's final state.
> 3. It has an **output layer**: logits → softmax → probabilities over the target vocabulary.

### 4.2 Training

> [!NOTE]
>
> **Q. What is teacher forcing? Its benefits and its cost?** *(seminar 3)*
>
> In training, the decoder's input is the **correct previous word**, not its own prediction.
>
> - ➕
>   - stable, fast training
>   - errors don't compound
> - ➖
>   - in testing it gets its own predictions: train/test mismatch (**exposure bias**)

> [!NOTE]
>
> **Q. Teacher forcing with the reference "he hit me with a pie": the decoder gives he, hit, me, with, a, pie, EOS the probabilities 0.5, 0.8, 0.4, 0.6, 0.7, 0.9, 0.5.** *(lecture notes 12–14)*
>
> **(a) The decoder's input and target at each step?**
>
> | step $t$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
> |---|---|---|---|---|---|---|---|
> | input | BOS | he | hit | me | with | a | pie |
> | target $y^*_t$ | he | hit | me | with | a | pie | EOS |
>
> - BOS is supplied, so it has no loss term. EOS is the 7th term.
>
> **(b) Sequence probability, summed loss and mean loss?**
>
> $$
> \begin{aligned}
> P(y^* \mid x) &= \prod_{t=1}^{T} P(y^*_t \mid y^*_{<t}, x)\\
> &= 0.5 \times 0.8 \times 0.4 \times 0.6 \times 0.7 \times 0.9 \times 0.5 = \boldsymbol{0.03024}\\
> \text{summed loss} &= -\sum_{t=1}^{T}\ln P(y^*_t \mid y^*_{<t}, x) = -\ln 0.03024 \approx \boldsymbol{3.4986} \text{ nats}\\
> J &= -\frac{1}{T}\sum_{t=1}^{T}\ln P(y^*_t \mid y^*_{<t}, x) = \frac{3.4986}{7} \approx \boldsymbol{0.4998} \text{ nats}
> \end{aligned}
> $$

### 4.3 Greedy Decoding and Beam Search

> [!NOTE]
>
> **Q. The tree shows cumulative log probabilities. Run beam search with beam size $\boldsymbol{B = 2}$: the survivors of each step and the output?** *(lecture notes 12–14, slide example)*
>
> <img src="assets/lec14-beam.png" alt="Beam search tree, beam size 2" style="zoom:35%;" />
>
> | step | candidates | survivors |
> |---|---|---|
> | 1 | he $-0.7$, I $-0.9$ | he, I |
> | 2 | I was $-1.6$, he hit $-1.7$, I got $-1.8$, he struck $-2.9$ | I was, he hit |
> | 3 | he hit me $-2.5$, he hit a $-2.8$, I was hit $-2.9$, I was struck $-3.8$ | he hit me, he hit a |
> | 4 | me with $-3.3$, a pie $-3.4$, me on $-3.5$, a tart $-4.0$ | me with, a pie |
> | 5 | with a $-3.7$, with one $-4.3$, pie with $-4.5$ | with a, with one |
> | 6 | a pie $-4.3$, a tart $-4.6$, one pie $-5.0$, one tart $-5.3$ | a pie, a tart |
>
> Output, by the saved parent pointers: **he hit me with a pie** ($-4.3$)
>
> - Rank all candidates of a step together. In step 3 both survivors extend *he hit*.
> - Step 4 prunes tart, so the drawn branch tart → in is no candidate in step 5.
> - log conditional = child's score − parent's score: he → hit $= -1.7 - (-0.7) = -1.0$
> - EOS has not appeared. All scores shown are for partial sequences.

> [!NOTE]
>
> **Q. Complete A: length 2, log score −1.2; complete B: length 3, score −1.5, EOS counted in both. Winner by raw and by length-normalized score?** *(lecture notes 12–14)*
>
> | | A | B | winner |
> |---|---|---|---|
> | raw: $\text{score}(y_{1:T})$ | $-1.2$ | $-1.5$ | **A** |
> | divided by the length: $\frac{\text{score}(y_{1:T})}{T}$ | $\frac{-1.2}{2} = -0.6$ | $\frac{-1.5}{3} = -0.5$ | **B** |
>
> - Cumulative log probability favors **short** sentences.

> [!NOTE]
>
> **Q. Q5: RNN-based Encoder-Decoder for Translation [17 points]** *(2025 final, seminar 3)*
>
> **Background. The encoder-decoder architecture forms the basis of many sequence-to-sequence (seq2seq) tasks, such as machine translation. The encoder reads a source language sequence (e.g., English) and compresses it into a fixed-size context vector. The decoder then uses this context vector to generate a target language sequence (e.g., French) one token at a time.**
>
> **Model and Parameters. We will use a simple RNN. The core formulas are:**
>
> - **RNN Hidden State Update: $\boldsymbol{h_t = W_{xh}x_t + W_{hh}h_{t-1} + b_h}$**
> - **Output Layer (Logits): $\boldsymbol{o_t = W_{hy}s_t + b_y}$**
>
> **where $\boldsymbol{h_t}$ is the encoder hidden state, $\boldsymbol{s_t}$ is the decoder hidden state, and $\boldsymbol{x_t}$ is the input embedding at time step $\boldsymbol t$. Given Parameters:**
>
> - **Input Sequence: "hello world"**
> - **Embeddings ($\boldsymbol{d_{emb} = 2}$), $\boldsymbol{x_\textbf{BOS}}$ = Begin-of-sequence token for the decoder; Encoder/Decoder RNN Parameters ($\boldsymbol{d_{hidden} = 3}$); Decoder Output Layer Parameters ($\boldsymbol{d_{vocab} = 4}$), Target Vocabulary: {'bonjour', 'le', 'monde', 'salut'}:**
>
> $$
> \begin{gathered}
> x_\text{hello} = \begin{bmatrix} 1.0\\ 0.5 \end{bmatrix} \quad x_\text{world} = \begin{bmatrix} 0.5\\ 1.0 \end{bmatrix} \quad x_\text{BOS} = \begin{bmatrix} 0.0\\ 0.0 \end{bmatrix} \quad h_0 = \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix}\\[6pt]
> W_{xh} = \begin{bmatrix} 2 & 2\\ 4 & 2\\ 6 & 4 \end{bmatrix} \quad W_{hh} = \begin{bmatrix} 1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 1 \end{bmatrix} \quad b_h = \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix}\\[6pt]
> W_{hy} = \begin{bmatrix} 1 & 0 & 1\\ 0 & 1 & 0\\ 1 & 1 & 0\\ 0 & 0 & 1 \end{bmatrix} \quad b_y = \begin{bmatrix} 0\\ 0\\ 0\\ 0 \end{bmatrix}
> \end{gathered}
> $$
>
> **Task: Solve the questions below with detailed derivation steps.**
>
> The paper's $s_t$ is the decoder state $z_t$, its $x_t$ the embedding $\text{emb}(\cdot)$, and its RNN has no activation $f$.
>
> **1. Part A: Encoder Calculation (5 points). Process the entire input sequence ("hello world") through the encoder to produce the final context vector.**
>
> **(a) (2 points) Calculate the encoder hidden state $\boldsymbol{h_1}$ after processing the first word, "hello".**
>
> $$
> \begin{aligned}
> h_1 &= W_{xh}x_\text{hello} + W_{hh}h_0 + b_h\\[4pt]
> W_{xh}x_\text{hello} &= \begin{bmatrix} 2 & 2\\ 4 & 2\\ 6 & 4 \end{bmatrix}\begin{bmatrix} 1.0\\ 0.5 \end{bmatrix} = \begin{bmatrix} 3\\ 5\\ 8 \end{bmatrix}\\[6pt]
> h_1 &= \begin{bmatrix} 3\\ 5\\ 8 \end{bmatrix} + \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix} + \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix} = \begin{bmatrix} \boldsymbol{4}\\ \boldsymbol{5}\\ \boldsymbol{8} \end{bmatrix}
> \end{aligned}
> $$
>
> **(b) (3 points) Calculate the final encoder hidden state $\boldsymbol{h_2}$ after processing the second word, "world". This state, $\boldsymbol{h_2}$, will serve as the context vector for the decoder.**
>
> $W_{hh} = I$ → $W_{hh}h_1 = h_1$.
>
> $$
> \begin{aligned}
> h_2 &= W_{xh}x_\text{world} + W_{hh}h_1 + b_h\\[4pt]
> W_{xh}x_\text{world} &= \begin{bmatrix} 2 & 2\\ 4 & 2\\ 6 & 4 \end{bmatrix}\begin{bmatrix} 0.5\\ 1.0 \end{bmatrix} = \begin{bmatrix} 3\\ 4\\ 7 \end{bmatrix}\\[6pt]
> h_2 &= \begin{bmatrix} 3\\ 4\\ 7 \end{bmatrix} + \begin{bmatrix} 4\\ 5\\ 8 \end{bmatrix} + \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix} = \begin{bmatrix} \boldsymbol{8}\\ \boldsymbol{9}\\ \boldsymbol{15} \end{bmatrix}
> \end{aligned}
> $$
>
> **2. Part B: Decoder Calculation (3 points). Perform the first step of decoding to predict the first word of the translation.**
>
> **(a) (3 points) The decoder's initial hidden state, $\boldsymbol{s_0}$, is the final encoder state, $\boldsymbol{h_2}$. The first input to the decoder is the embedding for the `<BOS>` token, $\boldsymbol{x_\textbf{BOS}}$. Calculate the decoder's first hidden state, $\boldsymbol{s_1}$.**
>
> $$
> s_1 = W_{xh}x_\text{BOS} + W_{hh}s_0 + b_h = \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix} + \begin{bmatrix} 8\\ 9\\ 15 \end{bmatrix} + \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix} = \begin{bmatrix} \boldsymbol{9}\\ \boldsymbol{9}\\ \boldsymbol{15} \end{bmatrix}
> $$
>
> Logits of the first word:
>
> $$
> o_1 = W_{hy}s_1 + b_y = \begin{bmatrix} 1 & 0 & 1\\ 0 & 1 & 0\\ 1 & 1 & 0\\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 9\\ 9\\ 15 \end{bmatrix} + \begin{bmatrix} 0\\ 0\\ 0\\ 0 \end{bmatrix} = \begin{bmatrix} 24\\ 9\\ 18\\ 15 \end{bmatrix}
> $$
>
> The largest is 24, the first word is **bonjour**.
>
> **3. Part C: Conceptual Questions (9 points).**
>
> **(a) (3 points) The fixed-size context vector ($\boldsymbol{h_2}$ in this case) is often described as a bottleneck for this architecture, especially when translating long sentences. Briefly explain why this is a bottleneck.**
>
> The whole source is compressed into **one fixed-size vector** → long sentences **lose information**.
>
> → The decoder sees only $h_2$, never $h_1$ or the source words.
>
> **(b) (6 points) Greedy decoding and beam search are two decoding methods. Explain (1) their difference, and (2) an advantage and a disadvantage of beam search compared with greedy decoding.**
>
> | | Greedy decoding | Beam search |
> |---|---|---|
> | **Each step** | takes the **single most probable** word | keeps the **$\boldsymbol{B}$ best** partial sequences, by cumulative log probability |
> | **Then** | never revises it | extends each of them, keeps the $B$ best again, until EOS |
>
> - ➕ of beam search: recovers from a locally worse word → usually a more probable sentence
> - ➖ of beam search: about $B$ times the computation and memory, the best sentence is not guaranteed
>
> **Seminar 3, the same question with other parameters and two changed parts:**
>
> $$
> W_{xh} = \begin{bmatrix} 2 & 1\\ 4 & 3\\ 6 & 4 \end{bmatrix} \quad W_{hh} = \begin{bmatrix} 1 & 4 & 2\\ 2 & 1 & 8\\ 2 & 6 & 4 \end{bmatrix} \quad b_h = \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix}
> $$
>
> **A(a)**
>
> $$
> \begin{aligned}
> h_1 &= W_{xh}x_\text{hello} + W_{hh}h_0 + b_h\\[4pt]
> W_{xh}x_\text{hello} &= \begin{bmatrix} 2 & 1\\ 4 & 3\\ 6 & 4 \end{bmatrix}\begin{bmatrix} 1.0\\ 0.5 \end{bmatrix} = \begin{bmatrix} 2.5\\ 5.5\\ 8 \end{bmatrix}\\[6pt]
> h_1 &= \begin{bmatrix} 2.5\\ 5.5\\ 8 \end{bmatrix} + \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix} + \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix} = \begin{bmatrix} \boldsymbol{3.5}\\ \boldsymbol{7.5}\\ \boldsymbol{11} \end{bmatrix}
> \end{aligned}
> $$
>
> **A(b)**
>
> $$
> \begin{aligned}
> h_2 &= W_{xh}x_\text{world} + W_{hh}h_1 + b_h\\[4pt]
> W_{xh}x_\text{world} &= \begin{bmatrix} 2 & 1\\ 4 & 3\\ 6 & 4 \end{bmatrix}\begin{bmatrix} 0.5\\ 1.0 \end{bmatrix} = \begin{bmatrix} 2\\ 5\\ 7 \end{bmatrix}\\[6pt]
> W_{hh}h_1 &= \begin{bmatrix} 1 & 4 & 2\\ 2 & 1 & 8\\ 2 & 6 & 4 \end{bmatrix}\begin{bmatrix} 3.5\\ 7.5\\ 11 \end{bmatrix} = \begin{bmatrix} 55.5\\ 102.5\\ 96 \end{bmatrix}\\[6pt]
> h_2 &= \begin{bmatrix} 2\\ 5\\ 7 \end{bmatrix} + \begin{bmatrix} 55.5\\ 102.5\\ 96 \end{bmatrix} + \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix} = \begin{bmatrix} \boldsymbol{58.5}\\ \boldsymbol{109.5}\\ \boldsymbol{106} \end{bmatrix}
> \end{aligned}
> $$
>
> **B(a)**
>
> $$
> \begin{aligned}
> s_1 &= W_{xh}x_\text{BOS} + W_{hh}s_0 + b_h\\[4pt]
> W_{hh}s_0 &= \begin{bmatrix} 1 & 4 & 2\\ 2 & 1 & 8\\ 2 & 6 & 4 \end{bmatrix}\begin{bmatrix} 58.5\\ 109.5\\ 106 \end{bmatrix} = \begin{bmatrix} 708.5\\ 1074.5\\ 1198 \end{bmatrix}\\[6pt]
> s_1 &= \begin{bmatrix} 0\\ 0\\ 0 \end{bmatrix} + \begin{bmatrix} 708.5\\ 1074.5\\ 1198 \end{bmatrix} + \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix} = \begin{bmatrix} \boldsymbol{709.5}\\ \boldsymbol{1076.5}\\ \boldsymbol{1201} \end{bmatrix}
> \end{aligned}
> $$
>
> **B(b) (3 points) Briefly explain how to get the final probability distribution over the vocabulary given some calculated logits $\boldsymbol{o_1}$. No calculation needed in this step.**
>
> **Softmax**: turns the logits into probabilities over the target vocabulary, each positive, sum 1.
>
> $$
> P(y_1 = k \mid x) = \frac{\exp(o_{1,k})}{\sum_{k'=1}^{4}\exp(o_{1,k'})} \qquad k = 1, \dots, 4
> $$
>
> **C(a) (6 points) Explain (1) what is greedy decoding, and (2) what is beam search decoding. (3) An advantage and a disadvantage of beam search compared with greedy decoding.**
>
> The table and ➕ ➖ of part C(b) above.

### 4.4 Attention

<img src="assets/lec14-attention.png" alt="One decoder step with attention" style="zoom:35%;" />

Scores → weights (*il* gets most) → weighted sum → concatenated with the decoder state → *he*.

<img src="assets/lec14-heatmap.png" alt="Attention heatmap" style="zoom:35%;" />

Row = target word, column = source word, bright = large weight. Off-diagonal bright cells show **reordering**: *European Economic Area* ↔ *zone économique européenne*.

> [!NOTE]
>
> **Q. Why attention? Give the cons of the RNN encoder-decoder and what attention does about each.** *(seminar 3)*
>
> | RNN | Attention |
> |---|---|
> | **Bottleneck**: the whole source is compressed into **one fixed-size vector** → long sentences **lose information** | the decoder looks at **every source position at every step** |
> | **Sequential**: $h_i$ needs $h_{i-1}$ → **no parallel** computation | all word pairs in **one matrix product** (self-attention) |
> | **Long-range dependencies**: information and gradients pass through every step in between → distant words are **hard to link** | links any two positions **directly** |

> [!NOTE]
>
> **Q. Three encoder states and the decoder state $\boldsymbol{z_t}$ (illustrative). Dot-product attention weights and context vector?** *(lecture notes 12–14)*
>
> $$
> h_1 = \begin{bmatrix} 1\\ 0 \end{bmatrix} \qquad h_2 = \begin{bmatrix} 0\\ 1 \end{bmatrix} \qquad h_3 = \begin{bmatrix} 1\\ 1 \end{bmatrix} \qquad z_t = \begin{bmatrix} \ln 2\\ \ln 3 \end{bmatrix}
> $$
>
> $$
> \begin{aligned}
> e_{ti} &= z_t^\top h_i\\[4pt]
> \begin{bmatrix} e_{t1} & e_{t2} & e_{t3} \end{bmatrix} &= z_t^\top\begin{bmatrix} h_1 & h_2 & h_3 \end{bmatrix} = \begin{bmatrix} \ln 2 & \ln 3 \end{bmatrix}\begin{bmatrix} 1 & 0 & 1\\ 0 & 1 & 1 \end{bmatrix} = \begin{bmatrix} \ln 2 & \ln 3 & \ln 6 \end{bmatrix}
> \end{aligned}
> $$
>
> $$
> \begin{aligned}
> \alpha_{ti} &= \frac{\exp(e_{ti})}{\sum_{i'=1}^{M}\exp(e_{ti'})} \qquad M = 3\\[4pt]
> \begin{bmatrix} \alpha_{t1} & \alpha_{t2} & \alpha_{t3} \end{bmatrix} &= \frac{1}{2 + 3 + 6}\begin{bmatrix} 2 & 3 & 6 \end{bmatrix} = \begin{bmatrix} \boldsymbol{\dfrac{2}{11}} & \boldsymbol{\dfrac{3}{11}} & \boldsymbol{\dfrac{6}{11}} \end{bmatrix}
> \end{aligned}
> $$
>
> $$
> c_t = \sum_{i=1}^{M}\alpha_{ti}h_i = \frac{2}{11}\begin{bmatrix} 1\\ 0 \end{bmatrix} + \frac{3}{11}\begin{bmatrix} 0\\ 1 \end{bmatrix} + \frac{6}{11}\begin{bmatrix} 1\\ 1 \end{bmatrix} = \begin{bmatrix} \dfrac{8}{11}\\[8pt] \dfrac{9}{11} \end{bmatrix} \approx \begin{bmatrix} \boldsymbol{0.7273}\\ \boldsymbol{0.8182} \end{bmatrix}
> $$

> [!NOTE]
>
> **Q. 5. Which of the following statements on the neural machine translation (NMT) is incorrect?**
>
> a. NMT generally requires more data to train and is hard to debug.
>
> **b. Encoder-decoder MT is a combination of two recurrent neural networks. The encoder's hidden vector preserves all information of the source word sequence equally and is sent to the decoder.**
>
> c. The Attention mechanism attends to words in the source language from the decoder based on the similarity of the hidden vectors.
>
> d. In the decoder, the output word in the current step is used as the input word for the next step. This is called the autoregressive process. *(2024 final)*
>
> a) ✅
>
> b) ❌: **bottleneck**: the whole source is compressed into **one fixed-size vector** → long sentences **lose information**.
>
> c) ✅
>
> d) ✅

> [!NOTE]
>
> **Q. 4. Which of the following statements on neural machine translation (NMT) is incorrect?**
>
> a. NMT generally requires more data to train and is hard to debug.
>
> **b. Encoder-decoder MT is a combination of two recurrent neural networks. The encoder's hidden vector preserves all information of the source word sequence and is sent to the decoder.**
>
> c. The Attention mechanism in an encoder-decoder model attends to words in the source language from different encoder time steps based on the similarity of the hidden vectors.
>
> d. In the decoder, the output word in the current step is used as the input word for the next step. This is called the autoregressive process. *(2025 final)*
>
> a) ✅
>
> b) ❌: **bottleneck**: the whole source is compressed into **one fixed-size vector** → long sentences **lose information**.
>
> c) ✅
>
> d) ✅

### 4.5 Multilingual MT

One model is trained on 103 languages paired with English. Related languages get similar representations, so what it learns on large pairs **transfers** to small ones.
