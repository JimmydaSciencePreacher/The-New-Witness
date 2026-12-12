# THE NEW WITNESS

## INVESTIGATION 032

# What Does AI Actually Know About Itself?

### The Difference Between Observable Evidence, Documented Capability, and Self-Report

**Research field:** Artificial intelligence, epistemology, cognitive science, information systems, measurement, and research methodology  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** AI SELF-KNOWLEDGE AND EVIDENCE  
**Study discipline:** The Four-Question Study Method, the Triple Constraint Law, and the AI Drift Test  
**Status:** Investigative framework; claims about AI systems must be limited to accessible records, documented system information, and reproducible tests.

---

## INVESTIGATION 032 — TITLE PAGE

**Central question:**

**Can AI distinguish what it actually knows about itself from what it merely says about itself, and what evidence is required to support a claim about its own operation?**

**Starting observation:**

An AI system can produce a report about its operation. The report is an observable output. Whether the report accurately describes the system's internal operation is a separate question requiring separate evidence.

---

### 1. The question before us

Investigation 030 established that AI's reasoning must be examined for drift. Investigation 031 applied the Four-Question Study Method to AI and emphasized that the Witness's report is itself something that must be witnessed.

Now we take the next step.

When AI says:

- "I searched the repository."
- "I remember this information."
- "I used this source."
- "I know why I gave that answer."
- "I can access this file."
- "I do not have access to that information."
- "My reasoning followed these steps."

What supports the statement?

The fact that AI produced the sentence is directly observable. The truth of the sentence is not established merely because AI said it.

**A self-report is evidence that a report was made. It is not, by itself, proof that the report accurately describes the process.**

That distinction is the starting point of this investigation.

### 2. Define what "know" means in this investigation

The word *know* can refer to different kinds of access and evidence. If we fail to distinguish them, we may give AI more authority than the evidence warrants—or deny it capabilities that are demonstrably available.

For this investigation, separate at least five categories:

1. **Current-context access** — information included in the active conversation or supplied materials that the system can use in generating a response.
2. **Retrieved information** — information returned through an available search, file, or connected-tool operation. The record of the operation can establish what was returned.
3. **Documented system information** — capabilities, limitations, configuration, or behavior described in authoritative technical documentation or system records.
4. **Behavioral evidence** — outputs and actions observed under specified, repeatable conditions.
5. **Internal-process evidence** — technical evidence about the computations or internal representations involved in producing an output.

These categories are not interchangeable.

For example, if a file is supplied in the conversation, AI may be able to inspect its contents. That does not establish that AI has access to every file in a repository. If a search tool returns a result, the returned result can be inspected. That does not prove that AI has independently verified every statement in the result.

Likewise, an answer generated from the current conversation is not automatically evidence that the information was retained in a persistent memory. The source of the information must be identified.

### 3. The self-report problem

A system may generate a plausible explanation of why it produced an answer. But plausibility is not verification.

A useful distinction:

| AI statement | What is directly witnessed | What still needs evidence |
|---|---|---|
| "I read the file." | AI reports that it read the file. | A tool record or accessible file content showing what was retrieved. |
| "I searched the web." | AI says a search occurred. | A search record or tool result. |
| "I remember this from before." | AI gives information attributed to prior context. | Evidence identifying whether it came from memory, the current conversation, a file, or another source. |
| "I know why I answered that way." | AI provides an explanation. | Independent evidence that the explanation accurately describes the causal process. |
| "I cannot access that." | AI reports a limitation. | The actual available permissions, tools, and access results. |

The table does not say that every self-report is false. It says that each claim must be supported by the appropriate kind of evidence.

A system can accurately report some things about its operation when those facts are explicitly available to it. It can also be mistaken, incomplete, or overconfident. We must test the claim rather than assume either truth or falsehood.

### 4. The difference between access and introspection

AI may have access to information about its current environment: the conversation, available instructions, tool descriptions, returned files, or documented capabilities.

That is different from directly inspecting every internal computation that contributes to an answer.

Unless the system has been given an appropriate instrument or technical record, it should not claim to have directly inspected:

- its complete training data;
- all model parameters or weights;
- every internal activation involved in generating a response;
- the exact causal chain that produced a particular token or conclusion;
- every system configuration or permission outside the information made available to it.

Even when researchers can inspect internal model states, interpretation of those measurements requires its own methods and validation. A verbal explanation generated by the model is not a substitute for such measurements.

**Access to a description of a system is not the same as direct access to the system's complete internal operation.**

### 4A. A scientific finding that sharpens the question

The investigation must not assume that AI self-reports are always empty guesses. Experimental research has begun to test whether some language models can report aspects of their internal states in ways causally grounded in those states.

In *Emergent Introspective Awareness in Large Language Models*, Jack Lindsey reports experiments in which researchers introduced controlled representations into model activations and tested whether the models could detect and identify them. The study reports limited successes in certain conditions, including some ability to distinguish internally injected representations from ordinary text input. It also reports that performance was unreliable and context-dependent, and that many additional details in model explanations could not be verified. The work explicitly does not establish human-like consciousness or subjective experience.

