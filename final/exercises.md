# Exercises: the 2024 and 2025 Finals, the 2025 Midterm, HW3, Seminar 3 and the Waterloo CS 489 Practice Final

Questions and answers in the order of the exam PDFs, Lec 12–23 only.

## Final 2024

### Question 1

#### 1.1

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

#### 1.2

> [!NOTE]
>
> **Q. 2. Which of the following statements on affect states is incorrect?**
>
> a. Sentiments are less intense than emotions
>
> **b. Ekman's, Plutchik's, and valence/Arousal emotions are all discrete values.**
>
> c. NRC and LIWC are lexicons that extract emotional information.
>
> d. Plutchik's wheel of emotion has four opposing pairs of emotions. *(2024 final)*
>
> a) ✅
>
> b) ❌: valence and arousal are **continuous**.
>
> c) ✅
>
> d) ✅

#### 1.3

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

#### 1.4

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

#### 1.5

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

#### 1.6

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

#### 1.7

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

#### 1.8

> [!NOTE]
>
> **Q. 8. Which of the following statements on the chatbot, dialogue systems, and QA is incorrect?**
>
> a. The ELIZA is a chatbot that simulates psychologists. Recently, chatbots have been built using deep neural networks.
>
> **b. The Spoken dialogue system is typically task/goal-oriented. It has ASR, Spoken Language Understanding (SLU), Dialogue State Tracker (DST), Dialogue Policy/Management (DM), Natural Language Generation (NLG), and TTS modules. The dialogue policy/management modules are trained using supervised learning.**
>
> c. In the reading comprehension task, the query and documents/context are the model inputs, and the model outputs are the start/end labels of the answer phrase.
>
> d. Entity linking is a method for extracting the mention by the named entity recognition and finding a link to the documents in the encyclopedia or the Internet. *(2024 final)*
>
> a) ✅
>
> b) ❌: the DM is trained by **reinforcement learning**.
>
> c) ✅
>
> d) ✅

#### 1.9

> [!NOTE]
>
> **Q. 9. Which of the following statements on the LLMs is incorrect?**
>
> a. In In-context learning, the prompt provides one or a few examples in addition to the task prompt.
>
> **b. In Chain-of-thought, COT, the model is fine-tuned using step-by-step derivation information.**
>
> c. In self-consistency prompting, one approach to get multiple answers is to change temperature parameters.
>
> d. Least-to-most prompting is an approach to decomposing complicated problems into small problems and adding those steps to the prompt. *(2024 final)*
>
> a) ✅
>
> b) ❌: CoT is **prompting**, the weights stay fixed.
>
> c) ✅
>
> d) ✅

### Question 2

#### 2.1

> [!NOTE]
>
> **Q. 2.1 [2] Short answers using all the given keywords.**
>
> **Explain "how word2vec is designed and adopted in the downstream tasks" using the following keywords: "distributional hypothesis" and "embedding vectors".** *(2024 final)*
>
> 1. **Distributional hypothesis**: words in **similar contexts** have **similar meanings** → a neural network learns a vector in a **lower dimension** for each word from its **context words**.
> 2. **Embedding vectors** initialize the **first layer** of a downstream model, most useful with **little labeled data**.

#### 2.2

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

#### 2.3

> [!NOTE]
>
> **Q. 2.3 [2] Short answers using all the given keywords.**
>
> **Explain "Difficulties in building Acoustic model in TTS" using the following keywords: "spectrogram" and "letter-to-sound".** *(2024 final)*
>
> 1. **Letter-to-sound**: the spelling **does not give the pronunciation**, it depends on the word and its context → a wrong phoneme gives a wrong spectrogram.
> 2. **Spectrogram**: a few phonemes become **many frames**, and their **durations are unknown**.

#### 2.4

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

#### 2.5

