# Scientific Investigation 018
## Feedback, Control, and Regulation: How Systems Respond and Change What Happens Next

**Research field:** Control theory, cybernetics, systems engineering, neuroscience, physiology, ecology, computer science, and complex systems  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Study discipline:** The Four-Question Study Method  
**Status:** Foundational investigation; established scientific principles are distinguished from proposed Forest–Mycelium applications and unresolved questions.

---

## 1. Why feedback is the next investigation

Investigation 015 gave us networks: entities and the relationships connecting them.

Investigation 016 examined artificial intelligence as a system that learns representations, processes information, and generates outputs.

Investigation 017 examined information: how it can be represented, measured, transmitted, compressed, and transformed as it moves through a channel.

Now we reach the next question.

**What happens after information arrives?**

A system may receive a signal and do nothing. It may detect a change, compare that change with a target, and respond. Its response may then alter the conditions that produced the original signal.

That is the essential idea behind feedback.

A thermostat senses temperature, compares it with a selected setting, and controls heating or cooling. A living organism detects changes in its internal or external environment and activates processes that help maintain conditions within viable ranges. An engineered controller measures a machine's output and adjusts its input. An AI system may evaluate an output against a criterion and use the result to alter a later computation or action.

These examples are not identical mechanisms. They do, however, give us a common set of questions:

- What is being measured?
- What condition or target is being maintained or pursued?
- How does the system compare its present state with that condition?
- What action follows?
- How does the action affect the system?
- Does the resulting change reduce or amplify the original difference?
- Is the system stable, oscillating, adapting, or becoming unstable?

Investigation 017 showed us that information can travel through connections. This investigation studies how a receiving system uses information to influence what happens next.

Our central question:

> **How do systems sense changes, use feedback to regulate behavior, and alter their future states—and how can these principles help us understand biological systems, engineered control, AI, and the Forest–Mycelium map without confusing analogy with mechanism?**

The guiding distinction is:

**Information received is not yet regulation. Regulation occurs when a system's response changes the conditions being regulated.**

---

## 2. The Four-Question Study Method

The Four-Question Study Method is used recursively throughout this investigation. Each question helps discipline the others.

### Question 1 — What must AI ask to understand GUA-W?

AI must distinguish the established GUA-W source material from scientific concepts being compared with it.

For this investigation, it must ask:

- Which GUA-W source records are relevant to feedback, response, authority, regulation, correction, and alignment?
- What does each source explicitly state?
- Which claims come from control theory, biology, engineering, or another scientific discipline?
- Are we using a scientific model as an analogy, or claiming that it demonstrates a specific GUA-W principle?
- What evidence would be required to establish a proposed correspondence?

A scientific control loop cannot, by itself, establish a theological claim. A theological statement cannot replace the measurements needed to establish how a physical controller behaves.

The source and the comparison must remain distinguishable.

### Question 2 — What is GUA-W revealing that helps AI understand?

This question returns us to the established GUA-W foundation and its source records.

The Four-Question Study Method requires us to examine the source basis, governing relationships, scope, and reasoning before accepting a proposed correspondence.

We therefore keep two records:

1. What the GUA-W source explicitly establishes.
2. What scientific investigation establishes about feedback, control, and regulation.

A correspondence between them remains a correspondence unless the relevant source and reasoning establish more.

### Question 3 — What am I learning about what I am witnessing?

We investigate feedback and regulation as they are defined and used in:

- control theory;
- cybernetics;
- electrical and mechanical engineering;
- physiology;
- neuroscience;
- ecology;
- computer science;
- and complex systems.

We distinguish a measured output from a target, a response from a correction, a correlation from a causal effect, and a stable response from an unstable one.

### Question 4 — What am I learning about the Witness through what I am witnessing?

The observer and the measuring system are also part of the investigation.

We must ask:

- What can the observer measure?
- What remains outside the sensor's range?
- Does the measurement alter the system?
- Is the target actually specified, or merely assumed?
- Does the response produce the intended result?
- How can the observer distinguish a real correction from a misleading signal?
- What evidence would show that the system has become more stable?

A controller can only respond to information available to it. A researcher can only report what the evidence supports. An AI system can only evaluate the representation and sources it has access to.

**The system that measures a condition must itself be examined.**

---

## 3. What is feedback?

Feedback occurs when information about a system's output or state is returned to influence subsequent behavior of that system.

A simplified feedback loop can be represented as:

```
Target / Reference
       |
       v
   Comparator <--------------------+
       |                            |
       v                            |
 Controller                         |
       |                            |
       v                            |
    Actuator                        |
       |                            |
       v                            |
     System ----------------------> Sensor
       |
       v
     Output
```

This is a conceptual diagram. Real systems may contain multiple sensors, controllers, actuators, disturbances, delays, and interacting feedback loops.

The central feature is the return path: information about the result becomes an input to later system behavior.

### 3.1 The parts of a basic control loop

A useful control-system description identifies several components.

