# Scientific Investigation 009
## Symmetry and Group Theory: What Remains Unchanged When a System Is Transformed?

**Research field:** Mathematics, geometry, algebra, physics, and the study of physical laws  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Ninth investigation by writing order; follows Investigation 008 and advances the original science research map.

---

## 1. The next piece of the map

Investigation 008 examined structure across scale. We asked what measurable relationships remain when a structure is viewed at different sizes.

That question leads naturally to another:

> **What properties remain unchanged when a mathematical or physical system undergoes a specified transformation, and how can those invariants be identified and tested?**

This is the subject of symmetry.

In everyday speech, symmetry often means that two sides look alike. That is one familiar example, but the mathematical idea is much broader. A system can possess symmetry under rotations, reflections, translations, permutations, or other transformations—even when it does not look like a mirror image.

The important question is not simply, "Does this look balanced?"

It is:

**What transformation is applied, what structure is being examined, and what precisely remains unchanged?**

This continues our controlling concept, ALIGNMENT, with an important distinction:

Alignment is not something GUA-W creates. A reference and a relationship may already be present in the system. GUA-W identifies the reference, investigates the relationship, and maps what the evidence witnesses.

For symmetry, the reference is the structure or property being preserved under a defined set of transformations.

We must not assume that every kind of symmetry has the same physical cause. A triangle's geometric symmetry, a crystal's lattice symmetry, and a physical law's invariance are related mathematical ideas, but they are not interchangeable mechanisms.

Our standard remains:

**We do not make the evidence fit GUA-W. We use GUA-W to investigate what the evidence actually witnesses.**

## 2. Define symmetry before interpreting it

A transformation is an operation that changes how an object, configuration, or mathematical description is represented.

Examples include:

- rotating a shape;
- reflecting it across a line or plane;
- translating it from one position to another;
- exchanging labels or components;
- changing coordinates while describing the same physical situation.

A symmetry is a transformation that preserves the specified structure or property under examination.

This definition contains a phrase we must not skip: **the specified structure or property**.

A transformation may preserve one feature while changing another.

For example, rotating a square around its center preserves its shape, side lengths, angles, and area. It changes the position of each labeled vertex relative to the page. If the vertices are labeled, the labels are permuted even though the unlabeled square occupies the same geometric form.

Therefore, before calling something symmetric, we must state what counts as unchanged.

## 3. A first example: the square

Consider a square centered at the origin of a coordinate plane.

A square has:
- four equal sides;
- four equal interior angles;
- two pairs of parallel sides;
- a fixed center;
- four vertices arranged at equal angular intervals around the center.

Several transformations preserve the square as a geometric figure.

### 3.1 Rotations

Rotate the square around its center by:

- 0 degrees;
- 90 degrees;
- 180 degrees;
- 270 degrees.

After each of these rotations, the square occupies the same set of points in the plane.

A rotation by 45 degrees does not preserve the square's original position as a set of points. It produces a rotated square that overlaps the original only in part, although the shape and measurements are preserved.

This shows why the reference matters. If we ask whether the *shape* is preserved, any rotation preserves its shape. If we ask whether the *same set of points in the plane* is preserved, only particular rotations do.

### 3.2 Reflections

A square can also be reflected across:
- its vertical centerline;
- its horizontal centerline;
- either diagonal.

Each reflection maps the square onto itself.

Together, the four rotations and four reflections form the eight symmetries of a square.

These operations are not just a list of visually pleasing movements. They have a mathematical structure.

## 4. What is a mathematical group?

Group theory is the mathematical study of sets of elements equipped with an operation that satisfies four defining conditions.

A group consists of a set G and an operation, often written as multiplication or composition, with the following properties.

### 4.1 Closure

Combining any two elements of the group produces another element in the group.

For square symmetries, performing one allowed symmetry and then another produces a transformation that is also one of the square's eight symmetries.

### 4.2 Identity

There is an element that leaves every element unchanged when combined with it.

For transformations, the identity is doing nothing: a rotation of 0 degrees.

### 4.3 Inverses

Every group element has an inverse that undoes its operation.

A 90-degree rotation is undone by a 270-degree rotation. A reflection is its own inverse: reflecting twice across the same line returns the original configuration.

### 4.4 Associativity

The grouping of successive operations does not change the result.

