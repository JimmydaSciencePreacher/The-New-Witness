# Scientific Investigation 009
## Electromagnetism: Electric Charge, Fields, and Their Relationships

**Research field:** Classical electromagnetism, electrodynamics, materials science, and special relativity  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Mathematical laws, physical mechanisms, measured quantities, and interpretation are distinguished throughout.

---

## 1. The question before us

The First Science Study asks:

> **How do fields, charges, currents, and materials relate in measurable ways?**

This investigation follows gravity and orbital mechanics. That sequence is useful because gravity and electromagnetism are both long-range interactions described by fields and mathematical laws. Yet they are not the same interaction, and their differences matter.

Gravity relates to mass-energy and, in general relativity, spacetime geometry. Electromagnetism relates to electric charge and currents, and is described classically by electric and magnetic fields.

The central ALIGNMENT question is:

> **What is the source, what field does it produce, how does that field act on other charges, and what measurements establish the relationship?**

The investigation must also connect the separate pieces of the science map. Electric and magnetic phenomena are not unrelated subjects placed side by side. They are linked parts of one electromagnetic theory. That unification will make the next subject—waves, frequency, and resonance—easier to see.

We will proceed carefully:

1. Define electric charge and the electric field.
2. Examine the force on a charge.
3. Define current and the magnetic field.
4. Examine how electric and magnetic fields influence moving charges.
5. Establish the four Maxwell equations.
6. Show how changing fields connect electricity and magnetism.
7. Derive the existence and speed of electromagnetic waves in vacuum.
8. Identify how materials alter electromagnetic behavior.
9. Compare predictions with measurement and state the limits of the classical model.

## 2. Define the system: charge, field, and reference

### 2.1 Electric charge

Electric charge is a property of matter that determines how it participates in electromagnetic interactions.

There are two signs of electric charge:

- positive;
- negative.

Charges of the same sign repel; charges of opposite sign attract.

The SI unit of charge is the coulomb (C).

The elementary charge has magnitude:

\[
e=1.602176634\times10^{-19}\ \mathrm{C}
\]

This value is exact in the modern SI definition. A proton carries charge \(+e\), and an electron carries charge \(-e\).

The net charge of a body is the algebraic sum of its constituent charges. Ordinary matter is often nearly electrically neutral because positive and negative charges balance.

**Self-correction:** A neutral object is not an object without charged particles. It is an object whose total positive and negative charges balance.

### 2.2 Charge is conserved

In ordinary electromagnetic processes, electric charge is conserved. Charge can move from one region to another, but the total charge of an isolated system does not simply appear or disappear.

The local mathematical expression of charge conservation is the continuity equation:

\[
\frac{\partial \rho}{\partial t}+\nabla\cdot\mathbf J=0
\]

where:

- \(\rho\) is charge density;
- \(\mathbf J\) is current density;
- \(\nabla\cdot\mathbf J\) measures the net outward flow of current density from a small region.

The equation says that a decrease of charge inside a region is accounted for by net charge flowing out of it.

This relationship will reappear when we examine Maxwell's equations.

### 2.3 What is a field?

A field assigns a value to each point in a region of space and, when it changes, to each point in time.

An electric field \(\mathbf E\) is a vector field. It specifies the electric force per unit positive test charge at a location:

\[
\mathbf E=\frac{\mathbf F}{q}
\]

Equivalently, the electric force on a charge q placed in a known electric field is:

\[
\boxed{\mathbf F_E=q\mathbf E}
\]

The field is a way to describe how a source charge influences the space around it and how another charge responds when placed there.

The field is not simply a drawing of force lines. The arrows and lines in diagrams represent the direction and relative strength of a vector field; they are visualization tools.

### 2.4 Reference and measurement

An electromagnetic measurement requires a specified reference:

- a coordinate frame;
- a time standard;
- a location;
- a choice of units;
- and, where relevant, the material and boundary conditions.

Electric and magnetic fields are frame-dependent quantities. Observers moving relative to one another can assign different electric and magnetic field components to the same electromagnetic situation. The combined electromagnetic field is described consistently by special relativity.

This point will become important: electricity and magnetism are distinct aspects of one electromagnetic field, not two wholly independent substances.

## 3. Coulomb's law: the electric force between stationary point charges

For two stationary point charges in vacuum, Coulomb's law gives the magnitude of the electric force:

\[
F=k_e\frac{|q_1q_2|}{r^2}
\]

where:

- \(q_1\) and \(q_2\) are the charges;
- r is the distance between them;
- \(k_e\) is Coulomb's constant.