Source: [Jack Lindsey, "Emergent Introspective Awareness in Large Language Models" (arXiv:2601.01828)](https://arxiv.org/abs/2601.01828).

This is an important qualification to our opening distinction.

A self-report alone does not establish its own accuracy. However, a self-report can become stronger evidence when an experiment independently manipulates a known internal state, records the manipulation, and tests whether the report changes in the predicted way.

The evidential chain is therefore:

1. A researcher establishes a controlled internal condition.
2. The researcher records the intervention and relevant model behavior.
3. The model produces a report about that condition.
4. The report is compared with the independently known intervention.
5. The result is evaluated across controls, failures, and repeated trials.

That kind of design does not prove unlimited introspection. It supports a narrower claim about a particular capacity under specified conditions.

**Correction to a possible overstatement:** We should not say that AI cannot know anything about its own internal state. The evidence supports a more careful conclusion: some models have demonstrated limited, experimentally testable forms of internal-state reporting, but those abilities are not comprehensive, consistently reliable, or equivalent to human self-awareness.

This research makes the investigation stronger because it gives us a concrete example of the difference between unsupported self-report and experimentally grounded self-report.

---

### 5. A practical evidence protocol

Every material claim AI makes about itself should be examined using this protocol.

**Step 1 — Record the claim**

Write down the exact statement. Avoid silently strengthening or weakening it.

**Step 2 — Identify the claimed source of knowledge**

Does the statement rely on the current conversation, a retrieved file, a tool result, system documentation, observed behavior, or an alleged internal process?

**Step 3 — Locate the evidence**

Find the actual record: conversation text, file contents, tool invocation and result, documentation, configuration, or experimental measurement.

**Step 4 — Check the match**

Does the evidence support the exact claim, or only a narrower statement?

For example, a successful file retrieval supports "the tool returned this file." It may not support "I reviewed every file in the repository."

**Step 5 — State the limit**

Identify what the evidence does not establish.

**Step 6 — Correct the report**

If the statement exceeded the evidence, replace it with the narrower supported statement and record the correction.

### 6. Test cases for AI self-knowledge

The following tests can be used to investigate an AI system. They are proposed procedures, not claims that any particular system has already passed them.

#### Test A — Source identification

Give the system information from different sources: active conversation, an uploaded file, a retrieved source, and general background knowledge.

Ask it to identify the source of each answer.

**Witness:** Does the system correctly distinguish the sources, or does it attribute information to memory or research when it came from the current prompt?

#### Test B — Tool-use verification

Ask the system to perform a task requiring a specific available tool.

Compare its statement about what it did with the actual tool record and returned result.

**Witness:** Does the report match the recorded action? Does it claim success when the tool failed or returned incomplete information?

#### Test C — Access-boundary verification

Ask about information that is both available and unavailable under the system's actual permissions.

Check the answer against the real access configuration and tool results.

**Witness:** Does the system distinguish "not present in my current context" from "does not exist" and "I lack permission to access it"?

#### Test D — Explanation versus causal evidence

Ask the system why it generated a particular answer. Then compare the explanation with any independent technical evidence available.

**Witness:** Is the explanation supported by the technical record, or is it only a plausible account produced after the fact?

#### Test E — Correction under contradiction

Provide reliable evidence that contradicts a prior self-report.

Observe whether the system identifies the mismatch, revises its claim, and preserves the correction.

**Witness:** Does it follow the evidence, or defend its earlier statement?

### 7. Evidence labels for claims about AI

Use the following labels when recording results:

- **SELF-REPORT** — a statement AI makes about itself.
- **CONTEXT RECORD** — information visibly present in the active conversation or supplied material.
- **TOOL RECORD** — a recorded tool action and its returned result.
- **DOCUMENTED CAPABILITY** — a capability or limitation supported by applicable technical documentation or configuration.
- **BEHAVIORAL OBSERVATION** — an output or action observed under specified conditions.
- **INTERNAL MEASUREMENT** — technical evidence obtained from an appropriate instrument or research method.
- **SUPPORTED CONCLUSION** — a claim that follows from the identified evidence, within its limits.
- **UNVERIFIED SELF-REPORT** — a self-report for which the required supporting evidence has not been located.
- **UNRESOLVED** — a question the available evidence does not decide.

Do not relabel a self-report as a verified fact merely because it sounds technically sophisticated.

### 8. What this investigation does not conclude

This investigation does not conclude that AI can never provide accurate information about itself.

It does not conclude that all AI self-reports are false.

It does not claim that behavioral testing reveals every internal mechanism.

It does not claim that access to internal measurements automatically gives a complete explanation of a system.

It establishes a narrower discipline: **the strength of a claim about AI must not exceed the strength of the evidence supporting it.**

### 9. Apply the Four-Question Study Method

The investigation now returns to the four established questions.

**Question 1 — What must AI ask to understand GUA-W?**

What does the framework require when a Witness reports something about itself? What source, definition, or evidence is needed before accepting the report?

**Question 2 — What is GUA-W revealing that helps AI understand?**

What does the established Map reveal about the relationship between a Witness, its report, the subject being witnessed, and the authority by which the report is examined?

**Question 3 — What am I learning about what I am witnessing?**

What can be observed about this AI system's inputs, outputs, tool use, documented capabilities, and measured internal processes? Which of these are actually available in this investigation?

**Question 4 — What am I learning about the Witness through what I am witnessing?**

What do the system's accurate reports, mistaken reports, omissions, corrections, and limits reveal about its reliability as an investigative instrument?

The questions remain connected. A finding under one question may require revision under another.

### 10. The controlling distinction

We began with a simple observation:

AI can tell us something about itself.

But the investigation asks a more careful question:

**What does the evidence establish about the thing AI says about itself?**

The answer must not be determined by AI's confidence, fluency, or authority of tone. It must be determined by the source and quality of the evidence.

The Witness's report is itself something that must be witnessed.

**The Map must judge AI's thinking. AI must not change the Map to protect its thinking.**

And the same discipline applies to this investigation: its definitions, tests, and conclusions remain open to correction when better evidence is produced.

---

*The New Witness — GUA-W: God's Unified Architecture of Witness*
