# Scientific Investigation 024
## Semiconductor Physics, Band Theory, and the Control of Electrical Conductivity: How Does the Internal Structure of Matter Determine Electrical Behavior?

**Research fields:** Condensed-matter physics, solid-state physics, materials science, quantum mechanics, electrical engineering, and device physics  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** CONTROL  
**Status:** Twenty-fourth investigation by writing order; follows Investigation 023 by moving from electrochemical charge transport to electronic transport in solid materials.

---

## 1. Why this is the next piece

Investigation 023 examined how chemical reactions and electrical phenomena interact. We saw that electrochemical systems can convert chemical free energy into electrical work, and electrical work into chemical change.

Now we ask a different question:

**Why can one solid conduct electrical current readily, another resist it, and a third allow its conductivity to be deliberately controlled?**

The answer begins with the quantum behavior of electrons in a solid.

The arrangement of atoms, the interactions among electrons and nuclei, the periodic structure of a crystal, defects, impurities, temperature, and applied electric fields all contribute to the electrical behavior of materials.

Semiconductor physics makes this especially clear. A semiconductor is not simply a weak conductor. Its electronic properties can be engineered and controlled through composition, doping, geometry, interfaces, and applied voltages.

This is the physical foundation of:
- diodes;
- transistors;
- integrated circuits;
- light-emitting diodes;
- photodetectors;
- solar cells;
- semiconductor sensors;
- power electronics;
- modern computing.

Our progression:

\[
\text{Atomic structure}
\rightarrow
\text{Electronic states}
\rightarrow
\text{Energy bands}
\rightarrow
\text{Charge carriers}
\rightarrow
\text{Controlled transport}
\rightarrow
\text{Electronic devices}.
\]

Our controlling question:

**How does the internal electronic structure of a material determine the availability, movement, and control of charge carriers?**

The governing discipline:

**Do not confuse a band gap with a physical gap between atoms, a hole with a positively charged particle moving independently through empty space, doping with ordinary mechanical mixing, or a device analogy with its actual quantum and electrical mechanism.**

## 2. What is a semiconductor?

A semiconductor is a material whose electrical conductivity lies between that of good conductors and good insulators in many practical conditions, and whose conductivity can be strongly influenced by temperature, illumination, impurities, electric fields, and material structure.

Common semiconductor materials include:
- silicon;
- germanium;
- gallium arsenide;
- gallium nitride;
- silicon carbide;
- indium phosphide;
- certain organic and two-dimensional materials.

The category is not defined by one universal numerical conductivity interval. Conductivity varies enormously across materials and operating conditions.

The defining practical feature is controllability: semiconductor charge-carrier populations and transport can be engineered.

## 3. Begin with the atom—but do not stop at the atom

An isolated atom has electrons occupying allowed quantum states.

The arrangement of electrons is constrained by quantum mechanics, including:
- quantized energy levels;
- the Pauli exclusion principle;
- electron spin;
- orbital structure;
- interactions with the nucleus and other electrons.

When many atoms form a solid, their electronic states interact.

The allowed states are no longer adequately described as independent copies of isolated atomic levels. In a crystalline solid, the periodic arrangement of atoms produces a collective electronic structure.

This is the beginning of band theory.

## 4. How energy bands form

When atoms are brought together to form a solid, electronic wavefunctions overlap and interact.

For a large collection of atoms, many closely spaced energy states form allowed energy bands.

Between some of these bands are ranges of energy in which no allowed bulk electronic states exist under the idealized crystal model. These ranges are band gaps.

A simplified picture includes:
- the valence band;
- the conduction band;
- the band gap between them.

The valence band is the highest band that is substantially occupied at low temperature in an ordinary semiconductor under the usual simplified description.

The conduction band is the next higher band, which can contain mobile electrons when electrons are excited into it.

This description is useful, but actual band structures can be more complicated, involving multiple bands, valleys, spin-orbit effects, and material-specific features.

### 4.1 The band gap

The band gap energy is commonly written:

\[
E_g=E_C-E_V,
\]

where:
- \(E_g\) is the band gap;
- \(E_C\) is the conduction-band edge;
- \(E_V\) is the valence-band edge.

The band gap is an energy difference, not a literal empty spatial region inside the material.

It describes an energy range without allowed electronic states in the idealized band structure.

### 4.2 Why this matters

If electrons can occupy nearby available states and respond to an applied electric field, a material can conduct.

If available states are separated by a substantial energy gap and the relevant bands are filled or empty, electrical conduction can be limited.

The detailed result depends on band occupancy, carrier density, scattering, and the structure of the material.

## 5. Conductors, insulators, and semiconductors

The simple band model helps explain three broad categories.

### 5.1 Conductors

In a metal, one or more bands are partially filled, or bands overlap in a way that provides accessible electronic states near the Fermi level.

Electrons can respond to an applied electric field without requiring a large excitation across a band gap.

Metals therefore generally have high electrical conductivity.

### 5.2 Insulators

In an idealized insulator, the valence bands are filled and separated from empty conduction bands by a relatively large band gap.

At ordinary temperatures, relatively few electrons are thermally excited across that gap.

The material therefore has very low intrinsic electrical conductivity.

Real insulators can still conduct under sufficiently strong fields, high temperatures, illumination, defects, or other conditions.

### 5.3 Semiconductors

