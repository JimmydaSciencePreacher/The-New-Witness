# Scientific Investigation 004
## Newton's Laws of Motion: Force, Mass, Acceleration, and the Limits of the Model

**Research field:** Classical mechanics, experimental physics, and the history of physical science  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Fourth focused investigation; Newtonian mathematical laws are distinguished from experimental evidence, physical interpretation, reference-frame assumptions, and domains where more complete theories are required.

---

## 1. The question before us

The first three investigations examined mathematical relationships: π, φ, and e. We now move from mathematical constants to a physical theory that describes motion.

**Scientific Investigation 004 asks:**

> **What do Newton's laws of motion actually state, what evidence supports them, and where are their limits?**

We will examine force, mass, acceleration, momentum, and reference frames. We will also ask a question carried forward from Investigation 003:

> **When a scientific law accurately describes what happens, does that law also explain what causes it to happen?**

We must be careful with the word *cause*. Newton's laws provide a mathematical framework relating forces and changes in motion. They do not, by themselves, identify every physical interaction in a particular situation. To use the laws, we must identify the forces acting on the system and justify the model used for each force.

Our governing commitment remains:

**We do not make the evidence fit GUA-W. We use GUA-W to investigate what the evidence actually witnesses.**

## 2. Define the system: what is motion?

Motion is a change in position over time, measured relative to a chosen reference frame.

That last phrase is essential. Position and velocity are not described without reference to a frame of reference.

For one-dimensional motion, average velocity is:

\[
v_{\text{avg}}=\frac{\Delta x}{\Delta t}
\]

Average acceleration is:

\[
a_{\text{avg}}=\frac{\Delta v}{\Delta t}
\]

Instantaneous velocity and acceleration are defined using limits:

\[
v=\frac{dx}{dt},\qquad a=\frac{dv}{dt}
\]

Velocity includes direction; speed is its magnitude. Acceleration describes a change in velocity, which may mean a change in speed, direction, or both.

A car traveling around a curve at constant speed is accelerating because its direction changes. A body at rest in one reference frame may be moving relative to another.

**First boundary:** a statement such as “the object is moving” is incomplete unless the relevant reference frame is understood.

## 3. Newton's First Law: inertia

Newton's First Law is commonly stated:

> An object remains at rest, or continues in uniform motion in a straight line, unless acted upon by a net external force.

In modern notation:

\[
\sum \vec F=0\quad\Longrightarrow\quad\vec v=\text{constant}
\]

The object may be at rest or moving with constant velocity. Zero net force does not mean that no forces act. It means the forces on the chosen object balance in vector sum.

### 3.1 What is inertia?

Inertia is the resistance of matter to a change in its state of motion. Mass is the measure of inertial resistance in Newtonian mechanics.

A passenger in a vehicle feels a forward movement relative to the vehicle when it brakes. The passenger's body tends to maintain its previous motion while the vehicle slows. A seat belt supplies an external force that changes the passenger's motion with the vehicle.

The familiar experience is consistent with inertia, but a proper physical analysis must specify the object, forces, and reference frame.

### 3.2 Why the first law matters

The first law does more than describe an object that is left alone. It identifies a special class of reference frames—**inertial frames**—in which the laws of Newtonian mechanics take their standard form.

An inertial frame is not one that must be absolutely motionless. In Newtonian mechanics, a frame moving at constant velocity in a straight line relative to an inertial frame is also inertial. The transformation between such frames is a Galilean transformation: positions differ by a constant-velocity shift, while Newtonian time is treated as the same for both observers.

A rotating or accelerating frame is generally non-inertial. In such a frame, inertial (often called fictitious) force terms, such as centrifugal or Coriolis terms, may need to be included to use Newton's equations in that frame. These terms account for the acceleration or rotation of the chosen coordinates; they are not additional interactions with another body.

In practice, no laboratory frame is perfectly isolated from all gravitational and rotational effects. A frame fixed to Earth's surface is often an excellent approximation to an inertial frame for ordinary experiments, but corrections can matter in precision work or large-scale motion. [1]

**Important distinction:** the first law identifies the inertial-frame condition; it does not say that every observer in every moving or rotating frame will describe motion identically.

## 4. Newton's Second Law: force and change in momentum

The most general standard form of Newton's Second Law is:

\[
\sum \vec F_{\text{external}}=\frac{d\vec p}{dt}
\]