In SI units:

\[
k_e=\frac{1}{4\pi\varepsilon_0}
\]

and therefore:

\[
F=\frac{1}{4\pi\varepsilon_0}
\frac{|q_1q_2|}{r^2}
\]

Here \(\varepsilon_0\) is the vacuum permittivity.

The force acts along the line joining the charges. Its direction depends on the signs of the charges:

- like signs repel;
- unlike signs attract.

### 3.1 The inverse-square relationship

For fixed point charges in vacuum, doubling the separation reduces the force magnitude to one quarter:

\[
F(2r)=\frac{1}{4}F(r)
\]

This resembles the inverse-square dependence in Newtonian gravity.

That resemblance is mathematically important, but it does not mean the interactions are identical.

| Feature | Newtonian gravity | Electrostatic force in vacuum |
|---|---|---|
| Source | Mass | Electric charge |
| Sign | Ordinary mass is positive | Charge can be positive or negative |
| Point-source dependence | Inverse square | Inverse square |
| Response | Gravitational attraction | Attraction or repulsion |
| Cancellation | No ordinary negative mass counterpart in Newtonian gravity | Opposite charges can neutralize net charge |
| Screening | No ordinary electrostatic-style shielding of gravity | Materials can redistribute charge and screen fields |

The inverse-square form arises in both theories, but the physical sources and interactions differ.

### 3.2 Electric field of a point charge

The electric field produced by a point charge q at distance r in vacuum is:

\[
\boxed{\mathbf E=
\frac{1}{4\pi\varepsilon_0}
\frac{q}{r^2}\hat{\mathbf r}}
\]

where \(\hat{\mathbf r}\) points radially outward from the source.

For positive q, the field points outward. For negative q, it points inward.

The field describes the force that a positive test charge would experience, divided by that test charge.

### 3.3 Superposition

When multiple charges are present, the total electric field is the vector sum of the fields from each charge:

\[
\mathbf E_{\mathrm{total}}=\sum_i\mathbf E_i
\]

This is the principle of superposition.

The contributions do not simply add as positive magnitudes. Direction matters.

For continuous charge distributions, sums become integrals over the charge distribution.

Superposition is a powerful feature of classical electromagnetism, but it does not mean every material responds linearly under every condition. The field equations in vacuum are linear; material responses can be nonlinear.

## 4. Electric potential: energy and the field

The electric field describes force per unit charge. Electric potential describes electric potential energy per unit charge.

For a test charge q with potential energy U:

\[
V=\frac{U}{q}
\]

The SI unit is the volt:

\[
1\ \mathrm{V}=1\ \mathrm{J/C}
\]

For electrostatics, the electric field and potential are related by:

\[
\mathbf E=-\nabla V
\]

The negative sign means the electric field points in the direction in which electric potential decreases most rapidly.

For a point charge, choosing zero potential at infinity:

\[
V(r)=\frac{1}{4\pi\varepsilon_0}\frac{q}{r}
\]

Potential is a scalar; electric field is a vector.

This distinction matters when analyzing complex systems. Potentials can often be added as scalars, while fields must be added as vectors.

### 4.1 Voltage is a difference

A voltmeter measures a potential difference between two points, not an absolute universal voltage at one point.

The reference point must be specified. In circuit diagrams, a node may be chosen as ground or zero potential for convenience. That choice is a reference convention, not a claim that the point has no electromagnetic properties.

## 5. Current: moving charge

Electric current is the rate at which charge crosses a chosen surface:

\[
I=\frac{dQ}{dt}
\]

For steady current:

\[
I=\frac{\Delta Q}{\Delta t}
\]

The SI unit is the ampere (A), equivalent to one coulomb per second.

Current density \(\mathbf J\) describes current flow per unit area, including direction.

For a uniform current through a surface perpendicular to the flow:

\[
I=JA
\]

where J is the magnitude of current density and A is the cross-sectional area.

In a simple conductor with charge carriers of number density n, charge q, and average drift velocity \(\mathbf v_d\):

\[
\mathbf J=nq\mathbf v_d
\]

The direction of conventional current is defined as the direction positive charge would move. In a metal, electrons carry most of the current and drift opposite to conventional current.

**Self-correction:** The drift speed of electrons in a wire is not the same as the speed at which an electrical signal propagates through the circuit. Signal propagation is associated with changes in the electromagnetic field and is much faster than the average drift of the charge carriers.

## 6. The magnetic field

A magnetic field \(\mathbf B\) is a vector field associated with moving charges, electric currents, and changing electric fields.