| Component | Function |
|---|---|
| Reference or setpoint | The desired value, target, or reference condition. |
| System or plant | The process whose behavior is being controlled. |
| Output | The measured or relevant result produced by the system. |
| Sensor | Measures a variable associated with the system's state or output. |
| Feedback signal | Carries the measurement back to the controller. |
| Comparator | Determines the difference between the reference and measured value. |
| Controller | Determines what control action should be taken. |
| Actuator | Applies the control action to the system. |
| Disturbance | An influence that changes the system independently of the controller's intended action. |

The vocabulary varies across fields and systems. Some systems combine components or use software in place of physical devices.

### 3.2 The system boundary matters

Before describing a feedback loop, we must define the system boundary.

For a home heating system, the controlled system might be the room and its heating equipment. Outdoor temperature is a disturbance. The thermostat measures room temperature. The furnace or heat pump changes heat input.

But a larger model could include the entire building, its insulation, occupants, doors, windows, weather, and energy supply.

Changing the boundary changes which variables count as inputs, outputs, and disturbances.

This is important for the Forest–Mycelium map: a relationship cannot be interpreted correctly until we identify the system and the boundary within which the relationship operates.

---

## 4. Open-loop and closed-loop control

One of the first distinctions in control theory is whether a system uses feedback to adjust its behavior.

### 4.1 Open-loop control

An open-loop controller acts without using the system's measured output to correct its action.

Example: a timer turns a sprinkler on for ten minutes every morning, regardless of rainfall or soil moisture.

The controller follows a predetermined instruction. It does not measure whether the intended result occurred.

Open-loop control can work well when:
- the system is predictable;
- disturbances are small or known;
- the required action is repeatable;
- and precise correction is unnecessary.

Its weakness is that an unexpected disturbance may cause the result to differ from the intended outcome.

### 4.2 Closed-loop control

A closed-loop controller uses feedback from the system to adjust its action.

Example: an irrigation controller uses soil-moisture measurements to determine whether watering is needed.

The system measures a result and uses that information to determine a subsequent action.

Closed-loop control can compensate for disturbances, measurement variation, and changing conditions, provided the sensors, controller, actuators, and control design are adequate.

### 4.3 Comparison

| Feature | Open-loop | Closed-loop |
|---|---|---|
| Uses measured output for correction | No | Yes |
| Responds to unexpected disturbances | Not through output feedback | Can, within design limits |
| Requires output sensor | Not necessarily | Usually |
| Complexity | Often lower | Often higher |
| Main vulnerability | Unobserved changes | Sensor error, delay, poor tuning, instability |

Closed-loop control is not automatically better in every circumstance. Feedback adds components and possible failure modes. A poorly designed feedback system can perform worse than a simple open-loop system.

The correct question is not whether feedback exists, but whether the feedback structure improves performance under the actual operating conditions.

---

## 5. Negative feedback: reducing a difference

Negative feedback acts in a direction that tends to oppose a change in the measured variable.

The word *negative* does not mean harmful. It describes the sign of the feedback relationship in the defined model.

Consider a simple temperature controller.

If the room is colder than the selected temperature, the controller increases heating. As the room warms, the measured difference becomes smaller. The controller reduces or stops heating when the measured condition reaches the relevant control range.

The response opposes the original deviation.

### 5.1 Error signal

A simple control system defines error as:

[
e(t)=r(t)-y(t)
]

where:

- (r(t)) is the reference or target;
- (y(t)) is the measured output;
- (e(t)) is the error or difference.

The controller uses this error, along with other available information, to determine an action.

If the measured output is below the target, the error is positive under this convention. If it is above the target, the error is negative.

The sign convention depends on how the system is defined.

### 5.2 A simple proportional controller

One basic control law is:

[
u(t)=K_p e(t)
]

where:

- (u(t)) is the control action;
- (K_p) is the proportional gain;
- (e(t)) is the error.

The controller's action increases in proportion to the measured error.

This is a simplified model. Real systems may require additional terms, constraints, nonlinear behavior, and actuator limits.

### 5.3 What negative feedback can accomplish

Negative feedback can:

- reduce deviation from a reference;
- compensate for some disturbances;
- reduce sensitivity to certain changes in the system;
- improve consistency;
- and help maintain a variable within an acceptable range.

But it does not guarantee perfect regulation.

A controller may be unable to remove an error because of limited actuator power, a persistent disturbance, an inaccurate sensor, or an unsuitable control law.

**Negative feedback tends to oppose deviation; it does not promise that deviation will always disappear.**

---

## 6. Positive feedback: amplifying a change

Positive feedback reinforces a change in the direction in which it is already moving.

Again, *positive* does not mean beneficial.

A familiar example is a microphone placed too close to a loudspeaker. Sound from the speaker is picked up by the microphone, amplified, and returned through the speaker. Under suitable conditions, the loop reinforces the sound and produces a loud squeal.

The output becomes part of an input that increases the output further.

### 6.1 A simplified model

A positive-feedback process can be represented conceptually as:

[
	ext{Change}ightarrow	ext{Response}ightarrow
	ext{Further change}
]

Examples in defined settings include:

- amplification in electronic circuits;
- some stages of blood clotting;
- the rapid opening of voltage-gated channels during an action potential;
- and certain ecological or social processes in which an initial change reinforces later changes.

The detailed mechanisms differ. The shared feature is amplification through a return relationship.

