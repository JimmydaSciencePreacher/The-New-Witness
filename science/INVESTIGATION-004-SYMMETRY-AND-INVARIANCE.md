# Scientific Investigation 004
## Symmetry and Invariance: What Remains Unchanged Under Transformation?

**Research field:** Mathematics, geometry, physics, and the philosophy of scientific models  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Foundational investigation; mathematical definitions, physical laws, observations, and interpretations are kept distinct.

---

## 1. The question before us

The First Science Study identifies symmetry and group theory as a major subject in the investigation of order, pattern, structure, and governing relationships.

The first three investigations examined mathematical constants and relationships:

- Investigation 001 — π and the circle;
- Investigation 002 — φ, the golden angle, and phyllotaxis;
- Investigation 003 — e and exponential change.

We now ask:

> **What does symmetry mean mathematically, and how can a transformation change the appearance or position of a system while leaving a specified property unchanged?**

The controlling ALIGNMENT question is:

> **What is being transformed, what is the reference or rule of comparison, and exactly what remains invariant?**

This question is more precise than simply asking whether something looks balanced or orderly.

Symmetry is not one single shape, and invariance is not the claim that nothing changes. A system may change position, orientation, or representation while a particular relationship remains unchanged.

## 2. Define symmetry

In everyday language, symmetry often means that two sides of an object look alike. That is one familiar example, but mathematical symmetry is broader.

A mathematical symmetry is a transformation that preserves specified structure or properties.

The transformation might be:

- a reflection;
- a rotation;
- a translation;
- a combination of transformations;
- or, in more advanced settings, a transformation of a mathematical or physical state.

The crucial phrase is **preserves specified structure**. We must identify what is being preserved.

A reflection can preserve distances while reversing orientation. A rotation can preserve distances and angles. A translation can move every point by the same displacement while preserving the shape and distances within the object.

Different transformations preserve different properties.

## 3. Define invariance

A property is invariant under a transformation when its value remains unchanged after that transformation is applied.

Let T represent a transformation and let I represent a property or quantity being examined.

Invariance means:

\[
I(T(x))=I(x)
\]

Here x represents the object, state, or configuration before transformation.

This equation says that applying T may change x, but the specified property I has the same value afterward.

The equation does not say that every property is unchanged. It says only that the property named by I is preserved under the transformation being considered.

### 3.1 A simple example: rotating a circle

A circle centered at the origin with radius r can be described by:

\[
x^2+y^2=r^2
\]

Rotate the circle around its center by any angle. Its points move, but the set of points occupied by the circle remains the same.

The radius remains r. The circumference and area remain unchanged. The circle is rotationally symmetric about its center.

The transformation changes the angular position of individual points, but it preserves the circle's defining geometric structure.

### 3.2 A necessary distinction

Symmetry does not mean that an object must be visually identical from every possible viewpoint.

A square has rotational symmetry for rotations by multiples of 90 degrees, but not for every arbitrary rotation if the square is considered in a fixed plane as a marked configuration. A circle has continuous rotational symmetry around its center.

The exact symmetry depends on the object, the allowed transformations, and the properties being preserved.

## 4. The basic transformations

### 4.1 Reflection

A reflection maps points across a line in two dimensions or a plane in three dimensions.

For reflection across the y-axis:

\[
(x,y)\mapsto(-x,y)
\]

Distances and angles are preserved, but orientation is reversed.

A left-right reflection of a shape therefore preserves its size and internal distances while reversing its handedness.

### 4.2 Rotation

A rotation turns a configuration around a fixed point or axis.

In two dimensions, rotation by angle θ around the origin is represented by:

\[
\begin{pmatrix}
x'\\y'
\end{pmatrix}
=
\begin{pmatrix}
\cos\theta&-\sin\theta\\
\sin\theta&\cos\theta
\end{pmatrix}
\begin{pmatrix}
x\\y
\end{pmatrix}
\]

A rotation preserves distances and angles. It changes the coordinates of points, but it does not change the geometric shape.