Its SI unit is the tesla (T).

A magnetic field acts on moving electric charges and on current-carrying conductors. Unlike the electric force, the magnetic part of the force on a point charge is perpendicular to the charge's velocity.

The magnetic field is not adequately described as a second version of the electric field. It has its own measurable effects, but it is coupled to the electric field through Maxwell's equations and special relativity.

### 6.1 Magnetic force on a moving charge

The magnetic force on a charge q moving with velocity \(\mathbf v\) through a magnetic field \(\mathbf B\) is:

\[
\mathbf F_B=q(\mathbf v\times\mathbf B)
\]

The cross product means the force is perpendicular to both the velocity and magnetic field, when they are not parallel.

Its magnitude is:

\[
F_B=|q|vB\sin\theta
\]

where θ is the angle between velocity and magnetic field.

Consequences:

- If the charge is stationary, the magnetic force on that point charge is zero.
- If the charge moves parallel to the magnetic field, the magnetic force is zero.
- If the charge moves perpendicular to the magnetic field, the magnetic force magnitude is greatest for fixed q, v, and B.

The sign of q determines the force direction.

### 6.2 The Lorentz force law

Electric and magnetic forces combine in the Lorentz force law:

\[
\boxed{\mathbf F=q(\mathbf E+\mathbf v\times\mathbf B)}
\]

This equation is central to classical electromagnetism.

It tells us how a charged particle responds to the electric and magnetic fields at its location.

The electric part can change a particle's kinetic energy. The magnetic part is perpendicular to the instantaneous velocity and therefore does no work on an ideal point charge by itself:

\[
\mathbf v\cdot(\mathbf v\times\mathbf B)=0
\]

A magnetic field can change the direction of a particle's motion without changing its speed, provided no electric field or other force does work.

## 7. Currents produce magnetic fields

A moving charge produces magnetic effects. In ordinary circuits, the collective motion of charge is current, and current produces magnetic fields.

For a long straight wire carrying steady current I, the magnetic field at perpendicular distance r in vacuum is:

\[
B=\frac{\mu_0 I}{2\pi r}
\]

where \(\mu_0\) is the vacuum permeability.

The field lines form circles around the wire. Their direction is given by the right-hand rule for conventional current.

For a circular loop or coil, the field geometry is different. A coil can produce a field resembling that of a bar magnet, particularly when many turns are closely wound.

### 7.1 Magnetic field is not limited to permanent magnets

A permanent magnet is one source of a magnetic field, but magnetic fields also arise from electric currents and changing electric fields.

At the microscopic level, magnetic behavior in materials is connected with electron magnetic moments, including spin and orbital contributions, and with how those moments are arranged and interact.

A permanent magnet is therefore not a separate exception to electromagnetism. Its behavior is part of the same theory.

## 8. Maxwell's equations: the alignment of the whole electromagnetic system

The previous sections introduced electric charge, electric fields, current, and magnetic fields separately.

Maxwell's equations show how these are related.

They are not four unrelated rules. Together they describe how electric and magnetic fields are sourced, constrained, and changed.

In SI units, the differential form is:

### 8.1 Gauss's law for electricity

\[
\boxed{\nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0}}
\]

Electric charge density is a source or sink of electric field.

Positive charge is associated with outward electric flux; negative charge with inward flux.

### 8.2 Gauss's law for magnetism

\[
\boxed{\nabla\cdot\mathbf B=0}
\]

In classical electromagnetism, the net magnetic flux through a closed surface is zero.

This expresses the absence of observed isolated magnetic monopoles in the standard Maxwell theory: magnetic field lines do not begin or end at an isolated magnetic charge. They form closed loops or extend through the system in a way consistent with zero divergence.

**Careful limit:** This equation describes established classical electromagnetism. The existence or nonexistence of magnetic monopoles as fundamental particles remains a question in theoretical physics and experimental searches. No confirmed magnetic monopole has been established.

### 8.3 Faraday's law of induction

\[
\boxed{\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}}
\]

A changing magnetic field is associated with a circulating electric field.

This is the foundation of electromagnetic induction.

It explains why changing magnetic flux through a conducting loop can produce an induced electromotive force and, if the circuit is closed, a current.

The induced electric field is not limited to the presence of a battery or stationary charge separation.

### 8.4 The Ampère–Maxwell law

\[
\boxed{\nabla\times\mathbf B=
\mu_0\mathbf J+\mu_0\varepsilon_0
\frac{\partial\mathbf E}{\partial t}}
\]

Magnetic fields are associated with electric current density and with changing electric fields.

