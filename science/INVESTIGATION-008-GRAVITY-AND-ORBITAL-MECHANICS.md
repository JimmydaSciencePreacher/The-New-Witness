# Scientific Investigation 008
## Gravity and Orbital Mechanics: Reference Frames, Motion, and the Limits of Models

**Research field:** Classical mechanics, gravitation, astronomy, and general relativity  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Mathematical derivations, astronomical observations, physical models, and interpretation are distinguished throughout.

---

## 1. The question before us

The First Science Study identifies gravity and orbital mechanics as a central subject in understanding predictable physical behavior.

The opening question is:

> **What observations support our models of gravitational interaction and orbital motion, and where do those models' domains and limits lie?**

The previous investigations examined mathematical constants, recurrence, symmetry, scale, and complex iteration. We now move to a physical relationship: the motion of bodies under gravity.

The central ALIGNMENT question is:

> **What is moving relative to what reference frame, what interaction or model accounts for the motion, and how closely do predictions align with measured positions over time?**

We must begin by correcting a common misconception: an orbit is not the absence of gravity. An orbit is a form of continuous free fall. A body moving sideways while being accelerated toward another body can continually fall around it rather than directly into it.

We will distinguish three levels:

1. **Observed motion:** measured positions, velocities, periods, and changes in trajectories.
2. **Newtonian model:** motion described using forces, mass, and space and time treated in the classical framework.
3. **General relativity:** gravity described through the geometry of spacetime, important when Newtonian approximations are insufficient.

These levels are related, but they are not interchangeable.

## 2. Define the system and the reference frame

Before calculating an orbit, identify the system.

A simple two-body system consists of two bodies with masses \(m_1\) and \(m_2\), separated by a distance \(r\). Examples include an idealized planet–star pair or a satellite–planet pair.

A real planetary system is not exactly two bodies. Other planets, moons, the shape of the central body, atmospheric drag, radiation pressure, and relativistic effects may all influence a trajectory.

### 2.1 What is an orbit?

An orbit is the trajectory of one body relative to another body or to a chosen reference frame, under specified interactions and initial conditions.

An orbit is not necessarily circular. In the ideal Newtonian two-body problem, the possible conic-section trajectories include:

- circles;
- ellipses;
- parabolas;
- hyperbolas.

A bound two-body orbit has negative total orbital energy and is elliptical (with a circle as a special case). An unbound trajectory can be parabolic or hyperbolic in the ideal model.

### 2.2 Reference frames matter

A position has meaning only relative to a reference frame.

For example, we can describe the motion of Earth relative to the Sun, or describe both Earth and Sun relative to their shared center of mass, called the barycenter.

The Sun does not remain perfectly stationary while Earth orbits. Both bodies respond to their mutual gravitational attraction and move around their common barycenter.

For many introductory calculations, the Sun's mass is so much larger than Earth's that treating the Sun as fixed is an excellent approximation. It is still an approximation.

### 2.3 State the initial conditions

A trajectory is determined by more than a force law. We also need the initial state:

- initial position;
- initial velocity;
- masses or mass distribution;
- relevant forces or fields;
- reference frame;
- and the time interval being modeled.

The same gravitational law can produce different trajectories from different initial positions and velocities.

**ALIGNMENT begins by defining the reference and initial conditions—not by assuming a particular path.**

## 3. Newton's law of universal gravitation

In Newtonian mechanics, two point masses attract one another with a force directed along the line joining them.

The magnitude is:

\[
F=G\frac{m_1m_2}{r^2}
\]

where:

- \(F\) is the magnitude of the gravitational force;
- \(G\) is the Newtonian gravitational constant;
- \(m_1\) and \(m_2\) are the two masses;
- \(r\) is the distance between their centers in the point-mass model.

The force on each body is equal in magnitude and opposite in direction.

In vector form, if \(\mathbf r\) points from body 1 to body 2, the force on body 2 due to body 1 is:

\[
\mathbf F_{2\leftarrow1}
=-G\frac{m_1m_2}{r^3}\mathbf r
\]

The minus sign indicates attraction toward body 1.

### 3.1 The inverse-square relationship

The inverse-square term means that, for fixed masses, doubling the separation reduces the force magnitude to one quarter:

\[
F(2r)=\frac{1}{4}F(r)
\]

Tripling the separation reduces it to one ninth:

\[
F(3r)=\frac{1}{9}F(r)
\]

The relationship is not that gravity suddenly stops beyond some distance. In the Newtonian model, the force decreases with distance but does not become exactly zero at any finite separation.

