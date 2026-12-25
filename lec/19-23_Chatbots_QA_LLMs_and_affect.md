# Lec 19–23: Chatbots, Question Answering, LLMs and Affect

## 0. Exam Facts

### 0.1 Dialogue Systems

| Conversation | Meaning |
|---|---|
| ==**Turn**== | one speaker's contribution, may contain **pauses** |
| ==**Barge-in**== | the user **interrupts** → the system **stops** and handles the new turn |
| ==**End-pointing**== | deciding whether the user **has stopped talking**, hard because people pause inside a turn |
| ==**Grounding**== | acknowledging that the hearer **has understood** ("OK", a repeat) → common ground |
| ==**Principle of closure**== | an action needs **evidence that it succeeded** |
| ==**Adjacency pair**== | a turn and its **expected reply**: question → answer, proposal → acceptance or rejection |
| ==**Clarification sub-dialogue**== | interrupts a pair to resolve an uncertainty |
| ==**Initiative**== | who controls the conversation: user, system or **mixed** (most human conversations, very hard for systems) |

==**Speech act**== (dialogue act): what a speaker **does with a turn**.

| Speech act | The speaker | Examples |
|---|---|---|
| ==**Constative**== | says that something **is the case** | answer, claim, confirm, deny, state |
| ==**Directive**== | tries to get the hearer **to do something** | ask, order, request, invite, advise |
| ==**Commissive**== | commits to a **future action** | promise, plan, vow, bet |
| ==**Acknowledgment**== | expresses an **attitude** toward the hearer | thank, greet, apologize |

| System | Goal |
|---|---|
| ==**Open-domain chatbot**== | an **open-ended conversation**, for fun or therapy |
| ==**Task-oriented dialogue system**== | helps the user **complete a task**, such as booking a flight |

| Chatbot | Type | Reply |
|---|---|---|
| ==**ELIZA**== | **rule-based** | simulates a **Rogerian psychologist**: matches a pattern, applies its response rule |
| ==**PARRY**== | **rule-based** | clinical psychology: simulates a **paranoid patient**, the first to pass the **Turing test** |
| ==**XiaoIce**== | **corpus-based** | **information retrieval**, combined with generation (hybrid) |
| ==**BlenderBot**== | **corpus-based** | **neural encoder-decoder** |

- ==**Retrieval**==: selects the **stored reply** with the highest score.
- ==**Generation**==: an **encoder-decoder** reads all turns so far and **writes a new reply**, token by token.

  $$
  \begin{aligned}
  \text{retrieval:}\quad \hat y &= \arg\max_{y\,\in\,\text{stored replies}} h_x^\top h_y\\
  \text{generation:}\quad P(y \mid x) &= \prod_{t=1}^{T}P(y_t \mid y_{<t}, x)
  \end{aligned}
  $$

  - $y_{<t} = y_{1:t-1}$: the reply tokens before $y_t$

A spoken dialogue system is typically **task-oriented** and has six modules:

| Module | Job | After "To Seattle." |
|---|---|---|
| **ASR** | speech → text | "to seattle" |
| ==**SLU**== (spoken language understanding) | text → dialogue act and **slots of this turn** | inform(destination = Seattle) |
| ==**DST**== (dialogue state tracker) | combines them with the **slots of earlier turns** | destination Seattle, date May 11, origin unknown |
| ==**DM**== (dialogue policy/management) | chooses the **next system act**, trained by **reinforcement learning** | request(departure_city) |
| ==**NLG**== (natural language generation) | system act → text | "Where are you flying from?" |
| **TTS** | text → speech | the spoken question |

- Why reinforcement learning: the reward, task success, comes only at the **end of the dialogue**.
- ==**Slot filling**==: extracts the values, each word is tagged B (begin), I (inside) or O (outside a slot).

| Uncertain slot | System turn |
|---|---|
| ==**Explicit confirmation**== | asks directly, when a mistake would matter: "Did you say Seattle?" |
| ==**Implicit confirmation**== | uses the value in the next question: "Where are you flying from for the trip to Seattle?" |
| ==**Repair**== | asks again: "Sorry, could you repeat the destination?" |

- **LLM in a task-oriented dialogue**:
  1. The LLM **proposes** a reply, a question or a tool call.
  2. The ==**tool executor**== **validates** the request and calls the API.
  3. The **result** goes back to the LLM → reply.
  4. The state is updated only after a **confirmed change**.
- The user **changes a slot**:
  1. The DST **overwrites** this slot and **keeps** the others.
  2. **Discard** the search results of the old value, search again.
  3. The user **confirms** → a separate booking call.

| ==**Voice agent**== | Options |
|---|---|
| **Audio** | ==**cascaded**==: ASR → LLM → TTS<br>==**speech-to-speech**==: one model works directly on audio |
| **Timing** | separate **turns**<br>==**full duplex**==: user and agent can speak at the same time |

| Evaluate an agent | Question |
|---|---|
| **Turns** | Does it **stop the old reply** and recover fast? |
| **State** | Are the right slots changed and the **others kept**? |
| **Outcome** | Does the final booking match the user's **confirmed choices**? |
| **Coordination** | Does it adapt when the user changes the environment? |

### 0.2 Question Answering

- ==**Factoid QA**==: **who, when, where, what** → a short fact.
- ==**Non-factoid QA**==: **how, why** → an explanation.
- ==**Open-domain**== = range of topics: **any**.
- ==**Extractive**== = the answer is a **span of a passage** (SQuAD 1.1), or **no answer** (SQuAD 2.0).

| QA system | How | Is the answer right? Check |
|---|---|---|
| ==**Retriever–reader**== | the **retriever** ranks passages, the **reader** selects an answer span | the span boundaries |
| ==**Knowledge-based QA**== | **entity linking** → **semantic parser**: question → query (subject, predicate, ?) → **object** of the matching RDF triple | the entity and the relation |
| ==**RAG**== (retrieval-augmented generation) | question + **retrieved passages** → the LLM writes the answer, weights fixed | supported by the passage? |
| ==**Closed-book QA**== (T5) | no passage, the answer comes from the **parameters** | an outside source |

| Retriever | Compares | Weakness |
|---|---|---|
| ==**Sparse**== (BM25) | the **words** of question and passage | misses **paraphrases** |
| ==**Dense**== (DPR) | **learned vectors**, by dot product | a similar passage may **lack the fact** |

