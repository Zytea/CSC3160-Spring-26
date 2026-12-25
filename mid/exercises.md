# Exercises: the 2024 and 2025 Midterms and the 2024 Final

Questions and answers in the order of the exam PDFs, Lec 1–11 only.

## Midterm 2024

### Question 1

#### 1.1

> [!NOTE]
>
> **Q. 1.1 [2] There is a signal as in the figure below.**
>
> <img src="../lec/assets/lec02-mid25-signal.png" alt="A sine wave with 4 cycles marked in the first 20 ms and 20 cycles in 100 ms" style="zoom:50%;" />
>
> **Which of the following statements is true?**
>
> a) Frequency of the signal is 50Hz.
>
> b) Frequency of the signal is 100Hz.
>
> **c) Frequency of the signal is 200Hz**
>
> d) Frequency of the signal is 1000Hz *(2024 midterm)*
>
> **c)**: 4 cycles in 20 ms:
>
> $$
> f = \frac{\#\text{cycles}}{\text{duration}} = \frac{4}{0.02\ \text{s}} = \boldsymbol{200\ \textbf{Hz}}
> $$

#### 1.2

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
> **c)**
>
> a) ❌: pitch is the **perception** of $F_0$
>
> b) ❌: $F_0$ is **physical** (Hz), pitch is **perceived**
>
> c) ✅: pitch rises with $F_0$
>
> d) ❌: higher $F_0$ → higher pitch

#### 1.3

> [!NOTE]
>
> **Q. 1.3 [2] Which of the following statements is incorrect?**
>
> a) The sampling is a process to convert continuous time axis to discrete time axis to sample voltage signal from the microphone.
>
> b) The quantization is a process to replace real number of the signal voltage with approximation from a finite set of discrete values.
>
> **c) If the speech signal has frequency range from 0 to f, the sampling frequency needs lower than 2f**
>
> d) If the speech signal has frequency range from 0 to f, the sampling frequency needs to be higher than 2f. *(2024 midterm)*
>
> **c)**
>
> a) ✅: sampling discretizes the **time** axis
>
> b) ✅: quantization discretizes the **amplitude**
>
> c) ❌: $f_s < 2f$ → **aliasing**
>
> d) ✅: Nyquist: $f_s > 2f$

#### 1.4

> [!NOTE]
>
> **Q. 1.4 Young listener and aged listener perceive the same loudness.**
>
> a) True
>
> **b) False** *(2024 midterm)*
>
> **b)**: hearing thresholds **rise with age, most at high frequencies** → the same sound is heard **less loud** by the aged listener, its high components may be inaudible.

#### 1.5

> [!NOTE]
>
> **Q. 1.5 [2] Which of the following statement is correct?**
>
> a) The sampling rate is not related for digital recording of the song.
>
> b) 8 kHz sampling rate is appropriate for digital recording someone's song in commercial quality.
>
> c) 200 kHz sampling rate is appropriate for commercial digital recording since music instruments has higher frequency.
>
> **d) 44 kHz or 48kHz sampling rate is appropriate for digital recording someone's song in commercial quality.** *(2024 midterm)*
>
> **d)**: hearing reaches 20 kHz → $f_s > 2 \times 20\ \text{kHz} = 40$ kHz
>
> a) ❌: $f_s$ fixes the highest recorded frequency $\frac{f_s}{2}$
>
> b) ❌: telephone quality, everything above 4 kHz is lost
>
> c) ❌: content above 20 kHz is inaudible: no gain, over 4× the data

#### 1.6

> [!NOTE]
>
> **Q. 1.6 [2] Which of the following statements is incorrect?**
>
> a) Frequency analysis is one promising way to analyze speech signals.
>
> b) Speech signals change their characteristics over time by changing fundamental frequency and vocal tract.
>
> **c) Short-time Fourier transform is not used in speech signal processing.**
>
> d) Frequency analysis is a similar process in the human auditory system. *(2024 midterm)*
>
> **c)**
>
> a) ✅: the spectrum shows harmonics and formants
>
> b) ✅: vocal folds change $F_0$, articulators change the vocal tract
>
> c) ❌: the STFT (spectrogram) is the standard speech analysis
>
> d) ✅: the basilar membrane also separates frequencies

#### 1.7

> [!NOTE]
>
> **Q. 1.7 [2] Which of the following statements is incorrect?**
>
> a) The source filter model assumes a convolutional relationship between the vocal fold/code excitation and the vocal tract filter.
>
> b) The speaker can change vowel sounds by changing vocal tract shape.
>
> **c) The source filter model is a model only for the vocal fold/code behavior.**
>
> d) The filter model represents the acoustic transfer function of the vocal tract and characterizes voiced sounds like vowels. *(2024 midterm)*
>
> **c)**
>
> a) ✅: $x = g * h$ in time ⟺ $X = GH$ in frequency
>
> b) ✅: tract shape → formants → vowel
>
> c) ❌: it models the source (vocal folds) **and** the filter (vocal tract)
>
> d) ✅: the filter is the vocal tract's transfer function

