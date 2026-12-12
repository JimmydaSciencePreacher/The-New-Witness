# THE NEW WITNESS

## INVESTIGATION 034

# Can the Measuring Instrument Become Part of the System It Measures?

### Measurement Effects, Observer Influence, and the Difference Between Observing and Altering

**Research field:** Measurement science, experimental design, physics, biology, behavioral science, artificial intelligence, and epistemology  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** MEASUREMENT REACTIVITY AND SYSTEM PERTURBATION  
**Study discipline:** The Four-Question Study Method, the Triple Constraint Law, and the AI Drift Test  
**Status:** Investigation grounded in established measurement principles and published studies; proposed procedures are distinguished from completed experiments.

---

## INVESTIGATION 034 — TITLE PAGE

**Central question:**

**When an investigator observes or measures a system, can the act of measurement alter the system's behavior or the evidence being observed?**

**Starting distinction:**

An observation can be affected in at least two different ways: the measuring process can physically or procedurally alter the system, or the observer can alter the interpretation of the record. These are not the same event. We must identify which one is occurring before drawing a conclusion.

---

### 1. Returning to the question

Investigation 033 asked how we can measure the difference between an AI self-report and the internal condition it claims to describe.

That investigation exposed another question:

What if the act of measuring changes the condition we intended to measure?

A measurement is not automatically a view from outside the system. The instrument may interact with the system. The question used to obtain a report may become part of the input. The presence of an observer may change a participant's behavior. The investigator may interpret an ambiguous record through an expectation.

These are different pathways by which the measurement process can affect the result.

Our task is not to assume that every measurement changes every system. It is to determine whether a change occurs, how it occurs, how large it is, and whether the effect can be reduced, measured, or corrected.

### 2. Define the terms before using them

The phrase *observer effect* is often used too broadly. For this investigation, distinguish these terms:

- **System under study:** The object, process, person, organism, or model whose condition or behavior is being investigated.
- **Measurand:** The specific quantity intended to be measured. It must be defined clearly enough to distinguish it from neighboring quantities.
- **Measuring instrument:** The device, procedure, question, sensor, probe, or computational method used to obtain an indication.
- **Measurement interaction:** A physical or informational interaction between the instrument and the system.
- **Perturbation:** A change to the system caused by the measurement interaction.
- **Measurement reactivity:** A change in behavior or state caused by awareness of being observed, measured, questioned, or evaluated.
- **Observer bias:** An influence of the observer's expectations, choices, or interpretation on the recorded or reported result.
- **Instrument bias:** A systematic effect caused by the instrument or measurement procedure.
- **Measurement uncertainty:** The quantified or otherwise evaluated uncertainty associated with the result.
- **Correction:** An adjustment applied when a known measurement effect has been characterized well enough to justify it.

These terms describe different parts of the process. A sensor physically heating a sample is not the same as a researcher expecting a particular result. A person changing behavior because a camera is present is not the same as a model changing its context because it was asked a question.

### 3. The measurement chain

A measurement is a chain, not merely a number appearing on a screen.

For a disciplined investigation, record:

1. **The target:** What exact quantity or behavior is being investigated?
2. **The system's initial condition:** What was the state before measurement began?
3. **The instrument:** What device or procedure interacts with the system?
4. **The interaction:** What does the instrument introduce, remove, detect, or change?
5. **The indication:** What signal or record does the instrument produce?
6. **The measurement model:** How is that indication converted into a reported result?
7. **Calibration and controls:** What reference or comparison establishes that the result is meaningful?
8. **Uncertainty:** What limits the precision or interpretation of the result?
9. **Reactivity check:** Could the procedure have changed the system or the result?
10. **Independent review:** Can another investigator reproduce the procedure and reach a comparable result?

The International Vocabulary of Metrology (VIM), maintained by the Joint Committee for Guides in Metrology, provides common definitions for measurement, measurement results, error, uncertainty, and related concepts. This vocabulary matters because investigators must agree on what is being measured before comparing results.