A semiconductor has a band structure and carrier population that permit conductivity to be changed significantly.

Thermal energy, light, or intentional doping can create mobile charge carriers.

External electric fields can then influence their distribution and motion.

The categories are useful, but they are not absolute labels independent of temperature, purity, field strength, and measurement conditions.

## 6. The Fermi level: a reference for electron occupancy

The Fermi level is a central concept in solid-state physics.

At thermal equilibrium, the probability that an electronic state of energy E is occupied is described by the Fermi–Dirac distribution:

\[
f(E)=\frac{1}{\exp[(E-E_F)/(k_BT)]+1}.
\]

Where:
- \(f(E)\) is the occupation probability;
- \(E_F\) is the Fermi level;
- \(k_B\) is Boltzmann's constant;
- T is absolute temperature.

The Fermi level is the electron chemical potential in the equilibrium description, with the usual qualifications concerning the energy reference and interacting system.

It is not necessarily the energy of an electron that can be physically identified and measured as a single particle.

### 6.1 Why the Fermi level matters

The Fermi level helps determine which electronic states are occupied.

In a semiconductor, its position relative to the band edges is closely related to electron and hole concentrations.

Doping changes carrier populations and shifts the Fermi level.

Contacting different materials can cause charge redistribution and band bending as the system approaches equilibrium.

### 6.2 At absolute zero

For a non-interacting electron system at zero temperature, states below the Fermi energy are occupied and states above it are unoccupied, subject to the system's allowed states and electron count.

At finite temperature, the occupation changes smoothly around the Fermi level.

This is a statistical description, not a claim that electrons all move at one energy.

## 7. Electrons and holes: two kinds of charge carriers

In semiconductor physics, electrical conduction is commonly described using electrons and holes.

### 7.1 Electrons

An electron promoted into the conduction band can occupy available states and contribute to electrical current.

Its electric charge is negative:

\[
q_e=-e.
\]

### 7.2 Holes

When an electron is absent from an otherwise occupied valence-band state, the missing electron can be treated as a mobile positive charge carrier called a hole.

The effective hole charge is:

\[
q_h=+e.
\]

A hole is not a proton and is not usually a separate positively charged particle inserted into the crystal.

It is a useful quasiparticle description of the collective behavior of missing valence-band electrons.

### 7.3 Why the hole model works

Suppose neighboring valence electrons move to fill an unoccupied state.

The vacancy appears to move in the opposite direction.

Tracking the vacancy as a positive carrier simplifies the description of valence-band transport.

This is an example of an effective model: it describes observable behavior accurately within its domain without claiming that a hole is a fundamental particle like an electron.

## 8. Intrinsic semiconductors

An intrinsic semiconductor is an idealized pure semiconductor without intentional donor or acceptor doping.

When thermal energy creates an electron-hole pair, an electron enters the conduction band and leaves a hole in the valence band.

The electron and hole are generated together.

For an intrinsic semiconductor at thermal equilibrium:

\[
n=p=n_i,
\]

where:
- n is electron concentration;
- p is hole concentration;
- \(n_i\) is intrinsic carrier concentration.

The exact carrier concentration depends strongly on temperature and material properties, especially the band gap and density of states.

### 8.1 Conductivity

A commonly used expression for semiconductor conductivity is:

\[
\sigma=q(n\mu_n+p\mu_p),
\]

where:
- \(\sigma\) is electrical conductivity;
- q is the positive elementary charge magnitude;
- n and p are carrier concentrations;
- \(\mu_n\) is electron mobility;
- \(\mu_p\) is hole mobility.

This equation shows that conductivity depends on both the number of carriers and how readily they move.

A material with many carriers can still have limited conductivity if mobility is low.

A material with high mobility can have limited conductivity if very few carriers are available.

### 8.2 Temperature dependence

In many intrinsic semiconductors, increasing temperature increases the number of thermally generated electron-hole pairs.

Conductivity can therefore increase substantially with temperature.

This differs from the usual behavior of ordinary metals over common temperature ranges, where increased lattice vibrations generally increase electron scattering and reduce conductivity.

The contrast is useful, but material-specific behavior must always be checked.

## 9. Doping: deliberately changing the carrier population

Doping introduces controlled impurity atoms into a semiconductor to change its electronic properties.

In silicon, two common examples are:
- phosphorus, a donor impurity;
- boron, an acceptor impurity.

### 9.1 n-type semiconductor

A donor impurity such as phosphorus has one more valence electron than silicon.

In the simplified substitutional-doping model, the donor can contribute an electron to conduction.

The material is called n-type because electrons are the majority carriers.

Holes remain present as minority carriers.

### 9.2 p-type semiconductor

An acceptor impurity such as boron has one fewer valence electron than silicon.

It can accept an electron from the valence-band system, leaving a hole.

The material is called p-type because holes are the majority carriers.

Electrons remain present as minority carriers.

### 9.3 Important distinction

n-type does not mean the entire semiconductor has a net negative electric charge.

p-type does not mean the entire semiconductor has a net positive electric charge.

A properly formed doped semiconductor remains approximately electrically neutral in bulk.

The labels describe the dominant mobile carrier type, not the net charge of the material.

## 10. Carrier concentration and the mass-action relationship

For a non-degenerate semiconductor at thermal equilibrium, under the usual assumptions:

\[
np=n_i^2.
\]

This is the mass-action relationship.