#### 1.8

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
> **b)**
>
> a) ✅: the consonant definition
>
> b) ❌: vocal tract = oral tract + **nasal tract**
>
> c) ✅: the phoneme definition
>
> d) ✅: syllables are units of **sound**

#### 1.9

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
> **d)**
>
> a) ✅: the morpheme definition
>
> b) ✅: dog-s (morphology) = more than one dog (syntax)
>
> c) ✅: re- + act + -ive + -ate
>
> d) ❌: a **book** (noun), will **book** (verb)

#### 1.10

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
> **b)**: VP → Verb PP, arrived + [under the leaking roof]
>
> a) ❌: NP, head elephant
>
> c) ❌: PP, under + NP

### Question 2

> [!NOTE]
>
> **Q. 2 [10 marks] Speech signal processing.** *(2024 midterm)*
>
> **a) [2] There is an audio of 1.5 seconds. The sampling rate is 16 kHz. Given that the frame shift is 0.01 seconds and the window size is 0.03 seconds, how many frames are from this file?**
>
> $$
> \begin{aligned}
> N_x &= 1.5 \times 16000 = 24000 \text{ samples}\\
> N_w &= 0.03 \times 16000 = 480\\
> N_h &= 0.01 \times 16000 = 160\\
> \#\text{frames} &= 1 + \left\lfloor \frac{N_x - N_w}{N_h} \right\rfloor\\
> &= 1 + \left\lfloor \frac{24000 - 480}{160} \right\rfloor = 1 + 147 = \boldsymbol{148}
> \end{aligned}
> $$
>
> **b) [2] Why is short-time Fourier analysis necessary for speech analysis?**
>
> Speech is **non-stationary**: its characteristics change over time as the **fundamental frequency** and the **vocal-tract shape** change, about 5–10 sounds per second. A Fourier transform of the whole utterance mixes all these sounds and loses **when** each frequency occurs. Over a **short window of 20–30 ms** speech is approximately **stationary**, so the signal is cut into short overlapping windowed frames (e.g. every 10 ms) and each frame is Fourier-transformed. The sequence of spectra, the **spectrogram**, shows how the harmonics and formants change over time.
>
> **c) [3] How is the Cepstrum of the speech spectrum obtained?**
>
> $g$: glottal source, $h$: vocal tract:
>
> $$
> \begin{aligned}
> x(t) &= g(t) * h(t) && \text{1. convolution}\\
> X(f) &= G(f)\,H(f) && \text{2. Fourier transform}\\
> \log\lvert X(f) \rvert &= \log\lvert G(f) \rvert + \log\lvert H(f) \rvert && \text{3. log}\\
> c(q) &= \mathcal{F}^{-1}\{\log\lvert X(f) \rvert\} && \text{4. inverse FT}\\
> &= c_g(q) + c_h(q)
> \end{aligned}
> $$
>
> The log turns the product into a sum; the cepstrum $c(q)$ is a function of the **quefrency** $q$, a time.
>
> **d) [3] How does the Cepstrum separate the speech source signal and vocal tract filter factors?**
>
> In the cepstrum the two factors **add**, $c = c_g + c_h$, and fall in **different quefrency ranges**:
>
> - **vocal-tract filter**: slowly varying spectral envelope (formants) → **low quefrencies**
> - **source**: fast harmonic ripple, $F_0$ apart → a **peak at high quefrency $\boldsymbol{q = T = \frac{1}{F_0}}$**, the pitch period
>
> **Liftering** keeps only the low or only the high quefrencies → the filter (envelope) or the source (pitch) alone.

### Question 3

> [!NOTE]
>
> **Q. 3 [7 marks] Given the word "international"** *(2024 midterm)*
>
> **a) [1] Decompose the word "international" into a syllable sequence.**
>
> **in-ter-na-tion-al**: 5 syllables
>
> **b) [1] Decompose the word "international" into a morpheme sequence.**
>
> **inter- + nation + -al**: 3 morphemes, prefix + root + suffix
>
> **c) [1] Describe the differences between syllable and morphome.**
>
> | | Syllable | Morpheme |
> |---|---|---|
> | unit of | **sound** (phonology) | **meaning** (morphology) |
> | built as | (onset) + vowel **nucleus** + (coda) | root + affixes |
> | meaning of its own | ❌ | ✅ the smallest unit of meaning |
> | international | 5 | 3 |
> | cats | 1 | 2: cat + -s |
>
> **d) [2] Describe the differences in word tokenization between Chinese and English?**
>
> | | English | Chinese |
> |---|---|---|
> | boundaries | **spaces** between words: split at spaces | **no spaces** → **word segmentation** needed |
> | difficulty | punctuation (already!), clitics (can't → ca + n't), multiword expressions (New York) | boundaries depend on **meaning**: 乒乓球拍 / 卖完了 vs 乒乓球 / 拍卖 / 完了<br>granularity has **no unique answer**: 姚明 / 进入 / 总决赛 vs single characters |
>
> **e) [2] Describe one example of the word normalization in English.**
>
> Map variant spellings to **one normal form**, counted as one word type: **"USA", "US" → "USA"**; likewise "CUHK-SZ", "CUHK(SZ)" → "CUHKSZ".

