# Scientific Investigation 020
## Systems Theory, Feedback, and Emergence: How Do Interacting Parts Produce Behavior That Cannot Be Understood by Examining Each Part Alone?

**Research field:** Systems science, control theory, dynamical systems, network science, nonlinear mathematics, biology, ecology, engineering, and information theory  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** RELATIONSHIPS  
**Status:** Twentieth investigation by writing order; follows Investigation 019 by moving from the detection of individual signals and patterns to the study of interacting components, feedback, system behavior, and emergent properties.

---

## 1. Why this is the next piece

Investigation 018 examined probability, statistics, and information: how we move from mathematical possibilities to observations and evidence.

Investigation 019 examined signal detection: how we distinguish a meaningful signal from noise, interference, artifacts, and mistaken interpretations.

Now a new question emerges:

**What happens when the things we measure begin interacting with one another?**

A component may have identifiable properties when studied independently. But when that component becomes part of a larger system, its behavior can depend on its relationships with other components.

A thermostat is not merely a temperature sensor. It is part of a system involving a measured temperature, a target temperature, a controller, a heating or cooling mechanism, and the environment.

A cell is not merely a collection of molecules. Its behavior depends on chemical reactions, membranes, transport, energy, regulation, and communication.

An ecosystem is not merely a list of organisms. Its behavior depends on feeding relationships, competition, environmental conditions, reproduction, migration, and resource availability.

A network is not merely a collection of nodes. Its behavior depends on the connections among those nodes and on what moves through those connections.

This investigation examines the progression:

\[
\text{Components}
\rightarrow
\text{Relationships}
\rightarrow
\text{Interactions}
\rightarrow
\text{Feedback}
\rightarrow
\text{System behavior}
\rightarrow
\text{Emergent patterns}.
\]

Each arrow represents a claim that must be examined. Not every collection of components forms a coherent system, and not every observed system-level pattern has been explained merely by naming its parts.

Our controlling question:

**Can the behavior of the whole reveal relationships among its parts that would remain invisible if we studied each part separately?**

The governing discipline remains:

**Do not confuse a description of the parts with an explanation of the behavior of the system.**

## 2. What is a system?

A system is a collection of components and relationships organized or connected in such a way that they can be studied together as a defined unit.

The definition contains two important elements:

1. Components.
2. Relationships among components.

A system may have:
- physical components;
- chemical components;
- biological components;
- information-processing components;
- mathematical variables;
- people or organizations;
- energy and material flows;
- boundaries separating the system from its surroundings.

Examples include:
- a planetary system;
- a cell;
- a human circulatory system;
- a computer;
- a power grid;
- a transportation network;
- an ecosystem;
- a weather system;
- a manufacturing process.

### 2.1 A system is defined by a boundary

Before studying a system, we must decide what belongs inside it and what belongs outside it.

This is called defining the system boundary.

Consider a house with a heating system.

If the system boundary includes only the thermostat, we omit the furnace, air circulation, insulation, and outdoor temperature.

If the boundary includes the house and its heating equipment, we can study the interaction between heating, heat loss, and temperature.

If we expand the boundary further, we might include the electrical grid, fuel supply, weather, and occupants.

The appropriate boundary depends on the question.

A boundary is a modeling decision. It does not mean that the real-world system is completely isolated from everything outside it.

### 2.2 Open, closed, and isolated systems

In thermodynamics, these terms have specific meanings.

**Open system:** Exchanges both matter and energy with its surroundings.

Example: a living organism exchanging gases, water, nutrients, and heat.

**Closed system:** Exchanges energy but not matter with its surroundings, under the idealized definition.

**Isolated system:** Exchanges neither matter nor energy with its surroundings.

A perfectly isolated system is an idealization. Real systems may only approximate it over a particular time interval and to a specified degree.

These distinctions matter because interactions with the environment can determine system behavior.

## 3. Inputs, outputs, states, and internal variables

A useful way to describe a system is to identify its inputs, outputs, and internal state.

**Inputs:** Quantities entering or influencing the system.

**Outputs:** Quantities leaving the system or observable at its boundary.

**State variables:** Quantities that describe the system's condition at a particular time.

**Internal variables:** Quantities used to describe processes occurring within the system.

For example, consider a water tank.

- Input: water entering the tank.
- Output: water leaving through a drain.
- State: water level or water volume.
- Internal relationship: the difference between inflow and outflow determines how the stored water changes.

A simple model is:

\[
\frac{dV}{dt}=Q_{in}-Q_{out},
\]

where:
- V is the water volume;
- Q_in is the inflow rate;
- Q_out is the outflow rate.

If inflow exceeds outflow, volume increases.

If outflow exceeds inflow, volume decreases.

If the rates are equal, volume remains constant, assuming no other relevant flows.

This is a system-level description derived from the relationships among its components.

### 3.1 State is not the same as output

Two systems can produce the same output at one moment while having different internal states.

For example, two water tanks may have the same outflow rate but different water volumes.

Their future behavior may differ if their configurations or operating conditions differ.

This distinction is central to dynamical systems and control theory.

## 4. What is feedback?

Feedback occurs when some portion of a system's output is returned as an input that influences subsequent system behavior.

The basic structure is:

\[
\text{Input}
\rightarrow
\text{System}
\rightarrow
\text{Output}
\rightarrow
\text{Feedback}
\rightarrow
\text{System}.
\]

Feedback creates a relationship between what a system does and what happens next.

The output becomes part of the conditions influencing future output.

This is one of the most important concepts in systems science.

