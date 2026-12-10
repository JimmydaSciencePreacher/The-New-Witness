# Scientific Investigation 011
## Conservation Laws: Energy, Momentum, Angular Momentum, and What Remains Constant

**Research field:** Physics, mathematics, and the foundations of scientific models  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Foundational investigation; established conservation principles are distinguished from the conditions and limits of their application.

---

## 1. The question before us

The previous investigations examined relationships that describe shape, change, symmetry, motion, fields, waves, and resonance.

Now we ask a question that reaches across those subjects:

> **When a physical system changes, what remains unchanged—and under what conditions?**

A moving object can slow down. A wave can travel through a medium. A chemical reaction can transform substances. A planet can change its position and velocity. A resonator can gain energy from a driving force and later transfer energy to its surroundings.

The visible state changes. But physical change is not arbitrary. Conservation laws identify quantities whose total values remain constant in a properly defined system, or whose changes are accounted for by transfers across its boundary.

This investigation asks:

- What is a conserved quantity?
- What must be included inside the system?
- What can cross the system boundary?
- Which interactions change the quantity of interest?
- How are conservation laws related to symmetry?
- What do conservation laws reveal about the connections among the sciences?

The controlling ALIGNMENT question is:

> **What quantity is being accounted for, relative to what system boundary, and what conditions make its conservation statement valid?**

---

## 2. What does conservation mean?

In ordinary language, conservation can mean protecting or preserving something. In physics, the term has a more precise meaning.

A conserved quantity is a measurable or mathematically defined quantity whose total value remains constant during the evolution of a system, provided the relevant conditions are satisfied.

For a conserved quantity Q in a closed system:

\[
Q_{\text{total}}(t_2)=Q_{\text{total}}(t_1)
\]

The system may change internally. Its parts may move, collide, exchange energy, or transform. The total quantity remains constant under the stated conditions.

But there is a critical qualification:

**A quantity may appear not to be conserved if we draw the system boundary too narrowly.**

Energy can leave an object as heat or radiation. Momentum can be transferred to the ground. Angular momentum can be exchanged with an external body. If those surroundings are excluded from the accounting, the object's own quantity may change even though the larger system obeys a conservation law.

Conservation is therefore inseparable from defining the system.

### 2.1 Three questions that must not be confused

1. **Is the quantity conserved in the complete system?**
2. **Is the quantity conserved in the subsystem we selected?**
3. **Is the quantity constant because the system is isolated, or because transfers happen to balance?**

These are different statements.

For example, a ball rolling across a rough floor loses mechanical energy. That mechanical energy is converted largely into internal energy of the ball and floor, with some energy transferred to the surroundings as sound and heat. Mechanical energy of the ball alone is not conserved. The total energy of a sufficiently complete system is conserved under the applicable physical description.

The accounting boundary matters.

---

## 3. Define the system before counting

A system is the part of the physical world selected for analysis. Everything outside it is called the surroundings or environment.

A system boundary may be:

- a physical surface, such as the wall of a container;
- an imaginary surface, such as a boundary drawn around a moving object;
- a region in space;
- a collection of interacting objects;
- or a mathematical boundary used in a field description.

A system may be classified in different ways depending on what crosses its boundary.

| System description | Matter crosses boundary? | Energy crosses boundary? |
|---|---:|---:|
| Isolated idealization | No | No |
| Closed system | No | Yes, potentially |
| Open system | Yes | Yes, potentially |

An isolated system is an idealization that is extremely useful. Real systems are often only approximately isolated over a particular time interval and to a specified degree of accuracy.

### 3.1 Why this matters

Imagine two ice skaters pushing away from one another on nearly frictionless ice.

If the system includes both skaters, the internal forces they exert on each other do not change the total momentum of the pair. Their individual momenta change, but the vector sum remains constant if external horizontal forces are negligible.

If we select only one skater, that skater's momentum changes because the other skater exerts a force.

Same event. Different system boundary. Different conservation statement.

**The boundary does not change the physical event. It changes what must be included in the accounting.**

---

## 4. Energy conservation

Energy is a scalar physical quantity associated with the capacity of a system to produce change or transfer work and heat. It appears in many forms and can be transferred or transformed.