### 3.2 The gravitational constant

The 2022 CODATA recommended value is:

\[
G=6.67430(15)\times10^{-11}
\ \mathrm{m^3\,kg^{-1}\,s^{-2}}
\]

The parenthetical uncertainty applies to the last quoted digits. The value is experimentally determined and has a relatively challenging measurement history.

**Self-correction:** G is not the same quantity as the local acceleration due to gravity, often represented by g. G is the universal constant in Newton's gravitational law. The value of g near Earth's surface depends on Earth's mass distribution, rotation, altitude, latitude, and local geology.

## 4. From gravitational force to acceleration

Newton's second law relates net force to acceleration:

\[
\mathbf F_{\text{net}}=m\mathbf a
\]

For a small test body of mass m at distance r from a much larger spherical body of mass M, Newtonian gravity gives:

\[
F=G\frac{Mm}{r^2}
\]

Dividing by m:

\[
a=\frac{F}{m}=G\frac{M}{r^2}
\]

The test body's mass cancels.

This is why, in the idealized model and neglecting other effects, bodies at the same location experience the same gravitational acceleration regardless of their own mass.

The direction of the acceleration is toward the attracting mass.

### 4.1 Surface gravity is not a universal constant

For a spherical body of mass M and radius R, the Newtonian surface acceleration is approximately:

\[
g=\frac{GM}{R^2}
\]

This equation helps explain why different planets and moons have different surface gravities.

It is an approximation when the body is rotating, irregular in shape, or has a nonuniform mass distribution. On Earth, the measured effective acceleration also reflects Earth's rotation and local variations.

### 4.2 Weight and mass are not the same

Mass measures inertia and is expressed in kilograms. Weight is a force and is measured in newtons.

Near a body's surface, a simplified relation is:

\[
W=mg
\]

A person's mass does not become smaller on the Moon, but the person's weight is lower because the Moon's local gravitational acceleration is lower.

## 5. Why an orbit is continuous free fall

Imagine a body moving sideways while gravity accelerates it toward a planet.

If there were no gravitational acceleration, Newton's first law says the body would continue in a straight line at constant velocity.

Gravity continually changes the direction of its velocity. If the sideways speed and gravitational acceleration are appropriate, the body follows a curved path around the planet.

For a circular orbit of radius r, the required inward acceleration is:

\[
a_c=\frac{v^2}{r}
\]

In the ideal circular two-body case, gravitational acceleration supplies this centripetal acceleration:

\[
\frac{v^2}{r}=\frac{GM}{r^2}
\]

Therefore:

\[
\boxed{v=\sqrt{\frac{GM}{r}}}
\]

This is the circular orbital speed around a much more massive central body.

### 5.1 Centripetal acceleration is not a second force

The word centripetal describes the inward direction of the acceleration required for circular motion. It is not an additional force that must be added to gravity in this example.

For a satellite in an ideal circular orbit, gravity is the force that provides the required centripetal acceleration.

This distinction prevents double-counting.

### 5.2 Why astronauts appear weightless

Astronauts aboard an orbiting spacecraft are not outside Earth's gravity. At orbital altitude, Earth's gravitational field is still substantial.

The spacecraft and astronauts are accelerating together in free fall. Because they are not being supported by a floor in the same way a person standing on the ground is supported, they experience apparent weightlessness.

The everyday sensation of weight is closely associated with support forces. Free fall removes that support force, even though gravity remains active.

## 6. Kepler's three laws: the observed pattern of planetary motion

Johannes Kepler formulated three laws from careful analysis of astronomical observations, including Tycho Brahe's planetary measurements.

These laws describe regularities in orbital motion.

### 6.1 Kepler's first law: elliptical orbits

> Each planet moves in an ellipse with the Sun at one focus.

An ellipse has two foci. The sum of the distances from any point on the ellipse to the two foci is constant.

The shape is described by eccentricity e:

\[
0\leq e<1
\]

for an ellipse.

- e = 0 describes a circle.
- A value closer to 1 describes a more elongated ellipse.

The Sun is not generally at the geometric center of the ellipse. It occupies one focus.

In a real multi-body system, the path is perturbed and the orbital ellipse is not perfectly fixed in orientation or shape over unlimited time. The Keplerian ellipse is the ideal two-body description.

### 6.2 Kepler's second law: equal areas in equal times

> A line joining a planet and the Sun sweeps out equal areas in equal intervals of time.

This means the planet moves faster when it is closer to the Sun and slower when it is farther away.

