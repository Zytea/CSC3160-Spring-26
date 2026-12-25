# Lec 8–11: Text Processing, Words, Syntax and Embedding

## 0. Exam Facts

### 0.1 Past Papers

| Q1 statement, 2 marks | Asked | Key |
|---|---|---|
| morphemes, affixes, morphology vs syntax, OOV, POS, BPE | 2024 1.9, 2025 1.6, 2026 1(c) | ✅ morphemes: minimal units of linguistic form and meaning, or of grammatical function<br>✅ prefix before, suffix after a root or base<br>✅ derivation may change the POS: happy → happiness<br>✅ morphology's work: syntax more straightforwardly<br>✅ OOV: morpheme structure rules, **to some extent**<br>✅ one word, several POS tags<br>❌ OOV "cannot be dealt with … at all"<br>❌ "only one type of part-of-speech tag"<br>❌ BPE units "**guaranteed to coincide** with morphemes": frequency decides |
| phrase in "The big pretty elephant arrived under the leaking roof." | 2024 1.10, 2025 1.7 | VP: **arrived under the leaking roof**<br>PP: **under the leaking roof** |
| phrase in "I shot an elephant in my pajamas" | 2026 1(f) | NP: **an elephant**<br>PP: **in my pajamas**, ❌ "a verb phrase"<br>VP: **shot an elephant in my pajamas** |
| TF-IDF | 2025 1.8 | ✅ tf: count, or count normalized by the document length<br>✅ $\text{idf} = \log\frac{N}{\text{df}}$, smoothed variants<br>✅ distributional hypothesis: count-based TF-IDF, predictive word2vec<br>❌ "higher weight to the words that frequently appear in any documents" |
| cosine, dot product, PMI, edit distance | 2026 1(b) | ✅ cosine: two nonzero word vectors<br>✅ dot product = cosine for **unit-normalized** vectors<br>✅ PMI: joint vs the product of the marginals<br>✅ edit distance: spellings, unequal lengths too<br>❌ edit distance "directly measures **semantic** similarity" of word2vec vectors: cosine does |
| word2vec, CBOW, skip-gram, SGNS, bag of words | 2024 final 1.7b, 2025 1.9, 2026 1(a) | ✅ word2vec: a word → a continuous low-dimensional vector, from its context words, by a neural network<br>✅ prediction-based, dense, no manual labels<br>✅ input and output embedding matrices $W$, $W'$<br>✅ CBOW: context → centre word<br>✅ SGNS: binary classification, observed vs noise-sampled pairs<br>❌ "in the Skip-gram model, the center word is predicted from its surrounding context": CBOW<br>❌ bag of words as an "**n-hot binary** vector" recording "the **exact number** of occurrences": binary = present or absent |
| CNF, CKY | 2024 final 1.10, 2026 1(d) | ✅ CNF: $A \to B\,C$ or $A \to a$, $S \to \varepsilon$ if $\varepsilon \in L$<br>✅ CKY: bottom-up on CNF, a general CFG converted first<br>✅ non-terminals = categories (NP, VP), phrases nest<br>❌ "can accept any form of context-free grammar": **presumes CNF**<br>❌ CKY "**removes** syntactic ambiguity", "exactly one parse tree": keeps every parse |

### 0.2 Text Processing

- **NLP pipeline**: text → word tokenization → word normalization → (subword tokenization) → POS tagging → constituent parsing → NLP tasks
- **Text normalization** (every NLP task):
  1. tokenize words
  2. normalize word formats
  3. segment sentences
  - **tokens** = running words, **types** = distinct words $= \lvert V \rvert$: "the cat chased the cat" → 5 tokens, 3 types
  - **corpus** = texts by specific writers (dialect, time, place, function) → not neutral → counts depend on it

| problem | example | choice |
|---|---|---|
| punctuation, clitics | already!, can't | split off / keep, ca + n't |
| multiword names | New York, Rock 'n' Roll | one token / split |
| variants | USA / US, CUHK-SZ / CUHK(SZ) | **one normal form** → one type |
| lowercasing | US / us | matches variants, merges distinct words |
| no spaces (Chinese) | 乒乓球拍 / 卖完了 vs 乒乓球 / 拍卖 / 完了 | the **meaning** decides, no unique granularity |
| the period | Mr., Inc., 3.14 | sentence boundary or not |

- **Subword tokenization** (OOV words): a token = any substring (≠ word / character / morpheme)
  - scheme = **token learner** (corpus → vocabulary) + **token segmenter** (text → tokens)
  - SentencePiece = a toolkit (BPE, Unigram), not a third method

| method | learns | encodes new text by |
|---|---|---|
| **BPE** | frequent adjacent-pair merges | the learned **merge order** |
| **WordPiece** | a vocabulary of reusable pieces | **greedy longest match** |
| **Unigram** | piece probabilities | a **high-probability** segmentation |

- **BPE learner**: $V_0$ = the characters + end marker `_`, then $k$ merges:

  $$
  \begin{gathered}
  \text{count}(a, b) = \sum_{w \in \text{corpus}} \text{freq}(w)\,\#_w(a, b) \\
  t_\text{NEW} = t_Lt_R \qquad (t_L, t_R) = \arg\max_{(a, b)} \text{count}(a, b) \\
  \lvert V \rvert = \lvert V_0 \rvert + k
  \end{gathered}
  $$

  1. count adjacent pairs, weighted by word frequency
  2. merge the top pair (tie → the question's rule, e.g. the longest token)
  3. replace left to right without overlap → **recount** → repeat
- **BPE segmenter**: characters + `_` → the learned merges **in learned order**, no recounting (≠ the longest substring): lower → low er_
- **LLM tokenization**:

  $$
  \text{text} \xrightarrow{\text{tokenizer}} \text{token IDs} \xrightarrow{\text{lookup}} \text{embeddings} \to \text{Transformer}
  $$

  - token IDs = indices (no meaning), embeddings = learned vectors
  - tokenizer trained once, then fixed (≠ training the LLM)
  - **byte-level BPE**: $V_0$ = 256 byte values → no `[UNK]`, tokens ≠ characters (猫 = 3 bytes)
  - token count depends on the tokenizer and the language
  - $\lvert V \rvert$ ↑ → embedding parameters ↑, tokens $n$ ↑ → context used ↑, $n^2$ attention pairs
- **LZ78** (zip coding), dictionary built while reading, entry 0 = the empty string:
  1. read the longest known phrase $p$ + the next character $c$
  2. output (entry of $p$, $c$), add $pc$ as a new entry
  3. decode: rebuild the same dictionary from the pairs
- **LZ78 vs BPE** (BPE began as lossless compression: aaabdaaabac, aa → Z):

| | LZ78 | BPE |
|---|---|---|
| new entry | known phrase + one character | two adjacent symbols |
| selection | longest known prefix | most frequent pair |
| processing | one sequential parse | repeated counting and replacement |
| decoding | rebuild the dictionary from the output | saved substitution table |

- **Minimum edit distance** = spelling difference, source $X$ (rows) → target $Y$ (columns):

  $$
  \begin{gathered}
  D(i, 0) = iW_\text{del} \qquad D(0, j) = jW_\text{ins} \\
  D(i, j) = \min\begin{cases} D(i-1, j) + W_\text{del} & \downarrow \text{d} \\
  D(i, j-1) + W_\text{ins} & \rightarrow \text{i} \\
  D(i-1, j-1) + c_{ij} & \searrow \text{s} \end{cases} \\
  c_{ij} = \begin{cases} W_\text{sub} & X_i \ne Y_j \\ 0 & X_i = Y_j \end{cases}
  \end{gathered}
  $$

  - costs $(W_\text{del}, W_\text{ins}, W_\text{sub})$ = the question's: lecture, 2025 $(1, 1, 2)$, 2024 $(2, 2, 3)$, 2026 $(1, 1, \alpha)$
  - $W_\text{sub} < W_\text{del} + W_\text{ins}$ → substitutions win, $=$ → ties, more optimal alignments
  - backtrace from $D(\lvert X \rvert, \lvert Y \rvert)$ through a predecessor giving each value → the alignment (ties → several)
  - alignment rows: source / target / operations, `*` = gap: letter over `*` → d, `*` over letter → i, different → s
  - $O(\lvert X \rvert\,\lvert Y \rvert)$ time

- **Regular expression** = a pattern for a set of strings:
  - matching: scan left to right, alternatives in order, resume after each match (**no overlap**), **case-sensitive**

| pattern | matches | pattern | matches |
|---|---|---|---|
| `.` | any character but newline | `\.` | a literal `.` |
| `[a-f1]` | one character of the set | `[^>]` | one character not in it |
| `?` | 0 or 1 | `{2}`, `{0,25}` | exactly 2, 0 to 25 |
| `*`, `+` | 0+, 1+, **greedy** | `*?`, `+?` | lazy |
| `ab`\|`cd` | either, lowest precedence | `( )` | group |
| `^`, `$`, `\b` | start, end, word edge | `\d`, `\w`, `\s` | digit, word char, space |

### 0.3 Words

- **Word** = the interface of phonology, syntax and semantics, built from morphemes:
  - **morpheme** 语素 = the **minimal unit of linguistic form and meaning** (≠ subword piece / character)
    - the meaning may be a grammatical function: -s, -ed
  - word test: insertion possible between words, not between morphemes (whitespace unreliable: picture frame = 1 word)
  - Chinese: classically 1 character = 1 morpheme, Mandarin mostly compounds
  - OOV / new words: morpheme structure rules → **to some extent** (re- + act + -ive + -ate)

| | syllable | morpheme |
|---|---|---|
| unit of | **sound** (phonology) | **form and meaning** (morphology) |
| structure | (onset) + nucleus + (coda) | root + affixes |
| international | in-ter-na-tion-al: **5** | inter- + nation + -al: **3** |
| cats | **1** | cat + -s: **2** |

- **Morpheme kinds**:
  - **root** = the main meaning, **base** = what an affix attaches to: writers = [[write + -er] + -s], independently = [[in- + [depend + -ent]] + -ly]
  - **affix** by position: prefix (de-pend), suffix (depend-ent), infix (edu-ma-cation), circumfix (both ends)
  - nonconcatenative: umlaut (foot / feet), ablaut (sing / sang / sung), root-and-pattern, infixation
- **Inflection vs derivation**:

| | inflection 屈折 | derivation 派生 |
|---|---|---|
| adds | grammatical information for the sentence | a **new word** (new meaning) |
| part of speech | kept | often changed (unhappy keeps it) |
| English | -s, -'s, -ed, -ing, -en, -er, -est: students, listening | singer, beautiful |

- **Morphology vs syntax**:
  - morphology = structure inside words (irregular), syntax = combinations of words (regular rules)
  - **weirdness of morphology**: what morphology does, syntax can usually do more straightforwardly (dog-s / more than one dog)
- **Parts of speech**:
  - **open** class (content, new words join): nouns (proper, common), main verbs, adjectives, adverbs, interjections
  - **closed** class (function, fixed): determiners, conjunctions, pronouns, auxiliary verbs, prepositions, particles
  - numbers: across both
  - one word, **several POS** (a book / will book) → **POS tagging** = disambiguation, one tag per token

### 0.4 Syntax

- **Constituent** = neighbouring words acting as one unit (nested) → **phrase** = a constituent of > 1 word:
  - tests: 1) substitution by one word (there), 2) movement (In class, he talks), 3) answer to a question
  - parse tree = hierarchy, POS tags = flat
  - syntax = structure between words, morphology = inside words

| phrase | structure | in "The big pretty elephant arrived under the leaking roof." |
|---|---|---|
| NP | (Det) (Adj) N / pronoun | the big pretty elephant |
| PP | P + NP | under the leaking roof |
| VP | V + (NP) (PP) | arrived under the leaking roof |

- **Chomsky hierarchy**:

  $$
  \begin{gathered}
  \text{Type 3 (regular)} \subset \text{Type 2 (context-free)} \\
  \subset \text{Type 1 (context-sensitive)} \subset \text{Type 0}
  \end{gathered}
  $$

  - regex = Type 3
  - $a^nb^n$: Type 2 ✅, Type 3 ❌
  - $a^nb^nc^n$: Type 2 ❌
- **CFG** $G = (\mathcal N, \Sigma, R, S)$: non-terminal set $\mathcal N$ (phrase labels), terminals $\Sigma$ (words), rules $A \to \beta$, start symbol $S$
  - **ε-free**: no $A \to \varepsilon$, else a zero-word span breaks $i < j$
  - removal: nullable $A \Rightarrow^* \varepsilon$ → copy rules with any nullables deleted → drop $A \to \varepsilon$
- **CNF** = CKY's input:

  $$
  A \to B\,C \qquad A \to w \qquad (S \to \varepsilon \text{ if } \varepsilon \in L)
  $$

  - why: every inner node has **2 children**, every word 1 rule → a cell = 2 sub-spans or 1 word
  - any ε-free CFG → a **weakly equivalent** CNF: same strings, other trees, more non-terminals:

| rule | breaks CKY | → CNF |
|---|---|---|
| 1. $A \to w\,B$ | a word fits only a one-word cell | $A \to T\,B$, $T \to w$ |
| 2. $A \to B$, $B \to C\,D \mid w$ | one child fits no case | $A \to C\,D \mid w$ |
| 3. $A \to B\,C\,D$ | a split needs 2 children | $A \to X\,D$, $X \to B\,C$<br>leftmost pair first, any pairing: same strings |

- **CKY**: bottom-up DP chart, CNF only, $0 \le i < j \le n$:

  $$
  \begin{aligned}
  \text{table}[i, j] &= \{A \mid A \Rightarrow^* w_{i+1} \dots w_j\}\\
  \text{table}[j-1, j] &= \{A \mid A \to w_j\}\\
  A \in \text{table}[i, j] &\iff A \to B\,C,\ i < k < j,\\
  &\qquad B \in \text{table}[i, k],\ C \in \text{table}[k, j]
  \end{aligned}
  $$

  1. columns $j = 1, \dots, n$ left to right, each bottom-up (or by span length)
  2. accept $\iff S \in \text{table}[0, n]$
  3. entry $(A, B, C, k)$: **two daughters** $B\,[i, k]$, $C\,[k, j]$ → backpointers → every parse tree, scores → the best parse
  - why DP: ambiguity → top-down backtracking re-parses sub-spans exponentially → memoize by span → $O(n^3)$ time, $O(n^2)$ cells
  - ambiguity **handled, not removed**: every parse kept
  - **structural ambiguity**: > 1 tree (PP attached to the NP / to the VP)

### 0.5 Word Embedding

- **Word meaning**: a **lemma** has several **senses** (bank, play):

| relation | example |
|---|---|
| synonymy | couch / sofa |
| similarity | car / bicycle |
| relatedness | coffee / cup |
| antonymy | hot / cold |
| connotation | fake / replica |