Common forms include:

- kinetic energy;
- gravitational potential energy;
- elastic potential energy;
- thermal or internal energy;
- chemical energy;
- electrical energy;
- electromagnetic radiation energy;
- nuclear energy.

The exact categories and models depend on the physical system.

### 4.1 Kinetic energy

For an object of mass m moving at speed v in classical mechanics:

\[
K=\frac{1}{2}mv^2
\]

Kinetic energy depends on the object's mass and the square of its speed.

If speed doubles while mass remains the same, kinetic energy becomes four times as large.

### 4.2 Gravitational potential energy

Near Earth's surface, for a small change in height compared with Earth's radius and under approximately uniform gravitational acceleration:

\[
U_g=mgh
\]

where:
- m is mass;
- g is the local gravitational acceleration;
- h is height relative to a chosen reference level.

The zero of potential energy is a choice of reference. The physically relevant change in potential energy does not depend on adding an arbitrary constant to all values.

For a more general Newtonian gravitational system involving two point masses:

\[
U(r)=-\frac{GMm}{r}
\]

where G is the gravitational constant, M and m are the masses, and r is their separation, with potential energy chosen to be zero at infinite separation.

These formulas apply in different regimes. We should not use the near-Earth approximation where the more general relationship is needed.

### 4.3 Mechanical energy

In a system where only conservative forces do work, mechanical energy can remain constant:

\[
E_{\text{mechanical}}=K+U
\]

For an ideal object moving under gravity without air resistance, kinetic and gravitational potential energy can transform into one another while their sum remains constant.

As the object falls:
- height decreases;
- gravitational potential energy decreases;
- speed increases;
- kinetic energy increases.

The total mechanical energy remains constant in the ideal model.

### 4.4 What happens with friction?

With friction or drag, mechanical energy is not generally conserved within the mechanical description.

The missing mechanical energy has not simply vanished. It is transferred into internal energy, sound, deformation, or other forms.

A broader energy accounting can be written:

\[
\Delta E_{\text{system}}=E_{\text{in}}-E_{\text{out}}
\]

Here the inputs and outputs represent energy crossing the selected boundary. Work and heat are common modes of energy transfer; they are not substances stored inside an object.

For a suitably isolated complete system, total energy remains constant in the physical theories where that conservation statement applies.

### 4.5 Energy is not the same as power

Power is the rate at which energy is transferred or work is done:

\[
P=\frac{dE}{dt}
\]

The SI unit of energy is the joule (J). The SI unit of power is the watt (W), equal to one joule per second.

A system can conserve total energy while transferring energy rapidly or slowly. Conservation tells us about the accounting total; power tells us about the rate of transfer.

---

## 5. Momentum conservation

Momentum describes the motion of an object in a way that includes both its mass and velocity.

For a nonrelativistic object:

\[
\mathbf{p}=m\mathbf{v}
\]

Momentum is a vector. It has both magnitude and direction.

The total momentum of a system is the vector sum of the momenta of its parts:

\[
\mathbf{P}_{\text{total}}=\sum_i \mathbf{p}_i
\]

For a system with no net external force:

\[
\frac{d\mathbf{P}_{\text{total}}}{dt}=0
\]

Therefore:

\[
\mathbf{P}_{\text{total}}=\text{constant}
\]

This is the conservation of linear momentum.

### 5.1 A collision

Consider two carts moving on a low-friction track. They collide and move apart.

The momentum of each cart may change dramatically. But if the carts form the system and the net external impulse is negligible, their total momentum before the collision equals their total momentum afterward.

\[
\mathbf{p}_{\text{before}}=\mathbf{p}_{\text{after}}
\]

The vector nature matters. Direction must be included. Momentum is not simply a count of speed.

### 5.2 Impulse and external force

An external force changes a system's momentum. The impulse delivered over a time interval is:

\[
\mathbf{J}=\int_{t_1}^{t_2}\mathbf{F}_{\text{ext}}\,dt
=\Delta\mathbf{P}
\]

If the net external impulse is zero, total momentum does not change.