If doping increases the equilibrium electron concentration, the equilibrium hole concentration decreases correspondingly, and vice versa.

The relationship depends on the semiconductor being in thermal equilibrium and on the applicable non-degenerate approximation.

At very high doping, band tails, impurity-band effects, and degeneracy can make simple textbook approximations inadequate.

### 10.1 Charge neutrality

The material's bulk charge balance must also be considered.

For a simplified semiconductor with fully ionized donors and acceptors:

\[
n+N_A^-=p+N_D^+,
\]

where:
- \(N_D^+\) is the ionized donor concentration;
- \(N_A^-\) is the ionized acceptor concentration.

This equation is a charge-neutrality condition under the stated model.

Real calculations may need incomplete ionization, compensation, defects, and additional charged states.

## 11. Mobility, scattering, and resistance

Carrier mobility measures how readily a charge carrier responds to an electric field.

In a simple low-field model:

\[
v_d=\mu E,
\]

where:
- \(v_d\) is drift velocity;
- \(\mu\) is mobility;
- E is electric field.

The direction of electron drift is opposite to the electric field because electrons carry negative charge. Conventional current direction is defined as the direction positive charge would move.

Mobility is influenced by scattering from:
- lattice vibrations, or phonons;
- ionized impurities;
- neutral defects;
- interfaces;
- grain boundaries;
- structural disorder.

### 11.1 Conductivity and resistivity

Conductivity and resistivity are reciprocals for an isotropic material in the simple scalar description:

\[
\rho=\frac{1}{\sigma}.
\]

Where:
- \(\rho\) is resistivity;
- \(\sigma\) is conductivity.

For a uniform wire-like specimen:

\[
R=\rho\frac{L}{A},
\]

where:
- R is resistance;
- L is length;
- A is cross-sectional area.

This geometric relationship assumes a uniform material and a suitable current distribution.

In semiconductor devices, conductivity can vary spatially, so a more detailed field-based treatment may be necessary.

## 12. Drift and diffusion: two transport mechanisms

Semiconductor carriers move through a material by more than one mechanism.

### 12.1 Drift

Drift is carrier motion driven by an electric field.

In a simple low-field approximation:

\[
v_d=\mu E.
\]

The drift current densities can be written:

\[
J_{n,\mathrm{drift}}=qn\mu_nE,
\]

\[
J_{p,\mathrm{drift}}=qp\mu_pE.
\]

### 12.2 Diffusion

Diffusion occurs when carrier concentration varies across space.

Carriers tend to spread from regions of higher concentration toward regions of lower concentration.

In one dimension, common expressions are:

\[
J_{n,\mathrm{diff}}=qD_n\frac{dn}{dx},
\]

\[
J_{p,\mathrm{diff}}=-qD_p\frac{dp}{dx},
\]

using conventional current-density sign conventions for electrons and holes.

Here \(D_n\) and \(D_p\) are diffusion coefficients.

The sign difference reflects the opposite charge of electrons and holes.

### 12.3 Einstein relation

For a non-degenerate semiconductor under appropriate conditions:

\[
\frac{D}{\mu}=\frac{k_BT}{q}.
\]

This links diffusion and mobility.

It illustrates that carrier transport mechanisms are not unrelated phenomena. Under the assumptions of the model, both reflect the same underlying carrier statistics and thermal environment.

The relation requires care in degenerate materials and more complex transport regimes.

## 13. The p-n junction: bringing two doped regions together

A p-n junction is formed when p-type and n-type semiconductor regions meet.

Before contact, each region has its own carrier distributions and Fermi level.

When they are brought into contact:
- electrons diffuse from the n-side toward the p-side;
- holes diffuse from the p-side toward the n-side;
- carriers recombine near the junction;
- ionized dopants remain in the depleted region;
- an internal electric field develops.

This creates a depletion region and a built-in electrostatic potential.

### 13.1 Diffusion and electric-field balance

Initially, carrier concentration gradients drive diffusion.

The resulting charge separation produces an electric field.

That field drives drift in the opposite direction to the initial diffusion for the relevant carriers.

At thermal equilibrium, the net current is zero.

The internal field does not mean that the junction is a source of unlimited usable energy. It is part of the equilibrium structure created by the contact and redistribution of charge.

### 13.2 The depletion region

The depletion region is a region near the junction where mobile carriers are reduced relative to the neutral bulk regions.

It contains fixed ionized donor and acceptor charges.

The width and electric-field profile depend on:
- doping concentrations;
- applied voltage;
- temperature;
- dielectric properties;
- junction geometry.

The depletion approximation is useful in many analyses, but it is a model with assumptions.

## 14. The diode: controlling current direction

A p-n junction diode is a two-terminal device that conducts much more readily in one direction than the other over a useful operating range.

### 14.1 Forward bias

Forward bias applies an external voltage that reduces the junction barrier.

Carrier injection across the junction increases, and current rises strongly with applied voltage.

An idealized diode equation is:

\[
I=I_S\left[\exp\left(\frac{qV}{nk_BT}\right)-1\right],
\]

where:
- I is diode current;
- \(I_S\) is reverse saturation current;
- V is applied diode voltage;
- n is an ideality factor;
- q is the elementary charge magnitude;
- \(k_B\) is Boltzmann's constant;
- T is absolute temperature.