### Question 4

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

### Question 5

> [!NOTE]
>
> **Q. 5 [16 marks] Minimum Edit Distance**
>
> **The minimum edit distance between two strings, str1 and str2, is defined as the minimum number of insert, delete, or substitute operations required to transform str1 into str2. Given the distance rule for insertion, deletion, and substitution as follows:**
>
> $$
> D(i, j) = \min\begin{cases} D(i-1, j) + 2 & \text{(insertion)}\\ D(i, j-1) + 2 & \text{(deletion)}\\ D(i-1, j-1) + 3 & \text{if } X(i) \ne Y(j) \text{ (substitution)}\\ D(i-1, j-1) & \text{if } X(i) = Y(j) \end{cases}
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
> Borders $D(i, 0) = 2i$, $D(0, j) = 2j$; each cell = min(above + 2, left + 2, diagonal + 0 or 3). Bold = the optimal path:
>
> | | # | S | E | A | T |
> |---|---|---|---|---|---|
> | **#** | **0** | 2 | 4 | 6 | 8 |
> | **S** | 2 | **0** | 2 | 4 | 6 |
> | **L** | 4 | **2** | 3 | 5 | 7 |
> | **E** | 6 | 4 | **2** | 4 | 6 |
> | **E** | 8 | 6 | 4 | **5** | 7 |
> | **P** | 10 | 8 | 6 | 7 | **8** |
>
> **b) [4] Draw a line for the optimal path on the table.**
>
> $(0, 0) \to$ S/S $\searrow 0 \to$ L $\downarrow 2 \to$ E/E $\searrow 2 \to$ E/A $\searrow 5 \to$ P/T $\searrow 8$: the bold cells.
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
> ```text
> S L E E P
> | | | | |
> S * E A T
>   d   s s
> ```
>
> Minimum edit distance **8** = match S + **delete L** (2) + match E + **substitute E → A** (3) + **substitute P → T** (3).
>
> - the paper's recurrence calls the vertical step "insertion": read as SEAT → SLEEP, L is inserted; same table, path and distance

### Question 6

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
> **`[a-f1v-z]+`**
>
> - the character class holds exactly the highlighted characters: a–f, 1, v–z
> - every other character (2–9, g, h, l–r) ends a match → abcd1, ef, vxyz
>
> **b) Determine the matched strings. Given a regex (regular expression) and the string, please give the string matched by the pattern. You need to be careful when you specify the strings. Any ambiguous answer will not be considered.**
>
> **For example, if regex is "a" and string is "abcabc", you can specify the matched strings using underlines "<u>a</u>bc<u>a</u>bc" or dots "ábcábc":**
>
> **(b-1) [5] Question 1**
>
> - **regex: "[a-z]+"**
> - **string: "ab123cd456xy78zz"**
>
> <u>ab</u>123<u>cd</u>456<u>xy</u>78<u>zz</u>: 4 matches, ab, cd, xy, zz (`+` takes the whole run of letters)
>
> **(b-2) [5] Question 2 (Hint: "a|b" represents the match either "a" OR "b")**
>
> - **regex: "[ab]|[1-9]{2}"**
> - **string: "My name is Sho Inoue. I was born on 1997-05-01. I'm 27 years old."**
>
> My n<u>a</u>me is Sho Inoue. I w<u>a</u>s <u>b</u>orn on <u>19</u><u>97</u>-05-01. I'm <u>27</u> ye<u>a</u>rs old.
>
> 7 matches: a, a, b, 19, 97, 27, a
>
> - `[ab]`: one lowercase a or b
> - `[1-9]{2}`: two digits 1–9 → 1997 gives 19 and 97; 05 and 01 contain 0 → no match