### 4.3 Translation

A translation moves every point by the same displacement:

\[
(x,y)\mapsto(x+a,y+b)
\]

The position changes, but the distances between points remain unchanged.

### 4.4 Scale transformation

A scale transformation changes lengths by a factor s:

\[
(x,y)\mapsto(sx,sy)
\]

For s not equal to 1, lengths change. Angles remain the same for a uniform scale, and the shape is similar, but it is not congruent to the original.

This example shows why we must name the property being tested. A scale transformation preserves angles and shape proportions, but not absolute lengths or area.

## 5. The ALIGNMENT question: what is aligned with what?

For this investigation, alignment is expressed through a relationship that remains stable under a specified transformation.

| Element | Meaning in this investigation |
|---|---|
| **System** | A defined geometric object, mathematical structure, or physical system. |
| **Reference** | The coordinate frame, center, axis, transformation rule, or physical conditions. |
| **Transformation** | The operation applied: reflection, rotation, translation, or another defined mapping. |
| **Property** | The feature being tested: distance, angle, shape, equation, energy, or another quantity. |
| **Invariance** | The property has the same value before and after the transformation. |
| **Observable witness** | Measurements or mathematical proof showing what is preserved and what changes. |
| **Limit** | The result applies only to the stated transformation and specified property. |

This gives us a disciplined way to use the word alignment:

> **The transformed system remains aligned with a specified rule when the defined relationship is preserved under the transformation.**

That is a mathematical statement when the system and transformation are formally defined. In a physical investigation, it becomes a claim to test against observation.

## 6. Group theory: organizing transformations

Symmetries can be studied as collections of transformations. A mathematical structure called a **group** captures how these transformations combine.

A group is a set of elements together with an operation satisfying four requirements.

1. **Closure:** combining two elements of the group produces another element of the group.
2. **Associativity:** the order of grouping operations does not change the result.
3. **Identity:** there is an operation that leaves every element unchanged.
4. **Inverse:** every element has an operation that reverses its effect.

For a symmetry group, the elements are transformations that preserve the structure under study.

### 6.1 Example: rotations of a square

Consider a square centered at a fixed point. Its rotational symmetries are:

- rotation by 0 degrees;
- rotation by 90 degrees;
- rotation by 180 degrees;
- rotation by 270 degrees.

Combining any two of these rotations produces another rotation in the same set, when angles are considered modulo 360 degrees.

The identity is the 0-degree rotation. Each rotation has an inverse. The set therefore forms a group under composition.

This group is commonly called the cyclic group of order four.

The square also has reflection symmetries. Including rotations and reflections gives the full dihedral symmetry group of the square.

### 6.2 Why group theory matters

Group theory gives mathematicians and scientists a precise language for describing symmetry.

It can help identify:

- which transformations preserve a system;
- how transformations combine;
- which configurations are equivalent under a chosen symmetry;
- which quantities remain unchanged;
- and which restrictions a proposed model must satisfy.

Group theory does not mean that every physical system has the same symmetry group. The relevant group depends on the system and the transformations that actually preserve the properties being studied.

## 7. Symmetry in physical laws

Symmetry is important in physics because physical laws often have invariance properties.

One example is spatial translation invariance. In a setting where the laws governing an experiment do not depend on its absolute location, the same experiment performed elsewhere under equivalent conditions is governed by the same laws.

Another example is rotational invariance. If the laws describing a system do not depend on the orientation of the laboratory, rotating the experimental arrangement should not change the form of those laws.

Time-translation invariance is the idea that the laws do not depend on the absolute time at which an experiment is performed, provided the relevant physical conditions remain equivalent.

These statements concern the laws and the conditions under which they apply. They do not claim that every particular physical state looks identical after a translation, rotation, or passage of time.

### 7.1 Symmetry of a law versus symmetry of a state

This distinction is essential.

A physical law may have a symmetry even when a particular solution or physical state does not display that symmetry.