If A, B, and C are transformations, then:

[
(Acirc B)circ C=Acirc(Bcirc C)
]

The order of the transformations is still important in general. Associativity does not mean that A followed by B always equals B followed by A. It means only that the placement of parentheses does not change the result.

These four conditions define a group.

The eight symmetries of a square form the dihedral group commonly written D4 under the convention used here.

**Notation warning:** Some mathematical texts use D4 for a group of order 8, while others use D8. The group itself is the same; the naming convention differs. We will state the number of elements when ambiguity matters.

## 5. Why does the order of transformations matter?

Consider a square with its vertices labeled in clockwise order.

A rotation changes the positions of all four labels. A reflection reverses their clockwise order.

If we rotate and then reflect, the final placement of the labels can differ from the placement produced by reflecting and then rotating.

In group theory, this is called noncommutativity.

For two operations A and B, commutativity would mean:

[
Acirc B=Bcirc A
]

Some groups are commutative, or abelian. Others are noncommutative.

The square's full symmetry group is noncommutative because some rotations and reflections do not commute.

This is not a defect or an irregularity. It is a precise property of the transformation structure.

### 5.1 A useful distinction

- **Associativity:** parentheses can be regrouped without changing the result.
- **Commutativity:** the order of two operations can be exchanged without changing the result.

Every group operation is associative. Not every group operation is commutative.

The distinction matters when a system is transformed through several successive operations.

## 6. The triangle: a smaller example

An equilateral triangle has three rotational symmetries:
- 0 degrees;
- 120 degrees;
- 240 degrees.

It also has three reflections, one across each axis passing through a vertex and the midpoint of the opposite side.

Together these form six symmetries.

The group is the dihedral group of the triangle, often written D3, and it is isomorphic to the permutation group S3.

Why does that matter?

The three vertices can be rearranged by six possible permutations. Each geometric symmetry corresponds to one of these rearrangements.

The same abstract group can therefore describe different-looking systems:

- geometric movements of an equilateral triangle;
- permutations of three objects;
- other structures with the same composition rules.

The systems are not physically identical. They share an abstract mathematical structure.

This is another piece of the map: the same relationship pattern can appear in different settings, even when the objects and mechanisms differ.

## 7. Invariants: what remains unchanged?

An invariant is a quantity or property that remains unchanged under a specified transformation or family of transformations.

The word must always be tied to the transformation and the property.

For a square under its symmetries:
- side lengths remain unchanged;
- interior angles remain unchanged;
- area remains unchanged;
- distances between corresponding points are preserved;
- the set of points occupied by the square remains unchanged.

But a labeled vertex's coordinate does not remain unchanged under every symmetry.

An invariant is not necessarily a physical object. It may be a number, relation, equation, geometric property, or other mathematical feature.

### 7.1 Invariance is relative to a defined operation

Suppose a rectangle is rotated by 90 degrees.

Its shape and area remain unchanged. Its orientation changes. If its length and width differ, its placement as a set of points does not remain the same after a 90-degree rotation.

Thus, the statement "the rectangle is unchanged" is incomplete until we say what we mean by unchanged.

A scientific or mathematical investigation must specify:
1. the system;
2. the transformation;
3. the property being tested;
4. the criterion for preservation.

This is exactly where disciplined alignment becomes useful.

## 8. Symmetry in equations

Symmetry is not limited to visible shapes.

An equation may retain its form under a transformation.

For example, consider the equation:

[
x^2+y^2=r^2
]

This equation describes a circle centered at the origin with radius r.

If the coordinates are rotated around the origin, the value of (x^2+y^2) remains unchanged. The equation therefore retains its form under rotations.

This is a mathematical expression of rotational symmetry.

### 8.1 Coordinate transformations

A rotation by angle (	heta) in two dimensions can be represented by:

[
egin{pmatrix}
x'\
y'
end{pmatrix}
=
egin{pmatrix}
cos	heta&-sin	heta\
sin	heta&cos	heta
end{pmatrix}
egin{pmatrix}
x\
y
end{pmatrix}
]

The transformation preserves the squared distance from the origin:

[
x'^2+y'^2=x^2+y^2
]

The equation of the circle therefore has the same form after rotation.

This is not merely a visual observation. It can be demonstrated algebraically.

### 8.2 The distinction between a shape and an equation