The closest point is perihelion; the farthest point is aphelion.

The area law is connected to conservation of angular momentum in a central-force model.

For a two-body system with no external torque, angular momentum is conserved. The radius vector therefore sweeps area at a constant rate.

### 6.3 Kepler's third law: period and orbit size

For an ideal two-body system, the orbital period T and semi-major axis a satisfy:

\[
T^2=\frac{4\pi^2}{G(m_1+m_2)}a^3
\]

Equivalently:

\[
\boxed{T^2\propto a^3}
\]

when the central mass and gravitational constant are fixed.

For a planet orbiting a star much more massive than the planet, the star's mass dominates the sum. The familiar simplified form is then a very good approximation.

Kepler's original form is often written as a proportionality for bodies orbiting the same central mass. Newton's theory generalizes the relation and identifies the role of both masses.

NASA's explanation of Kepler's laws emphasizes that the laws describe orbital geometry, changing speed, and the relation between period and orbit size. Newtonian gravitation explains why the ideal two-body relations hold.

## 7. Deriving the circular orbital period

We can derive the circular-orbit period from the same alignment of gravity and circular acceleration.

For a circular orbit:

\[
\frac{v^2}{r}=\frac{GM}{r^2}
\]

The orbital speed is distance traveled per period:

\[
v=\frac{2\pi r}{T}
\]

Substitute:

\[
\frac{1}{r}\left(\frac{2\pi r}{T}\right)^2
=\frac{GM}{r^2}
\]

Simplify:

\[
\frac{4\pi^2r}{T^2}=\frac{GM}{r^2}
\]

Therefore:

\[
T^2=\frac{4\pi^2}{GM}r^3
\]

For a circular orbit, the radius is also the semi-major axis, so this is the circular special case of Kepler's third law when the orbiting body's mass is negligible compared with M.

The derivation makes the relationship explicit: gravitational acceleration, circular motion, and orbital period are not separate coincidences in this ideal model.

## 8. Orbital energy and escape

In Newtonian mechanics, the total mechanical energy of a two-body orbit can be expressed using kinetic and gravitational potential energy.

For a test mass m orbiting a much larger mass M:

\[
E=\frac{1}{2}mv^2-\frac{GMm}{r}
\]

The gravitational potential energy is taken to be zero at infinite separation.

The sign of the total energy classifies the ideal trajectory:

- E < 0: bound orbit, elliptical in the ideal two-body problem;
- E = 0: parabolic escape trajectory;
- E > 0: hyperbolic unbound trajectory.

### 8.1 Escape speed

Escape speed is the minimum speed, at a given radius in the ideal model, needed to reach infinite separation with zero remaining speed:

\[
\frac{1}{2}mv_{\text{esc}}^2-\frac{GMm}{r}=0
\]

Solving:

\[
\boxed{v_{\text{esc}}=\sqrt{\frac{2GM}{r}}}
\]

The test mass cancels again.

This is an ideal result. Real launch trajectories are affected by atmosphere, rotation, thrust direction, other bodies, and energy losses.

### 8.2 Escape speed is not the same as leaving a planet's influence

Gravity does not have a sharp outer edge. Escape speed describes a specific energy condition in the ideal Newtonian model, not a boundary beyond which gravity ceases to act.

## 9. The two-body model and real orbital systems

The two-body problem has an exact mathematical solution under its assumptions. Real systems contain more than two interacting bodies.

Examples of additional influences include:

- gravitational attraction from other planets and moons;
- the nonspherical shape of a planet or star;
- tidal deformation;
- atmospheric drag for low-orbiting satellites;
- solar radiation pressure;
- outgassing or thrust from spacecraft;
- and relativistic corrections.

These influences can change an orbit's size, shape, orientation, or timing.

### 9.1 Perturbations

A perturbation is a smaller influence considered in relation to a reference model.

For example, a satellite's orbit may be approximated first by a two-body Earth-centered orbit. Earth's equatorial bulge then produces additional effects, including gradual changes in the orientation of the orbital plane and the location of the closest point.

The two-body model is not useless because it is incomplete. It provides a reference solution against which additional effects can be calculated and measured.

### 9.2 The many-body problem

When three or more bodies interact gravitationally, the equations are generally coupled. There is no single simple closed-form solution that works for every initial condition.

Numerical integration is commonly used to predict trajectories. The calculation advances the positions and velocities in small time steps according to the equations of motion.

A numerical trajectory must be checked for:

- time-step sensitivity;
- numerical error;
- appropriate initial conditions;
- correct masses and units;
- and whether relevant forces have been included.

A smooth plotted orbit is not by itself evidence that the model is accurate.

## 10. Where Newton's model reaches its limits: general relativity

Newtonian gravitation is extraordinarily successful in many applications. It is not the most complete current theory of gravity.

In general relativity, gravity is described through the geometry of spacetime. Matter and energy are related to spacetime curvature, and freely falling bodies follow paths called geodesics in that geometry.

This differs conceptually from Newton's description of gravity as a force acting across space.

### 10.1 When is Newtonian gravity adequate?

Newtonian mechanics is usually an excellent approximation when:

- gravitational fields are not extremely strong;
- speeds are much smaller than the speed of light;
- the required precision does not demand relativistic corrections.

This covers a wide range of everyday mechanics, many planetary calculations, and many engineering applications.

### 10.2 When are relativistic corrections necessary?

Relativistic effects become important when precision is high or gravitational fields and speeds make the Newtonian approximation insufficient.

Examples include:

- the detailed precession of Mercury's orbit;
- precision timing and navigation systems;
- compact objects such as neutron stars and black holes;
- gravitational-wave observations.

### 10.3 Mercury's perihelion

Mercury's orbit is not a perfectly closed ellipse. The direction of its closest approach to the Sun shifts over time. This is called perihelion precession.

Most of the precession is accounted for by Newtonian gravitational effects from other planets and other known contributions. A remaining component is explained by general relativity.

NASA describes how observations of Mercury, including radio-tracking data from the MESSENGER mission, help study this relativistic contribution.

This is an important example of scientific correction: Newton's theory was not discarded as useless. Its domain was identified, and a more comprehensive theory explained a residual effect that the Newtonian model alone did not fully account for.

**Self-correction:** It is misleading to say that Newtonian gravity is simply wrong. It is a highly accurate approximation within its domain. General relativity includes effects that Newtonian gravity does not describe.

## 11. What does ALIGNMENT mean in orbital mechanics?

In this investigation, alignment is not a claim that every orbit is geometrically aligned in one direction. It describes the precise relationship among a defined system, a reference frame, the governing model, and observed motion.

The relevant alignment questions are:

1. What bodies are included in the system?
2. Which reference frame describes their positions and velocities?
3. Which masses and forces are included?
4. What initial conditions are supplied?
5. What trajectory does the model predict?
6. What do observations actually record?
7. What residual difference remains between prediction and observation?
8. Can that difference be explained by measurement uncertainty, omitted influences, or a more complete theory?

A model is aligned with observations to the degree that its predictions agree with measured behavior within the stated uncertainty and domain.

### 11.1 Residuals are evidence, not inconveniences

Suppose a model predicts a position \(\mathbf r_{\text{model}}(t)\), while an observation gives \(\mathbf r_{\text{obs}}(t)\).

The residual is:

\[
\Delta\mathbf r(t)=\mathbf r_{\text{obs}}(t)-\mathbf r_{\text{model}}(t)
\]

A residual can arise from measurement uncertainty, inaccurate initial conditions, neglected forces, or a limitation in the model.

A disciplined investigation does not automatically label every residual as instrument error. It asks which explanation best fits the pattern, scale, and reproducibility of the discrepancy.

## 12. A practical orbital investigation protocol

The following is a proposed protocol for examining an orbit using published or newly collected observations. No new orbital measurement is claimed to have been performed for this document.

### 12.1 Define the target and system

Record:

- the orbiting body or spacecraft;
- the primary body;
- other bodies likely to contribute significant perturbations;
- the observation interval;
- the coordinate frame;
- and the time standard.

Do not compare positions expressed in different reference frames as if they were directly interchangeable.

### 12.2 Collect observations

Use a reliable ephemeris, tracking record, or astrometric dataset. Record:

- observation source;
- time stamps;
- coordinate frame;
- units;
- stated measurement uncertainty;
- and any data-processing assumptions.

A plotted trajectory without provenance and uncertainty is not enough for a quantitative test.

### 12.3 Build a baseline two-body model

Use the primary and orbiting masses, gravitational parameter, and initial position and velocity.

For a two-body model, the relative acceleration is:

\[
\ddot{\mathbf r}
=-\frac{G(m_1+m_2)}{r^3}\mathbf r
\]

where \(\mathbf r\) is the relative position vector.

For a small orbiting mass around a much larger primary, the sum can often be approximated by the primary mass alone.

### 12.4 Predict and compare