For example, the laws of physics may be rotationally invariant, while a particular object, magnetic field configuration, or experimental arrangement has a preferred direction.

We must therefore distinguish:

- **symmetry of the law:** the governing equations retain their form under a transformation;
- **symmetry of the state:** the particular physical configuration is unchanged under that transformation.

A system can have symmetric laws and an asymmetric state.

## 8. Noether's theorem: symmetry and conservation

One of the profound connections in mathematical physics is Noether's theorem.

In broad terms, Noether's theorem shows that continuous symmetries of the action in a suitable physical theory are associated with conserved quantities.

Important examples include:

| Continuous symmetry | Associated conserved quantity |
|---|---|
| Time-translation symmetry | Energy |
| Spatial-translation symmetry | Linear momentum |
| Rotational symmetry | Angular momentum |

This is a powerful relationship, but its conditions matter.

Noether's theorem is formulated within the mathematical structure of a physical theory, using an action and continuous differentiable transformations that leave the action invariant, subject to the theorem's assumptions.

It is not a claim that any visual symmetry automatically creates a conserved quantity.

### 8.1 Energy and time-translation symmetry

In a physical system whose laws and action do not explicitly depend on absolute time, time-translation symmetry leads to a conserved energy quantity under the appropriate conditions.

The point is not that time itself is a substance that produces energy. The mathematical result connects a symmetry property of the governing description to a conservation law.

### 8.2 Momentum and spatial translation

When the physical description is invariant under spatial translations, Noether's theorem associates that symmetry with conservation of linear momentum.

The system and its boundary conditions must be treated correctly. External forces or interactions with an omitted environment can change the momentum of the subsystem being examined.

### 8.3 Angular momentum and rotational symmetry

When the action is invariant under rotations, the corresponding conserved quantity is angular momentum.

Again, the relevant system boundary matters. A subsystem can exchange angular momentum with its surroundings even when the total isolated system conserves it.

**Important boundary:** Noether's theorem connects continuous symmetries of the action to conserved quantities. Discrete symmetries, such as a simple reflection or a 90-degree rotation of a square, are not automatically examples of the continuous-symmetry result stated above.

## 9. Symmetry does not mean perfect order in every natural object

Natural systems may exhibit symmetry, approximate symmetry, broken symmetry, or no relevant symmetry under a particular transformation.

Examples:

- A crystal lattice can exhibit translational and rotational symmetries at the structural level.
- A snowflake can display approximate sixfold symmetry while individual arms differ because of changing growth conditions.
- A human body has approximate bilateral symmetry, but organs and internal structures are not mirror-identical.
- A magnetic material can develop a preferred direction even when its underlying equations allow a wider set of orientations.

The correct scientific description must distinguish ideal mathematical symmetry from the measured structure of a physical specimen.

### 9.1 Symmetry breaking

A system may obey symmetric governing laws while settling into a state that does not display all those symmetries.

This is called **symmetry breaking**.

In spontaneous symmetry breaking, the governing equations possess a symmetry, but a particular stable state selects one possibility among several equivalent alternatives.

A simple analogy is a perfectly balanced pencil standing on its tip. The ideal setup does not favor one horizontal direction, but once the pencil falls, it occupies one particular direction. The analogy illustrates the distinction between symmetric rules and an asymmetric outcome; it is not a complete model of every physical example of symmetry breaking.

Symmetry breaking is important in many areas of physics, including phase transitions and particle physics. The specific mechanisms and mathematical descriptions differ by field.

## 10. A practical investigation protocol

The following protocol can be used to test a symmetry claim. It is a proposed method, not an experiment claimed to have been performed for this document.

### 10.1 Define the system

State exactly what is being studied.

Examples:

- a two-dimensional geometric figure;
- a crystal structure;
- a physical apparatus;
- a field configuration;
- a set of experimental laws.

Define the system boundary and the scale of observation.

### 10.2 Specify the transformation

State the transformation precisely.

