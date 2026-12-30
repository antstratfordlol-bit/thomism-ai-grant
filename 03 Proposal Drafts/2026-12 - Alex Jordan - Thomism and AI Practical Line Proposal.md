# Thomism and AI: from clarified notions to an AI that reasons with them

**A proposal for a practical line of research alongside the Working Group's conference and volume**

**Author:** Alex Jordan  
**Status:** Draft, December 2026  
**Original File:** `thomism-and-ai-proposal-practical-line.a4.pdf` (11 pages)

---

## Contents

- Summary
- 1. The project this extends
- 2. The research question
  - What "better" means
- 3. Why this is needed: today's tools find passages but do not follow distinctions
- 4. What we will build: an ontology of the notions, and an assistant that reasons with it
  - What an ontology is
  - Why Aquinas lends himself to it
  - What exists, and what is new
  - What the practical line produces
  - A worked example: "Do reasoning models reason?"
  - A second worked example, for research use: the death penalty
- 5. How we will test it
- 6. Plan, team and resources
- 7. Fit with the Call for Projects
- 8. Risks
- 9. What we ask of the Working Group
- Sources

---

## Summary

We propose to add a second, practical line of research to *Thomism and AI: Clarifying the Notions*: build an ontology of the project's notions from the volume's chapters, use it to ground an AI research assistant, and test whether an AI that follows Aquinas's distinctions answers questions about these notions better than the AI tools in use today. Here "better" means three things: more *correct* about what is taught, more *traceable* to where and how the teaching arose, and better able to *explain* why it holds.

- **The need.** AI tools for theology and philosophy are good at finding passages and citing them. They cannot tell when one word is used in two senses, which is the confusion the volume sets out to clear up. A book clears it up for readers; it leaves the tools as they are.
- **The means.** An ontology (defined in §4) records each notion, Aquinas's distinctions within it, and how it stands to the AI usage of the same word, each point tied to the passage that grounds it. An AI system given the ontology can reason along those distinctions instead of matching words.
- **The test.** The same questions on the project's notions go to three systems: an AI with no sources, an AI that retrieves passages, and the assistant grounded in the ontology. Thomists from the Working Group judge the answers blind, on correctness, traceability and explanation. The result is publishable whichever way it falls.

The practical line changes nothing in the conference or the volume. It asks each author for one page per notion, and produces three things the volume cannot: a published ontology, an assistant in use at Santa Croce, and a measured answer to whether Thomistic clarity improves AI.

---

## 1. The project this extends

*Thomism and AI: Clarifying the Notions* is a multi-year project of a Working Group of some thirty Thomist philosophers, theologians and AI researchers. Possible co-organisers are the Nicolaus Copernicus University in Toruń, the Pontifical University of the Holy Cross and the Pontifical University of Saint Thomas Aquinas.

**Its question.** Public and technical writing about AI uses words such as *intelligence*, *understanding*, *memory* and *agency* with shifting and often incompatible meanings. A slide shown to the group put "memory" under *intelligence* in one industry definition and under *sentience* in another. The project asks what these words mean in AI discourse, and how that compares with Aquinas's account of the same notions.

**Its method.** Each speaker takes one notion and treats it in four parts:

1. the notion in Aquinas: texts, distinctions, its place in his system;
2. the notion in contemporary technological discourse, with sources;
3. a comparison: where the two agree, where they only sound alike, and where they are in tension;
4. what the clarification implies for the responsible use and evaluation of AI.

**Its notions.** Twenty-six candidates in five groups:

| Group | Notions |
| :--- | :--- |
| Cognition | intelligence, reasoning, learning, memory, information, language and meaning, truth, hallucination |
| Mind and experience | consciousness, sentience, emotion and empathy |
| Persons and bodies | embodiment, person, simulation, immortality, superintelligence |
| Action | agency and autonomy, goals and intention, decision and planning, instrumentality, creativity |
| Values and society | alignment, fairness, trust, safety, flourishing |

**Its outputs.** Monthly online seminars from October 2026 to March 2027, an international conference in Rome (25–27 November 2027, tentative), and a peer-reviewed collective volume of 10 to 15 chapters.

This proposal calls that work **the theoretical line**, and adds a **practical line** built on it.

---

## 2. The research question

**Can Aquinas's distinctions, once made explicit in a form a machine can use, make an AI system reason more faithfully about the notions that AI discourse confuses?**

Three questions follow from it:

1. **Representation.** Can the notions and distinctions argued in the volume be stated as an ontology that their authors recognise as faithful to their chapters?
2. **Alignment of vocabularies.** For each notion, which AI usages correspond to which Thomistic sense, which only share the word, and which conflict? The volume answers this in prose; the ontology states it explicitly, point by point.
3. **Effect.** Does grounding an AI assistant in the ontology improve its answers on these notions, compared with an AI that only retrieves passages?

### What "better" means

A tool for this field serves two kinds of user:

- someone who asks what is taught, such as what the Church teaches on the death penalty;
- someone doing research, who needs to see how the teaching came to be and why it holds, and to follow the reasons as deep as they go.

So a better answer is judged on three qualities, not one.

| Quality | The question it answers | What the ontology must hold to support it |
| :--- | :--- | :--- |
| **1. Correct** | *What is taught, or what does Aquinas hold?* | Each text's authority, and which version is current: what supersedes what. The answer then gives today's teaching, at its proper weight. |
| **2. Traceable** | *How did it come to be taught this way?* | The historical links between texts: this one cites, develops, interprets or replaces that one, back through the Magisterium to Aquinas and his own sources |
| **3. Explainable** | *Why is it so?* | The reasons: the principles and distinctions a position rests on, followed down to first principles, each tied to a passage and to whose reading it is |

Tools that retrieve passages are built for the first quality, and serve it fairly well. The second and third are what research needs, and what they are not built to give. **Our hypothesis is a gradient:** grounding in the ontology adds a little to correctness, more to traceability, and most to explanation.

---

## 3. Why this is needed: today's tools find passages but do not follow distinctions

**How today's tools work.** A preliminary survey (December 2026) covered three groups:

- Catholic answer engines (Magisterium AI, Hallow AI, Truthly, Acutis AI);
- library platforms (Logos and its Catholic edition, Verbum);
- general research assistants (Gemini Notebook, Elicit, Consensus, the "deep research" agents).

Almost all work in the same way, by retrieval-augmented generation. The question is matched against a collection of texts, the closest passages are retrieved, and a language model writes an answer from them with references. Their "reasoning" or "thinking" modes are the model writing out its steps over the passages it has retrieved.

**What they do well, fairly stated.** The best of them answer from a curated collection, decline to answer outside it, and attach citations a reader can check. Magisterium AI cites to the paragraph, from data stored with each passage; Logos opens the exact passage used. As tools for finding and orienting, they are good and getting better.

**Where they fall short.** The survey found evidence on two counts:

- **Different tools give different answers.** Two Catholic answer engines gave opposite answers to the same question on the death penalty, drawing on sources that did not overlap at all.
- **Citations do not always support the claims.** Across commercial research agents, only 40 to 80 per cent of statements are supported by the sources the agents themselves cite.

**What none of them is documented to do:**

| Capability | Why it matters for this project |
| :--- | :--- |
| Hold concepts and distinctions explicitly, and reason over them | The volume's work is distinctions; a tool that matches words cannot keep them |
| Say whose interpretation a claim follows (Aquinas himself, Cajetan, a modern Thomist), or flag where interpreters disagree | Without this, a disputed reading is presented as the text's plain meaning |
| Align the senses of a word across vocabularies (*memoria* in Aquinas, in modern psychology, in AI) | This is the comparison at the heart of each chapter |
| Be evaluated on conceptual distinctions | No public benchmark of this kind exists |

Two partial exceptions should be acknowledged:

- **Logos/Verbum** maintains a curated vocabulary of biblical and theological concepts. Its AI is documented only as retrieving text, not as reasoning over that vocabulary.
- **Scite** labels citations between papers as supporting or contrasting. That works between documents, not between concepts.

**An example of the gap.** Ask an AI tool whether a system with "persistent memory" has memory in Aquinas's sense. A tool that retrieves passages brings back every text containing *memoria*. What the question needs is the distinctions Aquinas draws:

- The memory man shares with the other animals is a sudden recollection of the past. *Reminiscentia*, proper to man, searches for the past "*quasi syllogistice*", as if by reasoning (*Summa theologiae* I, q. 78, a. 4).
- Whether memory belongs to the intellect at all is a further question. In the senses, the past belongs to what is known; in the intellect it is only incidental to the object (I, q. 79, a. 6, ad 2).

Which of these, if any, does "persistent memory" correspond to? Matching the word cannot tell. That judgement is exactly what a chapter of the volume makes, and what current tools leave out.

---

## 4. What we will build: an ontology of the notions, and an assistant that reasons with it

### What an ontology is

In computer science, an **ontology** is an explicit account of the concepts of a field and the relations between them, written in a standard form that a computer can read and reason with. The name is borrowed deliberately from metaphysics. Like metaphysics, it says what kinds of thing there are and how they stand to one another. Unlike metaphysics, it covers one field only, and states its claims precisely enough for a machine to follow.