- ==**Inverted index**==: maps each term to the **documents that contain it**.
- ==**Reading comprehension**==: input = **question + passage**, output = **start and end** of the answer span.
  
  1. BERT reads `[CLS] question [SEP] passage [SEP]`.
  2. A start head and an end head score every passage token.
  3. Select the span with the **highest sum**, the end not before the start.
  
     $$
     \begin{gathered}
     \text{start}_i = w_\text{start}^\top h_i \qquad \text{end}_j = w_\text{end}^\top h_j\\
     \text{span} = \arg\max_{i \le j}\ (\text{start}_i + \text{end}_j)
     \end{gathered}
     $$
  
- ==**Entity linking**==: extracts a mention by **named entity recognition** and links it to a document in an **encyclopedia** or on the Internet.
- ==**RDF triple**==: (subject, predicate, object) = (Ada Lovelace, birth-year, 1815), many triples form a ==**knowledge graph**==.
- ==**Semantic parsing**==: question → formal query `birth-year(Ada Lovelace, ?year)`, then run the query.
- ==**Exact match**== (EM): 1 if the whole answer is equal, else 0. ==**Token $\boldsymbol{F_1}$**==: partial credit for shared words.

  $$
  \begin{array}{l|cc}
  & \text{predicted} & \text{not predicted}\\ \hline
  \text{in the reference} & TP\text{: shared words} & FN\\
  \text{not in the reference} & FP &
  \end{array}
  $$

  $$
  \begin{aligned}
  \text{precision} &= \frac{TP}{TP + FP} = \frac{\#\text{shared words}}{\#\text{predicted words}}\\
  \text{recall} &= \frac{TP}{TP + FN} = \frac{\#\text{shared words}}{\#\text{reference words}}\\
  F_1 &= \frac{2 \cdot \text{precision} \cdot \text{recall}}{\text{precision} + \text{recall}} = \frac{2TP}{2TP + FP + FN}
  \end{aligned}
  $$

  - normalize first: ignore case, punctuation and articles
  - a repeated word is shared as often as in the answer with the **smaller count**
  - unanswerable question (SQuAD 2.0): the right output is **no answer**
- **Which stage fails?**
  - right passage **in the top $\boldsymbol k$**? no → the **retriever**
  - give the right passage: answer still **wrong or unsupported** → the **reader** or generator

### 0.3 Large Language Models

- ==**LLM**==: a **decoder-only Transformer**, pretrained to predict the **next token**.
  1. The ==**tokenizer**== splits the text into tokens, each token gets a learned embedding.
  2. Masked self-attention and feed-forward layers read the **previous tokens**.
     - no encoder → **no cross-attention**
  3. Linear layer + softmax → a **probability for every token** of the vocabulary.
  4. In testing: choose a token, append it, repeat until EOS.
- **Training an LLM**: input = the correct prefix (teacher forcing), target = the next token.
  - the **causal mask** hides later tokens → all losses in **one forward pass**
  - minimize the **mean loss** $J$, in nats:

    $$
    J = -\frac{1}{T}\sum_{i=1}^{T}\ln P(w_i \mid w_{1:i-1}) \qquad \text{PP} = e^J
    $$

  - compare perplexities only on the **same test data, vocabulary and tokenization**
- ==**Scaling law**==: more parameters $N$ or more training tokens $D$ → lower loss.

  $$
  J \approx J_\text{min} + \frac{A}{N^\alpha} + \frac{B}{D^\beta} \qquad \text{compute} \approx 6ND
  $$

  - at the same compute:
    - doubling $N$ halves $D$
    - a **smaller model trained on more data** can beat a larger one (Chinchilla beat Gopher)
  - training data: filter → **remove duplicates** (less repetition and test leakage) → keep the test data separate
- ==**Emergent ability**==: **not present in smaller models but present in larger models**, e.g. zero-shot chain of thought.

| | ==**In-context learning**== (ICL) | **Fine-tuning** |
|---|---|---|
| **Examples** | a few, **in the prompt** | a **training corpus** |
| **Weights** | **fixed**, no gradient update | **changed** by repeated gradient updates |

- ==**Zero-shot**==, ==**one-shot**==, ==**few-shot**==: 0, 1, several examples in the prompt.
  - the example shows the **task** and the **answer format**
  - the choice and the order of the examples affect the result
  - a natural language instruction helps with **few** examples, with **many** there is **no consistent gain**
  - larger models gain more from the examples

| Prompting method | How |
|---|---|
| ==**Chain of thought**== (CoT) | the prompt shows **step-by-step reasoning** → the LLM writes its own steps before the answer<br>zero-shot CoT: **no example**, "Let's think step by step." → extract the answer |
| ==**Self-consistency**== | sample several **reasoning paths** with a higher **temperature** → **majority vote** on the answer |
| ==**Least-to-most**== | **decompose** into smaller problems, solve them in order, add each answer to the **next prompt** |

- All three are **prompting**, the weights stay fixed.
- A correct answer can follow from **wrong steps** → check the answer and the steps separately.
- ==**Temperature**== $\kappa$: higher → flatter distribution → more different answers.

  $$
  P(k) = \frac{\exp\big(\frac{o_k}{\kappa}\big)}{\sum_{k'=1}^{\lvert V \rvert}\exp\big(\frac{o_{k'}}{\kappa}\big)} \qquad o_k\text{: logit of token } k
  $$

- ➖ of self-consistency: more ==**test-time compute**== (extra tokens or samples), and a **shared error** can win the vote.

### 0.4 Post-Training

- **Why a base model is not a good assistant**:
  1. It only learned to **predict the next token** → it continues the text instead of answering.
  2. It was never trained to **follow instructions**.
  3. It is **not aligned with human preferences** → unhelpful, untruthful or harmful answers.
- ==**RLHF**== (reinforcement learning from human feedback):

| Step | Data | What is trained |
|---|---|---|
| 1. ==**SFT**== (supervised fine-tuning) | **instruction–response pairs** | the LLM, to **follow instructions** |
| 2. ==**Reward model**== | **human rankings** of responses to the same prompt, by given criteria | the **reward model**, to score the preferred response higher |
| 3. Reinforcement learning, usually **PPO** | new responses of the LLM, scored by the **frozen** reward model | the LLM (the ==**policy**==), to **maximize the reward** |

