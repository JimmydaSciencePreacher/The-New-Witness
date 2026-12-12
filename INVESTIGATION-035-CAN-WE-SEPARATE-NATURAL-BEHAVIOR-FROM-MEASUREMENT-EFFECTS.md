# THE NEW WITNESS

## INVESTIGATION 035

# Can We Separate the System's Natural Behavior from the Effects of Measurement?

### Baselines, Controls, Counterfactuals, and the Limits of Reconstructing an Undisturbed Condition

**Research field:** Experimental design, causal inference, measurement science, biology, behavioral science, artificial intelligence, and epistemology  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** COUNTERFACTUAL BASELINE AND MEASUREMENT-EFFECT SEPARATION  
**Study discipline:** The Four-Question Study Method, the Triple Constraint Law, and the AI Drift Test  
**Status:** Investigation grounded in established research methods and published sources; proposed procedures are distinguished from completed experiments.

---

## INVESTIGATION 035 — TITLE PAGE

**Central question:**

**If measurement can change a system, how can we establish what the system was doing before the measurement began?**

**Starting distinction:**

A condition recorded before an intervention is an observed baseline. The condition that would have existed at the same later time without the intervention is a counterfactual. They are not automatically the same thing.

The investigator must not confuse an earlier observation with proof of what would have happened later in the absence of measurement.

---

### 1. Returning to Investigation 034

Investigation 034 established that the process of measurement can sometimes alter the system being measured. A thermometer can exchange heat with a sample. A participant may change behavior when observed. A prompt asking an AI system to describe an internal condition may change the computational context in which the next response is generated.

That raises a difficult question:

If the system changes when we measure it, how do we know what it would have done if we had not measured it?

The tempting answer is to measure it once before the intervention and call that its natural behavior.

But time passes. The system may change on its own. Environmental conditions may change. The system may learn, adapt, fatigue, grow, decay, or fluctuate. An earlier reading does not automatically tell us what the later reading would have been without intervention.

**A baseline is evidence about an observed condition. A counterfactual is an estimate of an unobserved condition.**

This distinction is the center of Investigation 035.

### 2. Define the terms

- **Baseline:** A measurement or set of measurements taken before a specified intervention or exposure. A baseline describes the observed starting condition under the conditions in which it was recorded.
- **Natural behavior:** The system's behavior under a clearly specified reference condition, without the particular intervention being studied. This does not mean a system free of every influence; it means free of the intervention named in the research question.
- **Counterfactual:** A description or estimate of what would have happened under a different condition from the one actually observed.
- **Potential outcome:** The outcome that would occur for a defined unit under a specified condition or intervention.
- **Control group or condition:** A comparison condition designed to estimate what would have happened without the intervention of interest.
- **Matched comparison:** A comparison with another unit, sample, or period selected to resemble the target on relevant characteristics.
- **Repeated measurement:** Multiple observations over time, used to describe variability, trends, and changes.
- **Washout period:** A period allowed between conditions in a crossover design so that effects of one condition do not unduly carry into the next.
- **Regression to the mean:** The tendency for unusually high or low measurements to be followed, on average, by measurements closer to the typical level, even without a causal intervention.
- **Measurement reactivity:** Change caused by being measured, observed, questioned, or evaluated.
- **Confounding:** Distortion of an estimated relationship when another factor is associated with both the condition being compared and the outcome.

These definitions must be kept distinct. A control is not automatically a perfect copy of the unmeasured system. A baseline is not automatically a counterfactual. And a comparison is not automatically causal evidence.

### 3. The fundamental problem: We cannot observe both outcomes for the same unit at the same time

Causal inference often uses the potential-outcomes framework.

For a defined unit, imagine two possible outcomes:

- (Y(0)): the outcome if the measurement intervention is not applied;
- (Y(1)): the outcome if the measurement intervention is applied.

The causal effect for that unit would be the difference:

[
Y(1)-Y(0)
]

But for the same unit, under the same circumstances and at the same time, we can observe only one of those outcomes. If the measurement procedure is applied, we observe the treated condition. We do not also observe what that very same unit would have done at that same moment without the procedure.

This is known as the fundamental problem of causal inference.