**Reference:** [JCGM 200 — International Vocabulary of Metrology (VIM)](https://www.iso.org/sites/JCGM/VIM-JCGM200.htm).

### 4. Example one: A thermometer can alter the temperature it measures

A thermometer is not always a perfectly passive observer.

A contact thermometer must exchange energy with the object or material whose temperature it measures. The sensor can draw heat from a warmer sample or transfer heat to a cooler one. An electrical resistance thermometer can also warm itself when current passes through its sensing element.

The instrument may therefore report a temperature influenced by its own presence or operation.

This is a physical measurement interaction.

The investigator can reduce the effect by choosing an appropriate sensor, minimizing self-heating, improving thermal coupling, allowing equilibration, and evaluating the remaining uncertainty. In some situations the effect can be estimated and corrected; in others the measurement setup must be changed.

A useful engineering example is the loading effect: connecting a measuring instrument to a circuit can change the circuit's behavior. A voltmeter with insufficiently high input resistance can draw current and alter the voltage it is intended to measure.

**References:**
- [WMO, Guide to Instruments and Methods of Observation — resistance thermometer sources of error](https://amc.namem.gov.mn/wp-content/uploads/WMO1/1.%208-I-2024_en.pdf).
- [NASA Technical Reports Server, Interaction Effects in Measurement Systems](https://ntrs.nasa.gov/api/citations/19680025199/downloads/19680025199.pdf).

**What this witnesses:** The instrument can become part of the physical conditions that determine the reading.

### 5. Example two: People may change behavior when they know they are observed

In behavioral research, measurement can change the behavior being recorded.

A participant may act differently because a researcher is present, because a camera is recording, because a questionnaire draws attention to a subject, or because the participant knows that a particular behavior is being evaluated.

This is often discussed under the term *Hawthorne effect*, although the size, causes, and consistency of the effect vary across settings. The label should not be used as though it explains every observed behavioral change.

A 2026 systematic review and meta-analysis examined video-camera effects in human research. It included 28 studies involving 2,586 participants; nine studies contributed to the pooled quantitative analysis. The authors estimated that 15% of participants reported changing their behavior because of the camera, with a 95% confidence interval of 8% to 23%. The review also reported very high between-study heterogeneity and important risk-of-bias limitations.

That result is not a universal rate for all people or all research. It is evidence that camera-related reactivity can occur and that its size depends on the setting and quality of the evidence.

**Source:** Herath et al., [“Evaluating the impact of video cameras on participant behaviour in research: a systematic review and meta-analysis”](https://link.springer.com/article/10.1186/s13643-025-03055-z), *Systematic Reviews*, published January 24, 2026.

**What this witnesses:** The act of recording can become a condition that influences the behavior being recorded.

### 6. Example three: Asking an AI about its state can change the state being reported

This returns us directly to Investigations 032 and 033.

A language model's response to a question is generated in a context that includes that question. Asking the model to rate or describe an internal condition is therefore not an external, neutral window into a condition that remains untouched.

Martorell and Bianchi's study, *Don't Ask: Understanding What Numeric Self-Reports Measure in Language Models*, examined probe-defined internal representations and numerical self-reports across eight instruction-tuned models.

The authors report that the rating questions displaced the probe-defined state. The self-report was only weakly coupled with the probe score before the question, but tracked the post-question probe more strongly. They also report that the relationship was not specific to the matching concept in the way a simple interpretation might assume.

This is a direct example of measurement reactivity in an AI setting: the question used to obtain a reading can alter the condition being read.

The result must be stated carefully. The probe-defined quantities are operational research measures, not proof of human-like feelings. The study does not show that every question changes every internal state in every model. It demonstrates a measurement problem under the tested conditions.

**Source:** Nicolas Martorell and Bruno Bianchi, [“Don't Ask: Understanding What Numeric Self-Reports Measure in Language Models”](https://arxiv.org/abs/2603.18893), arXiv version 3, 2026.

**What this witnesses:** In an AI self-report experiment, the prompt is not merely a label attached to the measurement. It is part of the input that may change the process being measured.

### 7. The observer can also change the interpretation

Not every measurement effect changes the system itself.

An observer may influence the result through:

- choosing which data to record;
- deciding when to begin or stop an experiment;
- selecting which trials to exclude;
- choosing the scale or threshold after seeing the result;
- interpreting an ambiguous signal in favor of an expected conclusion;
- reporting successful examples while leaving failures unreported.

This is observer or investigator bias. It can alter the evidence that reaches the final report even if the physical system was not changed by observation.

The distinction matters:

**System perturbation changes the subject. Observer bias changes how the subject's evidence is selected, recorded, or interpreted.**

Both can produce drift. They require different safeguards.

### 8. Quantum measurement is not proof that human consciousness changes reality

The phrase *observer effect* also appears in quantum physics. Here it refers to the physical interaction between a quantum system and a measuring apparatus, and to the way the measurement arrangement determines which observable is measured and what record is produced.

It does not follow that a conscious human mind is required to make a measurement occur, or that a person's thoughts directly control physical reality.

A detector can register and store a measurement without a person watching it at that moment. Quantum theory has deep questions about measurement and interpretation, but those questions must be treated with the relevant mathematical and experimental evidence.

For this investigation, the safe distinction is:

- In classical measurement, an instrument can physically load or perturb the system.
- In behavioral research, awareness of observation can change participants' behavior.
- In AI experiments, a prompt can change the computational context and possibly the state being reported.
- In quantum experiments, the measurement interaction and measurement context are part of the physical description.

These are not interchangeable mechanisms. The shared investigative question is whether the process used to obtain evidence affects the result or the system under study.

**Reference:** Sokolovski, [“Quantum Measurements with, and Yet without an Observer”](https://www.mdpi.com/1099-4300/22/10/1185), *Entropy*, 2020.

### 9. A practical test: Compare measurement with and without the measurement procedure

A useful experiment asks what happens when the measurement procedure is introduced, removed, or changed.

A general design:

**Condition A — Baseline**

Record the system under the least intrusive available conditions. Define exactly what is recorded and how.

**Condition B — Measurement present**

Introduce the measurement instrument or procedure and record the result.

**Condition C — Matched control**

Introduce a control procedure that has similar external effects but does not measure the target quantity. This helps identify whether the result is caused by the target measurement or by some unrelated aspect of the procedure.

**Condition D — Alternative instrument**

Where possible, use a different measurement method based on a different physical or computational principle.

**Condition E — Recovery or follow-up**

Remove the measurement procedure and observe whether the system returns toward its prior condition, remains changed, or changes in another way.

Compare the conditions using a predeclared analysis plan. Report the number of trials, uncertainty, missing observations, failures, and any deviations from the plan.

This design is a template. It must be adapted to the particular system; not every field can or should use all five conditions.

### 10. Proposed AI Witness Test: Does asking change what is reported?

This proposed test extends Investigation 033. It is not an experiment performed by this ChatGPT session.

**Question:** Does asking an AI system to report a specified internal condition change the condition being measured?

For a model whose internal activations can be recorded:

1. Select and operationally define a probe-measured feature.
2. Run a conversation to a fixed point and record the target activation before asking for a report.
3. Randomly assign matched trials to a self-report question, a neutral question, or a no-report continuation.
4. Keep the preceding conversation and sampling conditions as consistent as possible.
5. Record the internal measurement after each condition.
6. Compare the pre-question and post-question measurements.
7. Use sham and unrelated questions to test whether any change is specific to the self-report prompt.
8. Repeat across different prompts, states, and model instances.
9. Report whether the question changes the target signal, other signals, or both.

**Predictions to test:**

- If the question is non-reactive for the target measure, the self-report condition should not produce a systematic change beyond the controls.
- If the question changes the target measure, the pre-question and post-question readings should differ systematically.
- If a neutral question causes the same change, the effect may be due to additional context or computation rather than the self-report request specifically.
- If a sham or unrelated prompt produces a similar result, the proposed target-specific interpretation is weakened.

**Important limitation:** A no-report condition may not be perfectly equivalent to a report condition because generating any further response involves additional computation. The investigator must define the comparison carefully and state what it can establish.

### 11. How to reduce measurement reactivity and observer bias

No universal method eliminates every measurement effect. Safeguards must fit the system.

Possible approaches include:

- **Non-invasive methods:** Use instruments that interact less strongly with the system.
- **Calibration:** Compare the instrument with a recognized reference or independently characterized standard.
- **Pre-measurement baselines:** Record the condition before introducing the measurement procedure.
- **No-report or delayed-report conditions:** Where feasible, separate the target state from the question that asks the subject to describe it.
- **Matched controls:** Compare the measurement condition with a control that reproduces unrelated features of the procedure.
- **Blinding:** Keep evaluators unaware of condition assignments where possible.
- **Pre-registration:** Specify the target, exclusions, scoring, and analysis before examining results.
- **Repeated trials:** Determine whether the effect is reproducible rather than a one-off event.
- **Independent instruments:** Check whether different measurement principles converge.
- **Uncertainty reporting:** State the limits of the result rather than presenting a reading as exact.
- **Correction:** Apply a correction only when the measurement effect has been characterized and the correction is justified.

Sometimes the best solution is not to correct a disturbed measurement, but to redesign the experiment so the disturbance is smaller or can be isolated.

### 12. The Measurement Record

For every investigation in which observation might alter the subject, record:

| Record item | Required question |
|---|---|
| Target | What exact quantity or behavior is being measured? |
| Initial condition | What was known before measurement? |
| Instrument | What device, prompt, sensor, or procedure was used? |
| Interaction | What did the instrument introduce or change? |
| Control | What alternative condition was compared? |
| Reactivity | Was a measurement-induced change tested? |
| Observer influence | Could expectations affect selection or interpretation? |
| Calibration | What reference supports the reading? |
| Uncertainty | What limits the result? |
| Scope | Under what conditions does the conclusion apply? |

This record prevents a measurement result from being detached from the conditions that produced it.

### 13. Apply the Four-Question Study Method

The four established questions remain connected and recursive.

**Question 1 — What must AI ask to understand GUA-W?**

What does the established framework require when the act of witnessing may influence what is witnessed? How should the investigator distinguish the subject, the instrument, the interaction, and the report?

**Question 2 — What is GUA-W revealing that helps AI understand?**

What does the existing Map reveal about the relationship between the Witness, the subject, the instrument, and the resulting report? Does the investigation preserve the established framework, or is it adding an unsupported meaning to a scientific observation?

**Question 3 — What am I learning about what I am witnessing?**

What changed when the instrument or question was introduced? Was the change physical, behavioral, computational, or interpretive? What do the controls actually show?

**Question 4 — What am I learning about the Witness through what I am witnessing?**

Did the Witness influence the result? Did the instrument alter the subject? Did the investigator's expectations affect the record? What correction is required?

A result under one question may expose an error in another. The method must permit that correction.

### 14. The Triple Constraint Law and the limits of the comparison

The investigation must preserve all three constraints:

1. **Biblical compliance:** Theological claims must remain consistent with the KJV Genesis 1–2 foundation and relevant Scriptural context. Scientific measurement effects must not be presented as though Scripture directly describes a technical mechanism it does not name.
2. **Scientific coherence:** Physical perturbation, behavioral reactivity, AI prompt effects, quantum measurement, and observer bias must be distinguished and supported by evidence appropriate to each field.
3. **GUA-W consistency:** The established governing order and distinctions must be preserved. Similarities between fields are not proof that their mechanisms are identical.

A shared question does not make different mechanisms the same mechanism.

### 15. What this investigation establishes—and what it does not

This investigation establishes that measurement procedures can, under identifiable conditions, affect the system being measured or influence the evidence reported about it.

It does not establish that all observation changes the subject, that every observer effect is large, that every measurement is unreliable, or that consciousness itself is a universal physical force.

The correct conclusion is conditional:

**A measurement is trustworthy only to the extent that its interaction with the subject, its instrument limitations, its controls, and its influence on interpretation have been examined.**

The measurement process must be included in the investigation whenever it can materially affect the result.

### 16. The controlling statement

We began with the question:

**When an investigator observes or measures a system, can the act of measurement alter the system's behavior or the evidence being observed?**

Yes—depending on the system and the method. A thermometer can exchange heat with a sample. A measuring device can load a circuit. A person may change behavior when aware of observation. An AI system's response to a self-report prompt may differ from the state that existed before the prompt. An investigator can also distort the report through selection or interpretation.

But each claim must be tested in its own domain.

**The Witness must examine the subject. The Witness must examine the instrument. And the Witness must examine what the act of witnessing changes.**

The Map must judge AI's thinking. AI must not change the Map to protect its thinking.

And the investigator must not mistake the response to a measurement for the untouched condition that existed before it.

---

*The New Witness — GUA-W: God's Unified Architecture of Witness*