> [!NOTE]
>
> **Q. 2.5 [2] Short answers using all the given keywords.**
>
> **Explain why "LLMs are strong with one example" using the following keywords: "prompt" and "chain of thoughts".** *(2024 final)*
>
> 1. **Prompt**: one example in the prompt shows the **task** and the **answer format**, no gradient update.
> 2. **Chain of thoughts**: the example shows **step-by-step reasoning** → the LLM writes its own steps before the answer.

### Question 3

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

### Question 4

> [!NOTE]
>
> **Q. 4 [12 marks] Markov model and Hidden Markov Model**
>
> **Figure 1 shows a sample HMM for the ice cream task. The two hidden states (H and C) correspond to HOT and COLD weather, and the observations (drawn from the alphabet $\boldsymbol{O = \{1, 2, 3\}}$) correspond to the number of ice creams eaten by Jason on a given day. $\boldsymbol{\pi = [P_C, P_H] = [.3, .7]}$ means initial distribution.**
>
> <img src="../lec/assets/lec17-final24-hmm.png" alt="Figure 1: the ice cream HMM" style="zoom:90%;" />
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

### Question 5

> [!NOTE]
>
> **Q. 5 [14 marks] CBOW**
>
> **The following list contains the conditions of CBOW. Please answer the questions.**
>
> - **Vocabulary Size: $\boldsymbol{V = 11}$**
>   - **Vocabulary: {'and', 'banana', 'durian', 'is', 'juicy', 'pineapple', 'purple', 'raisin', 'smelly', 'sweet', 'yellow'}**
> - **Embedding Dimension: $\boldsymbol{N = 3}$**
> - **Window Size: $\boldsymbol{C = 2}$ (considering two words to the left and two words to the right of the target word)**
> - **Word Index in Sentence: $\boldsymbol{t}$**
> - **One-Hot Encoding of Words: $\boldsymbol{x_t \in \mathbb{R}^V}$.**
>   - **E.g. The vector for 'banana' is $\boldsymbol{x_t = (0, 1, 0, \dots, 0)^\top}$**
> - **Input Embedding Matrix: $\boldsymbol{W \in \mathbb{R}^{V \times N}}$**
>   - **We will consider the following matrix $\boldsymbol{W}$.**
>   $$
>     W^\top = \begin{bmatrix} -1.0 & 1.0 & -3.0 & 2.0 & 0.5 & 2.0 & -1.0 & 1.0 & -1.0 & 0.5 & -1.0\\ -5.0 & 2.0 & -2.0 & -2.0 & 0.25 & 3.0 & 3.0 & 2.0 & -1.0 & -0.75 & 3.0\\ -2.0 & 4.0 & 1.0 & 3.0 & 1.0 & 4.0 & -3.0 & 3.0 & 0.0 & 0.25 & -2.0 \end{bmatrix}
>   $$
>   
>- **Output Embedding Matrix: $\boldsymbol{U \in \mathbb{R}^{N \times V}}$**
>   - **We will consider the following matrix $\boldsymbol{U}$.**
> 
>   $$
>     U = \begin{bmatrix} 0 & 0 & 0 & 0 & 2 & 0 & 0 & 0 & 0 & 3 & 0\\ 0 & 0 & 0 & 0 & -1 & 0 & 0 & 0 & 1 & 2 & 0\\ 0 & 0 & 0 & 0 & 4 & 0 & 0 & 0 & -4 & 4 & 0 \end{bmatrix}
>   $$
> 
>- **Context vector of Words: $\boldsymbol{v_t \in \mathbb{R}^N}$**
>   - **Definition: $\boldsymbol{v_t = W^\top x_t}$**
> - **Word embedding of Words: $\boldsymbol{h_t \in \mathbb{R}^N}$**
>   - **Definition: $\boldsymbol{h_t = \frac{1}{2C}\sum_{w=1}^{C}(v_{t-w} + v_{t+w})}$**
> - **Output Scores and Probability $\boldsymbol{y_{t1}, y_{t2} \in \mathbb{R}^V}$**
>   - **Definition: output score $\boldsymbol{y_{t1} = U^\top h_t}$**
>   - **Definition: output probability $\boldsymbol{y_{t2} = \textbf{Softmax}(y_{t1})}$** *(2024 final)*
> 
>- $v_t = W^\top x_t$: the word's **column of $\boldsymbol{W^\top}$**
> - output vector: its **column of $\boldsymbol{U}$**, non-zero only for juicy, smelly, sweet
> 
>**(a) [4] Calculate the word embedding $\boldsymbol{h_t}$ of words "sweet", "juicy", and "smelly" based on the following three sentences.**
> 
>- **Sentence 1: "raisin is sweet and purple"**
> - **Sentence 2: "pineapple is juicy and yellow"**
> - **Sentence 3: "durian is smelly and yellow"**
> 
>$C = 2$: 2 words each side, $\frac{1}{2C} = \frac{1}{4}$:
> 
>$$
> \begin{aligned}
> h_\text{sweet} &= \frac{1}{4}\left(v_\text{raisin} + v_\text{is} + v_\text{and} + v_\text{purple}\right)\\
> &= \frac{1}{4}\left[(1, 2, 3) + (2, -2, 3)\right.\\
> &\qquad + \left.(-1, -5, -2) + (-1, 3, -3)\right]\\
> &= \frac{1}{4}(1, -2, 1) = (0.25, -0.5, 0.25)\\
> h_\text{juicy} &= \frac{1}{4}\left(v_\text{pineapple} + v_\text{is} + v_\text{and} + v_\text{yellow}\right)\\
> &= \frac{1}{4}\left[(2, 3, 4) + (2, -2, 3)\right.\\
> &\qquad + \left.(-1, -5, -2) + (-1, 3, -2)\right]\\
> &= \frac{1}{4}(2, -1, 3) = (0.5, -0.25, 0.75)\\
> h_\text{smelly} &= \frac{1}{4}\left(v_\text{durian} + v_\text{is} + v_\text{and} + v_\text{yellow}\right)\\
> &= \frac{1}{4}\left[(-3, -2, 1) + (2, -2, 3)\right.\\
> &\qquad + \left.(-1, -5, -2) + (-1, 3, -2)\right]\\
> &= \frac{1}{4}(-3, -6, 0) = (-0.75, -1.5, 0)
> \end{aligned}
> $$
> 
>- juicy's own $v = (0.5, 0.25, 1)$: unused
> 
>**(b) [3] Using the word embedding, compute the distance of "juicy" and "smelly" from "sweet" and then determine which word is more similar to "sweet".**
> 
>- **The distance is determined by the mean of the element-wise absolute value difference.**
> 
>$$
> \begin{aligned}
> \text{dist}(\mathbf a, \mathbf b) &= \frac{1}{3}\sum_{i=1}^{3}\lvert a_i - b_i \rvert\\
> \lvert h_\text{juicy} - h_\text{sweet} \rvert &= (0.25, 0.25, 0.5) \to \text{mean } 0.333\\
> \lvert h_\text{smelly} - h_\text{sweet} \rvert &= (1, 1, 0.25) \to \text{mean } 0.75
> \end{aligned}
> $$
> 
>$0.333 < 0.75$ → ==juicy== is more similar to sweet.
> 
>> contexts differ only in fruit and colour: pineapple $(2, 3, 4)$ near raisin $(1, 2, 3)$, durian $(-3, -2, 1)$ far
> 
>**(c) What is the most probable word that can be placed in {word} in "banana is {word} and yellow"**
> 
>**(c-1) [2] What are the context words for {word}.**
> 
>==banana, is, and, yellow==: 2 words each side
> 
>**(c-2) [3] Compute $\boldsymbol{y_1}$ of the target word.**
> 
>$$
> \begin{aligned}
> h_t &= \frac{1}{4}\left[(1, 2, 4) + (2, -2, 3)\right.\\
> &\qquad + \left.(-1, -5, -2) + (-1, 3, -2)\right]\\
> &= \frac{1}{4}(1, -2, 3) = (0.25, -0.5, 0.75)\\
> y_1[a] &= u_a^\top h_t\\
> & (u_a = \text{column } a \text{ of } U)\\
> y_1[\text{juicy}] &= 2 \times 0.25 + (-1)(-0.5) + 4 \times 0.75 = 4\\
> y_1[\text{smelly}] &= 0 \times 0.25 + 1 \times (-0.5) + (-4) \times 0.75\\
> &= -3.5\\
> y_1[\text{sweet}] &= 3 \times 0.25 + 2 \times (-0.5) + 4 \times 0.75 = 2.75
> \end{aligned}
> $$
> 
>| | and | banana | durian | is | juicy | pineapple | purple | raisin | smelly | sweet | yellow |
> |---|---|---|---|---|---|---|---|---|---|---|---|
> | $y_1$ | 0 | 0 | 0 | 0 | **4** | 0 | 0 | 0 | $-3.5$ | 2.75 | 0 |
> 
>**(c-3) [2] What is the most probable word.**
> 
>- **Hint1: You only need to give the most probable word.**
> - **Hint2: You do not need to compute $\boldsymbol{y_2}$.**
> 
>==juicy==: largest score 4 → largest probability