### 4.1 Open-loop control

An open-loop controller operates without using measured output to correct its action.

Example: a heater runs for a preset amount of time without measuring room temperature.

The controller does not adjust its operation based on whether the room has reached the desired temperature.

### 4.2 Closed-loop control

A closed-loop controller measures the output and uses that measurement to influence future action.

Example: a thermostat measures room temperature and switches heating on or off according to the difference between measured and desired temperature.

The system responds to the result of its own operation.

This is feedback.

## 5. Negative feedback: reducing deviations

Negative feedback acts in a direction that tends to oppose a deviation from a reference condition.

Suppose a room has a desired temperature of 21°C.

If the measured temperature falls below the target, the heating system activates.

As the room warms, the difference between measured temperature and target temperature decreases.

The control system reduces its heating action when the target is approached.

This is a simplified example of negative feedback.

The key principle:

**Negative feedback tends to counteract deviations under the appropriate operating conditions.**

### 5.1 A mathematical example

Let:
- r be the reference value;
- y be the measured output;
- e be the error.

Then:

\[
e=r-y.
\]

A simple proportional controller uses:

\[
u=K_pe,
\]

where:
- u is the control action;
- K_p is the proportional gain.

If the output is below the reference, the error is positive and the controller increases the action, assuming the chosen sign convention and plant configuration.

The physical system then responds to that action.

### 5.2 Negative feedback is not automatically stable

This is an important correction to a common oversimplification.

Negative feedback does not guarantee stability.

Excessive gain, time delays, inertia, resonance, or an inappropriate controller can cause oscillation or instability.

A system may repeatedly overshoot its target instead of settling toward it.

The direction of feedback alone does not establish the behavior of the complete system.

We must analyze the dynamics.

## 6. Positive feedback: amplifying deviations

Positive feedback occurs when a change in a system produces effects that reinforce that change.

A simplified chain is:

\[
\text{Change}
\rightarrow
\text{Response}
\rightarrow
\text{Further change}.
\]

Examples include:

**Microphone feedback:** Sound from a loudspeaker re-enters a microphone, is amplified, and returns to the loudspeaker. Under suitable conditions, the sound grows into a loud oscillation.

**Population growth:** If population increases while resources remain sufficiently available, more individuals may reproduce, producing further population growth.

**Melting ice and albedo:** Reduced ice cover can expose darker surfaces that absorb more solar energy, contributing to additional warming and further ice loss. This is a positive feedback mechanism, although the complete climate system contains many other feedbacks.

**Blood clotting:** Activated components of the clotting cascade can activate additional components, amplifying the response.

### 6.1 Positive does not mean beneficial

In control theory, positive describes the reinforcing direction of a feedback relationship.

It does not mean good, desirable, or morally positive.

Positive feedback can:
- amplify a useful response;
- create instability;
- accelerate a transition;
- produce runaway behavior;
- contribute to a controlled biological process.

The consequences depend on the system.

### 6.2 Feedback loops can interact

Real systems often contain several feedback loops operating at once.

A climate system, for example, includes feedbacks involving:
- water vapor;
- clouds;
- ice and snow;
- vegetation;
- oceans;
- atmospheric circulation.

Some feedbacks amplify an initial change. Others oppose it.

The total behavior depends on their combined strengths, time scales, and interactions.

We must not isolate one feedback and pretend it describes the entire system.

## 7. Feedback, time delays, and oscillation

Feedback systems do not necessarily respond instantly.

A delay occurs when an action takes time to produce an observable effect.

Examples:
- a heating system takes time to warm a room;
- an organism takes time to respond to a change in its environment;
- a supply chain takes time to adjust production;
- a population takes time to respond to changes in food availability.

Delays can produce oscillations.

### 7.1 A simple conceptual example

Imagine a thermostat that turns heating on when temperature drops below a target and off when it rises above it.

If the room and heating system respond slowly, the temperature may continue rising after the heater switches off.

The system overshoots.

It may then cool below the target before heating switches on again.

The result is repeated cycling.

### 7.2 Oscillation is not necessarily instability

A system can exhibit stable periodic oscillation.

A system can also exhibit oscillations whose amplitude grows over time.

These are different behaviors.

To distinguish them, we need measurements over time and an appropriate dynamical model.

## 8. Dynamical systems: describing change over time

A dynamical system is a mathematical model describing how a system's state changes over time.

A general continuous-time state-space representation is:

\[
\frac{d\mathbf{x}}{dt}=f(\mathbf{x},\mathbf{u},t),
\]

\[
\mathbf{y}=g(\mathbf{x},\mathbf{u},t),
\]

where:
- x is the state vector;
- u is the input vector;
- y is the output vector;
- f describes state evolution;
- g describes how outputs relate to states and inputs.

The equations may be linear or nonlinear.

### 8.1 Linear systems

A linear system obeys the principles of superposition and scaling under the relevant model assumptions.

For a continuous linear state-space system:

\[
\dot{\mathbf{x}}=A\mathbf{x}+B\mathbf{u},
\]

\[
\mathbf{y}=C\mathbf{x}+D\mathbf{u}.
\]

The matrices describe how the states, inputs, and outputs are related.

Linear models are powerful because many properties can be analyzed using established mathematical tools.

### 8.2 Nonlinear systems

A nonlinear system does not generally obey superposition.

Examples include:
- predator-prey interactions;
- chemical reaction networks;
- fluid turbulence;
- population dynamics;
- electrical circuits containing nonlinear components;
- many biological regulatory systems.