- **Distributional hypothesis**: similar contexts → similar meanings (antonyms too: hot / cold)
  - count-based: **term-document** (word × document), **term-term** (word × context word)
  - predictive: word2vec
- **Word vectors**:
  - dense ➕: fewer weights, generalize, capture synonymy
  - **static** (word2vec: 1 vector per word) / **contextual** (1 vector per occurrence)

| vector | length | entries | similarity |
|---|---|---|---|
| one-hot | $\lvert V \rvert$ | a single 1 | ❌: all orthogonal |
| counts, TF-IDF, PPMI | long ($N$ documents / $\lvert V \rvert$ words) | sparse | ✅ |
| bag of words (a text) | $\lvert V \rvert$ | binary (n-hot: present or absent) or counts | ✅ |
| embedding | short (50–1000) | dense, learned | ✅ |

- **TF-IDF**, term $t$, document $d$, $N$ documents, $\text{df}_t$ = # documents containing $t$:

  $$
  \text{tf-idf}_{t,d} = \text{tf}_{t,d} \times \log_{10}\frac{N}{\text{df}_t}
  $$

  - tf = the question's: raw count / $\frac{\text{count}}{\lvert d \rvert}$ / $\log_{10}(1 + \text{count})$ (slides) / $1 + \log_{10}\text{count}$
  - log tf = sublinear: the 100th occurrence adds little
  - ↑ frequent in the document and rare across documents
  - idf = surprisal $-\log P(t)$, $P(t) \approx \frac{\text{df}_t}{N}$: in every document → 0, in one → $\log N$
  - why idf: the, it, … in every document → uninformative
- **Cosine** and **PMI**:
  $$
  \begin{gathered}
  \cos(\mathbf a, \mathbf b) = \frac{\mathbf a \cdot \mathbf b}{\lVert\mathbf a\rVert\,\lVert\mathbf b\rVert} \\
  \text{PMI}(w, c) = \log_2\frac{P(w, c)}{P(w)\,P(c)} = \log_2\frac{\text{count}(w, c)\,\text{count}(\ast, \ast)}{\text{count}(w)\,\text{count}(c)} \\
  \text{PPMI} = \max(\text{PMI}, 0)
  \end{gathered}
  $$
  
  - dot product ↑ when both are large in the same dimensions → ↑ for long vectors
  - cosine: scale-invariant, +1 / 0 / −1 = same / orthogonal / opposite, counts → $[0, 1]$
  - unit vectors: cosine = dot product
  - PMI > 0: $w$, $c$ co-occur more than if independent
- **word2vec**: predict rather than count, very fast to train:
  - shallow neural network, **self-supervised** (raw text gives the labels)
  - embeddings = the learned weights: rows of $W$ (input vectors), or $v + u$
  - window $C$ words on each side, word order ignored
  - direction (CBOW / skip-gram) ⟂ objective (softmax / negative sampling): any pair combines

| | CBOW | skip-gram |
|---|---|---|
| input | the context words (averaged) | the centre word |
| predicts | the **centre word** | each **context word** |
| ➕ | faster, frequent words | rare words, downstream transfer |

- **Full softmax** (vanilla skip-gram) and **CBOW input**, window $C$ on each side:

  $$
  \begin{gathered}
  \max\sum_{(w, c) \in \text{window pairs}}\log P(c \mid w) \qquad h = W^\top x_w = v_w \\
  P(c \mid w) = \frac{\exp(u_c^\top v_w)}{\sum_{a=1}^{\lvert V \rvert}\exp(u_a^\top v_w)} \\
  h_t = \frac{1}{2C}\sum_{j=1}^{C}(v_{t-j} + v_{t+j}) \qquad \hat w_t = \arg\max_{a \in V} u_a^\top h_t
  \end{gathered}
  $$

  - $v$ = input vector (row of $W$, $\lvert V \rvert \times d_\text{emb}$), $u$ = output vector (column of $U$, $d_\text{emb} \times \lvert V \rvert$)
  - slides, 2025–2026 papers: $U = W'$
- **Skip-gram with negative sampling** (SGNS): binary classifier, observed pair (+) vs $K$ noise words (−) drawn \[ q(c)\propto\operatorname{count}(c)^{3/4} \]:
  $$
  \begin{gathered}
  P(+ \mid w, c) = \sigma(u_c^\top v_w) \\
  P(- \mid w, c) = 1 - P(+ \mid w, c) \\
  J = -\log\sigma(u_c^\top v_w) - \sum_{i=1}^{K}\log\sigma(-u_{n_i}^\top v_w) \\
  \delta_+ = \sigma(u_c^\top v_w) - 1 \qquad \delta_i = \sigma(u_{n_i}^\top v_w) \\
  \nabla_{v_w} = \delta_+u_c + \sum_{i=1}^{K}\delta_iu_{n_i} \\
  \nabla_{u_c} = \delta_+v_w \qquad \nabla_{u_{n_i}} = \delta_iv_w
  \end{gathered}
  $$
  
  - $K$ noise words per positive pair, power $\frac{3}{4}$ flattens the unigram: fewer stop words, more rare words
  - each $\delta = \sigma(\text{score}) - \text{label}$, prediction − truth, scales the partner's vector → neighbours pulled together, noise pushed apart
  - update every vector from the old values: $\theta \leftarrow \theta - \eta\nabla_\theta J$, only $v_w$, $u_c$, $u_{n_i}$ move → row $w$ sums the evidence on $w$
  - cost per pair: $K + 1$ dot products vs $\lvert V \rvert$ (softmax): $K$ samples stand in for the softmax sum
  - probabilities do not sum to 1
  - labels free (self-supervision), noise words may be plausible
  - a pretext task: the classifier is discarded, $W$ kept
- **Analogy**: one relation ≈ one constant offset:
  $$
  v_\text{king} - v_\text{man} + v_\text{woman} \approx v_\text{queen}
  $$
  
- **TF-IDF vs skip-gram**:

| | TF-IDF | skip-gram |
|---|---|---|
| vector | sparse, long ($N$ documents), interpretable | dense, short (50–1000) |
| basis | counts, no training | a network predicts context words |
| ➕ | simple, fast (retrieval, keywords) | similarity, synonymy, analogies, downstream features |

- **word2vec design and downstream use**:
  1. distributional hypothesis → predict the context (CBOW / skip-gram + negative sampling)
  2. self-supervised on raw text → **embedding vectors** (rows of $W$, dense)
  3. downstream: replace one-hot inputs / initialize the first layer (classification, POS, NER, MT), fixed or fine-tuned → little labeled data needed

### 0.6 Question | Method

| Question | Method |
|---|---|
| tokens and types (2024 Q3) | tokens = running words, types = distinct words<br>state the punctuation and case policy |
| tokenization English vs Chinese, word normalization (2024 Q3) | English: spaces + punctuation rules<br>Chinese: segmentation by meaning<br>normalization: one normal form per variant |
| syllables vs morphemes (2024 Q3) | syllables = vowel nuclei: in-ter-na-tion-al = 5<br>morphemes = root + 1 per affix: inter- + nation + -al = 3, categorized = [category + -ize] + -ed = 3 |
| inflection or derivation | new word or POS change → derivation<br>grammatical information → inflection |
| BPE merges (2024 Q4, HW2) | count pairs × word frequency → merge the top pair (tie → longest) → recount<br>rows: merge, pair → token, frequency, vocabulary<br>$\lvert V \rvert = \lvert V_0 \rvert + k$<br>longest tokens = chains of top merges (in → ing → ing_): frequent endings<br>$k$ ↑ → frequent words = 1 token, shorter sequences, merge counts ↓ |
| BPE encoding of a new word | characters + `_` → the learned merges in learned order |
| LZ78 encoding / decoding | longest known phrase + next character → (entry, character) + a new entry<br>decode: rebuild the dictionary pair by pair |
| edit distance, path, alignment (2024 Q5, 2025 Q3, 2026 Q4) | borders $iW_\text{del}$, $jW_\text{ins}$ → fill row by row → $D(\lvert X \rvert, \lvert Y \rvert)$<br>backtrace → alignment rows $X$ / $Y$ / operations (d, i, s)<br>$W_\text{sub}$ ↑ → distance ↑, $W_\text{sub} = W_\text{del} + W_\text{ins}$ → more optimal alignments |
| regex: shortest pattern, matched strings (2024 Q6) | shortest: one class of exactly the wanted characters + `+` (`[a-f1v-z]+`)<br>extraction: escape literals (`\.`), class + `+`, `( )` around the target<br>matches: mark each left to right, resume after it (`[1-9]{2}` on 1997-05 → 19, 97) |
| phrase type, constituency | NP / PP / VP by the head<br>tests: substitution, movement, question |
| CFG, ε-free, CNF, conversion (seminar 2) | ε-free: no zero-word span, CNF: 2 children per inner node<br>1. terminals → $T \to w$, 2. units → shortcut, 3. binarize, leftmost pair first |
| CKY chart and trees (2024 Q7, 2025 Q4, 2026 Q5) | lexical cells → spans of length $2, 3, \dots, n$ → $S \in \text{table}[0, n]$<br>one tree per backpointer path, > 1 tree = structural ambiguity<br>why CKY (seminar 2): ambiguity → memoize by span, every parse kept |
| TF-IDF (2025 Q6a, 2026 Q6a) | $\text{df}_t$ → $\log_{10}\frac{N}{\text{df}_t}$ → × tf (the question's definition)<br>why (seminar 2): evidence × specificity, idf = surprisal: stop words → 0 |
| cosine, PPMI | $\cos = \frac{\mathbf a \cdot \mathbf b}{\lVert\mathbf a\rVert\,\lVert\mathbf b\rVert}$<br>counts directly: $\max(\log_2\frac{\text{count}(w, c)\,\text{count}(\ast, \ast)}{\text{count}(w)\,\text{count}(c)}, 0)$ |
| skip-gram context and softmax (2025 Q6b, 2026 Q6b) | pairs (centre, each word within $C$) → scores $u_a^\top v_w$ → softmax over $V$<br>$e^s \approx 1 + s$ when the question allows<br>why (seminar 2): predicting the context makes the input vectors the embeddings |
| CBOW embedding and prediction (2024 final Q5) | $v = W^\top x$ per context word → $h_t$ = mean of the $2C$ vectors (centre unused)<br>scores $U^\top h_t$ → the largest = the predicted word (no softmax needed)<br>distance = the question's: mean $\lvert h_i - h'_i \rvert$, smaller = closer |
| negative sampling, training pairs (seminar 2) | binary classifier on pairs, discarded, rows of $W$ kept<br>word $t$ of $T$: $m_t = \min(t - 1, C) + \min(T - t, C)$ positives, $K$ noise words each |
| SGNS update (seminar 2) | $\delta_+ = \sigma(u_c^\top v_w) - 1$, $\delta_i = \sigma(u_{n_i}^\top v_w)$ → gradients from the old vectors → $\theta - \eta\nabla_\theta J$ |
| vanilla skip-gram vs SGNS (2026 Q6c) | the table: objective, cost, output |
| TF-IDF vs skip-gram (2025 Q6c) | the comparison table: vector, basis, ➕ |
| word2vec design (2024 final Q2.1) | the 3-step chain above |
| similarity, analogy, Jaccard (HW3) | `most_similar`: top cosines, inputs excluded, analogy = offset<br>`n_similarity`: cos of the mean vectors<br>$J = \frac{\lvert \cap \rvert}{\lvert \cup \rvert}$ on exact tokens |

## 1. Text Normalization

- ==**Text normalization**==: text → a standard form, before any NLP task
- ==**Corpus**==: a collection of texts by specific speakers or writers (dialect, time, place, function)
- ==**Token**== = one occurrence in running text, ==**type**== = a distinct item (vocabulary $V$)

> [!NOTE]
>
> **Q. How many words in a sentence?**
>
> **they lay back on the San Francisco grass and looked at the stars and their**
>
> **How many?** *(slide question)*
>
> $$
> \#\text{tokens} = \boldsymbol{15} \qquad \#\text{types} = 15 - 2 = \boldsymbol{13}
> $$
>
> - the, and: twice each → one type each
> - punctuation counted: each mark +1 token, each new mark +1 type

- ==**Word normalization**==: variants → **one normal form** (USA, US → USA)
- ==**Word segmentation**==: no spaces (Chinese) → boundaries from the meaning

> [!NOTE]
>
> **Q. Many languages (e.g. Chinese) don't use spaces to separate words. How do we decide where the token boundaries should be?** *(slide question)*
>
> By **linguistic decisions**:
>
> 1. **meaning, from the context**: 乒乓球拍 / 卖完了 or 乒乓球 / 拍卖 / 完了
> 2. **a granularity standard**: 姚明进入总决赛 has 3 dictionary segmentations, **no unique answer**
> 3. **subword tokenization (BPE)**: the corpus decides, frequent strings become tokens

## 2. Subword Tokenization and BPE

- ==**OOV**== (out-of-vocabulary) words: names, variants, new words → no word list holds them all
  → ==**subword**== pieces, reused across words
- ==**BPE**==: repeatedly merges the most frequent adjacent pair
  - learner: corpus → merge list
  - segmenter: new word → the merges in learned order

> [!NOTE]
>
> **Q. 4 [16 marks] Byte-Pair Encoding (BPE)**
>
> **Given the following strings and their frequencies in Table 1 and 2 (the first column represents the frequency of each string). Apply the BPE algorithm to create a vocabulary.**
>
> **Note: Use underscores "_" to denote word boundaries, and follow the process similar to the example from the lecture slides to identify the most frequent token pairs in each step.** *(2024 midterm)*
>
> Count of a pair = Σ frequencies of the strings holding it → a pair in 1 string ≤ that string's frequency → only pairs shared by ≥ 2 strings need summing.
>
> **a) [6] Merge the tokens in Table 1 step-by-step for 1 merge. Show the following (Choose the longest token if there are multiple candidates for merging):**
>
> - **The pair of tokens that are merged.**
> - **The updated vocabulary after the merge.**
> - **The frequency of the merged token.**
>
> **Table 1**
>
> | Frequency | String |
> |---|---|
> | 1 | bat_ |
> | 2 | rat_ |
> | 1 | cater_ |
>
> Shared: **a t 1 + 2 + 1 = 4**, t _ 1 + 2 = 3; 1-string pairs ≤ 2 → **a + t → at**, frequency **4**, vocabulary {_, a, b, c, e, r, t, **at**}
>
> **b) [10] Merge the tokens in Table 2 step-by-step for 5 merges, and at each step, show the following (Choose the longest token if there are multiple candidates for merging):**
>
> - **The pair of tokens that are merged.**
> - **The updated vocabulary after the merge.**
> - **The frequency of the merged token.**
>
> **Table 2**
>
> | Frequency | String |
> |---|---|
> | 4 | cat_ |
> | 3 | cattle_ |
> | 2 | capture_ |
> | 2 | act_ |
> | 1 | acid_ |
>
> | # | Shared pairs | 1-string pairs | Merge (frequency) | Vocabulary |
> |---|---|---|---|---|
> | 1 | **c a 4 + 3 + 2 = 9**, a t 7, t _ 6, e _ 5, a c 3 | ≤ 3 | c + a → **ca** (9) | $V_0$ = {_, a, c, d, e, i, l, p, r, t, u} + ca |
> | 2 | **ca t 4 + 3 = 7**, t _ 6, e _ 5, a c 3 | ≤ 3 | ca + t → **cat** (7) | + cat |
> | 3 | **e _ 3 + 2 = 5**, a c 3 | cat _ 4 | e + _ → **e_** (5) | + e_ |
> | 4 | a c 3 | **cat _ 4** | cat + _ → **cat_** (4) | + cat_ |
> | 5 | **a c 3** | **cat t, t l, l e_ 3** | tie → longest: cat + t → **catt** (3) | + catt (16) |

