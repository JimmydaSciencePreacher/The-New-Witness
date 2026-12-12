# THE NEW WITNESS

## INVESTIGATION 036

# What Happens When the Reference Condition Changes?

### Moving Baselines, Changing Environments, Adaptation, Recalibration, and the Difference Between System Change and Reference Change

**Research field:** Measurement science, experimental design, ecology, climatology, biology, statistics, machine learning, and epistemology  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** REFERENCE-CONDITION CHANGE AND CHANGE ATTRIBUTION  
**Study discipline:** The Four-Question Study Method, the Triple Constraint Law, and the AI Drift Test  
**Status:** Investigation grounded in established standards and published research; proposed tests are distinguished from experiments performed.

---

## INVESTIGATION 036 — TITLE PAGE

**Central question:**

**How can we recognize genuine change in a system when the reference against which we measure that change is also moving?**

**Starting distinction:**

An apparent change can arise because the system changed, because the reference changed, because the measuring instrument or procedure changed, or because several of these changed together.

A moving reference is not automatically an error. It may be deliberately updated to describe current conditions, or it may move because the environment itself is changing. But if a reference changes without being recorded, comparisons across time can become misleading.

---

### 1. Returning to Investigation 035

Investigation 035 established a necessary distinction:

- A **baseline** is evidence about an observed condition.
- A **counterfactual** is an estimate of what would have happened under a condition that was not observed.

An earlier observation cannot automatically stand in for what would have happened later without an intervention. Time passes. Systems fluctuate, grow, adapt, deteriorate, and encounter changing environments. Instruments can drift as well.

Now we must continue one step further.

What if the reference condition used to judge the system changes during the investigation?

Imagine a researcher comparing a river's current temperature with a historical average. The river temperature may change. The historical average may be replaced by a more recent average. The thermometer may also drift. If the reported difference changes, which event produced the change?

The answer cannot be found by examining only the final difference.

**The system, the reference, and the instrument must each be examined as possible sources of change.**

### 2. Define the terms before using them

The phrase *reference condition* is used differently across scientific fields. Its role must be defined in each case.

- **System under study:** The object, organism, process, population, or model whose condition or behavior is being investigated.
- **System state:** The specified condition of the system at a particular time. A state may require several variables to describe it.
- **Environment or boundary condition:** External conditions that influence the system or define the circumstances under which it operates.
- **Reference:** The identified standard, comparison, coordinate frame, authority, or condition against which a result or relationship is described.
- **Reference condition:** The particular state, range, or set of conditions selected as the comparator for a defined investigation.
- **Baseline:** An observed starting period or condition used for comparison. A baseline is time-bounded and must be described.
- **Benchmark:** A specified value, range, or performance criterion used to assess a result.
- **Reference frame:** The coordinate system or perspective used to describe position, motion, or other quantities.
- **Calibration standard:** A reference used to establish the relationship between an instrument's indication and a measurement value.
- **Instrument drift:** A change in an instrument's indication or measurement performance over time.
- **Reference drift:** A change in the reference itself, whether through an updated standard, changed environment, altered comparison population, or revised benchmark.
- **Non-stationarity:** A condition in which statistical properties of a process or data-generating distribution change over time.
- **Adaptation:** A term whose meaning depends on the field. In biology it may refer to inherited evolutionary change across generations, while an individual organism can also show physiological, developmental, or behavioral adjustment. In machine learning it may refer to a model's response to changing data.
- **Recalibration:** Re-establishing an instrument's relationship to a stated reference through an appropriate calibration process.

These terms are not interchangeable. A reference standard is not the same thing as the environment. An observed baseline is not the same thing as a target benchmark. An organism's adjustment to a changed environment is not proof that the environment itself has stopped changing.

### 3. Four possible sources of an apparent change

For a disciplined investigation, separate at least four possible sources:

1. **The system changes.** Its state, behavior, structure, or output is different.
2. **The reference changes.** The comparison condition, benchmark, reference population, or coordinate frame is different.
3. **The instrument or measurement process changes.** Calibration, sensitivity, resolution, procedure, or measurement model changes.
4. **The relationship changes.** The system and reference may each change, but not at the same rate or in the same direction.

