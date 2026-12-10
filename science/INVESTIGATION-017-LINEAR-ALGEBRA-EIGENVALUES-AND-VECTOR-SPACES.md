# Scientific Investigation 017
## Linear Algebra, Eigenvalues, and Vector Spaces: Why Does Quantum Mechanics Depend on This Mathematical Architecture?

**Research field:** Linear algebra, mathematical physics, quantum mechanics, geometry, and quantum information  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** STRUCTURE  
**Status:** Seventeenth investigation by writing order; follows Investigation 016 by examining the mathematical architecture used to represent quantum states, observables, transformations, and composite systems.

---

## 1. Why this is the next piece

Investigation 016 introduced quantum states, superposition, operators, eigenvalues, entanglement, and measurement.

Those concepts depend on a mathematical framework that deserves its own investigation.

That framework is linear algebra.

The next question is:

**Why can vectors, matrices, inner products, eigenvalues, and transformations describe so much of quantum mechanics?**

We are not going to assume that the mathematics is a picture of reality in every philosophical sense. We will first establish what the mathematics does, how it is used, and where experiments connect it to physical systems.

The distinction matters:

- A **vector** is a mathematical object in a vector space.
- A **quantum state vector** is a mathematical representation used in quantum theory.
- A **matrix** can represent a linear transformation after a basis has been selected.
- An **operator** represents a mathematical action on states or other vectors.
- An **eigenvalue** is a number associated with a vector that a transformation leaves in the same direction, up to scaling.
- A **measurement outcome** is a recorded physical result whose probabilities are predicted by the quantum formalism.

Our investigation will distinguish mathematical definitions, worked examples, physical applications, experimental evidence, and open questions.

The governing discipline remains:

**Identify the system. Define the mathematical space. Specify the basis. Define the transformation. Calculate the prediction. Connect it to measurement. Report limitations.**

**Every Piece of the Map is MORE of the Map.**

## 2. What is a vector?

In elementary geometry, a vector is often pictured as an arrow with magnitude and direction.

For example:

\[
\mathbf v=
\begin{pmatrix}
3\\
2
\end{pmatrix}.
\]

This vector has two components. In a two-dimensional Cartesian coordinate system, those components can describe a displacement of three units along one axis and two units along another.

Its length is:

\[
\|\mathbf v\|=\sqrt{3^2+2^2}=\sqrt{13}.
\]

But the arrow picture is not the definition of a vector.

A vector is an element of a mathematical structure called a vector space. Vector spaces can contain objects that are not ordinary arrows:
- ordered lists of numbers;
- polynomials;
- functions;
- matrices;
- sequences;
- quantum state vectors.

The common structure is that vectors can be added and multiplied by scalars according to specified rules.

### 2.1 Vector addition

For two vectors:

\[
\mathbf u=
\begin{pmatrix}1\\2\end{pmatrix},
\qquad
\mathbf v=
\begin{pmatrix}3\\4\end{pmatrix},
\]

their sum is:

\[
\mathbf u+\mathbf v=
\begin{pmatrix}4\\6\end{pmatrix}.
\]

### 2.2 Scalar multiplication

Multiplying a vector by a scalar changes its scale:

\[
2\mathbf u=
\begin{pmatrix}2\\4\end{pmatrix}.
\]

These operations are governed by consistent rules. They allow complicated objects to be combined and transformed systematically.

## 3. Vector spaces: the structure beneath the vectors

A vector space is a set of elements together with vector addition and scalar multiplication satisfying the vector-space axioms.

The scalars may be real numbers or complex numbers, depending on the space.

The axioms include:
- closure under addition;
- closure under scalar multiplication;
- associativity of addition;
- a zero vector;
- additive inverses;
- distributive laws;
- compatibility of scalar multiplication.

The importance of these rules is not merely that they organize notation.

They make it possible to construct a theory in which operations behave consistently.

### 3.1 A simple vector space

The set of all ordered pairs of real numbers,

\[
\mathbb R^2,
\]

is a vector space.

The set of all ordered triples,

\[
\mathbb R^3,
\]

is another.

But a vector space need not have only two or three dimensions.

### 3.2 Functions can be vectors

Consider the set of polynomials of degree at most two:

\[
p(x)=a+bx+cx^2.
\]

Each polynomial is specified by three coefficients:

\[
\begin{pmatrix}a\\b\\c\end{pmatrix}.
\]

Adding two such polynomials and multiplying by a scalar produces another polynomial of degree at most two.

Therefore, this collection forms a vector space.

This is an important expansion of the map: a vector need not be a physical arrow. It can be a function or another mathematical object.

### 3.3 Infinite-dimensional spaces

Quantum mechanics often uses Hilbert spaces, which may be infinite-dimensional.

A wavefunction can be treated as a vector in an appropriate function space, subject to mathematical conditions such as square-integrability.

The notation changes, but the underlying vector-space structure remains.

## 4. Linear combinations: building new vectors from existing ones

A linear combination of vectors is an expression of the form:

\[
\mathbf w=a\mathbf u+b\mathbf v,
\]

where a and b are scalars.

For example:

\[
\mathbf u=
\begin{pmatrix}1\\0\end{pmatrix},
\qquad
\mathbf v=
\begin{pmatrix}0\\1\end{pmatrix}.
\]

Then:

\[
\begin{pmatrix}3\\5\end{pmatrix}
=3\mathbf u+5\mathbf v.
\]

The two vectors provide building blocks for every vector in the plane.

This leads to the concept of a basis.

## 5. Basis: a coordinate system for a vector space

A basis is a linearly independent set of vectors that spans the space.

For the ordinary plane, one familiar basis is:

\[
\mathbf e_1=
\begin{pmatrix}1\\0\end{pmatrix},
\qquad
\mathbf e_2=
\begin{pmatrix}0\\1\end{pmatrix}.
\]

Every vector in the plane can be expressed uniquely as:

\[
\mathbf v=x\mathbf e_1+y\mathbf e_2.
\]

The coefficients x and y are the coordinates of the vector relative to this basis.

### 5.1 A different basis

We can choose a different pair of independent vectors:

\[
\mathbf b_1=
\begin{pmatrix}1\\1\end{pmatrix},
\qquad
\mathbf b_2=
\begin{pmatrix}1\\-1\end{pmatrix}.
\]

The same geometric vector can have different coordinates in this new basis.

The vector itself has not changed. Its coordinate description has changed.

This distinction is fundamental:

**Changing coordinates does not necessarily change the mathematical object being described.**

### 5.2 Why this matters in physics

Physics frequently uses different coordinate systems and bases because different descriptions make different relationships easier to see.

Examples include:
- Cartesian and polar coordinates;
- position and momentum representations;
- different spin measurement bases;
- normal modes in vibrating systems;
- eigenvector bases for suitable operators.

The basis is a descriptive framework. We must not confuse the representation with the physical system.

## 6. Linear transformations: what happens when vectors are changed?

A linear transformation maps vectors to vectors while preserving addition and scalar multiplication.

For a transformation T:

\[
T(a\mathbf u+b\mathbf v)
=aT(\mathbf u)+bT(\mathbf v).
\]

A simple example is:

\[
T\begin{pmatrix}x\\y\end{pmatrix}
=
\begin{pmatrix}2x\\3y\end{pmatrix}.
\]

This stretches the first coordinate by a factor of two and the second by a factor of three.

In matrix form:

\[
T(\mathbf v)=A\mathbf v,
\]

where:

\[
A=
\begin{pmatrix}
2&0\\
0&3
\end{pmatrix}.
\]

For:

\[
\mathbf v=
\begin{pmatrix}1\\1\end{pmatrix},
\]

we obtain:

\[
A\mathbf v=
\begin{pmatrix}2\\3\end{pmatrix}.
\]

### 6.1 Matrices represent transformations

A matrix is not itself the transformation in every possible description. It is a representation of the transformation relative to chosen bases.

Change the basis, and the matrix representing the same linear transformation may change.

This is another example of a distinction that must remain visible:

- the transformation;
- its matrix representation;
- the basis used to express it.

These are related, but they are not identical concepts.

## 7. Eigenvectors and eigenvalues: directions that a transformation preserves

Now we reach a central concept in Investigation 016.

An eigenvector of a linear transformation is a nonzero vector whose direction remains unchanged under that transformation.

The transformation may stretch, shrink, or reverse the vector.

Mathematically:

\[
A\mathbf v=\lambda\mathbf v.
\]

