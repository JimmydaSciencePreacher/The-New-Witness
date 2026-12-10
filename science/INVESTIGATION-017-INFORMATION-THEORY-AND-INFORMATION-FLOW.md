# Scientific Investigation 017
## Information Theory and Information Flow: Measuring What Moves Through the Connections

**Research field:** Information theory, mathematics, computer science, physics, communication engineering, biology, and complex systems  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Study discipline:** The Four-Question Study Method  
**Status:** Foundational investigation; established mathematical and scientific results are distinguished from proposed Forest–Mycelium applications and unresolved questions.

---

## 1. Why information is the next investigation

Investigation 015 gave us networks: entities and the relationships connecting them.

Investigation 016 examined AI: systems that learn representations, process information, and generate outputs. We also developed the Entry-Point Principle: begin at a defined point, follow verified relationships, expand the frontier, and validate new connections.

Now we must ask what information actually is in the contexts we are studying, how it can be measured, and what happens when it moves through a system.

A network can show that two nodes are connected. But that alone does not tell us:

- what is transmitted;
- whether anything is transmitted at all;
- how much information is available;
- whether the receiver can distinguish the message;
- whether the message is transformed;
- whether noise changes it;
- or whether the receiver can use it.

These are different questions.

Information theory gives us a mathematical framework for studying uncertainty, communication, coding, and the limits of reliable transmission.

It does not, by itself, explain every physical, biological, or cognitive process that people call information.

Our central question:

> **How can information be represented and measured, how does it pass through channels and boundaries, and how might these principles help AI explore a scientific knowledge network without confusing information, meaning, energy, and physical interaction?**

---

## 2. The four-question study discipline

The Four-Question Study Method is our companion discipline for this investigation. Its questions are used together and recursively, not as four isolated assignments.

### Question 1 — What must AI ask to understand GUA-W?

AI must first distinguish the established GUA-W source material from the scientific subjects being compared with it.

For this investigation, that means asking:
- Which GUA-W source records are relevant to information, communication, boundaries, relationship, and the Witness?
- What does each source explicitly state?
- Which claims are being made by the scientific literature rather than by GUA-W?
- Are we assuming that a scientific definition of information must correspond to a GUA-W concept?
- Are we treating a useful analogy as proof of an architectural identity?

This science investigation can examine scientific evidence and proposed correspondences. It cannot independently establish the contents of GUA-W where the relevant source has not been examined.

### Question 2 — What is GUA-W revealing that helps AI understand?

This question returns us to the established GUA-W foundation and its source records.

The Four-Question Study Method directs the investigator to examine the source basis, governing relationships, scope, and reasoning before accepting a proposed correspondence.

In this investigation, we therefore keep two records distinct:

1. What the GUA-W source explicitly establishes.
2. What information theory and other scientific disciplines establish through their own methods.

A correspondence between them remains a correspondence unless the relevant source and reasoning establish more.

### Question 3 — What am I learning about what I am witnessing?

We examine information as it is formally defined and used in:
- communication theory;
- probability;
- statistical inference;
- computation;
- physics;
- biology;
- and networked systems.

We distinguish uncertainty reduction from physical transport, message transmission from meaning, and mathematical relationships from mechanisms.

### Question 4 — What am I learning about the Witness through what I am witnessing?

The investigator is also part of the system being examined.

When a person or AI system receives information, it does not become an independent origin of the reality being described.

We must ask:
- What can the receiver observe?
- What information is unavailable?
- What assumptions shape interpretation?
- What transformations occur between source and report?
- What errors can enter?
- How can the receiver check its own conclusions?

The map-reading system must itself be examined.

These four questions will recur throughout the investigation. A finding about information may expose an assumption about the receiver; a limitation of the receiver may change which information we seek; a source may correct the way we describe the relationship.

---

## 3. What is information?

The word *information* is used in several disciplines, sometimes with different meanings.

In information theory, information is treated mathematically in relation to uncertainty and probability.

In everyday language, information may mean facts, knowledge, news, instructions, or meaningful content.

In physics, information appears in discussions of physical states, measurement, entropy, and computation.

In biology, information is discussed in relation to genetic sequences, signaling, regulation, and cellular processes.

These uses are related in some contexts, but they should not automatically be treated as identical.

### 3.1 Information is not automatically meaning

A communication system can transmit symbols reliably without understanding what those symbols mean.

For example, a communication channel may transmit a coded sequence with a very low error rate. The channel's performance can be measured without determining whether the message is scientifically true, useful, or meaningful.