This is a useful experimental principle. We do not need every internal interaction to be simple. We need to account for the net external impulse on the selected system.

### 5.3 Momentum and Newton's third law

In many classical systems, internal forces occur in equal-and-opposite pairs, so their net contribution to the total momentum of the complete system cancels.

For interacting fields and matter, the accounting can be more subtle: momentum may be carried by fields as well as material objects. The system must include the relevant field contribution when required by the theory.

This point becomes important when we connect mechanics to electromagnetism.

---

## 6. Angular momentum conservation

Linear momentum describes translational motion. Angular momentum describes rotational motion relative to a chosen origin or reference point.

For a point particle:

\[
\mathbf{L}=\mathbf{r}\times\mathbf{p}
\]

where:
- r is the position vector relative to the selected origin;
- p is the linear momentum;
- the cross product gives angular momentum's direction.

For a rigid body rotating about a fixed principal axis in a simple setting:

\[
L=I\omega
\]

where I is the moment of inertia and ω is angular velocity.

### 6.1 Torque changes angular momentum

The net external torque is related to the rate of change of angular momentum:

\[
\boldsymbol{\tau}_{\text{ext}}=\frac{d\mathbf{L}}{dt}
\]

If net external torque is zero:

\[
\mathbf{L}_{\text{total}}=\text{constant}
\]

This is conservation of angular momentum.

### 6.2 The spinning skater

A spinning skater pulls their arms inward.

The moment of inertia decreases. If external torque is negligible, angular momentum remains approximately constant.

Since:

\[
L=I\omega
\]

a decrease in I requires an increase in angular velocity ω to keep L constant.

The skater spins faster.

This is not an increase in angular momentum. It is a change in how the same angular momentum is distributed relative to the body's rotational configuration.

### 6.3 The connection to orbital motion

Planets and satellites move under central gravitational forces in the ideal two-body Newtonian model. The force points along the line joining the bodies, so the torque about the center of force is zero.

Angular momentum is therefore conserved.

This helps explain why orbital motion obeys regular geometric relationships. Kepler's second law—the line joining a planet and the Sun sweeps out equal areas in equal times—is directly related to conservation of angular momentum in the two-body setting.

Here we see a bridge from:
- gravity;
- orbital mechanics;
- geometry;
- rotational motion;
- and conservation.

One relationship helps explain several visible features of a different scientific subject.

---

## 7. Conservation of electric charge

Electric charge is another conserved quantity.

In ordinary physical processes, total electric charge is conserved. Charge can move from one object or region to another, and particles can be created or annihilated in processes that preserve the total charge.

A simple statement is:

\[
Q_{\text{total}}=\text{constant}
\]

for a closed system.

In field theory, local charge conservation is expressed through a continuity equation:

\[
\frac{\partial\rho}{\partial t}+\nabla\cdot\mathbf{J}=0
\]

where:
- ρ is charge density;
- J is electric current density;
- the equation states that local charge changes are balanced by current flowing into or out of the region.

This is a particularly clear example of conservation as accounting across a boundary.

If charge decreases inside a region, current must carry charge out of that region, assuming the continuity equation applies and the quantities are defined consistently.

### 7.1 The connection to electromagnetism

Electric charge is the source of electric fields in Maxwell's equations. Electric currents and changing fields are related to magnetic fields and electromagnetic propagation.

Conservation of charge is not an optional extra attached to electromagnetism. It is deeply integrated with the consistency of the theory.

This gives us another bridge:

**charge → current → fields → electromagnetic waves → energy and momentum transfer.**

The concepts are distinct, but the theory relates them.

---

## 8. Conservation laws and symmetry: the bridge from Investigation 004

Now we return to Investigation 004 — Symmetry and Invariance.

That investigation asked:

> What changes under a transformation, and what remains unchanged?

Conservation laws take this question into the dynamics of physical systems.

A profound result in mathematical physics is **Noether's theorem**.

In its standard classical formulation, Noether's theorem shows that continuous symmetries of the action of a physical system correspond to conserved quantities, under the theorem's assumptions.

Three central examples are:

| Continuous symmetry | Associated conserved quantity |
|---|---|
| Time-translation symmetry | Energy |
| Spatial-translation symmetry | Linear momentum |
| Rotational symmetry | Angular momentum |