Calculate predicted positions over the observation interval.

Compare predictions with observations in the same reference frame and time standard.

Report residuals and uncertainty. Do not simply state that a plotted line appears to fit.

### 12.5 Add perturbations one at a time

Where residuals warrant it, add relevant influences such as:

- another body's gravity;
- the primary body's nonspherical gravity field;
- atmospheric drag;
- solar radiation pressure;
- or relativistic corrections.

Record whether each added term improves agreement and whether the improvement is larger than the measurement uncertainty.

### 12.6 Test robustness

Vary initial conditions within their uncertainties, adjust numerical step size, and compare with an independent calculation or trusted ephemeris when possible.

A model that only fits after undocumented parameter adjustments is not a strong witness.

### 12.7 Report the limits

State which effects were omitted, the interval over which the model is reliable, and the precision supported by the data.

## 13. The GUA-W alignment analysis

| Witness question | Finding for gravity and orbital mechanics |
|---|---|
| **What is the system?** | A defined set of masses, such as a planet and star or satellite and planet. |
| **What is the boundary?** | Which bodies and physical influences are included in the calculation. |
| **What is the reference?** | A specified coordinate frame, time standard, and initial state. |
| **What is the relationship?** | In Newtonian gravity, force depends on the product of masses and inverse square of separation. |
| **What is transformed?** | Positions and velocities evolve under the equations of motion. |
| **What is observed?** | Positions, velocities, periods, orbital elements, and their changes over time. |
| **What is the model?** | Newtonian mechanics for its valid domain; general relativity where relativistic effects matter. |
| **What is the witness?** | Astronomical observations, spacecraft tracking, laboratory measurements, and reproducible model predictions. |
| **What could challenge the model?** | Systematic residuals, omitted perturbations, inaccurate parameters, or effects beyond the model's domain. |
| **What is the limit?** | A two-body approximation is not a complete description of a many-body, dissipative, or relativistic system. |

The central ALIGNMENT finding is:

> **Orbital prediction aligns a defined physical system and reference frame with a gravitational model and measured motion. Agreement must be assessed within uncertainty and the model's stated domain; residuals can reveal missing influences or the need for a more complete theory.**

## 14. Findings: what is established, supported, open, and unsupported?

### Established mathematically within Newtonian mechanics

- The inverse-square gravitational force law leads to the Newtonian two-body equations of motion.
- The ideal two-body problem produces conic-section trajectories.
- Bound two-body orbits are elliptical, with circles as a special case.
- Conservation of angular momentum produces equal areas swept in equal times for a central-force orbit.
- The two-body equations yield the generalized Kepler third-law relation:
  \[
  T^2=\frac{4\pi^2}{G(m_1+m_2)}a^3
  \]
- Circular orbital speed and ideal escape speed follow from the force and energy equations.

### Supported by observation and experiment

- Planetary and satellite motions are described accurately by Newtonian orbital mechanics for many practical purposes.
- Astronomical observations support Kepler's orbital regularities.
- Spacecraft tracking and planetary observations allow orbital models to be tested at high precision.
- Relativistic effects are required to explain some precise observations, including the relativistic component of Mercury's perihelion precession.
- The Newtonian gravitational constant is experimentally measured and carries stated uncertainty.

### Supported but conditional interpretation

- A two-body model is a useful baseline for many orbital systems.
- Perturbation methods and numerical integration can extend predictions to more complex systems.
- Newtonian gravity is an excellent approximation in weak fields and at speeds small compared with the speed of light.
- General relativity provides a more comprehensive description of gravity and reduces to Newtonian behavior in the appropriate limit.

### Open questions and active research areas

- How can gravity be reconciled with quantum theory in a complete theory of quantum gravity?
- How can gravitational models be tested most precisely in strong-field environments?
- How do uncertain mass distributions and small perturbations affect long-term orbital predictions?
- How can observations distinguish among competing models of unseen mass or additional gravitational effects?
- What are the limits of long-term predictability in complex many-body systems?

### Unsupported conclusions from this investigation alone

- That gravity is absent in orbit.
- That every orbit is circular or a perfect fixed ellipse.
- That Kepler's three laws, without modification, describe every many-body system.
- That Newtonian gravity is exact under all conditions.
- That general relativity makes Newtonian mechanics useless.
- That a numerical simulation is automatically an observation.
- That agreement with an orbital model, by itself, establishes a theological conclusion.

## 15. Conclusion: the alignment of gravity, motion, and observation

We began with a question about the relationship between gravitational interaction and orbital motion.