A nonlinear system can exhibit:
- multiple equilibria;
- thresholds;
- bifurcations;
- limit cycles;
- sensitivity to initial conditions;
- chaotic behavior.

The relationship between input and output may change dramatically across different operating conditions.

### 8.3 Why the distinction matters

A linear approximation can be useful over a limited range.

But a model that works near one operating point may fail when the system moves far from that point.

The correct question is not whether a linear model is convenient.

It is whether the model adequately represents the system under the conditions being investigated.

## 9. Equilibrium and stability

An equilibrium is a state in which the system's state variables do not change with time under specified conditions.

For:

\[
\frac{d\mathbf{x}}{dt}=f(\mathbf{x}),
\]

an equilibrium x* satisfies:

\[
f(\mathbf{x}^*)=0.
\]

But equilibrium does not automatically mean stability.

### 9.1 Stable equilibrium

A system near a stable equilibrium tends to return toward that equilibrium after a sufficiently small disturbance.

### 9.2 Unstable equilibrium

A small disturbance can move a system farther away from an unstable equilibrium.

### 9.3 Neutral or marginal behavior

Some systems may neither return toward equilibrium nor move progressively away under a particular idealized model.

The exact classification depends on the mathematical dynamics.

### 9.4 Stability is relative to a model and conditions

A system may be stable under one set of conditions and unstable under another.

A bridge, aircraft, electrical grid, or biological population can behave differently when operating conditions change.

Stability is not a permanent label independent of the system's environment.

## 10. Nonlinearity and bifurcations

A bifurcation is a qualitative change in a system's behavior as a parameter changes.

A system may:
- move from one equilibrium to two;
- lose stability;
- develop oscillations;
- transition between different patterns of behavior.

### 10.1 A simple example: logistic growth

The logistic growth model is:

\[
\frac{dN}{dt}=rN\left(1-\frac{N}{K}\right),
\]

where:
- N is population size;
- r is the intrinsic growth rate;
- K is the carrying capacity.

When N is small relative to K, population growth can be approximately exponential.

As N approaches K, the growth rate decreases.

The model produces a limiting population under its assumptions.

But the model assumes a simplified environment and does not automatically represent migration, age structure, disease, resource fluctuations, or changing carrying capacity.

A successful model is not necessarily a complete model.

### 10.2 Thresholds and tipping behavior

Some systems can change substantially when a control parameter crosses a critical region.

Examples studied in science include:
- transitions in physical materials;
- changes in ecological states;
- loss of stability in mechanical structures;
- transitions in fluid flow.

The term tipping point should be used carefully.

A dramatic change does not automatically prove that a mathematically defined bifurcation occurred. The underlying mechanism must be investigated.

## 11. Emergence: when system behavior is not obvious from isolated components

Emergence is one of the central concepts of this investigation.

An emergent property is a system-level feature that arises from interactions among components.

The property may not be apparent when examining each component separately.

Examples include:

**Temperature:** Temperature is a macroscopic thermodynamic property related to the statistical behavior of many microscopic constituents. It is not the temperature of one isolated molecule in the ordinary thermodynamic sense.

**Traffic patterns:** Traffic jams can emerge from interactions among individual drivers, even without a single driver intending to create a traffic jam.

**Bird flocking:** Large-scale flock patterns can arise from local interactions among birds.

**Ant colonies:** Colony-level foraging and organization can arise from many local interactions among individual ants and their environment.

**Consciousness:** Neuroscience investigates how activity and interactions among neural systems relate to perception, cognition, and conscious experience. The mechanisms and philosophical interpretation remain active areas of research. We must not pretend that simply invoking emergence solves the explanatory problem.

### 11.1 Weak emergence

A system exhibits weak emergence when a system-level pattern arises from the interactions of its components, but identifying the pattern may require examining the behavior of the complete system or running a detailed simulation.

The pattern remains dependent on the underlying components and their interactions.

### 11.2 Strong emergence

Strong emergence is a more controversial philosophical position.

It proposes that some higher-level properties or causal powers are not fully reducible to lower-level physical descriptions.

This is not an established conclusion of systems science.

We must distinguish the demonstrated fact that system-level patterns occur from the philosophical claim that those patterns are ontologically independent of their components.

### 11.3 Emergence is not magic

An emergent pattern does not appear without mechanisms.

The investigator must identify:
- the components;
- their interaction rules;
- the environment;
- the initial conditions;
- the relevant time scale;
- the observed system-level behavior.

The word emergence describes a class of system-level phenomena. It does not replace an explanation.

## 12. Self-organization

Self-organization refers to the development of organized patterns through internal interactions and processes, without requiring a central controller that explicitly specifies every detail of the resulting pattern.

Examples include:
- some crystal growth processes;
- convection patterns;
- chemical oscillations;
- flocking behavior;
- ant trail formation;
- certain cellular and biological patterns.

### 12.1 Local rules can produce global structure

Consider a group of birds.

A simplified flocking model may give each bird rules related to:
1. separation from nearby birds;
2. alignment with neighboring movement;
3. cohesion toward the group.

These local rules can generate coordinated group movement in a simulation.

The global pattern does not require one bird to calculate the position of every other bird.

However, the model is a simplified representation. Actual bird behavior also depends on vision, physiology, environment, species, and other factors.

### 12.2 Self-organization still requires conditions

A system's ability to organize depends on:
- its components;
- interaction rules;
- available energy;
- environmental constraints;
- initial conditions;
- disturbances;
- time.

Self-organization does not mean organization occurs under every condition.