The second term is Maxwell's displacement-current contribution.

It is essential to the consistency of the theory and to the prediction of electromagnetic waves.

### 8.5 The integral form

The same equations can be expressed over surfaces and loops:

**Gauss's law for electricity**

\[
\oint_S\mathbf E\cdot d\mathbf A=
\frac{Q_{\mathrm{enc}}}{\varepsilon_0}
\]

**Gauss's law for magnetism**

\[
\oint_S\mathbf B\cdot d\mathbf A=0
\]

**Faraday's law**

\[
\oint_C\mathbf E\cdot d\mathbf l=
-\frac{d}{dt}\int_S\mathbf B\cdot d\mathbf A
\]

**Ampère–Maxwell law**

\[
\oint_C\mathbf B\cdot d\mathbf l=
\mu_0 I_{\mathrm{enc}}+
\mu_0\varepsilon_0\frac{d}{dt}
\int_S\mathbf E\cdot d\mathbf A
\]

Here S is a surface, C is its boundary loop, and the orientation of the loop and surface follow the right-hand convention.

The integral equations make the relationship between fields and measurable flux through surfaces or around loops especially clear.

## 9. Why Maxwell's correction matters: charge conservation and consistency

Before Maxwell's displacement-current term, the original Ampère law was written for steady currents:

\[
\nabla\times\mathbf B=\mu_0\mathbf J
\]

That form is not sufficient for all time-dependent situations.

Take the divergence of both sides. The divergence of a curl is zero:

\[
\nabla\cdot(\nabla\times\mathbf B)=0
\]

Therefore the uncorrected equation would require:

\[
\nabla\cdot\mathbf J=0
\]

But charge conservation says:

\[
\nabla\cdot\mathbf J=-\frac{\partial\rho}{\partial t}
\]

For changing charge density, these statements are not generally compatible.

Maxwell's additional term resolves the inconsistency. Taking the divergence of the full Ampère–Maxwell law gives:

\[
0=\mu_0\nabla\cdot\mathbf J+
\mu_0\varepsilon_0\frac{\partial}{\partial t}
(\nabla\cdot\mathbf E)
\]

Using Gauss's law:

\[
\nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0}
\]

we obtain:

\[
0=\mu_0\left(
\nabla\cdot\mathbf J+\frac{\partial\rho}{\partial t}
\right)
\]

which is exactly the continuity equation.

This is a particularly clear example of ALIGNMENT:

- charge density;
- current density;
- electric field;
- magnetic field;
- and the laws connecting them

must fit together consistently.

The displacement-current term is not an optional decoration. It makes the time-dependent equations compatible with local charge conservation.

## 10. Electromagnetic induction: changing magnetic flux

Faraday's law can be written as:

\[
\mathcal E=-\frac{d\Phi_B}{dt}
\]

for a single loop, where \(\mathcal E\) is the induced electromotive force and \(\Phi_B\) is the magnetic flux through the loop.

Magnetic flux is:

\[
\Phi_B=\int_S\mathbf B\cdot d\mathbf A
\]

For a uniform magnetic field across a flat surface:

\[
\Phi_B=BA\cos\theta
\]

where θ is the angle between the magnetic field and the surface's area vector.

The flux can change when:

- the magnetic field strength changes;
- the loop area changes;
- the loop rotates relative to the field;
- or the field and loop geometry change with time.

The minus sign in Faraday's law expresses Lenz's law: the induced current's magnetic effect opposes the change in magnetic flux that produced it.

This does not mean the induced field always opposes the original magnetic field. It opposes the *change in flux*.

### 10.1 Generators

An electric generator converts mechanical energy into electrical energy through electromagnetic induction.

A coil or conductor is moved or rotated in a magnetic field, changing the magnetic flux linked with the circuit. The resulting induced electromotive force can drive current.

The energy is not created by the magnetic field. Mechanical work is supplied to the generator, and electromagnetic interactions transfer that energy to the electrical circuit.

### 10.2 Transformers

A transformer uses changing current in one coil to create a changing magnetic field, which induces an electromotive force in another coil.

For an ideal transformer:

\[
\frac{V_s}{V_p}=\frac{N_s}{N_p}
\]

where:

- \(V_p\) and \(V_s\) are primary and secondary voltages;
- \(N_p\) and \(N_s\) are the numbers of turns.

The ideal relation assumes negligible losses and appropriate coupling. Real transformers have resistance, leakage flux, core losses, and other nonideal effects.

A transformer requires changing magnetic flux. A steady direct current in an ideal steady-state transformer does not continuously induce a secondary voltage.