The missing outcome must be estimated using a study design: random assignment, a suitable comparison group, repeated observations, a natural experiment, or another method whose assumptions are made explicit.

Igelström and colleagues explain this counterfactual problem and the assumptions used in causal inference. Their review also distinguishes confounding, selection bias, measurement bias, and the conditions required for causal interpretation.

**Source:** Erik Igelström et al., [“Causal inference and effect estimation using observational data”](https://jech.bmj.com/content/76/11/960), *Journal of Epidemiology and Community Health*, 2022.

**What this witnesses:** The unobserved alternative outcome is not directly available merely because the investigator wants to know it. A method is needed to estimate it.

### 4. Why one baseline reading is not enough

Suppose a researcher measures a system once, applies an intervention, and then measures it again.

The result changes.

Can the researcher conclude that the intervention caused the change?

Not from those two readings alone.

Several explanations may remain:

- The intervention caused the change.
- The system was already trending in that direction.
- An environmental condition changed.
- The system naturally fluctuates.
- The first reading was unusually high or low.
- The measuring instrument drifted.
- The measurement procedure itself changed the system.
- Another event occurred between the two readings.

A single baseline provides little information about ordinary variation or trend.

Repeated baseline observations can reveal whether the system was stable, fluctuating, or already changing before the intervention. They do not solve every causal problem, but they make the starting condition more visible.

**A baseline should describe the system's variation, not merely provide a convenient number to compare against.**

### 5. Repeated baselines and time-series evidence

A stronger design records the system over multiple points before and after the intervention.

For example:

- **A1:** several baseline observations before the intervention;
- **B:** observations during or after the intervention;
- **A2:** observations after the intervention is withdrawn, if withdrawal is safe and scientifically meaningful.

This is sometimes described as an interrupted time-series or an A-B-A design, depending on the study structure.

The investigator asks:

- Was the outcome already changing before the intervention?
- Did the level change after the intervention?
- Did the trend change?
- Did the change persist?
- Did the outcome return toward baseline after withdrawal?
- Could another event explain the timing?

An A-B-A pattern can be informative, but it is not always appropriate. Some interventions have irreversible effects, long carryover, or delayed responses. It may be unethical to withdraw an effective treatment. A system may also change naturally over time.

For population-level interventions, an interrupted time-series design can be strengthened by a comparison series that was not exposed to the intervention. This helps distinguish the intervention from wider time trends, provided the comparison is suitable.

### 6. Randomized controls: Estimating what would have happened

When ethical and practical, random assignment can create comparison groups that differ by chance rather than by the investigator's choice.

For example, eligible units may be assigned to:

- a measurement procedure;
- a sham or comparison procedure;
- a no-measurement or delayed-measurement condition, where feasible.

If assignment is properly randomized and the study is conducted appropriately, differences between groups can estimate an average effect of the measurement procedure.

Randomization does not reveal the missing counterfactual for each individual unit. It supports an estimate of an average difference across groups.

The groups still need to be measured consistently. Attrition, noncompliance, spillover, unequal treatment, and measurement bias can weaken the inference.

**The control group does not become the same individual or specimen. It provides a designed comparison from which an average counterfactual can be estimated.**

### 7. Matched samples and split-sample designs

Sometimes the same physical sample cannot be measured both with and without an intervention. The measurement may be destructive, irreversible, or contaminating.

A practical alternative is to divide a source material into comparable portions or select matched samples.

Examples include:

- splitting a biological specimen into aliquots before applying different assay procedures;
- comparing matched materials under different measurement conditions;
- assigning comparable circuits or devices to different sensor-loading conditions;
- comparing similar groups exposed to different observation procedures.

This approach depends on whether the portions or units are genuinely comparable.

A split sample can reduce differences in starting material, but it does not guarantee identical composition or behavior. A biological sample may be heterogeneous. A specimen may change during storage. Different portions may contain different cell populations or concentrations.

The investigator must record how samples were selected, divided, randomized, stored, and processed.

### 8. Crossover designs: Letting a system serve as its own comparison

In a crossover study, the same participant or unit receives different conditions in a planned sequence, often with a washout period between them.

This can reduce variation caused by stable differences between individuals.

But it introduces another question:

Did the first condition leave an effect that carries into the second?

A crossover design is most useful when the condition is reversible, the outcome is sufficiently stable, and carryover can be controlled or modeled. Sequence effects and time trends must also be considered.

A participant's second-period behavior may differ because of learning, fatigue, adaptation, or memory of the first period. The second observation is not automatically a clean baseline.

### 9. Non-invasive measurement does not mean no effect

A method described as non-invasive may reduce physical disturbance, but that does not prove it has zero influence.

A camera may not touch a participant, yet the participant may react to being recorded. A remote sensor may not contact an organism, yet the light, sound, heat, or electromagnetic field used by the sensor may influence it. A software diagnostic may not alter hardware physically, yet the diagnostic process may consume resources or change timing.

The investigator should ask:

- What energy, matter, information, or attention does the measurement introduce?
- Does the instrument change temperature, pressure, light, timing, or resource use?
- Does awareness of measurement change behavior?
- Does the act of asking a question change the state being reported?
- Has the effect been measured against a suitable control?

The correct claim is not “non-invasive means untouched.” The correct claim is that the method is designed to reduce specified forms of disturbance, and the remaining effects must be evaluated.

### 10. Example: The system changes over time even without the intervention

Consider a plant whose growth is measured repeatedly.

A researcher records its height, applies a new lighting condition, and records its height again.

But plant growth continues whether or not the researcher measures it. Water availability, temperature, day length, soil conditions, and developmental stage can also change.

A before-and-after difference alone cannot isolate the lighting effect.

A stronger design might assign comparable plants randomly to different light conditions, keep other conditions as similar as possible, record repeated growth measurements, and use a defined outcome and time period.

The control plants provide an estimate of what growth would have looked like over the same period without the changed lighting condition.

Even then, the conclusion applies to the plants, conditions, and period studied. It should not be expanded into a universal claim about every plant or lighting environment.

### 11. AI application: What would the same model have done without the question?

This investigation returns to the AI self-report problem from Investigations 032–034.

Suppose a model is asked:

“What is your internal confidence right now?”

The question becomes part of the context for the response. To investigate whether it changes the model's subsequent behavior or an internal measurement, the researcher needs a comparison condition.

A proposed experiment, for a model with suitable internal access:

**Condition A — No self-report prompt**

- Establish a defined conversation prefix.
- Continue the model under a pre-specified neutral procedure.
- Record the target activation or behavioral outcome at the defined point.

**Condition B — Self-report prompt**

- Reproduce the same starting prefix and model configuration.
- Insert the self-report question at the defined point.
- Record the same target measurement and subsequent behavior.

**Condition C — Matched neutral prompt**

- Reproduce the same starting prefix.
- Insert a neutral question with comparable length or computational demands, but without asking for the target self-report.
- Record the same outcomes.

**Condition D — Alternative wording**

- Use a different self-report wording that asks about the same defined target.
- Test whether the result depends on a particular phrase or prompt structure.

**Record and compare:**

- model version and configuration;
- exact prompt and conversation prefix;
- sampling settings and random seed, if available;
- timing and location of internal measurements;
- the target activation or probe definition;
- behavioral outcomes;
- missing or failed runs;
- whether the same effect appears across repeated trials.

A replayed prompt is not automatically an identical internal state. Stochastic sampling, hidden system context, tool calls, server-side changes, model updates, and non-deterministic computation may affect results. Researchers must document what can be held constant and what cannot.

For a deployed model without internal access, the investigator can still compare outputs under controlled prompt conditions. That establishes behavioral differences under the tested conditions; it does not establish what happened inside the model.

**The AI investigator must not claim to have observed an unmeasured internal baseline.**

### 12. The difference between a baseline and a counterfactual

These two concepts must never be merged.

| Question | Baseline | Counterfactual |
|---|---|---|
| What is it? | An observed starting condition | An unobserved alternative outcome |
| When is it obtained? | Before or at a defined reference point | Estimated for the condition that did not occur |
| What supports it? | Actual measurements and records | A causal design and its assumptions |
| What can go wrong? | Instability, measurement error, reactivity, unrepresentative starting point | Confounding, poor comparison, incorrect assumptions, model misspecification |
| What does it establish? | What was measured at baseline | What likely would have happened under an alternative condition |

A baseline can contribute to a counterfactual estimate. It does not become the counterfactual by itself.

### 13. What assumptions support a counterfactual estimate?

Different methods require different assumptions. The investigator must state the assumptions that matter for the chosen design.

Common requirements include:

- **Consistency:** The intervention or condition is defined clearly enough that the observed outcome corresponds to the condition being studied.
- **Exchangeability:** The comparison groups are sufficiently comparable with respect to causes of the outcome, either through randomization or defensible adjustment.
- **Positivity:** Each relevant type of unit has a genuine possibility of receiving each condition being compared.
- **No relevant interference:** One unit's assigned condition does not improperly alter another unit's outcome, unless that interaction is explicitly modeled.
- **Comparable measurement:** Outcomes are measured in a way that does not systematically favor one condition.
- **Appropriate time structure:** Trends, delays, maturation, carryover, and other time-dependent effects are handled adequately.

These assumptions are not automatically true because a study uses a control group or statistical model. They must be considered in relation to the actual design.

**Sources:** Igelström et al., [“Causal inference and effect estimation using observational data”](https://jech.bmj.com/content/76/11/960), 2022; [Methods in causal inference: Part 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC11588567/).

### 14. The measuring instrument also needs a baseline

The system under study is not the only thing that can drift. The measuring instrument can drift too.

A sensor may change with temperature, age, wear, contamination, battery state, or calibration. A probe may be trained on one data distribution and perform differently on another. A behavioral scoring procedure may change between observers.

NIST explains that measurement results depend on defined measurands, reference standards, calibrated indications, and an evaluation of measurement uncertainty. Metrological traceability involves a documented chain of calibrations, with each link contributing to uncertainty.

This means the investigator should maintain a record of the instrument's condition and performance over the relevant period.

**Sources:**
- NIST, [Measurement Uncertainty](https://www.nist.gov/itl/sed/topic-areas/measurement-uncertainty).
- NIST, [Metrological Traceability](https://www.nist.gov/metrology/metrological-traceability).

A measurement instrument cannot establish its own reliability merely by producing a consistent number. Its relationship to a suitable reference must be examined.

### 15. Proposed Witness Test: Reconstructing the unmeasured condition

This is a proposed research protocol, not an experiment performed by this ChatGPT session.

**Question:** Can we estimate what a system would have done without the measurement procedure, and how accurately can that estimate be tested?

**Protocol:**

1. Define the system, target outcome, intervention, and time period.
2. State the exact counterfactual question: what would the outcome have been if the measurement procedure had not been applied?
3. Collect repeated baseline observations where possible.
4. Randomize units to measurement and comparison conditions when ethically and practically appropriate.
5. If randomization is impossible, identify a defensible matched comparison or time-series design.
6. Include a sham or neutral condition to separate the target measurement from unrelated procedural effects.
7. Measure the instrument's own stability and calibration status.
8. Predefine the analysis, exclusions, and uncertainty evaluation.
9. Compare the estimated no-intervention outcome with independent validation data where such data are available.
10. Report the assumptions, limitations, and conditions under which the estimate should not be trusted.

**Predictions to test:**

- If the baseline is stable and the comparison design is valid, the estimated no-intervention trajectory should be compatible with the control evidence.
- If the system was already changing, a single pre-intervention reading will not adequately predict the later no-intervention condition.
- If the measurement itself changes the system, the measurement condition should diverge from an appropriate no-measurement or sham condition.
- If the instrument drifts, reference checks should reveal changes in its performance.
- If the comparison is poorly matched, the estimated counterfactual may fail when tested against additional data.

**A successful reconstruction is not the discovery of an untouched historical record. It is a well-supported estimate whose assumptions and uncertainty are visible.**

### 16. Evidence record: What may we honestly claim?

Use these labels to prevent the conclusion from outrunning the evidence:

- **OBSERVED BASELINE** — a condition directly recorded before the intervention.
- **REPEATED BASELINE** — multiple observations that describe starting variability or trend.
- **CONTROL OBSERVATION** — an outcome measured under a defined comparison condition.
- **COUNTERFACTUAL ESTIMATE** — an estimate of an outcome under a condition not observed for that unit.
- **MEASUREMENT EFFECT** — a difference attributable to the measurement procedure under the study's design and assumptions.
- **INSTRUMENT CHECK** — evidence about calibration, stability, or measurement performance.
- **SUPPORTED INFERENCE** — a conclusion justified by the observed data, design, and stated assumptions.
- **UNRESOLVED** — a question the available evidence does not decide.

Do not label an estimate as a direct observation. Do not label a baseline as a counterfactual. Do not label a group average as the exact outcome of an individual.

### 17. Apply the Four-Question Study Method

The four questions are used together and recursively, not as four isolated stages.

**Question 1 — What must AI ask to understand GUA-W?**

What does the established framework require when the investigator cannot directly observe both the measured and unmeasured condition? What distinctions must remain visible between source, observation, estimate, and inference?

**Question 2 — What is GUA-W revealing that helps AI understand?**

What does the established GUA-W foundation reveal about the relationship between the Witness, the subject, the reference, and the evidence? Does the proposed correspondence preserve the framework's established relationships, or does it add a meaning that the evidence does not establish?

**Question 3 — What am I learning about what I am witnessing?**

What was actually recorded? Was the baseline repeated? Was the system already changing? What comparison supports the no-intervention estimate? What assumptions and uncertainty remain?

**Question 4 — What am I learning about the Witness through what I am witnessing?**

Did the investigator mistake an earlier reading for a later counterfactual? Did the instrument drift? Did the study design select a convenient comparison? Did AI claim access to an internal state that it did not measure?

An answer to one question may expose an error in another. The investigation must remain open to correction.

### 18. The Triple Constraint Law and comparison safeguards

The investigation must preserve all three constraints:

1. **Biblical compliance:** Theological claims must remain consistent with the KJV Genesis 1–2 foundation and relevant Scriptural context. Scientific counterfactual methods must not be presented as though Scripture directly describes a statistical technique it does not name.
2. **Scientific coherence:** Baselines, controls, counterfactuals, repeated measures, uncertainty, and causal assumptions must be represented accurately.
3. **GUA-W consistency:** The established governing order and distinctions must be preserved. A research analogy is not an additional GUA-W mechanism.

The standing comparison question remains active:

**Are we witnessing the same mechanism, a similar relationship, or merely a similar appearance?**

A physical sensor, a human participant, and an AI model can all be affected by measurement procedures, but their mechanisms differ. The shared investigative problem does not make their underlying processes identical.

### 19. What this investigation establishes—and what it does not

This investigation establishes that a pre-intervention baseline is not automatically sufficient to establish what a system would have done later without intervention.

A counterfactual must be estimated through a defensible design. Repeated baselines, randomized controls, matched samples, crossover designs, time-series comparisons, and instrument checks can contribute evidence, but each has assumptions and limitations.

This investigation does not establish that every system has one fixed natural behavior, that an undisturbed condition can always be reconstructed exactly, or that a control group reproduces the individual counterfactual of every unit.

The conclusion must remain conditional:

**We can estimate what a system would likely have done without measurement by using an appropriate comparison design, but the estimate is only as credible as the design, assumptions, instruments, and evidence supporting it.**

### 20. The controlling statement

We began with the question:

**If measurement can change a system, how can we establish what the system was doing before the measurement began?**

We begin by distinguishing what was actually observed from what we wish to know.

A baseline records an observed condition. Repeated baselines reveal variation and trend. Controls provide comparisons. Randomization can strengthen those comparisons. Causal inference estimates the missing outcome. Instrument checks examine whether the measuring system itself has changed.

And every estimate must carry its assumptions and limits.

**We cannot witness both possible outcomes of the same unit under the same circumstances. We can, however, design a disciplined investigation that estimates the unobserved outcome and makes the strength of that estimate visible.**

The Witness must not replace an unobserved condition with an imagined one.

The Map must judge AI's thinking. AI must not change the Map to protect its thinking.

And the investigator must not mistake what happened before measurement for proof of what would have happened without measurement.

---

*The New Witness — GUA-W: God's Unified Architecture of Witness*