## 13. Networks: the architecture of relationships

A network is a mathematical representation of entities and the connections among them.

The entities are called nodes or vertices.

The connections are called edges or links.

A simple network is represented by:

\[
G=(V,E),
\]

where:
- V is the set of vertices;
- E is the set of edges.

Examples:
- people and their communication relationships;
- neurons and synaptic connections;
- cities and transportation routes;
- computers and communication links;
- species and feeding relationships.

### 13.1 The importance of network structure

Two networks may contain the same number of nodes but have very different structures.

One may have many connections distributed relatively evenly.

Another may have a few highly connected nodes.

These differences can affect:
- information transmission;
- vulnerability to failures;
- epidemic spread;
- synchronization;
- network resilience.

The number of components alone does not describe the network.

The arrangement of relationships matters.

### 13.2 Degree

The degree of a node is the number of edges connected to it in an unweighted network.

A highly connected node may have a significant role in communication or transportation.

But high degree does not automatically mean the node controls the network.

The importance of a node depends on the network's structure and the process being studied.

### 13.3 Directed and undirected networks

An undirected edge represents a relationship without a specified direction.

A directed edge represents a relationship from one node to another.

For example:
- a friendship relationship may be modeled as undirected;
- a one-way road is directed;
- a chemical influence or information flow may be directional.

Choosing the correct representation matters.

### 13.4 Weighted networks

Some relationships are stronger or more important than others.

A weighted network assigns numerical values to edges.

Weights may represent:
- distance;
- capacity;
- interaction frequency;
- connection strength;
- cost;
- probability.

The interpretation of a weight must be defined rather than assumed.

## 14. Network properties: paths, hubs, and clustering

### 14.1 Paths

A path is a sequence of connected nodes.

Paths help describe how information, energy, materials, or influence may move through a network.

### 14.2 Hubs

A hub is a node with many connections or a particularly important network position.

Some transportation, communication, and biological networks contain highly connected nodes.

Hubs can increase efficiency but may also create vulnerabilities.

### 14.3 Clustering

Clustering describes the tendency of connected nodes to also be connected to one another.

High clustering can produce tightly connected groups or communities.

### 14.4 Small-world structure

Some networks exhibit relatively short paths between nodes alongside substantial local clustering.

This combination is commonly called small-world structure.

It has been studied in social, biological, and technological networks.

### 14.5 Scale-free networks

Some networks have degree distributions that approximately follow a power law over a range:

\[
P(k)\propto k^{-\gamma},
\]

where k is degree and γ is a distribution exponent.

Not every network is scale-free.

A straight-looking line on a log-log plot is not sufficient proof of a power-law distribution. Statistical comparison with alternative distributions is necessary.

This is another application of Investigation 018: a visual pattern must be tested against competing explanations.

## 15. Coupled oscillators and synchronization

An oscillator is a system that exhibits repeated variation over time.

Examples include:
- pendulums;
- electrical circuits;
- biological rhythms;
- heart cells;
- certain chemical reactions.

Coupled oscillators are oscillators that influence one another.

Under appropriate conditions, they can synchronize.

### 15.1 What is synchronization?

Synchronization occurs when interacting oscillators develop coordinated timing or phase relationships.

They do not always need to oscillate with identical amplitudes or identical internal states.

The important feature is a coordinated relationship in their dynamics.

### 15.2 Examples

- Fireflies can exhibit synchronized flashing under certain conditions.
- Some networks of neurons display coordinated oscillatory activity.
- Coupled mechanical or electrical oscillators can synchronize.
- Certain biological rhythms coordinate activity across tissues.

### 15.3 The important distinction

Synchronization does not automatically prove that one oscillator controls all the others.

It may arise through mutual coupling, common forcing, or a combination of mechanisms.

The causal architecture must be investigated.

## 16. Chaos: deterministic systems with sensitive dependence

Chaos theory studies certain deterministic nonlinear systems that exhibit sensitive dependence on initial conditions.

A deterministic model follows defined equations.

Yet small differences in starting conditions can lead to substantially different trajectories over time.

This is often described as the butterfly effect.

### 16.1 Deterministic does not mean predictable forever

A system can be governed by deterministic equations and still be practically unpredictable over long time periods.

The problem is that initial conditions can only be measured with finite precision.

As errors grow, long-term forecasts become unreliable.

### 16.2 A familiar mathematical example: the logistic map

Consider:

\[
x_{n+1}=rx_n(1-x_n).
\]

Here:
- x is a normalized state variable;
- r is a parameter controlling the dynamics;
- n represents discrete time steps.

As r changes, the model can exhibit:
- convergence to a fixed point;
- periodic cycles;
- period doubling;
- chaotic behavior.

The logistic map is a mathematical model, not a universal description of population dynamics.

Its value is that a very simple nonlinear rule can produce a surprisingly rich range of behaviors.

### 16.3 Chaos is not randomness

A chaotic deterministic system and a genuinely stochastic process are not the same thing.

They may produce observations that look similar, but their mathematical descriptions differ.

Investigation 018's distinction between probability and possibility remains essential here.

## 17. Conservation laws inside systems

Systems science does not replace the physical laws investigated earlier.

It builds descriptions of interactions while remaining subject to relevant physical constraints.

For example, consider an energy balance:

\[
\frac{dE_{system}}{dt}
=
P_{in}-P_{out},
\]

where:
- E_system is stored energy;
- P_in is the energy transfer rate into the system;
- P_out is the energy transfer rate out.