where momentum is:

\[
\vec p=m\vec v
\]

For a body whose mass is constant:

\[
\sum \vec F=m\vec a
\]

This is the familiar form:

\[
\boxed{\vec F_{\text{net}}=m\vec a}
\]

The force in this equation is the **net external force** on the chosen system, not simply any one force acting on it. The equation is applied to a clearly defined system and reference frame. For a fixed collection of matter in an inertial frame, the total external force equals the time rate of change of that system's total momentum. Internal forces do not appear in the total-system balance, although they can change the motion of parts within the system.

**Variable-mass warning:** writing \(\sum\vec F_{\text{external}}=d(m\vec v)/dt\) for a body whose mass is entering or leaving is not, by itself, a complete open-system equation. Momentum carried across the system boundary must also be accounted for. A rocket, for example, gains thrust because expelled propellant carries momentum away. One safe method is to include the rocket and expelled material in a larger closed system; another is to use an appropriate control-volume momentum balance. Do not expand the derivative and treat \(m\vec a+\dot m\vec v\) as the whole rocket equation while ignoring the velocity of the mass crossing the boundary. [2]

### 4.1 What the equation says

For a fixed mass in an inertial frame:

- greater net force produces greater acceleration;
- for the same net force, a greater mass produces less acceleration;
- acceleration points in the direction of the net force.

The equation is vectorial. Direction matters. In three dimensions it represents three component equations, one for each coordinate axis. A free-body diagram is a bookkeeping tool: isolate the selected body, draw only forces acting on it, choose axes, and sum components.

If several forces act, they must be added as vectors:

\[
\vec F_{\text{net}}=\vec F_1+\vec F_2+\cdots+\vec F_n
\]

A book resting on a table has gravity acting downward and a normal contact force acting upward. If those forces balance, its acceleration is zero. It is not correct to say that no force acts on the book.

### 4.2 Mass is not weight

Mass and weight are related but are not the same physical quantity.

- **Mass** is a scalar measure of inertia in Newtonian mechanics and is measured in kilograms (kg). In the theory, inertial mass quantifies the body's resistance to acceleration under a given net force.
- **Weight** is the gravitational force acting on a body and is measured in newtons (N).

Near Earth's surface, for a body in a region where gravitational acceleration is approximately constant:

\[
W=mg
\]

Here g is the local gravitational acceleration.

An object's mass does not become smaller merely because it is on the Moon. Its weight is smaller there because the local gravitational field is weaker.

### 4.3 Units and dimensional check

In the International System of Units:

\[
1\text{ N}=1\text{ kg}\cdot\text{m}/\text{s}^2
\]

The units in \(F=ma\) therefore agree:

\[
\text{kg}\cdot\frac{\text{m}}{\text{s}^2}=\text{N}
\]

Dimensional consistency is a necessary check on an equation, but it does not by itself prove that the equation correctly describes a physical system. The newton is a derived SI unit, not a separate base unit: one newton is the force that gives a one-kilogram mass an acceleration of one metre per second squared. [3]

## 5. Newton's Third Law: interactions

Newton's Third Law is commonly stated:

> For every action, there is an equal and opposite reaction.

A more precise formulation is:

**When body A exerts a force on body B, body B simultaneously exerts a force of equal magnitude and opposite direction on body A.**

In symbols:

\[
\vec F_{A\to B}=-\vec F_{B\to A}
\]

These two forces act on **different bodies**.

### 5.1 Why the distinction matters

If a person pushes a wall, the person exerts a force on the wall, and the wall exerts an equal and opposite force on the person.

The two forces do not cancel on one object because they act on different objects. To calculate the acceleration of the person, we consider the forces acting on the person. To calculate the wall's motion or deformation, we consider the forces acting on the wall and its support.

This is a frequent source of confusion in elementary mechanics. The force pair is equal and opposite, but the resulting accelerations need not be equal: the two bodies can have different masses and different additional forces.

**Scope qualification:** the simple equal-and-opposite pair statement is the Newtonian interaction rule for the forces being modeled. In electromagnetic systems, momentum can also be stored and transported by fields. If a particle-only description appears not to balance momentum instantaneously, the field momentum must be included in the complete accounting. The third law should not be used as a substitute for defining the system and tracking all relevant momentum. [4]

### 5.2 Walking