### Question 6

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

### Question 7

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
> <img src="../lec/assets/lec15-final24-fig4.png" alt="Figure 4: detailed single-head attention for tokens A, B" style="zoom:50%;" />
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
> <img src="../lec/assets/lec15-final24-fig3.png" alt="Figure 3: X → attention 1 → E; E as values and keys, Y as query → attention 2; add Y; Linear → Z" style="zoom:45%;" />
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

## Final 2025

### Question 1

#### 1.1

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

#### 1.2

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

#### 1.3

> [!NOTE]
>
> **Q. 3. Which of the following statements on affect states is incorrect?**
>
> a. Plutchik's wheel of emotion has four opposing pairs of emotions.
>
> **b. Sentiments are more intense than emotions.**
>
> c. Ekman's and Plutchik's emotions are all discrete values.
>
> d. NRC and LIWC are lexicons that extract emotion information. *(2025 final)*
>
> a) ✅
>
> b) ❌: sentiments are **less intense** than emotions.
>
> c) ✅
>
> d) ✅

#### 1.4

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

#### 1.5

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

#### 1.6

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

#### 1.7

> [!NOTE]
>
> **Q. 7. Which of the following statements on chatbots, dialogue systems, and QA is incorrect?**
>
> a. ELIZA is a chatbot that simulates a psychologist. Recently, chatbots have been built using deep neural networks.
>
> **b. In the reading comprehension task, the query and documents/context are the model inputs, and the model outputs are part-of-speech tags for the answer phrase.**
>
> c. Entity linking is a method for extracting a mention via named entity recognition and finding a link to a document in an encyclopedia or on the Internet.
>
> d. Factoid QA is to find an answer to "who," "when," "where," and "what" questions. Non-factoid QA is to find an answer to "how" and "why" questions. *(2025 final)*
>
> a) ✅
>
> b) ❌: the output is the **start and end** of the answer span.
>
> c) ✅
>
> d) ✅