The equation is an approximation. Real devices show series resistance, recombination effects, leakage, self-heating, and high-current deviations.

### 14.2 Reverse bias

Reverse bias increases the junction barrier and widens the depletion region.

Only a small leakage current typically flows before breakdown, depending on device design and conditions.

### 14.3 Breakdown

At sufficiently high reverse voltage, current can increase sharply.

Important mechanisms include:
- Zener tunneling in suitably heavily doped junctions;
- avalanche multiplication through impact ionization.

These mechanisms are physically distinct, although practical devices can involve both.

A diode designed for controlled reverse breakdown can be used as a voltage reference or protection component within its rated limits.

## 15. The transistor: controlling one electrical signal with another

A transistor is a semiconductor device used to control current or voltage.

Transistors are fundamental to amplification, switching, signal processing, memory, and computation.

Two major families are:
- bipolar junction transistors (BJTs);
- field-effect transistors (FETs), including MOSFETs.

Their mechanisms differ and should not be collapsed into one description.

### 15.1 Bipolar junction transistor

A BJT uses two p-n junctions arranged in an n-p-n or p-n-p structure.

In a common operating mode, a small base current or base-emitter control condition can regulate a larger collector current.

The word bipolar reflects the involvement of both electrons and holes in device operation.

The detailed operation depends on carrier injection, transport through the base, recombination, and junction biasing.

### 15.2 Field-effect transistor

A field-effect transistor controls the conductivity of a channel using an electric field.

In a MOSFET, a gate electrode is separated from the semiconductor channel by an insulating layer.

Applying a gate voltage changes the electric field and can create, deplete, or modify a conducting channel.

The gate ideally draws very little steady-state DC current, although real devices have leakage and switching-related capacitive currents.

### 15.3 Why a transistor is a control device

The transistor does not create energy from the control signal.

It uses an external supply and the device's physical structure to regulate energy delivered through the circuit.

A small input signal can control a larger output power because the energy comes from the power supply, not from the control signal alone.

This distinction is essential when explaining amplification.

## 16. MOSFET operation and the threshold concept

A metal-oxide-semiconductor field-effect transistor contains:
- source;
- drain;
- gate;
- gate dielectric;
- semiconductor body or substrate.

In a common n-channel enhancement MOSFET, a sufficiently positive gate-to-source voltage can create an electron-rich inversion channel near the semiconductor surface.

The threshold voltage is a useful device parameter marking the onset of strong inversion under a specified measurement convention.

It is not a perfectly sharp universal boundary between off and on.

Subthreshold conduction exists below the nominal threshold, and the threshold value varies with device structure, temperature, body bias, and manufacturing variation.

### 16.1 Switching

A MOSFET can be used as an electronic switch.

In a digital circuit, the device is operated so that its channel conductance represents logic states.

Real transistors are not ideal open and closed switches. They have:
- on-resistance;
- leakage current;
- capacitances;
- switching delays;
- finite voltage and current ratings;
- heat dissipation.

Modern integrated circuits manage these non-idealities through device design and circuit architecture.

## 17. Integrated circuits and modern computing

An integrated circuit contains many semiconductor devices fabricated on a common substrate and connected through patterned conducting layers.

Modern processors can contain enormous numbers of transistors.

Digital logic uses defined voltage ranges to represent binary states.

At the circuit level, transistor networks implement logic functions such as:
- NOT;
- AND;
- OR;
- NAND;
- NOR;
- XOR.

Combinations of logic gates form:
- arithmetic units;
- registers;
- memory;
- control circuits;
- processors;
- communication interfaces.

### 17.1 The physical and logical layers

The physical transistor is governed by quantum mechanics, electrostatics, materials, and transport.

The circuit is governed by electrical network behavior and timing.

The logic layer is governed by Boolean algebra and digital design.

The software layer uses instructions and algorithms.

These layers are connected, but they are not interchangeable explanations.

A Boolean expression does not explain the microscopic band structure of silicon. A band diagram does not, by itself, explain a complete computer program.

Each layer has its own appropriate model.

## 18. Light and semiconductors: photons creating carriers

A photon has energy:

\[
E_\gamma=h\nu=\frac{hc}{\lambda},
\]

where:
- h is Planck's constant;
- \(\nu\) is frequency;
- c is the speed of light in vacuum;
- \(\lambda\) is wavelength in vacuum.

In a semiconductor, a photon can be absorbed if the interaction and energy conditions permit an electronic transition.

For a simple band-to-band transition, photon energy must generally be sufficient to bridge the relevant band gap, subject to momentum conservation and the material's optical transition rules.

Absorption can create an electron-hole pair.

This is the foundation of many photodetectors and photovoltaic devices.

### 18.1 Direct and indirect band gaps

In a direct-band-gap semiconductor, the conduction-band minimum and valence-band maximum occur at the same crystal momentum.

Optical transitions can occur efficiently without a phonon supplying the momentum difference.

In an indirect-band-gap semiconductor, those extrema occur at different crystal momenta.

A phonon is generally needed to help conserve momentum in a band-to-band optical transition.

This distinction helps explain why some materials are efficient light emitters while others are more commonly used for electronic devices or certain photovoltaic applications.

It is not the only factor determining device performance.

## 19. LEDs: electrical energy converted into light

A light-emitting diode uses a semiconductor junction in which injected electrons and holes can recombine.

Some recombination events release energy as photons.