A geometric object may possess a symmetry even if a particular equation used to represent it does not make that symmetry obvious.

Conversely, an equation may be rewritten in a different coordinate system without changing the physical situation it describes.

We must distinguish:
- the object or physical situation;
- its mathematical representation;
- the transformation of the object;
- the transformation of the coordinates or representation.

Changing coordinates is not automatically changing the physical system.

## 9. Symmetry in physics: laws and situations

Physics uses symmetry to describe properties of laws and systems.

A crucial distinction is between:

1. **Symmetry of a law:** the governing equations retain their form under a specified transformation.
2. **Symmetry of a solution or state:** a particular physical configuration remains unchanged under that transformation.
3. **Symmetry of boundary conditions:** the constraints defining the problem are preserved under the transformation.

These are related but not identical.

A physical law can possess a symmetry even when a particular solution does not.

For example, the laws governing an idealized physical system may be rotationally invariant, while the system's actual configuration has a preferred direction.

A magnetic field, a spinning object, or a crystal can have a particular orientation. The existence of that orientation does not by itself prove that the underlying laws lack rotational symmetry.

The law and the particular state must be examined separately.

## 10. Continuous symmetry and Noether's theorem

One of the most important connections between symmetry and physics is Noether's theorem.

In a standard form, Noether's theorem states that continuous differentiable symmetries of the action of a physical system are associated with conserved quantities, subject to the theorem's assumptions.

Examples include:

| Continuous symmetry | Associated conserved quantity in the standard setting |
|---|---|
| Time-translation symmetry | Energy |
| Spatial-translation symmetry | Linear momentum |
| Rotational symmetry | Angular momentum |

This connection is profound, but we must state it accurately.

### 10.1 Time-translation symmetry

If the laws and action describing a system do not change when the time coordinate is shifted, the system has time-translation symmetry.

Under the assumptions of Noether's theorem, this symmetry is associated with conservation of energy.

This does not mean that every object in every practical setting has constant energy. Energy can be transferred between a system and its surroundings. The conservation statement depends on the system boundary and the physical description.

### 10.2 Spatial-translation symmetry

If the laws and action are unchanged when the entire spatial coordinate system is shifted by the same amount, the associated conserved quantity is linear momentum.

Again, the relevant system and assumptions matter. External forces or interactions with an excluded environment can change the momentum of the selected subsystem.

### 10.3 Rotational symmetry

If the action is invariant under rotations, the associated conserved quantity is angular momentum.

This connection helps explain why symmetry is not merely a subject of geometric beauty. It is a mathematical tool with direct consequences for physical predictions.

### 10.4 What Noether's theorem does not say

It does not say that every symmetry produces every conservation law.

It does not say that every visual pattern has a conserved quantity.

It does not allow us to infer a conservation law without identifying the relevant continuous symmetry, action, and assumptions.

Discrete symmetries, such as the finite rotations and reflections of a square, are not covered by the same simple continuous-symmetry statement.

The theorem must be applied in the mathematical and physical setting for which its assumptions hold.

## 11. Symmetry breaking: when a system does not display the symmetry of its laws

A system may have governing equations that permit several equivalent configurations, while the actual state occupies one particular configuration.

This is one setting in which the phrase **symmetry breaking** is used.

A simple analogy is a pencil balanced vertically on its point. In an idealized description, no horizontal direction is preferred by the setup. When the pencil falls, it falls in one particular direction.

The final direction is selected by the actual evolution and disturbances, even though the idealized setup did not prefer that direction.

This analogy illustrates the difference between symmetry of the governing description and symmetry of a particular state. It is not, by itself, a full physical model of every form of symmetry breaking.

### 11.1 Spontaneous symmetry breaking

In physics, spontaneous symmetry breaking occurs when the governing laws or energy description possess a symmetry, but the realized state does not display the full symmetry.

The term has precise technical meanings in different areas of physics. We must not use it as a general label for every object that looks uneven.

### 11.2 Explicit symmetry breaking

A symmetry can also be broken by an external influence or by the conditions imposed on a system.

For example, a field or boundary condition may select a preferred direction.

In that case, the system's full physical description—including the external influence or boundary conditions—may no longer possess the symmetry.

This is why the system boundary matters. Leaving out an external influence can make a symmetry appear to exist when the complete system does not have it.

