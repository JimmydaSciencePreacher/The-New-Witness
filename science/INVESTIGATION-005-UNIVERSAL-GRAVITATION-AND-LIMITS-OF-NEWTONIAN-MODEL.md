# Scientific Investigation 005
## Universal Gravitation: What Does the Law of Gravity Describe, What Does It Predict, and How Did the Model Change?

**Research field:** Classical mechanics, astronomy, geophysics, and gravitational physics  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Fifth focused investigation; Newton's gravitational law is distinguished from Newton's laws of motion, measured gravitational behavior, orbital predictions, and the later account supplied by general relativity.

---

## 1. The question before us

Investigation 004 examined Newton's three laws of motion. We now examine a separate but closely related part of classical mechanics: **Newton's law of universal gravitation**.

The central question is:

> **What does Newton's law of universal gravitation describe, what does it predict, and how did the scientific model change when general relativity was developed?**

We will examine the relationship between mass, distance, and gravitational attraction; the distinction between the universal gravitational constant G and the local acceleration due to gravity g; the motion of planets and satellites; and the evidence used to test gravitational models.

We must keep one distinction clear from the beginning:

**Newton's three laws of motion and Newton's law of universal gravitation are not the same law.**

Newton's laws of motion describe how forces relate to changes in motion. The law of universal gravitation specifies a mathematical relationship for the gravitational attraction between masses. Used together, they allow predictions about falling bodies and orbital motion.

Our governing commitment remains:

**We do not make the evidence fit GUA-W. We use GUA-W to investigate what the evidence actually witnesses.**

## 2. Define the subject: what is gravitation?

Gravitation is the physical interaction associated with mass and energy. In Newtonian mechanics, it is described as an attractive force between bodies with mass.

Newton's major achievement was to provide one mathematical law that could describe both familiar falling objects near Earth and the motions of astronomical bodies. The same mathematical relationship could be applied to an apple falling, the Moon orbiting Earth, and planets orbiting the Sun.

This was a major unification in the history of physical science. But the word *unification* must not cause us to skip the evidence. We need to ask what the law states and how it is tested.

### 2.1 Newton's law of universal gravitation

For two point masses, or for spherically symmetric bodies treated as if their mass were concentrated at their centers, the magnitude of the gravitational force is:

\[
F=G\frac{m_1m_2}{r^2}
\]

where:

- F is the magnitude of the gravitational force;
- G is the universal gravitational constant;
- \(m_1\) and \(m_2\) are the masses;
- r is the distance between the centers of the two masses.

The force acts along the line joining the two masses and is attractive in Newton's theory.

In vector form, let \(\vec r_1\) and \(\vec r_2\) be the position vectors of masses \(m_1\) and \(m_2\). The force on mass 1 due to mass 2 is:

\[
\vec F_{1\leftarrow2}=G\frac{m_1m_2}{|\vec r_2-\vec r_1|^3}(\vec r_2-\vec r_1)
\]

The denominator is the cube of the separation because the displacement vector in the numerator supplies one factor of distance; the force magnitude therefore varies as \(1/r^2\). The force on mass 2 due to mass 1 is equal in magnitude and opposite in direction. These are forces on different bodies, consistent with Newton's third law.

**Model boundary:** this point-mass equation is exact for point masses. For extended bodies, the net force is found by summing or integrating the contributions from their mass elements. The shell theorem makes the point-mass result exact outside a spherically symmetric mass distribution; inside such a distribution, the field depends on the enclosed mass and is not generally \(GM/r^2\) using the total mass.

### 2.2 What the inverse-square relationship says

The law states two proportional relationships:

1. If one mass doubles while the other mass and distance remain unchanged, the force doubles.
2. If the distance doubles while both masses remain unchanged, the force becomes one quarter as large.

In general:

\[
F\propto m_1m_2
\]

and

\[
F\propto\frac{1}{r^2}
\]

The inverse-square relationship is not a statement that gravity suddenly ends at a particular distance. In Newton's model, the attraction decreases with distance and approaches zero as distance becomes indefinitely large.

The geometry helps make the inverse-square form intelligible: the area of a sphere centered on a point source is \(4\pi r^2\). A hypothetical isotropic influence distributed uniformly over those spherical surfaces has its intensity per unit area decrease as \(1/r^2\). This is a useful geometric picture of why inverse-square laws occur. It is **not by itself a derivation of gravitation**: the sphere-area argument does not establish that gravity must obey this law. The gravitational relationship is a physical law supported by observation and incorporated into Newtonian theory.

The equation is exact within the idealized Newtonian point-mass model. Real systems require attention to shape, mass distribution, nearby bodies, and the accuracy required. For an extended body, the net force is an integral over its mass distribution; the shell theorem permits a spherically symmetric body to be treated as a point mass for exterior points, but does not license that simplification for arbitrary irregular bodies.

## 3. G is not g

This distinction is essential.

**G** is the universal gravitational constant appearing in Newton's law:

\[
G\approx6.6743\times10^{-11}\;
\text{N}\,\text{m}^2/\text{kg}^2
\]

It is a constant used in the Newtonian gravitational model.

**g** is the local acceleration due to gravity. Near Earth's surface, its familiar approximate value is:

\[
g\approx9.8\;\text{m}/\text{s}^2
\]

The value of g varies with location, altitude, latitude, local geology, and the rotation and shape of Earth. It is not the same universal constant as G.

The displayed value of G is a rounded working value, not an exact number. The 2022 CODATA recommended value is \(6.67430(15)\times10^{-11}\;\text{m}^3\,\text{kg}^{-1}\,\text{s}^{-2}\), where the parenthetical digits express the standard uncertainty in the final quoted digits. Because precision determinations of G show appreciable scatter, a careful calculation should identify the value and uncertainty set it uses rather than imply that all experiments produce exactly the same result. NIST maintains the CODATA recommendations and the underlying references. [8]

### 3.1 Deriving g from Newton's law

For an object of mass m near a spherical Earth of mass M and radius r, Newton's gravitational law gives:

\[
F=G\frac{Mm}{r^2}
\]

Newton's second law gives:

\[
F=ma
\]

Equating the magnitudes for gravitational acceleration:

\[
ma=G\frac{Mm}{r^2}
\]

Cancel m:

\[
a=G\frac{M}{r^2}
\]

At Earth's surface, this acceleration is approximately g:

\[
g=G\frac{M_E}{R_E^2}
\]

The small object's mass cancels. This is why, in the idealized model and when air resistance is negligible, objects of different masses have the same gravitational acceleration at the same location.

The cancellation is mathematical. Real falling objects may not behave identically when air resistance, buoyancy, shape, or other forces matter.

### 3.1.1 Inertial mass and gravitational mass

Investigation 004 used mass as the measure of inertia in Newtonian mechanics. Gravitation introduces a second role for mass:

- **Inertial mass** \(m_i\) measures resistance to acceleration in \(\vec F=m_i\vec a\).
- **Passive gravitational mass** \(m_p\) measures how strongly a body responds to an external gravitational field, through \(\vec F_g=m_p\vec g\).
- **Active gravitational mass** describes the strength of the gravitational field a body produces in Newtonian theory.

For a freely falling test body, these equations give:

\[
\vec a=\frac{m_p}{m_i}\vec g
\]

If passive gravitational mass and inertial mass are equal in the same units, the ratio is one and the idealized free-fall acceleration is independent of the test body's composition and mass. Newtonian mechanics treats this equality as an empirical fact used in the theory; precision experiments test how accurately it holds.

The equivalence principle is central to the development of general relativity. The weak equivalence principle states that freely falling test bodies with different compositions follow the same trajectories in a given gravitational field when non-gravitational influences are controlled. The MICROSCOPE satellite mission compared co-located titanium-alloy and platinum-alloy test masses in orbit. Its final analysis found no violation and constrained the Eötvös parameter to \(\eta=[-1.5\pm2.3\,\text{(stat)}\pm1.5\,\text{(syst)}]\times10^{-15}\) at one standard deviation in the statistical uncertainty. This is a quantitative experimental result with stated statistical and systematic uncertainties, not a claim of absolute proof. [7] This is experimental support for an equivalence, not a proof that inertial and gravitational mass are conceptually identical in every theory. [7]

**Important distinction:** the cancellation of a test mass in the Newtonian equation is a mathematical consequence once the mass-equivalence assumption is made. The empirical equality itself is a physical claim tested by experiment.

### 3.2 Mass and weight revisited

Mass is measured in kilograms. Weight is a force, measured in newtons.

Near Earth's surface:

\[
W=mg
\]

An object's mass does not change merely because it is taken to the Moon. Its weight changes because the local gravitational field differs.

Also, a scale reading in an accelerating elevator can differ from the gravitational force alone. A scale measures a contact force, often called apparent weight, not a direct reading of mass.

## 4. A worked example: gravitational attraction between two one-kilogram masses

Suppose two point masses each have a mass of 1 kg and their centers are 1 m apart.

Using:

\[
F=G\frac{m_1m_2}{r^2}
\]

we obtain:

\[
F=(6.6743\times10^{-11})
\frac{(1)(1)}{1^2}
\]

Therefore:

\[
F\approx6.6743\times10^{-11}\;\text{N}
\]

The force is extraordinarily small. It is difficult to measure directly without carefully designed equipment and protection from disturbances.

This example shows why gravitational attraction between ordinary objects is usually unnoticed in daily life, even though it is part of the Newtonian model.

### 4.1 Dimensional check

The SI unit of \(G\) is:

\[
[G]=\text{N}\,\text{m}^2\,\text{kg}^{-2}
=\text{m}^3\,\text{kg}^{-1}\,\text{s}^{-2}
\]

Substituting into \(Gm_1m_2/r^2\) gives:

\[
\frac{(\text{m}^3\,\text{kg}^{-1}\,\text{s}^{-2})(\text{kg})(\text{kg})}{\text{m}^2}
=\text{kg}\,\text{m}\,\text{s}^{-2}=\text{N}
\]

The dimensions are those of force. This confirms dimensional consistency, not by itself the physical truth of the law.

### 4.2 A worked uncertainty estimate (hypothetical)