## 11. Electromagnetic waves: the bridge to the next investigation

The four Maxwell equations predict that changing electric and magnetic fields can sustain one another as a wave in vacuum.

In a charge-free and current-free region:

\[
\rho=0,\qquad \mathbf J=0
\]

Maxwell's equations reduce to:

\[
\nabla\cdot\mathbf E=0,\qquad
\nabla\cdot\mathbf B=0
\]

\[
\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}
\]

\[
\nabla\times\mathbf B=
\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}
\]

Taking the curl of Faraday's law and using the vector identity

\[
\nabla\times(\nabla\times\mathbf E)
=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E
\]

gives, because \(\nabla\cdot\mathbf E=0\):

\[
\nabla^2\mathbf E
=\mu_0\varepsilon_0
\frac{\partial^2\mathbf E}{\partial t^2}
\]

Similarly:

\[
\nabla^2\mathbf B
=\mu_0\varepsilon_0
\frac{\partial^2\mathbf B}{\partial t^2}
\]

These are wave equations. Their propagation speed in vacuum is:

\[
\boxed{c=\frac{1}{\sqrt{\mu_0\varepsilon_0}}}
\]

This is the speed of light in vacuum.

The numerical value is:

\[
c=299\,792\,458\ \mathrm{m/s}
\]

The value of c is exact in the SI system.

This is one of the most consequential alignments in physics: the constants describing electric and magnetic response combine to give the propagation speed of electromagnetic waves in vacuum.

The result is not merely that light happens to travel at a certain speed. Classical electromagnetism predicts a wave speed from the electromagnetic constants, and measured light propagates at that speed in vacuum.

### 11.1 What is waving?

An electromagnetic wave consists of changing electric and magnetic fields.

For a plane wave in vacuum:

- the electric field is transverse to the direction of propagation;
- the magnetic field is transverse to the direction of propagation;
- the electric and magnetic fields are perpendicular to one another;
- both fields are perpendicular to the propagation direction.

For a plane wave in vacuum, their magnitudes satisfy:

\[
E=cB
\]

The wave carries energy and momentum.

**Self-correction:** It is not necessary to imagine a material medium such as air or ether carrying an electromagnetic wave. Electromagnetic waves propagate through vacuum.

### 11.2 The electromagnetic spectrum

Radio waves, microwaves, infrared, visible light, ultraviolet, X-rays, and gamma rays are all electromagnetic radiation.

They differ by frequency and wavelength, not by belonging to separate fundamental kinds of wave.

For a wave in vacuum:

\[
c=f\lambda
\]

where f is frequency and λ is wavelength.

Higher frequency corresponds to shorter wavelength.

The spectrum is continuous, although conventional bands are given names for practical and scientific purposes.

This is the direct bridge to Investigation 010: waves, frequency, and resonance.

## 12. Electromagnetism and materials

The equations above describe fields and sources in vacuum. In matter, the material responds to electric and magnetic fields.

A material's response can depend on:

- its microscopic structure;
- the mobility and arrangement of charges;
- temperature;
- frequency;
- magnetic ordering;
- and the strength of the applied field.

### 12.1 Conductors

Conductors contain charge carriers that can move through the material.

In a simple ohmic conductor:

\[
\mathbf J=\sigma\mathbf E
\]

where σ is electrical conductivity.

For a uniform conductor in a simple circuit, this leads to Ohm's law:

\[
V=IR
\]

where R is resistance.

Ohm's law is a useful model for many conductors over specified operating ranges. It is not a universal law for every material or every field strength.

### 12.2 Insulators and dielectrics

In an insulator, charges are not free to move through the material as they do in a metal. However, bound charges can shift slightly, creating polarization.

A dielectric's response affects the electric field and capacitance.

The material response is often described using permittivity. In a simple linear, isotropic material:

\[
\mathbf D=\varepsilon\mathbf E
\]

where D is electric displacement and ε is the permittivity.

Real materials can be anisotropic, nonlinear, dispersive, or lossy, so this simple relation has a stated domain.

### 12.3 Magnetic materials

Materials respond differently to magnetic fields.

Common classifications include:

- diamagnetic;
- paramagnetic;
- ferromagnetic;
- antiferromagnetic;
- ferrimagnetic.

These behaviors arise from microscopic magnetic moments and their interactions.

A ferromagnetic material can retain magnetization after an external field is removed, depending on its composition, structure, temperature, and magnetic history.

The field produced by a permanent magnet is therefore related to the organized magnetic response of its material.