> [!NOTE]
>
> **Q. BPE on the text "aaabdaaababc aa", $\boldsymbol{k = 2}$, expected "{aa}{ab}d{aa}{ab}{ab}c {aa}"** *(HW2)*
>
> a a 5, aaa holding it twice → {aa}, then a b 3 → {ab}

> [!NOTE]
>
> **Q. A corpus has these words with their frequencies:**
>
> **`("hug", 10), ("pug", 5), ("pun", 12), ("bun", 4), ("hugs", 5)`**
>
> **Base vocabulary: `["b", "g", "h", "n", "p", "s", "u"]`**
>
> **The first three merge rules learned:**
>
> - **`("u", "g") -> "ug"`**
> - **`("u", "n") -> "un"`**
> - **`("h", "ug") -> "hug"`**
>
> **The corpus after them: `("hug", 10), ("p" "ug", 5), ("p" "un", 12), ("b" "un", 4), ("hug" "s", 5)`** *(Hugging Face LLM Course, ch. 6.5)*
>
> No end-of-word marker `_` in this corpus.
>
> **(a) What do you think the next merge rule will be?**
>
> - counts: **p + un 12**, p + ug 5, hug + s 5, b + un 4 → merge 4: **p + un → pun**
>
> **(b) The word "bug" is tokenized as `["b", "ug"]`, "mug" as `["[UNK]", "ug"]`, "thug" as `["[UNK]", "hug"]`.**
>
> **How do you think the word "unhug" will be tokenized?**
>
> u n h u g → (merge 1: u + g) u n h ug → (merge 2: u + n) un h ug → (merge 3: h + ug) **`["un", "hug"]`**: two known tokens
>
> - m, t missing from the base vocabulary → `[UNK]`
> - **byte-level BPE** starts from all 256 byte values → no `[UNK]`

## 3. Tokenization in LLMs

- ==**Token ID**==: an index into the vocabulary → embedding lookup → vector
  - IDs carry no meaning: ID differences mean nothing
- ==**Byte-level BPE**==: $V_0$ = the 256 byte values → any text, no `[UNK]`
  - a token can hold several characters or part of one
- token count: depends on the tokenizer and the language
  → more tokens = more context positions

> [!NOTE]
>
> **Q. Select the sentences that apply to the BPE model of tokenization.**
>
> **A. BPE is a subword tokenization algorithm that starts with a small vocabulary and learns merge rules.**
>
> B. BPE is a subword tokenization algorithm that starts with a big vocabulary and progressively removes tokens from it.
>
> **C. BPE tokenizers learn merge rules by merging the pair of tokens that is the most frequent.**
>
> D. A BPE tokenizer learns a merge rule by merging the pair of tokens that maximizes a score that privileges frequent pairs with less frequent individual parts.
>
> **E. BPE tokenizes words into subwords by splitting them into characters and then applying the merge rules.**
>
> F. BPE tokenizes words into subwords by finding the longest subword starting from the beginning that is in the vocabulary, then repeating the process for the rest of the text. *(Hugging Face LLM Course, ch. 6 quiz)*
>
> A) ✅: $V_0$ = the characters, then one new token per merge
>
> B) ❌: that is **Unigram**
>
> C) ✅: the most frequent adjacent pair
>
> D) ❌: that is **WordPiece**'s score
>
> E) ✅: the segmenter applies the merges **in learned order**
>
> F) ❌: that is **WordPiece**'s longest match

> [!NOTE]
>
> **Q. WordPiece, trained on the corpus `("hug", 10), ("pug", 5), ("pun", 12), ("bun", 4), ("hugs", 5)`, has this vocabulary, where `##` marks a piece that continues a word:**
>
> **`["b", "h", "p", "##g", "##n", "##s", "##u", "##gs", "hu", "hug"]`**
>
> **For the word "hugs", the longest subword starting from the beginning that is in the vocabulary is "hug", so it is tokenized as `["hug", "##s"]`.**
>
> **With BPE, applying the merges learned in order, it would be `["hu", "##gs"]`.**
>
> **How will the word "pugs" be tokenized?** *(Hugging Face LLM Course, ch. 6.6)*
>
> ```text
> pugs:   pugs, pug, pu missing   →  p
> ##ugs:  ##ugs, ##ug missing     →  ##u
> ##gs:   in the vocabulary       →  ##gs
> ```
>
> → **`["p", "##u", "##gs"]`**
>
> - no piece fits → the **whole word** is `[UNK]`: bum → `[UNK]`, BPE: b \| ##u \| `[UNK]`

> [!NOTE]
>
> **Q. Select the sentences that apply to the WordPiece model of tokenization.**
>
> **A. WordPiece is a subword tokenization algorithm that starts with a small vocabulary and learns merge rules.**
>
> B. WordPiece is a subword tokenization algorithm that starts with a big vocabulary and progressively removes tokens from it.
>
> C. WordPiece tokenizers learn merge rules by merging the pair of tokens that is the most frequent.
>
> **D. A WordPiece tokenizer learns a merge rule by merging the pair of tokens that maximizes a score that privileges frequent pairs with less frequent individual parts.**
>
> E. WordPiece tokenizes words into subwords by finding the most likely segmentation into tokens, according to the model.
>
> **F. WordPiece tokenizes words into subwords by finding the longest subword starting from the beginning that is in the vocabulary, then repeating the process for the rest of the text.** *(Hugging Face LLM Course, ch. 6 quiz)*
>
> A) ✅: like BPE, from the characters up
>
> B) ❌: that is **Unigram**
>
> C) ❌: that is **BPE**
>
> D) ✅: the pair score, here on hug 10, pug 5, pun 12, bun 4, hugs 5:
>
> $$
> \begin{aligned}
> \text{score}(a, b) &= \frac{\text{count}(a, b)}{\text{count}(a) \times \text{count}(b)}\\
> \text{score}(\text{\#\#g}, \text{\#\#s}) &= \frac{5}{20 \times 5} = \frac{1}{20}\\
> &> \text{score}(\text{\#\#u}, \text{\#\#g}) = \frac{20}{36 \times 20} = \frac{1}{36}
> \end{aligned}
> $$
>
> E) ❌: that is **Unigram**
>
> F) ✅: **greedy longest match**: WordPiece saves only the final vocabulary

> [!NOTE]
>
> **Q. Select the sentences that apply to the Unigram model of tokenization.**
>
> A. Unigram is a subword tokenization algorithm that starts with a small vocabulary and learns merge rules.
>
> **B. Unigram is a subword tokenization algorithm that starts with a big vocabulary and progressively removes tokens from it.**
>
> **C. Unigram adapts its vocabulary by minimizing a loss computed over the whole corpus.**
>
> D. Unigram adapts its vocabulary by keeping the most frequent subwords.
>
> **E. Unigram tokenizes words into subwords by finding the most likely segmentation into tokens, according to the model.**
>
> F. Unigram tokenizes words into subwords by splitting them into characters, then applying the merge rules. *(Hugging Face LLM Course, ch. 6 quiz)*
>
> A) ❌: that is **BPE** and **WordPiece**
>
> B) ✅: many candidate substrings, pruned to the target size
>
> C) ✅: loss = the corpus's negative log-likelihood
>
> D) ❌: it keeps the tokens whose removal raises the loss most
>
> E) ✅: the segmentation $s_1 \dots s_m$ with the highest probability:
>
> $$
> P(s_1 \dots s_m) = \prod_{i=1}^{m} P(s_i)
> $$
>
> F) ❌: that is **BPE**

## 4. LZ78 vs BPE

- ==**LZ78**==: dictionary coding in one pass: each new entry = a known phrase + one character
  - shared with BPE: reusable strings → compact codes

> Example: aaabdaaabac → a \| aa \| b \| d \| aaa \| ba \| c → (0, a) (1, a) (0, b) (0, d) (2, a) (3, a) (0, c): entry 5 = entry 2 (aa) + a

## 5. Minimum Edit Distance

- ==**Minimum edit distance**==: the minimum total cost of insertions, deletions and substitutions turning $X$ into $Y$ → **dynamic programming**
- ==**Alignment**==: the backtrace path → the operation at each position (the distance alone gives none)

> [!NOTE]
>
> **Q. How similar are two strings?**
>
> **Given a word 'coleague', which is the closest?**
>
> **Colleague**
>
> College
>
> Colegio
>
> … *(slide question)*
>
> | Candidate | Distance | Edits |
> |---|---|---|
> | **colleague** | **1** | insert l |
> | college | 3 | insert l, delete a, delete u |
> | colegio | 5 | delete a, substitute u by i, substitute e by o |

> [!NOTE]
>
> **Q. Question 3 (Edit Distance (15 points)): The recurrence relation for edit distance is:**
>
> $$
> D(i, j) = \min\begin{cases} D(i-1, j) + 1\\ D(i, j-1) + 1\\ D(i-1, j-1) + \begin{cases} 2 & \text{if } X(i) \ne Y(j)\\ 0 & \text{if } X(i) = Y(j) \end{cases} \end{cases}
> $$
>
> *(2025 midterm, seminar 2)*
>
> **(a) (10 points) Construct and fill the edit distance table for "kitten" (rows) vs. "sitting" (columns) using the given recurrence. Requirement: Each table cell should contain a number indicating the edit distance up to that cell.**
>
> Bold = the path of (b), s = substitution, i = insertion, bold alone = match:
>
> | | # | s | i | t | t | i | n | g |
> |---|---|---|---|---|---|---|---|---|
> | **#** | **0** | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
> | **k** | 1 | **2** s | 3 | 4 | 5 | 6 | 7 | 8 |
> | **i** | 2 | 3 | **2** | 3 | 4 | 5 | 6 | 7 |
> | **t** | 3 | 4 | 3 | **2** | 3 | 4 | 5 | 6 |
> | **t** | 4 | 5 | 4 | 3 | **2** | 3 | 4 | 5 |
> | **e** | 5 | 6 | 5 | 4 | 3 | **4** s | 5 | 6 |
> | **n** | 6 | 7 | 6 | 5 | 4 | 5 | **4** | **5** i |
>
> **(b) (3 points) Trace back through your table to list the sequence of insertions, deletions, and substitutions on the path to achieving the minimum edit distance. You only need to label these traces on the table you've drawn.**
>
> ```text
> X:   k i t t e n *
> Y:   s i t t i n g
> op:  s       s   i
> ```
>
> - other paths tie at 5: delete k + insert s costs $1 + 1 = 2$, like the first substitution
>
> **(c) (2 points) State the edit distance you get. No explanation needed.**
>
> $$
> D(6, 7) = 2 + 2 + 1 = \boldsymbol{5}
> $$
>
> - substitution cost 1 → 3: the question's recurrence sets 2

> [!NOTE]
>
> **Q. 5 [16 marks] Minimum Edit Distance**
>
> **The minimum edit distance between two strings, str1 and str2, is defined as the minimum number of insert, delete, or substitute operations required to transform str1 into str2. Given the distance rule for insertion, deletion, and substitution as follows:**
>
> $$
> D(i, j) = \min\begin{cases} D(i-1, j) + \boldsymbol{2} & \text{(insertion)}\\ D(i, j-1) + \boldsymbol{2} & \text{(deletion)}\\ D(i-1, j-1) + \boldsymbol{3} & \text{if } X(i) \ne Y(j) \text{ (substitution)}\\ D(i-1, j-1) & \text{if } X(i) = Y(j) \end{cases}
> $$
>
> **Task: Calculate the minimum edit distance between the following two strings by filling in the edit distance table.**
>
> - **String 1 (str1): SLEEP**
> - **String 2 (str2): SEAT**
>
> **Hints:**
>
> - **Each insertion or deletion has a cost of 2.**
> - **A substitution has a cost of 3 if the characters are different, and 0 if they are the same. After filling in the table, provide the minimum edit distance between "SLEEP" and "SEAT" and describe the optimal sequence of operations.** *(2024 midterm)*
>
> **a) [7] Use the table below to calculate the minimum edit distance step by step. For each cell, indicate the minimum cost based on the operations (insertion, deletion, or substitution).**
>
> Rows SLEEP = source $X$, columns SEAT = target $Y$, bold = the path of (b), d = deletion, s = substitution, bold alone = match:
>
> | | # | S | E | A | T |
> |---|---|---|---|---|---|
> | **#** | **0** | 2 | 4 | 6 | 8 |
> | **S** | 2 | **0** | 2 | 4 | 6 |
> | **L** | 4 | **2** d | 3 | 5 | 7 |
> | **E** | 6 | 4 | **2** | 4 | 6 |
> | **E** | 8 | 6 | 4 | **5** s | 7 |
> | **P** | 10 | 8 | 6 | 7 | **8** s |
>
> - borders: $D(i, 0) = 2i$, $D(0, j) = 2j$
> - the paper's grid leaves out the # row and column: its first cell is $D(1, 1) = 0$
>
> **b) [4] Draw a line for the optimal path on the table.**
>
> The bold cells, from $D(0, 0)$:
>
> $$
> \begin{aligned}
> D(5, 4) &= \underbrace{0}_{\searrow\ \text{S}} + \underbrace{2}_{\downarrow\ \text{del L}} + \underbrace{0}_{\searrow\ \text{E}} \\
> &\quad + \underbrace{3}_{\searrow\ \text{E by A}} + \underbrace{3}_{\searrow\ \text{P by T}} = \boldsymbol{8}
> \end{aligned}
> $$
>
> - the **only** optimal path: each of its cells has one predecessor giving its value
>
> **c) [5] Do the alignment (SEAT and SLEEP). Here is an example of the alignment between "INTENTION" and "EXECUTION". "d", "s", and "i" denote deletion, substitution, and insertion, respectively.**
>
> ```text
> I N T E * N T I O N
> | | | | | | | | | |
> * E X E C U T I O N
> d s s   i s
> ```
>
> SLEEP → SEAT:
>
> ```text
> S L E E P
> | | | | |
> S * E A T
>   d   s s
> ```
>
> - $W_\text{sub} = 3 < W_\text{del} + W_\text{ins} = 4$ → E to A and P to T are substitutions
> - the paper's recurrence calls $D(i-1, j) + 2$ insertion: that reads SEAT → SLEEP, with L inserted → labels i s s
>   - insertion and deletion both cost 2 → the same table, path and distance