### 8.1 Time-translation symmetry and energy

If the laws governing a system do not change when the time coordinate is shifted, the system has time-translation symmetry.

Under the conditions of Noether's theorem, this symmetry is associated with conservation of energy.

This does not mean every object always has constant energy. It means the relevant total energy is conserved in the system described by a time-independent action, with the appropriate definitions and boundaries.

### 8.2 Spatial-translation symmetry and momentum

If the laws are unchanged when the entire system is shifted in space, spatial-translation symmetry is present.

The associated conserved quantity is linear momentum.

This gives a deeper explanation for why momentum conservation appears in systems whose physical laws do not privilege one location in space over another.

### 8.3 Rotational symmetry and angular momentum

If the laws are unchanged under rotations, rotational symmetry is present.

The associated conserved quantity is angular momentum.

This connects a geometric property of the laws to the measurable behavior of rotating and orbiting systems.

### 8.4 A necessary caution

Noether's theorem does not say that every visual symmetry automatically gives a conservation law. The relevant symmetry must apply to the action or mathematical structure of the theory, and the theorem's assumptions must be satisfied.

Nor does the theorem say that conservation laws are merely human inventions. It establishes a precise mathematical relationship between symmetries in a theory and conserved quantities.

The distinction between mathematical derivation and experimental confirmation remains important.

---

## 9. Local conservation and global conservation

We must now make a distinction that will matter greatly as the map expands.

A quantity can be conserved locally through a flow, even when the amount inside a selected region changes.

The general pattern is expressed by a continuity equation:

\[
\frac{\partial q}{\partial t}+\nabla\cdot\mathbf{j}=s
\]

where:
- q is a density of the quantity;
- j is its flux or current density;
- s is a local source or sink term, if the quantity is not locally conserved in the chosen description.

For a locally conserved quantity, s is zero:

\[
\frac{\partial q}{\partial t}+\nabla\cdot\mathbf{j}=0
\]

This says that a local decrease in the quantity is accounted for by net outward flow, and a local increase is accounted for by net inward flow.

### 9.1 Why this matters for the forest

Think of a defined region within a forest.

The amount of water in the soil of that region can change because water enters, leaves, evaporates, or is taken up by organisms. The local amount is not constant.

But the accounting can be made more complete by including flows across the boundary and transformations among reservoirs.

This is not proof that every ecological quantity is conserved in the same way. It is an example of how the accounting framework can be applied when the relevant quantity and processes are properly defined.

### 9.2 A quantity can have sources and sinks

Not every continuity-style equation has a zero source term.

For example, a chemical species may be produced by one reaction and consumed by another. Its local concentration can change through reactions as well as transport.

The total atoms of a given element may still be conserved in ordinary chemical reactions, even though the molecules containing those atoms change.

This is why we must specify exactly what is conserved:
- a chemical species?
- the number of atoms of an element?
- total mass in a classical approximation?
- total energy?
- electric charge?

The label "conserved" is incomplete until the quantity is named.

---

## 10. Conservation in waves and resonance: returning to Investigation 010

Investigation 010 examined oscillations, wave propagation, interference, standing waves, and resonance.

Conservation laws help us understand what happens to energy and momentum as waves interact with systems.

### 10.1 Energy in an ideal oscillator

For an ideal mass-spring oscillator:

\[
E=\frac{1}{2}mv^2+\frac{1}{2}kx^2
\]

where:
- m is the mass;
- v is its velocity;
- k is the spring constant;
- x is displacement from equilibrium.

As the mass moves:
- kinetic energy increases as speed increases;
- elastic potential energy increases as displacement increases.

In the ideal undamped model, their sum remains constant.

At maximum displacement, speed is zero and the energy is entirely potential. At equilibrium, speed is maximum and the energy is entirely kinetic.

The energy changes form, but the total remains constant.

### 10.2 Damping

In a damped oscillator, mechanical energy is transferred into other forms, often internal energy of the system and surroundings.

The oscillator's amplitude decreases. The mechanical energy of the oscillator alone decreases.

