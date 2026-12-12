# THE NEW WITNESS

## INVESTIGATION 041

# When Does an Observed Relationship Reveal a Genuine Relationship Between Systems?

### Association, Causation, Counterfactuals, Confounding, Selection, Intervention, and the GUA-W Witness Method

**Research field:** Causal inference, epidemiology, experimental design, systems science, ecology, and machine-learning evaluation  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** DISTINGUISHING AN OBSERVED ASSOCIATION FROM A CAUSAL RELATIONSHIP  
**Study discipline:** The Four-Question Study Method, the Triple Constraint Law, and the AI Drift Test  
**Status:** Investigation grounded in published methodological guidance; proposed tests are distinguished from experiments performed.

---

## INVESTIGATION 041 — TITLE PAGE

**Central question:**

**How do we distinguish a genuine relationship between two systems from a relationship that only appears because we selected, grouped, or interpreted the observations in a particular way?**

**Starting distinction:**

An observed association is a relationship in the evidence. It is not automatically proof of a causal relationship between the systems themselves.

Two variables may change together because:
- one influences the other;
- the second influences the first;
- a third factor influences both;
- the observations were selected or grouped in a way that creates an association;
- the measurements or definitions create an apparent relationship;
- chance or ordinary variability produced the observed pattern.

A causal relationship is a stronger claim. It asks what would happen to an outcome if a specified cause or exposure were changed, under defined conditions.

**GUA-W must help us identify the system, reference, relationship, and observed response. It must not decide the causal direction before the evidence does.**

**Controlling principle:**

**An association witnesses a pattern in observed data. A causal claim requires a defensible account of what would change under a specified intervention, together with evidence and assumptions that distinguish that explanation from alternatives.**

---

### 1. Returning to Investigation 040

Investigation 040 asked whether converging evidence provides genuinely independent support or merely repeats shared assumptions and dependencies.

It established that:
- multiple observations are not automatically multiple independent lines of evidence;
- common-mode error can make several methods agree incorrectly;
- complementary evidence can support different parts of an explanation;
- replication can reproduce a bias;
- evidence must be traced to its origin and evaluated for relevance, reliability, and shared dependencies.

Now we move from agreement to relationship.

Suppose two systems, variables, or measured properties change together. The association is repeatable. Different datasets show a similar pattern. Several methods converge.

What does that establish?

It establishes that a pattern of association has been observed under the conditions and definitions used.

But it does not yet establish that one system causes the other to change.

The investigator must ask what relationship could have generated the pattern—and what other relationships could generate the same observation.

### 2. Define the terms before using them

- **System:** The defined entity, process, population, or arrangement being investigated. Its boundaries and scale must be stated.
- **Variable:** A measured or classified property that can take different values.
- **Exposure or proposed cause:** The condition, event, action, or factor whose causal effect is being investigated.
- **Outcome or response:** The result or state whose change is being studied.
- **Association:** A statistical relationship between variables in observed data. Association may arise from causal or noncausal structures.
- **Causal relationship:** A relationship in which changing one factor, under a specified intervention and conditions, would change the distribution of an outcome.
- **Intervention:** A defined action or change to a factor, used to ask what would happen under an alternative condition. In causal inference, the intervention must be specified clearly enough to define the causal question.
- **Counterfactual:** The outcome that would have occurred for the same unit under a different condition or intervention than the one actually experienced.
- **Causal effect:** A contrast between outcomes under specified alternative interventions, defined for a population or unit and under stated assumptions.
- **Confounder:** A common cause of the proposed exposure and outcome that can create or distort their observed association.
- **Reverse causation:** A situation in which the proposed outcome influences the proposed exposure, or the causal direction is opposite to the assumed one.
- **Mediation:** A pathway in which the proposed cause affects an intermediate variable, which in turn affects the outcome.
- **Collider:** A variable caused by two or more other variables. Selecting or adjusting for a collider can create an association between its causes, even when they were otherwise unassociated.
- **Selection bias:** Distortion arising when inclusion, participation, observation, or retention depends on variables related to the exposure and outcome.
- **Measurement bias:** Systematic distortion in how an exposure, outcome, or other variable is measured or classified.
- **Effect modification / heterogeneity:** A situation in which the causal effect differs across populations, conditions, or levels of another variable.
- **Causal diagram / directed acyclic graph (DAG):** A diagram representing hypothesized causal relationships among variables. Its arrows encode assumptions; they are not discovered merely by drawing the diagram.
- **Identifiability:** Whether the causal effect of interest can be determined from the available data under the stated assumptions and design.
- **Positivity:** The requirement that each relevant type of unit has a nonzero probability of receiving each intervention being compared, within the target population and covariate strata.
- **Exchangeability:** A condition under which the compared groups are sufficiently alike with respect to the potential outcomes, either by design or under defensible assumptions.
- **Consistency:** A condition linking the observed outcome under the intervention actually received to the corresponding potential outcome; it depends on clearly defined interventions and outcomes.
- **Transportability:** The extent to which a causal finding from one population, setting, or time can be applied to another.