> [!NOTE]
>
> **Q. Question 4: Edit Distance (15 points)**
>
> **The recurrence relation for edit distance is:**
>
> $$
> D(i, j) = \begin{cases} 0 & i = 0,\ j = 0\\ j & i = 0,\ j > 0\\ i & j = 0,\ i > 0\\ \min\begin{cases} D(i-1, j) + 1\\ D(i, j-1) + 1\\ D(i-1, j-1) + \begin{cases} \alpha & \text{if } X(i) \ne Y(j)\\ 0 & \text{if } X(i) = Y(j) \end{cases} \end{cases} & i > 0,\ j > 0 \end{cases}
> $$
>
> *(2026 midterm)*
>
> **(a) [6 points] For "march" (rows) and "cart" (columns), construct and fill the edit distance table when $\boldsymbol{\alpha = 1}$ (4 points). Then give one optimal alignment of the two words (2 points). Use "–" to indicate a gap in the alignment.**
>
> Bold = the path, s = substitution, d = deletion, bold alone = match:
>
> | | # | c | a | r | t |
> |---|---|---|---|---|---|
> | **#** | **0** | 1 | 2 | 3 | 4 |
> | **m** | 1 | **1** s | 2 | 3 | 4 |
> | **a** | 2 | 2 | **1** | 2 | 3 |
> | **r** | 3 | 3 | 2 | **1** | 2 |
> | **c** | 4 | 3 | 3 | **2** d | 2 |
> | **h** | 5 | 4 | 4 | 3 | **3** s |
>
> ```text
> X:   m a r c h
> Y:   c a r – t
> op:  s     d s
> ```
>
> **(b) [6 points] Repeat part (a) when $\boldsymbol{\alpha = 2}$: construct and fill the edit distance table (4 points) and give one optimal alignment (2 points).**
>
> | | # | c | a | r | t |
> |---|---|---|---|---|---|
> | **#** | **0** | 1 | 2 | 3 | 4 |
> | **m** | 1 | **2** s | 3 | 4 | 5 |
> | **a** | 2 | 3 | **2** | 3 | 4 |
> | **r** | 3 | 4 | 3 | **2** | 3 |
> | **c** | 4 | 3 | 4 | **3** d | 4 |
> | **h** | 5 | 4 | 5 | 4 | **5** s |
>
> - the same alignment, $2 + 0 + 0 + 1 + 2 = 5$
> - as cheap, a substitution = a deletion + an insertion:
>
> ```text
> X:   m – a r c h –
> Y:   – c a r – – t
> op:  d i     d d i
> ```
>
> **(c) [3 points] State the minimum edit distance for $\boldsymbol{\alpha = 1}$ and $\boldsymbol{\alpha = 2}$ (1 point). Briefly explain how changing $\boldsymbol{\alpha}$ affects the minimum cost and the possible optimal edit operations (2 points).**
>
> $$
> D_{\alpha=1}(5, 4) = 1 + 0 + 0 + 1 + 1 = \boldsymbol{3} \qquad D_{\alpha=2}(5, 4) = \boldsymbol{5}
> $$
>
> 1. $\alpha$ ↑ → substitutions dearer → minimum cost ↑
> 2. $\alpha = 1 < 1 + 1$: substitutions beat deletion + insertion
> 3. $\alpha = 2 = 1 + 1$: equal costs → more optimal alignments, as in (b)

## 6. Regular Expressions

- ==**Regular expression**==: a pattern specifying a set of strings (Type 3: regular languages)

> [!NOTE]
>
> **Q. 6 [15 marks] Regular Expression** *(2024 midterm)*
>
> **a) [5] Find the shortest regular expression.**
>
> **Given the text string "abcd123efgh45nmlo6pqr789vxyz", find the shortest regex (regular expression) pattern that matches the following strings.**
>
> - **==abcd1==23==ef==gh45nmlo6pqr789==vxyz==**
>
> **In your regex, it should not match the strings that are not highlighted.**
>
> `[a-f1v-z]+`, 10 characters → `re.findall`: `['abcd1', 'ef', 'vxyz']`
>
> - the class = exactly the highlighted characters: a to f, 1, v to z → 2 to 9, g, h, l to r end each match
> - `+` → one match per whole run
> - 3 items are the fewest: `1-f` would hold 2 to 9, `a-z` would hold g to r
> - equally short: `[^2-9g-r]+`, longer: `abcd1|ef|vxyz`, 13 characters
>
> **b) Determine the matched strings. Given a regex (regular expression) and the string, please give the string matched by the pattern. You need to be careful when you specify the strings. Any ambiguous answer will not be considered.**
>
> **For example, if regex is `a` and string is "abcabc", you can specify the matched strings using underlines "<u>a</u>bc<u>a</u>bc" or dots "ábcábc":**
>
> **(b-1) [5] Question 1**
>
> - **regex: `[a-z]+`**
> - **string: "ab123cd456xy78zz"**
>
> ```python
> re.findall(r"[a-z]+", "ab123cd456xy78zz")  # ['ab', 'cd', 'xy', 'zz']: [ab]123[cd]456[xy]78[zz]
> ```
>
> - `+` is greedy: zz is **one** match
>
> **(b-2) [5] Question 2 (Hint: `a|b` represents the match either "a" OR "b")**
>
> - **regex: `[ab]|[1-9]{2}`**
> - **string: "My name is Sho Inoue. I was born on 1997-05-01. I'm 27 years old."**
>
> Each match in `[ ]`, `re.findall`: `['a', 'a', 'b', '19', '97', '27', 'a']`
>
> ```text
> My n[a]me is Sho Inoue. I w[a]s [b]orn on [19][97]-05-01. I'm [27] ye[a]rs old.
> ```
>
> - the pattern = one a or b, or 2 digits from 1 to 9
> - 1997 → 19, 97: the scan resumes after 19, so 99 is never a match
> - 05, 01 → nothing: 0 is outside `[1-9]`, the 5 and the 1 stand alone
> - `[ab]` matches lowercase a, b only

> [!NOTE]
>
> **Q. Write regular expressions for the following languages.** *(Jurafsky & Martin SLP3, Ex. 2.4)*
>
> Each pattern must match the whole string: `re.fullmatch`.
>
> **1. all alphabetic strings**
>
> `[a-zA-Z]+`
>
> **2. all lowercase alphabetic strings that end in b**
>
> `[a-z]*b`
>
> **3. all strings from the alphabet a, b in which every a has a b immediately before it and immediately after it**
>
> `(b+(ab+)*)?`
>
> - `b+` first → no a at the start, each a followed by `b+` → no a at the end, no aa
> - ✅: "", "b", "bab", "bbabb"
> - ❌: "ab", "ba", "baab"

> [!NOTE]
>
> **Q. Write regular expressions for the following languages.**
>
> **A "word" is an alphabetic string separated from other words by whitespace, relevant punctuation, line breaks and so forth.** *(Jurafsky & Martin SLP3, Ex. 2.5)*
>
> Each pattern is searched in the string: `re.search`.
>
> **1. all strings with two consecutive repeated words, e.g. "Humbert Humbert" and "the the" but not "the bug" or "the big bug"**
>
> `\b([A-Za-z]+)\s+\1\b`
>
> - `\1` = a **backreference**: the same text that group 1 matched
> - `\b` = a **word boundary**: "the theory" ❌
> - `re.I` also catches "The the"
>
> **2. all strings that start at the beginning of the line with an integer and end at the end of the line with a word**
>
> `^\d+\b.*\b[A-Za-z]+$`
>
> - ✅: "42 is the answer"
> - ❌: "answer 42", "7up is a drink"
> - `re.M` → `^` and `$` match at every line
>
> **3. all strings that have both the word grotto and the word raven in them, but not words like grottos that merely contain the word grotto**
>
> `\bgrotto\b.*\braven\b|\braven\b.*\bgrotto\b`
>
> - `|` → both orders, `\b` → grottos ❌
>
> **4. a pattern that places the first word of an English sentence in a register. Deal with punctuation.**
>
> `^[^A-Za-z]*([A-Za-z]+(?:'[A-Za-z]+)?)`, register = group 1
>
> - `[^A-Za-z]*` skips opening quotes and brackets
> - `(?:'[A-Za-z]+)?` keeps a contraction such as It's
> - `"Well, I don't know."` → `group(1)` = Well

## 7. Words and Morphemes

- ==**Morphology**==: how morphemes form words (new words, modified words)
- ==**Morpheme**==: the minimal unit of linguistic form and meaning

> [!NOTE]
>
> **Q. 3 [7 marks] Given the word "international"** *(2024 midterm)*
>
> **a) [1] Decompose the word "international" into a syllable sequence.**
>
> ==in-ter-na-tion-al==: **5 syllables**, one per vowel sound of /ˌɪntɚˈnæʃənəl/.
>
> **b) [1] Decompose the word "international" into a morpheme sequence.**
>
> ==inter- + nation + -al==: **3 morphemes** = prefix "between, among" + **root** + derivational suffix N → Adj
>
> **c) [1] Describe the differences between syllable and morphome.**
>
> | | Syllable | Morpheme |
> |---|---|---|
> | unit of | **sound**: phonology | **form and meaning**: morphology |
> | built as | (onset) + **nucleus** + (coda)<br>nucleus: typically a vowel | root + affixes |
> | meaning of its own | ❌ | ✅ the minimal unit of meaning |
> | international | in-ter-na-tion-al: **5** | inter- + nation + -al: **3** |
> | nation | **2** | **1** |
> | cats | **1** | cat + -s: **2** |
>
> **d) [2] Describe the differences in word tokenization between Chinese and English?**
>
> | | English | Chinese |
> |---|---|---|
> | boundaries | **spaces** between words | **no spaces** → **word segmentation** chooses them |
> | decisions | split off punctuation: already!<br>clitics: can't → ca + n't<br>multiword expressions as one token: New York | **meaning**: 乒乓球拍 / 卖完了 vs 乒乓球 / 拍卖 / 完了<br>**granularity**, no unique answer:<br>姚明 / 进入 / 总决赛 vs 姚 / 明 / 进 / 入 / 总 / 决 / 赛<br>one token per character: always possible |
> | words | compound nouns spelled with a space are one word: picture frame | classic Chinese: a character = a word = a morpheme<br>Mandarin: most words are compounds |
>
> **e) [2] Describe one example of the word normalization in English.**
>
> - **USA, US → USA**: one **normal form** = **one type**, counts add up
> - lowercasing The → the: risk, distinct words merge: US, us

> [!NOTE]
>
> **Q. For each of the following English words, identify the affix(es) in the word. For each affix, say whether it is derivational or inflectional. For inflectional affixes, say what grammatical information the affix indicates.**
>
> **purity, newest, misunderstand, Canadian, unlikely, weaken, nieces, expectantly** *(Essentials of Linguistics 2nd ed., Ex. 5.12.3)*
>
> English has **8 inflectional suffixes**, every other affix is derivational:
>
> | -s | -'s | -s | -ed | -ing | -en | -er | -est |
> |---|---|---|---|---|---|---|---|
> | plural | possessive | 3rd person singular present | past tense | progressive | past participle | comparative | superlative |
> | niece-s | Amy-'s | wait-s | wait-ed | eat-ing | eat-en | new-er | new-est |
>
> | Word | Affixes | Kind | Grammatical information |
> |---|---|---|---|
> | purity | pure + **-ity** | derivational: Adj → N | — |
> | newest | new + **-est** | **inflectional** | superlative |
> | misunderstand | **mis-** + understand | derivational: V → V, "wrongly" | — |
> | Canadian | Canada + **-ian** | derivational: N → Adj | — |
> | unlikely | **un-** + [like + **-ly**] | -ly derivational: like → likely (Adj)<br>un- derivational: Adj → Adj, "not" | — |
> | weaken | weak + **-en** | derivational: Adj → V | — |
> | nieces | niece + **-s** | **inflectional** | plural |
> | expectantly | [expect + **-ant**] + **-ly** | -ant derivational: V → Adj<br>-ly derivational: Adj → Adv | — |
>
> - -en: weak-en a **new verb** → derivational, eat-en past participle → inflectional

## 8. Parts of Speech

<img src="assets/lec09-word-classes.png" alt="Open class (content) words: nouns (proper, common), main verbs, adjectives, adverbs, interjections; closed class (function) words: determiners, conjunctions, pronouns, auxiliary verbs, prepositions, particles; numbers across both" style="zoom:35%;" />

- ==**Part of speech**==: a word class (open = content words, closed = function words)
- ==**POS tagging**==: one tag per token in context → disambiguation (a **book** noun / will **book** verb)

> [!NOTE]
>
> **Q. 1.6 [2] Which statement is incorrect?**
>
> A) Morphemes are the minimal units of linguistic form and meaning.
>
> B) Anything a language does with morphology can also be done more straightforwardly with syntax.
>
> C) One word may have multiple part-of-speech tags.
>
> **D) Out-of-vocabulary words or new words cannot be dealt with by morpheme structure rules at all.** *(2025 midterm, seminar 2)*
>
> A) ✅: the slide's definition
>
> B) ✅: weirdness of morphology: dog-s = more than one dog
>
> C) ✅: a **book** noun, will **book** verb
>
> D) ❌: **to some extent**: re- + act + -ive + -ate

> [!NOTE]
>
> **Q. 1.9 [2] Which statement is incorrect?**
>
> a) Morphemes are the minimal units of linguistic form and meaning.
>
> b) Anything a language does with morphology can also do more straightforwardly with syntax.
>
> c) Out-of-vocabulary words or new words can be dealt with morpheme structure rules to some extent.
>
> **d) A word has only one type of part-of-speech tag.** *(2024 midterm)*
>
> a) ✅: the slide's definition
>
> b) ✅: weirdness of morphology: dog-s = more than one dog
>
> c) ✅: reactivate = re- + act + -ive + -ate
>
> d) ❌: **more than one POS**: a **book**, will **book**

## 9. Constituency

- ==**Constituent**==: neighbouring words more closely related to one another than to the rest → a sentence = nested constituents
- ==**Phrase**==: a constituent of > 1 word (NP, PP, VP)

> [!NOTE]
>
> **Q. 1.7 [2] In this sentence, "The big pretty elephant arrived under the leaking roof.", which one is a prepositional phrase?**
>
> A) The big pretty elephant
>
> B) arrived under the leaking roof
>
> **C) under the leaking roof**
>
> D) None of the above *(2025 midterm, seminar 2)*
>
> A) ❌: an NP, head elephant
>
> B) ❌: a VP: Verb PP
>
> C) ✅: preposition under + NP the leaking roof
>
> D) ❌: C is a PP