- One SFT sample: **instruction** + input + **output**.
  - the loss counts only the **response** tokens, the instruction is visible as context

    $$
    J_\text{SFT} = -\sum_{t\,\in\,\text{response}}\ln \pi(y_t \mid y_{<t},\ \text{instruction})
    $$

  - ==**attention mask**==: which tokens are **visible**, ==**loss mask**==: which targets are **scored**
- A preference is a **relative label** (clearer, simpler, more correct), no guarantee of truth.
- ==**PPO**== (proximal policy optimization): increases the reward while **limiting the change** from a **fixed** reference model.

  $$
  \max\ \text{reward} - \beta\,\text{KL}(\pi \,\|\, \pi_\text{ref}) \qquad \text{KL}(p \,\|\, q) = \sum_i p_i\ln\frac{p_i}{q_i} \ge 0
  $$

- ==**DPO**== (direct preference optimization): learns directly from **preference pairs**, **no reward model**.

  $$
  \begin{gathered}
  \text{rel}(y) = \ln\frac{\pi(y \mid x)}{\pi_\text{ref}(y \mid x)} \qquad m = \text{rel}(y^+) - \text{rel}(y^-)\\
  J_\text{DPO} = -\ln\sigma(\beta m) = \ln(1 + e^{-\beta m})
  \end{gathered}
  $$

  - $y^+$ preferred, $y^-$ dispreferred, $\pi_\text{ref}$ fixed, $m = 0$ → $J_\text{DPO} = \ln 2$

| Method | Use when | Signal | Concern |
|---|---|---|---|
| **SFT** | **unstable format**, instructions not followed | demonstration response | errors, missing cases |
| **DPO** | **poor choices** among plausible responses | relative preference pair | label bias, distribution shift |
| **RLHF**: RL, learned reward | **poor choices** among plausible responses | reward-model score | the model **exploits the reward** |
| **RL**, verifiable reward | **weak reasoning** on tasks a checker can verify | a checker's result | incomplete or gameable check |

- **Update the weights**: SFT, DPO, RL. **Change only the context**: few-shot prompting, RAG (missing or **outdated facts**).

### 0.5 Efficient Language Models

| Bottleneck | Method |
|---|---|
| **weight storage** | a smaller model (SLM) by distillation, quantization |
| **computation per token** | compact architecture, mixture of experts |
| **training memory** | LoRA, QLoRA |
| **latency** | measure on the target hardware |

- ==**Weight storage**== of $N$ weights:

  $$
  \text{bytes} = N \times \frac{\text{bits}}{8} \qquad 1\ \text{GB} = 10^9 \text{ bytes} \qquad 1\ \text{GiB} = 2^{30} \text{ bytes}
  $$

  - BF16: **2 bytes** per weight, 8-bit codes: 1 byte, 4-bit codes: 0.5 byte
  - the estimate omits:
    1. quantization **scales** and zero points
    2. **activations**, **KV cache**, temporary buffers
    3. in training: **gradients**, optimizer state
- ==**Knowledge distillation**==: a small **student** learns from the **responses or token distributions** of a large **teacher**.
  - a distribution also shows the **alternatives**, a hard label does not
  - ➖ **teacher errors** carry over, the student's capacity limits the transfer

    $$
    J_\text{distill} = \lambda J_\text{CE} + (1 - \lambda)\,\kappa^2\,\text{KL}(P_\text{teacher} \,\|\, P_\text{student}) \qquad \text{both softened by } \kappa
    $$

- ==**Quantization**==: stores each weight as a **low-bit code**, at most $2^\text{bits}$ levels, rounded to the **nearest level**.

  $$
  \begin{gathered}
  \text{code} = \text{clip}\Big(\text{round}\Big(\frac{\text{weight}}{\text{scale}}\Big) + \text{zero point}\Big)\\
  \text{decoded} = \text{scale} \times (\text{code} - \text{zero point}) \qquad \text{error} = \text{decoded} - \text{weight}
  \end{gathered}
  $$

  - less memory, the **speed** depends on the hardware and its kernels
  - ==**calibration**==: representative inputs → choose the **range and scale**
  - an **outlier** widens the range → normal weights share a few codes → use one scale **per channel** or group (more scales to store)
- ==**LoRA**== (low-rank adaptation): **freezes** $W$ and trains two small matrices $A$ and $B$.

  $$
  \begin{gathered}
  W_\text{eff} = W + BA \qquad A: r \times d_\text{in} \qquad B: d_\text{out} \times r\\
  N_\text{LoRA} = r(d_\text{in} + d_\text{out}) \qquad N_\text{full} = d_\text{in}\,d_\text{out}
  \end{gathered}
  $$

  - the rank $r$ sets the size of the update, a trained adapter can be **merged** into $W$
  - the frozen $W$ is still needed → it **stays stored**, only the **training memory** gets smaller
- ==**QLoRA**==: the frozen $W$ is stored in **4 bits** (NF4), **decoded** for computation, gradients only for $A$ and $B$.
- ==**Mixture of experts**== (MoE): a ==**router**== selects the top $k$ experts **for each token**, their outputs are summed with the routing weights.

  $$
  \begin{gathered}
  \text{output} = \sum_{i\,\in\,\text{top-}k} g_i\,E_i(h)\\
  N_\text{stored} = N_\text{shared} + \#\text{experts} \times N_\text{expert} \qquad N_\text{active} = N_\text{shared} + k \times N_\text{expert}
  \end{gathered}
  $$

  - experts often replace the **feed-forward** layer
  - ➖ **uneven routing** and **communication** between devices → slower

### 0.6 Affect

| Affective state | Definition | Examples |
|---|---|---|
| ==**Emotion**== | **brief** response to a significant event | angry, sad, joyful, proud |
| ==**Mood**== | diffuse, **longer-lasting**, often no clear cause | cheerful, gloomy, irritable |
| ==**Interpersonal stance**== | position toward **someone in an interaction** | friendly, distant, warm |
| ==**Attitude**== | **enduring** evaluation of a person or an object | liking, loving, hating |
| ==**Personality trait**== | **stable** disposition, typical behavior | nervous, anxious, hostile |

- ==**Sentiment**==: a positive or negative **evaluation of a target**, **less intense than emotions**.
  - several targets → one sentiment **for each target**, with the words that show it (==**aspect-based**==)
  - a specific **emotion** needs other evidence: an emotion word, the voice, the face, the context or a self-report

| Emotion label | What it is | Source |
|---|---|---|
| ==**Experienced**== | what the person **feels** | self-report |
| ==**Expressed**== | cues in **voice, face and words** | recordings |
| ==**Perceived**== | what a listener **infers** | listeners' judgments |