Here:
- A is the transformation matrix;
- \(\mathbf v\) is an eigenvector;
- \(\lambda\) is its eigenvalue.

### 7.1 A worked example

Take:

\[
A=
\begin{pmatrix}
2&0\\
0&3
\end{pmatrix}.
\]

For:

\[
\mathbf e_1=
\begin{pmatrix}1\\0\end{pmatrix},
\]

we find:

\[
A\mathbf e_1=
\begin{pmatrix}2\\0\end{pmatrix}
=2\mathbf e_1.
\]

Therefore, \(\mathbf e_1\) is an eigenvector with eigenvalue 2.

For:

\[
\mathbf e_2=
\begin{pmatrix}0\\1\end{pmatrix},
\]

we find:

\[
A\mathbf e_2=
\begin{pmatrix}0\\3\end{pmatrix}
=3\mathbf e_2.
\]

Therefore, \(\mathbf e_2\) is an eigenvector with eigenvalue 3.

### 7.2 Finding eigenvalues

Eigenvalues can be found by solving the characteristic equation:

\[
\det(A-\lambda I)=0.
\]

For the matrix above:

\[
\det
\begin{pmatrix}
2-\lambda&0\\
0&3-\lambda
\end{pmatrix}=0.
\]

Thus:

\[
(2-\lambda)(3-\lambda)=0.
\]

The eigenvalues are:

\[
\lambda_1=2,
\qquad
\lambda_2=3.
\]

### 7.3 Why eigenvalues matter

Eigenvalues appear throughout mathematics and physics:
- natural frequencies of vibrating systems;
- energy levels in quantum mechanics;
- normal modes in mechanical structures;
- stability analysis;
- population models;
- differential equations;
- principal component analysis;
- stability of dynamical systems.

They identify special values associated with a transformation.

But the meaning of an eigenvalue depends on the operator and the physical model. An eigenvalue is not automatically an energy or a frequency.

## 8. Inner products: measuring relationships between vectors

A vector space can be equipped with an inner product.

In ordinary real Euclidean space, the familiar dot product is:

\[
\mathbf u\cdot\mathbf v
=u_1v_1+u_2v_2.
\]

For:

\[
\mathbf u=
\begin{pmatrix}1\\2\end{pmatrix},
\qquad
\mathbf v=
\begin{pmatrix}3\\4\end{pmatrix},
\]

we obtain:

\[
\mathbf u\cdot\mathbf v=1(3)+2(4)=11.
\]

The inner product can define lengths and angles.

The norm is:

\[
\|\mathbf v\|=\sqrt{\langle\mathbf v,\mathbf v\rangle}.
\]

Two vectors are orthogonal when their inner product is zero.

### 8.1 Orthogonality

For the standard basis:

\[
\mathbf e_1\cdot\mathbf e_2=0.
\]

The vectors are perpendicular.

Orthogonality is more general than physical perpendicularity. In function spaces and quantum Hilbert spaces, orthogonal vectors need not be ordinary arrows at right angles in physical space.

### 8.2 Complex inner products

Quantum mechanics uses complex vector spaces.

For complex vectors, the inner product includes complex conjugation. One common convention is:

\[
\langle\mathbf u,\mathbf v\rangle
=\sum_i u_i^*v_i.
\]

This ensures that the squared norm is nonnegative:

\[
\langle\mathbf v,\mathbf v\rangle
=\sum_i|v_i|^2\geq0.
\]

The complex structure is essential to the standard mathematical formalism of quantum mechanics.

## 9. Hilbert spaces: the mathematical home of quantum states

A Hilbert space is a complete inner-product vector space.

It combines:
- vector-space structure;
- an inner product;
- a norm derived from that inner product;
- completeness with respect to the norm.

Finite-dimensional complex vector spaces are familiar examples.

Quantum mechanics also uses infinite-dimensional Hilbert spaces, including spaces of square-integrable wavefunctions.

### 9.1 Why completeness matters

Completeness means that a sequence of vectors that becomes arbitrarily close to itself in the appropriate mathematical sense has a limit that remains inside the space.

This technical property supports the mathematical treatment of limits, convergence, and operators.

### 9.2 Quantum states

In the usual formalism, a pure quantum state is represented by a normalized vector in a complex Hilbert space.

The global phase of a state vector does not change the physical predictions:

\[
|\psi\rangle
\quad\text{and}\quad
e^{i\theta}|\psi\rangle
\]