> [!NOTE]
>
> **Q. 1.10 [2] In this sentence, "The big pretty elephant arrived under the leaking roof.", which one is a verb phrase?**
>
> a) The big pretty elephant
>
> **b) arrived under the leaking roof**
>
> c) under the leaking roof
>
> d) None of the above *(2024 midterm)*
>
> a) ❌: an NP, head elephant
>
> b) ✅: VP → Verb PP: arrived + PP
>
> c) ❌: a PP: under + NP
>
> d) ❌: b is a VP

> [!NOTE]
>
> **Q. For each of the following sentences, determine the category of the bolded phrase(s):**
>
> **Peter sat in *the kitchen*.**
>
> **Everyone *likes chocolate*.**
>
> **Alice bought a *very rare* book.**
>
> ***The people we talked to* all admired *our ideas*.**
>
> **They *almost always* eat *on the porch*.** *(Essentials of Linguistics 2nd ed., Ex. 6.22.3)*
>
> A phrase is named by its **head**: noun → NP, verb → VP, preposition → PP, adjective → AdjP, adverb → AdvP.
>
> | Phrase | Category | Head |
> |---|---|---|
> | the kitchen | **NP** | noun kitchen |
> | likes chocolate | **VP** | verb likes + NP |
> | very rare | **AdjP** | adjective rare |
> | The people we talked to | **NP** | noun people |
> | our ideas | **NP** | noun ideas |
> | almost always | **AdvP** | adverb always |
> | on the porch | **PP** | preposition on + NP |

> [!NOTE]
>
> **Q. For each bolded string of words in the following sentences, apply two constituency tests to determine whether the words form a syntactic constituent.**
>
> **A *large golden* fish is *swimming in the pond*.**
>
> ***Tomorrow we might* take a drive to visit *some friends*.**
>
> ***Some friends* of hers have been *in the audience* every evening.**
>
> ***What I said* was that the correct answer *will surprise* you.** *(Essentials of Linguistics 2nd ed., Ex. 6.22.5)*
>
> Substitution: one pro-form for the whole string: it, them, there, do so.
>
> | String | Substitution | Answer or movement | Constituent |
> |---|---|---|---|
> | large golden | no pro-form for both adjectives | movement:<br>\*Large golden, a fish is swimming in the pond | ❌ |
> | swimming in the pond | is **doing so** | answer: What is the fish doing?<br>**Swimming in the pond.** | ✅ VP |
> | Tomorrow we might | no pro-form | answer: answers no question | ❌ |
> | some friends (after visit) | visit **them** | answer: Who will we visit?<br>**Some friends.** | ✅ NP |
> | Some friends (before of hers) | \***They** of hers have been … | answer: Who has been in the audience?<br>**Some friends of hers**: the NP includes of hers | ❌ |
> | in the audience | have been **there** | answer: Where have they been every evening?<br>**In the audience.** | ✅ PP |
> | What I said | **It** was that the correct answer … | movement: That the correct answer will surprise you<br>was **what I said** | ✅ NP |
> | will surprise | \*The correct answer **does so** you | answer: What will the correct answer do?<br>**Surprise you**: the VP includes you | ❌ |

## 10. Grammars and CNF

- ==**Context-free grammar**==: every rule $A \to \beta$ has one non-terminal on the left → $A$ rewrites the same way in any context
- ==**Chomsky Normal Form**==: only $A \to B\,C$ and $A \to w$ → every split is binary → the CKY chart

> [!NOTE]
>
> **Q. Consider the following languages:**
>
> - **$\boldsymbol{L_1 = \{a^nb^mc^{n+m} \mid m, n \ge 1\}}$**
> - **$\boldsymbol{L_2 = \{a^nb^nc^{2n} \mid n \ge 1\}}$**
>
> **Which one of the following is TRUE?**
>
> A) Both $L_1$ and $L_2$ are context-free.
>
> **B) $\boldsymbol{L_1}$ is context-free while $\boldsymbol{L_2}$ is not context-free.**
>
> C) $L_2$ is context-free while $L_1$ is not context-free.
>
> D) Neither $L_1$ nor $L_2$ is context-free. *(GATE CS 2016)*
>
> A) ❌: $L_2$ is not context-free
>
> B) ✅:
>
> - $L_1$: c's match the b's inside, the a's outside → **nested pairs** → a CFG:
>
>   $$
>   \begin{gathered}
>   S \to a\,S\,c \mid a\,B\,c \qquad B \to b\,B\,c \mid b\,c\\
>   S \Rightarrow^* a^n\,B\,c^n \Rightarrow^* a^n\,b^mc^m\,c^n = a^nb^mc^{n+m}
>   \end{gathered}
>   $$
>
> - $L_2$: one count $n$ ties **all three blocks**, like $a^nb^nc^n$ → not context-free, context-sensitive
>
> C) ❌: $L_1$ is context-free
>
> D) ❌: $L_1$ is context-free
>
> → three blocks, yet context-free: the matched pairs nest.

> [!NOTE]
>
> **Q. The CKY Algorithm requires the CFG to be in Chomsky Normal Form. Convert the following CFG into Chomsky Normal Form. (For the sake of uniformity, replace the leftmost pairs of non-terminals with new non-terminal)**
>
> - **S → Aux NP VP**
> - **S → VP**
> - **VP → Verb NP**
> - **VP → VP PP**
> - **Verb → book**
> - **Aux → does** *(UMass CS 585 2017, HW4 Q2.1)*
>
> | Rule | CNF | Step |
> |---|---|---|
> | S → Aux NP VP | S → X1 VP<br>X1 → Aux NP | 3. binarize |
> | S → VP | S → Verb NP<br>S → VP PP | 2. unit |
> | VP → Verb NP<br>VP → VP PP<br>Verb → book<br>Aux → does | unchanged | already CNF |
>
> - step 1: no terminal in a long rule
> - no S → book: VP has no lexical rule → S inherits only binary rules

## 11. CKY

- ==**CKY**==: bottom-up dynamic programming over a chart → each span solved once, reused → CNF required
- ==**Structural ambiguity**==: > 1 parse for one sentence

<img src="assets/lec10-elephant-parses.png" alt="Two parses of I shot an elephant in my pajamas: the PP in my pajamas attached to the NP an elephant (left) or to the VP shot an elephant (right)" style="zoom:35%;" />

> [!NOTE]
>
> **Q. 1.10 Which of the following statements is incorrect?**
>
> a. Sampling is a process of converting a continuous time axis to a discrete-time axis to sample the voltage signal from the microphone.
>
> b. The source filter model assumes a convolutional relationship between the vocal fold/code excitation and the vocal tract filter.
>
> c. Speech signals change their characteristics over time by changing their fundamental frequency and vocal tract. Short-time Fourier analysis is necessary.
>
> d. Dynamic programming/Dynamic time warping aligns two speech signal sequences or two word-sequences. After finding a minimum distance, the optimal alignment is obtained by backtracking.
>
> **e. The CKY parsing algorithm can accept any form of context-free grammar.** *(2024 final)*
>
> a) ✅: $x[n] = x(nT_s)$
>
> b) ✅: $x(t) = (g * h)(t) \iff X(f) = G(f)\,H(f)$
>
> c) ✅: non-stationary → short frames → STFT
>
> d) ✅: DP table → distance, backtrace → alignment
>
> e) ❌: CKY **presumes CNF**: convert first

> [!NOTE]
>
> **Q. Question 4 (CKY Algorithm (20 points)): Analyze the given context-free grammar (CFG) and apply the CKY algorithm to parse the ambiguous sentence "The teacher helped the student with a book".**
>
> **Rules**
>
> - **S → NP VP**
> - **NP → DET N**
> - **NP → NP PP**
> - **VP → V NP**
> - **VP → VP PP**
> - **PP → PREP NP**
> - **N → "teacher" | "student" | "book"**
> - **NP → "teacher" | "student" | "book"**
> - **V → "helped"**
> - **VP → "helped"**
> - **DET → "the" | "a"**
> - **PREP → "with"**
>
> **Hint: Multiple interpretations are possible (e.g., the student has a book, or the teacher used a book to help). Full marks (20) are awarded for both parses; providing only one yields 10, 6 marks for parts A, B respectively (losing 2 mark per question).** *(2025 midterm, seminar 2)*
>
> The grammar is already in CNF: every rule is $A \to B\,C$ or $A \to$ word.
>
> **A. [12 points] Provide the table of the final parsing result according to the rules provided above (use a clear, enlarged table, as it will be needed for subsequent parts). Finish the table on your answer sheet.**
>
> Row $i$ = the span's first word $w_{i+1}$, column $j$ = its last word $w_j$; fill column $j = 1 \to 8$, each bottom-up; X ($k$) = X → $[i, k]$ $[k, j]$:
>
> | | 1 the | 2 teacher | 3 helped | 4 the | 5 student | 6 with | 7 a | 8 book |
> |---|---|---|---|---|---|---|---|---|
> | **0 the** | DET | NP (1) | S (2) | $\varnothing$ | S (2) | $\varnothing$ | $\varnothing$ | **S (2)** |
> | **1 teacher** | — | N, NP | S (2) | $\varnothing$ | S (2) | $\varnothing$ | $\varnothing$ | S (2) |
> | **2 helped** | — | — | V, VP | $\varnothing$ | VP (3) | $\varnothing$ | $\varnothing$ | **VP (3, 5)** |
> | **3 the** | — | — | — | DET | NP (4) | $\varnothing$ | $\varnothing$ | NP (5) |
> | **4 student** | — | — | — | — | N, NP | $\varnothing$ | $\varnothing$ | NP (5) |
> | **5 with** | — | — | — | — | — | PREP | $\varnothing$ | PP (6) |
> | **6 a** | — | — | — | — | — | — | DET | NP (7) |
> | **7 book** | — | — | — | — | — | — | — | N, NP |
>
> - $\varnothing$: columns 4, 6, 7, spans ending in the, with, a → DET, PREP never a right child
> - NP $[3, 8]$ only at $k = 5$: DET $[3,4]$ + NP $[4,8]$ fits no rule
> - **$\boldsymbol{S \in \textbf{table}[0, 8]}$** → accepted: S (2) = NP $[0, 2]$ + VP $[2, 8]$, VP (3, 5) → **2 parses**
>
> **B. [8 points] Construct parse trees based on the parsing result. Here is an example for parsing tree of "The dog chased the cat with a stick".**
>
> S $[0, 8]$ → NP $[0, 2]$ + VP $[2, 8]$, then each VP backpointer.
>
> **Parse 1**, VP → V NP, $k = 3$: the PP inside the object NP → **the student has a book**.
>
> ```text
>                   S
>         ┌─────────┴──────────┐
>        NP                   VP
>      ┌──┴───┐        ┌───────┴────────┐
>     DET     N        V               NP
>      │      │        │        ┌───────┴───────┐
>     the  teacher  helped     NP              PP
>                            ┌──┴───┐       ┌───┴───┐
>                           DET     N     PREP     NP
>                            │      │       │    ┌──┴──┐
>                           the  student  with  DET    N
>                                                │     │
>                                                a   book
> ```
>
> **Parse 2**, VP → VP PP, $k = 5$: the PP attached to the VP → **the teacher used a book to help**.
>
> ```text
>                      S
>         ┌────────────┴─────────────┐
>        NP                         VP
>      ┌──┴───┐            ┌─────────┴──────────┐
>     DET     N           VP                   PP
>      │      │        ┌───┴────┐           ┌───┴───┐
>     the  teacher     V       NP         PREP     NP
>                      │     ┌──┴───┐       │    ┌──┴──┐
>                   helped  DET     N     with  DET    N
>                            │      │            │     │
>                           the  student         a   book
> ```

> [!NOTE]
>
> **Q. Question 5: CKY Algorithm (17 points)**
>
> **Analyze the given context-free grammar (CFG) and apply the CKY algorithm to parse the sentence "The student with a notebook read the book."**
>
> **Rules**
>
> - **S → NP VP, NP → DET N, NP → NP PP, VP → V NP, VP → VP PP, PP → PREP NP**
> - **DET → "the" | "a", PREP → "with" | "in", V → "read" | "chased", N → "student" | "book" | "notebook"**
>
> **Hint: This sentence has exactly one valid parse tree under the given grammar. Verify the unique derivation when constructing the parse tree.** *(2026 midterm)*
>
> **(a) [10 points] Complete the CKY table for the sentence using the grammar above. Provide a clear, enlarged table on the answer sheet (fill only the upper-triangular cells, including the diagonal); it will be needed for the following parts.**
>
> Row $i$ = the span's first word $w_{i+1}$, column $j$ = its last word $w_j$, X ($k$) = X → $[i, k]$ $[k, j]$:
>
> | | 1 the | 2 student | 3 with | 4 a | 5 notebook | 6 read | 7 the | 8 book |
> |---|---|---|---|---|---|---|---|---|
> | **0 the** | DET | NP (1) | $\varnothing$ | $\varnothing$ | NP (2) | $\varnothing$ | $\varnothing$ | **S (5)** |
> | **1 student** | — | N | $\varnothing$ | $\varnothing$ | $\varnothing$ | $\varnothing$ | $\varnothing$ | $\varnothing$ |
> | **2 with** | — | — | PREP | $\varnothing$ | PP (3) | $\varnothing$ | $\varnothing$ | $\varnothing$ |
> | **3 a** | — | — | — | DET | NP (4) | $\varnothing$ | $\varnothing$ | S (5) |
> | **4 notebook** | — | — | — | — | N | $\varnothing$ | $\varnothing$ | $\varnothing$ |
> | **5 read** | — | — | — | — | — | V | $\varnothing$ | VP (6) |
> | **6 the** | — | — | — | — | — | — | DET | NP (7) |
> | **7 book** | — | — | — | — | — | — | — | N |
>
> - row 1 $\varnothing$: no lexical NP rule, so student is only N, the left child of no rule
> - VP only in $[5, 8]$: VP → VP PP needs a PP after it
> - S $[3, 8]$, a notebook read the book: allowed, only $\text{table}[0, 8]$ decides
> - **$\boldsymbol{S \in \textbf{table}[0, 8]}$**, one backpointer per node → **one parse**
> - the key counts words from 1; its "(2, 5): NP" is wrong: no rule makes an NP of N + PP, its own table leaves it empty
>
> **(b) [7 points] Based on the parsing result, construct the parse tree of the sentence, with nonterminal labels on every internal node and terminals at the leaves.**
>
> S $[0, 8]$ → NP $[0, 5]$ + VP $[5, 8]$, the PP inside the subject NP:
>
> ```text
>                           S
>              ┌────────────┴─────────────┐
>             NP                         VP
>      ┌───────┴───────┐              ┌───┴────┐
>     NP              PP              V       NP
>   ┌──┴───┐       ┌───┴───┐          │     ┌──┴──┐
>  DET     N     PREP     NP        read   DET    N
>   │      │       │    ┌──┴───┐            │     │
>  the  student  with  DET     N           the  book
>                       │      │
>                       a  notebook
> ```