- The three can differ → a model trained on listeners' labels predicts the **perceived** emotion.

| Emotion model | Values | Type |
|---|---|---|
| ==**Ekman**== | 6 basic emotions: surprise, happiness, anger, fear, disgust, sadness | **discrete** |
| ==**Plutchik's wheel**== | 8 basic emotions in **four opposing pairs**: joy–sadness, anger–fear, trust–disgust, anticipation–surprise | **discrete** |
| ==**Valence**==, ==**arousal**==, ==**dominance**== | how **pleasant**, how **activated**, how much **control** | **continuous** |

- On Plutchik's wheel the **center** is the strongest (serenity < joy < ecstasy), neighbors mix: joy + trust = **love**.

| | Low valence | High valence |
|---|---|---|
| **High arousal** | anger | excitement |
| **Low arousal** | sadness | relaxation |

- ==**SAM**== (Self-Assessment Manikin): people rate their **own** pleasure, arousal and dominance on **three picture scales**.
- ==**Affect lexicon**==: a word list that gives **emotion information**.
  - ==**NRC**==: 8 emotions and 2 polarities (EmoLex, 0 or 1), intensity (0 to 1), valence/arousal/dominance (NRC VAD: v1 from 0 to 1, v2 from −1 to 1)
  - ==**LIWC**==: counts words of psychological **categories**
- A lexicon misses the **context**, BERT and LLMs read it:
  - **negation** reverses the polarity: not excellent
  - the **target** decides it: cheap price is positive, cheap construction is negative
  - **sarcasm**: "Great."
- ==**Prosody**==: **pitch, intensity, rate, duration, pauses, voice quality** → the same words can express another emotion.
  - "That's great.": delighted = broad pitch movement, sarcastic = marked stress or timing, tired = quiet and slow
- ==**Speech emotion recognition**==: waveform → **speech encoder** (wav2vec 2.0, HuBERT, WavLM) → **pooling** (all frames → one vector) → **prediction head**.
  - ==**frozen encoder**==: train only the head, **fine-tuning**: update encoder and head
  - ==**emotion2vec**==: a first stage **without labels**, a masked **student** learns to match an unmasked **teacher**, per frame and per utterance
- ==**Multimodal fusion**==: encode speech, text and face separately → **align** them by speaker and time → combine by cross-attention or gating.

| Label | Output | Loss | Metric |
|---|---|---|---|
| **One category** | softmax, sum 1 | cross-entropy | macro-$F_1$, UAR |
| **Several labels** | one sigmoid per label | binary cross-entropy | macro-$F_1$, UAR |
| **Continuous** V/A/D | regression: one value per axis | mean squared error (MSE) | CCC |

$$
\begin{aligned}
J_\text{CE} &= -\sum_{c=1}^{C}y^*_c\ln p_c\\
J_\text{BCE} &= -\sum_{c=1}^{C}\big[y^*_c\ln p_c + (1 - y^*_c)\ln(1 - p_c)\big]\\
J_\text{MSE} &= \frac{1}{N}\sum_{i=1}^{N}(\hat y_i - y^*_i)^2
\end{aligned}
$$

- **Categories**: each class in turn is the positive class.

  $$
  \begin{array}{l|cc}
  & \text{predicted positive} & \text{predicted other}\\ \hline
  \text{actual positive} & TP & FN\\
  \text{actual other} & FP & TN
  \end{array}
  $$

  - ==**precision**==: how many of the **predicted** positives are correct (none predicted → undefined)
  - ==**recall**==: how many of the **actual** positives are found
  - all classes in one matrix: $TP$ = the class's **diagonal** cell, $FN$ = the rest of its **row**, $FP$ = the rest of its **column**

  $$
  \begin{gathered}
  \text{accuracy} = \frac{\text{correct predictions}}{\text{all predictions}}\\
  \text{precision} = \frac{TP}{TP + FP} \qquad \text{recall} = \frac{TP}{TP + FN}\\
  F_1 = \frac{2 \cdot \text{precision} \cdot \text{recall}}{\text{precision} + \text{recall}} = \frac{2TP}{2TP + FP + FN}\\
  \text{macro-}F_1 = \frac{1}{C}\sum_{c=1}^{C}F_{1,c} \qquad \text{UAR} = \frac{1}{C}\sum_{c=1}^{C}\text{recall}_c
  \end{gathered}
  $$

  - ==**macro-$\boldsymbol{F_1}$**== and ==**UAR**== (unweighted average recall) count **each class equally**, accuracy hides a class that is **never predicted** (precision 0/0, recall 0)
  - test on **unseen speakers**, other recordings and other languages
- **Continuous** V/A/D: ==**CCC**== (concordance correlation coefficient) checks the agreement **in value**, not only the correlation.

  $$
  \text{CCC} = \frac{2\,\text{cov}(\hat y, y^*)}{\sigma_{\hat y}^2 + \sigma_{y^*}^2 + (\mu_{\hat y} - \mu_{y^*})^2}
  $$

- ==**Soft label**==: the shares of the annotators' votes, 3 sadness and 2 anger → $(0.6, 0.4)$.
- **Affect-aware reply**:
  1. **Observe** the cues: the words and the voice.
  2. **Clarify** by asking: "Which step is confusing?"
  3. **Support** with one next step: "Let's solve one part together."
  4. **Evaluate** separately: **helpful**, **appropriate**, **correct**, voice quality.
- Empathic behavior ≠ evidence that an AI **feels** emotion.

## 1. Chatbots and Dialogue Systems

### 1.1 Conversation

> [!NOTE]
>
> **Q. Why do elevator buttons light up?** *(slide question)*
>
> **Principle of closure**: an action needs **evidence that it succeeded**. The light gives it, like "OK" in a conversation.

- Other adjacency pairs: a compliment ("Nice jacket!") expects a **downplayer** ("Oh, this old thing?").
- "Can you make train reservations?" only prepares the request that follows.
- A reporter who interviews a chef has the initiative alone.

> [!NOTE]
>
> **Q. Traveler: I need to travel in May.**
>
> **Agent: What day in May did you want to travel?**
>
> **Traveler: I need to be there for a meeting from the 12th to the 15th.**
>
> **Agent: And you're flying into what city?** *(slide question)*
>
> **(a) What does each speaker contribute to the booking?**
>
> - traveler: **constatives**, says that something **is the case**: travel in May, a meeting from the 12th to the 15th
> - agent: **directives**, tries to get the hearer **to do something**: give the missing slots day and city → the agent has the **initiative**
>
> **(b) What departure date would you suggest?**
>
> **May 11**: the meeting starts on the 12th, so the traveler must arrive before it.