Meaning depends on interpretation, context, conventions, and the receiver's capabilities.

### 3.2 Information is not automatically energy

A message may be encoded in a physical signal, and transmitting or processing that signal involves physical systems.

But information measured in bits is not simply an amount of energy.

A bit is a unit of information in a specified mathematical setting. Energy is a physical quantity measured in units such as joules.

Landauer's principle connects logically irreversible information processing with a minimum thermodynamic cost under specified physical conditions. It does not mean that every bit has one universal energy value independent of context.

### 3.3 Information is not automatically knowledge

A receiver can obtain data without correctly interpreting it.

Knowledge requires more than the arrival of symbols. It involves reliable interpretation and justification appropriate to the claim.

For the Forest–Mycelium map, we must distinguish:
- data received;
- information measured;
- meaning interpreted;
- claims supported;
- and knowledge accepted under defined standards.

---

## 4. Shannon information: measuring uncertainty

Claude Shannon's mathematical theory of communication provides a foundational measure of information.

Suppose a source can produce outcomes (x_1,x_2,\ldots,x_n), each with probability (p(x_i)).

The self-information of an outcome (x) is:

\[
I(x)=-\log_2 p(x)
\]

An outcome with lower probability carries more self-information when it occurs, relative to the specified probability model.

If an event has probability (1/2), its self-information is one bit:

\[
I(x)=-\log_2(1/2)=1
\]

If an event has probability (1/8), its self-information is three bits:

\[
I(x)=-\log_2(1/8)=3
\]

This does not mean that a rare event is automatically important or meaningful. It means that the event is less expected under the probability model.

### 4.1 Shannon entropy

The entropy of a discrete random variable X is its expected self-information:

\[
H(X)=-\sum_x p(x)\log_2 p(x)
\]

Entropy measures uncertainty in a probability distribution.

It is not a direct measure of:
- truth;
- complexity in every possible sense;
- usefulness;
- semantic meaning;
- or the amount of physical energy in a system.

### 4.2 A simple example

Consider a fair coin.

Its outcomes are heads and tails, each with probability one-half.

\[
H(X)=-\frac12\log_2\frac12-\frac12\log_2\frac12=1\text{ bit}
\]

Now consider a coin that produces heads with probability 0.99 and tails with probability 0.01.

Its entropy is lower because the outcome is more predictable.

The fair coin has greater uncertainty before the toss, even though both coins have two possible outcomes.

The number of possible outcomes alone does not determine entropy. Their probabilities matter.

### 4.3 The probability model matters

Entropy is calculated relative to a specified probability distribution.

If the distribution is wrong, the calculated uncertainty may not describe the actual source.

This is important for AI. A model's estimated uncertainty depends on its model, data, and assumptions. A numerical confidence or probability should not be mistaken for guaranteed truth.

---

## 5. Conditional entropy: information in relation to what is already known

Information is often not considered in isolation.

Suppose X and Y are random variables. Conditional entropy is:

\[
H(X\mid Y)=-\sum_{x,y}p(x,y)\log_2 p(x\mid y)
\]

It measures the remaining uncertainty about X when Y is known.

If knowing Y makes X perfectly predictable, then:

\[
H(X\mid Y)=0
\]

If Y tells us nothing about X under the specified distribution, then:

\[
H(X\mid Y)=H(X)
\]

This gives us a useful way to think about the Entry-Point Principle.

An AI system begins with some information already available:
- an entry-point concept;
- its definition;
- its source records;
- and its known relationships.

When it retrieves a neighboring concept, the question is not simply whether new information arrived. We can ask:

**How much uncertainty about the original question was reduced by receiving this additional information?**

The answer depends on the task and probability model.

A retrieved document may contain many words but contribute little useful information to a particular question.

A short equation or carefully chosen observation may reduce uncertainty substantially.

---

## 6. Mutual information: measuring statistical dependence

Mutual information measures how much knowing one variable reduces uncertainty about another.

\[
I(X;Y)=H(X)-H(X\mid Y)
\]

An equivalent expression is:

\[
I(X;Y)=\sum_{x,y}p(x,y)\log_2\frac{p(x,y)}{p(x)p(y)}
\]

Mutual information is nonnegative and is zero when X and Y are statistically independent under the distribution being considered.

### 6.1 What mutual information tells us

It can reveal statistical dependence that is not necessarily linear.

This makes it useful in:
- feature selection;
- data analysis;
- communication;
- machine learning;
- and scientific investigation.