The larger energy accounting includes the energy transferred through damping.

### 10.3 Driven resonance

A driven oscillator receives energy from an external periodic force.

Near resonance, the response can become large, depending on damping and the system's parameters.

The oscillator's energy can increase because energy is being supplied by the driver. There is no violation of conservation: the source loses energy or supplies power.

At steady state, the average power supplied by the driver can balance the average power dissipated.

This gives us a precise bridge:

**frequency and phase → energy transfer → damping → steady-state response.**

Resonance is not energy appearing from nowhere. It is a condition in which the timing of the driving force can produce efficient energy transfer into a system's motion.

### 10.4 Waves and energy flow

A traveling wave can transport energy through space. In a material medium, particles may oscillate locally while the disturbance and energy propagate through the medium.

The details depend on the wave type:
- mechanical waves involve material properties and motion;
- electromagnetic waves involve electric and magnetic fields;
- quantum systems require their own appropriate description.

We should not assume that every wave transports matter bodily from source to destination.

---

## 11. What about mass? Is mass conserved?

This question requires care.

In ordinary chemical reactions and many everyday processes, mass is conserved to extremely high accuracy for practical purposes.

But in modern physics, mass and energy are related. Mass can be converted into other forms of energy, and energy can contribute to the mass of a system.

The relation:

\[
E=mc^2
\]

connects rest mass and energy for a body at rest, and forms part of the broader relativistic relationship between energy, momentum, and mass.

In nuclear reactions, the total rest mass of the products can differ from the total rest mass of the reactants. The difference is accounted for by energy released or absorbed, along with the energy and momentum of all products.

Therefore, we should not treat classical mass conservation as a universal law independent of context.

A more general modern accounting uses conservation of energy and momentum, including rest energy.

---

## 12. A boundary of the map: conservation in general relativity

The conservation of energy and momentum is fundamental, but the meaning of global energy conservation becomes more subtle in general relativity.

In curved spacetime, energy-momentum conservation is expressed locally through the covariant conservation equation for the stress-energy tensor:

\[
\nabla_\mu T^{\mu\nu}=0
\]

This is not identical to the simple statement that one can always define a single global total energy that remains constant for the entire universe.

A globally conserved energy is available in important special circumstances, such as when the spacetime has the required time-translation symmetry. In a general expanding or dynamical spacetime, a universal global energy total may not be defined in the same straightforward way as in Newtonian mechanics.

This is a crucial limit.

We must not take a familiar conservation statement from a laboratory system and apply it unqualified to the entire universe.

The correct question is always:

**Which theory, which spacetime, which system, and which symmetry are we talking about?**

---

## 13. What conservation laws do—and do not—tell us

### What they tell us

- They constrain the possible outcomes of physical processes.
- They allow us to check calculations and experimental results.
- They reveal quantities that remain invariant under specified conditions.
- They connect the behavior of parts to the accounting of a larger system.
- They help relate symmetry, motion, fields, and interactions.
- They provide powerful bridges among different branches of physics.

### What they do not tell us by themselves

- They do not explain every mechanism that causes a process.
- They do not mean every subsystem has a constant energy or momentum.
- They do not imply that energy is always useful or available to do work.
- They do not mean every quantity that appears stable is a conserved quantity.
- They do not prove that all natural systems share one physical mechanism.
- They do not establish a theological conclusion by themselves.
- They do not remove the need to define boundaries, conditions, and measurement procedures.

Conservation laws constrain what can happen. They do not, by themselves, describe every detail of how a system evolves.

---

## 14. The Forest–Mycelium connection: conservation as accounting across relationships

Now the Forest–Mycelium Hypothesis becomes more concrete.

If the sciences are the trees, conservation laws may be among the important relationships that allow us to follow what happens when systems interact.

Consider these bridges:

| Scientific subject | Conservation relationship | What the bridge helps us investigate |
|---|---|---|
| Mechanics | Momentum and energy | Collisions, motion, and forces. |
| Orbital mechanics | Angular momentum and energy | Orbital shape, speed, and area swept out. |
| Electromagnetism | Charge, energy, and momentum | Currents, fields, radiation, and interactions. |
| Waves | Energy and momentum flow | Propagation, reflection, absorption, and transfer. |
| Chemistry | Atoms, charge, and energy accounting | Reactions and transformations. |
| Thermodynamics | Energy and entropy | Transfers, irreversibility, and limits on useful work. |
| Ecology | Matter and energy flows | Nutrient cycling, food webs, and ecosystem budgets. |