If the system stores energy, input exceeds output.

If stored energy decreases, output exceeds input.

For a sufficiently defined system, this balance can be extended to account for other relevant transfers and transformations.

### 17.1 Why boundaries matter again

If we omit a component that transfers energy across our chosen boundary, our accounting may appear incomplete.

The missing energy may not have disappeared. It may have crossed a boundary we failed to include.

This is why defining the system correctly is essential.

### 17.2 Systems are not exempt from physical constraints

A complex system does not obtain permission to violate conservation laws simply because its behavior is difficult to predict.

Complexity is not an exception to physics.

## 18. Information flow through systems

Information theory provides another way to examine relationships among components.

Suppose two variables X and Y describe parts of a system.

Their mutual information is:

\[
I(X;Y)=H(X)-H(X\mid Y).
\]

It measures how much knowing Y reduces uncertainty about X under the specified probability model.

This can help describe statistical relationships between system components.

But mutual information does not establish causation.

Two components may be statistically related because:
- one influences the other;
- both are influenced by a third variable;
- they share a common environment;
- the relationship is coincidental;
- the data collection process creates an association.

### 18.1 Information is not automatically control

A system may contain information about another component without using that information to regulate it.

To establish feedback or control, we must identify the mechanism by which the information influences subsequent system behavior.

A correlation is not yet a feedback loop.

### 18.2 Causal analysis

Causal investigation requires additional evidence.

Useful methods include:
- interventions;
- controlled experiments;
- time-series analysis;
- causal modeling;
- comparison of alternative mechanisms;
- testing predictions under changed conditions.

The investigator must distinguish correlation, prediction, influence, and causation.

## 19. Biological systems: organization across levels

Biology provides powerful examples of systems operating at multiple levels.

Consider a living organism.

It contains:
- molecules;
- molecular complexes;
- organelles;
- cells;
- tissues;
- organs;
- organ systems;
- the organism as a whole.

These levels interact.

### 19.1 The cell

A cell contains interacting biochemical systems involving:
- metabolism;
- genetic information;
- protein synthesis;
- membrane transport;
- signaling;
- energy conversion;
- waste management.

A cell's behavior cannot be adequately described by listing the molecules it contains.

Their locations, concentrations, reaction rates, interactions, and regulation matter.

### 19.2 Homeostasis

Homeostasis refers to the regulation of internal conditions within ranges compatible with biological function.

Examples include:
- body temperature regulation;
- blood glucose regulation;
- fluid balance;
- blood pH regulation.

Homeostasis often involves negative feedback, but biological regulation may also include feedforward mechanisms, positive feedback, and multiple interacting control processes.

### 19.3 The organism and its environment

An organism is not independent of its environment.

It exchanges matter and energy, responds to environmental changes, and may alter the environment in return.

This relationship is important when moving from the study of individual organisms to ecosystems.

## 20. Ecosystems: interactions among organisms and environments

An ecosystem includes organisms and their physical environment, considered through their interactions.

Relevant components include:
- producers;
- consumers;
- decomposers;
- nutrients;
- water;
- energy flows;
- climate;
- soil;
- physical habitat.

### 20.1 Food webs

A food web represents feeding relationships among organisms.

A change in one population can influence other populations through direct and indirect interactions.

For example, a predator may influence prey abundance, which may influence vegetation, which may affect other organisms.

These are trophic relationships.

### 20.2 Indirect effects

Not every ecological effect occurs through direct contact.

A species may influence another species by changing the abundance of an intermediate species or modifying a shared resource.

These indirect relationships can make ecological systems difficult to predict.

### 20.3 Ecosystem resilience

Resilience concerns a system's capacity to absorb disturbances and retain or recover important functions or structures.

Different definitions are used across ecology and engineering.

Resilience should not be confused with invulnerability.

A system may recover from one disturbance but not another.

## 21. Engineering systems: designing behavior through relationships

Engineers deliberately create systems to achieve specified functions.

Examples include:
- aircraft control systems;
- electrical power grids;
- water distribution networks;
- computer networks;
- industrial automation;
- communication systems.

### 21.1 Reliability

Reliability concerns the ability of a system to perform its required function under stated conditions for a specified period.

A system's reliability may depend on:
- component reliability;
- redundancy;
- maintenance;
- environmental conditions;
- failure modes;
- dependencies among components.

### 21.2 Redundancy

Redundancy provides additional components or pathways that may allow a system to continue operating when one component fails.

But redundancy is not automatically sufficient.

Two redundant components may share a common power supply or environmental vulnerability.

A common-cause failure can disable both.

### 21.3 Complex interdependence

Modern infrastructure systems can depend on one another.

For example:
- power grids depend on communications;
- communications depend on electrical power;
- transportation depends on fuel distribution;
- water treatment depends on electricity and chemical supply.

A failure can propagate through interconnected systems.

This is a network problem as much as a component problem.

## 22. Models, simulations, and the limits of system descriptions

Complex systems are often studied through mathematical models and computer simulations.

A simulation can explore how specified components and rules produce system-level behavior.

But a simulation is not automatically evidence that the real system works in exactly the same way.

A model contains:
- assumptions;
- equations;
- parameter values;
- initial conditions;
- boundary conditions;
- simplifications.

### 22.1 Verification

Verification asks:

**Did we implement the mathematical or computational model correctly?**

For example, does the computer program solve the intended equations?

### 22.2 Validation

Validation asks:

**Does the model adequately represent the real-world system for the intended purpose?**

A model may be implemented correctly but still fail to represent important physical mechanisms.