represent the same physical pure state in standard quantum mechanics.

The distinction between mathematical representation and physical state is important here: multiple vectors related by a global phase encode the same physical state.

## 10. Hermitian and self-adjoint operators: connecting mathematics to observables

Quantum observables are represented, in the standard formalism, by self-adjoint operators.

In finite-dimensional complex spaces, a Hermitian matrix satisfies:

\[
A^\dagger=A,
\]

where the dagger means conjugate transpose.

A key property is that its eigenvalues are real.

This matters because measurement outcomes associated with ordinary observables are real-valued.

### 10.1 A simple Hermitian matrix

Consider:

\[
A=
\begin{pmatrix}
1&0\\
0&-1
\end{pmatrix}.
\]

It is Hermitian.

Its eigenvalues are +1 and -1.

In a suitable physical model, these values could represent the two outcomes of a spin component in units chosen for convenience.

The matrix alone does not tell us which physical observable is being modeled. That requires a physical identification of the system and measurement procedure.

### 10.2 A necessary mathematical qualification

In infinite-dimensional Hilbert spaces, self-adjointness is more subtle than simply equating an operator with its conjugate transpose. Domains of unbounded operators matter.

Position, momentum, and many other important operators require careful mathematical treatment.

We will not hide that complexity by treating every infinite-dimensional operator as an ordinary finite matrix.

## 11. Unitary transformations: preserving quantum probability

A unitary operator U satisfies:

\[
U^\dagger U=UU^\dagger=I.
\]

A unitary transformation preserves inner products:

\[
\langle U\psi,U\phi\rangle
=\langle\psi,\phi\rangle.
\]

Therefore, it preserves norms and normalization.

For a quantum state:

\[
|\psi'\rangle=U|\psi\rangle.
\]

The transformed state remains normalized if the original state was normalized.

### 11.1 Why unitary transformations matter

Unitary transformations describe:
- closed-system quantum time evolution;
- changes of basis;
- quantum gates in idealized quantum circuits;
- rotations of quantum states;
- transformations between equivalent representations.

For a closed quantum system, time evolution is represented by a unitary operator under the standard framework.

### 11.2 A two-dimensional example

A familiar real rotation matrix is:

\[
R(\theta)=
\begin{pmatrix}
\cos\theta&-\sin\theta\\
\sin\theta&\cos\theta
\end{pmatrix}.
\]

It preserves vector lengths and angles.

Quantum mechanics generalizes the idea to complex unitary transformations.

The connection is mathematical: both preserve the inner-product structure. Their physical interpretations depend on the system.

## 12. The quantum two-state system: putting the pieces together

Investigation 016 introduced a two-state quantum system:

\[
|\psi\rangle=\alpha|0\rangle+\beta|1\rangle.
\]

Now we can see the mathematical architecture beneath it.

The basis states are:

\[
|0\rangle=
\begin{pmatrix}1\\0\end{pmatrix},
\qquad
|1\rangle=
\begin{pmatrix}0\\1\end{pmatrix}.
\]

The state is:

\[
|\psi\rangle=
\begin{pmatrix}\alpha\\\beta\end{pmatrix}.
\]

Normalization requires:

\[
|\alpha|^2+|\beta|^2=1.
\]

The inner product with itself is one.

The measurement in this basis has projectors:

\[
P_0=
\begin{pmatrix}1&0\\0&0\end{pmatrix},
\qquad
P_1=
\begin{pmatrix}0&0\\0&1\end{pmatrix}.
\]

The Born rule gives:

\[
p(0)=\langle\psi|P_0|\psi\rangle=|\alpha|^2,
\]

\[
p(1)=\langle\psi|P_1|\psi\rangle=|\beta|^2.
\]

We can now identify every mathematical role:
- vector: the state representation;
- basis: the measurement alternatives;
- inner product: the structure used to calculate amplitudes and probabilities;
- projector: the mathematical representation of an outcome subspace;
- Born rule: the probability assignment.

The physical experiment still requires a prepared system, an apparatus, calibration, and recorded outcomes.

## 13. A basis change: the same state, a different question

Consider the normalized state:

\[
|+\rangle=\frac{1}{\sqrt2}
\begin{pmatrix}1\\1\end{pmatrix}.
\]