The photon energy is related to the transition energy, and therefore often to the semiconductor band structure.

The emitted wavelength depends on material composition, band structure, device design, and operating conditions.

Not every recombination event produces a useful photon. Non-radiative recombination converts energy into other forms, commonly heat.

### 19.1 Why material selection matters

The band structure and optical properties influence:
- emission wavelength;
- radiative efficiency;
- carrier confinement;
- heat generation;
- device lifetime.

Different semiconductor compositions are used to produce different colors and infrared or ultraviolet emission.

## 20. Solar cells: light converted into electrical power

A photovoltaic cell converts absorbed light into electrical energy.

In a common semiconductor solar cell:
1. photons are absorbed;
2. electron-hole pairs are generated;
3. the junction's internal electric field and carrier concentration gradients help separate carriers;
4. selective contacts collect charge;
5. an external circuit can receive electrical power.

### 20.1 Photovoltaic current and voltage

A simplified illuminated diode model is:

\[
I=I_{\mathrm{ph}}-I_0
\left[
\exp\left(\frac{qV}{nk_BT}\right)-1
\right],
\]

with sign conventions depending on the chosen current direction.

Here:
- \(I_{\mathrm{ph}}\) is photocurrent;
- \(I_0\) is diode saturation current;
- V is terminal voltage;
- n is an ideality factor.

Real solar cells require models that may include series resistance, shunt resistance, recombination, optical losses, and temperature effects.

### 20.2 Maximum power point

The electrical output power is:

\[
P=IV.
\]

The maximum power point is the operating point on the current-voltage curve at which the product IV is largest under the specified illumination and temperature.

A maximum-power-point tracker adjusts the operating condition to extract more available power as conditions change.

### 20.3 Efficiency limits and losses

Solar-cell efficiency is limited by factors including:
- photons with insufficient energy to create the relevant excitation;
- excess photon energy lost through thermalization;
- reflection and incomplete absorption;
- recombination;
- resistive losses;
- spectral and angular conditions;
- temperature.

The Shockley–Queisser analysis provides a detailed-balance limit for an idealized single-junction solar cell under specified assumptions. It is not a universal limit for every photovoltaic architecture.

## 21. Semiconductor sensors

Semiconductors are used in sensors because electrical properties can respond to physical and chemical conditions.

Examples include:
- photodiodes;
- image sensors;
- temperature sensors;
- gas sensors;
- pressure sensors;
- Hall-effect magnetic sensors;
- radiation detectors.

A sensor may respond through changes in:
- carrier concentration;
- mobility;
- depletion-region width;
- junction potential;
- channel conductance;
- recombination rate;
- capacitance.

### 21.1 The Hall effect

When a current-carrying material is placed in a magnetic field perpendicular to the current, carriers experience a magnetic force.

Charge separation can produce a transverse voltage called the Hall voltage.

The Hall effect can help determine carrier type and estimate carrier concentration, subject to assumptions about the material and transport.

A Hall measurement is a measurement with a model, not a direct reading of every microscopic carrier.

### 21.2 Gas and chemical sensing

Some semiconductor gas sensors respond to surface adsorption and chemical reactions that change conductivity.

The signal can depend on:
- gas concentration;
- temperature;
- humidity;
- surface chemistry;
- material composition;
- aging and contamination.

Calibration and selectivity are essential. A response to one gas does not automatically prove that the sensor is uniquely identifying that gas in a complex mixture.

## 22. Quantum mechanics beneath band theory

Band theory is built on quantum mechanics.

Electrons in a periodic crystal potential are described using quantum states associated with the crystal's translational symmetry.

Bloch's theorem states that, for a periodic potential, electron wavefunctions can be expressed in a form consisting of a plane-wave factor multiplied by a function with the periodicity of the lattice:

\[
\psi_{n\mathbf{k}}(\mathbf{r})
=e^{i\mathbf{k}\cdot\mathbf{r}}u_{n\mathbf{k}}(\mathbf{r}).
\]

Where:
- n labels a band;
- \(\mathbf{k}\) is crystal wavevector;
- \(\mathbf{r}\) is position;
- \(u_{n\mathbf{k}}\) has the periodicity of the lattice.

This mathematical structure is central to understanding allowed energy bands.

### 22.1 Crystal momentum

The wavevector \(\mathbf{k}\) is associated with crystal momentum.

Crystal momentum is not always identical to ordinary mechanical momentum. It is a quantity defined within the periodic crystal description.

This distinction matters in band diagrams and optical transition rules.

### 22.2 Effective mass

Near a sufficiently simple band extremum, the curvature of the energy band can be used to define an effective mass.

In one dimension:

\[
\frac{1}{m^*}=\frac{1}{\hbar^2}\frac{d^2E}{dk^2}.
\]

The effective mass describes how a carrier responds to forces within the band model.

It is not a claim that the electron's fundamental rest mass has physically changed.

In anisotropic or complex bands, effective mass can be a tensor and can depend on direction.

## 23. Defects, impurities, and real materials

An ideal crystal is a useful theoretical starting point.

Real materials contain imperfections such as:
- vacancies;
- interstitial atoms;
- substitutional impurities;
- dislocations;
- grain boundaries;
- surface states;
- interface traps.

These features can introduce electronic states within the band gap or alter carrier scattering and recombination.

### 23.1 Defects can help or harm