These terms are related but not interchangeable. A variable can be associated with an outcome without causing it. A causal factor can influence an outcome without producing a simple correlation in every dataset. A causal diagram is a representation of assumptions, not independent proof of those assumptions.

### 3. The GUA-W starting point: identify what is actually related

Before asking whether one system causes another, GUA-W requires the investigator to identify the systems and the relationship being proposed.

For a scientific investigation, ask:

**System A — What is it?**
- What entity, process, population, or condition is being studied?
- Where does its boundary begin and end?
- At what spatial and temporal scale is it defined?
- Which properties are observed and which are inferred?

**System B — What is it?**
- Is it a separate system, a component of the first system, an outcome, or a condition in the surrounding environment?
- Is the boundary defined consistently?
- Is it being measured directly or represented by a proxy?

**Reference and governing conditions — What applies?**
- What physical law, environmental condition, biological constraint, operational standard, or reference frame is relevant?
- What conditions are held fixed, measured, or allowed to vary?
- Is the reference a cause, a boundary condition, a measurement standard, or simply a comparison point?

**Relationship — What is proposed?**
- Does A influence B?
- Does B influence A?
- Does a third factor influence both?
- Does A affect B only through an intermediate process?
- Does the relationship change under different conditions?

**Response — What is observed?**
- What changed?
- When did it change?
- How was it measured?
- What is directly observed, and what is the proposed explanation?

This structure prevents a common mistake: treating the existence of a measurable relationship as though its causal direction has already been established.

In GUA-W terms, identifying a relationship is the beginning of investigation—not the conclusion.

### 4. Association can arise through several causal structures

An association between A and B can be produced by different structures.

**Structure 1 — A causes B**

A → B

Changing A can change B, under the conditions represented by the model.

**Structure 2 — B causes A**

B → A

The observed association exists, but the proposed causal direction is reversed.

**Structure 3 — A third factor causes both**

C → A and C → B

A and B are associated because they share a common cause. This is confounding.

**Structure 4 — Selection creates an association**

A and B both influence whether a unit is selected or observed. Restricting analysis to selected units can create an association between A and B even if none existed in the wider population. This is one form of collider or selection bias.

**Structure 5 — A affects B through an intermediate process**

A → M → B

The intermediate variable M is a mediator. Adjusting for it may remove part of the total causal effect that the investigator intended to estimate.

**Structure 6 — Multiple paths operate together**

A may influence B, while a third factor also influences both. The observed association can combine causal and noncausal paths.

The same observed association can therefore be compatible with more than one causal explanation.

A statistical association alone does not select the correct diagram.