When a person walks, the foot pushes backward against the ground. The ground exerts a forward frictional force on the foot. That external force helps accelerate the person forward.

The ground's reaction is not a mysterious extra force. It is the other member of an interaction pair.

The details depend on contact, friction, and the motion of the foot relative to the ground.

### 5.3 The third law and momentum

For an isolated system in which the relevant internal forces occur in equal-and-opposite pairs, internal forces cancel in the total momentum balance. If the net external force is zero, total momentum is conserved.

\[
\frac{d\vec P_{\text{system}}}{dt}=0
\]

and therefore:

\[
\vec P_{\text{system}}=\text{constant}
\]

This is a central connection between Newtonian mechanics and conservation of momentum.

For systems involving fields, radiation, or more advanced interactions, a complete momentum account may need to include momentum carried by the fields or radiation. One must define the system carefully.

## 6. A worked example: a box pushed across a floor

Suppose a box of mass \(m=10\,\text{kg}\) is pushed horizontally with a force of 50 N. Suppose kinetic friction has magnitude 20 N, and the floor is level.

The horizontal net force is:

\[
F_{\text{net}}=50\,\text{N}-20\,\text{N}=30\,\text{N}
\]

Using the constant-mass form of the second law:

\[
a=\frac{F_{\text{net}}}{m}
=\frac{30\,\text{N}}{10\,\text{kg}}
=3\,\text{m}/\text{s}^2
\]

The box's acceleration is 3 m/s² in the direction of the push.

Vertically, if the box has no vertical acceleration, the upward normal force balances its weight:

\[
N-mg=0
\]

This example assumes the box is already sliding, so the stated 20 N is kinetic friction; the applied push and kinetic-friction magnitude remain constant over the interval considered; the floor is level; and the mass is constant. The vertical acceleration is zero, so the normal force balances the weight: \(N=mg\). If the box were initially at rest, we would first need to determine whether the applied force exceeds the maximum available static friction. Static friction adjusts up to a limiting value; it is not automatically equal to \(\mu_s N\) in every situation. Kinetic friction is commonly approximated by \(f_k=\mu_k N\), but this is an empirical model with a limited range of applicability. Friction and drag depend on the contact materials, surface condition, speed, and surrounding medium. [5]

The calculation demonstrates how the law is applied once the forces and assumptions are specified. It does not independently establish that the assumed friction value is correct. The 20 N value is stipulated for this worked example, not reported as a measurement.

## 7. How are Newton's laws tested?

Newton's laws are not accepted merely because the equations are elegant. Their usefulness rests on a long history of observation, experiment, measurement, and successful prediction.

A controlled test should make the physical assumptions visible.

### 7.1 A force-and-acceleration test

A basic investigation could use a low-friction cart, a track, a force sensor, and a motion detector.

A careful procedure would:

1. Define the cart as the system.
2. Measure its mass.
3. Measure the net horizontal force, accounting for relevant friction and other forces.
4. Record its motion and determine acceleration from position-time or velocity-time data.
5. Repeat for different net forces while keeping mass approximately constant.
6. Repeat with different masses while controlling the net force.
7. Compare measured acceleration with the prediction \(a=F_{\text{net}}/m\).
8. Report calibration, uncertainty, residuals, and any systematic deviations.

A straight-line relationship between net force and acceleration, for fixed mass, supports the model over the tested range. A complementary test holds net force approximately constant and varies the system mass; the predicted acceleration is inversely proportional to mass. A credible report should show the raw force and motion data, calibration checks, the method used to estimate acceleration, uncertainty bars, residuals, repeat trials, and any deviations from the ideal model. A student-lab protocol using carts, added masses, and a pulley provides one practical example of this kind of test. [6]

A published textbook's summary of experiments is secondary evidence; it is not a substitute for the raw dataset of a particular experiment. This investigation describes a reproducible experimental design but does not claim to have conducted it or to possess original measurements. The evidence for Newtonian mechanics is cumulative: repeated controlled tests and the successful prediction of many independent phenomena, not one demonstration alone. [7]

### 7.3 A worked uncertainty example (hypothetical)

Suppose a cart's measured net force is \(F=1.20\pm0.02\,\text{N}\) and its measured mass is \(m=0.500\pm0.001\,\text{kg}\), where the stated uncertainties are independent standard uncertainties. The predicted acceleration is:

\[
a=\frac{F}{m}=\frac{1.20}{0.500}=2.40\,\text{m/s}^2.
\]

For independent uncertainties, first-order propagation for \(a=F/m\) gives:

\[
\frac{u(a)}{a}=\sqrt{\left(\frac{u(F)}{F}\right)^2+\left(\frac{u(m)}{m}\right)^2}.
\]

Substitution gives \(u(a)\approx0.041\,\text{m/s}^2\), so the calculated prediction is approximately \(2.40\pm0.04\,\text{m/s}^2\) (standard uncertainty). This is an illustration of uncertainty propagation, not experimental data collected for this investigation. A real comparison must also include uncertainty in the measured acceleration and account for correlations and systematic effects where relevant.

### 7.2 What would challenge the model?

Potential challenges include:

- unmeasured friction or air resistance;
- inaccurate force or mass measurements;
- a non-inertial reference frame;
- a system boundary that omits relevant momentum or forces;
- changes in mass;
- speeds or scales where Newtonian mechanics is no longer sufficiently accurate.

A disagreement between prediction and measurement should first prompt examination of the setup and assumptions. It must not automatically be dismissed as experimental error, nor automatically treated as a failure of the law.

## 8. Where Newtonian mechanics works—and where it has limits

Newtonian mechanics is extraordinarily successful for many everyday motions and engineering applications. Its domain is not unlimited.

### 8.1 Ordinary speeds and scales

For objects moving much more slowly than the speed of light, and in many macroscopic settings where quantum effects are negligible, Newtonian mechanics provides highly accurate predictions.

Examples include:

- vehicles and ordinary machinery;
- many construction and engineering problems;
- projectiles over suitable ranges;
- many planetary calculations when the required precision and conditions permit;
- laboratory carts and pendulums.

Even within these areas, the model's assumptions must be checked.

### 8.2 High speeds: special relativity

When speeds become a substantial fraction of the speed of light, Newtonian momentum and kinetic-energy formulas cease to provide the full description.

Special relativity uses:

\[
\vec p=\gamma m\vec v
\]

where:

\[
\gamma=\frac{1}{\sqrt{1-v^2/c^2}}
\]

Here c is the speed of light in vacuum.

At speeds much smaller than \(c\), \(\gamma\) is close to 1, and Newtonian momentum is recovered as an approximation. At relativistic speeds, the corrections matter. There is no single sharp speed at which Newtonian mechanics suddenly stops working: the required precision determines when relativistic corrections become significant. [8]

This does not make Newtonian mechanics useless. It identifies the domain in which it is an approximation to a more general theory.

### 8.3 Strong gravity and spacetime: general relativity

Newton's law of universal gravitation is a separate force model from Newton's three laws of motion. General relativity provides a more complete theory of gravitation, describing gravity through spacetime geometry rather than as a Newtonian force acting instantaneously at a distance.

For weak gravitational fields and slow-moving bodies, Newtonian gravity is often an excellent approximation. In strong gravitational fields, or when precision is high enough to resolve relativistic corrections, general relativity is required. This limitation primarily concerns the Newtonian model of gravity and the spacetime framework; it should not be carelessly described as a failure of the three motion laws in every local, nongravitational calculation. [9]

Newton's laws of motion should not be confused with Newton's separate law of universal gravitation. They are historically and conceptually related parts of classical mechanics, but they are distinct statements.

### 8.4 Very small scales: quantum mechanics

At atomic and subatomic scales, classical trajectories and Newtonian descriptions do not provide the full account of observed behavior. Quantum mechanics is required for phenomena such as atomic energy levels, quantized angular momentum, and quantum measurement outcomes.

Classical mechanics can emerge as an effective approximation in appropriate regimes, but macroscopic size alone is not a complete explanation of classical behavior. The relevant quantum state, interactions, environmental decoherence, and measurement resolution matter. The quantum theory is not simply Newton's laws applied to tiny objects. [10]

### 8.5 Non-inertial frames

In an accelerating or rotating reference frame, Newton's laws require additional inertial or fictitious-force terms if we want to use that frame's coordinates in a Newtonian calculation.

Examples include centrifugal and Coriolis terms in rotating-frame descriptions.

These terms are not evidence that the observer's frame is inertial. They account mathematically for the frame's acceleration or rotation.