### 12.4 Energy in electromagnetic fields

Electromagnetic fields store and transfer energy.

In vacuum, the energy density is:

\[
u=\frac{1}{2}\varepsilon_0 E^2+
\frac{1}{2\mu_0}B^2
\]

The Poynting vector is:

\[
\mathbf S=\frac{1}{\mu_0}\mathbf E\times\mathbf B
\]

It describes the directional flow of electromagnetic energy per unit area per unit time in vacuum.

The Poynting theorem expresses conservation of energy for electromagnetic fields and matter: field energy can change, flow through a boundary, or be transferred to charges and materials.

This provides a way to track energy without imagining that a circuit's energy is simply carried by electrons drifting rapidly from a battery to a device.

## 13. Special relativity: electricity and magnetism are unified

The electric and magnetic fields are not wholly independent. Their measured components depend on the observer's inertial reference frame.

A moving observer can describe a situation with different electric and magnetic field components from those measured by an observer at rest relative to the source.

The Lorentz force law and Maxwell's equations are consistent with special relativity.

This relationship helps explain why magnetism can be understood, in part, as a relativistic aspect of electromagnetic interaction.

However, we must be precise:

- Electric and magnetic fields are distinct components of the electromagnetic field.
- Their values transform into one another under changes of inertial frame.
- The electromagnetic field as a whole has a covariant relativistic description.
- A particular electric or magnetic effect should not be dismissed as "only an illusion." Both are measurable and physically consequential in the appropriate frame.

**ALIGNMENT finding:** The reference frame changes the decomposition into electric and magnetic components, but it does not make the underlying electromagnetic interaction arbitrary.

## 14. The relationship to gravity: a useful comparison, not a merger

Investigation 008 examined gravity and orbital mechanics. Electromagnetism allows us to compare two fundamental interactions while preserving their differences.

### 14.1 Shared mathematical features

Both interactions:

- can be described using fields;
- have long-range effects;
- have inverse-square point-source forms in their static Newtonian or electrostatic limits;
- influence the motion of bodies or particles;
- and can be tested through measured forces and trajectories.

### 14.2 Essential differences

Gravity acts universally on mass-energy in the relativistic description. Ordinary electric charge can be positive or negative, and macroscopic matter often has nearly balanced positive and negative charge.

Electric forces can therefore cancel or be screened in ways that ordinary gravity does not.

Electromagnetic forces can also be attractive or repulsive. Gravity, in the usual classical and astrophysical situations, is attractive.

The two interactions are described by different theories. General relativity describes gravity geometrically; classical electromagnetism describes electromagnetic fields through Maxwell's equations and the Lorentz force law.

### 14.3 What the comparison contributes to the whole map

The comparison makes several patterns visible without claiming that they share one mechanism:

- Investigation 008 showed how a force law and initial conditions determine orbital motion.
- Investigation 009 shows how fields are sourced and how charged particles respond to them.
- Both require a reference frame and a defined system.
- Both require a distinction between a mathematical model and the physical observations used to test it.
- Both show why the domain and assumptions of a model must be stated.

The whole map becomes clearer because the same investigative questions can be applied to different physical systems, while the specific laws remain distinct.

## 15. The GUA-W alignment analysis

| Witness question | Finding for electromagnetism |
|---|---|
| **What is the system?** | Electric charges, currents, fields, and the materials with which they interact. |
| **What is the boundary?** | The selected region, sources, materials, surfaces, and boundary conditions. |
| **What is the reference?** | A specified coordinate frame, time, units, and measurement arrangement. |
| **What is the source?** | Charge density and current density. |
| **What is the field?** | Electric field E and magnetic field B. |
| **What is the response?** | The Lorentz force on charges and the response of materials. |
| **What connects the fields?** | Maxwell's equations, including induction and displacement current. |
| **What is conserved?** | Electric charge; energy and momentum are accounted for by the field–matter system. |
| **What is measured?** | Charge, current, voltage, field strength, flux, force, energy transfer, and wave properties. |
| **What could challenge the model?** | Residuals, omitted material behavior, incorrect boundary conditions, quantum effects, or relativistic requirements. |
| **What is the limit?** | Classical Maxwell theory does not by itself describe all quantum electromagnetic phenomena or every material response. |

The central ALIGNMENT finding is:

> **Electric charge and current source electromagnetic fields; those fields act on charges and materials; and Maxwell's equations align the changing electric and magnetic fields into one consistent theory.**

The map now shows a direct path from fields and interactions to waves and resonance.

## 16. Findings: what is established, supported, open, and unsupported?