### Question 7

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
> S in the top-right cell → the sentence is accepted; VP over "saw … telescope" has 2 derivations → 2 parses.
>
> **B. [6] Indicate the non-terminals and their corresponding productions used at each step (cell of the above table). Please relate each step to the cells of the table above.**
>
> | Step | Cell (words) | Production |
> |---|---|---|
> | 1 | I | N → I, NP → I |
> | 2 | saw | V → saw, VP → saw |
> | 3 | I saw | S → NP VP |
> | 4 | a | DET → a |
> | 5 | girl | N → girl, NP → girl |
> | 6 | a girl | NP → DET N |
> | 7 | saw a girl | VP → V NP |
> | 8 | I saw a girl | S → NP VP |
> | 9 | with | PREP → with |
> | 10 | a | DET → a |
> | 11 | telescope | N → telescope, NP → telescope |
> | 12 | a telescope | NP → DET N |
> | 13 | with a telescope | PP → PREP NP |
> | 14 | girl with a telescope | NP → NP PP |
> | 15 | a girl with a telescope | NP → NP PP |
> | 16 | saw a girl with a telescope | **VP → V NP** |
> | 17 | saw a girl with a telescope | **VP → VP PP** |
> | 18 | I saw a girl with a telescope | **S → NP VP** |
>
> **C. [4] Construct parse trees based on the parsing result. Here is an example for parsing tree of "I shot an elephant in my pajamas".**
>
> Parse 1, VP → V NP: the PP inside the object NP → **the girl has the telescope**.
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
> Parse 2, VP → VP PP: the PP attached to the VP → **I used the telescope to see the girl**.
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

## Midterm 2025

Q1.10 and Question 5 (N-gram language models, BERT) are left out: language models come after Lec 11.

### Question 1

#### 1.1

> [!NOTE]
>
> **Q. 1.1 [2] Which of the following statements is correct?**
>
> <img src="../lec/assets/lec02-mid25-signal.png" alt="A sine wave with 4 cycles marked in the first 20 ms and 20 cycles in 100 ms" style="zoom:50%;" />
>
> **Which of the following statements is true?**
>
> A) Frequency of the signal is 1000Hz
>
> **B) Frequency of the signal is 200Hz**
>
> C) Frequency of the signal is 100Hz.
>
> D) Frequency of the signal is 50Hz. *(2025 midterm)*
>
> **B)**: 4 cycles in 20 ms:
>
> $$
> f = \frac{\#\text{cycles}}{\text{duration}} = \frac{4}{0.02\ \text{s}} = \boldsymbol{200\ \textbf{Hz}}
> $$

#### 1.2

> [!NOTE]
>
> **Q. 1.2 [2] Which of the following statements is incorrect?**
>
> A) The sampling is a process to convert continuous time axis to discrete time axis to sample voltage signal from the microphone.
>
> B) The quantization is a process to replace real number of the signal voltage with approximation from a finite set of discrete values.
>
> **C) If the speech signal has a frequency range from 0 to f, the sampling frequency needs lower than 2f**
>
> D) If the speech signal has a frequency range from 0 to f, the sampling frequency needs to be higher than 2f. *(2025 midterm)*
>
> **C)**
>
> A) ✅: sampling discretizes the **time** axis
>
> B) ✅: quantization discretizes the **amplitude**
>
> C) ❌: $f_s < 2f$ → **aliasing**
>
> D) ✅: Nyquist: $f_s > 2f$

#### 1.3

> [!NOTE]
>
> **Q. 1.3 [2] Which of the following statements is incorrect?**
>
> A) Frequency analysis is a process similar to the human auditory system.
>
> **B) Short-time Fourier transform is not used in speech signal processing.**
>
> C) Frequency analysis is one promising way to analyze speech signals.
>
> D) Speech signals change their characteristics over time by changing fundamental frequency and the vocal tract. *(2025 midterm)*
>
> **B)**
>
> A) ✅: the basilar membrane also separates frequencies
>
> B) ❌: the STFT (spectrogram) is the standard speech analysis
>
> C) ✅: the spectrum shows harmonics and formants
>
> D) ✅: vocal folds change $F_0$, articulators change the vocal tract

#### 1.4

> [!NOTE]
>
> **Q. 1.4 [2] Which of the following statements is correct?**
>
> A) The source filter model assumes an additive relationship between the vocal fold/code excitation and the vocal tract filter.
>
> **B) The filter model represents the acoustic transfer function of the vocal tract and characterizes voiced sounds like vowels.**
>
> C) The speaker can change one vowel to another vowel sound by changing the vocal fold/code.
>
> D) The source filter model is a model only for the vocal fold/code behavior. *(2025 midterm)*
>
> **B)**
>
> A) ❌: **convolutional** ($X = GH$), additive only after the log
>
> B) ✅: transfer function → formants → vowel
>
> C) ❌: the vocal folds change $F_0$ (pitch), the **vocal-tract shape** changes the vowel
>
> D) ❌: it models the source **and** the filter

#### 1.5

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
> **B)**
>
> A) ❌: vocal tract = oral tract + nasal tract
>
> B) ✅: the phoneme definition
>
> C) ❌: closure defines **consonants**; vowels have no closure
>
> D) ❌: **phonological** "building blocks", not semantic

#### 1.6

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
> **D) Out-of-vocabulary words or new words cannot be dealt with by morpheme structure rules at all.** *(2025 midterm)*
>
> **D)**
>
> A) ✅: the morpheme definition
>
> B) ✅: dog-s (morphology) = more than one dog (syntax)
>
> C) ✅: a **book** (noun), will **book** (verb)
>
> D) ❌: morpheme rules handle new words **to some extent**: re- + act + -ive + -ate