**Boundary finding:** Newtonian mechanics is a powerful physical model with a well-established domain. Its limits are not defects to hide; they are part of an accurate statement of what the theory can and cannot describe.

## 9. Do the laws describe motion, explain motion, or both?

This question requires careful language.

Newton's laws provide a quantitative relationship among force, mass, momentum, and acceleration. When the forces on a system are identified and measured or modeled, the laws allow predictions about changes in motion.

But the equation \(\vec F_{\text{net}}=m\vec a\) does not tell us, by itself, which forces are present.

For example:

- Gravity requires a model of gravitational interaction.
- Contact forces require an account of how objects interact at their surfaces.
- Friction requires a model or measurement appropriate to the materials and conditions.
- Electromagnetic forces require their own physical laws and field descriptions.

Newton's second law relates net force to acceleration. It is not a complete catalog of every force in nature.

This distinction parallels the conclusion of Investigation 003:

**A mathematical relationship can describe and predict a measured regularity without, by itself, providing the complete mechanism behind every interaction in the system.**

At the same time, it would be too weak to say Newton's laws are merely curve-fitting descriptions. They form a coherent dynamical framework that unifies many observations and supports new predictions. The proper conclusion is neither “the equation explains everything” nor “the equation explains nothing.”

## 10. GUA-W application: system, reference, and interaction

GUA-W is applied as an investigative architecture. It does not replace mechanics, experimental design, or the need to identify actual forces.

| GUA-W element | Application to Newtonian mechanics |
|---|---|
| **System** | The defined body or collection of bodies whose motion is being examined. |
| **Boundary** | Which objects and interactions are included in the system; whether external forces or momentum flows cross the boundary. |
| **Reference** | The chosen reference frame, with special attention to whether it is inertial. |
| **Variables** | Position, time, velocity, acceleration, mass, momentum, and force. |
| **Relationship** | Net external force relates to rate of change of momentum; for constant mass, net force equals mass times acceleration. |
| **Interactions** | Forces between bodies, described as interaction pairs under the third law in the Newtonian framework. |
| **Response or behavior** | Changes in velocity, including changes in speed or direction. |
| **Observable outcome** | Measured trajectories, accelerations, forces, and momentum changes. |
| **Test** | Controlled force-and-motion experiments, uncertainty analysis, prediction, and comparison with alternative theories where needed. |

In this study, **alignment** means the relationship of a defined body's measured motion to the predictions made from the net forces in a specified inertial frame and under stated model assumptions.

It does not mean that all physical systems share one mechanism, nor that the word *alignment* is itself a physical force.

## 11. What has this investigation actually established?

### Established within Newtonian mechanics

- Motion must be described relative to a reference frame.
- Newton's first law identifies inertial frames and describes motion when net force is zero.
- For a fixed system in an inertial frame, Newton's second law relates net external force to the rate of change of total momentum.
- For constant mass, the second law takes the familiar form \(\vec F_{\text{net}}=m\vec a\).
- Open systems with mass crossing their boundary require momentum-flux terms; the simple body equation must not be applied to variable-mass systems without that accounting.
- Newton's third law describes equal-and-opposite interaction forces acting on different bodies.
- Mass and weight are distinct quantities.
- Momentum conservation follows for an isolated system under the appropriate momentum balance.

### Supported by experiment and application

- Newtonian mechanics accurately predicts a wide range of macroscopic motion under ordinary conditions.
- Controlled experiments can test the relationship between net force, mass, and acceleration.
- The theory supports practical predictions in engineering, transport, machinery, and many astronomical settings.

### Supported interpretations, with qualifications

- Newton's laws provide a unified dynamical framework for relating forces and changes in motion.
- Their success within a defined domain supports their use as an effective physical theory in that domain.
- Relativistic and quantum theories show that Newtonian mechanics is not the final description for every speed, gravitational condition, or physical scale.

### Open questions

- How should a particular real system's forces be modeled and measured?
- What reference-frame corrections are required?
- How much precision is needed before relativistic or other corrections matter?
- How should a system boundary be chosen when fields, radiation, or exchanged matter carry momentum?
- How do classical descriptions emerge from deeper physical theories in their appropriate limits?

### Unsupported claims from this investigation alone