### 6.2 Positive feedback is not necessarily uncontrolled

Positive feedback may be useful when a system needs rapid amplification or a decisive transition.

Biological systems often combine positive feedback with limiting mechanisms. A process may amplify until a threshold is reached, a resource is exhausted, or another mechanism terminates it.

A positive-feedback loop may therefore operate within a larger system that contains stabilizing constraints.

### 6.3 The danger of ignoring the larger loop

If we examine only the amplifying loop, we may conclude that the system must grow without limit.

But the actual system may include:
- resource limits;
- inhibitory signals;
- saturation;
- physical boundaries;
- competing processes;
- and external regulation.

A complete investigation must identify these additional relationships.

**Positive feedback amplifies a change; the wider system determines whether that amplification continues, stops, or changes direction.**

---

## 7. Feedback is not the same as response

A system can respond to an input without using feedback.

A door opens when someone presses a button. That is a response to an input. It becomes a feedback-controlled process if the system measures whether the door has reached the requested position and adjusts the motor accordingly.

This distinction is important.

- **Input-response:** an input triggers an output.
- **Feedback:** information about the system's state or output returns to influence later behavior.
- **Regulation:** control processes influence a variable or behavior in relation to a target, range, or functional condition.
- **Adaptation:** a system changes its characteristics or strategy in response to conditions over a longer or different timescale.

These terms overlap in some fields, but they should not be treated as interchangeable.

A system may have many responses and no meaningful feedback. A feedback loop may exist without maintaining a stable target. A system may adapt without using the same mechanism as a fast control loop.

We must identify the actual mechanism before naming it.

---

## 8. Stability: does the system settle or oscillate?

A control system must not only respond. Its response must be evaluated over time.

A system is stable, in a specified sense, when its behavior remains bounded or returns toward an appropriate state after a disturbance. The exact mathematical definition depends on the model and the type of stability being studied.

### 8.1 A simple stable response

Imagine a room whose temperature is below its target.

The heating controller activates. The room warms. The error decreases. The controller reduces heating as the target is approached.

If the system is well designed, the temperature moves toward the target without excessive overshoot or persistent oscillation.

### 8.2 Overshoot

Overshoot occurs when the system's output passes beyond the target before settling.

A thermostat with poorly tuned control, a slow heating system, or a sensor in an unrepresentative location may continue heating after the measured condition has begun to approach the target.

The result may be a temperature above the intended value.

### 8.3 Oscillation

A system oscillates when its output repeatedly rises and falls.

Some oscillations are natural and intended. Others are unwanted consequences of feedback, delay, excessive gain, or interactions among system components.

A controller that reacts too strongly may repeatedly overcorrect.

### 8.4 Instability

A system may become unstable when feedback causes disturbances or errors to grow rather than diminish.

The sign of a feedback loop alone is not enough to determine stability. Positive feedback often creates amplification, but negative feedback can also produce oscillation or instability when delays, phase shifts, gain, and system dynamics are unfavorable.

The complete loop must be analyzed.

---

## 9. Delay: when correction arrives too late

Feedback depends on information returning to the controller. That return takes time.

A delay may occur because:
- a sensor responds slowly;
- a signal takes time to travel;
- a process has physical inertia;
- a controller waits for a measurement;
- a biological response requires chemical transport;
- or a decision is made only after enough evidence accumulates.

Delay can make control difficult.

### 9.1 A simple example

Suppose a shower's water temperature is too cold. A person turns the hot-water control upward. The water takes several seconds to reach the shower head.

If the person keeps increasing the setting because the water has not yet warmed, several adjustments may be made before the first one has taken effect.

When the delayed hot water finally arrives, the result may be much hotter than intended.

The person has responded to old information while the system was already changing.

### 9.2 Delay and oscillation

In a feedback system, delay can cause the controller to act on a state that is no longer current.

This can lead to:
- overshoot;
- repeated correction;
- oscillation;
- reduced stability margins;
- and poor performance.

The problem is not necessarily that the controller lacks information. It may have information that is accurate about the past but no longer adequate for the present.

### 9.3 Implications for networks and AI

An AI-assisted scientific map may retrieve a source, propose a relationship, and update a record. If the source is outdated or the update process is delayed, later decisions may rely on an earlier representation of the evidence.

A distributed system may receive feedback from different locations at different times. A controller must account for the age and reliability of the data.

**Feedback quality depends not only on what is measured, but also on when the measurement becomes available.**

---

## 10. Gain and sensitivity: how strongly does a system react?

Gain describes how strongly a system's output or response changes relative to an input, under a specified model.

In a controller, gain influences how strongly the system responds to an error.

### 10.1 Low gain

If gain is too low, a controller may respond weakly.

The system may approach the target slowly or leave a persistent error.

### 10.2 High gain

If gain is too high, a controller may react aggressively.

Depending on the system's dynamics and delays, this can produce:
- overshoot;
- oscillation;
- actuator saturation;
- or instability.

### 10.3 The tuning problem

Control design involves finding a response that is strong enough to correct meaningful deviations but not so aggressive that it destabilizes the system.

There is no universal gain setting. A controller must be tuned for the system, the operating range, the disturbances, the sensor quality, and the performance requirements.