> [!NOTE]
>
> **Q. 7 [16 marks] CKY Algorithm**
>
> **Consider the following context-free grammar (CFG) and apply the CKY algorithm to parse the sentence "I saw a girl with a telescope".**
>
> **Rules**
>
> - **S → NP VP**
> - **NP → DET N**
> - **NP → NP PP**
> - **VP → V NP**
> - **VP → VP PP**
> - **PP → PREP NP**
> - **N → "I" | "girl" | "telescope"**
> - **NP → "I" | "girl" | "telescope"**
> - **V → "saw"**
> - **VP → "saw"**
> - **DET → "a"**
> - **PREP → "with"**
>
> **Hint: There can be two possible sentences. You can get full marks if you provide answers for both sentences. If you provide only one of two sentences, you get 5, 5, 3 marks for questions A, B, C, respectively (you will lose one mark for each question).** *(2024 midterm)*
>
> The grammar is already in CNF: every rule is $A \to B\,C$ or $A \to$ word.
>
> **A. [6] Provide the table of the final parsing result according to the rules provided above (I suggest you make bigger table. You need to use it for the next question.).**
>
> Row $i$ = the span's first word $w_{i+1}$, column $j$ = its last word $w_j$; fill column $j = 1 \to 7$, each bottom-up; X ($k$) = X → $[i, k]$ $[k, j]$:
>
> | | 1 I | 2 saw | 3 a | 4 girl | 5 with | 6 a | 7 telescope |
> |---|---|---|---|---|---|---|---|
> | **0 I** | N, NP | S (1) | $\varnothing$ | S (1) | $\varnothing$ | $\varnothing$ | **S (1)** |
> | **1 saw** | — | V, VP | $\varnothing$ | VP (2) | $\varnothing$ | $\varnothing$ | **VP (2, 4)** |
> | **2 a** | — | — | DET | NP (3) | $\varnothing$ | $\varnothing$ | NP (4) |
> | **3 girl** | — | — | — | N, NP | $\varnothing$ | $\varnothing$ | NP (4) |
> | **4 with** | — | — | — | — | PREP | $\varnothing$ | PP (5) |
> | **5 a** | — | — | — | — | — | DET | NP (6) |
> | **6 telescope** | — | — | — | — | — | — | N, NP |
>
> - **VP → "saw"** → VP in $[1, 2]$ → S already over "I saw" $[0, 2]$
> - S over a shorter span, $[0, 2]$ or $[0, 4]$: allowed, only $\text{table}[0, 7]$ decides acceptance
> - $\varnothing$: columns 3, 5, 6, spans ending in a or with → DET, PREP never a right child
>
> **B. [6] Indicate the non-terminals and their corresponding productions used at each step (cell of the above table). Please relate each step to the cells of the table above.**
>
> In fill order:
>
> | Step | Cell | Words | Production | $k$ | Children |
> |---|---|---|---|---|---|
> | 1 | $[0, 1]$ | I | N → I<br>NP → I | — | — |
> | 2 | $[1, 2]$ | saw | V → saw<br>VP → saw | — | — |
> | 3 | $[0, 2]$ | I saw | S → NP VP | 1 | NP $[0,1]$, VP $[1,2]$ |
> | 4 | $[2, 3]$ | a | DET → a | — | — |
> | 5 | $[3, 4]$ | girl | N → girl<br>NP → girl | — | — |
> | 6 | $[2, 4]$ | a girl | NP → DET N | 3 | DET $[2,3]$, N $[3,4]$ |
> | 7 | $[1, 4]$ | saw a girl | VP → V NP | 2 | V $[1,2]$, NP $[2,4]$ |
> | 8 | $[0, 4]$ | I saw a girl | S → NP VP | 1 | NP $[0,1]$, VP $[1,4]$ |
> | 9 | $[4, 5]$ | with | PREP → with | — | — |
> | 10 | $[5, 6]$ | a | DET → a | — | — |
> | 11 | $[6, 7]$ | telescope | N → telescope<br>NP → telescope | — | — |
> | 12 | $[5, 7]$ | a telescope | NP → DET N | 6 | DET $[5,6]$, N $[6,7]$ |
> | 13 | $[4, 7]$ | with a telescope | PP → PREP NP | 5 | PREP $[4,5]$, NP $[5,7]$ |
> | 14 | $[3, 7]$ | girl … telescope | NP → NP PP | 4 | NP $[3,4]$, PP $[4,7]$ |
> | 15 | $[2, 7]$ | a girl … telescope | NP → NP PP | 4 | NP $[2,4]$, PP $[4,7]$ |
> | 16 | $[1, 7]$ | saw … telescope | **VP → V NP** | **2** | V $[1,2]$, NP $[2,7]$ |
> | 17 | $[1, 7]$ | saw … telescope | **VP → VP PP** | **4** | VP $[1,4]$, PP $[4,7]$ |
> | 18 | $[0, 7]$ | I … telescope | **S → NP VP** | **1** | NP $[0,1]$, VP $[1,7]$ |
>
> - $[2, 7]$ only at $k = 4$: DET $[2,3]$ + NP $[3,7]$ fits no rule
> - **$\boldsymbol{S \in \textbf{table}[0, 7]}$** → accepted: **one S backpointer**, **two VP backpointers** in $[1, 7]$ → **2 parses**
>
> **C. [4] Construct parse trees based on the parsing result. Here is an example for parsing tree of "I shot an elephant in my pajamas".**
>
> S $[0, 7]$ → NP $[0, 1]$ + VP $[1, 7]$, then each VP backpointer.
>
> **Parse 1**, VP → V NP, $k = 2$: the PP inside the object NP → **the girl has the telescope**.
>
> ```text
>              S
>      ┌───────┴───────┐
>      NP              VP
>      │      ┌────────┴─────────┐
>      I      V                  NP
>             │         ┌────────┴────────┐
>            saw        NP                PP
>                    ┌──┴───┐       ┌─────┴─────┐
>                   DET     N      PREP         NP
>                    │      │       │       ┌───┴────┐
>                    a     girl    with    DET       N
>                                           │        │
>                                           a    telescope
> ```
>
> **Parse 2**, VP → VP PP, $k = 4$: the PP attached to the VP → **I used the telescope to see the girl**.
>
> ```text
>                 S
>      ┌──────────┴───────────┐
>      NP                     VP
>      │           ┌──────────┴───────────┐
>      I           VP                     PP
>             ┌────┴────┐           ┌─────┴─────┐
>             V         NP         PREP         NP
>             │      ┌──┴───┐       │       ┌───┴────┐
>            saw    DET     N      with    DET       N
>                    │      │               │        │
>                    a     girl             a    telescope
> ```

> [!NOTE]
>
> **Q. Assume we are using the following grammar:**
>
> - **S → NP VP**
> - **V → swam | ran | flew**
> - **VP → V NP**
> - **VP → swam | ran | flew**
> - **VP → VP PP**
> - **D → the | a | an**
> - **NP → D N**
> - **N → pilot | plane**
> - **NP → NP PP**
> - **NP → Edinburgh | Glasgow**
> - **PP → P NP**
> - **P → to** *(Edinburgh ANLP Tutorial 3, Ex. 3)*
>
> **a) Draw a $\boldsymbol{7 \times 7}$ chart for the sentence "the pilot flew the plane to Glasgow" and fill it in using the CKY algorithm. Number the symbols you put in the matrix in the order they would be computed, assuming the grammar is searched top-to-bottom.**
>
> In fill order, rules top to bottom:
>
> | $i \backslash j$ | 1 the | 2 pilot | 3 flew | 4 the | 5 plane | 6 to | 7 Glasgow |
> |---|---|---|---|---|---|---|---|
> | **0** | 1 D | 3 NP | 6 S | $\varnothing$ | 11 S | $\varnothing$ | **18 S** |
> | **1** | — | 2 N | $\varnothing$ | $\varnothing$ | $\varnothing$ | $\varnothing$ | $\varnothing$ |
> | **2** | — | — | 4 V<br>5 VP | $\varnothing$ | 10 VP | $\varnothing$ | **16 VP**<br>**17 VP** |
> | **3** | — | — | — | 7 D | 9 NP | $\varnothing$ | 15 NP |
> | **4** | — | — | — | — | 8 N | $\varnothing$ | $\varnothing$ |
> | **5** | — | — | — | — | — | 12 P | 14 PP |
> | **6** | — | — | — | — | — | — | 13 NP |
>
> - row 1 $\varnothing$: pilot only N, no rule has N as its left child
> - $[4, 7]$ $\varnothing$: N $[4,5]$ + PP $[5,7]$ fits no rule
> - the tutorial numbers by span length, also valid: 1–8 the one-word cells, 9 NP $[0,2]$, 10 NP $[3,5]$, 11 PP $[5,7]$, 12 S $[0,3]$, 13 VP $[2,5]$, 14 NP $[3,7]$, 15 S $[0,5]$, 16–17 VP $[2,7]$, 18 S $[0,7]$
>
> **b) How is the attachment ambiguity present in this sentence reflected in the chart at the end?**
>
> - $[2, 7]$: **2 VP backpointers**:
>   - 16 VP → V NP, $k = 3$: NP the plane to Glasgow
>   - 17 VP → VP PP, $k = 5$: flew … to Glasgow
> - $[0, 7]$: **one S**, the ambiguity below it
> - S stored once: a second S per derivation → exponential entries per cell
> - backpointer = the child's **label and location**: several rules can build one parent from the same two cells
>
> → all backpointers = a **packed parse forest**.

> [!NOTE]
>
> **Q. Another common source of attachment ambiguity in English is from prepositional phrases. The relevant grammar rules include:**
>
> - **VP → V NP**
> - **VP → VP PP**
> - **NP → NP PP**
> - **PP → P NP**
>
> **Here are five verb phrases:**
>
> **(1) watched the comet from the roof with my telescope**
>
> **(2) watched the comet from the park across the street**
>
> **(3) watched a video by the BBC about the comet**
>
> **(4) watched a video about the expedition to the comet**
>
> **(5) watched a video about the comet on my mobile**
>
> ```text
> (A) [VP [VP V NP] [PP P [NP NP PP]]]
> (B) [VP [VP V [NP NP PP]] PP]
> (C) [VP V [NP NP [PP P [NP NP PP]]]]
> (D) [VP V [NP [NP NP PP] PP]]
> (E) [VP [VP [VP V NP] PP] PP]
> ```
>
> Figure 1: the five partial trees, as bracketings.
>
> **Figure 1 shows five partial trees. Match the phrases to the trees which best capture their meanings. You may find it helpful to ask yourself questions such as "where did this event happen?", "how was it done?", "what was watched?".** *(Edinburgh ANLP Tutorial 3, Ex. 2)*
>
> Method:
>
> 1. read each bracketing as a tree: [X a b] = node X over children a, b → where PP₁ (first PP) and PP₂ (second PP) hang:
>
> | Tree | PP₁ attaches to | PP₂ attaches to |
> |---|---|---|
> | A | VP | NP inside PP₁ |
> | B | object NP | VP |
> | C | object NP | NP inside PP₁ |
> | D | object NP | object NP |
> | E | VP | VP |
>
> 2. per phrase, each PP: where / how / when → **VP**; which one / what about → the **NP** it describes
> 3. the pair (PP₁, PP₂) → the one tree with it:
>
> | VP | Tree | Each PP attaches to |
> |---|---|---|
> | (1) | **E** | from the roof → VP: where<br>with my telescope → VP: how |
> | (2) | **A** | from the park → VP: where<br>across the street → NP the park |
> | (3) | **D** | by the BBC → NP a video<br>about the comet → NP a video |
> | (4) | **C** | about the expedition → NP a video<br>to the comet → NP the expedition |
> | (5) | **B** | about the comet → NP a video<br>on my mobile → VP: how |

> [!NOTE]
>
> **Q. In English, conjunctions often create attachment ambiguity, as in the sentence *I like green eggs and ham*. The ambiguity inside the noun phrase here could be captured by the following two context-free grammar rules, where Nom is a nominal (noun-like) category:**
>
> - **Nom → Adj Nom**
> - **Nom → Nom Conj Nom** *(Edinburgh ANLP Tutorial 3, Ex. 1)*
>
> **a) Write down two paraphrases of *I like green eggs and ham*, where each paraphrase unambiguously expresses one of the meanings.**
>
> 1. I like ham and green eggs.
> 2. I like green eggs and green ham.
>
> **b) Draw two parse trees for just the Nom part of the sentence, illustrating the ambiguity. You'll also need to use a rule Nom → N. Which tree goes with which paraphrase?**
>
> **Tree 1**, Nom → Nom Conj Nom at the root: green modifies eggs only → paraphrase 1.
>
> ```text
>          Nom
>    ┌──────┼───────┐
>   Nom    Conj    Nom
>  ┌─┴──┐   │       │
> Adj  Nom and      N
>  │    │           │
> green N          ham
>       │
>      eggs
> ```
>
> **Tree 2**, Nom → Adj Nom at the root: green modifies eggs and ham → paraphrase 2.
>
> ```text
>       Nom
>   ┌────┴─────┐
>  Adj        Nom
>   │    ┌─────┼─────┐
> green Nom   Conj  Nom
>        │     │     │
>        N    and    N
>        │           │
>       eggs        ham
> ```

## 12. Word Meaning and Vectors

- ==**Distributional hypothesis**==: words in similar contexts tend to have similar meanings
- ==**Term-document matrix**==: word × document counts → a document = a column vector

<img src="assets/lec11-document-space.png" alt="Plays as vectors over the counts of fool (x) and battle (y): As You Like It [36, 1] and Twelfth Night [58, 0] point along fool, Julius Caesar [1, 7] and Henry V [4, 13] along battle" style="zoom:35%;" />

- ==**Term-term matrix**==: word × context-word counts → a word = a row vector

<img src="assets/lec11-word-space.png" alt="Words as vectors over the contexts data (x) and computer (y): digital [1683, 1670] and information [3982, 3325] point in similar directions" style="zoom:35%;" />

- ==**One-hot**== vector: a single 1 → all orthogonal, no graded similarity
- ==**Embedding**==: a short, dense, learned vector
  - ==**static**== (word2vec): one vector per word
  - ==**contextual**==: one vector per occurrence

## 13. TF-IDF

- raw counts ↑ for words in every document (the, it) → uninformative
  → ==**TF-IDF**==: frequency in the document × rarity across documents

> [!NOTE]
>
> **Q. 1.8 [2] Which statement is incorrect?**
>
> A) Term Frequency is represented, for each document, by the count or normalized frequency of each word (e.g., $\text{tf}(t, d) = \text{count}(t, d)$ or $\frac{\text{count}(t, d)}{\lvert d \rvert}$).
>
> B) Inverse Document Frequency is typically defined as $\text{idf}(t) = \log\frac{N}{\text{df}(t)}$ (with common smoothed variants), where $N$ is the number of documents and $\text{df}(t)$ is the number of documents containing $t$.
>
> **C) TF-IDF is the normalized Term Frequency to give higher weight to the words that frequently appear in any documents.**
>
> D) Under the distributional hypothesis, common word-representation approaches include count-based methods such as TF-IDF and predictive embedding methods such as word2vec. *(2025 midterm, seminar 2)*
>
> A) ✅: count or length-normalized count
>
> B) ✅: the idf definition, smoothed variants exist
>
> C) ❌: words in many documents get **lower** weight
>
> D) ✅: TF-IDF counts, word2vec predicts