These are not all the same kind of conservation law. Some are exact within a theory; some are approximations; some describe quantities conserved only when a larger system or additional processes are included.

### 14.1 The important new question

When one part of a system changes, can we identify where the corresponding quantity goes?

- Does energy transfer to another component?
- Does momentum pass to the surroundings?
- Does charge flow across a boundary?
- Does angular momentum move into another part of the system?
- Does a chemical transformation rearrange atoms without changing the total number of each element?

This is the discipline of following the relationship rather than looking only at the visible object.

### 14.2 Conservation does not mean stillness

A conserved total can coexist with constant change in every part.

A system can:
- move;
- vibrate;
- heat;
- cool;
- exchange energy internally;
- change shape;
- undergo chemical reactions;
- and develop complex patterns.

The conserved total constrains the transformation; it does not prevent transformation.

This may be one of the most important observations in the whole map:

> **What remains constant does not have to remain motionless.**

---

## 15. The ALIGNMENT test for a conservation claim

Every conservation claim in this project should pass the following questions.

1. **Quantity:** What exactly is claimed to be conserved?
2. **Definition:** How is that quantity mathematically defined?
3. **System:** Which objects, fields, or regions are included?
4. **Boundary:** What can cross the boundary?
5. **Conditions:** Is the system isolated, closed, or open? Are external forces, torques, or sources present?
6. **Theory:** Which physical model or law supports the conservation statement?
7. **Symmetry:** Is there a relevant symmetry connected to the conserved quantity?
8. **Measurement:** How is the quantity measured or inferred?
9. **Uncertainty:** What experimental uncertainty or approximation is involved?
10. **Limit:** Under what circumstances does the statement need modification?

A conservation statement without a defined system and quantity is not yet a complete scientific claim.

---

## 16. How this investigation aligns the whole Science map

The guiding observation remains:

> **Every piece of the map aligns the whole map and makes it easier to "see" the next piece.**

The first ten investigations have added mathematical structures and physical relationships. Conservation laws now help us ask what remains invariant as those systems interact and change.

| Investigation | Subject | Connection to conservation |
|---|---|---|
| 001 | π and the circle | Circular geometry provides the angular measure used in rotational motion and angular momentum. |
| 002 | φ and phyllotaxis | Proportions describe arrangements, while conservation asks a different question about quantities during change. |
| 003 | Euler's number and exponential change | Exponential models describe many time-dependent processes; conservation constrains the allowed evolution of appropriate systems. |
| 004 | Symmetry and invariance | Continuous symmetries connect to conservation laws through Noether's theorem. |
| 005 | Fractals and self-similarity | Scale-dependent structures can exist within systems that obey conservation constraints. |
| 006 | Fibonacci sequence and φ | Recurrence and limiting ratios describe patterns, not conservation laws; this distinction keeps the map precise. |
| 007 | Mandelbrot set and complex iteration | Iterated mathematical systems illustrate change under rules; physical conservation must be established separately. |
| 008 | Gravity and orbital mechanics | Energy and angular momentum constrain ideal orbital motion. |
| 009 | Electromagnetism, charge, and fields | Charge continuity and field energy-momentum connect local interactions to system-wide accounting. |
| 010 | Waves, frequency, and resonance | Energy and momentum transfer constrain propagation, reflection, damping, and driven response. |
| 011 | Conservation laws | Identifies quantities that remain constant under defined conditions and connects symmetry to physical evolution. |

### 16.1 The next bridge: thermodynamics and entropy

Conservation tells us that energy is accounted for. But it does not tell us that all forms of energy are equally available to perform useful work.

A hot object can cool toward its surroundings. Friction can convert organized mechanical energy into dispersed internal energy. Heat flows spontaneously from hotter regions to colder regions under ordinary conditions.