In the 0/1 basis, the Born rule gives:

\[
p(0)=\frac12,
\qquad
p(1)=\frac12.
\]

Now define another orthonormal basis:

\[
|+\rangle=\frac{1}{\sqrt2}
\begin{pmatrix}1\\1\end{pmatrix},
\qquad
| -\rangle=\frac{1}{\sqrt2}
\begin{pmatrix}1\\-1\end{pmatrix}.
\]

The same state is exactly the first vector of this new basis.

A measurement in the plus/minus basis therefore gives:

\[
p(+)=1,
\qquad
p(-)=0.
\]

The system was not changed merely by choosing a different mathematical basis.

The measurement question changed.

This is a crucial point in quantum mechanics: outcome probabilities depend on the observable and measurement basis.

## 14. Tensor products: when one system becomes two

A major step beyond a single quantum system is describing composite systems.

If system A has a state space H_A and system B has a state space H_B, the combined space is:

\[
\mathcal H_A\otimes\mathcal H_B.
\]

This is called a tensor product.

For two two-state systems, the combined space has four basis states:

\[
|00\rangle,\quad
|01\rangle,\quad
|10\rangle,\quad
|11\rangle.
\]

### 14.1 Product states

A separable state can be written as:

\[
|\psi_A\rangle\otimes|\psi_B\rangle.
\]

For example:

\[
\left(\frac{|0\rangle+|1\rangle}{\sqrt2}\right)
\otimes|0\rangle
=
\frac{|00\rangle+|10\rangle}{\sqrt2}.
\]

### 14.2 Entangled states

The Bell state:

\[
|\Phi^+\rangle
=\frac{|00\rangle+|11\rangle}{\sqrt2}
\]

cannot be factored into a product of two individual pure states.

That is entanglement.

The tensor product is not just a convenient way to write two lists next to each other. It defines the mathematical space of the combined system and allows correlations that cannot be represented as independent pure states of the parts.

This is the mathematical structure behind the entanglement examined in Investigation 016.

## 15. The connection to symmetry and group theory

Investigation 009 examined symmetry and group theory.

Linear algebra provides a natural language for representing many transformations associated with symmetry.

A group can act on a vector space through linear transformations. Such an action is called a representation.

For example, rotations in three-dimensional space can be represented by matrices acting on vectors.

In quantum mechanics, symmetry transformations are often represented by unitary or, in some contexts, antiunitary operators.

### 15.1 Why this connection matters

Symmetry can constrain:
- which transitions are allowed;
- how states transform;
- degeneracies in energy levels;
- conservation laws;
- relationships among physical observables.

This connects Investigation 009 to Investigations 016 and 017.

But we must state the connection precisely: not every mathematical symmetry is automatically a physical symmetry. The transformation must correspond to a symmetry of the physical laws and system under consideration.

## 16. The connection to differential equations and natural modes

Eigenvalues and eigenvectors also appear in classical physics.

Consider a system of coupled linear differential equations:

\[
\frac{d\mathbf x}{dt}=A\mathbf x.
\]

Solutions can often be understood by examining the eigenvalues and eigenvectors of A.

The eigenvalues determine characteristic growth, decay, or oscillation behavior, while eigenvectors identify corresponding modes.

This structure appears in:
- coupled oscillators;
- electrical circuits;
- mechanical vibrations;
- stability analysis;
- heat-flow approximations;
- population dynamics.

The same mathematical tools can describe different physical systems.

That does not mean the systems are physically identical. It means their mathematical models share a structure.

This is a powerful map connection: one mathematical tool can serve as a bridge between distinct scientific fields.

## 17. A worked example: a quantum spin measurement

For a spin-1/2 system, the Pauli matrices are:

\[
\sigma_x=
\begin{pmatrix}0&1\\1&0\end{pmatrix},
\qquad
\sigma_y=
\begin{pmatrix}0&-i\\i&0\end{pmatrix},
\qquad
\sigma_z=
\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
\]

Each is Hermitian.

For the z component, the eigenvectors are:

\[
|0\rangle=
\begin{pmatrix}1\\0\end{pmatrix},
\qquad
|1\rangle=
\begin{pmatrix}0\\1\end{pmatrix},
\]

with eigenvalues +1 and -1.

The physical spin observable is:

\[
\hat S_z=\frac{\hbar}{2}\sigma_z.
\]