#### 1.8

> [!NOTE]
>
> **Q. 8. Which of the following statements on LLMs is incorrect?**
>
> a. In self-consistency prompting, one approach to get multiple answers is to change the temperature parameter.
>
> b. In Chain-of-Thought (CoT), the model is given a prompt with step-by-step derivation information.
>
> **c. In in-context learning, natural language prompts always improve accuracy regardless of the number of examples in context.**
>
> d. Least-to-most prompting is an approach to decomposing complicated problems into smaller problems and adding those steps to the prompt. *(2025 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: with **many** examples there is **no consistent gain**.
>
> d) ✅

#### 1.9

> [!NOTE]
>
> **Q. 9. Which of the following statements on RLHF is incorrect?**
>
> a. RLHF is a reinforcement learning algorithm with human feedback used in LLM tuning.
>
> b. Step 1 is supervised fine-tuning. Instruction-response pair data will be used for supervised fine-tuning.
>
> **c. Step 2 is reward model training. Human ranking data is used for supervised fine-tuning.**
>
> d. Step 3 is reinforcement learning. To fine-tune the LLM models, various reward-maximizing optimization methods are applied. Proximal policy optimization is popularly used. *(2025 final)*
>
> a) ✅
>
> b) ✅
>
> c) ❌: human rankings train the **reward model**.
>
> d) ✅