Suppose each mass is measured as \(1.000\pm0.001\,\text{kg}\), and their center separation is \(1.000\pm0.001\,\text{m}\). Treat the stated standard uncertainties as independent, and use the rounded value of G with its uncertainty neglected for this illustrative calculation. For

\[
F=Gm_1m_2r^{-2}
\]

first-order relative uncertainty propagation gives:

\[
\left(\frac{u(F)}{F}\right)^2\approx
\left(\frac{u(m_1)}{m_1}\right)^2+
\left(\frac{u(m_2)}{m_2}\right)^2+
\left(2\frac{u(r)}{r}\right)^2
\]

Thus the relative standard uncertainty is approximately \(0.00245\), or \(0.245\%\). For the predicted force above, this corresponds to approximately:

\[
F=(6.6743\pm0.0164)\times10^{-11}\,\text{N}
\]

This is a hypothetical propagation exercise, not an experimental result. A real uncertainty budget must include uncertainty in G, calibration, alignment, shape and dimensions, environmental disturbances, correlations, and systematic effects. The approximation also assumes the uncertainties are small enough for linear propagation.

**What this calculation establishes:** the predicted force under the stated idealized assumptions.

**What it does not establish:** that this particular pair of masses was measured in an experiment. This is a calculation from the law and the stated values.

## 5. How was the gravitational constant measured?

Newton's law contains G, but Newton did not determine its modern experimental value.

In the late eighteenth century, Henry Cavendish performed a famous torsion-balance experiment. Small masses were suspended from a thin fiber. Nearby larger masses exerted a tiny gravitational attraction, twisting the fiber. The resulting deflection could be measured.

The experiment provided a way to determine the mean density of Earth from the measured gravitational attraction between laboratory masses and the known gravitational acceleration near Earth's surface. The modern gravitational constant \(G\) can then be inferred when Earth's mass and other quantities are expressed in the Newtonian framework. It is common in modern summaries to describe Cavendish's work as a measurement of G, but historically his stated aim was to determine Earth's density; we should preserve that historical distinction. [5]

The historical description is often called “weighing the Earth,” because a measured value of G, together with Earth's measured surface acceleration and radius, allows Earth's mass to be calculated.

A simplified rearrangement is:

\[
M_E=\frac{gR_E^2}{G}
\]

The experiment did not involve placing Earth on a scale. It measured a small gravitational interaction and used the result, together with terrestrial measurements and Newtonian theory, to infer Earth's mean density. Later treatments recast the experiment as a determination of G. [5]

### 5.1 Why the experiment matters

The Cavendish experiment is important because it moved the gravitational law beyond observations of the sky and falling objects. It tested gravitational attraction between ordinary laboratory masses.

The measurement is difficult because the gravitational force between small objects is extremely weak. Vibrations, nearby moving masses, temperature changes, electrostatic effects, fiber properties, and imperfect knowledge of the apparatus geometry can affect the result. The torsion balance converts a tiny gravitational torque into a measurable angular deflection; calibration of the torsion constant and careful modeling of the source-mass geometry are essential.

The lesson is methodological: a small effect can be measured when the system is carefully isolated, the apparatus is understood, and the expected signal is distinguished from possible sources of error.

### 5.1.1 A current measurement and an important caution

The measurement problem has not disappeared. In a 2026 publication, NIST researchers reported a redetermination using a replication of the BIPM torsion-balance apparatus. They reported:

\[
G=(6.67387\pm0.00038)\times10^{-11}\;\text{m}^3\,\text{kg}^{-1}\,\text{s}^{-2}
\]

The peer-reviewed paper reports a relative standard uncertainty of \(5.7\times10^{-5}\) and a result lower by \(2.5\times10^{-4}\) (relative) than the earlier BIPM determination. NIST's April 2026 news release independently reports the same central value, \(6.67387\times10^{-11}\). However, the abstract displayed on NIST's publication-record webpage currently gives a different value, \((6.67366\pm0.00020)\times10^{-11}\), with a different uncertainty. This appears to be an inconsistency between NIST's own web presentations of the publication; the peer-reviewed article's abstract and final combined result, and NIST's news release, agree on \((6.67387\pm0.00038)\times10^{-11}\). We therefore use the peer-reviewed result and document the conflicting landing-page abstract rather than treating it as a second confirmed experimental result. Neither individual determination by itself replaces the CODATA recommended value. [6, 13, 14] Its importance is that even a carefully replicated, high-precision experiment leaves researchers comparing methods, apparatus, systematic effects, and reproducibility.