### 22.3 Sensitivity analysis

Sensitivity analysis examines how model outputs change when inputs or parameters change.

It can identify:
- influential parameters;
- robust predictions;
- fragile conclusions;
- uncertainty in model behavior.

### 22.4 Model comparison

A complex pattern may be produced by several different mechanisms.

A good investigation compares competing models rather than selecting the first model that reproduces the observation.

The best model is not necessarily the most complicated one.

It is the model that adequately explains the relevant evidence while making testable predictions and acknowledging its limitations.

## 23. A worked example: the thermostat as a complete system

Let us assemble several concepts in one example.

A room has:
- a desired temperature;
- a temperature sensor;
- a controller;
- a heater;
- heat transfer through walls and windows;
- an external environment.

Define:
- T as room temperature;
- T_out as outdoor temperature;
- P as heating power;
- k as a simplified heat-loss coefficient;
- C as effective thermal capacity.

A simplified model is:

\[
C\frac{dT}{dt}=P-k(T-T_{out}).
\]

The right side contains:
- heat added by the heater;
- heat lost to the surroundings.

The thermostat compares measured temperature with a reference:

\[
e=T_{set}-T.
\]

A proportional controller might use:

\[
P=K_pe,
\]

subject to the heater's physical limits.

Now observe the relationships:

1. The sensor measures temperature.
2. The controller compares the measurement with the target.
3. The controller changes heater output.
4. Heater output changes room temperature.
5. Room temperature changes the sensor measurement.
6. The new measurement influences the next control action.

This is a feedback system.

Its behavior depends on more than the sensor or heater alone.

It depends on their relationships, the room's thermal properties, external conditions, and the controller's design.

This simple example demonstrates why systems theory is useful.

It also demonstrates why the model's assumptions must be stated. Real rooms have changing heat losses, air movement, sensor delays, actuator limits, and other complications.

## 24. How do we establish that a system-level pattern is real?

We must bring forward the lessons of Investigations 018 and 019.

An observed system-level pattern may arise from:
- genuine interactions;
- an unmeasured external influence;
- measurement artifacts;
- an incomplete system boundary;
- an incorrect model;
- data-processing choices;
- chance correlations.

A responsible investigation asks:

1. Are the components correctly identified?
2. Are the relationships measured or merely assumed?
3. Is the system boundary appropriate?
4. Are inputs and outputs defined?
5. Are the proposed interactions physically plausible?
6. Does the model predict observations not used to construct it?
7. Can the system be tested under controlled interventions?
8. Are there alternative mechanisms?
9. Does the pattern survive independent measurement?
10. Are the conclusions limited to the conditions actually tested?

### 24.1 Intervention is especially important

Suppose two variables change together.

That observation alone does not establish which influences which.

If practical and ethical, an investigator can deliberately change one variable while controlling relevant conditions and observe the response.

An intervention can help distinguish causal relationships from mere association.

However, interventions can introduce their own effects and limitations.

The experimental design must be evaluated.

## 25. The evidence ladder for systems science

| Evidence level | What has been established? | What remains open? |
|---|---|---|
| 1. Components | Identifiable parts exist | Their functional relationships |
| 2. Relationships | Connections or interactions are observed | Whether they influence one another causally |
| 3. Dynamics | Changes over time are measured | Whether the proposed model explains them |
| 4. Feedback | Output influences subsequent system behavior | Whether the loop produces the claimed stability or amplification |
| 5. System pattern | A larger-scale behavior is observed | Whether the proposed mechanism uniquely explains it |
| 6. Model | A mathematical description reproduces selected behavior | Whether the model generalizes |
| 7. Intervention | Changing a component produces a predicted response | Whether other conditions or mechanisms remain relevant |
| 8. Independent validation | The behavior survives independent tests | Whether the explanation is complete |

This is a reasoning aid, not a universal scientific certification system.

The essential principle is to distinguish observed structure, measured dynamics, causal mechanisms, and interpretations.

## 26. Common reasoning errors this investigation must prevent

### Error 1: The whole is more than the sum of its parts, therefore anything is possible

Emergent properties arise through interactions. They do not suspend physical constraints.

### Error 2: Every system has a central controller

Some systems are centrally controlled. Others are distributed, decentralized, or self-organizing.

### Error 3: Negative feedback always creates stability

Delays, gain, nonlinearities, and interacting loops can produce oscillations or instability.

### Error 4: Positive feedback is always harmful

Positive feedback describes reinforcement, not moral value or practical desirability.

### Error 5: Correlation proves feedback

A statistical relationship does not establish a causal loop.

### Error 6: Complexity proves intelligence

Complex patterns can arise from relatively simple local interaction rules.

### Error 7: A simulation proves the real system behaves that way

A simulation demonstrates what follows from its assumptions and implementation.

Real-world validation is still required.

### Error 8: A system boundary is a natural absolute

System boundaries are defined for particular questions and can omit important external influences.

### Error 9: Emergence explains itself

Naming a property emergent does not identify the mechanisms that produce it.

### Error 10: A system-level pattern proves purpose

A pattern may have a function, an evolutionary history, a physical cause, or no demonstrated purpose at all. These claims require different evidence.

### Error 11: More connections always make a system stronger

Additional connections may improve communication or resilience, but they can also create pathways for failure propagation.

### Error 12: A successful model is a complete model

A model can be useful within a limited domain without describing every relevant feature of reality.

## 27. What this investigation establishes—and what it does not

### Established scientific and mathematical principles