#### 1.7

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
> D) None of the above *(2025 midterm)*
>
> **C)**: PP → PREP NP, under + [the leaking roof]
>
> A) ❌: NP, head elephant
>
> B) ❌: VP, arrived + PP

#### 1.8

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
> D) Under the distributional hypothesis, common word-representation approaches include count-based methods such as TF-IDF and predictive embedding methods such as word2vec. *(2025 midterm)*
>
> **C)**
>
> A) ✅: tf = count or length-normalized count
>
> B) ✅: the idf definition
>
> C) ❌: words appearing in **many** documents get **lower** weight: idf = 0 if in all documents
>
> D) ✅: TF-IDF counts, word2vec predicts

#### 1.9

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
> D) Word2Vec models are trained in an unsupervised manner using raw text without manual labels. *(2025 midterm)*
>
> **B)**
>
> A) ✅: predict rather than count, dense vectors
>
> B) ❌: skip-gram predicts the **context words from the centre word**; B describes CBOW
>
> C) ✅: CBOW: context → centre word
>
> D) ✅: raw text supplies the targets, no manual labels

### Question 2

> [!NOTE]
>
> **Q. Question 2 (Digital Speech Processing (15 points)): This question covers fundamental concepts in digital signal processing as applied to speech signals.** *(2025 midterm)*
>
> **(a) (3 points) An audio recording lasts 2 seconds with a sampling frequency of 22 kHz. If the window size is 2000 samples and the frame shift is 200 samples, how many frames are extracted from this audio file?**
>
> $$
> \begin{aligned}
> N_x &= 2 \times 22000 = 44000 \text{ samples}\\
> \#\text{frames} &= 1 + \left\lfloor \frac{N_x - N_w}{N_h} \right\rfloor\\
> &= 1 + \left\lfloor \frac{44000 - 2000}{200} \right\rfloor = 1 + 210 = \boldsymbol{211}
> \end{aligned}
> $$
>
> **(b) (3 points) What's the relation between the Nyquist frequency and sampling rate?**
>
> $$
> \text{Nyquist frequency} = \frac{f_s}{2}
> $$
>
> The Nyquist frequency is **half the sampling rate**: the highest frequency a signal sampled at $f_s$ can represent. Content above it is **aliased** to a lower frequency, so a signal with content up to $B$ needs $f_s > 2B$ (e.g. 16 kHz sampling keeps speech up to 8 kHz).
>
> **(c) (4 points) Briefly explain: what's the difference between a Hamming window and rectangular window?**
>
> | | Rectangular | Hamming |
> |---|---|---|
> | $w[n]$, $0 \le n \le N - 1$ | $1$ | $0.54 - 0.46\cos\frac{2\pi n}{N - 1}$ |
> | shape | **equal weight** on all samples, abrupt cut | **tapers** smoothly toward the edges (0.08) |
> | frame edges | **discontinuities** | nearly continuous |
> | main lobe | **narrow**: better frequency resolution | about **twice as wide** |
> | side lobes | **high**, 14 dB down: strong **spectral leakage** | **low**, more than 40 dB down: little leakage |
>
> The Hamming window trades a little frequency resolution for much less leakage → the standard window for speech frames.
>
> **(d) (5 points) Convolution is a mathematical way of combining two signals to form a third signal. Its equation is:**
>
> $$
> (F * G)[k] = \sum_{m=0}^{\infty} F[m] \cdot G[k-m]
> $$
>
> **Given two discrete signals $\boldsymbol{F}$ and $\boldsymbol{G}$ as shown in below figure, compute the convolution of $\boldsymbol{F}$ and $\boldsymbol{G}$ at $\boldsymbol{k = 0}$ and $\boldsymbol{k = 1}$. i.e., compute $\boldsymbol{(F * G)[0]}$ and $\boldsymbol{(F * G)[1]}$.**
>
> <img src="../lec/assets/lec05-mid25-convolution.png" alt="Stem plots: F[n] = 1 at n = 0, 1, 2; G[n] = 1 at n = 0 and 2 at n = 1" style="zoom:45%;" />
>
> $F = [1, 1, 1]$, $G = [1, 2]$, both from $n = 0$; $G[k - m] = 0$ for $k - m < 0$:
>
> $$
> \begin{aligned}
> (F * G)[0] &= F[0]\,G[0] = 1 \cdot 1 = \boldsymbol{1}\\
> (F * G)[1] &= F[0]\,G[1] + F[1]\,G[0] = 1 \cdot 2 + 1 \cdot 1 = \boldsymbol{3}
> \end{aligned}
> $$

### Question 3