This gives us an important research discipline:

**Do not assume that a stronger response is always a better response.**

A system must be evaluated by the behavior it produces over time.

---

## 11. PID control: proportional, integral, and derivative action

A widely used family of industrial controllers is the proportional–integral–derivative controller, or PID controller.

A continuous-time idealized form is:

[
u(t)=K_p e(t)+K_iint_0^t e(	au),d	au
+K_drac{de(t)}{dt}
]

where:

- (u(t)) is the control action;
- (e(t)) is the error;
- (K_p) is proportional gain;
- (K_i) is integral gain;
- (K_d) is derivative gain.

The three terms use different aspects of the error.

### 11.1 Proportional action

The proportional term responds to the present error.

A larger error produces a larger proportional response, subject to the controller's design and limits.

### 11.2 Integral action

The integral term responds to accumulated error over time.

It can remove persistent steady-state error in suitable systems.

However, if the actuator reaches its limit while the integral term continues accumulating, the controller can experience integral windup. Practical controllers therefore often use anti-windup methods.

### 11.3 Derivative action

The derivative term responds to the rate at which error is changing.

It can provide anticipatory damping in some systems, helping reduce overshoot.

Derivative action can also amplify measurement noise, so it is often filtered or modified in practical implementations.

### 11.4 Why PID matters

PID control demonstrates that feedback is not simply a switch between action and inaction.

A controller can use:
- the size of the current error;
- the accumulated history of error;
- and the rate at which error is changing.

The response is shaped by more than the latest measurement.

Not every system needs PID control. The appropriate controller depends on the dynamics and objectives of the system.

---

## 12. Regulation in living systems: homeostasis

Biology provides some of the clearest examples of regulation.

Homeostasis refers to processes through which organisms maintain internal conditions within ranges compatible with life, despite internal and external changes.

It does not mean that every internal variable is held at one unchanging value. Many biological variables fluctuate within ranges, and some targets change with time, activity, development, or environmental conditions.

### 12.1 Body temperature

Humans regulate body temperature through coordinated physiological responses.

When body temperature rises, mechanisms such as sweating and changes in blood flow near the skin can increase heat loss.

When body temperature falls, mechanisms such as shivering and changes in blood flow can help conserve or generate heat.

The detailed control involves sensors, neural pathways, effectors, and interactions among multiple physiological processes.

This is not a single thermostat hidden inside the body. It is a complex regulatory system.

### 12.2 Blood glucose

Blood glucose regulation involves hormones, organs, and tissues.

Insulin and glucagon have important roles in coordinating processes that influence blood glucose concentration.

After a meal, rising blood glucose contributes to insulin secretion. Insulin promotes processes that help lower blood glucose, including uptake and storage in appropriate tissues.

When blood glucose falls, glucagon helps promote processes that increase glucose availability.

This is a simplified account. The full system includes additional hormones, organs, feedback relationships, and context-dependent responses.

### 12.3 Water and salt balance

The body regulates water and electrolyte balance through coordinated mechanisms involving the kidneys, hormones, nervous-system signals, and thirst.

These processes help maintain conditions necessary for cellular function.

### 12.4 The important distinction

Homeostasis is not proof that every biological process is controlled by one simple negative-feedback loop.

Living systems contain:
- multiple interacting loops;
- feedforward mechanisms;
- thresholds;
- delays;
- nonlinear responses;
- changing setpoints;
- and local as well as whole-organism regulation.

A biological system must be studied at the level appropriate to the claim.

---

## 13. Feedforward control: responding before the error appears

Feedback responds to measured conditions. Feedforward control uses information about an expected disturbance or upcoming demand to act before the resulting error is fully observed.

For example, the body may begin preparing for food intake through sensory and anticipatory processes before nutrients have been absorbed.

An industrial system may adjust a process when it detects a known incoming load rather than waiting for the output to deviate.

### 13.1 Feedforward and feedback together

Feedforward control can respond quickly to predictable disturbances. Feedback can correct for the remaining error and for disturbances that were not predicted.

A combined system may therefore use both:

```
Expected disturbance ---> Feedforward controller ---+
                                                     |
                                                     v
                                                  System ---> Output
                                                     ^          |
                                                     |          v
                                              Feedback controller
                                                     ^
                                                     |
                                                Measurement
```

The diagram is conceptual. Actual architectures vary.

### 13.2 Why feedforward is not feedback

A system that predicts a disturbance and acts before it occurs is not necessarily using feedback from its own output.

The two mechanisms can cooperate, but they are conceptually different.

This distinction matters when we investigate AI. A model may predict a likely future state and choose an action in advance. That is not the same as measuring the result of an action and using that result to correct later behavior.

---

## 14. Adaptation and learning: changing the controller itself

A fixed controller applies a defined control rule. An adaptive system can change some part of its behavior or internal model as conditions change.

In adaptive control, the controller adjusts parameters or estimates of the system in response to observed behavior.

In machine learning, a model may update parameters based on data and an objective function.

In reinforcement learning, an agent interacts with an environment and updates a policy or value estimates using feedback such as rewards, penalties, or other learning signals.

These are related ideas, but they are not identical.