- Systems can be studied through components, relationships, boundaries, inputs, outputs, and state variables.
- Open, closed, and isolated systems have distinct meanings in thermodynamics.
- Feedback occurs when outputs influence subsequent system behavior.
- Negative feedback can oppose deviations under appropriate conditions.
- Positive feedback can amplify changes.
- Delays and nonlinearities can affect stability.
- Dynamical systems describe how states change over time.
- Linear systems obey superposition under their mathematical assumptions.
- Nonlinear systems can exhibit multiple equilibria, oscillations, bifurcations, and chaos.
- Equilibrium and stability are different concepts.
- Emergent patterns can arise from interactions among components.
- Self-organization can produce large-scale patterns without a central controller specifying every detail.
- Networks provide mathematical representations of nodes and relationships.
- Network topology influences information flow, vulnerability, and connectivity.
- Coupled oscillators can synchronize under appropriate conditions.
- Deterministic chaotic behavior is not identical to stochastic randomness.
- System-level models must respect relevant physical conservation laws.
- Statistical information relationships do not independently establish causation.
- Interventions and independent validation can strengthen causal explanations.
- Model verification and model validation answer different questions.

### Connections supported by the map

- Investigation 010 — Electromagnetism: electrical interactions and feedback in physical systems.
- Investigation 011 — Waves, Frequency, and Resonance: oscillators, coupling, and synchronization.
- Investigation 012 — Conservation Laws: energy and other conserved quantities within system boundaries.
- Investigation 013 — Fields, Forces, and Spacetime: interactions and physical system descriptions.
- Investigation 014 — Calculus on Manifolds, Tensors, and Differential Geometry: mathematical descriptions of changing and structured systems.
- Investigation 015 — Black Holes and Limits of Observation: system boundaries and observational limitations.
- Investigation 016 — Quantum Mechanics and the Measurement Problem: interacting physical systems and measurement.
- Investigation 017 — Linear Algebra and Vector Spaces: state vectors, matrices, and transformations.
- Investigation 018 — Probability, Statistics, and Information Theory: uncertainty and relationships among variables.
- Investigation 019 — Signal Detection, Noise, and the Limits of Observation: distinguishing system signals from artifacts.

### Not established

- That every emergent property is independent of its components.
- That every complex system has a central purpose.
- That every self-organizing system is intelligent.
- That all feedback produces stability.
- That every nonlinear system is chaotic.
- That a network's structure alone determines its behavior.
- That a simulation proves the physical mechanism of a real system.
- That correlation between components establishes causation.
- That a system-level pattern establishes a theological explanation.
- That the existence of organization, by itself, proves the identity or intention of an organizer.

## 28. The New Witness: the discipline of relationships

**The component witness:** a system contains identifiable elements.

**The boundary witness:** what we include or exclude changes the system we are studying.

**The relationship witness:** connections among components can matter as much as the components themselves.

**The feedback witness:** outputs can become inputs that influence subsequent behavior.

**The negative-feedback witness:** some interactions oppose deviations.

**The positive-feedback witness:** some interactions amplify changes.

**The time-delay witness:** a system's response may occur after the initiating action.

**The dynamical witness:** system states change according to relationships among variables.

**The stability witness:** equilibrium does not automatically mean stability.

**The nonlinear witness:** simple-looking rules can produce complicated behavior.

**The emergence witness:** interactions can produce system-level patterns not apparent from isolated components.

**The self-organization witness:** coordinated patterns can develop without a central controller specifying every local action.

**The network witness:** the architecture of connections influences what can travel through a system.

**The synchronization witness:** interacting oscillators can develop coordinated timing.

**The chaos witness:** deterministic rules can produce highly sensitive long-term behavior.

**The conservation witness:** complex interactions remain subject to physical constraints.

**The causation witness:** relationships must be tested before they are declared causal.

**The model witness:** a successful simulation demonstrates the consequences of its assumptions, not automatically the complete behavior of reality.

**The alignment finding:** the behavior of a system can reveal relationships that remain difficult to recognize when its components are examined separately.

**The GUA-W finding:** a map of components becomes a more complete map when it also accounts for the relationships, interactions, feedback mechanisms, and constraints connecting those components.

## 29. Conclusion — the relationships are part of the evidence

We began with a question:

**Can the behavior of the whole reveal relationships among its parts that would remain invisible if we studied each part separately?**

The scientific answer is yes.

Systems theory provides mathematical and experimental tools for investigating precisely this phenomenon.

A thermostat demonstrates feedback.

A flock of birds demonstrates coordinated behavior emerging from local interactions.

An ecosystem demonstrates indirect relationships among organisms and their environment.

A network demonstrates how connection architecture influences the movement of information and other quantities.

A nonlinear dynamical system demonstrates how relatively simple equations can produce complicated behavior.

But the deeper lesson is methodological.

We cannot adequately understand every system by making a list of its parts.

We must also investigate:
- how the parts are connected;
- how they influence one another;
- what crosses the system boundary;
- how feedback changes subsequent behavior;
- what physical constraints govern the interactions;
- what system-level patterns are actually observed;
- what mechanisms explain those patterns.

And we must distinguish what is observed from what is inferred.

The progression now reads:

\[
\text{Components}
\rightarrow
\text{Relationships}
\rightarrow
\text{Interactions}
\rightarrow
\text{Feedback}
\rightarrow
\text{System behavior}
\rightarrow
\text{Emergence}.
\]

This is not a claim that every system follows one universal pattern.

It is a framework for investigating systems without overlooking the relationships that make them systems.