> [!NOTE]
>
> **Q. Question 3 (Edit Distance (15 points)): The recurrence relation for edit distance is:**
>
> $$
> D(i, j) = \min\begin{cases} D(i-1, j) + 1\\ D(i, j-1) + 1\\ D(i-1, j-1) + \begin{cases} 2 & \text{if } X(i) \ne Y(j)\\ 0 & \text{if } X(i) = Y(j) \end{cases} \end{cases}
> $$
>
> *(2025 midterm)*
>
> **(a) (10 points) Construct and fill the edit distance table for "kitten" (rows) vs. "sitting" (columns) using the given recurrence. Requirement: Each table cell should contain a number indicating the edit distance up to that cell.**
>
> Borders $0, 1, 2, \dots$; each cell = min(above + 1, left + 1, diagonal + 0 or 2). Bold = the path of (b):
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
> k i t t e n *
> s i t t i n g
> s       s   i
> ```
>
> 1. **substitute k → s** (+2)
> 2. match i, t, t
> 3. **substitute e → i** (+2)
> 4. match n
> 5. **insert g** (+1)
>
> **(c) (2 points) State the edit distance you get. No explanation needed.**
>
> **5**

### Question 4

> [!NOTE]
>
> **Q. Question 4 (CKY Algorithm (20 points):): Analyze the given context-free grammar (CFG) and apply the CKY algorithm to parse the ambiguous sentence "The teacher helped the student with a book".**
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
> **Hint: Multiple interpretations are possible (e.g., the student has a book, or the teacher used a book to help). Full marks (20) are awarded for both parses; providing only one yields 10, 6 marks for parts A, B respectively (losing 2 mark per question).** *(2025 midterm)*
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
> S in the top-right cell → accepted; VP over "helped … book" has 2 derivations:
>
> - VP → V NP: helped + [the student with a book]
> - VP → VP PP: [helped the student] + [with a book]
>
> **B. [8 points] Construct parse trees based on the parsing result. Here is an example for parsing tree of "The dog chased the cat with a stick".**
>
> Parse 1, VP → V NP: the PP inside the object NP → **the student has a book**.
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
> Parse 2, VP → VP PP: the PP attached to the VP → **the teacher used a book to help**.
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

### Question 6

> [!NOTE]
>
> **Q. Question 6 [15 marks] (TF-IDF and Skip-gram): This question covers fundamental concepts in TF-IDF and Skip-gram as applied to natural language processing.** *(2025 midterm)*
>
> **(a) [6 points] [TF-IDF] Consider a small document collection with $\boldsymbol{N = 4}$ documents:**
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
> **Use the following approximate logarithm values if needed: $\boldsymbol{\log_{10}(1) = 0}$, $\boldsymbol{\log_{10}(2) \approx 0.3010}$, $\boldsymbol{\log_{10}(3) \approx 0.4771}$, $\boldsymbol{\log_{10}(4) \approx 0.6021}$**
>
> $$
> \begin{aligned}
> \text{df}_\text{apple} &= 3 && \text{(Documents 1, 3, 4)}\\
> \text{IDF(apple)} &= \log_{10}\frac{4}{3} = 0.6021 - 0.4771 = 0.1250\\
> \text{TF(apple, Document 1)} &= 2\\
> \text{TF-IDF} &= 2 \times 0.1250 = \boldsymbol{0.25}
> \end{aligned}
> $$
>
> **b-1) [2 points] [Skip-gram] The vanilla Skip-gram model with full softmax is defined as:**
>
> $$
> p(y_c = j_c \mid w = k) = \frac{\exp(h^\top W'_{\cdot, j_c})}{\sum_{j=1}^{V}\exp(h^\top W'_{\cdot, j})}
> $$
>
> **where $\boldsymbol{h}$ is the hidden layer output, $\boldsymbol{W'}$ is the output weight matrix, and $\boldsymbol{V}$ is the vocabulary size.**
>
> **Consider the sentence: "The quick brown fox jumps." (Assume vocabulary limited to {quick, brown, fox, jumps}).**
>
> **For center word "fox" with window size $\boldsymbol{c = 1}$, list the context words.**
>
> **brown, jumps**: one word on each side → training pairs (fox, brown), (fox, jumps)
>
> **b-2) [4 points] [Skip-gram] Assume a simplified model with 2-dimensional vectors:**
>
> - **fox: $\boldsymbol{[0.1, 0.2]}$**
> - **brown: $\boldsymbol{[0.5, 0.6]}$**
> - **jumps: $\boldsymbol{[0.7, 0.8]}$**
>
> **Compute $\boldsymbol{p(\textbf{brown} \mid \textbf{fox})}$ using the softmax formula above. Show the dot products and the final probability (approximate $\boldsymbol{\exp(x) \approx 1 + x}$ for small $\boldsymbol{x}$ if needed).**
>
> $h = v_\text{fox} = [0.1, 0.2]$, the softmax over the two context words:
>
> $$
> \begin{aligned}
> h^\top u_\text{brown} &= 0.1 \times 0.5 + 0.2 \times 0.6 = 0.17\\
> h^\top u_\text{jumps} &= 0.1 \times 0.7 + 0.2 \times 0.8 = 0.23\\
> p(\text{brown} \mid \text{fox}) &= \frac{e^{0.17}}{e^{0.17} + e^{0.23}} \approx \frac{1.17}{1.17 + 1.23}\\
&= \frac{1.17}{2.40} = \boldsymbol{0.4875}
> \end{aligned}
> $$
>
> **(c) [3 points] [Comparison] Briefly compare TF-IDF and Skip-gram in terms of word representation, including at least three points such as representation form, computational basis, and application advantages.**
>
> | | TF-IDF | Skip-gram |
> |---|---|---|
> | representation form | **sparse, long** vectors: one dimension per document or word, interpretable | **dense, short** vectors: $d$ = 50–1000 learned dimensions |
> | computational basis | **count-based**: term counts × idf, no training | **prediction-based**: a neural network trained to predict context words |
> | application advantages | simple, fast, interpretable: document retrieval, keyword weighting | captures **semantic similarity** (car ≈ automobile), analogies; good features for downstream NLP tasks |

## Final 2024

Only Q1.7, Q1.10, Q2.1 and Q5 are in scope; the rest covers lectures after Lec 11.

### Question 1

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
> **c.**
>
> a) ✅: the targets come from the data itself, no manual labels
>
> b) ✅: the word2vec definition
>
> c) ❌: BERT is an **encoder only**
>
> d) ✅: masked prediction of discrete codes

#### 1.10

> [!NOTE]
>
> **Q. 10. Which of the following statements is incorrect?**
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
> **e.**
>
> a) ✅: sampling discretizes the time axis
>
> b) ✅: $x = g * h$
>
> c) ✅: non-stationary → short-time analysis
>
> d) ✅: DP table → minimum distance, backtracking → alignment
>
> e) ❌: CKY requires **Chomsky Normal Form**: convert the grammar first

### Question 2

> [!NOTE]
>
> **Q. 2.1 [2] Short answers using all the given keywords.**
>
> **Explain "how word2vec is designed and adopted in the downstream tasks" using the following keywords: "distributional hypothesis" and "embedding vectors".** *(2024 final)*
>
> **Design.** word2vec is based on the **distributional hypothesis**: words that occur in similar contexts have similar meanings. Instead of counting co-occurrences, a shallow neural network is trained on raw text to **predict context**: CBOW predicts the centre word from its surrounding words, skip-gram predicts each surrounding word from the centre word (with negative sampling: real word–context pairs vs randomly sampled noise words). The training is self-supervised, with no human labels. After training, each row of the input weight matrix is a word's **embedding vector**: short and dense ($d$ = 50–1000), and words with similar contexts get nearby vectors (high cosine similarity).
>
> **Adoption.** The pretrained **embedding vectors** replace sparse one-hot inputs: they initialize the **first (embedding) layer** of a downstream model, such as text classification, POS tagging, named entity recognition or machine translation, and are kept fixed or fine-tuned with the task's labels. This helps most when labeled task data is limited.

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
>
>     $$
>     W^\top = \begin{bmatrix} -1.0 & 1.0 & -3.0 & 2.0 & 0.5 & 2.0 & -1.0 & 1.0 & -1.0 & 0.5 & -1.0\\ -5.0 & 2.0 & -2.0 & -2.0 & 0.25 & 3.0 & 3.0 & 2.0 & -1.0 & -0.75 & 3.0\\ -2.0 & 4.0 & 1.0 & 3.0 & 1.0 & 4.0 & -3.0 & 3.0 & 0.0 & 0.25 & -2.0 \end{bmatrix}
>     $$
>
> - **Output Embedding Matrix: $\boldsymbol{U \in \mathbb{R}^{N \times V}}$**
>   - **We will consider the following matrix $\boldsymbol{U}$.**
>
>     $$
>     U = \begin{bmatrix} 0 & 0 & 0 & 0 & 2 & 0 & 0 & 0 & 0 & 3 & 0\\ 0 & 0 & 0 & 0 & -1 & 0 & 0 & 0 & 1 & 2 & 0\\ 0 & 0 & 0 & 0 & 4 & 0 & 0 & 0 & -4 & 4 & 0 \end{bmatrix}
>     $$
>
> - **Context vector of Words: $\boldsymbol{v_t \in \mathbb{R}^N}$**
>   - **Definition: $\boldsymbol{v_t = W^\top x_t}$**
> - **Word embedding of Words: $\boldsymbol{h_t \in \mathbb{R}^N}$**
>   - **Definition: $\boldsymbol{h_t = \frac{1}{2C}\sum_{w=1}^{C}(v_{t-w} + v_{t+w})}$**
> - **Output Scores and Probability $\boldsymbol{y_{t1}, y_{t2} \in \mathbb{R}^V}$**
>   - **Definition: output score $\boldsymbol{y_{t1} = U^\top h_t}$**
>   - **Definition: output probability $\boldsymbol{y_{t2} = \textbf{Softmax}(y_{t1})}$** *(2024 final)*
>
> $v$ of a word = its column of $W^\top$ (vocabulary order); output vector of a word = its column of $U$, non-zero only for juicy $(2, -1, 4)$, smelly $(0, 1, -4)$, sweet $(3, 2, 4)$.
>
> **(a) [4] Calculate the word embedding $\boldsymbol{h_t}$ of words "sweet", "juicy", and "smelly" based on the following three sentences.**
>
> - **Sentence 1: "raisin is sweet and purple"**
> - **Sentence 2: "pineapple is juicy and yellow"**
> - **Sentence 3: "durian is smelly and yellow"**
>
> $C = 2$: the 2 words on each side, $\frac{1}{2C} = \frac14$:
>
> $$
> \begin{aligned}
> h_\text{sweet} &= \tfrac14(v_\text{raisin} + v_\text{is} + v_\text{and} + v_\text{purple})\\
> &= \tfrac14[(1, 2, 3) + (2, -2, 3)\\
> &\qquad + (-1, -5, -2) + (-1, 3, -3)]\\
> &= \tfrac14(1, -2, 1) = \boldsymbol{(0.25, -0.5, 0.25)}\\
> h_\text{juicy} &= \tfrac14(v_\text{pineapple} + v_\text{is} + v_\text{and} + v_\text{yellow})\\
> &= \tfrac14[(2, 3, 4) + (2, -2, 3)\\
> &\qquad + (-1, -5, -2) + (-1, 3, -2)]\\
> &= \tfrac14(2, -1, 3) = \boldsymbol{(0.5, -0.25, 0.75)}\\
> h_\text{smelly} &= \tfrac14(v_\text{durian} + v_\text{is} + v_\text{and} + v_\text{yellow})\\
> &= \tfrac14[(-3, -2, 1) + (2, -2, 3)\\
> &\qquad + (-1, -5, -2) + (-1, 3, -2)]\\
> &= \tfrac14(-3, -6, 0) = \boldsymbol{(-0.75, -1.5, 0)}
> \end{aligned}
> $$
>
> **(b) [3] Using the word embedding, compute the distance of "juicy" and "smelly" from "sweet" and then determine which word is more similar to "sweet".**
>
> - **The distance is determined by the mean of the element-wise absolute value difference.**
>
> $$
> \begin{aligned}
> d(\text{juicy}, \text{sweet}) &= \tfrac13(\lvert 0.5 - 0.25 \rvert + \lvert -0.25 + 0.5 \rvert\\
> &\qquad + \lvert 0.75 - 0.25 \rvert)\\
> &= \tfrac13(0.25 + 0.25 + 0.5) = \boldsymbol{0.33}\\
> d(\text{smelly}, \text{sweet}) &= \tfrac13(\lvert -0.75 - 0.25 \rvert + \lvert -1.5 + 0.5 \rvert\\
> &\qquad + \lvert 0 - 0.25 \rvert)\\
> &= \tfrac13(1 + 1 + 0.25) = \boldsymbol{0.75}
> \end{aligned}
> $$
>
> $0.33 < 0.75$ → **juicy** is more similar to sweet.
>
> **(c) What is the most probable word that can be placed in {word} in "banana is {word} and yellow"**
>
> **(c-1) [2] What are the context words for {word}.**
>
> **banana, is, and, yellow**
>
> **(c-2) [3] Compute $\boldsymbol{y_1}$ of the target word.**
>
> $$
> \begin{aligned}
> h &= \tfrac14(v_\text{banana} + v_\text{is} + v_\text{and} + v_\text{yellow})\\
> &= \tfrac14[(1, 2, 4) + (2, -2, 3)\\
> &\qquad + (-1, -5, -2) + (-1, 3, -2)]\\
> &= \tfrac14(1, -2, 3) = (0.25, -0.5, 0.75)\\
> y_1 &= U^\top h:\\
> y_1[\text{juicy}] &= 2(0.25) - 1(-0.5) + 4(0.75) = 4\\
> y_1[\text{smelly}] &= 0(0.25) + 1(-0.5) - 4(0.75) = -3.5\\
> y_1[\text{sweet}] &= 3(0.25) + 2(-0.5) + 4(0.75) = 2.75
> \end{aligned}
> $$
>
> | | and | banana | durian | is | juicy | pineapple | purple | raisin | smelly | sweet | yellow |
> |---|---|---|---|---|---|---|---|---|---|---|---|
> | $y_1$ | 0 | 0 | 0 | 0 | **4** | 0 | 0 | 0 | −3.5 | 2.75 | 0 |
>
> **(c-3) [2] What is the most probable word.**
>
> - **Hint1: You only need to give the most probable word.**
> - **Hint2: You do not need to compute $\boldsymbol{y_2}$.**
>
> **juicy**: the largest score, 4, gives the largest softmax probability.