- That Newton's laws apply without qualification to every physical scale and speed.
- That \(F=ma\) identifies the origin of every force.
- That action and reaction cancel on the same body.
- That mass and weight are interchangeable.
- That an object's motion can be described fully without specifying a reference frame.
- That the mathematical success of Newtonian mechanics, by itself, proves a theological or metaphysical conclusion.
- That the limits of Newtonian mechanics make it useless or wholly false.

## 12. Applying the New Witness Questions

The New Witness questions must be answered directly and in the context of the investigation.

### 12.1 What system or subject is being examined?

The primary subject is Newtonian mechanics: the mathematical laws relating motion, force, mass, acceleration, and momentum.

The experimental system may be a cart on a track, a falling body, a vehicle, or another defined physical body. Each specific case requires its own system boundary and force analysis.

### 12.2 What is the reference?

The reference includes:

- the selected coordinate system and reference frame;
- whether that frame is inertial for the required accuracy;
- the defined system and its boundary;
- the relevant force models and initial conditions;
- the measurement standards for mass, time, distance, and force.

Without a reference frame, claims about velocity and acceleration are incomplete. Without a system boundary, the net force and momentum balance may be incomplete.

### 12.3 What relationship is described?

The general second-law relationship is:

\[
\sum\vec F_{\text{external}}=\frac{d\vec p}{dt}
\]

For constant mass:

\[
\sum\vec F_{\text{external}}=m\vec a
\]

The first law describes constant velocity when the net force is zero in an inertial frame. The third law relates the forces two bodies exert on one another.

### 12.4 What response or behavior is witnessed?

The measurable response is a change—or lack of change—in velocity.

When net force is zero in an inertial frame, velocity remains constant. When a net force acts on a constant-mass body, acceleration occurs in the direction of that net force. Interacting bodies exert equal-and-opposite forces on one another in the Newtonian description.

### 12.5 What outcome is reported?

The theoretical outcome is a coherent set of laws that predicts motion from specified forces, masses, initial conditions, and reference frames.

The experimental outcome, in any particular test, is the measured agreement or disagreement between predicted and observed motion, with uncertainty reported.

This investigation does not claim to have conducted a new cart experiment or collected original motion data. The worked box example is a calculation from stated assumptions, not a report of an experiment.

### 12.6 What supports the conclusion?

The laws are supported by the history of mechanics, repeated experimental tests, and their successful use in predicting motion in the classical domain.

Appropriate sources include Newton's *Principia* as a historical primary source and modern university physics texts for current formulations, experiments, units, and domain limitations.

A specific experimental claim should be supported by its actual apparatus, measurement record, uncertainty analysis, and reproducible procedure—not merely by citing the equation.

### 12.7 What challenges the conclusion, and what alternatives must be considered?

The application of Newtonian mechanics can be challenged by:

- unmeasured or incorrectly modeled forces;
- errors in mass, force, time, or position measurements;
- non-inertial reference frames;
- an incomplete system boundary;
- variable mass or momentum flow;
- relativistic speeds or strong gravitational fields;
- quantum-scale behavior.

Alternative theories are not interchangeable explanations for every ordinary event. Relativity and quantum mechanics become necessary where their respective conditions matter. Newtonian mechanics remains an effective approximation in its domain.

### 12.8 What remains unknown or unestablished?

This investigation does not establish:

- the detailed force law for every interaction in nature;
- that Newtonian mechanics is universally exact;
- the ultimate origin of physical laws;
- why the universe is mathematically describable;
- a theological conclusion from the success of classical mechanics alone.

Those questions require additional physical, mathematical, historical, philosophical, or theological investigation.

### 12.9 Witness finding

**The mathematical witness is precise within the theory:** Newton's laws relate net force, momentum, mass, and motion in inertial frames.

**The experimental witness is extensive but domain-limited:** Newtonian mechanics successfully predicts a wide range of ordinary macroscopic motion, while more complete theories are required in relativistic, strong-gravity, and quantum regimes.

**The force model must be identified separately:** the second law relates net force to change in momentum; it does not itself identify every force acting in a particular system.

**The interpretive boundary must be preserved:** predictive success is strong evidence for a theory's usefulness within its domain, but it does not establish universal scope or answer every question about the ultimate origin of physical law.

## 13. Conclusion

Newton's laws changed the study of motion by providing a coherent mathematical framework for relating force and motion. They allow measured quantities and defined interactions to be used in precise predictions.