Do not write merely "the system is symmetrical." Identify whether the test involves reflection, rotation, translation, scaling, or another operation.

For a physical experiment, describe how the transformation is implemented and which conditions are held fixed.

### 10.3 Name the property being tested

Examples include:

- distances;
- angles;
- area or volume;
- a geometric equation;
- a measured energy;
- the form of a physical law;
- a probability distribution.

A transformation may preserve one property while changing another.

### 10.4 Derive or measure

For a mathematical object, demonstrate invariance algebraically or geometrically.

For a physical system, measure the relevant quantities before and after the transformation. Record instrument uncertainty, calibration, environmental conditions, and repeatability.

### 10.5 Compare predictions with observations

Ask:

- Does the proposed transformation preserve the specified property?
- Are observed differences within measurement uncertainty?
- Does the result hold across the claimed domain?
- Does the law retain its mathematical form?
- Is an apparent asymmetry caused by the system, the environment, or the measurement method?

### 10.6 State the limits

A symmetry claim must identify its domain.

A square has fourfold rotational symmetry in its ideal plane. That does not mean a physical square made from imperfect material has exact symmetry at every scale.

A physical law may be invariant under a transformation only under specified assumptions or within a particular theory.

Do not turn a local or approximate result into a universal claim.

## 11. The GUA-W alignment analysis

| Witness question | Finding for symmetry and invariance |
|---|---|
| **What is the system?** | A defined mathematical object, physical state, or set of governing equations. |
| **What is the boundary?** | The object, field, apparatus, or theory included in the analysis. |
| **What is the reference?** | The coordinate frame, transformation, and comparison conditions. |
| **What is transformed?** | The points, configuration, state, or mathematical description. |
| **What is preserved?** | A specifically identified property, structure, or law. |
| **What is the mathematical framework?** | Transformations, invariants, and, where appropriate, symmetry groups. |
| **What is the physical connection?** | Symmetries of the action can imply conservation laws through Noether's theorem under its conditions. |
| **What is the witness?** | Mathematical proof, physical measurement, and experiments that test the predicted invariance. |
| **What could challenge the claim?** | A transformation that fails to preserve the stated property, an asymmetric state, boundary effects, or measurement deviations beyond uncertainty. |

The central ALIGNMENT finding is:

> **Symmetry is a defined relationship between a system and a transformation; invariance identifies what remains unchanged under that transformation.**

The transformation may change position, orientation, coordinates, or state. The invariant is the particular property that remains the same.

This is not the same as saying that nothing changes.

## 12. Findings: what is established, supported, open, and unsupported?

### Established mathematically

- A symmetry can be defined as a transformation preserving specified structure or properties.
- Invariance means that a specified property has the same value before and after a transformation.
- Transformations can be organized into groups when the group axioms are satisfied.
- Rotations, reflections, and translations preserve different geometric properties.
- Noether's theorem connects continuous symmetries of the action with conserved quantities under its assumptions.

### Supported by physical science

- Symmetry principles are central to many physical theories.
- Time-translation, spatial-translation, and rotational symmetries are associated with energy, linear momentum, and angular momentum conservation in the appropriate theoretical settings.
- Physical states can display less symmetry than the laws governing them.
- Real specimens may exhibit approximate rather than mathematically exact symmetry.

### Supported but conditional interpretation

- Symmetry can constrain the possible form of physical laws.
- Conservation laws can be understood through continuous symmetry in the framework of Noether's theorem.
- Symmetry breaking can explain why a particular state has a preferred direction or configuration even when the governing equations have a broader symmetry.

### Open questions

- Which symmetries are fundamental in a particular physical theory, and which are approximate or emergent?
- How do symmetry principles constrain the possible interactions in a theory?
- Under what conditions is a symmetry broken, and what determines the resulting state?
- How should symmetry be tested when measurements are limited by noise, finite resolution, or imperfect boundaries?
- Which observed regularities reflect exact invariance, and which are approximations?

### Unsupported conclusions from this investigation alone