Its eigenvalues are:

\[
+\frac{\hbar}{2},
\qquad
-\frac{\hbar}{2}.
\]

For the state:

\[
|+x\rangle
=\frac{1}{\sqrt2}
\begin{pmatrix}1\\1\end{pmatrix},
\]

a measurement of z spin gives equal probabilities:

\[
p\left(+\frac{\hbar}{2}\right)=\frac12,
\qquad
p\left(-\frac{\hbar}{2}\right)=\frac12.
\]

The mathematical calculation predicts the distribution.

A Stern–Gerlach-type measurement provides a physical procedure for testing the corresponding spin-component statistics, with details depending on the particles and apparatus used.

## 18. What linear algebra establishes—and what it does not

### Established mathematical facts

- Vector spaces support consistent addition and scalar multiplication.
- Bases provide coordinate descriptions of vectors.
- Linear transformations can be represented by matrices relative to chosen bases.
- Eigenvectors and eigenvalues identify invariant directions and associated scaling factors.
- Inner products define angles, orthogonality, and norms in suitable spaces.
- Hilbert spaces provide the mathematical setting used for quantum states.
- Hermitian matrices have real eigenvalues.
- Unitary transformations preserve inner products and norms.
- Tensor products describe the state spaces of composite quantum systems.
- These structures are central to the standard mathematical formalism of quantum mechanics.

### Connections supported by the map

- Investigation 009: group representations and symmetry transformations.
- Investigation 011: normal modes, waves, and interference.
- Investigation 012: conserved quantities and the mathematical structure of dynamics.
- Investigation 014: coordinate-independent mathematical descriptions and transformations.
- Investigation 016: quantum states, operators, measurement, and entanglement.

### Not established

- That every mathematical vector corresponds to a physical object.
- That a chosen basis is an independently existing physical structure.
- That every eigenvalue is a measurable physical quantity.
- That every linear transformation is physically realizable.
- That the mathematical success of quantum mechanics alone settles the interpretation of its state vector.
- That mathematical elegance proves a theological or metaphysical conclusion.
- That all physical laws are linear in every regime.

## 19. The New Witness: investigating mathematical structure

For each application of linear algebra, ask:

1. **Space:** What vector space is being used?
2. **Scalars:** Are the scalars real or complex?
3. **Elements:** What does a vector represent in this model?
4. **Basis:** Which basis is selected, and why?
5. **Transformation:** What operation acts on the vectors?
6. **Matrix:** Is the matrix the transformation itself or its representation in a chosen basis?
7. **Eigenstructure:** What do the eigenvalues and eigenvectors mean in this physical model?
8. **Inner product:** What does the inner product represent?
9. **Operator:** What physical quantity or process is associated with the operator?
10. **Measurement:** How is the mathematical prediction connected to a physical procedure?
11. **Evidence:** What recorded result tests the prediction?
12. **Limit:** What does the mathematics not establish?

## 20. Witness finding

**The vector witness:** vectors are elements of mathematical spaces, not necessarily physical arrows.

**The space witness:** vector spaces provide consistent rules for combining and scaling mathematical objects.

**The basis witness:** a basis provides a coordinate description; changing the basis can change the representation without changing the underlying vector.

**The transformation witness:** linear transformations preserve the structure of addition and scalar multiplication.

**The eigenvalue witness:** eigenvectors identify directions preserved by a transformation, while eigenvalues describe the corresponding scaling.

**The inner-product witness:** inner products establish mathematical relationships such as length, orthogonality, and probability amplitudes in quantum theory.

**The Hilbert-space witness:** quantum states are represented in complex Hilbert spaces within the standard formalism.

**The operator witness:** self-adjoint operators represent observables, with real spectral values associated with possible measurement outcomes.

**The unitary witness:** unitary transformations preserve inner products and therefore preserve state normalization.

**The tensor-product witness:** composite quantum systems have a joint mathematical structure that permits entangled states.

**The alignment finding:** the mathematical representation, basis, transformation, physical observable, and recorded result must not be confused.

**The GUA-W finding:** the same mathematical architecture can appear across different scientific fields. Each appearance adds a connection to the map, but the physical meaning must be established independently in each application.

## 21. Conclusion — the architecture beneath the quantum map

We began with a question:

**Why does quantum mechanics depend on vectors, transformations, and eigenvalues?**