### 1.2 Chatbots

<img src="assets/lec19-eliza.png" alt="ELIZA algorithm sketch" style="zoom:35%;" />

ELIZA is the most important chatbot in the history of the field. The keyword with the highest rank selects the rule. Without a keyword it uses a neutral reply or an earlier statement from its memory.

<img src="assets/lec19-retrieval-generation.png" alt="Retrieval vs generation" style="zoom:35%;" />

Retrieval scores whole stored replies, generation decodes one token at a time.

### 1.3 Task-Oriented Dialogue

<img src="assets/lec19-dialogue-state.png" alt="Dialogue-state architecture" style="zoom:35%;" />

The numbers are probabilities: each module keeps several hypotheses, the policy asks "From downtown, is that right?" for the likeliest state.

> Example of BIO tags: San = B-DES, Francisco = I-DES, on = O, Monday = B-DEPTIME, afternoon = I-DEPTIME.

State after each turn of a booking:

| Turn | Destination | Date | Origin |
|---|---|---|---|
| "To Seattle." | Seattle | May 11 | unknown |
| "Make it May 10 instead." | Seattle | **May 10** | unknown |
| "Pittsburgh." | Seattle | May 10 | **Pittsburgh** |

- "instead" tells that an old value is replaced, "May 10" is the new value.

> [!NOTE]
>
> **Q. The agent is searching for Pittsburgh–Seattle flights on May 10. The user interrupts: "Actually, fly me to Portland instead."** *(slide question)*
>
> **(a) What stays the same?**
>
> The DST **keeps** the other slots: origin Pittsburgh, date May 10.
>
> **(b) What changes?**
>
> The DST **overwrites** the destination: Seattle → **Portland**.
>
> **(c) What should happen to the Seattle search results?**
>
> 1. **Discard** them: they belong to the old value.
> 2. Search again: Pittsburgh → Portland on May 10.
> 3. The user **confirms** → a separate booking call.

### 1.4 Voice Agents and Evaluation

- Audio and timing are independent choices: a speech-to-speech model can still take separate turns.
- A cascaded agent has a text between the steps that can be **inspected**.
- A fluent reply does not show that the booking was made.
- ==**$\boldsymbol{\tau^2}$-Bench**==: agent and user act in one environment ("turn off airplane mode"), scored by the **final status**.

## 2. Question Answering

### 2.1 Retrieval

<img src="assets/lec20-ir-architecture.png" alt="IR architecture" style="zoom:35%;" />

The question becomes a query vector, the indexed documents are ranked by their score.

- "bird" → documents 3, 1, "cat" → 1, 2 → both words: document 1.
- IBM Watson (won Jeopardy in 2011): candidate answers → a score from the evidence → the best one.

### 2.2 Reading Comprehension

<img src="assets/lec20-bert-start.png" alt="BERT start-token classifier" style="zoom:40%;" />

The start head gives each passage token a probability, the end head does the same.

> [!NOTE]
>
> **Q. In what month and year was Ada Lovelace born?**
>
> **Retrieved passage: "Ada Lovelace was born on 10 December 1815."** *(slide example, lecture notes 19–23)*
>
> **(a) How does a BERT reader extract the answer?**
>
> 1. Input: `[CLS] question [SEP] passage [SEP]`
> 2. Start head: highest score at **December**, end head: highest score at **1815**.
> 3. Highest sum with the end not before the start → **December 1815**
>
> **(b) Suppose instead the start / end logits are 4 / 5 for December and 6 / 4 for 1815. Which span is returned?**
>
> | start (logit) | end at December (5) | end at 1815 (4) |
> |---|---|---|
> | December (4) | 9 | 8 |
> | 1815 (6) | 11 ❌ start after end | **10** |
>
> **1815**, the best valid span. Its boundaries are ordered, but it omits the month.

- ==**BiDAF**==: the same start and end output, with LSTMs and attention between question and passage.

### 2.3 Knowledge-Based QA

<img src="assets/lec20-entity-linking.png" alt="Entity linking" style="zoom:30%;" />

"Paris" can be the city in France, a city in Arkansas or Paris Hilton: the context decides.

1. **Detect** the mention: "Ada Lovelace".
2. **Resolve** it in its context, link the entity ID.
3. Choose the **relation** that the question asks about: birth year.
4. Run the query: `?year` = 1815.

- A valid query can still use the wrong entity or relation → a wrong answer.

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

### 2.4 Generated Answers and Evaluation

<img src="assets/lec20-t5.png" alt="T5 pretraining and fine-tuning" style="zoom:35%;" />

T5 treats every task as text-to-text. Trained to fill in missing spans, it answers "1882" from its parameters.

- RAG with too little evidence → the system should **abstain** or ask.
- ==**Visual QA**==: the question is about an **image**, so the answer depends on the right image region.
- ==**SQuAD**==: 1.1 has over 100,000 answerable questions on Wikipedia passages, 2.0 adds over 50,000 **unanswerable** ones.