A fifth possibility must remain visible: the observed difference may result from ordinary variability, sampling, or uncertainty rather than a sustained change in any of these.

The investigator must not attribute a difference to the system before checking the other possibilities.

### 4. A simple mathematical distinction

Suppose a system's measured value at time (t) is (X_t), and the reference value at that time is (R_t).

For quantities that are meaningfully comparable on the same scale:

[
D_t = X_t - R_t
]

The change in the comparison between two periods is:

[
D_2-D_1=(X_2-X_1)-(R_2-R_1)
]

This shows why the reference matters.

**Example A — The system stays the same, but the reference moves.**

- Earlier system value: 20
- Earlier reference: 18
- Earlier difference: +2
- Later system value: 20
- Later reference: 19
- Later difference: +1

The comparison changed, but the system value did not. The reference moved.

**Example B — The system and reference move together.**

- Earlier system value: 20
- Earlier reference: 18
- Earlier difference: +2
- Later system value: 22
- Later reference: 20
- Later difference: +2

The difference stayed the same, but both values changed.

**Example C — The system changes while the reference remains fixed.**

- Earlier system value: 20
- Earlier reference: 18
- Earlier difference: +2
- Later system value: 22
- Later reference: 18
- Later difference: +4

Here the comparison change reflects a system change relative to a fixed reference.

These are arithmetic illustrations, not universal measurement models. Other fields may require ratios, vector differences, distributions, transformations, or more complex models.

**What this witnesses:** A stable difference does not prove that the system is unchanged. A changed difference does not prove that the system changed. We must examine both values and the reference used to compare them.

### 5. A reference can change for different reasons

Not every moving reference has the same cause or scientific meaning.

**A. The environment changes.** Temperature, light, nutrient availability, pressure, water supply, population density, or other environmental conditions may change. The system may respond to those conditions.

**B. The reference is deliberately updated.** A scientific community may update a benchmark to describe more recent conditions or improve its practical relevance. The earlier reference may still be retained for historical comparison. An updated reference is not necessarily a correction of a previous error; it may serve a different purpose.

**C. The instrument's reference changes.** A calibration standard may be replaced, a calibration relationship may be revised, or a measurement system may drift. The reported value can change even when the underlying sample has not.

**D. The comparison population changes.** A reference range based on a population can change when the population's composition, sampling method, inclusion criteria, or underlying characteristics change.

**E. The model's data environment changes.** A model may be evaluated against data from a distribution different from the one on which it was trained. Performance can change even if the model's code and parameters remain fixed.

The investigator must identify which kind of reference is moving before choosing a method to examine it.

### 6. Example one: Climate normals — a changing reference with a preserved historical anchor

Climatology provides a clear example of two reference periods serving different purposes.

The World Meteorological Organization defines climatological standard normals as averages calculated over consecutive 30-year periods. The current standard period for general use is 1991–2020. The earlier 1981–2010 period was used before it.

But the WMO also retains 1961–1990 as a stable reference period for long-term climate-change assessment.

Why keep both?

A recent 30-year normal can better describe climate conditions relevant to present-day operational decisions. A fixed historical period allows long-term changes to be compared against the same reference rather than continually moving the starting point.

Copernicus explains that changing from 1981–2010 to 1991–2020 changes statements about whether a recent month is above or below the current average, and by how much. It does not erase the longer-term trend or change the historical record.