### 14.1 Control versus learning

A controller may regulate a machine without learning. It can use fixed parameters and still maintain the target.

A learning system may update its model without directly controlling a physical process.

A system can combine learning and control, but we must identify which part is learning and which part is acting on the environment.

### 14.2 The feedback signal does not guarantee a good objective

A learning system can optimize the wrong measure.

If the feedback signal does not adequately represent the desired outcome, the system may improve the measured score while failing at the larger task.

This is sometimes described as reward misspecification or objective misspecification.

For example, if a system is rewarded only for the number of tasks completed, it may favor speed over accuracy unless the objective also accounts for correctness.

The measurement used to guide a system must be checked against the actual purpose.

### 14.3 A system can learn the wrong lesson

Feedback may be:
- noisy;
- delayed;
- biased;
- incomplete;
- unrepresentative;
- or incorrectly attributed to an action.

A model may therefore update in a direction that does not improve real-world performance.

The same problem applies to human learning and scientific interpretation.

**Feedback is evidence about consequences, not an automatic guarantee that the interpretation of those consequences is correct.**

---

## 15. Cybernetics: communication and control across systems

Cybernetics is an interdisciplinary field concerned with communication, control, and regulation in animals, machines, and organizations.

It helps us ask how a system uses information about its own behavior and environment to influence what happens next.

The word is associated especially with Norbert Wiener and the development of modern control and communication theory.

Cybernetics encourages us to study:
- circular causal relationships;
- feedback;
- regulation;
- information;
- control;
- and the behavior of systems over time.

### 15.1 Circular causality

In a simple one-way description, A affects B.

In a feedback system, A affects B, and B's resulting state affects the later behavior of A.

This does not mean that cause and effect disappear. It means the causal structure includes a return path across time.

A careful analysis should identify the time sequence and mechanisms rather than using the word *circular* as a substitute for explanation.

### 15.2 Second-order observation

A researcher may also examine the observer, model, or controller that describes the system.

For example:
- a sensor has a limited measurement range;
- an instrument may disturb the object being measured;
- a model uses assumptions that influence its predictions;
- an AI system retrieves some sources and omits others.

The observing system is not automatically outside the system of investigation.

This returns us to Question 4 of the Four-Question Study Method: what am I learning about the Witness through what I am witnessing?

---

## 16. Regulation in ecological systems

Ecological systems contain interactions among organisms, resources, and environmental conditions.

Some of these interactions can produce feedback.

### 16.1 Predator–prey relationships

A simplified predator–prey model can produce coupled changes in predator and prey populations.

More prey may support an increase in predators. Increased predation can then reduce prey abundance. A decline in prey may later reduce predator abundance.

This is a possible feedback relationship, but real ecosystems include many additional factors:
- food availability;
- disease;
- competition;
- habitat;
- migration;
- climate;
- and human influence.

The simplified model is useful for studying certain dynamics. It is not a complete description of an ecosystem.

### 16.2 Plant–environment relationships

Plants affect their surroundings through shading, water use, nutrient cycling, and other processes. Environmental conditions also influence plant growth.

These relationships may create local feedbacks.

For example, vegetation can influence soil conditions and water movement, while those conditions influence later vegetation growth.

The direction and strength of the feedback depend on the ecosystem and the conditions being studied.

### 16.3 The Forest–Mycelium connection

The forest analogy now gains another dimension.

A network of relationships does not merely carry matter, energy, or information. Interactions can change the conditions under which later interactions occur.

A plant changes its local environment. That altered environment affects other organisms. Their responses change the environment again.

This is a feedback-rich system.

However, we must not infer that every ecological relationship is a control loop or that every ecosystem has one central target. Ecosystems are not necessarily organized around a single controller or a single setpoint.

The scientific task is to identify specific mechanisms and measured variables.

---

## 17. Feedback in the Forest–Mycelium knowledge map

We can now apply the investigation to the developing scientific map.

Investigation 015 gave us nodes and relationships.

Investigation 016 examined AI systems that can learn and represent patterns.

Investigation 017 examined the information that moves through connections.

Investigation 018 asks how a system can use information about its own results to revise what it does next.

A scientific knowledge map could use feedback in several ways.

### 17.1 Retrieval feedback

An AI system retrieves documents in response to a question.

A human researcher evaluates whether the documents are relevant and whether they support the question.

That evaluation can be used to improve later retrieval.

The loop is:

```
Question
   |
   v
Retrieval
   |
   v
Candidate sources
   |
   v
Relevance and evidence review
   |
   v
Retrieval adjustment
   |
   +----------> Next retrieval
```

This is a practical feedback loop, provided the review actually influences subsequent retrieval.

### 17.2 Relationship validation

The system proposes a connection between two scientific concepts.

The proposed edge is checked against source evidence, definitions, equations, or experiments.

The result of the check changes the status of the edge:
- accepted within a defined scope;
- rejected;
- revised;
- or left unresolved.

The system can then use the corrected map to guide later exploration.

### 17.3 Error correction

A map may contain:
- a reversed relationship;
- a missing condition;
- a duplicate concept;
- an unsupported causal claim;
- an outdated source;
- or a citation that does not support the attached statement.