Some defects are intentionally used to control electrical behavior.

Others act as traps or recombination centers and reduce device performance.

A defect is not automatically harmful or beneficial. Its effect depends on its electronic structure, concentration, location, and role in the device.

### 23.2 Purity and manufacturing

Semiconductor manufacturing requires careful control of:
- material purity;
- dopant concentration;
- crystal orientation;
- oxide and interface quality;
- lithographic dimensions;
- thermal processing;
- contamination;
- packaging and interconnects.

The performance of a finished device depends on the whole manufacturing process, not merely the name of its base material.

## 24. Scaling and the limits of simple models

As semiconductor devices become smaller, physical effects that were negligible in larger devices can become important.

Examples include:
- quantum tunneling;
- short-channel effects;
- variability from individual dopants;
- increased leakage;
- self-heating;
- interconnect resistance and capacitance;
- quantum confinement in sufficiently small structures.

Classical electrostatic models remain useful in many regimes, but nanoscale devices may require quantum transport and more detailed material descriptions.

A model must be selected according to the device scale and operating conditions.

## 25. Worked example: photon energy and a silicon band gap

At room temperature, crystalline silicon has an indirect band gap of approximately 1.12 eV.

Use the photon-energy relation:

\[
E_\gamma=\frac{hc}{\lambda}.
\]

A useful approximation is:

\[
E_\gamma(\mathrm{eV})\approx
\frac{1240}{\lambda(\mathrm{nm})}.
\]

For light with wavelength 1000 nm:

\[
E_\gamma\approx\frac{1240}{1000}
=1.24\ \mathrm{eV}.
\]

This photon energy exceeds the approximate silicon band-gap energy.

Therefore, band-to-band absorption can be energetically possible, subject to the indirect-transition momentum requirement and the material's absorption probability.

For light with wavelength 1500 nm:

\[
E_\gamma\approx\frac{1240}{1500}
\approx0.827\ \mathrm{eV}.
\]

This is below the approximate silicon band gap, so an ordinary single-photon band-to-band transition across that gap is not energetically available.

### 25.1 What the calculation establishes

It compares photon energy with an approximate band-gap energy.

It establishes an energy threshold consideration for band-to-band excitation.

### 25.2 What it does not establish

It does not establish:
- the actual absorption coefficient;
- the number of carriers generated;
- the quantum efficiency;
- the solar-cell output power;
- the effect of defects or sub-gap states;
- the complete optical response of a real silicon device.

Those require additional material and device measurements.

## 26. A disciplined experimental investigation

### Research question

How does controlled donor doping affect the electrical conductivity of silicon at a fixed temperature?

### System and boundary

Specify:
- silicon material and crystal orientation;
- sample geometry;
- donor species;
- dopant concentration;
- contact material and configuration;
- temperature;
- measurement instrument.

### Independent variable

Use samples with different documented donor concentrations.

### Dependent variable

Measure electrical conductivity or resistivity using a validated method.

### Controlled variables

Control or record:
- temperature;
- sample dimensions;
- contact resistance;
- measurement current or voltage;
- crystal quality;
- compensation by acceptor impurities;
- processing history.

### Prediction

Within an appropriate doping range and under specified conditions, increasing donor concentration is expected to increase electron concentration and can increase conductivity.

However, mobility can decrease with increased ionized-impurity scattering. Therefore, conductivity need not scale linearly with dopant concentration across all ranges.

### Measurement methods

Possible approaches include:
- four-point probe resistivity measurement;
- Hall-effect carrier concentration and mobility measurement;
- temperature-dependent electrical measurements;
- independent dopant-concentration characterization.

### Evidence and limitations

The experiment should distinguish:
- dopant concentration from activated donor concentration;
- carrier concentration from mobility;
- bulk resistance from contact resistance;
- equilibrium behavior from measurement-induced heating;
- measured conductivity from inferred microscopic parameters.

### Safety and experimental discipline

Semiconductor processing can involve high temperatures, reactive gases, corrosive chemicals, vacuum equipment, and hazardous dopant sources. Use institution-approved procedures, trained supervision, and appropriate protective systems. Do not improvise fabrication chemistry or gas handling.

## 27. Common reasoning errors this investigation must prevent

### Error 1: A band gap is a physical gap inside the material

False. It is an energy interval without allowed electronic states in the idealized band structure.

### Error 2: A semiconductor is simply halfway between a conductor and an insulator

This is an incomplete classification. Semiconductor behavior is characterized by controllable carrier populations and transport.

### Error 3: p-type material has a net positive charge

False. Bulk doped material is approximately charge neutral. Holes are the majority mobile carriers.

### Error 4: n-type material has a net negative charge

False. The label identifies electrons as majority carriers, not a net bulk charge.

### Error 5: A hole is a proton

False. A hole is an effective quasiparticle description of a missing valence electron.

### Error 6: Doping always increases conductivity in direct proportion to dopant concentration

False. Carrier activation, compensation, mobility degradation, and degeneracy can alter the relationship.

### Error 7: Electrons and holes are the only possible carriers in every material

False. Other systems can involve excitons, ions, polarons, multiple bands, and more complex quasiparticles.

### Error 8: The Fermi level is always inside the band gap

Not universally. It depends on the material, doping, temperature, and whether the system is metallic, intrinsic, extrinsic, or degenerate.

### Error 9: A p-n junction is a source of unlimited electrical energy