## 12. Symmetry in crystals

Crystals provide a physical setting in which symmetry can be studied through measurable structure.

A crystal lattice describes a periodic arrangement of points. The arrangement may remain unchanged under certain translations, rotations, reflections, or combinations of transformations.

The symmetries of a crystal are constrained by the geometry of periodic order.

In three dimensions, crystallographic point groups and space groups classify different symmetry arrangements.

### 12.1 What is measured?

Investigators can use methods such as X-ray diffraction to study the periodic arrangement of atoms in crystalline materials.

The diffraction pattern provides evidence about the structure and symmetry of the crystal.

The measured pattern is not simply a picture of atoms. It is evidence interpreted through physical theory and mathematical analysis.

### 12.2 What does symmetry tell us?

Symmetry can constrain which structural arrangements are possible and which physical properties are allowed.

But symmetry alone does not provide every detail of a material's behavior.

Chemical composition, bonding, defects, temperature, pressure, and other physical conditions also matter.

The symmetry classification is one piece of the map, not the entire explanation.

## 13. Symmetry is not the same as balance, beauty, or sameness

We must guard against several common mistakes.

### Mistake 1: Every symmetrical object must look identical on both sides

Mirror symmetry is only one type. Rotational, translational, and other symmetries may not produce a simple left-right mirror image.

### Mistake 2: Symmetry means nothing changes

A symmetry transformation changes the representation or position of elements. What remains invariant is the specified structure or property.

### Mistake 3: Every physical system has every symmetry

A system may possess some symmetries and lack others. Its boundaries, external influences, state, and governing equations all matter.

### Mistake 4: Symmetry proves a common mechanism

Two systems may share an abstract group structure without sharing a physical cause.

### Mistake 5: Symmetry automatically means stability

Symmetry and stability are different concepts. A symmetric configuration may be unstable; an asymmetric configuration may be stable.

### Mistake 6: A conservation law can be inferred from a picture

Noether's theorem connects specified continuous symmetries of an action to conserved quantities. A visual resemblance is not enough.

These distinctions protect the investigation from turning a useful mathematical concept into an unsupported universal explanation.

## 14. GUA-W application: alignment and invariance

GUA-W does not create symmetry. It does not cause a transformation to preserve a property.

It provides a disciplined way to identify what is being compared, what reference is used, and what the evidence establishes.

For this investigation, the alignment question becomes:

**Relative to which defined structure or law is a transformation being evaluated, and which property remains invariant?**

| GUA-W element | Application to symmetry |
|---|---|
| **System** | A geometric object, equation, physical law, crystal, or physical configuration. |
| **Boundary** | The exact object, variables, domain, and external conditions included. |
| **Reference** | The original structure, coordinate frame, equation, or governing description. |
| **Transformation** | Rotation, reflection, translation, permutation, or another precisely defined operation. |
| **Invariant** | The specified property that remains unchanged under the transformation. |
| **Mechanism** | The mathematical operation or physical process relevant to the system. |
| **Observable outcome** | Preserved measurements, unchanged equations, diffraction patterns, or conserved quantities where applicable. |
| **Test** | Apply or model the transformation, calculate the result, measure the system, and compare the specified property. |
| **Limit** | State which transformations preserve the property and under what assumptions. |

### 14.1 What is aligned?

The relationship between the transformation and the property being tested.

For the square, the rotations and reflections are aligned with the geometric structure in the sense that they map the square onto itself.

For the circle equation, the rotational transformation preserves the value of (x^2+y^2).

For a physical law, the question is whether the law retains its form under the defined transformation.

These are different examples of invariance. They must not be collapsed into one physical mechanism.

### 14.2 What does GUA-W contribute?

It keeps the questions connected:

- What is the system?
- What is the reference?
- What transformation is applied?
- What is expected to remain unchanged?
- How is that invariance demonstrated?
- What conditions would cause it to fail?

The framework maps the relationship. It does not manufacture the result.

## 15. A practical investigation protocol

To investigate a proposed symmetry, use the following procedure.

### Step 1 — Define the system

State exactly what is being examined: a shape, equation, physical law, crystal, or physical state.

### Step 2 — Define the boundary and conditions

Identify the included components, external influences, coordinate frame, and boundary conditions.

### Step 3 — Specify the transformation