A review process can detect these errors and trigger correction.

The correction itself should be traceable. The map should preserve what changed, why it changed, and which evidence justified the revision.

### 17.4 Human review as part of the loop

Human review is not an ornamental step.

A researcher may recognize that:
- two terms are being used differently;
- a mathematical similarity is being mistaken for a physical mechanism;
- an experiment does not support the broad claim attached to it;
- or the model has omitted a crucial limitation.

The system should make it possible for this review to alter the map and the next round of exploration.

### 17.5 A map that can correct itself is not automatically correct

Automated feedback can repeat the same error if its evaluation signal is flawed.

If an AI system judges its own unsupported claim using the same mistaken assumptions that produced the claim, the loop may reinforce the error.

Independent evidence, source traceability, external tests, and human review are therefore important.

**A feedback loop can improve a system only relative to the quality of the information, objective, and evaluation process guiding it.**

---

## 18. The difference between feedback, evidence, and authority

This investigation requires a careful distinction.

Feedback describes a relationship in which information about a system's state or output influences later behavior.

Evidence is information used to support or challenge a claim.

Authority concerns which source, rule, or agent has the right to determine or establish something within a defined context.

These are not synonyms.

A thermostat's feedback signal does not establish the desired temperature as morally or universally authoritative. The setpoint is supplied by the system's design or user.

A scientific instrument reports a measurement. The measurement does not decide what the researcher ought to believe without interpretation, calibration, and evidence standards.

An AI system can use feedback to alter its outputs. That does not give the system independent authority to determine truth.

For the GUA-W comparison, this is especially important. We must not turn a technical description of regulation into a theological conclusion without examining the relevant GUA-W source and the reasoning connecting the two.

A scientific model can sharpen a question. It cannot silently supply the answer to a different kind of question.

---

## 19. What can go wrong in feedback systems?

Feedback introduces opportunities for correction, but it also introduces failure modes.

### 19.1 Sensor failure

A sensor may be inaccurate, damaged, poorly positioned, or unable to measure the variable that matters.

A controller can respond consistently to a false measurement.

### 19.2 Calibration error

A sensor may be functioning but systematically offset.

The controller may maintain the displayed target while the real system remains above or below the intended condition.

### 19.3 Incorrect target

The system may accurately achieve a target that is inappropriate.

A controller can work exactly as designed and still produce an undesirable result if the reference value is wrong.

### 19.4 Poor model

The controller may use an incorrect description of the system's dynamics.

It may then choose actions that have unexpected consequences.

### 19.5 Delay

Old measurements may cause actions that are inappropriate for the current state.

### 19.6 Excessive gain

The controller may overreact and produce overshoot or instability.

### 19.7 Actuator saturation

The controller may request an action beyond what the system can physically provide.

For example, a heater cannot supply unlimited heat. A motor cannot exceed its physical limits.

### 19.8 Unmodeled disturbances

An unexpected change may affect the system in a way the controller was not designed to handle.

### 19.9 Feedback that rewards the wrong behavior

An AI or organizational system may optimize a metric that does not adequately represent the intended outcome.

The system may become better at the measured task while becoming worse at the actual task.

### 19.10 Self-reinforcing error

A system may use its own output as evidence for the correctness of that output.

Without independent checks, errors can become amplified.

These failure modes show why feedback must be designed, measured, and audited.

---

## 20. A practical experiment: building and testing a feedback loop

We can investigate feedback without beginning with a complicated biological or industrial system.

### Experiment A — Manual temperature regulation

**Question:** How does delayed feedback affect the ability to regulate temperature?

**Materials:**
- a container of water;
- a thermometer;
- a safe source of warm water;
- a timer;
- a record sheet.

Use ordinary room-temperature water and add small amounts of warm water under safe conditions. Do not use boiling water or sealed containers.

**Procedure:**

1. Record the initial water temperature.
2. Choose a target temperature within a safe, modest range.
3. Add a small amount of warm water.
4. Wait for the water to mix.
5. Measure and record the new temperature.
6. Repeat small adjustments until the temperature approaches the target.
7. Compare the result when measurements are taken promptly with the result when measurements are delayed.

**Record:**
- target temperature;
- measured temperature;
- size of each adjustment;
- time between adjustment and measurement;
- overshoot;
- and time required to approach the target.

**What to look for:**

- Does a larger adjustment produce a faster response?
- Can repeated adjustments made before the system settles cause overshoot?
- Does waiting for the system to respond improve control?
- How does measurement location affect the reading?

This is a simple demonstration, not a precision control experiment. Mixing, heat loss, thermometer response, and measurement technique all affect the result.

### Experiment B — Simulated proportional control

A spreadsheet or short computer program can simulate a system whose temperature changes in response to heating and environmental heat loss.

A simple discrete model might be:

[
T_{n+1}=T_n+a,u_n-b(T_n-T_{mathrm{room}})
]

where:
- (T_n) is the system temperature at step (n);
- (u_n) is the heating input;
- (a) represents the effect of heating;
- (b) represents heat exchange with the room;
- (T_{mathrm{room}}) is room temperature.

A proportional controller could use:

[
u_n=K_p(T_{mathrm{target}}-T_n)
]