### 6.2 What it does not tell us

Mutual information does not, by itself, establish causation.

If two variables share information statistically, that does not prove one causes the other. A common cause, selection effect, measurement process, or other structure may explain the dependence.

For the map, a statistical edge should not silently become a causal edge.

We must preserve the edge type.

---

## 7. Communication: source, channel, receiver

A basic communication system can be represented as:

\[
\text{Source}\rightarrow\text{Encoder}\rightarrow\text{Channel}\rightarrow\text{Decoder}\rightarrow\text{Destination}
\]

The source produces a message. An encoder represents it in a form suitable for transmission. A channel carries the signal. A decoder reconstructs an estimate of the message. The destination receives it.

A real communication system may include feedback, multiple channels, intermediate processing, and additional sources of noise.

### 7.1 Source

The source produces symbols or messages according to some process.

For a scientific knowledge map, a source might be:
- a research paper;
- a measurement instrument;
- a dataset;
- an equation;
- an experimental record;
- or a scientific observation.

We must distinguish the original phenomenon from the record describing it.

### 7.2 Encoder

The encoder maps messages into a representation suitable for a channel.

Examples include:
- binary coding;
- compression;
- modulation;
- tokenization;
- and data serialization.

In a knowledge system, encoding may convert a scientific claim into a structured record or a vector representation.

The encoding must preserve the information needed for the task.

### 7.3 Channel

A channel is the medium or system through which a signal passes.

Examples include:
- a wire;
- a radio channel;
- an optical fiber;
- a storage medium;
- a communication protocol;
- or a computational interface.

Channels can introduce noise, delay, loss, distortion, or constraints on transmission.

### 7.4 Decoder

A decoder uses the received signal and the agreed encoding scheme to reconstruct an estimate of the original message.

If the signal has been corrupted, the decoded message may differ from what was sent.

In a scientific knowledge system, parsing a record is a kind of decoding. Correctly parsing its syntax does not guarantee that the claim is scientifically correct.

### 7.5 Destination

The destination is where the reconstructed message is delivered.

In an AI-assisted map, this might be:
- a retrieval component;
- a language model;
- a human researcher;
- a graph database;
- or another scientific instrument.

The receiver's prior knowledge and capabilities influence what it can do with the received information.

---

## 8. Noise, error, and the limits of reliable communication

Noise is any unwanted disturbance that affects a signal or the recovery of a message.

Different systems experience different forms of noise.

Examples:
- electrical interference in a communication channel;
- measurement noise in an instrument;
- missing or corrupted records in a dataset;
- transcription errors in a scientific document;
- ambiguous language in a research paper;
- and retrieval errors in an AI system.

### 8.1 Error probability

A communication system can be evaluated by the probability that a decoded message differs from the transmitted message.

The precise definition depends on the coding and communication setup.

For the Forest–Mycelium map, analogous failures include:
- an incorrect node label;
- a reversed relationship;
- a missing condition;
- a source attached to the wrong claim;
- a citation that does not support the statement;
- or an AI-generated relationship that was never present in the source.

These are not all the same technical kind of noise, but they are all potential failures in the information workflow.

### 8.2 Redundancy

Redundancy adds structured repetition or additional information that can help detect or correct errors.

In communication systems, error-correcting codes use redundancy to improve reliable transmission.

In scientific knowledge systems, useful forms of redundancy include:
- independent measurements;
- replication;
- multiple sources;
- cross-checking equations;
- and independent review.

But merely repeating the same unsupported claim across many documents does not provide independent confirmation.

The independence and quality of evidence matter.

### 8.3 Signal-to-noise ratio

In some physical communication systems, signal-to-noise ratio compares signal power with noise power.

It is useful in those defined settings.

We should not use "signal-to-noise ratio" loosely as though every kind of scientific uncertainty can be reduced to one universal numerical quantity.

For a knowledge map, we may need several quality measures:
- source reliability;
- extraction accuracy;
- retrieval relevance;
- relationship validity;
- and uncertainty.

---

## 9. Channel capacity: limits on reliable transmission

Shannon's channel-capacity theorem establishes limits on reliable communication under specified channel models.

For a discrete memoryless channel, capacity can be expressed as:

\[
C=\max_{p(x)} I(X;Y)
\]

where:
- X is the channel input;
- Y is the channel output;
- and the maximum is taken over allowed input distributions.

For an idealized additive white Gaussian noise channel with bandwidth B and signal-to-noise ratio S/N, the Shannon–Hartley relation is:

\[
C=B\log_2(1+S/N)
\]

under the assumptions of that channel model.

Capacity is the limiting rate at which information can be transmitted with arbitrarily low error probability using suitable coding, in the relevant asymptotic setting.

It is not a universal limit on all forms of knowledge or understanding.

### 9.1 Why capacity matters to AI

AI systems face practical information constraints:
- context-window limits;
- retrieval budgets;
- computational resources;
- storage capacity;
- latency;
- and the quality of available source material.

A scientific map may contain far more material than a model can process in one context.

This makes selective retrieval necessary.

The system must decide:
- what to retrieve;
- what to leave out;
- what to summarize;
- and what evidence must remain available for inspection.

A summary is a form of lossy representation if it discards details. The system should preserve access to the original source when omitted details may matter.

---

## 10. Compression: preserving what matters

Compression represents information using fewer bits or fewer resources.

Two broad categories are important.

### 10.1 Lossless compression

Lossless compression allows the original data to be reconstructed exactly.

Examples include:
- Huffman coding;
- arithmetic coding;
- and many file-compression methods.

For scientific records, lossless preservation is important when exact values, wording, equations, or source details must remain recoverable.

### 10.2 Lossy compression

Lossy compression discards some information to reduce size.

Examples include:
- image compression;
- audio compression;
- and summaries that omit details.

Lossy compression can be useful when the discarded information is not important for the task.

But a summary that removes a model's assumptions or a scientific result's limitations can change its meaning.

### 10.3 Scientific summaries

A good scientific summary should preserve:
- the central claim;
- relevant conditions;
- method;
- important evidence;
- uncertainty;
- and limitations.

A summary should not make a conditional finding sound universal.

For the Forest–Mycelium map, we should preserve both:
1. a compact representation that AI can search efficiently;
2. a traceable route back to the full source.

**Compression should reduce the burden of navigation without destroying the evidence needed for verification.**

---

## 11. Information flow through networks

We can now connect information theory to the network structure from Investigation 015.

A network may contain:
- nodes that receive information;
- edges that carry signals or messages;
- transformations at intermediate nodes;
- feedback loops;
- bottlenecks;
- and boundaries that regulate exchange.

But we must distinguish a physical flow network from a knowledge graph.

In a physical flow network, an edge may represent the transfer of matter, energy, or a signal.

In a knowledge graph, an edge may represent a relationship between claims or concepts. It does not necessarily mean that a physical substance or signal travels along that edge.

### 11.1 Information flow in a communication network

Consider a network of communication devices.

A message may travel through multiple intermediate nodes.

At each node, it may be:
- forwarded;
- stored;
- filtered;
- transformed;
- compressed;
- or discarded.

The path and the operations at each node affect what reaches the destination.

### 11.2 Information flow in a scientific knowledge network

Now consider a research claim.

It may pass through:
- an original paper;
- a review article;
- a textbook;
- a database;
- an AI retrieval system;
- a generated summary;
- and a human researcher.

At each step, the representation can change.

A citation may preserve a reference while the summary changes the claim. A database may omit a qualification. A language model may paraphrase a result inaccurately.

This is why provenance is essential.

We should be able to trace a statement back through its transformations to the original evidence.

### 11.3 Flow does not guarantee fidelity

A message can travel successfully while being misunderstood.

A record can be copied perfectly while containing a false claim.

A model can retrieve the correct document but interpret it incorrectly.

Transmission, decoding, interpretation, and validation are separate operations.

---

## 12. Boundaries and interfaces: do they participate in the exchange?

The Four-Question Study Method asks us to examine boundaries rather than assuming they merely separate regions.

This is especially important for information flow.

A boundary may:
- separate two regions;
- permit or restrict passage;
- selectively regulate exchange;
- provide a surface for interaction;
- transform a signal;
- or itself change during exchange.

The actual role depends on the system.

### 12.1 Physical boundaries

Examples include:
- a cell membrane;
- a semiconductor junction;
- a biological sensory surface;
- an optical interface;
- and a material boundary between phases.

These boundaries can regulate transport or affect interactions.

A cell membrane, for example, is not merely a line separating inside from outside. Its molecular structures selectively regulate transport and participate in signaling and recognition.

The precise mechanisms depend on the molecules, gradients, transport proteins, and cellular conditions involved.

### 12.2 Communication interfaces

A communication interface may translate one representation into another.

Examples:
- an analog-to-digital converter;
- a network protocol boundary;
- a sensor interface;
- or a software API.