Write down the transformation precisely. For example, a rotation by 90 degrees about a specified center.

Do not use vague phrases such as "turn it around" when a mathematical test is intended.

### Step 4 — Identify the proposed invariant

State exactly what should remain unchanged:
- distance;
- angle;
- area;
- equation form;
- energy;
- momentum;
- another defined property.

### Step 5 — Apply the transformation

For a mathematical object, calculate the transformed result.

For a physical system, use an appropriate experiment, observation, or validated model.

### Step 6 — Compare the result

Determine whether the specified property is preserved.

If it is preserved only within measurement uncertainty, report that. Do not describe approximate experimental agreement as exact mathematical identity.

### Step 7 — Test the limits

Change the boundary conditions, introduce external influences, or examine other transformations.

Determine whether the symmetry holds universally within the stated model or only under particular conditions.

### Step 8 — Record what would challenge the claim

A symmetry claim should be testable. State what observation or calculation would show that the proposed invariance does not hold.

## 16. What has this investigation established?

### Established mathematically

- A symmetry is a transformation that preserves a specified structure or property.
- A group is a set with an operation satisfying closure, identity, inverses, and associativity.
- The symmetries of a square form a group of eight elements under the convention used here.
- The symmetries of an equilateral triangle form a group of six elements.
- Invariants are properties preserved under specified transformations.
- Symmetry can be expressed algebraically and need not be limited to visual resemblance.

### Established in the standard mathematical framework of physics

- Symmetries of physical laws and actions play a central role in theoretical physics.
- Under the assumptions of Noether's theorem, continuous differentiable symmetries of the action are associated with conserved quantities.
- In the standard settings, time-translation symmetry is associated with energy conservation, spatial-translation symmetry with linear momentum, and rotational symmetry with angular momentum.

### Supported by physical investigation

- Crystal structures can be studied through symmetry classification and diffraction methods.
- Physical systems may possess symmetries in their governing laws while particular states do not display the full symmetry.
- External fields and boundary conditions can change which symmetries apply to a complete system.

### Open questions

- Which symmetries are fundamental in a particular physical theory?
- Which symmetries are exact and which are approximate?
- How does a proposed symmetry change when the system boundary is expanded?
- What observations distinguish a genuine symmetry from an approximate one?
- Which symmetry principles explain a measured conservation law in a particular model?

### Unsupported claims from this investigation alone

- That every natural object is symmetrical.
- That all forms of symmetry share one physical cause.
- That symmetry always produces stability.
- That a visual pattern proves a conservation law.
- That every symmetry is continuous or is covered by the same form of Noether's theorem.
- That mathematical symmetry alone proves design, purpose, or a theological doctrine.

## 17. Applying the New Witness Questions

### 17.1 What system or subject is being examined?

The subject may be a square, triangle, equation, crystal, physical law, or physical state.

The investigation must identify which one.

### 17.2 What is the reference?

The reference is the defined structure, coordinate frame, equation, or governing description against which the transformation is evaluated.

### 17.3 What relationship is described?

The relationship is between a specified transformation and the property it preserves.

### 17.4 What response or behavior is witnessed?

The witness may be:
- exact geometric invariance;
- an equation retaining its form;
- a physical law retaining its form;
- a measurable approximate symmetry;
- or a failure of the proposed symmetry under changed conditions.

### 17.5 What outcome is reported?

For the square and triangle, the symmetry groups can be derived mathematically.

For physical systems, the outcome depends on the relevant theory, experiment, and measurement uncertainty.

This investigation presents mathematical derivations and established theoretical connections. It does not claim that a new laboratory experiment has been performed.

### 17.6 What supports the conclusion?

Group claims are supported by the group axioms and the defined transformations.

Physical claims require the appropriate mathematical model, observations, experiments, and stated assumptions.

### 17.7 What challenges the conclusion?

Potential challenges include:
- a transformation that does not preserve the proposed property;
- an incomplete system boundary;
- an external field or boundary condition omitted from the model;
- measurement uncertainty;
- a state that lacks the symmetry of the governing law;
- a mathematical representation that changes even though the physical situation does not.

### 17.8 What remains unknown or unestablished?

This investigation does not identify every symmetry present in nature or explain every conservation law.

It establishes the mathematical framework and shows how symmetry can connect to physical laws. Specific applications require their own evidence.