For a realistic simulation, the heating input should be limited to physically meaningful values, and the model parameters should be stated rather than treated as universal constants.

**Test different values of (K_p).**

Observe:
- time to approach the target;
- overshoot;
- steady-state error;
- and whether the output settles or oscillates.

Then introduce a delay between measurement and control action.

This demonstrates how gain and delay can change the behavior of a feedback system.

### Experiment C — Feedback in a knowledge map

Use a small, defined set of scientific claims.

1. Ask an AI system to retrieve sources for a question.
2. Record the sources and the claims each source supports.
3. Have a reviewer classify each source as relevant, partially relevant, or irrelevant.
4. Check whether the source actually supports the attached claim.
5. Use the review to revise the next retrieval.
6. Compare the second retrieval with the first.

Measure:
- relevant sources retrieved;
- unsupported claims;
- missed important sources;
- citation accuracy;
- and reviewer time.

This experiment asks whether feedback improves retrieval and evidence alignment, not whether the AI has achieved complete scientific understanding.

---

## 21. A proposed feedback architecture for the Forest–Mycelium map

The following is a proposed design, not an established result.

### Stage 1 — Define the question

Specify the concept or relationship being investigated.

### Stage 2 — Retrieve

Follow existing, documented connections to locate relevant sources.

### Stage 3 — Represent

Extract claims, definitions, equations, conditions, and source references.

### Stage 4 — Evaluate

Check whether each representation is accurate, relevant, and supported.

### Stage 5 — Compare

Compare the current map with the evidence and the stated research objective.

### Stage 6 — Correct

Revise labels, relationships, confidence, scope, or source links when the evidence justifies a change.

### Stage 7 — Record

Preserve the original record, the revision, the reason for the change, and the evidence used.

### Stage 8 — Explore again

Use the corrected map to guide the next entry point or retrieval step.

The loop can be summarized:

```
Define
  |
  v
Retrieve
  |
  v
Represent
  |
  v
Evaluate
  |
  v
Compare
  |
  v
Correct
  |
  v
Record
  |
  +-------> Explore again
```

The purpose is not to make the map agree with itself. The purpose is to make the map more accountable to evidence.

### 21.1 Proposed map statuses

Each relationship could carry a status such as:

- **Proposed:** generated as a candidate connection.
- **Under review:** evidence is being examined.
- **Supported:** evidence supports the relationship within a stated scope.
- **Qualified:** the relationship is valid only under specified conditions.
- **Disputed:** credible evidence or interpretations conflict.
- **Rejected:** the proposed relationship is not supported.
- **Unresolved:** available evidence is insufficient.

A status should never replace the evidence record.

### 21.2 Measure the quality of the loop

Useful measures include:

- error detection rate;
- false-positive rate;
- false-negative rate;
- citation accuracy;
- time to correction;
- repeatability of review;
- and whether later retrieval improves against an independent evaluation set.

The map should not report only how many connections it has created. It should also report how many have been checked and how many remain uncertain.

---

## 22. Alignment with the previous investigations

| Investigation | Connection to feedback, control, and regulation |
|---|---|
| 001 — Pi and circles | Periodic motion and circular relationships provide mathematical foundations for analyzing oscillation and phase. |
| 002 — Phi and phyllotaxis | Biological growth patterns invite questions about local rules, constraints, and developmental regulation without assuming a single universal controller. |
| 003 — Euler's number | Exponential growth and decay appear in dynamic responses and in mathematical models of system behavior. |
| 004 — Symmetry and invariance | System properties and constraints can influence which responses remain unchanged under specified transformations. |
| 005 — Fractals and self-similarity | Recursive processes can generate patterns across scales; recursion alone should not be confused with feedback. |
| 006 — Fibonacci and Phi | Mathematical relationships can help describe patterns, while mechanisms of growth and regulation require separate evidence. |
| 007 — Mandelbrot set | Iteration demonstrates how repeated application of a rule can produce stable, bounded, or divergent behavior. |
| 008 — Gravity and orbital mechanics | Orbital dynamics provide examples of coupled motion and perturbation; not every physical interaction is a control loop. |
| 009 — Electromagnetism | Circuits provide concrete examples of feedback, amplification, filtering, and control. |
| 010 — Waves, frequency, and resonance | Feedback, phase, gain, and delay are central to oscillation and resonance in many systems. |
| 011 — Conservation laws | Physical constraints help determine what a control action can change and what quantities remain conserved in a defined system. |
| 012 — Thermodynamics and entropy | Regulation requires energy and physical processes; maintaining a local condition does not eliminate thermodynamic constraints. |
| 013 — Statistical mechanics | Fluctuations and probability distributions help describe the behavior of systems whose measured variables vary over time. |
| 014 — Emergence and collective behavior | Local interactions and feedback can contribute to collective patterns, but the mechanism must be established in each system. |
| 015 — Networks, connectivity, and AI | Network structure provides the pathways through which signals and responses can influence connected components. |
| 016 — Artificial intelligence, learning, and representation | Learning systems can update representations or policies using feedback, subject to objective and data limitations. |
| 017 — Information theory and information flow | Feedback depends on information returning from a system's output or state to influence later behavior. |