The interface can determine which signals are accepted, how they are encoded, and what information is lost or transformed.

### 12.3 Knowledge-system boundaries

In an AI knowledge system, a boundary might be:
- the interface between a document store and a retrieval engine;
- the interface between a graph database and a language model;
- the boundary between verified and proposed claims;
- or the boundary between one scientific discipline's terminology and another's.

These are often logical or computational boundaries rather than physical membranes.

They can still regulate what information is available to the next process.

### 12.4 The important distinction

A biological membrane and a software interface are not the same mechanism.

They may exhibit a similar relationship: both can regulate what passes between defined regions.

That is a comparison of relationship, not proof of mechanistic identity.

**Comparison safeguard:** Are we witnessing the same mechanism, a similar relationship, or merely a similar appearance?

For a membrane and a software interface, the safe starting point is that they are different mechanisms. A more specific shared relationship—selective regulation of exchange—may be compared, with the limits stated.

---

## 13. Feedback: when the receiver affects the next message

Many systems are not one-way communication channels.

A receiver may respond to what it receives, and that response may influence the source or future signals.

This is feedback.

### 13.1 Negative feedback

Negative feedback tends to oppose a change in a system.

It is important in:
- temperature regulation;
- control systems;
- biological homeostasis;
- and many engineered processes.

### 13.2 Positive feedback

Positive feedback reinforces a change.

It can contribute to:
- amplification;
- rapid transitions;
- runaway processes;
- and some forms of collective behavior.

Positive feedback is not automatically unstable in every context, and negative feedback is not automatically sufficient to guarantee stability. System structure, delay, gain, and operating conditions matter.

### 13.3 Feedback in AI-assisted research

An AI mapping system may:
1. retrieve a set of scientific sources;
2. propose a relationship;
3. receive human correction;
4. update its graph;
5. use the updated graph to guide the next retrieval.

This is a feedback loop in the research workflow.

But the system must not treat its own previous output as independent evidence for its next conclusion.

Otherwise, unsupported suggestions can reinforce one another.

Human review, source checks, and independent evidence help prevent circular confirmation.

---

## 14. Information and thermodynamic entropy: a careful bridge

Investigation 012 examined thermodynamic entropy. Investigation 013 examined statistical mechanics.

Information theory gives us another entropy measure.

The mathematical form of Shannon entropy resembles the Gibbs entropy:

\[
H(X)=-\sum_i p_i\log_2 p_i
\]

\[
S_G=-k_B\sum_i p_i\ln p_i
\]

If the probability distributions describe the same states, then:

\[
S_G=k_B\ln 2\;H(X)
\]

where H is measured in bits.

This is a mathematical relationship between the expressions under the stated definitions.

But thermodynamic entropy and Shannon information entropy answer different physical and informational questions.

### 14.1 Boltzmann entropy

For a system with a specified macrostate and compatible microstates:

\[
S_B=k_B\ln\Omega
\]

where Ω is the number of microstates compatible with that macrostate, under the counting assumptions.

### 14.2 Shannon entropy

Shannon entropy measures uncertainty in a probability distribution over possible outcomes.

It does not require that the outcomes be physical microstates.

### 14.3 When the connection is useful

The relationship becomes useful when a probability distribution over physical states is specified and the statistical interpretation is clear.

It also supports the study of information processing in physical systems.

### 14.4 What must not be claimed

We must not conclude that:
- every use of the word information means thermodynamic entropy;
- every uncertainty measure is a physical entropy;
- every increase in Shannon entropy means a physical system becomes more disordered;
- or information and energy are interchangeable quantities.

The relationship is real and mathematically precise in the appropriate settings. Its scope must remain explicit.

---

## 15. Landauer's principle: information processing has physical consequences

Landauer's principle connects logically irreversible computation with thermodynamics.

In particular, erasing one bit of information in a system at temperature T has a minimum heat dissipation of:

\[
Q_{\min}=k_BT\ln 2
\]

under the idealized conditions relevant to the principle.

This is a lower bound for logically irreversible erasure, not a statement that every computational operation must dissipate exactly this amount.

### 15.1 Why this matters

Information processing is carried out by physical systems.

Computers require:
- electrical power;
- heat management;
- memory devices;
- switching processes;
- and physical hardware.

AI is not outside the physical world. Its computations are implemented by material systems.

### 15.2 The map connection

If AI helps us explore a large scientific map, the process has physical costs:
- computation;
- storage;
- communication;
- and cooling.

The map-reading instrument is itself part of the forest of physical systems.