**A collection of pieces is not yet a complete description of the relationships among those pieces.**

That is the contribution of Investigation 020.

And it gives us another important principle for the GUA-W investigation:

**Every Piece of the Map is MORE of the Map.**

---

## 30. The next investigation

### Scientific Investigation 021 — Thermodynamics, Entropy, and the Arrow of Time

**Why Do Physical Processes Have Preferred Directions, and How Does Order Relate to Energy, Entropy, and Time?**

This is the next natural direction.

Systems theory has shown us how components interact and how system-level behavior develops.

Now we need to investigate a fundamental constraint on all physical systems: thermodynamics.

Questions for Investigation 021:

1. What is energy, and how is it transferred?
2. What are the zeroth, first, second, and third laws of thermodynamics?
3. What is temperature?
4. What is heat, and how is it different from internal energy?
5. What is entropy?
6. Why does entropy tend to increase in an isolated system?
7. What is the statistical interpretation of entropy?
8. What is the difference between reversible and irreversible processes?
9. What is thermodynamic equilibrium?
10. How do open systems maintain local organization?
11. How does energy flow through living systems?
12. What is free energy?
13. What is the relationship between entropy and information?
14. What is the arrow of time?
15. How do thermodynamics and statistical mechanics connect microscopic behavior with macroscopic observations?
16. What can entropy establish—and what conclusions would go beyond the evidence?

The controlling question:

**Why do physical processes exhibit preferred directions in time, even though many fundamental microscopic equations can be reversible?**

This investigation will connect:
- systems and boundaries;
- energy conservation;
- probability;
- statistical mechanics;
- information theory;
- physical irreversibility;
- the structure of time.

One safeguard is especially important:

Entropy is not simply a synonym for disorder, and the second law does not say that every local structure must become less organized.

We will investigate how local organization can develop in open systems while the total entropy accounting remains consistent with thermodynamics.

---

## References and further reading

1. von Bertalanffy, Ludwig. *General System Theory: Foundations, Development, Applications*. George Braziller (1968).

2. Wiener, Norbert. *Cybernetics: Or Control and Communication in the Animal and the Machine*, 2nd edition. MIT Press (1961).

3. Ashby, W. Ross. *An Introduction to Cybernetics*. Chapman & Hall (1956).

4. Åström, Karl J., and Richard M. Murray. *Feedback Systems: An Introduction for Scientists and Engineers*. Princeton University Press (2008).

5. Ogata, Katsuhiko. *Modern Control Engineering*, 5th edition. Prentice Hall (2010).

6. Strogatz, Steven H. *Nonlinear Dynamics and Chaos*, 2nd edition. Westview Press (2015).

7. Holland, John H. *Hidden Order: How Adaptation Builds Complexity*. Addison-Wesley (1995).

8. Barabási, Albert-László. *Network Science*. Cambridge University Press (2016).

9. Newman, Mark. *Networks*, 2nd edition. Oxford University Press (2018).

10. Watts, Duncan J., and Steven H. Strogatz. "Collective Dynamics of 'Small-World' Networks." *Nature* 393 (1998): 440–442.

11. Bak, Per. *How Nature Works: The Science of Self-Organized Criticality*. Copernicus (1996).

12. Haken, Hermann. *Synergetics: An Introduction*, 3rd edition. Springer (1983).

13. Prigogine, Ilya, and Isabelle Stengers. *Order Out of Chaos: Man's New Dialogue with Nature*. Bantam Books (1984).

14. Holland, John H. *Emergence: From Chaos to Order*. Oxford University Press (1998).

15. Mitchell, Melanie. *Complexity: A Guided Tour*. Oxford University Press (2009).

16. Camazine, Scott, et al. *Self-Organization in Biological Systems*. Princeton University Press (2001).

17. May, Robert M. "Simple Mathematical Models with Very Complicated Dynamics." *Nature* 261 (1976): 459–467.

18. Lorenz, Edward N. "Deterministic Nonperiodic Flow." *Journal of the Atmospheric Sciences* 20 (1963): 130–141.

19. Ashby, W. Ross. *Design for a Brain: The Origin of Adaptive Behavior*, 2nd edition. Chapman & Hall (1960).

20. National Institute of Standards and Technology. *NIST/SEMATECH e-Handbook of Statistical Methods*.

These references cover general systems theory, cybernetics, control, nonlinear dynamics, networks, emergence, and self-organization. The investigation distinguishes established mathematical and experimental results from broader philosophical interpretations.

---

## Research map checkpoint

The investigation numbers record writing order, not a claim that every scientific field has been exhausted.

**Recent sequence:**

- Investigation 010 — Electromagnetism.
- Investigation 011 — Waves, Frequency, and Resonance.
- Investigation 012 — Conservation Laws.
- Investigation 013 — Fields, Forces, and Spacetime.
- Investigation 014 — Calculus on Manifolds, Tensors, and Differential Geometry.
- Investigation 015 — Black Holes: Horizons, Singularities, and the Limits of Observation.
- Investigation 016 — Quantum Mechanics and the Measurement Problem.
- Investigation 017 — Linear Algebra, Eigenvalues, and Vector Spaces.
- Investigation 018 — Probability, Statistics, and Information Theory.
- Investigation 019 — Signal Detection, Noise, and the Limits of Observation.
- Investigation 020 — Systems Theory, Feedback, and Emergence.

**Next research direction:** Thermodynamics, Entropy, and the Arrow of Time.

**Every Piece of the Map is MORE of the Map.**