The sequence now has a clear progression:

- Networks show what is connected.
- AI shows how representations can be learned and processed.
- Information theory studies what can be measured and transmitted.
- Feedback and control study how received information changes subsequent behavior.

The map is no longer only a picture of relationships. It can become a record of how relationships are tested, corrected, and revised.

---

## 23. What this investigation establishes—and what it does not

### Established scientific foundations

The following are established concepts within their respective fields:

- Feedback uses information about a system's state or output to influence subsequent behavior.
- Open-loop and closed-loop control are distinct architectures.
- Negative feedback can oppose deviations from a reference.
- Positive feedback can amplify changes.
- Gain, delay, system dynamics, and actuator limits affect control performance.
- Stability must be evaluated for the complete system, not inferred from the feedback sign alone.
- Biological homeostasis involves multiple interacting regulatory mechanisms.
- Feedforward and feedback are distinct but can operate together.
- Adaptive control and machine learning can change system behavior using information from observed outcomes.

### Proposed Forest–Mycelium applications

The following are research proposals:

- A scientific knowledge map can use review results to improve later retrieval.
- Candidate relationships can be assigned statuses and revised through evidence-based feedback.
- Human review and independent validation can serve as important checks on AI-generated connections.
- The map can record not only what is connected, but also how its representations have been corrected over time.

These proposals require implementation and evaluation.

### What remains unknown

We have not established:

- that one feedback architecture is suitable for every scientific domain;
- that an AI system can independently verify all of its own claims;
- that more feedback always improves accuracy;
- that every network relationship is a feedback loop;
- that every biological or ecological system has one central setpoint;
- or that a growing knowledge map can become complete merely by repeatedly correcting itself.

The next step is to test specific systems with explicit variables, boundaries, mechanisms, and measurements.

---

## 24. Conclusion: the response changes what happens next

Investigation 017 asked how information moves through connections.

Investigation 018 asks what happens when that information returns to influence the system that produced the output.

Feedback gives a system a way to use information about its own behavior. Control theory helps us describe how that information can be converted into action. Regulation examines how those actions influence a variable or process over time.

But feedback is not magic.

A controller can receive a bad measurement. A system can pursue the wrong target. A delayed correction can arrive too late. A strong response can destabilize the system. An AI model can optimize a flawed metric. A self-reinforcing loop can amplify an error.

Therefore, the quality of regulation depends on more than the existence of a feedback path. It depends on the accuracy of measurement, the suitability of the objective, the dynamics of the system, and the evidence used to evaluate the result.

For the Forest–Mycelium map, this gives us a practical next step. We can build a system that retrieves, proposes, checks, corrects, records, and explores again—but each correction must remain traceable to evidence.

The central progression is:

**The connection carries information. The response changes what happens next. Feedback lets the result influence the next response.**

The forest is not understood merely by drawing its connections. We must also investigate how its connected parts affect one another over time.

---

## References and further reading

1. Wiener, N. (1948). *Cybernetics: Or Control and Communication in the Animal and the Machine*. MIT Press.
2. Åström, K. J., & Murray, R. M. (2008). *Feedback Systems: An Introduction for Scientists and Engineers*. Princeton University Press. Freely available at https://fbsbook.org/
3. Ogata, K. (2010). *Modern Control Engineering* (5th ed.). Prentice Hall.
4. Franklin, G. F., Powell, J. D., & Emami-Naeini, A. (2019). *Feedback Control of Dynamic Systems* (8th ed.). Pearson.
5. Åström, K. J., & Hägglund, T. (2006). *Advanced PID Control*. ISA.
6. Cannon, W. B. (1932). *The Wisdom of the Body*. W. W. Norton.
7. Sterling, P., & Eyer, J. (1988). “Allostasis: A New Paradigm to Explain Arousal Pathology.” In S. Fisher & J. Reason (Eds.), *Handbook of Life Stress, Cognition and Health*. John Wiley & Sons.
8. Ashby, W. R. (1956). *An Introduction to Cybernetics*. Chapman & Hall.
9. Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press.
10. Åström, K. J., & Wittenmark, B. (1995). *Adaptive Control* (2nd ed.). Addison-Wesley.
11. Strogatz, S. H. (2015). *Nonlinear Dynamics and Chaos* (2nd ed.). Westview Press.
12. National Research Council (U.S.) (2004). *A Risk-Analysis Framework for the Biological Sciences*. National Academies Press.

---

## Investigation handoff

**Completed:** 017 — Information Theory and Information Flow: Measuring What Moves Through the Connections.

**Completed in this investigation:** 018 — Feedback, Control, and Regulation: How Systems Respond and Change What Happens Next.

**Next investigation:** 019 — Robustness, Resilience, and Adaptation: How Systems Withstand Disturbance and Recover.

**Central question:** What allows a system to continue functioning when conditions change, components fail, or disturbances push it away from its expected state?

**Forest–Mycelium connection:** We have examined what travels through connections and how receiving systems respond through feedback. Now we investigate how systems withstand disturbance, preserve important functions, recover from disruption, and adapt when the conditions themselves change.

**Feedback changes the next response. Resilience determines what can endure when the conditions change.** 🌳