The rounded value used in introductory calculations, \(6.6743\times10^{-11}\), is suitable for the worked example in this investigation. A precision experiment must state which recommended value or measured result it uses, its uncertainty, and the date or source of that value. [NIST's 2026 report](https://www.nist.gov/publications/redetermination-gravitational-constant-bipm-torsion-balance-nist) provides the specific experimental result; a NIST review explains the longstanding difficulty of measuring G precisely.

## 6. Gravity and orbital motion

A common misconception is that gravity acts on objects that are falling, but somehow stops acting on objects in orbit.

That is not the Newtonian account.

An orbiting satellite is continually accelerating under gravity. It is in continuous free fall around the body it orbits. Its sideways velocity carries it forward while gravitational acceleration continually changes the direction of its motion.

If a satellite could be given the correct sideways velocity and there were no significant disturbances, it would continue orbiting rather than falling straight down to the surface.

### 6.1 Circular orbital speed

For a small body of mass m in a circular orbit of radius r around a much larger mass M, gravity supplies the centripetal force required for circular motion.

Newtonian gravitational force:

\[
F_g=G\frac{Mm}{r^2}
\]

Centripetal force requirement:

\[
F_c=\frac{mv^2}{r}
\]

Set them equal:

\[
G\frac{Mm}{r^2}=\frac{mv^2}{r}
\]

Cancel m and simplify:

\[
v=\sqrt{\frac{GM}{r}}
\]

This predicts that, for a circular orbit around the same central mass, orbital speed decreases as orbital radius increases.

The mass of the orbiting object cancels in this idealized calculation. That does not mean the orbiting object's mass is irrelevant to every gravitational problem. If the two bodies have comparable masses, both orbit their common center of mass and the two-body equations must be used.

### 6.2 Orbital period

For a circular orbit, the distance traveled in one orbit is the circumference:

\[
2\pi r
\]

The period T is distance divided by speed:

\[
T=\frac{2\pi r}{v}
\]

Substitute the circular orbital speed:

\[
T=2\pi\sqrt{\frac{r^3}{GM}}
\]

Squaring both sides:

\[
T^2=\frac{4\pi^2}{GM}r^3
\]

This is the circular-orbit form of Kepler's third-law relationship for a small orbiting mass around a much larger central mass.

For elliptical orbits, the corresponding Newtonian two-body relation uses the semi-major axis a:

\[
T^2=\frac{4\pi^2}{G(M+m)}a^3
\]

When m is much smaller than M, M + m is often approximated by M.

### 6.3 What this predicts

The relationship predicts that orbital period squared is proportional to the cube of the orbit's semi-major axis for bodies orbiting the same central mass.

This connects a measurable orbital period and orbital size to the mass of the central body.

It also shows how mathematical relationships can be used to infer quantities that are difficult to measure directly.

### 6.4 Numerical orbital prediction: a low-Earth circular orbit

Consider an idealized circular orbit 400 km above Earth's mean radius. Use \(M_E=5.9722\times10^{24}\,\text{kg}\), \(R_E=6.371\times10^6\,\text{m}\), and \(G=6.6743\times10^{-11}\,\text{m}^3\,\text{kg}^{-1}\,\text{s}^{-2}\). The orbital radius measured from Earth's center is:

\[
r=R_E+h=6.771\times10^6\,\text{m}
\]

The circular speed predicted by Newtonian gravitation is:

\[
v=\sqrt{\frac{GM_E}{r}}\approx7.67\times10^3\,\text{m/s}
\]

The period is:

\[
T=2\pi\sqrt{\frac{r^3}{GM_E}}\approx5.54\times10^3\,\text{s}\approx92.4\,\text{min}
\]

This is an ideal two-body estimate. It omits atmospheric drag, Earth's oblateness, variations in Earth's gravity field, the Moon and Sun, and orbital maneuvers. It is not a prediction of the exact orbit of a named spacecraft. The calculation illustrates how a measured central mass and orbital radius generate testable speed and period predictions.

## 7. Kepler's laws and Newton's explanation

Before Newton published his law of universal gravitation, Johannes Kepler had formulated three laws describing planetary motion from astronomical observations.

In simplified form:

1. **First law:** Planets move in ellipses, with the Sun at one focus.
2. **Second law:** A line from the Sun to a planet sweeps out equal areas in equal times.
3. **Third law:** The square of a planet's orbital period is proportional to the cube of the semi-major axis of its orbit.

Newton showed how an inverse-square gravitational force, combined with his laws of motion, could account for these orbital relationships in the idealized two-body problem.

This is an important distinction in the history of science:

- Kepler described regularities in observed planetary motion.
- Newton supplied a dynamical theory that connected those regularities to a proposed gravitational interaction.
- Later measurements and theoretical developments tested and refined the model.

Newton did not simply invent the planetary observations. The observations and mathematical patterns preceded his gravitational synthesis.

## 8. Gravity as a field

The gravitational field is a way to describe the gravitational influence associated with a mass at locations around it.

For a spherical body of mass M, outside the body, the magnitude of the Newtonian gravitational field is:

\[
g(r)=G\frac{M}{r^2}
\]

The field points toward the mass. In vector form, for a point source at the origin:

\[
\vec g(\vec r)=-\frac{GM}{r^2}\hat r
\]

where \(\hat r\) points radially outward, so the minus sign indicates attraction toward the source. A test mass m placed in that field experiences a force:

\[
\vec F=m\vec g
\]

The field description is useful because it separates the source of the gravitational field from the response of an object placed within it.

### 8.1 What a field description adds

Instead of calculating the force between every possible pair of objects from the beginning, we can describe the field produced by a mass distribution and then calculate the force on another object.

For multiple sources in Newtonian theory, the resulting gravitational field is obtained by vector addition of the individual fields. This is the principle of superposition.

The gravitational potential per unit test mass for a point source, taking zero potential at infinity, is:

\[
\phi(r)=-\frac{GM}{r}
\]

The corresponding potential energy of a test mass m is:

\[
U(r)=m\phi(r)=-\frac{GMm}{r}
\]

The negative sign reflects the chosen zero at infinite separation and the fact that work must be supplied to separate two attracting masses to infinity. For a two-body system with finite masses, the mutual potential energy is \(-Gm_1m_2/r\). Potential energy is a property of the interacting system, not a force acting on one object. The field is related to potential by \(\vec g=-\nabla\phi\).

For complicated bodies, the field depends on their mass distribution. The simple inverse-square formula using center-to-center distance applies exactly to point masses and to spherically symmetric bodies outside them. It is not automatically exact for every irregular object at every separation.

## 9. Tides: gravity is not identical at every point

The Moon and Sun both exert gravitational attraction on Earth. But the gravitational pull is not exactly the same at every point across Earth's diameter.

This difference in gravitational acceleration across an extended body produces **tidal effects**.

Tides are not simply caused by the Moon “pulling the ocean upward” as if the rest of Earth were unaffected. The gravitational field varies across Earth, and the differential effect relative to Earth's center contributes to tidal deformation and motion.

Tides occur in oceans, the solid Earth, and other extended bodies. Their observed pattern is also affected by coastlines, ocean depth, basin shape, Earth's rotation, and the positions of the Sun and Moon.

### 9.1 Why tides matter to our investigation

Tides demonstrate that the distribution and variation of a gravitational field matter, not merely the total attraction between two ideal point masses.

They also show why the system boundary must be carefully defined. To explain a real tide, we need more than the simple two-mass equation: we must consider Earth, Moon, Sun, the rotating Earth, and the response of oceans and solid ground.

The gravitational law is part of the explanation, but the full observed tide requires additional physical modeling.

## 10. How did the model change? Newton and Einstein

Newtonian gravitation is highly successful across a vast range of ordinary conditions. But it is not the final description of gravity.

In 1915, Albert Einstein completed the general theory of relativity. In this theory, gravitation is not described fundamentally as an ordinary force acting across a fixed background space. Matter and energy are related to the curvature of spacetime, and freely falling bodies follow paths determined by that geometry.

This is a different conceptual framework from Newton's action-at-a-distance force law.

### 10.1 What general relativity changed

In Newtonian gravity:

\[
F=G\frac{m_1m_2}{r^2}
\]

In general relativity, the gravitational field is described through spacetime geometry and Einstein's field equations. The full equations are beyond the scope of this introductory investigation.

The key point is not that Newton's equation became useless. In weak gravitational fields and at speeds much smaller than the speed of light, Newtonian gravity is often an excellent approximation to general relativity.

General relativity becomes important when greater precision is needed or when gravitational fields and velocities make Newtonian approximations inadequate. There is no universal single speed or field-strength threshold: the relevant question is whether the relativistic correction exceeds the error tolerance of the problem. In weak fields and slow-motion limits, general relativity reduces to Newtonian gravity to leading order. Newtonian gravity also assumes an instantaneous action across space, whereas relativistic changes in the gravitational field propagate causally at the speed of light in general relativity.

### 10.2 Evidence that required a broader model

Several observations are especially important:

- **Mercury's perihelion precession:** Newtonian calculations account for most of Mercury's orbital precession, but a small residual remained after known planetary effects were considered. General relativity accounts for the additional precession.
- **Deflection of light:** General relativity predicts that light follows paths affected by spacetime curvature. Gravitational lensing is observed in astronomy.
- **Gravitational time dilation:** Clocks at different gravitational potentials do not accumulate time at exactly the same rate. This has practical consequences, including in satellite navigation systems.
- **Gravitational waves:** General relativity predicts propagating disturbances in spacetime. Their direct detection provided a major test of the theory.

These are not all the same kind of evidence. Some involve orbital measurements, some light propagation, some clock comparisons, and some direct detection of spacetime disturbances. Each must be assessed using the relevant experimental and observational methods.

### 10.3 Does general relativity mean Newton was wrong?

The answer requires precision.

Newtonian gravity is not a universally exact theory. General relativity provides a more comprehensive description and succeeds in conditions where Newtonian gravity requires corrections.

But Newtonian gravity remains an effective model in its domain. Engineers and scientists continue to use it when its accuracy is sufficient.

A model can be limited without being worthless. A later theory can explain why an earlier model works so well under certain conditions while also predicting where it will fail.

**The correction is not to erase Newton's success. It is to state its domain accurately.**

## 11. What does the law explain—and what does it leave open?

Newton's law provides a quantitative relationship between masses, distance, and gravitational force. Combined with Newton's laws of motion, it predicts falling motion, orbital paths, and many gravitational interactions.

But the equation by itself does not answer every question about gravity.

It does not, on its own:

- explain why mass and energy gravitate;
- provide the modern spacetime account of gravitation;
- describe quantum gravity;
- account for every cosmological observation without additional theory and evidence;
- establish that every observed motion is caused only by gravity;
- prove a theological or metaphysical conclusion.

We must distinguish a law's predictive content from the deeper theoretical account of what gravity is.

In Newton's historical formulation, gravitational attraction was expressed mathematically without a complete mechanical account of how the attraction was transmitted. Newton was careful not to claim an unsupported mechanism. Later physics developed the field concept and, with general relativity, a different account based on spacetime geometry.

The appropriate conclusion is not that Newton's law says nothing about cause. It identifies a gravitational interaction and quantifies its predicted effects. But its mathematical form does not provide the complete modern account of gravitation.

## 12. GUA-W application: system, reference, relationship, and response

GUA-W is applied as an investigative architecture. It does not replace gravitational physics, orbital mechanics, observational astronomy, or experimental standards.

| GUA-W element | Application to universal gravitation |
|---|---|
| **System** | The bodies and gravitational environment being examined: for example, Earth and a satellite, or the Sun and a planet. |
| **Boundary** | Which masses, fields, and external influences are included in the calculation. |
| **Reference** | The chosen coordinate system, reference frame, distance reference, and gravitational model. |
| **Variables** | Mass, separation, gravitational constant, field strength, velocity, orbital radius, and time. |
| **Relationship** | Newton's inverse-square law relates gravitational force to the product of masses and inverse square of separation. |
| **Interaction** | The gravitational attraction between masses in Newtonian theory; spacetime curvature in general relativity. |
| **Response or behavior** | Falling, acceleration, orbital motion, tidal deformation, and other gravitational effects. |
| **Observable outcome** | Measured accelerations, orbital periods, trajectories, light deflection, clock-rate differences, and gravitational-wave signals. |
| **Test** | Laboratory measurements, astronomical observations, orbital predictions, precision timing, and comparison between Newtonian and relativistic predictions. |

In this study, **alignment** means the degree to which a defined gravitational model's predictions correspond to measured behavior under stated conditions.

The word does not mean that all forces share one mechanism, nor does it add a new physical force to the equations.

## 13. What has this investigation actually established?

### Established within Newtonian gravitational theory

- The gravitational force between two point masses is proportional to the product of their masses.
- The force is inversely proportional to the square of their separation.
- The force is attractive and acts along the line joining the masses.
- G is the universal gravitational constant in the Newtonian law.
- The local gravitational acceleration g depends on the source mass and distance in the idealized spherical model.
- The equality of inertial and gravitational mass is an empirical foundation of Newtonian free-fall predictions and a central testable feature of the equivalence principle.
- Gravitational potential energy for two point masses, with zero at infinite separation, is \(-Gm_1m_2/r\).
- Combining universal gravitation with Newton's laws of motion predicts many falling and orbital motions.
- Circular-orbit speed and period can be derived from the gravitational law and Newtonian dynamics.

### Supported by observation and experiment

- Gravitational effects are observed in falling bodies and astronomical motion.
- Laboratory torsion-balance experiments measure gravitational attraction between ordinary masses.
- Planetary and satellite trajectories are accurately predicted by Newtonian gravity in appropriate regimes.
- Tidal behavior is consistent with differential gravitational effects, alongside the dynamics of Earth and its oceans.
- Observations involving Mercury's orbit, light deflection, gravitational time dilation, and gravitational waves support general relativity.

### Supported interpretations, with qualifications

- Newton's law unified terrestrial and celestial gravitational descriptions within one mathematical framework.
- The law is highly accurate for many weak-field, low-speed applications.
- General relativity explains observations that require corrections to Newtonian gravity.
- Newtonian gravity remains useful as an approximation in its proper domain.

### Open questions

- What is the correct quantum description of gravity?
- How should gravity be integrated with quantum field theory?
- What is the full nature of dark matter and dark energy, and how do they relate to gravitational observations?
- Which gravitational measurements may reveal departures from general relativity?
- Why does the universe exhibit the mathematical structure described by gravitational theories?

### Unsupported claims from this investigation alone

- That G and g mean the same thing.
- That Newton's law is exact under every physical condition.
- That every orbit is perfectly circular.
- That gravity ceases to act on an orbiting satellite.
- That Newton's law by itself explains the ultimate nature or origin of gravity.
- That general relativity makes Newtonian mechanics useless.
- That the success of a gravitational model, by itself, proves a theological or metaphysical conclusion.

## 14. Applying the New Witness Questions

The New Witness questions must be answered directly and in the context of the investigation.

### 14.1 What system or subject is being examined?

The subject is universal gravitation: Newton's mathematical law describing the attractive interaction between masses, its use in predicting motion, and its relationship to the later theory of general relativity.

Example systems include two laboratory masses, an object near Earth's surface, Earth and its Moon, a planet and the Sun, or a satellite and the body it orbits.

Each system must be defined separately. A two-point-mass calculation is not automatically a complete model of a many-body astronomical system.

### 14.2 What is the reference?

The reference includes:

- the masses being examined;
- the distance between their centers or the appropriate geometric description;
- the coordinate system and reference frame;
- the value and units of G in the Newtonian model;
- the system boundary and any other significant masses;
- the initial conditions and accuracy required.

For general relativity, the reference also includes the spacetime geometry and the physical conditions needed to solve the relativistic field equations.

### 14.3 What relationship is described?

Newton's law states:

\[
F=G\frac{m_1m_2}{r^2}
\]

The corresponding gravitational field outside a spherical mass M is:

\[
g(r)=G\frac{M}{r^2}
\]

When combined with Newton's laws of motion, these relationships predict acceleration and trajectories.

General relativity describes gravitation through the relationship between matter-energy and spacetime curvature. It is not merely a different numerical value substituted for G.

### 14.4 What response or behavior is witnessed?

Observed gravitational behavior includes:

- objects accelerating toward Earth;
- the Moon orbiting Earth;
- planets orbiting the Sun;
- tides and tidal deformation;
- laboratory masses attracting one another;
- light paths being affected by gravitational fields;
- clocks accumulating time at different rates under different gravitational conditions;
- gravitational waves detected from distant astrophysical events.

The mechanisms and measurements differ by case. We must not treat every example as though it were one identical experiment.

### 14.5 What outcome is reported?

The theoretical outcome is that Newton's law, combined with Newton's laws of motion, provides quantitative predictions for many gravitational systems.

The experimental and observational outcome is that these predictions agree with a broad range of measurements in the Newtonian domain, while certain observations require general relativity for accurate explanation.

This investigation does not claim to have performed a Cavendish torsion-balance experiment, measured a planet's orbit, or detected gravitational waves. The MICROSCOPE result cited above is a published mission measurement, not a measurement performed by this project. The worked numerical example is a calculation from stated assumptions, not a new experiment.

### 14.6 What supports the conclusion?

The mathematical relationship is supported by its derivation and use in classical mechanics. Its physical application is supported by laboratory measurements of gravitational attraction, orbital observations, and the successful predictions of celestial mechanics.

General relativity is supported by multiple independent classes of evidence, including orbital precession, gravitational lensing, precision clock measurements, and gravitational-wave observations.

Useful foundations include OpenStax's university physics treatment of universal gravitation, orbital motion, tides, and Einstein's theory of gravity, together with primary observational and experimental sources for specific tests.

A particular claim should be supported by the specific measurement and its uncertainty, not by a general statement that “science has proved gravity.”

### 14.7 What challenges the conclusion, and what alternatives must be considered?

Challenges and limitations include:

- uncertainty in measured masses, distances, and gravitational parameters;
- whether inertial and gravitational mass remain equivalent within the precision of a test;
- assumptions about spherical symmetry, point masses, and the shell theorem;
- uncertainty in G, which remains comparatively difficult to determine precisely;
- irregular mass distributions and multiple gravitational sources;
- non-gravitational forces acting on satellites and planets;
- tidal and rotational effects;
- the need for relativistic corrections in high-precision or strong-field conditions;
- the lack of a confirmed complete quantum theory of gravity.

Alternative models must be compared against the same observations and precision requirements. A Newtonian approximation may be sufficient for one problem but inadequate for another.

### 14.8 What remains unknown or unestablished?

This investigation does not establish:

- the ultimate physical nature of gravity;
- a complete quantum theory of gravity;
- the final explanation of dark matter or dark energy;
- that Newtonian gravity is universally exact;
- why the universe is governed by mathematical relationships;
- a theological conclusion from gravitational behavior alone.

These questions require further scientific and, where appropriate, philosophical or theological investigation. The categories must not be confused.

### 14.9 Witness finding

**The mathematical witness is clear:** Newton's law relates gravitational attraction to the product of two masses and the inverse square of their separation.

**The experimental witness is broad:** gravitational attraction is measured in laboratories and observed in terrestrial and astronomical systems. Newtonian predictions work extremely well under appropriate conditions.

**The theoretical development is documented:** general relativity provides a broader account of gravitation and explains observations that require corrections to Newtonian theory.

**The interpretive boundary must be preserved:** a successful gravitational equation predicts measurable behavior, but it does not by itself establish the ultimate nature of gravity or answer every question about why the universe has the structure it does.

## 15. Conclusion

We began by asking what Newton's law of universal gravitation describes and what it actually establishes.

The law states that two masses attract one another with a force proportional to the product of their masses and inversely proportional to the square of the distance between them.

Combined with Newton's laws of motion, it explains and predicts a remarkable range of behavior: falling bodies, planetary orbits, satellite motion, and gravitational interactions between ordinary masses.

But careful investigation requires boundaries:

- G is not g.
- Mass is not weight.
- Newton's law of gravitation is not one of Newton's three laws of motion.
- An orbiting object is still under gravitational influence.
- Kepler's observed orbital regularities and Newton's dynamical explanation are related but historically distinct.
- Newtonian gravity has a defined domain of accuracy.
- General relativity provides a broader theory and is supported by independent observations.
- The ultimate nature of gravity, especially at quantum scales, remains an open scientific question.

We can now answer the question carried forward:

**Newton's law describes a measurable relationship and, with Newton's laws of motion, predicts the behavior of gravitational systems. General relativity later changed the theoretical account of what gravity is, while preserving Newtonian predictions as an excellent approximation in many ordinary conditions.**

The New Witness requires us to distinguish the mathematical law, the measured gravitational behavior, the model's domain, the theoretical interpretation, and what remains unknown.

**What we have witnessed is the predictive power and defined limits of Newtonian gravitation, together with the broader explanatory reach of general relativity—not proof that one equation answers every question about gravity.**

### Next investigation

A natural next step is to examine another foundational physical phenomenon whose mathematical description and physical interpretation have developed over time:

> **Scientific Investigation 006 — Light: Wave, Particle, Speed, and the Limits of Classical Description.**

We will examine what is measured when light travels, how classical wave theory describes it, what experiments revealed about its interaction with matter, and why modern physics describes light using quantum theory.

The central question will be:

**When experiments reveal different behaviors of light under different conditions, are we witnessing contradictions—or are we discovering that our earlier model described only part of the system?**

---

## References and further reading

1. OpenStax, *University Physics Volume 1*, Chapter 13: Gravitation — Newton's law, gravitational acceleration, orbital motion, Kepler's laws, tides, and Einstein's theory of gravity.  
   https://openstax.org/books/university-physics-volume-1/pages/13-1-newtons-law-of-universal-gravitation
2. OpenStax, *University Physics Volume 1*, Chapter 13 Summary.  
   https://openstax.org/books/university-physics-volume-1/pages/13-summary
3. OpenStax, *Physics*, Section 7.2: Newton's Law of Universal Gravitation and Einstein's Theory of General Relativity.  
   https://openstax.org/books/physics/pages/7-2-newtons-law-of-universal-gravitation-and-einsteins-theory-of-general-relativity
4. Newton, Isaac. *Philosophiæ Naturalis Principia Mathematica* (1687). Historical primary source for the mathematical formulation of classical mechanics and universal gravitation.
5. Cavendish, Henry. “Experiments to Determine the Density of the Earth” (1798). Historical primary account; Cavendish's stated objective was to determine Earth's mean density, not to publish a modern direct determination of G.
6. Schlamminger, S., Chao, L., Lee, V., Shakarji, C., Possolo, A., Newell, D., Stirling, J., Cochrane, R., and Speake, C. “Redetermination of the Gravitational Constant with the BIPM torsion balance at NIST,” *Metrologia* 63, 025012 (published online April 16, 2026). The peer-reviewed paper's abstract and final combined result report \(G=(6.67387\pm0.00038)\times10^{-11}\,\text{m}^3\,\text{kg}^{-1}\,\text{s}^{-2}\), with relative standard uncertainty \(5.7\times10^{-5}\).
   https://doi.org/10.1088/1681-7575/ae570f  
   https://www.nist.gov/publications/redetermination-gravitational-constant-bipm-torsion-balance-nist
7. Touboul, P. et al. (MICROSCOPE Collaboration), “MICROSCOPE Mission: Final Results of the Test of the Equivalence Principle,” *Physical Review Letters* 129, 121102 (2022). The mission constrained the titanium-platinum Eötvös parameter to \([-1.5\pm2.3\,\text{(stat)}\pm1.5\,\text{(syst)}]\times10^{-15}\) and found no violation of the weak equivalence principle within its uncertainty.  
   https://doi.org/10.1103/PhysRevLett.129.121102
8. National Institute of Standards and Technology (NIST), CODATA recommended values of the fundamental physical constants, including the recommended value and uncertainty for G.  
   https://www.nist.gov/programs-projects/codata-values-fundamental-physical-constants
9. Rothleitner, Christian, and Stephan Schlamminger. “Measurements of the Newtonian Constant of Gravitation, G,” *Review of Scientific Instruments* 88 (2017).  
   https://www.nist.gov/publications/measurements-newtonian-constant-gravitation-g
10. OpenStax, *University Physics Volume 1*, Section 13.7, “Einstein's Theory of Gravity.”  
    https://openstax.org/books/university-physics-volume-1/pages/13-7-einsteins-theory-of-gravity
11. LIGO Laboratory, gravitational-wave observations and scientific results.  
    https://www.ligo.caltech.edu/
12. NASA Science — educational and research resources on gravity, planetary motion, and general relativity.  
    https://science.nasa.gov/
13. National Institute of Standards and Technology (NIST), “NIST Weighs In on the Mystery of the Gravitational Constant” (April 16, 2026). This news release reports \(G=6.67387\times10^{-11}\), consistent with the peer-reviewed paper's combined result.
    https://www.nist.gov/news-events/news/2026/04/nist-weighs-mystery-gravitational-constant
14. National Institute of Standards and Technology (NIST), publication record for “Redetermination of the Gravitational Constant with the BIPM torsion balance at NIST” (April 16, 2026). The abstract displayed on this record currently gives \(G=(6.67366\pm0.00020)\times10^{-11}\), which conflicts with the article itself and NIST's news release.
    https://www.nist.gov/publications/redetermination-gravitational-constant-bipm-torsion-balance-nist
    https://www.nist.gov/news-events/news/2026/04/nist-weighs-mystery-gravitational-constant

These sources support the mathematical foundations, historical experiment, modern measurement, equivalence-principle test, and theoretical limits discussed here. The worked calculations are based on stated assumptions; they are not presented as measurements performed by this investigation. The 2026 peer-reviewed NIST result is distinguished from the inconsistent numerical abstract displayed on NIST's publication-record webpage; the CODATA value is separately identified as the recommended adjusted value.