The Newtonian model gives a precise account of how masses attract and how that interaction changes motion. In the ideal two-body problem, it explains Kepler's laws and derives relationships among orbital size, period, speed, and energy.

The model's power comes with a boundary. Real systems contain additional bodies and influences. At sufficient precision, and in stronger gravitational settings, general relativity is required.

The central finding for ALIGNMENT is:

> **A reliable orbital explanation requires a defined system, a stated reference frame, initial conditions, an appropriate gravitational model, and comparison with measured motion. The strength of the conclusion is limited by the evidence and the domain of the model.**

The Witness method requires us to distinguish:

- an orbit from the absence of gravity;
- mass from weight;
- G from local g;
- an ideal two-body solution from a real many-body system;
- a coordinate description from an absolute viewpoint;
- a mathematical prediction from a measurement;
- a residual from an assumed error;
- Newtonian approximation from general relativity;
- and a successful model from a complete explanation of every gravitational phenomenon.

The evidence does not ask us to choose between useful approximation and scientific correction. It shows why both are necessary.

## 16. Connection to the continuing Science sequence

The first eight investigations now examine different forms of order and relationship:

- **Investigation 001 — π:** a constant ratio in Euclidean circle geometry.
- **Investigation 002 — φ:** a proportion connected to the golden angle and certain plant arrangements.
- **Investigation 003 — e:** the relationship between a quantity and a rate of change proportional to that quantity.
- **Investigation 004 — Symmetry and invariance:** properties preserved under specified transformations.
- **Investigation 005 — Fractals and self-similarity:** structural relationships measured across changing scales.
- **Investigation 006 — Fibonacci sequence and φ:** a recurrence whose consecutive ratios converge to the golden ratio.
- **Investigation 007 — The Mandelbrot set:** complex iteration classifies parameters by bounded or escaping behavior.
- **Investigation 008 — Gravity and orbital mechanics:** gravitational models relate mass, reference frame, initial conditions, and measured trajectories.

The next subject on the First Science Study map is **electromagnetism**. It should begin by defining electric charge, electric and magnetic fields, reference frames, and the measurable relationships among charges, currents, and fields. The investigation should distinguish electrostatics, magnetostatics, changing fields, and electromagnetic waves rather than treating them as one undifferentiated phenomenon.

---

## References and further reading

1. NASA Science, “Orbits and Kepler's Laws.” An overview of elliptical orbits, equal-area motion, orbital periods, and the relation between Kepler's laws and Newtonian gravitation. https://science.nasa.gov/solar-system/orbits-and-keplers-laws/

2. NASA, *Basics of Space Flight*, Chapter 3, “Gravity & Mechanics.” Includes gravitation, Newton's principles, acceleration in orbit, Kepler's laws, and tidal forces. https://science.nasa.gov/learn/basics-of-space-flight/chapter3-1/ and https://science.nasa.gov/learn/basics-of-space-flight/chapter3-2/ and https://science.nasa.gov/learn/basics-of-space-flight/chapter3-3/

3. National Institute of Standards and Technology (NIST), “CODATA Value: Newtonian constant of gravitation.” Recommended value and uncertainty. https://physics.nist.gov/cgi-bin/cuu/Value?bg

4. NIST, “How Do You Measure the Strength of Gravity?” A description of laboratory measurement of G and the experimental challenges. https://www.nist.gov/how-do-you-measure-it/how-do-you-measure-strength-gravity

5. NASA, “NASA Team Studies Middle-aged Sun by Tracking Motion of Mercury.” Explains observations of Mercury's perihelion precession and the relativistic contribution. https://www.nasa.gov/missions/nasa-team-studies-middle-aged-sun-by-tracking-motion-of-mercury/

6. Jet Propulsion Laboratory, *Fundamentals of Orbital Mechanics*, Chapter 7, “Orbital Mechanics.” Technical reference on two-body motion, Newtonian gravity, and orbital equations. https://spsweb.fltops.jpl.nasa.gov/portaldataops/mpg/MPG_Docs/MPG%20Book/Release/Chapter7-OrbitalMechanics.pdf

**Source discipline:** The equations in this investigation are mathematical consequences of stated Newtonian assumptions. Kepler's laws summarize observed orbital regularities and follow from the ideal Newtonian two-body model. Real orbital systems require attention to perturbations and measurement uncertainty. General relativity is the broader theory of gravitation; Newtonian mechanics remains an accurate approximation in its appropriate domain. No new orbital observations or original experiments are claimed here.