> [!NOTE]
>
> **Q. Reference "December 1815", prediction "1815": Exact Match and token-level $\boldsymbol{F_1}$?** *(slide example)*
>
> **Exact match** = **0**: the two answers are not equal.
>
> $$
> \begin{array}{l|cc}
> & \text{predicted} & \text{not predicted}\\ \hline
> \text{in the reference} & TP = 1\text{: 1815} & FN = 1\text{: December}\\
> \text{not in the reference} & FP = 0 &
> \end{array}
> $$
>
> $$
> \begin{aligned}
> \text{precision} &= \frac{TP}{TP + FP} = \frac{\#\text{shared words}}{\#\text{predicted words}} = \frac{1}{1} = 1\\[4pt]
> \text{recall} &= \frac{TP}{TP + FN} = \frac{\#\text{shared words}}{\#\text{reference words}} = \frac{1}{2} = 0.5\\[4pt]
> F_1 &= \frac{2 \cdot \text{precision} \cdot \text{recall}}{\text{precision} + \text{recall}} = \frac{2 \times 1 \times 0.5}{1 + 0.5} = \frac{1}{1.5} = \boldsymbol{\frac{2}{3}} \approx 0.67
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Locate the failure before trying to improve the system. QUESTION: In what year was Ada Lovelace born?**
>
> **A. Search returns the wrong biography. The answer follows that passage.**
>
> **B. Search returns a passage that says 1815. The generator answers 1816.**
>
> **For each case, identify the failing stage and propose one check.** *(slide question)*
>
> - **A**: the **retriever**. Check: right passage **in the top $\boldsymbol k$**? No, it is the wrong biography.
> - **B**: the **generator**. Check: give the right passage: answer still **wrong or unsupported**, 1816 instead of 1815.

## 3. Large Language Models

### 3.1 Next-Token Prediction

| Input | Target | Probability |
|---|---|---|
| BOS | The | 0.50 |
| BOS The | cat | 0.40 |
| BOS The cat | sat | 0.25 |
| BOS The cat sat | EOS | 0.80 |

$$
P(\text{The cat sat EOS}) = \prod_{i=1}^{T} P(w_i \mid w_{1:i-1}) = 0.50 \times 0.40 \times 0.25 \times 0.80 = 0.04
$$

- Position 3 gets the correct "cat", even if position 2 predicted another word.
- Tokens are words, subwords (un + believ + able) or bytes.
- Chinchilla: 70B parameters, 1.4T tokens. Gopher: 280B parameters, 0.3T tokens.

### 3.2 In-Context Learning

<img src="assets/lec21-icl.png" alt="Fine-tuning vs few-shot" style="zoom:35%;" />

Left, fine-tuning: every example gives a gradient update. Right, in-context learning: the examples stay in the prompt.

<img src="assets/lec21-icl-results.png" alt="ICL accuracy curves" style="zoom:35%;" />

Solid line: with a natural language instruction, dashed line: without. With many examples the two lines meet.

### 3.3 Prompting for Reasoning

<img src="assets/lec21-cot.png" alt="Standard vs CoT prompting" style="zoom:35%;" />

The worked steps in the example make the model write its own steps → 9, the right answer.

<img src="assets/lec21-zero-shot-cot.png" alt="Zero-shot CoT" style="zoom:35%;" />

Zero-shot CoT: the first prompt gets the reasoning, the second one extracts the answer.

<img src="assets/lec21-self-consistency.png" alt="Self-consistency" style="zoom:33%;" />

Self-consistency: the sampled answers are \$18, \$26, \$18 → the vote gives \$18.

<img src="assets/lec21-least-to-most.png" alt="Least-to-most prompting" style="zoom:35%;" />

Least-to-most: the first answer (5 minutes per trip) goes into the prompt of the next question.

- More samples cost more compute. A ==**verifier**== can check the candidates instead of a vote.

> [!NOTE]
>
> **Q. 2.5 [2] Short answers using all the given keywords.**
>
> **Explain why "LLMs are strong with one example" using the following keywords: "prompt" and "chain of thoughts".** *(2024 final)*
>
> 1. **Prompt**: one example in the prompt shows the **task** and the **answer format**, no gradient update.
> 2. **Chain of thoughts**: the example shows **step-by-step reasoning** → the LLM writes its own steps before the answer.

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

### 3.4 Supervised Fine-Tuning and RLHF

<img src="assets/lec21-rlhf.png" alt="Three-stage RLHF" style="zoom:40%;" />

The order is SFT, reward model, PPO. Step 3 repeats: generate a response → score it → update the LLM.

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

### 3.5 Preferences and DPO

- "Explain black holes to a ten-year-old": the **simpler** answer is preferred, its facts are not checked.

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

- Examples: InstructGPT uses a reward model and PPO, Llama 3 uses SFT and DPO, DeepSeek-R1 uses verifiable rewards.

### 3.6 Weights, Context and Retrieval

<img src="assets/lec21-training-inference.png" alt="Training vs inference" style="zoom:40%;" />

Training changes the weights. In testing (inference) they are fixed, only the input and the retrieved passages change.

> [!NOTE]
>
> **Q. Exercise: Loss and Adaptation** *(slide exercise)*
>
> **(a) Compute mean loss and perplexity for 0.5, 0.25, 0.5.**
>
> $$
> \begin{aligned}
> J &= -\frac{1}{T}\sum_{i=1}^{T}\ln P(w_i \mid w_{1:i-1}) = -\frac{\ln 0.5 + \ln 0.25 + \ln 0.5}{3}\\
> &= \frac{0.6931 + 1.3863 + 0.6931}{3} \approx \boldsymbol{0.9242} \text{ nats}\\
> \text{PP} &= e^J = e^{0.9242} \approx \boldsymbol{2.520}
> \end{aligned}
> $$
>
> **(b) Which methods update weights: few-shot prompting, SFT, DPO, retrieval?**
>
> **SFT and DPO** update the weights. Few-shot prompting and retrieval change only the **context**.
>
> **(c) Why does a correct answer not certify its rationale?**
>
> A correct answer can follow from **wrong steps** → check the answer and the steps separately.

## 4. Efficient Language Models

### 4.1 Storage, Distillation and Quantization

> [!NOTE]
>
> **Q. Exercise: ideal weight storage. Assume exactly 7 billion weights.** *(slide exercise)*
>
> **(a) Compute BF16 and 4-bit weight-code storage in GB.**
>
> $$
> \begin{aligned}
> \text{bytes} &= N \times \frac{\text{bits}}{8}\\[4pt]
> \text{BF16:}\quad \text{bytes} &= 7 \times 10^9 \times \frac{16}{8} = 14 \times 10^9 \text{ bytes} = \boldsymbol{14\ \textbf{GB}}\\[4pt]
> \text{4-bit:}\quad \text{bytes} &= 7 \times 10^9 \times \frac{4}{8} = 3.5 \times 10^9 \text{ bytes} = \boldsymbol{3.5\ \textbf{GB}}
> \end{aligned}
> $$
>
> - in GiB: $\frac{14 \times 10^9}{2^{30}} \approx 13.04$, $\frac{3.5 \times 10^9}{2^{30}} \approx 3.26$
>
> **(b) List memory costs that the ideal estimate omits.**
>
> 1. quantization **scales** and zero points
> 2. **activations**, **KV cache**, temporary buffers
> 3. in training: **gradients**, optimizer state

- ==**SLM**== (small language model): no fixed parameter limit, good when its quality is enough for the task.
- Distillation in three steps: collect teacher examples of the task → filter errors → compare with a student trained **without** the teacher.

> [!NOTE]
>
> **Q. Quantize the weight 0.37 and give the error.** *(slide examples, lecture notes 19–23)*
>
> **(a) 2-bit codes with the levels 0.00, 0.25, 0.50, 0.75**
>
> Distances: 0.12 to 0.25, 0.13 to 0.50 → nearest level 0.25:
>
> $$
> \text{code } 01 \qquad \text{decoded} = 0.25 \qquad \text{error} = \text{decoded} - \text{weight} = 0.25 - 0.37 = \boldsymbol{-0.12}
> $$
>
> **(b) Scale 0.10, zero point 0, code 4 is allowed**
>
> $$
> \begin{aligned}
> \text{code} &= \text{clip}\Big(\text{round}\Big(\frac{\text{weight}}{\text{scale}}\Big) + \text{zero point}\Big)\\[4pt]
> &= \text{clip}\Big(\text{round}\Big(\frac{0.37}{0.10}\Big) + 0\Big) = \text{clip}(\text{round}(3.7)) = \text{clip}(4) = 4\\[4pt]
> \text{decoded} &= \text{scale} \times (\text{code} - \text{zero point}) = 0.10 \times (4 - 0) = 0.40\\[4pt]
> \text{error} &= \text{decoded} - \text{weight} = 0.40 - 0.37 = \boldsymbol{+0.03}
> \end{aligned}
> $$
>
> **(c) The same, but only the codes 0 to 3 are allowed**
>
> $$
> \begin{aligned}
> \text{code} &= \text{clip}(4) = 3\\[4pt]
> \text{decoded} &= \text{scale} \times (\text{code} - \text{zero point}) = 0.10 \times (3 - 0) = 0.30\\[4pt]
> \text{error} &= \text{decoded} - \text{weight} = 0.30 - 0.37 = \boldsymbol{-0.07}
> \end{aligned}
> $$

### 4.2 LoRA and QLoRA

> [!NOTE]
>
> **Q. Exercise: adapter design. A task needs a low-rank update to a $\boldsymbol{2048 \times 4096}$ matrix.** *(slide exercise)*
>
> **(a) Use rank $\boldsymbol{r = 16}$. Give the shapes of $\boldsymbol A$ and $\boldsymbol B$.**
>
> $W$ is $d_\text{out} \times d_\text{in} = 2048 \times 4096$:
>
> $$
> A: r \times d_\text{in} = 16 \times 4096 \qquad B: d_\text{out} \times r = 2048 \times 16
> $$
>
> **(b) Compute trainable parameters and compare with full tuning.**
>
> $$
> \begin{aligned}
> N_\text{LoRA} &= r(d_\text{in} + d_\text{out}) = 16 \times (4096 + 2048) = \boldsymbol{98{,}304}\\
> N_\text{full} &= d_\text{in}d_\text{out} = 4096 \times 2048 = 8{,}388{,}608\\
> \frac{N_\text{LoRA}}{N_\text{full}} &= \frac{98{,}304}{8{,}388{,}608} = \frac{3}{256} \approx \boldsymbol{1.17\%}
> \end{aligned}
> $$
>
> **(c) Explain why LoRA alone does not remove base-weight storage.**
>
> $W_\text{eff} = W + BA$: the frozen $W$ is still needed → it **stays stored**. Only the **training memory** gets smaller.

- $4096 \times 4096$ with $r = 8$: 65,536 trained weights instead of 16,777,216, a ratio of $\frac{1}{256} \approx 0.39\%$.
- The product $BA$ has rank at most $r$.

### 4.3 Mixture of Experts

> [!NOTE]
>
> **Q. A router with four experts selects the top 2 for one token.** *(slide example, lecture notes 19–23)*
>
> $$
> g_2 = 0.75 \qquad g_4 = 0.25 \qquad E_2(h) = \begin{bmatrix} 2\\ 0 \end{bmatrix} \qquad E_4(h) = \begin{bmatrix} 0\\ 4 \end{bmatrix}
> $$
>
> **(a) The output?**
>
> $$
> \begin{aligned}
> \text{output} &= \sum_{i\,\in\,\text{top-}k} g_i\,E_i(h) = g_2E_2(h) + g_4E_4(h)\\[4pt]
> &= 0.75\begin{bmatrix} 2\\ 0 \end{bmatrix} + 0.25\begin{bmatrix} 0\\ 4 \end{bmatrix} = \begin{bmatrix} 1.5\\ 0 \end{bmatrix} + \begin{bmatrix} 0\\ 1 \end{bmatrix} = \begin{bmatrix} \boldsymbol{1.5}\\ \boldsymbol{1} \end{bmatrix}
> \end{aligned}
> $$
>
> **(b) Another model has 2B shared weights and eight experts of 1B each, top-2 routing. Stored and active weights?**
>
> $$
> \begin{aligned}
> N_\text{stored} &= N_\text{shared} + \#\text{experts} \times N_\text{expert} = 2 + 8 \times 1 = \boldsymbol{10}\text{B}\\
> N_\text{active} &= N_\text{shared} + k \times N_\text{expert} = 2 + 2 \times 1 = \boldsymbol{4}\text{B per token}
> \end{aligned}
> $$

> [!NOTE]
>
> **Q. Exercise: match the bottleneck to a method. State a method, a quality check, and a resource measurement.**
>
> **A. Weights do not fit. Which storage method?**
>
> **B. Optimizer memory is too large. Which adaptation method?**
>
> **C. MoE GPUs are unevenly busy. Which routing evidence?** *(slide exercise)*
>
> | | Method | Quality check | Resource measurement |
> |---|---|---|---|
> | **A** | a smaller model by distillation, or **quantization** | accuracy on the task | memory in GB |
> | **B** | **LoRA** or QLoRA | accuracy on the task | peak training memory |
> | **C** | balance the router: **tokens per expert** | accuracy on the task | load of each GPU, latency |

- Real models: Mixtral 8×7B computes 13B of 47B weights per token, DeepSeek-V3 37B of 671B.
- A service that sends easy and hard requests to **different models** also routes, but a MoE router works **inside one model**, for each token.
- Compare models only with the same task, tools and compute.

## 5. Affect

### 5.1 Emotions, Sentiment and Labels

- Affect comes **before words**: signals for attention, social bonding and distress.
  - this does not show a **single origin** of language

> [!NOTE]
>
> **Q. "The battery lasts all day, but the screen is hard to read outdoors."** *(slide question)*
>
> **(a) Can you infer a specific emotion from this review?**
>
> No, it only expresses **sentiment**, one evaluation for each target: battery positive, screen negative.
>
> **(b) What evidence would you need?**
>
> An emotion word, the voice, the face, the context or a self-report.

- "I loved the class, but I'm sad it's over": positive sentiment and the emotion sadness.
- A model that translates well may still recognize emotions **unequally across languages**.

<img src="assets/lec23-plutchik.png" alt="Plutchik's wheel" style="zoom:40%;" />

Opposite petals are the pairs. The center is the strongest: serenity → joy → ecstasy. Neighbors combine: joy + trust = love.

> [!NOTE]
>
> **Q. Polarity lexicon, phrases: excellent / not excellent, cheap price / cheap construction.** *(slide question)*
>
> **(a) Find the polarity words.**
>
> excellent: positive, cheap: negative
>
> **(b) What changes with negation or a different target?**
>
> - **Negation** reverses the polarity: not excellent → negative.
> - The **target** decides it: cheap price → positive, cheap construction → negative.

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

- One word can have several EmoLex entries: reward = anticipation, joy, surprise, trust, positive.

### 5.2 Affect of a Character

<img src="assets/lec23-dark-knight.png" alt="Power, sentiment and agency scores of The Dark Knight's characters" style="zoom:35%;" />

How a story shows a person:

1. Encode the words of NRC VAD in their contexts with a pretrained model.
2. Train one **regression** for each of valence, arousal and dominance.
3. Apply it to every **mention** of the character and average: valence = sentiment, arousal = agency, dominance = power.

### 5.3 Speech and Multimodal Emotion Recognition

> [!NOTE]
>
> **Q. "That's great." can sound delighted, sarcastic or tired. What changes besides the words?** *(slide question)*
>
> The **prosody**: **pitch, intensity, rate, duration, pauses, voice quality**.
>
> | Delivery | Cues |
> |---|---|
> | delighted | broad pitch movement, energetic emphasis |
> | sarcastic | marked stress or timing, depends on the context |
> | tired | quiet, slower, less emphasis |

- Before learned encoders: **hand-crafted** acoustic features such as pitch and energy (openSMILE, eGeMAPS).
- emotion2vec uses emotion speech in both stages, the labels only in the second, for the head.
- Multimodal fusion: more inputs do not always help → test with a missing input.
- Several emotions at once → multi-label output.

### 5.4 Evaluation

> [!NOTE]
>
> **Q. Precision, recall, and $\boldsymbol{F_1}$ for each class: 100 utterances, 90 non-angry and 10 angry. All are predicted as non-angry.** *(slide example)*
>
> $$
> \begin{array}{l|cc}
> & \text{predicted non-angry} & \text{predicted angry}\\ \hline
> \text{actual non-angry} & 90 & 0\\
> \text{actual angry} & 10 & 0
> \end{array}
> $$
>
> | positive class | TP | FP | FN | TN | precision $\frac{TP}{TP + FP}$ | recall $\frac{TP}{TP + FN}$ |
> |---|---|---|---|---|---|---|
> | non-angry | 90 | 10 | 0 | 0 | $\frac{90}{90 + 10} = 0.90$ | $\frac{90}{90 + 0} = 1.00$ |
> | angry | 0 | 0 | 10 | 90 | $\frac{0}{0}$: undefined | $\frac{0}{0 + 10} = 0$ |
>
> $$
> \begin{aligned}
> F_1 &= \frac{2 \cdot \text{precision} \cdot \text{recall}}{\text{precision} + \text{recall}} = \frac{2TP}{2TP + FP + FN}\\[4pt]
> F_1(\text{non-angry}) &= \frac{2 \times 0.90 \times 1.00}{0.90 + 1.00} = \frac{1.8}{1.9} \approx \boldsymbol{0.947}\\[4pt]
> F_1(\text{angry}) &= \frac{2 \times 0}{2 \times 0 + 0 + 10} = \boldsymbol 0\\[4pt]
> \text{macro-}F_1 &= \frac{1}{C}\sum_{c=1}^{C}F_{1,c} = \frac{0.947 + 0}{2} \approx \boldsymbol{0.474}\\[4pt]
> \text{UAR} &= \frac{1}{C}\sum_{c=1}^{C}\text{recall}_c = \frac{1.00 + 0}{2} = \boldsymbol{0.50}\\[4pt]
> \text{accuracy} &= \frac{\text{correct predictions}}{\text{all predictions}} = \frac{90}{100} = \boldsymbol{90\%}
> \end{aligned}
> $$
>
> → the 90% accuracy hides that no angry utterance is found, macro-$F_1$ and UAR expose it

- Predictions always 2 too high, both variances 1 → correlation 1, but $\text{CCC} = \frac{2 \cdot 1}{1 + 1 + 2^2} = \frac{1}{3}$.
- **Calibrated** probabilities: 80% confidence is right in 80% of the cases.
- ==**Abstention**==: report the coverage (share of decided cases) and the errors among them.
- A soft label shows the **annotators' disagreement**, not the shares of the felt emotion.

### 5.5 Affect-Aware Responses

> [!NOTE]
>
> **Q. Exercise: design an affect-aware tutor. "I can't do this. I don't understand any of it." A learner says this quietly while solving a problem.** *(slide exercise)*
>
> **(a) Separate observation from inference.**
>
> - observation: the words and the **quiet voice**
> - inference: **frustration** is one possible emotion, one turn does not show a personality trait
>
> **(b) Compare text-only and speech input.**
>
> - text: only the words, the learner reports a difficulty
> - speech: adds the **prosody**, the quiet voice and pauses → more evidence, still uncertain
>
> **(c) Write one clarification and one helpful response.**
>
> - **clarify** by asking: "Which step is confusing?"
> - **support** with one next step: "Let's solve one part together."
>
> **(d) Choose measures of success beyond label accuracy.**
>
> 1. The description refers to **cues** that can be heard or seen.
> 2. The question finds the **step that needs help**.
> 3. The reply is **helpful, appropriate and correct**, with good voice quality.
> 4. The speech version beats the text-only version, also with bad or missing audio.

- ==**EmoNews**==: analyze the affect → plan content and emotion → generate expressive speech, each stage is evaluated separately.
- ==**Five-Factor Model**== of personality: openness, conscientiousness, extraversion, agreeableness, neuroticism.