We have now identified the mathematical architecture:

- Vector spaces allow mathematical objects to be combined.
- Bases provide coordinate descriptions.
- Linear transformations describe structured changes.
- Eigenvalues identify special values associated with transformations.
- Inner products provide norms and relationships between vectors.
- Hilbert spaces provide the mathematical setting for quantum states.
- Hermitian operators represent observables.
- Unitary transformations describe probability-preserving evolution.
- Tensor products describe composite systems and make entanglement mathematically possible.

Now look at the connections:

Investigation 009 introduced symmetry and group theory.

Investigation 011 introduced waves and resonance.

Investigation 014 introduced manifolds, tensors, and differential geometry.

Investigation 016 introduced quantum states, operators, and measurement.

Investigation 017 reveals the mathematical architecture connecting many of those pieces.

The same mathematical structure can be useful in very different physical settings. That is not evidence that every setting is the same thing. It is evidence that the map contains reusable mathematical relationships.

We have moved from asking what a quantum state is to examining the mathematical space in which it is represented.

That is another piece of the map.

**Every Piece of the Map is MORE of the Map.**

### The next investigation

**Scientific Investigation 018 — Probability, Statistics, and Information Theory: How Do We Move from Mathematical Possibilities to Measured Evidence?**

The next study should investigate:
- probability spaces and random variables;
- probability distributions;
- conditional probability and Bayes' theorem;
- expectation, variance, and standard deviation;
- sampling and statistical uncertainty;
- information and entropy;
- Shannon information;
- the relationship between probability and quantum measurement;
- the difference between information, physical evidence, and interpretation.

This is a natural next step because Investigation 016 gave us quantum probabilities, while Investigation 017 gave us the mathematical architecture.

Now we need to examine how predictions are tested against actual observations.

**Every Piece of the Map is MORE of the Map.**

---

## References and further reading

1. Axler, Sheldon. *Linear Algebra Done Right*, 3rd edition. Springer (2015). DOI: 10.1007/978-3-319-11080-6.

2. Strang, Gilbert. *Introduction to Linear Algebra*, 5th edition. Wellesley-Cambridge Press (2016).

3. Halmos, Paul R. *Finite-Dimensional Vector Spaces*, 2nd edition. Springer (1974).

4. Kreyszig, Erwin. *Introductory Functional Analysis with Applications*. Wiley (1978).

5. von Neumann, John. *Mathematical Foundations of Quantum Mechanics*. Princeton University Press (1955 English translation).

6. Nielsen, Michael A., and Isaac L. Chuang. *Quantum Computation and Quantum Information*, 10th anniversary edition. Cambridge University Press (2010).

7. Griffiths, David J., and Darrell F. Schroeter. *Introduction to Quantum Mechanics*, 3rd edition. Cambridge University Press (2018).

8. Sakurai, J. J., and Jim Napolitano. *Modern Quantum Mechanics*, 3rd edition. Cambridge University Press (2020).

9. MIT OpenCourseWare. *18.06 Linear Algebra*, Gilbert Strang. Course lectures and materials.

10. NIST. *Digital Library of Mathematical Functions*. Reference material for mathematical functions and related structures.

11. IBM Quantum Learning. Educational materials on quantum states, gates, measurement, and quantum circuits.

These references support the mathematical definitions and their applications. The investigation distinguishes the mathematical framework from the physical interpretation of quantum theory.

---

## Research map checkpoint

The investigation numbers record writing order, not a claim that every scientific field has been exhausted.

**Recent sequence:**

- Investigation 009 — Symmetry and Group Theory.
- Investigation 010 — Electromagnetism.
- Investigation 011 — Waves, Frequency, and Resonance.
- Investigation 012 — Conservation Laws.
- Investigation 013 — Fields, Forces, and Spacetime.
- Investigation 014 — Calculus on Manifolds, Tensors, and Differential Geometry.
- Investigation 015 — Black Holes: Horizons, Singularities, and the Limits of Observation.
- Investigation 016 — Quantum Mechanics and the Measurement Problem.
- Investigation 017 — Linear Algebra, Eigenvalues, and Vector Spaces.

**Next research direction:** Probability, Statistics, and Information Theory — moving from mathematical predictions to measured evidence.

**Every Piece of the Map is MORE of the Map.**