> [!NOTE]
>
> **Q. 6 (a) [6 points] [TF-IDF] Consider a small document collection with $\boldsymbol{N = 4}$ documents:**
>
> - **Document 1: "apple banana apple"**
> - **Document 2: "banana cherry"**
> - **Document 3: "apple date"**
> - **Document 4: "banana apple"**
>
> **The term frequency $\boldsymbol{\text{TF}(t, d)}$ is defined as the number of times term $\boldsymbol{t}$ appears in document $\boldsymbol{d}$. The inverse document frequency $\boldsymbol{\text{IDF}(t)}$ is defined as:**
>
> $$
> \text{IDF}(t) = \log_{10}\left(\frac{N}{\text{df}_t}\right)
> $$
>
> **where $\boldsymbol{\text{df}_t}$ is the number of documents containing term $\boldsymbol{t}$.**
>
> **For the term "apple", compute $\boldsymbol{\text{df}_\textbf{apple}}$ and then $\boldsymbol{\text{IDF}(\textbf{apple})}$. In Document 1, compute $\boldsymbol{\text{TF}(\textbf{"apple"}, \textbf{Document 1})}$ and then the TF-IDF score for "apple".**
>
> **Use the following approximate logarithm values if needed: $\boldsymbol{\log_{10}(1) = 0}$, $\boldsymbol{\log_{10}(2) \approx 0.3010}$, $\boldsymbol{\log_{10}(3) \approx 0.4771}$, $\boldsymbol{\log_{10}(4) \approx 0.6021}$** *(2025 midterm, seminar 2)*
>
> $$
> \begin{aligned}
> \text{df}_\text{apple} &= 3 && \text{(docs 1, 3, 4)}\\
> \text{IDF(apple)} &= \log_{10}\frac{4}{3} = 0.6021 - 0.4771 = 0.1250\\
> \text{TF(apple, doc 1)} &= 2 && \text{(raw count)}\\
> \text{TF-IDF} &= 2 \times 0.1250 = \boldsymbol{0.25}
> \end{aligned}
> $$
>
> **2026: $\boldsymbol{N = 5}$, "cat dog cat", "dog bird", "cat fish", "dog cat", "bird fish", $\boldsymbol{\text{TF}(t, d) = \log_{10}(\text{count}(t, d) + 1)}$, the same IDF, "cat" in Document 1; $\boldsymbol{\log_{10}(5) \approx 0.6990}$** *(2026 midterm)*
>
> $$
> \begin{aligned}
> \text{df}_\text{cat} &= 3 && \text{(docs 1, 3, 4)}\\
> \text{IDF(cat)} &= \log_{10}\frac{5}{3} = 0.6990 - 0.4771 = 0.2219\\
> \text{TF(cat, doc 1)} &= \log_{10}(2 + 1) = 0.4771 && (\text{count} = 2)\\
> \text{TF-IDF} &= 0.4771 \times 0.2219 = \boldsymbol{0.1059}
> \end{aligned}
> $$

## 14. Cosine and PMI

- ==**Cosine similarity**==: dot product / vector lengths → the angle only
- ==**PMI**==: co-occurrence vs independence
  - ==**PPMI**==: negative PMI → 0

> [!NOTE]
>
> **Q. Using the co-occurrence counts below, compute $\boldsymbol{\cos(\textbf{cherry}, \textbf{strawberry})}$ and $\boldsymbol{\cos(\textbf{cherry}, \textbf{digital})}$ using only the pie and result dimensions:**
>
> - **cherry: result 9, pie 442**
> - **strawberry: result 1, pie 60**
> - **digital: result 85, pie 5**
>
> **Which pair is more similar, and does the result match your intuition about the words' meanings?** *(Jurafsky & Martin SLP3, Ex. 5.1)*
>
> $$
> \begin{aligned}
> \cos(\text{cherry}, \text{strawberry}) \\
> &= \frac{9 \times 1 + 442 \times 60}{\sqrt{9^2 + 442^2}\,\sqrt{1^2 + 60^2}}\\
> &= \frac{26529}{442.09 \times 60.01} = 0.99999\\
> \cos(\text{cherry}, \text{digital}) \\
> &= \frac{9 \times 85 + 442 \times 5}{\sqrt{9^2 + 442^2}\,\sqrt{85^2 + 5^2}}\\
> &= \frac{2975}{442.09 \times 85.15} = 0.079
> \end{aligned}
> $$
>
> ✅: **cherry, strawberry**, as their meanings:
>
> 1. cherry, strawberry: two fruits, mostly near pie → same direction
> 2. digital: mostly near result → nearly orthogonal to cherry

> [!NOTE]
>
> **Q. Show that cosine similarity is invariant to scaling: for any positive constant $\boldsymbol{c}$, $\boldsymbol{\cos(c\mathbf v, \mathbf w) = \cos(\mathbf v, \mathbf w)}$.**
>
> **Why is this a desirable property for a word-similarity metric, given how word frequency affects vector length?** *(Jurafsky & Martin SLP3, Ex. 5.2)*
>
> $$
> \begin{aligned}
> \cos(c\mathbf v, \mathbf w) &= \frac{(c\mathbf v) \cdot \mathbf w}{\lVert c\mathbf v\rVert\,\lVert\mathbf w\rVert}\\
> &= \frac{c\,(\mathbf v \cdot \mathbf w)}{c\,\lVert\mathbf v\rVert\,\lVert\mathbf w\rVert} && (c > 0)\\
> &= \cos(\mathbf v, \mathbf w)
> \end{aligned}
> $$
>
> Why desirable:
>
> 1. frequent word → large counts → **long vector** → large dot product with every word
> 2. cosine keeps only the **direction**: the distribution of contexts → frequency cancels

> [!NOTE]
>
> **Q. Compute $\boldsymbol{\textbf{PPMI}(\textbf{information}, \textbf{data})}$ from the co-occurrence counts below, pretending they encompass all the relevant words and contexts:**
>
> | | computer | data | result | pie | sugar | $\boldsymbol{\textbf{count}(w)}$ |
> |---|---|---|---|---|---|---|
> | cherry | 2 | 8 | 9 | 442 | 25 | 486 |
> | strawberry | 0 | 0 | 1 | 60 | 19 | 80 |
> | digital | 1670 | 1683 | 85 | 5 | 4 | 3447 |
> | information | 3325 | 3982 | 378 | 5 | 13 | 7703 |
> | $\text{count}(c)$ | 4997 | 5673 | 473 | 512 | 61 | 11716 |
>
> **Then compute the PPMI values of the whole table.** *(Jurafsky & Martin SLP3, App. J example)*
>
> $$
> \begin{aligned}
> \text{PMI}(w, c) &= \log_2\frac{\text{count}(w, c)\,\text{count}(\ast, \ast)}{\text{count}(w)\,\text{count}(c)}\\
> \text{PPMI}(\text{information}, \text{data}) &= \log_2\frac{3982 \times 11716}{7703 \times 5673}\\
> &= \log_2 1.0676 = \boldsymbol{0.0944}
> \end{aligned}
> $$
>
> | PPMI | computer | data | result | pie | sugar |
> |---|---|---|---|---|---|
> | cherry | 0 | 0 | 0 | 4.38 | 3.30 |
> | strawberry | 0 | 0 | 0 | 4.10 | 5.51 |
> | digital | 0.18 | 0.01 | 0 | 0 | 0 |
> | information | 0.02 | 0.09 | 0.28 | 0 | 0 |
>
> - cherry, strawberry: **highly associated** with pie, sugar
> - data: **mildly associated** with information
> - each 0: a negative PMI clipped or a zero count:
>
>   $$
>   \begin{gathered}
>   \text{PMI}(\text{cherry}, \text{computer}) = \log_2\frac{2 \times 11716}{486 \times 4997} = -6.70 \to 0\\
>   \text{PMI}(\text{strawberry}, \text{computer}) = \log_2 0 = -\infty \to 0
>   \end{gathered}
>   $$

## 15. Word2vec: CBOW and Skip-gram

<img src="assets/lec11-cbow-skipgram.png" alt="CBOW: the context words w(t-2), w(t-1), w(t+1), w(t+2) are summed to predict w(t); skip-gram: w(t) predicts each of them" style="zoom:35%;" />

- ==**Word2vec**==: a shallow network predicts words from words → its weights = the embeddings (self-supervised)

<img src="assets/lec11-skipgram-network.png" alt="Skip-gram network: one-hot input x_k (V-dim) times W (V×N) gives the hidden layer h (N-dim), then W' (N×V) gives one output layer per context word" style="zoom:35%;" />

> Figure: $V$ = vocabulary size, $N$ = embedding size, one output layer per context word.

- one-hot $x_k$ → $W^\top x_k$ = row $k$ of $W$ = $h$
  → the rows of $W$ = the input vectors (embeddings)

> [!NOTE]
>
> **Q. 1.9 [2] Which statement is incorrect?**
>
> A) Word2Vec is a prediction-based method for learning dense vector representations of words.
>
> **B) In the Skip-gram model, the center word is predicted from its surrounding context; the word embeddings are learned as the model's parameters.**
>
> C) In the Continuous Bag-of-Words (CBOW), the center word is predicted from its surrounding context; the word embeddings are learned as the model's parameters.
>
> D) Word2Vec models are trained in an unsupervised manner using raw text without manual labels. *(2025 midterm, seminar 2)*
>
> A) ✅: predict rather than count, dense vectors
>
> B) ❌: skip-gram: **centre → surrounding words**, B is CBOW
>
> C) ✅: CBOW: context → centre word
>
> D) ✅: **self-supervision**: raw text gives the labels

> [!NOTE]
>
> **Q. 6 b-1) [2 points] [Skip-gram] The vanilla Skip-gram model with full softmax is defined as:**
>
> $$
> p(y_c = j_c \mid w = k) = \frac{\exp(h^\top W'_{\cdot,j_c})}{\sum_{j=1}^{V}\exp(h^\top W'_{\cdot,j})}
> $$
>
> **where $\boldsymbol{h}$ is the hidden layer output, $\boldsymbol{W'}$ is the output weight matrix, and $\boldsymbol{V}$ is the vocabulary size.**
>
> **Consider the sentence: "The quick brown fox jumps." (Assume vocabulary limited to {quick, brown, fox, jumps}).**
>
> **For center word "fox" with window size $\boldsymbol{c = 1}$, list the context words.** *(2025 midterm, seminar 2)*
>
> ==brown, jumps==: pairs (fox, brown), (fox, jumps)
>
> **2026: "Small black dog runs quickly.", vocabulary {small, black, dog, runs, quickly}, center word "dog", window size $\boldsymbol{c = 2}$** *(2026 midterm)*
>
> ==small, black, runs, quickly==: never the centre word

> [!NOTE]
>
> **Q. 6 b-2) [4 points] [Skip-gram] Assume a simplified model with 2-dimensional vectors:**
>
> - **fox: $\boldsymbol{[0.1, 0.2]}$**
> - **brown: $\boldsymbol{[0.5, 0.6]}$**
> - **jumps: $\boldsymbol{[0.7, 0.8]}$**
>
> **Compute $\boldsymbol{p(\textbf{brown} \mid \textbf{fox})}$ using the softmax formula above. Show the dot products and the final probability (approximate $\boldsymbol{\exp(x) \approx 1 + x}$ for small $\boldsymbol{x}$ if needed).** *(2025 midterm, seminar 2)*
>
> $h = v_\text{fox}$, output vectors = all three, fox's own too (the 2026 key's convention):
>
> $$
> \begin{aligned}
> h^\top u_\text{fox} &= 0.01 + 0.04 = 0.05\\
> h^\top u_\text{brown} &= 0.05 + 0.12 = 0.17\\
> h^\top u_\text{jumps} &= 0.07 + 0.16 = 0.23\\
> p(\text{brown} \mid \text{fox}) &\approx \frac{1.17}{1.05 + 1.17 + 1.23} = \boldsymbol{0.339} && (e^x \approx 1 + x)
> \end{aligned}
> $$
>
> > brown and jumps only: $\frac{1.17}{2.40} = 0.4875$, exact $0.485$
>
> **2026: $\boldsymbol{h}$ = dog $\boldsymbol{[0.2, 0.3]}$, output vectors dog, black $\boldsymbol{[0.4, 0.5]}$, runs $\boldsymbol{[0.6, 0.7]}$, all three in the denominator, $\boldsymbol{p(\textbf{black} \mid \textbf{dog})}$; $\boldsymbol{e^{0.13} \approx 1.1388}$, $\boldsymbol{e^{0.23} \approx 1.2586}$, $\boldsymbol{e^{0.33} \approx 1.3910}$** *(2026 midterm)*
>
> $$
> \begin{aligned}
> h^\top u_\text{dog} &= 0.04 + 0.09 = 0.13\\
> h^\top u_\text{black} &= 0.08 + 0.15 = 0.23\\
> h^\top u_\text{runs} &= 0.12 + 0.21 = 0.33\\
> p(\text{black} \mid \text{dog}) &= \frac{1.2586}{1.1388 + 1.2586 + 1.3910}\\
> &= \frac{1.2586}{3.7884} = \boldsymbol{0.3322}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Skip-gram word2vec models the probability that word $\boldsymbol{o}$ is an "outside" word of the centre word $\boldsymbol{c}$, within its context window, by a softmax over dot products of outside vectors $\boldsymbol{u}$ and centre vectors $\boldsymbol{v}$:**
>$$
> P(O = o \mid C = c) = \frac{\exp(u_o^\top v_c)}{\sum_{w \in \text{Vocab}}\exp(u_w^\top v_c)}
> $$
> 
>**For one pair, the loss is $\boldsymbol{J_\textbf{naive-softmax}(v_c, o, U) = -\log P(O = o \mid C = c)}$.**
> 
>**The true distribution $\boldsymbol{y}$ is a one-hot vector with a 1 for the true outside word $\boldsymbol{o}$. The predicted distribution $\boldsymbol{\hat y}$ is $\boldsymbol{P(O \mid C = c)}$. Both have the vocabulary's length.**
> 
>**Prove that the naive-softmax loss is the same as the cross-entropy loss between $\boldsymbol{y}$ and $\boldsymbol{\hat y}$:**
> $$
>-\sum_{w \in \text{Vocab}} y_w\log(\hat y_w) = -\log(\hat y_o)
> $$
> 
> **Your answer should be one line.** *(Stanford CS224N 2024 A2 1(a))*
>
> $y$ one-hot → only $w = o$ survives:
>
> $$
>\begin{aligned}
> -\sum_{w \in \text{Vocab}} y_w\log(\hat y_w) &= -\underbrace{y_o}_{1}\log(\hat y_o)\\
> &= -\log P(O = o \mid C = c) = J_\text{naive-softmax}
> \end{aligned}
> $$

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