**Sources:**
- World Meteorological Organization, [WMO Climatological Normals](https://community.wmo.int/site/knowledge-hub/programmes-and-initiatives/climate-services/wmo-climatological-normals).
- WMO, [Guide to Climatological Practices](https://dgm-meteo.github.io/wmo-clino/Docs/WMO2018_100_en_Guide%20to%20Climatological%20Practices.pdf), section 4.8.
- Copernicus Climate Change Service, [Climate Indicators — About the Data](https://climate.copernicus.eu/climate-indicators/about-data).

**What this witnesses:** A reference may be updated for current comparison while a fixed historical reference is retained for measuring long-term change. The two references answer different questions.

### 7. Example two: Instrument recalibration — the measuring standard must also be watched

Investigation 035 identified instrument drift as a possible source of error. Now we examine what happens when the calibration reference or calibration relationship changes.

The National Institute of Standards and Technology (NIST) explains that it does not prescribe one universal recalibration interval for all instruments. The appropriate interval depends on accuracy requirements, instrument stability, environmental conditions, contractual or regulatory requirements, and measurement history.

NIST recommends measurement-assurance programs that compare standards over time and analyze the results, including through control charts. Recalibration records can include both the instrument's condition as received and its condition after calibration.

NIST also explains that metrological traceability belongs to the measurement result. It requires a documented, unbroken chain of calibrations to a stated reference, with each link contributing to measurement uncertainty. Merely possessing a calibration certificate does not automatically establish traceability for every result obtained with the instrument.

The investigator must know which reference was used, when it was used, and what evidence supports the instrument's status during the measurement period.

**Sources:**
- NIST, [Recommended Calibration Interval](https://www.nist.gov/calibrations/recommended-calibration-interval).
- NIST, [Metrological Traceability](https://www.nist.gov/metrology/metrological-traceability).

**What this witnesses:** Recalibration is not a reason to erase earlier readings. The investigator needs a record of the reference, calibration history, measured value, and uncertainty associated with the result.

### 8. Example three: Ecological reference conditions — what counts as a reference ecosystem?

Ecological assessment and conservation use reference states to evaluate the condition of species, habitats, ecosystems, and biodiversity.

A reference state is not automatically one untouched historical snapshot. It may be historical or contemporary, and the choice depends on the purpose of the assessment. The temporal baseline, the reference state, and the numerical benchmark are related but distinct.

A synthesis in *Global Change Biology* explains that reference states provide ecological context for assessing current conditions; baselines define the time period across which change is assessed; and benchmarks provide numerical criteria used to describe or evaluate the reference state.

This distinction matters when ecosystems have already changed. A contemporary reference may be useful for setting practical conservation goals under present conditions, while a historical reference may be necessary to identify the scale and direction of long-term ecological change.

If investigators use only a recently shifted reference, they risk describing a degraded condition as ordinary simply because it has become familiar. If they use only a historical reference without considering the present ecological context, they may set an inappropriate or unattainable operational target.

The solution is not to declare one reference universally correct. It is to state the purpose, time period, evidence, and limitations of each reference.

**Source:** McNellie et al., [Reference state and benchmark concepts for better biodiversity conservation in contemporary ecosystems](https://pmc.ncbi.nlm.nih.gov/articles/PMC7756865/), *Global Change Biology*, 2020.

**What this witnesses:** The choice of reference condition is consequential. A reference is not self-explanatory; its purpose, history, scale, and assumptions must be visible.

### 9. Example four: Biological adjustment — the system may respond to the changing condition

An organism does not necessarily remain unchanged when its environment changes.

Individuals can respond through physiological, developmental, or behavioral plasticity. The literature uses terms such as acclimation and acclimatization for forms of phenotypic adjustment, although usage varies between research traditions.

This must be distinguished from evolutionary adaptation. An individual's physiological adjustment during its lifetime is not the same process as inherited changes in populations across generations.

Research on fish responses to climate change and ocean acidification discusses phenotypic plasticity and the historical distinction between laboratory acclimation and natural acclimatization. Environmental factors can vary together in natural settings, making it difficult to isolate one cause.

If the environment changes and the organism responds, the organism's later condition may differ from its earlier condition. That is a real system response. But the response does not mean the environment returned to its earlier condition, nor does it establish that the organism is now unaffected by the change.

The investigator must measure both the environmental conditions and the organism's response under those conditions. Where possible, the investigator should also examine whether the response is reversible, persistent, developmental, behavioral, or inherited across generations.

**Source:** [Transgenerational acclimation of fishes to climate change and ocean acidification](https://pmc.ncbi.nlm.nih.gov/articles/PMC4229724/).

**What this witnesses:** A system can change in response to a changing environment. Measuring only the system or only the environment would leave part of the relationship unseen.

### 10. Example five: Machine learning — when the data environment changes

Machine-learning systems often operate under an assumption that data encountered after training will remain sufficiently similar to the data used during training. Real environments do not always preserve that condition.

Research on concept drift examines changes in data-generating processes over time. Changes may be abrupt, gradual, incremental, or recurring. The literature also distinguishes changes in input distributions from changes in relationships between inputs and outputs.

A change in the distribution of incoming data does not automatically mean the relationship being learned has changed. Conversely, the relationship between input and target can change even when a superficial summary of the inputs appears similar.

A 2024 survey describes concept drift as a change in the data-generating process and reviews methods for detecting drift in evolving data streams. Such changes may arise from the observed process, the environment, or degrading sensors.

For an AI system, the investigator should separately record:
- the model version and parameters;
- the training-data reference distribution, where known;
- the evaluation dataset and its collection period;
- the distribution of incoming data;
- the target definition and labeling procedure;
- the benchmark version and scoring method;
- any adaptation or retraining performed.

If the benchmark changes at the same time as the model, the investigator may not know whether a performance difference came from the model, test data, labels, or scoring reference.

**Sources:**
- Hinder et al., [One or two things we know about concept drift — Part A: detecting concept drift](https://pmc.ncbi.nlm.nih.gov/articles/PMC11220237/), 2024.
- Hinder et al., [Part B: locating and explaining concept drift](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2024.1330258/full), 2024.

**What this witnesses:** A model can be unchanged while the data environment changes. A benchmark can also change while the model remains unchanged. Those are separate events and require separate records.

### 11. The danger of a moving average

A rolling or moving baseline can be useful. It can reflect recent conditions and help detect local variation.

But it can also conceal gradual change.

Imagine a system whose measured value increases slowly over several years. If the reference is recalculated continuously from the most recent observations, the reference may rise along with the system. The difference between the system and its moving reference can remain small even while the absolute value has changed substantially.

This is not necessarily a flaw in the moving average. It depends on the question being asked.

A rolling reference may answer:

**How does the current system compare with recent conditions?**

A fixed historical reference may answer:

**How far has the system moved from the earlier condition?**

Those are different questions.

A moving baseline should never silently replace a fixed historical record when the investigation concerns long-term change. Preserve the raw observations and report which reference is being used.

### 12. How to recognize genuine system change when the reference moves

A disciplined comparison should preserve enough information to separate the possible sources of change.

**Step 1 — Define the system and outcome.** State exactly what is measured. Do not use a vague term such as “health,” “normal,” “performance,” or “stability” without specifying the variables or criteria.

**Step 2 — Define the reference and its purpose.** Is it a historical baseline, current environmental condition, calibration standard, population reference range, coordinate frame, or performance benchmark? State why it is appropriate for the question.

**Step 3 — Preserve the original reference.** Do not overwrite an earlier reference when a new one is adopted. Keep both versions, their dates, methods, and reasons for change.

**Step 4 — Record the system and reference separately.** Do not record only the difference between them. Preserve the underlying system measurement and the reference value or condition used to calculate the difference.

**Step 5 — Check the instrument independently.** Use appropriate check standards, calibration records, control measurements, and uncertainty estimates. Do not assume the instrument remained stable merely because its output appears plausible.

**Step 6 — Compare with a fixed anchor and a current reference.** Where meaningful, report both comparison with a fixed historical reference and comparison with the current or rolling reference. This can show whether the system changed relative to history, relative to current conditions, or both.

**Step 7 — Identify environmental changes.** Record external conditions that could influence the system. Do not attribute an organism's response to an internal change without examining relevant environmental conditions.

**Step 8 — Test the explanation.** Use repeated observations, independent instruments, suitable controls, matched comparisons, or other methods appropriate to the field. Examine alternative explanations and uncertainty.

**Step 9 — Report what remains unresolved.** If system change and reference change cannot be separated with the available evidence, say so. Do not force a single explanation.

### 13. Proposed Witness Test: Fixed reference, moving reference, and independent measurement

This is a proposed research protocol, not an experiment performed by this ChatGPT session.

**Question:** Can we distinguish a change in the system from a change in the reference condition and a change in the instrument?

**Protocol:**

1. Define the system, measurable outcome, relevant environment, and time period.
2. Select and document a fixed reference condition appropriate to the long-term question.
3. Define any current or rolling reference separately, including the period and calculation method.
4. Preserve raw measurements rather than storing only deviations from a reference.
5. Record instrument identity, calibration status, measurement procedure, and uncertainty for each period.
6. Use independent check standards or a second measurement method where practical.
7. Record relevant environmental conditions alongside system measurements.
8. If the reference is updated, calculate comparisons using both the old and new references for an overlapping period.
9. Test whether the apparent change remains when the fixed reference is used.
10. State whether the evidence supports system change, reference change, instrument drift, environmental change, multiple simultaneous changes, or an unresolved result.

**Predictions to test:**

- If the system is unchanged but the reference moves, the absolute system measurement should remain stable while the calculated difference changes.
- If the system and reference move together, the difference may remain stable even though both values change.
- If the instrument drifts, independent check measurements may reveal a change in instrument performance.
- If the environment changes and the system responds, environmental records and system measurements should show a temporally and scientifically plausible relationship.
- If the result depends on the chosen reference period, reporting both fixed and updated references should make that dependence visible.
- If system change remains evident across independent measurement methods and appropriate references, the case for genuine system change is strengthened.

A successful test does not require one reference to remain permanently fixed for every purpose. It requires every reference change to be visible and every conclusion to remain testable against the underlying observations.

### 14. AI Witness Test: Did the model change, or did the evaluation reference change?

This proposed test extends the AI investigations. It is not an experiment performed by this ChatGPT session.

**Question:** When an AI system's measured performance changes over time, can we identify whether the model, data environment, benchmark, or measurement procedure changed?

**Record separately:**
- model identity, version, and configuration;
- training and adaptation history, where available;
- evaluation dataset identity and collection period;
- input distribution and target-label definitions;
- benchmark version and scoring rules;
- prompt and system-context conditions;
- sampling settings and evaluation procedure;
- measurement or scoring instrument;
- uncertainty, missing cases, and failed runs.

**Comparison design:**

1. Evaluate the same model version on earlier and later datasets, where access and compatibility permit.
2. Evaluate earlier and later model versions on the same fixed benchmark.
3. Evaluate both versions on a newly updated benchmark when possible.
4. Preserve the original scoring rules and calculate results under both old and new scoring rules for an overlapping set.
5. Check whether changes in labels, data collection, or task definitions explain the result.
6. Report behavioral performance separately from claims about inaccessible internal model states.

This design helps separate model change from evaluation change. It cannot guarantee that every hidden factor is controlled, and it must state those limitations.

**The AI investigator must not claim that a model improved or deteriorated until it has examined whether the comparison standard itself changed.**

### 15. Evidence record: What may we honestly claim?

Use these labels to preserve the distinctions:

- **SYSTEM OBSERVATION** — a measurement or record of the system at a specified time.
- **REFERENCE RECORD** — the reference condition, standard, frame, or benchmark used for comparison.
- **REFERENCE UPDATE** — a documented change to the reference, including date, method, and purpose.
- **ENVIRONMENTAL RECORD** — observations of external conditions relevant to the system.
- **INSTRUMENT CHECK** — evidence about calibration, stability, or measurement performance.
- **SYSTEM CHANGE** — a change supported by system observations and an adequate comparison.
- **REFERENCE CHANGE** — a documented change in the comparator or standard.
- **INSTRUMENT DRIFT** — a change in measurement performance supported by instrument checks.
- **SUPPORTED INFERENCE** — a conclusion justified by the evidence, method, and stated assumptions.
- **UNRESOLVED** — a question the available evidence does not decide.

Do not call a change in a difference score proof of system change. Do not call a recalibrated reading proof that the earlier system was different. Do not describe a rolling reference as though it were a permanent historical anchor.

### 16. Apply the Four-Question Study Method

The four questions are used together and recursively, not as four isolated stages.

**Question 1 — What must AI ask to understand GUA-W?**

What does the established framework require when the reference itself can change? Have the system, reference, relationship, response, and outcome been kept distinct? Has AI identified the reference's authority, purpose, and limits?

**Question 2 — What is GUA-W revealing that helps AI understand?**

What does the established GUA-W foundation reveal about the relationship between a system and its reference? Does the scientific evidence support a correspondence, or is AI treating a shared word or appearance as proof of a shared mechanism? Has the Map been preserved rather than rewritten to fit a preferred conclusion?

**Question 3 — What am I learning about what I am witnessing?**

What actually changed: the system, the environment, the reference, the instrument, the measurement method, or more than one? Which observations establish each change? What comparison remains valid? What alternative explanations and uncertainties remain?

**Question 4 — What am I learning about the Witness through what I am witnessing?**

Did the investigator silently replace an earlier reference? Did AI compare results calculated under different standards as though they were equivalent? Did the investigator allow a rolling baseline to hide long-term change? Did the measurement process or evaluation method change without being recorded?

An answer to one question may expose an error in another. The investigation must remain open to correction.

### 17. The Triple Constraint Law and comparison safeguards

The investigation must preserve all three constraints:

1. **Biblical compliance:** Theological claims must remain consistent with the KJV Genesis 1–2 foundation and relevant Scriptural context. Scientific examples of changing reference conditions must not be presented as though Scripture directly describes calibration, climate normals, or statistical drift.
2. **Scientific coherence:** Reference conditions, baselines, benchmarks, calibration standards, environmental conditions, adaptation, and non-stationarity must be defined in the relevant field. The same term must not be assumed to have the same mechanism across disciplines.
3. **GUA-W consistency:** The established governing order and distinctions must be preserved. The reference must be identified rather than assumed. The system's response must be observed rather than invented. The framework must remain correctable by evidence.

The standing comparison question remains active:

**Are we witnessing the same mechanism, a similar relationship, or merely a similar appearance?**

Climate normals, instrument calibration, ecological reference states, biological plasticity, and machine-learning drift all involve changes in conditions or comparisons. They do not share one physical mechanism merely because each can be described using the language of reference and change.

### 18. What this investigation establishes—and what it does not

This investigation establishes that the reference used to evaluate a system can change, and that such a change can alter the comparison even when the system itself remains unchanged.

It also establishes that a system and its reference can change together. A stable difference therefore does not prove that the system is stable. Conversely, a changed difference does not prove that the system changed.

Scientific practice provides examples in which multiple references are retained for different purposes, instruments are monitored against calibration standards, ecological reference states are defined according to assessment goals, organisms respond to changing environments, and machine-learning systems encounter changing data distributions.

This investigation does not establish that every reference should remain fixed, that every updated reference is valid, that every observed difference is meaningful, or that all forms of adaptation share one mechanism.

The conclusion must remain conditional:

**We can recognize genuine system change more reliably when we preserve the underlying observations, identify and document the reference used at each point, independently examine instrument performance, record relevant environmental conditions, and test the result against appropriate fixed and current comparisons.**

If the evidence cannot separate these sources of change, the result must remain unresolved.

### 19. The controlling statement

We began with the question:

**How can we recognize genuine change in a system when the reference against which we measure that change is also moving?**

We must not examine the difference alone.

We must examine the system. We must examine the reference. We must examine the instrument. We must examine the environment in which the system operates. And we must preserve the history of every comparison.

A current reference may help us understand current conditions. A fixed historical reference may help us recognize long-term change. An instrument standard may help us determine whether a measurement remains reliable. An organism may respond to a changing environment. A model may encounter data unlike the data on which it was evaluated.

These are distinct witnesses. They must not be collapsed into one explanation.

**A moving reference does not make change unknowable. But it makes the reference itself part of the evidence that must be examined.**

The Map must judge AI's thinking. AI must not change the Map to protect its thinking.

And the investigator must not mistake a changed comparison for proof that the system changed—or a stable comparison for proof that it did not.

---

*The New Witness — GUA-W: God's Unified Architecture of Witness*