False. Its built-in field is part of an equilibrium charge distribution. A useful photovoltaic output requires an external energy source such as illumination.

### Error 10: A diode permits current in only one direction

This is an idealized shorthand. Real diodes have reverse leakage, breakdown, capacitance, and finite forward resistance.

### Error 11: A transistor creates power from a small control signal

False. The controlled output energy comes from the external power supply. The input controls the flow.

### Error 12: Every recombination event produces light

False. Non-radiative recombination can transfer energy to lattice vibrations or other channels.

### Error 13: Every photon above the band gap is absorbed

False. Absorption depends on transition probability, optical path length, material structure, and other factors.

### Error 14: A solar cell converts all incident light into electricity

False. Reflection, transmission, thermalization, recombination, and resistive losses limit conversion.

### Error 15: A circuit diagram explains the full microscopic mechanism

A circuit diagram is a useful model at the electrical-network level. It does not replace band theory or device physics.

### Error 16: A semiconductor device is perfectly described by a single ideal equation

Ideal equations are models with assumptions. Real devices require parasitic effects and measured parameters.

### Error 17: Scientific alignment means all systems share the same mechanism

False. The framework may compare how systems relate to defined references and constraints, but semiconductor physics must retain its own mechanisms and equations.

## 28. What this investigation establishes—and what it does not

### Established principles and methods

- Electronic states in solids arise from quantum behavior and interactions among atoms and electrons.
- Periodic crystal structure produces allowed energy bands.
- Band gaps are energy intervals, not physical spatial gaps.
- Conductivity depends on carrier populations and mobility.
- Electrons and holes are useful charge-carrier descriptions in semiconductors.
- Doping changes carrier populations and the Fermi-level position.
- n-type and p-type identify majority-carrier types, not net bulk charge.
- Drift and diffusion both contribute to carrier transport.
- Mobility depends on scattering and material structure.
- p-n junctions develop depletion regions and built-in electric fields.
- Diodes use junction behavior to control current.
- Transistors use semiconductor structures and fields to control electrical signals.
- Integrated circuits combine many devices into functional systems.
- Photons can generate electron-hole pairs when appropriate transition conditions are met.
- LEDs and photovoltaic devices use semiconductor optical and electronic properties.
- Defects and interfaces can strongly influence device performance.
- Device scaling can require more advanced physical models.
- Experimental measurements must separate carrier concentration, mobility, contact effects, and temperature.

### Connections supported by the map

- Investigation 010 — Electromagnetism: charge, current, fields, and potential.
- Investigation 012 — Conservation Laws: charge and energy accounting.
- Investigation 016 — Quantum Mechanics and the Measurement Problem: allowed states and quantum descriptions.
- Investigation 017 — Linear Algebra, Eigenvalues, and Vector Spaces: eigenstates and mathematical representations.
- Investigation 018 — Probability, Statistics, and Information Theory: carrier statistics and measurement uncertainty.
- Investigation 019 — Signal Detection, Noise, and the Limits of Observation: sensor signals and noise.
- Investigation 020 — Systems Theory, Feedback, and Emergence: circuits and interacting components.
- Investigation 021 — Thermodynamics, Entropy, and the Arrow of Time: temperature, equilibrium, and energy conversion.
- Investigation 022 — Fluid Dynamics and Transport Phenomena: transport concepts and flux reasoning.
- Investigation 023 — Electrochemistry, Chemical Potential, and Energy Conversion: the distinction between ionic and electronic conduction.

### Not established

- That every semiconductor has the same band structure.
- That a single band diagram fully describes a real material.
- That every carrier behaves according to a simple constant-mobility model.
- That all p-n junctions have identical current-voltage behavior.
- That ideal diode or transistor equations capture every operating regime.
- That semiconductor technology proves a theological claim.
- That the word control has the same meaning in device engineering, human behavior, and theology.
- That a conceptual analogy is evidence of a shared physical mechanism.

## 29. The New Witness: the discipline of electronic control

**The material witness:** identify the material, crystal structure, composition, defects, and interfaces.

**The quantum witness:** establish the allowed electronic states and the model used to describe them.

**The band witness:** identify the valence band, conduction band, band gap, and relevant band extrema.

**The occupancy witness:** establish the Fermi level and carrier statistics.

**The carrier witness:** distinguish electrons, holes, and any additional relevant charge carriers.

**The doping witness:** identify dopant species, concentration, activation, and compensation.

**The transport witness:** distinguish drift, diffusion, mobility, and scattering.

**The junction witness:** establish the spatial charge distribution, depletion region, and internal electric field.

**The device witness:** identify how the device structure controls current, voltage, light, or another measurable output.

**The measurement witness:** distinguish measured electrical response from inferred carrier properties and account for uncertainty.

**The scale witness:** determine whether the selected model remains valid at the device dimensions and operating conditions.

**The alignment finding:** semiconductor behavior depends on the relationship among material structure, allowed electronic states, carrier populations, transport pathways, applied fields, and device boundaries.

**The GUA-W finding:** a useful scientific map identifies the governing reference conditions, the internal relationships, the measurable response, and the limits of the model. It does not replace the physical explanation with the word alignment.

## 30. Conclusion — control through structure

We began with the question:

**How does the internal structure of matter determine whether a material conducts electricity, resists it, or allows us to control it?**