- ==**Analogy**==: one relation ≈ one constant vector offset ($v_\text{king} - v_\text{man} + v_\text{woman} \approx v_\text{queen}$)

<img src="assets/lec11-analogies.png" alt="Parallel offsets in embedding space: man to woman = king to queen, walking to walked = swimming to swam, each country to its capital" style="zoom:35%;" />

## 16. Negative Sampling

- ==**SGNS**==: binary classifier: observed (centre, context) pairs vs $K$ sampled noise pairs
  → $K + 1$ dot products per pair instead of $\lvert V \rvert$

> [!NOTE]
>
> **Q. 6 (c) [4 points] Short Answer. Briefly explain the differences between vanilla Skip-gram with full softmax and Skip-gram with Negative Sampling (SGNS), focusing on their training objectives and computational costs.** *(2026 midterm)*
>
> | | vanilla skip-gram | SGNS |
> |---|---|---|
> | objective | max log-likelihood of the observed pairs, softmax normalized over **all words** | **binary classification**: the observed pair (score ↑) vs $K$ noise pairs (scores ↓) |
> | cost per pair | $\lvert V \rvert$ scores, $O(\lvert V \rvert d)$: prohibitive | $K + 1$ scores, $O((K + 1)d)$, $K \ll \lvert V \rvert$ |
> | output | a normalized distribution | no normalized distribution |

> [!NOTE]
>
> **Q. Given the example sentence "I live in Maastricht" and a skip-gram model with a context of the two previous words and the two next words.** *(Maastricht KEN2570 2021 test exam)*
>
> **a) What are the training instances for the model? Give the input and output.**
>
> | Input | Output |
> |---|---|
> | I | live, in |
> | live | I, in, Maastricht |
> | in | I, live, Maastricht |
> | Maastricht | live, in |
>
> One instance per (input, output) pair:
>
> $$
> 2 + 3 + 3 + 2 = 10 \text{ instances}
> $$
>
> **b) If this were all the training data, would you benefit from using negative sampling with 10 samples? Explain why or why not.**
>
> ❌:
>
> $$
> \underbrace{K + 1 = 11}_{\text{SGNS scores per pair}} > \underbrace{\lvert V \rvert = 4}_{\text{full-softmax scores per pair}}
> $$
>
> 1. negative sampling pays off only if $K + 1 \ll \lvert V \rvert$
> 2. 10 draws from 4 words: repeats, mostly true context words

> [!NOTE]
>
> **Q. The negative sampling loss is an alternative to the naive-softmax loss.**
>
> **$\boldsymbol{K}$ negative samples $\boldsymbol{w_1, \dots, w_K}$ are drawn from the vocabulary, with outside vectors $\boldsymbol{u_{w_1}, \dots, u_{w_K}}$.**
>
> **Assume they are distinct ($\boldsymbol{i \ne j \Rightarrow w_i \ne w_j}$) and $\boldsymbol{o \notin \{w_1, \dots, w_K\}}$.**
>
> **For a centre word $\boldsymbol{c}$ and an outside word $\boldsymbol{o}$:**
>
> $$
> \begin{aligned}
> J_\text{neg-sample}(v_c, o, U) &= -\log(\sigma(u_o^\top v_c))\\
> &\quad - \sum_{s=1}^{K}\log(\sigma(-u_{w_s}^\top v_c))
> \end{aligned}
> $$
>
> **$\boldsymbol{\sigma}$ is the sigmoid, with $\boldsymbol{\frac{d\sigma(x)}{dx} = \sigma(x)(1 - \sigma(x))}$.** *(Stanford CS224N 2024 A2 1(h), Jurafsky & Martin SLP3 Ex. 5.3)*
>
> **(i) Compute the partial derivatives of $\boldsymbol{J_\textbf{neg-sample}}$ with respect to $\boldsymbol{v_c}$, $\boldsymbol{u_o}$ and the $\boldsymbol{s}$-th negative sample $\boldsymbol{u_{w_s}}$, in terms of $\boldsymbol{v_c}$, $\boldsymbol{u_o}$ and $\boldsymbol{u_{w_s}}$, $\boldsymbol{s \in [1, K]}$.**
>
> $$
> \begin{aligned}
> \frac{d}{dx}\left[-\log\sigma(x)\right] &= -\frac{\sigma(x)(1 - \sigma(x))}{\sigma(x)} = \sigma(x) - 1\\
> \frac{d}{dx}\left[-\log\sigma(-x)\right] &= \frac{\sigma(-x)(1 - \sigma(-x))}{\sigma(-x)} && \text{(chain rule)}\\
> &= 1 - \sigma(-x) = \sigma(x)\\
> \nabla_{v_c}(u^\top v_c) &= u \qquad \nabla_{u}(u^\top v_c) = v_c && \text{(chain rule)}\\
> \frac{\partial J}{\partial v_c} &= (\sigma(u_o^\top v_c) - 1)\,u_o\\
> &\quad + \sum_{s=1}^{K}\sigma(u_{w_s}^\top v_c)\,u_{w_s}\\
> \frac{\partial J}{\partial u_o} &= (\sigma(u_o^\top v_c) - 1)\,v_c\\
> \frac{\partial J}{\partial u_{w_s}} &= \sigma(u_{w_s}^\top v_c)\,v_c
> \end{aligned}
> $$
>
> → $\delta_+ = \sigma(u_o^\top v_c) - 1$, $\delta_s = \sigma(u_{w_s}^\top v_c)$: each $\sigma(\text{score}) - \text{label}$
>
> **(ii) Which quantity could you reuse, stored once, among the three partial derivatives to minimize duplicate computation? Write it in terms of $\boldsymbol{U_{o,\{w_1, \dots, w_K\}} = [u_o, -u_{w_1}, \dots, -u_{w_K}]}$, the outside vectors stacked as columns, and $\boldsymbol{\mathbf 1}$, a $\boldsymbol{(K + 1) \times 1}$ vector of 1's.**
>
> The $K + 1$ errors, by $\sigma(-x) - 1 = -\sigma(x)$:
>
> $$
> \sigma(U_{o,\{w_1, \dots, w_K\}}^\top v_c) - \mathbf 1 = \begin{bmatrix} \sigma(u_o^\top v_c) - 1\\ \sigma(-u_{w_1}^\top v_c) - 1\\ \vdots\\ \sigma(-u_{w_K}^\top v_c) - 1 \end{bmatrix} = \begin{bmatrix} \delta_+\\ -\delta_1\\ \vdots\\ -\delta_K \end{bmatrix}
> $$
>
> $$
> \begin{gathered}
> \frac{\partial J}{\partial v_c} = U_{o,\{w_1, \dots, w_K\}}\left(\sigma(U_{o,\{w_1, \dots, w_K\}}^\top v_c) - \mathbf 1\right) \\
> \frac{\partial J}{\partial u_o} = \delta_+v_c \\
> \frac{\partial J}{\partial u_{w_s}} = \delta_s v_c
> \end{gathered}
> $$
>
> **(iii) Describe with one sentence why this loss is much more efficient to compute than the naive-softmax loss.**
>
> $K + 1$ scores instead of all $\lvert V \rvert$ in the softmax denominator:
>
> $$
> O((K + 1)d) \ll O(\lvert V \rvert d)
> $$

> [!NOTE]
>
> **Q. Now drop the assumption that the $\boldsymbol{K}$ sampled words are distinct: $\boldsymbol{w_i = w_j}$ may hold for $\boldsymbol{i \ne j}$. Still $\boldsymbol{o \notin \{w_1, \dots, w_K\}}$, with the same loss:**
>
> $$
> \begin{aligned}
> J_\text{neg-sample}(v_c, o, U) &= -\log(\sigma(u_o^\top v_c))\\
> &\quad - \sum_{s=1}^{K}\log(\sigma(-u_{w_s}^\top v_c))
> \end{aligned}
> $$
>
> **Compute the partial derivative of $\boldsymbol{J_\textbf{neg-sample}}$ with respect to a negative sample $\boldsymbol{u_{w_s}}$, in terms of $\boldsymbol{v_c}$ and $\boldsymbol{u_{w_s}}$, $\boldsymbol{s \in [1, K]}$.**
>
> **Hint: break the sum in the loss into a sum over the sampled words equal to $\boldsymbol{w_s}$ and a sum over those not equal to $\boldsymbol{w_s}$.** *(Stanford CS224N 2024 A2 1(i))*
>$$
> \begin{aligned}
> J &= -\log\sigma(u_o^\top v_c) - \sum_{\substack{j=1\\ w_j = w_s}}^{K}\log\sigma(-u_{w_s}^\top v_c)\\
> &\quad - \sum_{\substack{j=1\\ w_j \ne w_s}}^{K}\log\sigma(-u_{w_j}^\top v_c)\\
> \frac{\partial J}{\partial u_{w_s}} &= \sum_{\substack{j=1\\ w_j = w_s}}^{K}\sigma(u_{w_s}^\top v_c)\,v_c\\
> &= \lvert\{j : w_j = w_s\}\rvert\,\sigma(u_{w_s}^\top v_c)\,v_c
> \end{aligned}
> $$
> 
>- $\lvert\{j : w_j = w_s\}\rvert$ = # draws equal to $w_s$, each adding to the same column of $W'$
> - only the middle sum contains $u_{w_s}$ → the other terms give 0

## 17. Downstream Use and Comparison

> [!NOTE]
>
> **Q. 2.1 [2] Short answers using all the given keywords.**
>
> **Explain "how word2vec is designed and adopted in the downstream tasks" using the following keywords: "distributional hypothesis" and "embedding vectors".** *(2024 final)*
>
> **Design**:
>
> 1. **distributional hypothesis**: similar contexts → similar meanings → learn a word from its context window
> 2. a shallow network **predicts rather than counts**: CBOW context → centre word, skip-gram centre word → each context word
> 3. **self-supervised** on raw text: corpus pairs = positives, negative sampling = noise words, no human labels
> 4. trained input matrix $W$, $\lvert V \rvert \times d_\text{emb}$: row $w$ = the **embedding vector** $v_w$
>    - **short and dense**: $d_\text{emb}$ = 50–1000
>    - similar contexts → nearby vectors: high cosine, analogies as vector offsets
>
> **Adoption in downstream tasks**:
>
> 1. **embedding vector** $v_w = W^\top x_w$ replaces the sparse one-hot input feature
> 2. pretrained vectors **initialize the embedding layer**, the first layer: sentence classification, POS tagging, NER, machine translation
> 3. fixed or fine-tuned on the task's labels
> 4. most useful when **labeled downstream data is limited**: meanings already learned from unlabeled text

> [!NOTE]
>
> **Q. 6 (c) [3 points] [Comparison] Briefly compare TF-IDF and Skip-gram in terms of word representation, including at least three points such as representation form, computational basis, and application advantages.** *(2025 midterm, seminar 2)*
>
> | | TF-IDF | Skip-gram |
> |---|---|---|
> | representation form | **sparse, long**: one dimension per document or word<br>each dimension interpretable | **dense, short**: $d_\text{emb}$ = 50–1000<br>learned dimensions |
> | computational basis | **count-based**: counts, tf, idf<br>no training | **prediction-based**: a network predicts context words<br>trained by gradient descent, self-supervised |
> | what it captures | how important a term is to a document | semantic similarity, synonymy, analogies |
> | application advantages | simple, fast, interpretable<br>retrieval, keyword weighting, document similarity | generalizes, car $\approx$ automobile<br>features for downstream NLP tasks |
> | limits | car and automobile stay distinct dimensions | needs a large corpus and training |
> | distributional hypothesis, one static vector per word, word order ignored | ✅ | ✅ |

> [!NOTE]
>
> **Q. Gensim's `word2vec-google-news-300`:**
>
> - **Sentence 1: Tonight, I will make the evening meal.**
> - **Sentence 2: I am going to make dinner tonight.** *(HW3)*
>
> **1. (a) `model.most_similar('speech', topn=5)`**
>
> Top 5 cosines: speeches 0.6758, keynote_speech 0.6579, speach 0.6468, remarks 0.6410, Speech 0.6331
>
> **(b) The analogy `king - male + female`: `model.most_similar(positive=['king', 'female'], negative=['male'], topn=3)`. Is 'queen' in the top three?**
>
> **Analogy** offset of unit vectors, top 3 $w \notin \{\text{king, male, female}\}$ by
>
> $$
> \cos(v_\text{king} - v_\text{male} + v_\text{female},\ v_w)
> $$
>
> - output: queen 0.6661, kings 0.5983, monarch 0.5867 → queen ✅, in first place
> - one relation ≈ one constant offset
>
> **2. `model.n_similarity(words1, words2)` on lowercase `[a-z]+` tokens minus out-of-vocabulary ones: token lists, removed tokens?**
>
> - words1 = tonight, i, will, make, the, evening, meal
> - words2 = i, am, going, make, dinner, tonight
> - removed: **to**
>
> $$
> \cos\Big(\frac{1}{7}\sum_{w \in \text{words1}} v_w,\ \frac{1}{6}\sum_{w \in \text{words2}} v_w\Big)
> $$
>
> - output: **0.8603**
>
> > handout: unit vectors averaged, gensim averages the raw ones
>
> **3. `jaccard_similarity`: `set(sentence.lower().split())` → `len(intersection) / len(union)`. Explain how it measures similarity. Give the intersection, the union, the exact fraction and the decimal value.**
>
> ==**Jaccard similarity**== of the exact token sets:
>
> ```python
> tokens1 = {'tonight,', 'i', 'will', 'make', 'the', 'evening', 'meal.'}
> tokens2 = {'i', 'am', 'going', 'to', 'make', 'dinner', 'tonight.'}
> ```
>
> $$
> \begin{aligned}
> J &= \frac{\lvert \text{tokens1} \cap \text{tokens2} \rvert}{\lvert \text{tokens1} \cup \text{tokens2} \rvert}\\
> &= \frac{\lvert \{\text{i, make}\} \rvert}{7 + 7 - 2} = \frac{2}{12} = \frac{1}{6} = \boldsymbol{0.1667}
> \end{aligned}
> $$
>
> **4. Compare the scores of 2 and 3. Why can they differ, in word meaning and in tokens?**
>
> | | `n_similarity` | Jaccard |
> |---|---|---|
> | meaning | similar contexts → close vectors<br>dinner ≈ evening meal | exact strings<br>dinner ≠ meal |
> | tokens | `[a-z]+`: tonight = tonight<br>OOV dropped | split: `tonight,` ≠ `tonight.`<br>all kept |
> | score | 0.8603 | $\frac{1}{6} = 0.1667$ |