### Established mathematically within classical electromagnetism

- Coulomb's law describes the electrostatic force between stationary point charges in vacuum.
- Electric field is force per unit positive test charge.
- The Lorentz force law combines electric and magnetic forces on a moving charge.
- Maxwell's equations relate charge, current, electric fields, and magnetic fields.
- The displacement-current term makes the time-dependent Ampère–Maxwell law consistent with local charge conservation.
- In vacuum, Maxwell's equations imply electromagnetic wave equations.
- The wave speed derived from vacuum permittivity and permeability is c.
- Electromagnetic waves in vacuum are transverse plane waves in the ideal plane-wave case.

### Supported by observation and experiment

- Electric charges exert measurable attractive or repulsive forces.
- Currents produce magnetic fields.
- Changing magnetic flux induces electromotive force.
- Electromagnetic waves propagate through vacuum.
- Radio, microwave, infrared, visible, ultraviolet, X-ray, and gamma radiation are parts of the electromagnetic spectrum.
- Materials exhibit measurable conductive, dielectric, and magnetic responses.
- Maxwell's theory and the Lorentz force law accurately describe a vast range of classical electromagnetic phenomena.

### Supported but conditional interpretation

- Electricity and magnetism are unified aspects of one electromagnetic field.
- The observed speed of light in vacuum agrees with the speed predicted by Maxwell's equations.
- Special relativity explains how electric and magnetic field components transform between inertial observers.
- Material properties can be modeled through constitutive relations, but these relations have domains and assumptions.

### Open questions and active research areas

- How can electromagnetic behavior in complex, strongly correlated, or nanoscale materials be predicted from microscopic theory?
- How can quantum electrodynamics and classical field theory be related in regimes where both quantum and macroscopic descriptions matter?
- Are magnetic monopoles present in nature? No confirmed detection has established their existence.
- How can electromagnetic metamaterials and engineered structures control waves beyond the behavior of ordinary materials?
- How can high-intensity electromagnetic fields be measured and modeled with increasing precision?

### Unsupported conclusions from this investigation alone

- That electric and magnetic fields are separate substances.
- That a magnetic field exerts a magnetic force on a stationary point charge.
- That current is the same thing as the rapid propagation of an electrical signal.
- That every material obeys Ohm's law under all conditions.
- That the inverse-square similarity makes gravity and electromagnetism the same interaction.
- That a neutral object contains no electric charges.
- That Maxwell's classical equations alone explain every quantum electromagnetic phenomenon.
- That a mathematical relationship by itself establishes a theological conclusion.

## 17. Conclusion: the whole electromagnetic relationship

We began with a question: how do fields, charges, currents, and materials relate in measurable ways?

Electric charge is a source of electric fields. Moving charge constitutes current and is associated with magnetic fields. Electric and magnetic fields exert forces on charges. Changing magnetic fields induce electric fields, while changing electric fields contribute to magnetic fields.

Maxwell's equations bring these relationships into one coherent mathematical structure.

That structure predicts electromagnetic waves in vacuum and identifies their propagation speed with the speed of light. It also provides the foundation for understanding circuits, generators, transformers, radio communication, optics, and much of modern technology.

The central finding for ALIGNMENT is:

> **The electromagnetic system is not a collection of disconnected effects. Charge, current, electric field, magnetic field, material response, and energy transfer are related by a consistent set of laws. The evidence for each relationship is measurable, and the limits of the classical model remain explicit.**

The Witness method requires us to distinguish:

- charge from field;
- field from force;
- electric potential from electric field;
- current from signal propagation;
- magnetic force from electric force;
- changing magnetic flux from a static magnetic field;
- the mathematical field lines in a diagram from physical threads in space;
- the classical model from quantum electrodynamics;
- a shared mathematical form from a shared physical mechanism;
- and the unity of electromagnetic theory from an unsupported claim that every natural system has the same cause.

The sequence has now moved from mathematical relationships to gravitational interaction and then to electromagnetic interaction. The next investigation can build directly on the field relationships established here.

## 18. How this investigation aligns the whole Science map

The user's guiding observation is important:

> **Every piece of the map aligns the whole map and makes it easier to "see" the next piece.**

This is a useful description of how cumulative investigation should work, provided that alignment means a traceable relationship rather than an assumption that every subject is identical.

Here is what the first nine investigations contribute to the developing map:

| Investigation | Subject | Relationship added to the map |
|---|---|---|
| 001 | π and the circle | A stable geometric ratio between circumference and diameter. |
| 002 | φ and phyllotaxis | A mathematical proportion, with natural examples requiring measured evidence. |
| 003 | Euler's number and exponential change | A quantity related to its own rate of change. |
| 004 | Symmetry and invariance | Properties that remain unchanged under specified transformations. |
| 005 | Fractals and self-similarity | Structure described across different scales. |
| 006 | Fibonacci sequence and φ | A recurrence whose ratios converge toward a limiting proportion. |
| 007 | Mandelbrot set | A fixed parameter and repeated transformation classify long-term behavior. |
| 008 | Gravity and orbital mechanics | Mass, reference frame, initial conditions, and gravitational motion align in a predictive model. |
| 009 | Electromagnetism | Charge, current, fields, material response, and energy transfer align through Maxwell's equations. |

These investigations do not all describe the same physical mechanism. Their value is that they reveal different kinds of relationships and teach us how to recognize what is being held fixed, what changes, what is measured, and what follows.

### 18.1 The bridges now visible

- **π → waves:** circular geometry appears in periodic motion, angular frequency, and wave descriptions.
- **e → circuits and waves:** exponential functions describe ideal charging and discharging in simple RC circuits and appear in solutions to differential equations.
- **symmetry → physical laws:** invariance principles are deeply connected to conservation laws, with precise conditions that will be examined in the conservation investigation.
- **fractals → natural structures:** scale-dependent descriptions can help characterize complex patterns, but do not establish a common mechanism.
- **Mandelbrot → dynamical systems:** iteration provides a mathematical way to study how repeated rules generate long-term behavior.
- **gravity → electromagnetism:** both use fields and measurable interactions, while their sources and governing theories remain distinct.
- **electromagnetism → waves:** Maxwell's equations predict electromagnetic waves and connect electric and magnetic fields to propagation speed.

### 18.2 What we should look for next

The next investigation should not begin as though waves were an isolated new topic.

We have already encountered:

- periodic orbital motion;
- exponential solutions in mathematical models;
- circular geometry;
- changing electric and magnetic fields;
- and electromagnetic wave propagation.

Investigation 010 can now ask:

> **What is a wave, how are frequency and wavelength related, and under what conditions does a system respond strongly at resonance?**

It should distinguish mechanical waves from electromagnetic waves, periodic motion from wave propagation, and resonance from ordinary forced oscillation.

This is how the map becomes more useful: each new investigation inherits the established distinctions and relationships, rather than starting over or forcing a premature unifying explanation.

---

## References and further reading

1. OpenStax, *University Physics Volume 2*. Chapters on electric charge and fields, Gauss's law, electric potential, current and resistance, magnetic forces, sources of magnetic fields, electromagnetic induction, and Maxwell's equations. https://openstax.org/details/books/university-physics-volume-2

2. National Institute of Standards and Technology (NIST), “CODATA Value: elementary charge.” The exact SI value of the elementary charge. https://physics.nist.gov/cgi-bin/cuu/Value?e

3. National Institute of Standards and Technology (NIST), “CODATA Value: speed of light in vacuum.” The exact SI value of c. https://physics.nist.gov/cgi-bin/cuu/Value?c

4. National Institute of Standards and Technology (NIST), “CODATA Value: vacuum electric permittivity.” Reference value and uncertainty information for \(\varepsilon_0\). https://physics.nist.gov/cgi-bin/cuu/Value?ep0

5. Feynman, R. P., Leighton, R. B., & Sands, M. (1964). *The Feynman Lectures on Physics, Volume II: Mainly Electromagnetism and Matter*. Addison-Wesley. A classic treatment of electromagnetic fields, induction, Maxwell's equations, and matter.

6. Griffiths, D. J. (2017). *Introduction to Electrodynamics* (4th ed.). Cambridge University Press. A systematic university-level treatment of electrostatics, magnetostatics, electrodynamics, and electromagnetic waves.

7. Maxwell, J. C. (1865). “A Dynamical Theory of the Electromagnetic Field.” *Philosophical Transactions of the Royal Society of London*, 155, 459–512. Historical primary work establishing the field theory that led to the modern formulation of classical electromagnetism.

8. National Aeronautics and Space Administration (NASA), “The Electromagnetic Spectrum.” Background on the wavelength and frequency ranges of electromagnetic radiation. https://science.nasa.gov/ems/

**Source discipline:** The equations are stated in SI units and in their classical domains. The vacuum wave equation follows from Maxwell's equations in a charge-free, current-free region. Material response requires constitutive relations and may be nonlinear or frequency-dependent. No new laboratory measurements are claimed in this investigation.