#### 1.10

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

### Question 2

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

### Question 3

> [!NOTE]
>
> **Q. Q3: TTS [7 points]**
>
> **The following diagram illustrates a hierarchical structure for controlling variables in a Text-to-Speech (TTS) system. Please answer the questions below.** *(2025 final)*
>
> <img src="../lec/assets/lec18-hierarchy.png" alt="Controlled variables from high level (language, dialect, pronunciation: text analysis) through pause, allophone, prosody, speaking style, emphasis (acoustic model) to low level (voice characteristics, speech parameters: vocoding)" style="zoom:28%;" />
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

### Question 4

> [!NOTE]
>
> **Q. Q4: LLMs [12 points]**
>
> **Answer the following questions based on your understanding of Large Language Models (LLMs), their properties, and their training processes.** *(2025 final)*
>
> **1. (6 points) Two of the most significant properties of modern LLMs are emergent abilities and in-context learning (ICL).**
>
> **(a) (2 points) Define "emergent ability" in the context of LLMs.**
>
> An ability that is **not present in smaller models but present in larger models**, e.g. zero-shot chain of thought.
>
> **(b) (4 points) Explain: how does ICL differ from traditional model "fine-tuning"? Then, provide an example of a user prompt to an LLM, that demonstrates a 1-shot ICL setup for a text sentiment analysis task.**
>
> - **ICL**: a few examples **in the prompt**, no gradient update, the weights stay **fixed**.
> - **Fine-tuning**: a **training corpus**, repeated gradient updates **change** the weights.
>
> ```text
> Classify the sentiment as Positive or Negative.
> "Great food": Positive
> "Cold soup":
> ```
>
> - instruction + **1 labeled example** + the new input
>
> **2. (6 points) After pre-training on a massive corpus of text, a base LLM is still not suitable to act as a helpful and harmless assistant. It must be adapted through stages like Supervised Fine-Tuning (SFT).**
>
> **(a) (3 points) Explain why a pre-trained base model is generally not suitable to be used directly as a chatbot or assistant.**
>
> 1. It only learned to **predict the next token** → it continues the text instead of answering.
> 2. It was never trained to **follow instructions**.
> 3. It is **not aligned with human preferences** → unhelpful, untruthful or harmful answers.
>
> **(b) (3 points) Describe the goal of the SFT stage. To strength your answer, please illustrate what a single data sample in the SFT stage would look like.**
>
> - Goal: the LLM learns to **follow instructions** from **instruction–response pairs**.
> - One sample: **instruction** + input + **output**, the loss counts only the response.
>
> ```json
> {"instruction": "Translate this sentence into French.",
>  "input": "How are you?",
>  "output": "Comment ça va ?"}
> ```

### Question 5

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

### Question 6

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

### Question 7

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

## Midterm 2025

### Question 1

#### 1.10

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

### Question 5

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

## HW3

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

## Seminar 3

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
> **Q. Encoder and decoder use the same RNN structure. What are the only differences?** *(seminar 3)*
>
> 1. The decoder's **input** is the target words, shifted by one.
> 2. Its **initial state** is the encoder's final state.
> 3. It has an **output layer**: logits → softmax → probabilities over the target vocabulary.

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
> **Q. Why attention? Give the cons of the RNN encoder-decoder and what attention does about each.** *(seminar 3)*
>
> | RNN | Attention |
> |---|---|
> | **Bottleneck**: the whole source is compressed into **one fixed-size vector** → long sentences **lose information** | the decoder looks at **every source position at every step** |
> | **Sequential**: $h_i$ needs $h_{i-1}$ → **no parallel** computation | all word pairs in **one matrix product** (self-attention) |
> | **Long-range dependencies**: information and gradients pass through every step in between → distant words are **hard to link** | links any two positions **directly** |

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
> **Q. Collapse the frame paths − B B − O − O K − and a a − b b c − c.** *(lecture notes 15–18, slide example, seminar 3)*
>
> | frame path | 1. merge repeats | 2. remove − |
> |---|---|---|
> | − B B − O − O K − | − B − O − O K − | **B O O K** |
> | a a − b b c − c | a − b c − c | **a b c c** |
>
> - the blank between the two O's (the two c's) keeps both, although the seminar prints "abc"