An ontology has three kinds of content:

- **concepts**, such as *memoria*, *reminiscentia*, *intellectus*, *ratio*, and on the AI side "persistent memory" or "reasoning model";
- **relations** between them, such as "is a power of", "is distinguished from", "is the act of", "answers the objection", "corresponds in name only to";
- **grounds**: for each relation, the passage that supports it and whose reading it follows.

With these, a machine can do more than find text. It can follow a chain: this AI usage corresponds to that sense; that sense is distinguished from another; the distinction rests on this article. That is what "reasoning with an ontology" means here.

### Why Aquinas lends himself to it

A disputed article is already a structured argument: objections, each resting on a named authority; a *sed contra*; a reply that draws the distinctions; and answers matched one by one to the objections. Aquinas states his distinctions explicitly, and refers back to earlier questions. Thomism and computing also share a history: Fr Roberto Busa's *Index Thomisticus*, begun with IBM in 1949, is often counted as the first project of humanities computing.

### What exists, and what is new

A preliminary survey (December 2026) found **no ontology of Aquinas's concepts**: none of the faculties of the soul, and none of the argument structure of his articles. What exists lies on every side of the gap, and much of it can be reused.

| Existing resource | What it gives the project |
| :--- | :--- |
| **The text and its references:** the *Corpus Thomisticum* (Navarra), descended from Busa's *Index Thomisticus* | The standard Latin text, and the references each relation will point to |
| **Scholastic texts as linked data:** the Scholastic Commentaries and Texts Archive (SCTA) | Machine-readable addresses for passages of scholastic texts. It does not model concepts or arguments. |
| **Aquinas's Latin, word by word:** the Index Thomisticus Treebank and the LiLa Latin knowledge base | A way to link *intellectus*, *ratio* or *cogitativa* to every place the word occurs |
| **General frameworks of categories:** Basic Formal Ontology, whose categories its authors trace to Aristotle's *Categories*; the Mental Functioning Ontology built on it | A modern, psychological model of cognitive faculties, to map the Thomistic faculties against |
| **The AI vocabulary:** the Artificial Intelligence Ontology (2024); the international standard of AI terms, ISO/IEC 22989 | Authoritative definitions on the AI side of each comparison |
| **Objection-and-reply structure:** the Argument Interchange Format, a standard for modelling arguments | A ready format for objections, *sed contra* and replies. It has never been applied to scholastic texts. |
| **A precedent from another tradition:** *Graphilosophy* (2026), a graph of the Confucian Four Books and their commentaries | Shows that a canonical philosophical corpus and its commentaries can be modelled this way. Its evaluation was a user study only, with no comparison against retrieval. |

**What is not new:** grounding an AI system in an ontology is an established research technique, and curated theological collections already exist. **What is new** is the combination:

- Aquinas's distinctions modelled as explicit relations, each grounded in a passage;
- his notions mapped against the AI vocabulary, marking where a term is used univocally, by analogy or equivocally;
- a measured comparison, in philosophy or theology, of reasoning along such distinctions against retrieval alone. The survey found none.

### What the practical line produces

| Output | What it is | Who uses it |
| :--- | :--- | :--- |
| **1. The text base** | Aquinas's works and the main commentators, Latin with English and Spanish beside it, every article, objection and reply citable | The assistant; any reader of the volume |
| **2. The ontology of the notions** | For each of the project's notions: its Thomistic terms and distinctions, the AI usages it is compared with, the relations between them, each grounded in a passage and attributed to a reading. Built from the chapters, checked by their authors, published openly. | Researchers; developers of AI tools; the assistant |
| **3. The assistant** | An AI research assistant at Santa Croce that answers only from the text base, reasons along the ontology, and always shows the passages and the reading it relied on | Students and researchers at Santa Croce, then at partner universities |
| **4. The evaluation** | A set of questions on the notions, the answers of three kinds of system, and the judgement of Thomists on them | The scientific community; the Church's reflection on AI |

### A worked example: "Do reasoning models reason?"

AI companies now sell "reasoning models": systems that produce a sequence of intermediate steps before giving an answer. Asked whether such systems reason, the assistant would draw on the ontology to set out:

- **Aquinas's sense.** *Ratiocinari* is "to proceed from one thing understood to another", and it stands to *intelligere*, the simple grasp of intelligible truth, "as motion to rest". Reason and intellect are therefore not two powers in man but one (I, q. 79, a. 8).
- **The AI usage**, with its source: the stepwise production of intermediate text.
- **The relation the chapter on *reasoning* establishes between the two:** whether the AI usage corresponds to *ratiocinari*, shares only its outward form, or conflicts with it. The assistant reports this as that chapter's conclusion, with the author's name, not as its own.
- **The passages**, in Latin with a translation beside them, so the reader can check every step.

An AI that only retrieves passages would bring back texts containing *ratio*. It could not set out the relation, say whose reading it is, or show where the answer depends on a disputed point.

### A second worked example, for research use: the death penalty

This example lies outside the 26 notions, which remain the project's test domain. It shows the same machinery serving research on the Church's teaching more widely. Asked "What does the Church teach on the death penalty, and why?", the assistant would answer on all three qualities:

- **Correct.** The current text of the *Catechism* (2267, as revised in 2018) teaches that the death penalty is inadmissible, because it is an attack on the inviolability and dignity of the person. The assistant gives this as the teaching in force. It marks the earlier wording of the same paragraph as superseded, not as an alternative view.
- **Traceable.** It shows the line of texts:
  - Aquinas holds that public authority may put to death one who is dangerous to the community, as a part may be cut off for the health of the whole (*Summa theologiae* II-II, q. 64, a. 2).
  - The *Catechism* of 1992, as amended in 1997, admits recourse to it only if this is the only effective way of defending human lives.
  - St John Paul II, in *Evangelium vitae* 56, judges that such cases are very rare, if not practically non-existent.
  - Pope Francis, in his address of 11 October 2017 and in the 2018 revision, concludes that it is inadmissible, a teaching he takes up again in *Fratelli tutti* 263.
- **Explainable.** It sets out which principle carries the argument at each stage:
  - the common good and the relation of part to whole, in Aquinas;
  - legitimate defence and the effectiveness of other means, in 1997 and in *Evangelium vitae*;
  - the dignity of the person, which is not lost even by grave crime, in 2018.

  It then shows how the question of development of doctrine turns on how these principles are related. Where theologians read that development differently, it presents each reading as someone's, not as the text's. Cajetan's commentary on q. 64, a. 2 is already to hand, so this layer can be shown on a real text.

An AI that only retrieves passages answers the first question reasonably well. Two Catholic answer engines have nonetheless given opposite answers to it (§3). It is not built to give the second or the third.

---

## 5. How we will test it

**Design.** About ten questions per notion, written by the Working Group: questions whose right answer turns on a distinction the chapter draws. Each question goes to three systems:

1. a general AI system with no sources;
2. an AI that retrieves passages from the same text base, the way current tools work;
3. the assistant grounded in the ontology.

Comparing (2) with (3) isolates the effect of the ontology: both see the same texts, and only one has the distinctions.

The questions are of three kinds, one for each quality: what is held, how it came to be held, and why. The question set therefore tests research use as well as plain lookup.

**Judgement.** Members of the Working Group score each answer without knowing which system gave it. The rubric follows the three qualities:

| Quality | What the judges check |
| :--- | :--- |
| **Correct** | Does it state the position accurately, at its proper weight, and in its current form? Does it keep the distinction the question turns on, or confuse senses? Does it attribute to Aquinas a view he does not hold? |
| **Traceable** | Does it give the chain of texts in the right order? Is each link real: does the later text in fact cite, develop or replace the earlier? Are the citations correct, and do the passages say what is claimed? |
| **Explainable** | Does it name the principle each position rests on, give the text where it is stated, and show the step from principle to conclusion? Does it separate the text from its interpretation, and say where Thomists disagree? |

Citations, and the existence of each claimed link, are also checked automatically against the text base.

**Expected result.** We expect the gradient stated in §2: little difference on correctness, a clear gain on traceability, and the largest on explanation, where an answer needs several linked steps. The evidence from other fields is mixed, however. Comparisons elsewhere find that graphs help most on questions requiring several linked steps. On one historical archive, plain retrieval did best. The evaluation is therefore designed as a fair comparison, not a demonstration. If the ontology does not help, that is a finding about the limits of formalising Thomistic thought, and equally worth publishing.

---

## 6. Plan, team and resources

### Timetable

| When | What |
| :--- | :--- |
| January – March 2027 | A demonstration on one notion (*memory*), included in the application |
| October 2027 – March 2028 | The text base; the design of the ontology; the first notions, with the seminar speakers |
| April – December 2028 | The ontology grows notion by notion as chapters are drafted; the assistant opens at Santa Croce |
| January – September 2029 | The evaluation; its article; the ontology published openly |