- That every natural object is perfectly symmetrical.
- That visual balance proves a physical law is invariant.
- That every symmetry automatically implies a conservation law.
- That every asymmetric state means the underlying laws are asymmetric.
- That a mathematical symmetry, by itself, identifies the physical mechanism producing a system.
- That symmetry alone proves a theological conclusion.

## 13. Conclusion: alignment through invariance

We began by asking what symmetry means and what remains unchanged when a system is transformed.

The mathematical answer is precise: a symmetry is a transformation that preserves specified structure or properties. Invariance names the property that remains unchanged.

Group theory organizes collections of transformations. In physics, continuous symmetries of the action connect to conservation laws through Noether's theorem, provided the theorem's conditions are met.

The physical question remains distinct: does a particular system or law actually possess the symmetry being proposed, and what do measurements establish?

The central finding for ALIGNMENT is:

> **Alignment can be examined through invariance: define the system, specify the transformation, identify the property that should remain unchanged, and test that claim by proof or measurement.**

The Witness method requires us to distinguish:

- a transformation from the object transformed;
- a symmetric law from a symmetric state;
- an exact mathematical invariant from an approximate physical measurement;
- a theorem from an empirical claim;
- and a mathematical relationship from a proposed physical mechanism.

The value of symmetry is not that it makes every system look orderly. Its value is that it gives us a precise way to identify what remains the same when specified changes are made.

## 14. Connection to the continuing Science sequence

The first four investigations now examine four different mathematical relationships:

- **Investigation 001 — π:** a constant ratio in Euclidean circle geometry.
- **Investigation 002 — φ:** a proportion connected to Fibonacci ratios, the golden angle, and certain biological arrangements.
- **Investigation 003 — e:** the relationship between a quantity and a rate of change proportional to that quantity.
- **Investigation 004 — Symmetry and invariance:** the properties and laws that remain unchanged under specified transformations.

The investigations share the controlling question of ALIGNMENT, but they do not assume one common mechanism.

The next subject on the First Science Study's research map is **fractals and self-similarity**. That investigation should distinguish exact mathematical self-similarity from the approximate, scale-dependent patterns observed in nature.

---

## References and further reading

1. OpenStax. *University Physics Volume 1*, Section 10.5, “Calculating Moments of Inertia.” Includes applications of rotational symmetry and conservation of angular momentum in mechanics. https://openstax.org/books/university-physics-volume-1/pages/10-5-calculating-moments-of-inertia

2. OpenStax. *University Physics Volume 1*, Section 11.4, “Conservation of Angular Momentum.” Develops angular momentum conservation and its physical conditions. https://openstax.org/books/university-physics-volume-1/pages/11-4-conservation-of-angular-momentum

3. Noether, E. (1918). “Invariante Variationsprobleme.” *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen, Mathematisch-Physikalische Klasse*, 235–257. Foundational paper establishing the relationship between continuous symmetries and conservation laws. English translation and historical materials are available through the Noether reading resources maintained by the University of Göttingen and other academic archives.

4. Kosmann-Schwarzbach, Y. (2011). *The Noether Theorems: Invariance and Conservation Laws in the Twentieth Century*. Springer. Historical and mathematical treatment of Noether's theorems and their development. https://doi.org/10.1007/978-0-387-87868-3

5. Baez, J. C., & Muniain, J. P. (1994). *Gauge Fields, Knots and Gravity*. World Scientific. Introductory mathematical treatment of symmetry, groups, and gauge theory.

6. Brading, K., & Castellani, E. (Eds.). (2003). *Symmetries in Physics: Philosophical Reflections*. Cambridge University Press. Discussion of symmetry principles, invariance, and their role in physical theory. https://doi.org/10.1017/CBO9780511535369

**Source discipline:** The definitions of transformations, invariance, and groups are mathematical. Noether's theorem is a mathematical result applied within specified physical theories. Physical symmetry claims require evidence and must state the system, transformation, conditions, and measured property. No original experiment is claimed in this investigation.