### 17.9 Witness finding

**The mathematical witness:** groups provide a precise language for transformations, and invariants identify what those transformations preserve.

**The physical witness:** symmetry principles can constrain physical laws and, under the assumptions of Noether's theorem, connect continuous symmetries to conservation laws.

**The interpretive boundary:** symmetry of a law is not necessarily symmetry of a particular state; mathematical similarity does not establish a shared physical mechanism.

**The GUA-W finding:** alignment is not created by the investigation. The reference, transformation, and preserved property are identified and tested. GUA-W maps what remains invariant and records the conditions under which that relationship holds.

## 18. Conclusion — another piece of the map

We began with a question:

**What remains unchanged when a system is transformed?**

The square and triangle showed that transformations can be collected into mathematical groups. The group axioms describe how those operations relate to one another.

The concept of an invariant gave us a way to identify what is preserved.

The circle equation showed that symmetry can be expressed algebraically, not merely visually.

Physics then extended the investigation. Symmetries of laws and actions can constrain physical behavior. Noether's theorem reveals a deep connection between continuous symmetries and conservation laws, provided its assumptions are met.

But the distinctions remain essential:
- a law is not the same thing as a state;
- an invariant is defined relative to a transformation;
- a mathematical description is not automatically a physical mechanism;
- an approximate symmetry is not an exact one;
- a shared group structure does not prove a shared cause.

The answer to our central question is therefore:

**A property remains unchanged under a transformation when the defined operation preserves that property. Group theory organizes the transformations; invariants identify what is preserved; and physical investigation determines whether the relevant symmetry describes the real system.**

Now look at what has happened to the map.

The Mandelbrot investigation examined how iteration can produce intricate mathematical structure.

The fractal investigation examined how structure can be related across scales.

This investigation examines what remains invariant under transformation.

These are not three versions of the same phenomenon. They are three different mathematical windows into relationships.

**Every piece of the map is MORE of the map.**

The new piece does not erase the previous one. It gives us another way to examine the relationships already under investigation.

And the alignment principle remains unchanged:

**GUA-W does not create the alignment. It identifies the reference, investigates the relationship, tests the evidence, and witnesses what is established.**

---

## References and further reading

1. Artin, Michael. *Algebra*. Pearson. A standard introduction to groups and algebraic structures.

2. Dummit, David S., and Richard M. Foote. *Abstract Algebra*. Wiley. A detailed treatment of groups, group actions, and symmetry.

3. Weyl, Hermann. *Symmetry*. Princeton University Press. A classic exploration of symmetry in mathematics, science, and art.

4. Noether, Emmy. (1918). “Invariante Variationsprobleme.” *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen, Mathematisch-Physikalische Klasse*, 235–257. The foundational paper associated with Noether's theorem.

5. Kosmann-Schwarzbach, Yvette. *The Noether Theorems: Invariance and Conservation Laws in the Twentieth Century*. Springer. A historical and mathematical treatment of Noether's theorems.

6. International Union of Crystallography. *Online Dictionary of Crystallography*. Reference material on crystallographic symmetry, point groups, and space groups.

7. Feynman, Richard P., Robert B. Leighton, and Matthew Sands. *The Feynman Lectures on Physics*. Addison-Wesley. A broad treatment of physical laws, conservation, and symmetry-related principles.

These references support the mathematical and physical concepts described here. Claims about a particular material or physical system require evidence specific to that system.

---

## Research map checkpoint

The original subject map in FIRST-SCIENCE-STUDY.md is being followed in its stated order.

**Section A — Mathematical constants**
1. Pi (π)
2. Phi (φ)
3. Euler's number (e)

**Section B — Mathematical sequences and structures**
4. Fibonacci sequence
5. Mandelbrot set
6. Fractals and self-similarity
7. Symmetry and group theory

The investigation numbers record writing order. The earlier studies of Newton's laws and universal gravitation remain part of the repository's written history. The research-map subjects and the investigation sequence are related, but they are not the same numbering system.

**Next subject in the original map: Electromagnetism.**

The next question will be:

> **How do electric charges, electric and magnetic fields, currents, and materials relate—and what measurable rules govern their interactions?**

That question will move us from mathematical descriptions of transformations and invariants into physical fields and experimentally testable interactions.