The Rome conference (November 2027) hears the first results, and a workshop there presents the method to the authors.

**Team.** The theoretical line is the Working Group's. The practical line is carried by a small team [names to confirm], with one funded research assistant or doctoral scholarship.

**What it asks of the authors.** Alongside each chapter, a one-page sheet: the key terms and distinctions, the five to ten passages the notion rests on, and the AI definitions the chapter compares them with. This is Parts I and II of the chapter in outline. Volunteers from the group act as judges for the evaluation.

**Resources.** The research assistant; development and hosting of the assistant; the cost of running the AI systems compared in the evaluation. All are to be estimated on the budget form. Nothing in the theoretical line is displaced.

---

## 7. Fit with the Call for Projects

- **A research project, not a training programme.** It has a research question, a method and a measured result.
- **Interdisciplinary**, in the sense the call asks for. Metaphysics and philosophical anthropology supply the content; computer science supplies the form; theology judges the result.
- **Santa Croce's strategic research areas.** It answers area 5, which names "*le sfide poste dall'intelligenza artificiale*" among the questions of the ethics of technology. It also answers area 4, on the foundations of knowledge and the unity of knowledge between the sciences and the humanities.
- **St Josemaría.** The call gives weight to a clear connection with his writings, in view of the centenary. The notions of *instrumentality* and *flourishing* lead directly to it: AI as a tool within ordinary professional work, read in the light of his teaching on the sanctification of work. A short strand of the ontology and the evaluation can treat these notions from his writings.
- **Outputs the form asks for:**
  - a peer-reviewed article on the evaluation, beside the volume;
  - the open ontology, as a web platform;
  - the conference workshop;
  - the assistant in use at Santa Croce.

---

## 8. Risks

| Risk | Response |
| :--- | :--- |
| Formalising Aquinas flattens him | The volume stays primary. The ontology is derived from it, and every relation points back to a text and to the chapter that argues it. |
| Thomists disagree on these distinctions | Each relation records whose reading it follows, so disagreement is made visible rather than settled by the machine. |
| An AI misrepresents Aquinas or the Church's teaching | The assistant answers only from the text base and always shows it. The evaluation measures exactly this risk. |
| Good Catholic AI tools already exist, and some are measuring doctrinal fidelity | They are good at finding passages, and their fidelity measures overlap with this evaluation. This adds what they lack, reasoning along distinctions and tracking whose reading is followed. It could be built in collaboration with them, using their collections of texts where that is possible. |
| The result is negative | A negative result is still a research finding, and is published as one. |

---

## 9. What we ask of the Working Group

1. Agreement in principle that the practical line goes into the Call for Projects application, beside the theoretical line.
2. A meeting of the Santa Croce members before Christmas, to agree the principal investigators and the outline of the application.
3. Later: the one-page sheet per notion, and volunteers to judge the evaluation.

---

## Sources

1. St Thomas Aquinas, *Summa theologiae* I, q. 78, a. 4 (on the interior senses, *memoria* and *reminiscentia*), I, q. 79, a. 6, ad 2 (on memory in the intellect) and I, q. 79, a. 8 (on reason and intellect). Read in the Latin of the Leonine edition (Rome, 1889) as transcribed by the *Corpus Thomisticum*, with the English Dominican translation (Benziger, 1947). Anchors: `sth.1a.78.4`, `sth.1a.79.6`, `sth.1a.79.8`.
2. *Thomism and AI: Clarifying the Notions*, the Working Group's prospectus (received 19 November 2026), §§1–6.
3. *Catechism of the Catholic Church* 2267, current text (revised 2018, vatican.va) and the superseded wording; St John Paul II, *Evangelium vitae* 56; Francis, *Fratelli tutti* 263; St Thomas Aquinas, *Summa theologiae* II-II, q. 64, a. 2 (Latin: Leonine vol. 9 as transcribed by SCTA; English: English Dominican translation), with Cajetan's commentary. Anchors: `ccc.2267`, `jp2-evangelium-vitae.56`, `francis-fratelli-tutti.263`, `sth.2a2ae.64.2`.
4. Preliminary surveys of existing AI tools and of existing ontologies, December 2026, with sources item by item: `2026-12-06-survey-ai-tools.md`, `2026-12-06-survey-ontologies.md`. Among them: DeepTRACE (arXiv 2509.04499); Mascarenas, "Inconsistency in Catholic AI" (March 2025).
5. Pontificia Università della Santa Croce, Call for Projects 2026: the circular of the Segretario Generale (18 November 2026), the description form, and *Temi di interesse e di ricerca* (2022), areas 4 and 5.