The total energy is accounted for, yet the process has a preferred direction.

This brings us to the next question:

> **If energy is conserved, why do physical processes have a direction, and why can some energy transformations not be completely reversed?**

That is the doorway to thermodynamics and entropy.

---

## 17. The next investigation

**012 — Thermodynamics and Entropy: Energy Transfer, Irreversibility, and the Direction of Physical Processes.**

We will investigate:

- temperature, heat, and work;
- the first law of thermodynamics and energy accounting;
- the second law and entropy;
- reversible and irreversible processes;
- entropy in statistical mechanics;
- energy availability and the limits of useful work;
- local order and the entropy of larger systems;
- thermodynamic constraints in biological and ecological systems.

The key distinction will be:

**Conservation tells us what is accounted for. The second law helps explain which transformations are possible and which direction spontaneous processes tend to take.**

We must not confuse entropy with disorder alone, nor treat the second law as saying that local structures cannot form. Local organization can arise while the total entropy of an appropriately defined larger system increases.

---

## 18. Conclusion: what remains when everything changes?

We began by asking what remains unchanged when a physical system changes.

We found that conservation laws provide precise answers—but only when the quantity, system, boundary, and conditions are defined.

Energy can change form. Momentum can move between objects. Angular momentum can be redistributed. Charge can flow. A subsystem can lose a quantity while a larger system accounts for it.

The symmetry connection gives the investigation a deeper mathematical foundation: in the appropriate theoretical framework, continuous symmetries are associated with conserved quantities.

The central finding is:

> **Conservation is not the absence of change. It is a rule governing the accounting of change.**

For ALIGNMENT, this means we must follow the whole relationship:
- what changes;
- what remains invariant;
- what is transferred;
- what crosses the boundary;
- and what larger system must be included to make the account complete.

The forest analogy gains another important feature. The visible trees may grow, bend, exchange resources, and respond to their surroundings. To understand the system, we must trace the flows and constraints connecting them. But we must identify each flow correctly and never assume a connection merely because a line would look good on the map.

**The map now has a new question: not only how systems move and interact, but what the laws require us to account for as they do.**

The next piece is thermodynamics. The next question is direction.

---

## References and further reading

These references provide established foundations for the principles discussed. The equations in this investigation are standard results within their stated domains; the text does not claim new experiments or measurements.

1. Noether, E. (1918). "Invariante Variationsprobleme." *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen, Mathematisch-Physikalische Klasse*. The foundational work connecting continuous symmetries and conservation laws.

2. Taylor, J. R. (2005). *Classical Mechanics*. University Science Books. A detailed treatment of Newtonian mechanics, momentum, angular momentum, energy, and central-force motion.

3. OpenStax. *University Physics, Volume 1*. Sections on work and kinetic energy, potential energy, conservation of energy, linear momentum, collisions, and angular momentum. https://openstax.org/details/books/university-physics-volume-1

4. Feynman, R. P., Leighton, R. B., & Sands, M. (1964). *The Feynman Lectures on Physics, Volume I*. Addison-Wesley. Discussions of conservation laws, energy, momentum, and the behavior of physical systems.

5. Griffiths, D. J. (2017). *Introduction to Electrodynamics*, 4th ed. Cambridge University Press. Treatment of charge conservation, current density, electromagnetic fields, and energy flow.

6. Jackson, J. D. (1999). *Classical Electrodynamics*, 3rd ed. Wiley. Advanced treatment of electromagnetic energy, momentum, and field conservation.

7. Carroll, S. M. (2019). *Spacetime and Geometry: An Introduction to General Relativity*. Cambridge University Press. Discussion of stress-energy and local conservation in general relativity.

8. National Institute of Standards and Technology (NIST). *The International System of Units (SI)*. Definitions and realization of SI units, including joule, watt, newton, and coulomb. https://www.nist.gov/pml/owm/metric-si/si-units

**Source discipline:** Conservation claims are theory- and system-dependent. Classical formulas are used only in their stated regimes. In field theories and general relativity, the relevant field contributions, local conservation equations, symmetries, and global conditions must be treated explicitly. A conserved total does not imply that every subsystem quantity remains constant.