But the laws must be applied with care:

- motion is relative to a reference frame;
- the first law identifies inertial frames;
- the second law uses the net external force and, in its general form, change in momentum;
- the familiar \(F=ma\) form assumes constant mass;
- the third-law forces act on different bodies;
- mass is not weight;
- system boundaries and force models matter;
- the theory has limits at relativistic speeds, in strong gravitational settings, and at quantum scales.

We can now answer the question carried forward:

**Newton's laws do more than describe a curve after the fact. They provide a powerful, experimentally supported framework for predicting how motion changes when forces act. But they do not, by themselves, identify every physical interaction or establish the ultimate reason that nature follows mathematical laws.**

The New Witness requires us to distinguish the governing mathematical relationship, the physical interactions, the measured response, the theory's domain, and what remains unknown.

**What we have witnessed is the remarkable predictive success of Newtonian mechanics within its domain—not a claim that the model is unlimited, nor that the equations alone explain every cause of motion.**

### Next investigation

A natural next step is to examine the interaction most familiar in everyday motion and central to Newton's own mechanics:

> **Scientific Investigation 005 — Universal Gravitation: What Does the Law of Gravity Describe, What Does It Predict, and How Did the Model Change?**

We will examine Newton's law of universal gravitation, orbital motion, the evidence for gravitational attraction, and the distinction between Newton's gravitational model and Einstein's general relativity.

The central question will be:

**When we say gravity governs the motion of bodies, what exactly does the evidence establish about the relationship—and what remains unexplained by the model?**

---



---

## 14. Connections across the investigation sequence

Investigation 004 marks a transition in the map: the first three investigations developed mathematical relationships, while this investigation examines a physical framework that uses mathematical laws to predict motion. The connections below identify what later work can inherit without treating distinct theories or mechanisms as interchangeable.

### 14.1 Connection to Investigation 003: differential equations and physical change