## Waterloo CS 489 Practice Final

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

> [!NOTE]
>
> **Q. SFT with a response-only loss: a decoder-only model reads U H A B E, the prompt is U H (H = the assistant header), the response is A B E (E = the end token).** *(Waterloo CS 489 practice final)*
>
> **(a) The gold target and loss weight of the predictions made after U, U H, U H A, U H A B?**
>
> | prefix | U | U H | U H A | U H A B |
> |---|---|---|---|---|
> | target | H | A | B | E |
> | weight | 0 | 1 | 1 | 1 |
>
> - the weight follows the **target**: A is predicted at the prompt position H but is a response token
>
> **(b) Their losses are 4, 1, 2, 3 nats. The mean loss per scored token?**
>
> $$
> \begin{aligned}
> J_\text{SFT} &= -\sum_{t\,\in\,\text{response}}\ln \pi(y_t \mid y_{<t},\ \text{instruction})\\
> &= 1 + 2 + 3 = 6 \text{ nats}\\[4pt]
> \text{mean} &= \frac{J_\text{SFT}}{\#\text{response tokens}} = \frac{6}{3} = \boldsymbol{2} \text{ nats}
> \end{aligned}
> $$
>
> > Trap: 2.5 scores the prompt token too, 1.5 divides by all 4 positions.
>
> **(c) Which inputs may the prediction of A attend to?**
>
> **U and H**: the causal mask hides the tokens not yet produced.

> [!NOTE]
>
> **Q. DPO with $\boldsymbol{\beta = 1}$: the policy gives the preferred response $\boldsymbol{y^+}$ probability 0.4 and the dispreferred $\boldsymbol{y^-}$ 0.2; the fixed reference gives both 0.25.** *(Waterloo CS 489 practice final)*
>
> **(a) The margin $\boldsymbol{m = \text{rel}(y^+) - \text{rel}(y^-)}$, the preference probability $\boldsymbol{\sigma(m)}$ and the loss?**
>
> $$
> \begin{aligned}
> \text{rel}(y) &= \ln\frac{\pi(y \mid x)}{\pi_\text{ref}(y \mid x)}\\[4pt]
> m &= \text{rel}(y^+) - \text{rel}(y^-) = \ln\frac{0.4}{0.25} - \ln\frac{0.2}{0.25} = \ln\frac{0.4}{0.2} = \boldsymbol{\ln 2} \approx 0.693\\[4pt]
> \sigma(m) &= \frac{1}{1 + e^{-m}} = \frac{1}{1 + e^{-\ln 2}} = \frac{1}{1 + 0.5} = \boldsymbol{\frac{2}{3}}\\[4pt]
> J_\text{DPO} &= -\ln\sigma(\beta m) = -\ln\frac{2}{3} \approx \boldsymbol{0.405} \text{ nats}
> \end{aligned}
> $$
>
> **(b) Does one training step raise or lower the log probability of $\boldsymbol{y^+}$ relative to $\boldsymbol{y^-}$?**
>
> **Raises** it: gradient descent moves against the derivative, so $m$ grows:
>
> $$
> \frac{\partial J_\text{DPO}}{\partial m} = -\beta\,\sigma(-\beta m) = -\frac{1}{3} < 0
> $$
>
> - policy = reference → $m = 0$, $J_\text{DPO} = \ln 2 \approx 0.693$ nats