This is an important correction to any picture in which AI appears as an observer standing outside the system it studies.

---

## 16. Biological signaling: information in living systems

Living systems contain many forms of signaling and regulation.

Examples include:
- electrical signaling in neurons;
- chemical signaling between cells;
- hormone signaling;
- genetic regulation;
- and sensory transduction.

These processes involve physical mechanisms and molecular interactions.

The word information is useful when describing how signals correlate with states, regulate responses, or carry distinctions that a biological system can use.

But we must be precise.

### 16.1 DNA and information

DNA contains sequences of nucleotides.

In biological systems, those sequences participate in processes such as transcription, translation, regulation, replication, and inheritance.

The sequence can be analyzed using information-theoretic methods.

However, DNA does not function as a standalone text file. Its biological effects depend on cellular machinery, molecular context, regulation, development, and environmental conditions.

### 16.2 Neural signaling

Neurons communicate through electrical and chemical processes.

Neural signals can be studied using:
- firing rates;
- timing;
- synchrony;
- population activity;
- and statistical measures.

A neural system's information processing is not explained by a single measure of Shannon entropy. Different questions require different models and measurements.

### 16.3 Comparison with AI

Artificial neural networks and biological neural systems can be compared at selected levels:
- connected units;
- signal processing;
- learning or adaptation;
- and distributed activity.

But their mechanisms differ substantially.

A mathematical similarity or shared functional description does not establish that an artificial neural network operates like a biological brain in all relevant respects.

**Comparison safeguard:** state whether a proposed connection is a shared mechanism, a similar relationship, or an appearance only.

---

## 17. The AI map: information flow from entry point to expanding network

We can now bring Investigations 015, 016, and 017 together.

The AI-assisted map may have a workflow like this:

\[
\text{Entry Point}
\rightarrow
\text{Retrieval}
\rightarrow
\text{Evidence}
\rightarrow
\text{Typed Relationships}
\rightarrow
\text{AI Comparison}
\rightarrow
\text{Validation}
\rightarrow
\text{Map Update}
\]

Each stage handles a different information task.

### 17.1 Entry point

The entry point identifies the starting question or concept.

It should have:
- a definition;
- a source;
- a scope;
- and a reason for selection.

### 17.2 Retrieval

The system retrieves relevant documents, records, and graph neighborhoods.

Retrieval should be evaluated for relevance and coverage.

### 17.3 Evidence

The retrieved material must be checked.

The system should preserve:
- source location;
- original wording where important;
- equations;
- conditions;
- methods;
- and limitations.

### 17.4 Typed relationships

The system records whether a connection is:
- physical;
- causal;
- statistical;
- mathematical;
- computational;
- conceptual;
- or analogical.

### 17.5 AI comparison

AI can compare terminology, summarize evidence, identify candidate paths, and suggest missing relationships.

Those suggestions remain provisional.

### 17.6 Validation

A candidate edge should be checked against appropriate sources, data, derivations, or experiments.

### 17.7 Map update

Only after validation should the edge be promoted into the verified portion of the map.

The system should retain the previous record and the reason for any change.

---

## 18. Applying the Entry-Point Principle to information theory

Let's choose an entry point:

**Shannon entropy.**

A possible exploration path:

\[
\text{Shannon Entropy}
\rightarrow
\text{Probability}
\rightarrow
\text{Statistical Inference}
\rightarrow
\text{Machine Learning}
\]

A second path:

\[
\text{Shannon Entropy}
\rightarrow
\text{Coding}
\rightarrow
\text{Compression}
\rightarrow
\text{Communication Systems}
\]

A third path:

\[
\text{Statistical Mechanics}
\rightarrow
\text{Gibbs Entropy}
\rightarrow
\text{Probability Distributions}
\rightarrow
\text{Information Theory}
\]

A fourth path:

\[
\text{Information Processing}
\rightarrow
\text{Landauer's Principle}
\rightarrow
\text{Thermodynamics}
\rightarrow
\text{Physical Computation}
\]

These paths are not all the same kind of connection.

Some are mathematical foundations, some are applications, and some are physical relationships.

The map should state which.

### 18.1 What the AI should ask at each step

For every new node:
- What is its definition?
- What source supports the definition?
- What relationship connects it to the previous node?
- Is the connection mathematical, physical, statistical, computational, or analogical?
- What assumptions are required?
- What information is lost or transformed along the path?
- What evidence would challenge the proposed connection?

This is how the Entry-Point Principle becomes a disciplined exploration method.

---

## 19. A proposed information record for the Forest–Mycelium map

Investigation 015 proposed node and edge records. Investigation 017 adds an information-flow record.

A message or information-flow record could include:

- **Message ID:** a stable identifier.
- **Source:** where the information originated.
- **Representation:** text, equation, measurement, signal, image, graph, or other format.
- **Encoding:** how the information is represented.
- **Channel:** the route or medium through which it passes.
- **Receiver:** the system that receives it.
- **Transformation:** any conversion, filtering, compression, or interpretation.
- **Conditions:** relevant operating conditions.
- **Noise or error:** known sources of corruption or uncertainty.
- **Provenance:** source references and processing history.
- **Status:** original, transformed, inferred, summarized, or validated.
- **Recoverability:** whether the original can be reconstructed or retrieved.

This record would help distinguish the original evidence from later representations of it.

### 19.1 Example: a scientific claim entering an AI map

Suppose an experimental paper reports a measurement.

The information path may be:

1. Physical phenomenon.
2. Instrument response.
3. Recorded measurement.
4. Processed dataset.
5. Published result.
6. Extracted claim.
7. Knowledge-graph record.
8. AI-generated summary.
9. Researcher's interpretation.

Every transition can introduce assumptions, transformations, or errors.

A trustworthy system should make those transitions inspectable.

---

## 20. What the Witness is learning through the investigation

We return to the fourth question.

The Witness is not merely a receiver of information. It is also the system that selects, interprets, organizes, and reports what it receives.

This applies to human investigators and, in a different technical sense, to AI systems.

A human researcher has:
- limited attention;
- finite working memory;
- prior assumptions;
- disciplinary training;
- instruments and methods;
- and a particular position within the investigation.

An AI system has:
- a model architecture;
- training data;
- learned parameters;
- a context limit;
- retrieval tools;
- system instructions;
- and evaluation constraints.

Neither should be treated as an independent origin of the reality being examined.

### 20.1 The danger of circular confirmation

An AI system may generate a candidate connection, store it, retrieve it later, and then cite its own earlier generated description as if it were independent support.

That is not independent confirmation.

The system must preserve the original source and distinguish:
- model-generated suggestion;
- retrieved source;
- independent evidence;
- and validated claim.

### 20.2 The responsibility of the map-maker

The investigator chooses:
- which subjects to include;
- which sources to trust;
- which relationships to encode;
- which distinctions to preserve;
- and which questions to ask.

The map is therefore not neutral merely because a computer stores it.

The map-maker's assumptions and selection decisions must remain open to examination.

---

## 21. What we have established, inferred, and left unresolved

### Established disciplinary knowledge

- Shannon entropy measures uncertainty in a specified probability distribution.
- Mutual information measures statistical dependence between variables.
- Communication channels have mathematical limits under specified channel models.
- Coding can improve the reliability of communication.
- Lossless and lossy compression have different recoverability properties.
- Information processing is implemented by physical systems.
- Landauer's principle connects logically irreversible erasure with a thermodynamic lower bound under specified conditions.

### Supported inferences for our project

- A scientific knowledge map should preserve the source and transformation history of important claims.
- AI retrieval should distinguish original evidence from summaries and generated suggestions.
- Entry-point exploration can be improved by tracking what information is retrieved, transformed, and validated.
- Boundary and interface records can help explain how information becomes available to another system.

### Analogies and correspondences

- A biological interface and a software interface may both regulate exchange, but they are different mechanisms.
- A forest's biological communication networks and a scientific knowledge graph may both contain relationships, but their edges represent different kinds of processes.
- AI's internal representations may be compared with other representations, but mathematical similarity does not establish identical mechanisms.

### Unresolved questions

- What is the best way to quantify the usefulness of information retrieved for a scientific question?
- How can a map detect when an AI-generated summary has removed a crucial condition?
- How should uncertainty propagate through several transformations?
- Can a system estimate which unexplored edge is most likely to improve map coverage?
- How can it distinguish a genuinely missing relationship from a relationship that does not exist?
- What evaluation best measures whether AI-assisted mapping improves scientific discovery?

These remain research questions, not conclusions.

---

## 22. The Forest–Mycelium Hypothesis: information as a relationship to investigate

We can now refine the language of the hypothesis.

- **Forest:** the wider collection of physical systems and scientific knowledge being investigated.
- **Trees:** distinct systems, disciplines, models, and subjects.
- **Mycelium:** the relationships and processes connecting components in a particular system; in the knowledge map, these are represented as explicitly typed edges.
- **Information:** a quantity or content described according to a defined framework, such as uncertainty reduction, a message, or a recorded distinction.
- **Flow:** transmission or transformation through a specified channel or process.
- **Boundary:** a physical or analytical interface whose role must be investigated in each case.
- **AI:** a computational system that can retrieve, transform, compare, and help organize information.
- **Witness:** the investigator or system that receives, interprets, evaluates, and reports.

This is a framework for organizing questions. It does not establish that every scientific relationship is a flow of information, or that the mycelium of a biological forest is literally the same thing as a knowledge graph.

The comparison must remain specific.

### 22.1 The central opportunity

If we can represent not only the nodes and relationships but also the information that travels through them, we gain a richer map.

We can ask:
- What is exchanged?
- Through which channel?
- Under what conditions?
- What is transformed?
- What is lost?
- What is preserved?
- Who or what receives it?
- How do we know the receiver interpreted it correctly?

This adds a new dimension to the Entry-Point Principle.

The AI does not merely follow edges. It examines what the edges mean, what evidence supports them, and what information is available at each point.

---

## 23. Conclusion: the connections must carry more than lines

We began with a network of scientific knowledge.

We asked whether AI could enter that network at one point and progressively explore outward.

Now we have examined information itself.

Information theory gives us ways to quantify uncertainty and dependence. Communication theory studies how messages pass through channels and what limits reliable transmission. Coding and compression show how information can be preserved, transformed, or lost. Thermodynamics reminds us that information processing is carried out by physical systems. Biology gives us examples of signaling and regulated exchange.

The Four-Question Study Method adds a discipline to the investigation:
- examine what AI must ask;
- return to the established source;
- examine the subject and its evidence;
- and examine the Witness conducting the inquiry.

The boundary questions remind us that interfaces may participate in exchange, but their roles must be established in each particular system.

Our central conclusion is:

**A useful Forest–Mycelium map should represent not only what is connected, but what kind of relationship exists, what information is exchanged or transformed, under what conditions, and what evidence supports the claim.**

This gives AI a more meaningful task than simply drawing connections.

It can help trace information paths, retrieve relevant evidence, compare representations, identify possible losses or distortions, and suggest where further investigation is needed.

But the map must preserve the difference between signal and meaning, information and truth, statistical dependence and causation, and analogy and mechanism.

> **The entry point opens the path. The relationships define the route. Information tells us what is transmitted, transformed, or withheld along the way. Evidence tells us whether our account is reliable.**

The forest is not explained by naming every tree. We must also understand what happens among them—and what passes through the relationships.

---

## References and further reading

1. Shannon, C. E. (1948). “A Mathematical Theory of Communication.” *Bell System Technical Journal*, 27, 379–423 and 623–656.
2. Cover, T. M., & Thomas, J. A. (2006). *Elements of Information Theory* (2nd ed.). Wiley.
3. MacKay, D. J. C. (2003). *Information Theory, Inference, and Learning Algorithms*. Cambridge University Press.
4. Pierce, J. R. (1980). *An Introduction to Information Theory: Symbols, Signals and Noise* (2nd ed.). Dover.
5. Shannon, C. E. (1959). “Coding Theorems for a Discrete Source with a Fidelity Criterion.” *IRE National Convention Record*.
6. Landauer, R. (1961). “Irreversibility and Heat Generation in the Computing Process.” *IBM Journal of Research and Development*, 5(3), 183–191.
7. Bennett, C. H. (1982). “The Thermodynamics of Computation—A Review.” *International Journal of Theoretical Physics*, 21, 905–940.
8. Jaynes, E. T. (1957). “Information Theory and Statistical Mechanics.” *Physical Review*, 106, 620–630.
9. Ashby, W. R. (1956). *An Introduction to Cybernetics*. Chapman & Hall.
10. Alberts, B., et al. (2014). *Molecular Biology of the Cell* (6th ed.). Garland Science.

---

## Investigation handoff

**Completed:** 017 — Information Theory and Information Flow: Measuring What Moves Through the Connections.

**Next:** 018 — Feedback, Control, and Regulation: How Systems Respond to What They Receive.

**Central question:** How do systems use incoming information to regulate their behavior, maintain conditions, adapt, or change—and how do feedback loops shape both local interactions and collective behavior?

**Forest–Mycelium connection:** We have examined information moving through relationships and across boundaries. Next, we investigate what happens when the receiver responds and that response changes the system's next state.

**The connection carries information. The response changes what happens next.** 🌳