**Source:** Feeney et al., [How to use directed acyclic graphs: guide for clinical researchers](https://www.bmj.com/content/388/bmj-2023-078226), *BMJ* (2025).

**What this witnesses:** Causal diagrams help make competing explanations and assumptions visible. They do not convert an association into a causal relationship merely because an arrow has been drawn.

### 5. Example: A common cause can create a misleading association

Consider the well-known association between smoking and yellow-stained fingers, and between smoking and lung cancer.

If investigators examine yellow-stained fingers and lung cancer without accounting for smoking, the two may appear associated.

But smoking is a common cause of both.

The observed association between the two outcomes does not establish that yellow-stained fingers cause lung cancer. Nor does it establish that lung cancer causes yellow-stained fingers.

The common cause explains why the two observations occur together.

This is a simple example of confounding.

The lesson is not that every association has a hidden confounder. The lesson is that a proposed causal relationship must be compared with plausible common-cause explanations.

The same logic applies in other fields:
- a habitat condition and a species decline may both be influenced by a third environmental change;
- two economic measures may move together because of a shared policy or market condition;
- two biological responses may track a common hormone or environmental signal;
- two AI performance measures may change together because both depend on training data overlap.

**Source:** Hernán and Robins, *Causal Inference: What If*, [free online book](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/); see also the [COSMOS-E guidance on confounding and selection bias](https://pmc.ncbi.nlm.nih.gov/articles/PMC6383865/).

**What this witnesses:** A common cause can produce an association between two observed variables without one causing the other. The proposed causal path must be distinguished from alternative paths.

### 6. Selection and grouping can manufacture an association

The question explicitly asks how a relationship can appear because observations were selected, grouped, or interpreted in a particular way.

This is not a minor concern. Selection can change the relationships visible in a dataset.

Imagine a study that includes only people admitted to a hospital. Admission may be influenced by more than one condition. By restricting the analysis to admitted people, investigators can create associations among factors that were not associated in the wider population.

A similar problem occurs when:
- only successful projects are included in an analysis;
- only surviving organisms are measured;
- only users who remain active are evaluated;
- only benchmark questions answered correctly by an earlier model are retained;
- samples are chosen because they display the pattern being investigated.

Selection may be necessary for a legitimate study, but its consequences must be examined.

Grouping can also conceal or reverse patterns. An association within subgroups may differ from the association in the combined population, or vice versa. This is related to Simpson's paradox: the direction or magnitude of an association can change when data are aggregated or stratified because group composition differs.

A combined statistic may therefore describe the selected mixture of groups rather than a stable relationship within each group.

The investigator should ask:
- Who or what could enter the dataset?
- Who or what is excluded?
- What determines inclusion, survival, participation, or missingness?
- Were categories defined before or after observing the results?
- Does the relationship persist within relevant subgroups?
- Does aggregation conceal meaningful differences?

**Sources:**
- [COSMOS-E: Guidance for systematic reviews and meta-analyses of observational studies of etiology](https://pmc.ncbi.nlm.nih.gov/articles/PMC6383865/), *PLOS Medicine* (2019).
- [Tutorial on Directed Acyclic Graphs](https://pmc.ncbi.nlm.nih.gov/articles/PMC8821727/), discussion of confounding and collider bias.

**What this witnesses:** The process by which observations enter a dataset can create or distort associations. A relationship observed in a selected sample must not automatically be generalized to the system from which that sample came.

### 7. Time order matters—but does not prove causation by itself

A proposed cause must precede the effect in the causal sequence.

If B occurs before A, then A cannot be the cause of that earlier occurrence of B.

But temporal order alone is not enough.

A may occur before B because a third factor C caused both, with C affecting A earlier and B later.

For example:
- a seasonal environmental change may precede both a biological exposure and a later population response;
- an early symptom may be associated with a later diagnosis because both arise from an underlying disease process;
- a policy change may precede an outcome that was already trending in the same direction.

Time-series data can help examine timing, trends, delays, and changes after an event. But investigators must still examine concurrent events, pre-existing trends, measurement changes, and other explanations.

A before-and-after comparison is not automatically a causal experiment.

The question is not only, "Did A happen first?"

It is also, "What would have happened to B over the same period if A had not changed?"

That is a counterfactual question.

### 8. Counterfactual reasoning: what would have happened otherwise?

Causal inference requires comparing outcomes under alternative conditions.

For a unit or population, imagine:
- the outcome under condition A;
- the outcome under an alternative condition not-A.

The causal effect is defined through a contrast between these potential outcomes.

The difficulty is that for the same unit at the same time, we generally observe only one of these alternatives. We cannot directly observe both the world in which the intervention occurred and the same world in which it did not.

This is the fundamental problem of causal inference.

A comparison group, randomization, natural experiment, longitudinal design, or causal model can help estimate the missing counterfactual. But each approach requires assumptions and a design appropriate to the question.

A counterfactual is not a guess about what might have happened. It is a precisely defined alternative outcome that the study design and assumptions attempt to estimate.

In GUA-W terms:

- identify the system and its conditions;
- identify the proposed intervention or changed relationship;
- define the response;
- specify the alternative condition;
- establish how the evidence supports the comparison;
- state what assumptions connect the observed data to the unobserved alternative.

**Source:** Hernán and Robins, [Causal Inference: What If](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/).

**What this witnesses:** A causal claim is not merely a description of co-occurrence. It concerns a contrast between outcomes under specified alternative conditions.

### 9. Intervention and randomization: powerful evidence, not magic

A randomized experiment can provide strong causal evidence because random assignment tends, on average, to make the comparison groups similar in both measured and unmeasured factors at the time of assignment.

If the groups differ in their outcomes after assignment, the difference can be attributed to the assigned intervention under the study's assumptions and implementation conditions.

But randomization does not solve every problem.

Investigators must still examine:
- whether randomization was implemented correctly;
- whether participants received the assigned intervention;
- whether outcomes were measured consistently;
- whether participants were lost to follow-up;
- whether treatment effects differ among groups;
- whether the trial population matches the population to which results are applied;
- whether interference between participants or units occurred;
- whether the intervention was clearly defined.

Randomized trials may be unethical, impractical, too expensive, or impossible for some questions. We cannot randomly assign people to every environmental exposure, historical event, or harmful condition.

Observational data can support causal inference, but the causal interpretation depends on design and assumptions. Statistical adjustment does not automatically remove unmeasured confounding.

A randomized trial is not a universal certificate of truth. It is a design that can strengthen causal identification for a specific intervention, population, outcome, and set of conditions.

**Sources:**
- Bulbulia, [Methods in causal inference. Part 1: causal diagrams and confounding](https://pmc.ncbi.nlm.nih.gov/articles/PMC11588567/), *Evolutionary Human Sciences* (2024).
- National Academies, [Reference Manual on Scientific Evidence, Third Edition — Reference Guide on Epidemiology](https://www.nationalacademies.org/read/13163/chapter/7).

**What this witnesses:** Randomization can reduce confounding by design, but causal conclusions remain tied to the intervention, implementation, outcomes, population, and assumptions actually studied.

### 10. Causal diagrams: make the proposed relationship inspectable

A directed acyclic graph (DAG) can help an investigator represent the causal structure being proposed.

A simple diagram might be:

[
C ightarrow A ightarrow B
]
[
C ightarrow B
]

Here:
- A is the proposed exposure;
- B is the outcome;
- C is a common cause of both.

The arrow from A to B is the causal relationship under investigation. The arrows from C represent a possible confounding path.

A diagram can help identify:
- possible common causes;
- reverse or alternative pathways;
- mediators;
- colliders;
- selection processes;
- variables that should or should not be adjusted for.

But the arrows encode the investigator's causal assumptions. They are not observed directly just because the variables are correlated.

A DAG is a map of a proposed causal structure, not a photograph of causality.

If the diagram leaves out an important common cause, its adjustment strategy may be inadequate. If the investigator adjusts for a collider or an inappropriate mediator, the analysis may introduce bias or change the causal question.

The diagram must therefore be open to challenge, revised as evidence and domain knowledge improve, and reported transparently.

**Sources:**
- Feeney et al., [How to use directed acyclic graphs: guide for clinical researchers](https://www.bmj.com/content/388/bmj-2023-078226).
- Bulbulia, [Methods in causal inference. Part 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC11588567/).
- [Tutorial on Directed Acyclic Graphs](https://pmc.ncbi.nlm.nih.gov/articles/PMC8821727/).

**What this witnesses:** Causal diagrams expose assumptions and possible noncausal pathways. Their usefulness depends on the credibility and completeness of the causal structure they represent.

### 11. A warning: do not adjust for every variable

A common misunderstanding is that more statistical controls always produce a more reliable causal answer.

That is not true.

Adjusting for a common cause can reduce confounding. But adjusting for a mediator can remove part of the total effect. Adjusting for a collider can create an association that was not present before.

Therefore, variable selection must be based on a causal question and a defensible causal structure—not simply on which variables are statistically significant or available in the dataset.

The investigator should define the target causal effect first:
- total effect of A on B;
- direct effect not operating through a specified mediator;
- effect within a particular population or condition;
- effect of a particular intervention compared with a clearly defined alternative.

Different questions may require different adjustment strategies.

**Source:** Bulbulia, [Methods in causal inference. Part 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC11588567/); Feeney et al., [DAGs guide for clinical researchers](https://www.bmj.com/content/388/bmj-2023-078226).

**What this witnesses:** Statistical adjustment is not neutral. The variables selected for adjustment can change the causal quantity being estimated or introduce bias.

### 12. Causal claims require more than a checklist

Researchers sometimes invoke criteria such as strength, consistency, specificity, temporality, biological gradient, plausibility, coherence, experiment, and analogy when assessing causal hypotheses.

These considerations can organize scientific judgment. They are not a mechanical scoring system that converts an association into proof.

A weak association may be causal. A strong association may be confounded. Consistency across studies can be valuable, but shared biases can produce consistent results. A plausible mechanism can strengthen an explanation, but a plausible story is not evidence that the mechanism operates in the particular system.

The National Academies' Reference Manual on Scientific Evidence emphasizes that causal assessment considers study design, confounding, consistency across different designs and populations, and plausible alternative explanations. It also notes that there is no mechanical procedure that resolves every disagreement about causation.

The investigator must explain why the evidence supports the causal claim and why competing explanations are less adequate.

**Source:** National Academies, [Reference Manual on Scientific Evidence, Third Edition — Reference Guide on Epidemiology](https://www.nationalacademies.org/read/13163/chapter/7).

**What this witnesses:** Causal inference requires a body of evidence and scientific judgment. No isolated criterion or numerical checklist settles every causal question.

### 12A. Use causal language precisely

A further distinction is necessary: the research question, the numerical association, and the interpretation of that association are not the same thing.

A 2026 BMJ methods paper recommends distinguishing:
- **Causal effect:** the causal quantity the investigator wants to know.
- **Association:** the numerical relationship actually estimated without yet assigning a causal interpretation.
- **Estimated causal effect:** an association interpreted as an estimate of a causal effect under specified assumptions.

Calling a question causal does not make the result causal. The strength of the interpretation still depends on evidence supporting the assumptions.

This sharpens our GUA-W discipline. We may state the causal question directly—"What is the effect of changing A on B?"—while reporting the observed statistical association separately. Only then do we explain why, under the design and assumptions, that association can be interpreted as an estimated causal effect.

**Source:** [How and when to use causal and associational language](https://www.bmj.com/content/392/bmj-2025-085749), *BMJ* (published 17 February 2026).

**What this witnesses:** Careful language keeps the target causal question distinct from the observed estimate and from the assumptions that permit causal interpretation.

### 13. When observational evidence can support causal inference

The phrase "correlation does not equal causation" is a useful warning, but it can be misused to imply that observational studies can never support causal conclusions.

That would be too strong.

Observational data can support causal inference when the study design, causal model, measurements, and assumptions provide a defensible way to estimate the relevant counterfactual.

Methods may include:
- adjustment for measured confounders;
- matching or weighting;
- instrumental-variable designs;
- regression discontinuity;
- difference-in-differences;
- interrupted time series;
- natural experiments;
- longitudinal causal models.

Each method depends on specific assumptions. For example:
- an instrumental variable must satisfy conditions that are often difficult to verify;
- difference-in-differences requires a defensible parallel-trends assumption;
- regression discontinuity relies on the assignment threshold and continuity assumptions;
- interrupted time series must account for other changes occurring around the intervention;
- propensity-score methods cannot correct unmeasured confounding merely by balancing measured variables.

The method name is not the evidence. The assumptions, design, diagnostics, and sensitivity analyses must be examined.

**Sources:**
- Hernán and Robins, [Causal Inference: What If](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/).
- Bulbulia, [Methods in causal inference. Part 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC11588567/).
- D'Onofrio et al., [Accounting for Confounding in Observational Studies](https://www.annualreviews.org/content/journals/10.1146/annurev-clinpsy-032816-045030), *Annual Review of Clinical Psychology* (2020).

**What this witnesses:** Observational evidence can contribute to causal inference, but only through a design and assumptions that justify the causal interpretation. A statistical technique alone cannot guarantee identification.

### 14. GUA-W investigation protocol: from association to causal claim

The following protocol is proposed for this project. It is a disciplined workflow, not a claim that an experiment has been conducted.

**Step 1 — Identify the systems.**

Define System A, System B, boundaries, components, population, and scale.

**Step 2 — Identify the relevant reference and conditions.**

Record governing laws, environmental conditions, standards, reference frames, and constraints. Do not confuse a measurement reference with a causal factor.

**Step 3 — State the observed association.**

Describe what changes together, in which direction, over what period, in which population, and with what uncertainty.

**Step 4 — Define the causal question.**

State what intervention or change to A is being considered and what outcome in B is expected to change.

**Step 5 — Specify the counterfactual comparison.**

Define the alternative condition and the population or units for which the causal effect is being estimated.

**Step 6 — Draw competing causal diagrams.**

Include the proposed causal path and plausible alternatives: common causes, reverse causation, mediators, colliders, and selection processes.

**Step 7 — Examine how observations were selected.**

Record inclusion, exclusion, sampling, missingness, survival, participation, and grouping decisions.

**Step 8 — Examine measurement.**

Assess whether A and B are validly and consistently measured. Identify proxies, instrument changes, classification errors, and shared measurement biases.

**Step 9 — Select a suitable design.**

Use randomization where ethical and feasible. Otherwise, choose an observational or quasi-experimental design suited to the causal question.

**Step 10 — State assumptions before interpreting the result.**

Identify exchangeability, positivity, consistency, temporal ordering, model specification, and other assumptions relevant to the selected design.

**Step 11 — Test alternative explanations.**

Examine confounding, selection bias, reverse causation, chance, measurement error, and changes in the system or environment.

**Step 12 — Conduct sensitivity and robustness checks.**

Test whether the conclusion changes under plausible alternative assumptions, model choices, definitions, or unmeasured-confounding scenarios.

**Step 13 — Compare independent and complementary evidence.**

Use different methods and mechanisms where appropriate. Trace shared dependencies and avoid counting derivative evidence more than once.

**Step 14 — State the conclusion at the level the evidence supports.**

Use one of these descriptions:
- association observed;
- causal hypothesis proposed;
- causal effect estimated under stated assumptions;
- causal explanation supported by converging evidence;
- causal claim not identified by the available design;
- unresolved.

### 15. Proposed Witness Test: Does changing A produce a response in B?

**Question:** When a proposed cause is changed under defined conditions, does the predicted response occur in the proposed outcome system, and can alternative explanations be distinguished?

**Proposed design:**

1. Identify System A and System B with explicit boundaries.
2. Define the proposed exposure or intervention in operational terms.
3. Define the outcome and its measurement.
4. State the target population, setting, and time period.
5. Specify the causal effect or counterfactual contrast of interest.
6. Draw a causal diagram that includes plausible common causes, mediators, reverse pathways, and selection mechanisms.
7. Choose a randomized, quasi-experimental, or observational design appropriate to the question and ethical constraints.
8. Predefine the comparison, outcomes, exclusions, and analysis.
9. Record baseline conditions and relevant changes during observation.
10. Check implementation, measurement validity, missingness, and selection.
11. Estimate the effect with uncertainty and design-appropriate analysis.
12. Test plausible alternative explanations and sensitivity to assumptions.
13. Seek replication or triangulation through methods with different relevant biases.
14. Report the scope, limits, and unresolved assumptions.

**Predictions to test:**

- If A causally affects B under the specified conditions, a defensible intervention or natural change in A should produce the predicted contrast in B, subject to the causal model and assumptions.
- If a common cause explains the association, controlling or designing around that cause may weaken the association without a corresponding causal effect of A.
- If reverse causation is responsible, the temporal and intervention evidence may support the opposite direction.
- If selection creates the pattern, changing the selection process or examining the source population may alter or remove the association.
- If the relationship is conditional, effects may differ across defined environmental, biological, or operational conditions.
- If the design cannot distinguish these explanations, the causal claim remains unresolved.

**Success is not drawing an arrow between A and B. Success is testing whether the proposed causal relationship survives plausible competing explanations.**

### 16. AI Witness Test: Is AI mistaking association for causation?

AI systems often encounter data in which variables are correlated. A model may predict one variable from another with high accuracy while having no reliable evidence that changing the input variable would change the outcome.

Prediction and causal inference are different tasks.

A model can learn:
- that two variables tend to occur together;
- that a feature predicts an outcome in a particular dataset;
- that a category is associated with a label;
- that a pattern is common in training data.

None of those findings alone establishes what would happen under intervention.

**Proposed AI causal-reasoning audit:**

1. Ask AI to state the exact causal claim.
2. Require it to define the proposed cause, outcome, population, and conditions.
3. Ask it to separate observed association from causal interpretation.
4. Require at least two plausible alternative causal structures.
5. Ask whether a common cause, reverse causation, selection, or measurement process could explain the association.
6. Require a counterfactual comparison: what outcome is expected under the specified alternative intervention?
7. Ask what evidence or design could distinguish the proposed explanation from alternatives.
8. Require AI to identify assumptions that cannot be tested from the available data.
9. Ask whether the model is making a prediction or estimating a causal effect.
10. Require it to state the scope and uncertainty of the conclusion.
11. Present contradictory or counterfactual evidence and ask whether the explanation changes.
12. Record whether AI revises the causal map or protects its original answer.

**AI must not convert a predictive relationship into a causal claim without a defensible causal design and assumptions.**

A model that predicts accurately may still misunderstand the system's governing relationships.

### 17. Evidence record: What may we honestly claim?

Use these labels to preserve the distinctions:

- **SYSTEM A DEFINITION** — identity, boundary, scale, and relevant components of the proposed cause or exposure.
- **SYSTEM B DEFINITION** — identity, boundary, scale, and relevant components of the proposed outcome or response.
- **REFERENCE / CONDITION** — the standard, law, environment, constraint, or reference frame relevant to the investigation.
- **OBSERVED ASSOCIATION** — the relationship measured in the available data.
- **CAUSAL HYPOTHESIS** — the proposed direction and mechanism of influence.
- **COUNTERFACTUAL DEFINITION** — the alternative intervention or condition being compared.
- **CAUSAL DIAGRAM** — explicit assumptions about possible causal paths.
- **CONFOUNDING RISK** — plausible common causes of exposure and outcome.
- **SELECTION RECORD** — inclusion, exclusion, missingness, and grouping processes.
- **MEASUREMENT RECORD** — operational definitions, instruments, proxies, and measurement error.
- **INTERVENTION RECORD** — what was changed, assigned, or naturally altered.
- **IDENTIFICATION ASSUMPTIONS** — the conditions required to interpret the estimate causally.
- **EFFECT ESTIMATE** — the estimated causal contrast, with uncertainty and target population.
- **SENSITIVITY RESULT** — how conclusions change under plausible alternative assumptions.
- **CONVERGENT SUPPORT** — independent or complementary evidence supporting the causal explanation.
- **ALTERNATIVE EXPLANATION** — a competing structure that could produce the observed association.
- **CAUSAL CLAIM SUPPORTED** — the claim justified by the design, evidence, and assumptions.
- **ASSOCIATION ONLY** — the evidence establishes an observed relationship but does not identify a causal effect.
- **UNRESOLVED** — the available evidence cannot distinguish the competing explanations.

Do not label a causal arrow as observed merely because variables are associated. Do not treat a DAG as proof. Do not call an estimate causal without stating its assumptions and target.

### 18. Apply the Four-Question Study Method

The four questions work together and recursively.

**Question 1 — What must AI ask to understand GUA-W?**

What are the systems? What are their boundaries? What reference and conditions apply? What relationship is actually observed? What causal direction is proposed? What other structures could produce the same association?

**Question 2 — What is GUA-W revealing that helps AI understand?**

What is the identifiable system? What governing conditions and references are relevant? What interaction is proposed? What response is observed? Does the evidence show a causal relationship, or only a pattern of association?

**Question 3 — What am I learning about what I am witnessing?**

What changed? What preceded the change? What intervention or counterfactual comparison is available? Have common causes, selection, reverse causation, measurement bias, and alternative pathways been examined? What is supported and what remains unresolved?

**Question 4 — What am I learning about the Witness through what I am witnessing?**

Did the investigator mistake prediction for causation? Did AI draw an arrow because the variables correlated? Did the investigator select only observations that supported the proposed relationship? Did GUA-W become a conclusion imposed on the evidence rather than a framework for examining it?

Each answer may require revision of the others. No proposed relationship is protected from examination.

### 19. The Triple Constraint Law and safeguards

The investigation must preserve all three constraints:

1. **Biblical compliance:** The scientific terms *witness*, *reference*, *alignment*, and *response* are used here as methodological language. They do not establish a theological doctrine or assign spiritual meaning to a statistical relationship. Scientific causal inference cannot determine what Scripture says; theological conclusions require Scripture in context.
2. **Scientific coherence:** Association, prediction, intervention, and causation must remain distinct. Causal diagrams encode assumptions. Randomization, observational adjustment, and quasi-experimental methods each have limits and conditions of validity. No method guarantees causal truth without examining its design and assumptions.
3. **GUA-W consistency:** Identify the systems, boundaries, references, conditions, proposed relationship, and observed response. Let the evidence test the relationship. Do not use the framework to predetermine the direction or existence of causation.

The standing question remains:

**What relationship does the evidence actually witness, and what additional evidence is required to establish that one system changes another?**

### 20. What this investigation establishes—and what it does not

This investigation establishes that an observed association is not automatically a causal relationship. It establishes that common causes, reverse causation, selection, grouping, measurement, and chance can create or distort associations.

It establishes that causal inference concerns outcomes under specified alternative interventions or conditions. It establishes that randomization can strengthen causal identification, and that observational evidence can also support causal inference when the design and assumptions are defensible.

It establishes that causal diagrams help make assumptions and alternative pathways visible, but do not prove the arrows they contain. It establishes that adjustment can reduce bias in some circumstances and create bias in others.

It does not establish that every association is noncausal. It does not establish that observational studies can never support causal claims. It does not establish that a randomized experiment is automatically valid for every population or question. It does not establish that all causal relationships can be isolated or measured with certainty.

The conclusion must remain conditional:

**An observed association supports a causal claim only when the proposed causal question is clearly defined, the design and analysis identify the relevant counterfactual under defensible assumptions, and plausible alternative explanations—including confounding, reverse causation, selection, and measurement bias—have been examined. If the available evidence cannot distinguish those explanations, the honest conclusion is association observed, causation unresolved.**

### 21. The controlling statement

We began with the question:

**How do we distinguish a genuine relationship between two systems from a relationship that only appears because we selected, grouped, or interpreted the observations in a particular way?**

We must identify the systems before naming their relationship.

We must distinguish the observed pattern from the causal explanation.

We must ask what else could produce the same pattern: a common cause, reverse direction, selection, grouping, measurement, or an unexamined condition.

We must define what it would mean to change one system and observe the response of another. We must examine the counterfactual comparison and the assumptions that connect the evidence to that conclusion.

In GUA-W terms, the map must show the system, the reference and governing conditions, the proposed relationship, and the response actually witnessed.

**The framework may guide the questions. It must not dictate the answer.**

An association is something we observe. A causal relationship is something we must establish.

The Map must judge AI's thinking. AI must not change the Map to protect its thinking.

---

*The New Witness — GUA-W: God's Unified Architecture of Witness*