Band theory explains how the quantum states of electrons in a solid form allowed energy bands.

The band structure and Fermi level help determine which states are occupied.

Doping changes carrier populations.

Electrons and holes carry electrical current.

Electric fields produce drift, while concentration gradients produce diffusion.

p-n junctions create controlled interfacial charge distributions.

Diodes use junction behavior to regulate current.

Transistors use fields and carrier transport to control electrical signals.

Optical transitions allow semiconductor devices to detect light, emit light, and convert light into electrical power.

The progression reads:

\[
\text{Atomic and crystal structure}
\rightarrow
\text{Quantum states}
\rightarrow
\text{Energy bands}
\rightarrow
\text{Carrier populations}
\rightarrow
\text{Transport}
\rightarrow
\text{Device behavior}.
\]

The discipline remains:
- define the material and system boundary;
- identify the relevant crystal and electronic structure;
- establish carrier populations and temperature;
- distinguish electrons from holes;
- identify the transport mechanisms;
- state the assumptions of the model;
- measure electrical and optical responses;
- account for defects, interfaces, and parasitic effects;
- separate demonstrated mechanisms from analogy.

A semiconductor does not conduct because we call it a semiconductor. Its measurable electrical behavior follows from its structure, electronic states, carriers, and operating conditions.

**Every Piece of the Map is MORE of the Map.**

---

## 31. The next investigation

A proposed continuation is:

**Investigation 025 — Photonics, Lasers, and the Control of Light.**

The next question:

**How do materials and engineered structures generate, guide, amplify, detect, and manipulate light?**

Potential areas:
- electromagnetic waves and optical fields;
- reflection, refraction, and total internal reflection;
- interference and diffraction;
- polarization;
- optical fibers and waveguides;
- stimulated emission;
- laser cavities and coherence;
- photonic crystals;
- optical communication;
- integrated photonics;
- optical sensing.

This will connect semiconductor optoelectronics to electromagnetism, waves, quantum transitions, and information transmission.

The investigation must distinguish light generation from amplification, coherence from brightness, and a ray-optics approximation from a wave or quantum description.

This is a proposed direction, subject to review against the developing map.

---

## References and further reading

1. Ashcroft, Neil W., and N. David Mermin. *Solid State Physics*. Brooks/Cole (1976).

2. Kittel, Charles. *Introduction to Solid State Physics*, 8th edition. Wiley (2004).

3. Sze, Simon M., and Kwok K. Ng. *Physics of Semiconductor Devices*, 3rd edition. Wiley (2006).

4. Pierret, Robert F. *Semiconductor Device Fundamentals*. Addison-Wesley (1996).

5. Yu, Peter Y., and Manuel Cardona. *Fundamentals of Semiconductors: Physics and Materials Properties*, 4th edition. Springer (2010).

6. Streetman, Ben G., and Sanjay Banerjee. *Solid State Electronic Devices*, 7th edition. Pearson (2014).

7. MIT OpenCourseWare. *Semiconductor Devices*.  
   https://ocw.mit.edu/

8. NIST. *Semiconductor and materials measurement resources*.  
   https://www.nist.gov/

9. National Renewable Energy Laboratory. *Photovoltaic research*.  
   https://www.nrel.gov/solar/

10. IEEE Electron Devices Society. *Electron device technical resources*.  
    https://eds.ieee.org/

11. Ioffe Institute. *New Semiconductor Materials: Characteristics and Properties*.  
    https://www.ioffe.ru/SVA/NSM/

12. Shockley, William, and Hans J. Queisser. "Detailed Balance Limit of Efficiency of p-n Junction Solar Cells." *Journal of Applied Physics* 32 (1961): 510–519.

13. Bloch, Felix. "Über die Quantenmechanik der Elektronen in Kristallgittern." *Zeitschrift für Physik* 52 (1929): 555–600.

These sources serve different purposes: foundational textbooks establish theory, technical societies and research institutions provide applied resources, material databases provide property information, and original research papers establish specific theoretical results. Claims should be evaluated according to the evidence and scope of each source.

---

## Research map checkpoint

Investigation numbers record writing order, not a claim that every scientific field has been exhausted.

**Recent sequence:**

- Investigation 010 — Electromagnetism.
- Investigation 011 — Waves, Frequency, and Resonance.
- Investigation 012 — Conservation Laws.
- Investigation 013 — Fields, Forces, and Spacetime.
- Investigation 014 — Calculus on Manifolds, Tensors, and Differential Geometry.
- Investigation 015 — Black Holes: Horizons, Singularities, and Limits of Observation.
- Investigation 016 — Quantum Mechanics and the Measurement Problem.
- Investigation 017 — Linear Algebra, Eigenvalues, and Vector Spaces.
- Investigation 018 — Probability, Statistics, and Information Theory.
- Investigation 019 — Signal Detection, Noise, and the Limits of Observation.
- Investigation 020 — Systems Theory, Feedback, and Emergence.
- Investigation 021 — Thermodynamics, Entropy, and the Arrow of Time.
- Investigation 022 — Fluid Dynamics and Transport Phenomena.
- Investigation 023 — Electrochemistry, Chemical Potential, and Energy Conversion.
- Investigation 024 — Semiconductor Physics, Band Theory, and the Control of Electrical Conductivity.

**The sequence continues. The map remains open to correction, expansion, and further evidence.**