[Investigation 003 — Euler's Number, Continuous Growth, and Decay](INVESTIGATION-003-EULERS-NUMBER-CONTINUOUS-GROWTH-AND-DECAY.md) examined how a differential equation can describe continuous change. Its central example was a quantity whose rate of change is proportional to its current value.

Newton's second law also becomes a differential equation when a force model is specified. For a constant-mass body:

\[
\vec F_{\text{net}}=m\frac{d\vec v}{dt}
\]

If the net force is known as a function of position, velocity, and time, this relationship can be used with initial conditions to predict motion. The mathematics of differential equations is shared, but the physical models are different: exponential growth is not a law of motion, and Newton's second law does not imply exponential behavior in every system.

This connection carries forward the methodological lesson from Investigation 003: state the governing equation, specify the model and initial conditions, and distinguish a mathematical solution from evidence that the chosen physical model applies.

### 14.2 Connection to Investigation 005: universal gravitation

[Investigation 005 — Universal Gravitation and the Limits of the Newtonian Model](INVESTIGATION-005-UNIVERSAL-GRAVITATION-AND-LIMITS-OF-NEWTONIAN-MODEL.md) examines a specific force law: Newton's description of gravitational attraction between masses.

Investigation 004 supplies the dynamical framework that turns a specified gravitational force into a prediction about acceleration and motion. Investigation 005 supplies the gravitational interaction model. These are related but distinct contributions:

- Newton's second law relates net force to change in momentum.
- Newton's law of universal gravitation models the gravitational force between masses.
- Combining the two, with suitable assumptions and initial conditions, allows predictions of falling bodies and orbital motion.

The distinction matters: Newton's laws of motion do not themselves state the inverse-square law of gravitation. That force law requires its own mathematical statement and empirical support.

### 14.3 Connection to Investigation 010: electromagnetic forces

[Investigation 010 — Electromagnetism](INVESTIGATION-010-ELECTROMAGNETISM.md) examines electric charge, fields, currents, and electromagnetic interactions.

For a charged particle in specified electromagnetic fields, the Lorentz force provides a force model. In the non-relativistic particle description, that force can be used with Newton's second law to calculate acceleration. The particle's motion is not determined by Newton's second law alone; the electromagnetic fields and their sources must also be described.

For a complete system involving electromagnetic fields, momentum carried by the fields may also need to be included in the momentum accounting. This is consistent with the system-boundary caution in Section 5.3.

### 14.4 Connection to Investigation 011: oscillations and waves

[Investigation 011 — Waves, Frequency, and Resonance](INVESTIGATION-011-WAVES-FREQUENCY-AND-RESONANCE.md) studies repeating disturbances and the conditions under which systems respond strongly.

Newtonian mechanics provides the motion framework for many mechanical oscillators. For example, an ideal mass attached to a spring can be modeled by Hooke's law together with Newton's second law, producing a differential equation for oscillatory motion. That model requires assumptions about the spring, damping, and applied forces. Not all waves are mechanical, and electromagnetic waves require the field equations developed in electromagnetism rather than a mechanical medium.

The connection therefore identifies a shared role for dynamics while preserving the different physical mechanisms behind mechanical and electromagnetic waves.

### 14.5 What Investigation 004 contributes to the map

This investigation contributes:

1. the role of inertial reference frames in Newtonian mechanics;
2. the distinction between net external force and individual forces;
3. the momentum form of the second law and its constant-mass form;
4. the fact that third-law interaction forces act on different bodies;
5. the importance of defining system boundaries when accounting for momentum;
6. an experimentally testable framework for predicting motion within a stated domain;
7. the distinction between a dynamical law and the separate force models used with it.

Future investigations should identify whether they are reusing a law of motion, a force law, a mathematical method, an empirical result, or a model assumption. Those contributions have different roles and evidential status.

**Continuity rule:** every piece of the map must retain its own meaning while strengthening the whole. A connection is useful when the relationship is explicit, its assumptions are visible, and the evidence for each part remains traceable.

## References and further reading

1. OpenStax, *University Physics Volume 1*, §5.2, “Newton's First Law” (inertial frames, uniform relative motion, and the practical approximation of Earth-fixed frames). https://openstax.org/books/university-physics-volume-1/pages/5-2-newtons-first-law
2. University of Illinois Urbana-Champaign, “Kinetics of Point Masses,” discussion of momentum form and the warning that variable-mass problems require momentum-flow accounting. https://mechref.engr.illinois.edu/dyn/rep.html
3. National Institute of Standards and Technology (NIST), *The International System of Units (SI)*, including the SI base units and derived units. https://www.nist.gov/pml/special-publication-330
4. OpenStax, *University Physics Volume 1*, §5.5, “Newton's Third Law,” and §9.3, “Conservation of Linear Momentum” (interaction pairs, system boundaries, and momentum conservation). https://openstax.org/books/university-physics-volume-1/pages/5-5-newtons-third-law ; https://openstax.org/books/university-physics-volume-1/pages/9-3-conservation-of-linear-momentum
5. OpenStax, *University Physics Volume 1*, §6.2, “Friction” (static and kinetic friction as empirical models and their conditions). https://openstax.org/books/university-physics-volume-1/pages/6-2-friction
6. OpenStax, AP Physics Lab Manual, “Activity 2: Effect of Force on Different Masses” (cart, pulley, and added-mass investigation). https://assets.openstax.org/oscms-prodcms/media/documents/TEACHER_-_AP_Physics_Lab_Manual_Full.pdf
7. OpenStax, *University Physics Volume 1*, §5.3, “Newton's Second Law” (experimental basis for force-acceleration and inverse-mass relationships). https://openstax.org/books/university-physics-volume-1/pages/5-3-newtons-second-law
8. OpenStax, *Physics*, §10.2, “Consequences of Special Relativity” (relativistic momentum and its low-speed classical limit). https://openstax.org/books/physics/pages/10-2-consequences-of-special-relativity
9. OpenStax, *College Physics 2e*, §28 summary (general relativity and the low-velocity, weak-gravity limit of classical physics). https://openstax.org/books/college-physics-2e/pages/28-section-summary
10. OpenStax, *College Physics 2e*, §29 introduction to quantum physics (quantum domain and the correspondence principle). https://openstax.org/books/college-physics-2e/pages/29-introduction-to-quantum-physics
11. Newton, Isaac. *Philosophiæ Naturalis Principia Mathematica* (1687). Historical primary source for the formulation of classical mechanics.

These references support the mathematical formulations, physical models, experimental methods, and domain qualifications discussed here. The lab manual is a proposed procedure, not evidence that this investigation performed the experiment. Any claim about a particular measured result should identify the actual dataset, apparatus, uncertainty, and experimental conditions.
