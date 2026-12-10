# Scientific Investigation 010
## Waves, Frequency, and Resonance: Periodic Motion, Propagation, and Response

**Research field:** Classical mechanics, wave physics, acoustics, electromagnetism, and signal analysis  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Mathematical relationships, physical mechanisms, measured behavior, and interpretation are distinguished throughout.

---

## 1. The question before us

The First Science Study asks:

> **Under what conditions do repeating disturbances propagate as waves, and how do systems respond when they are driven at particular frequencies?**

Investigation 009 established that Maxwell's equations connect changing electric and magnetic fields and predict electromagnetic waves in vacuum. We now widen the inquiry.

Waves are not limited to light. Sound, water-surface disturbances, seismic motion, waves on strings, and electromagnetic radiation all display wave behavior. Yet they do not all propagate by the same physical mechanism.

The central ALIGNMENT question is:

> **What is oscillating, what carries the disturbance, what determines its frequency and speed, and how does the system respond when an external influence is applied?**

A second question follows:

> **When does a driving frequency align with a system's natural response strongly enough to produce resonance, and what limits that response?**

We must distinguish several ideas that are often blurred together:

- periodic motion is repeated motion in time;
- oscillation is motion or variation about an equilibrium or reference state;
- a wave is a propagating disturbance or pattern;
- frequency describes cycles per unit time;
- wavelength describes spatial repetition;
- resonance is an enhanced response under specified driving conditions;
- and synchronization is a relationship between the timing or phase of multiple oscillating systems.

These concepts are connected, but they are not interchangeable.

## 2. Define the system and its reference

Before describing a wave, identify the system.

For any investigation of waves and resonance, record:

1. **The physical system:** string, air column, water surface, solid, electromagnetic field, circuit, or another medium or field.
2. **The disturbance:** displacement, pressure, density, electric field, magnetic field, voltage, current, or another measurable quantity.
3. **The reference state:** equilibrium position, undisturbed pressure, zero-field reference, or another baseline.
4. **The location and time:** where and when the disturbance is measured.
5. **The boundary conditions:** fixed ends, free ends, interfaces, cavity geometry, or open boundaries.
6. **The driving conditions:** frequency, amplitude, phase, and duration of an external input.
7. **The losses:** friction, electrical resistance, radiation, scattering, or energy transfer to other degrees of freedom.

A graph of a wave is not yet a complete physical explanation. We must know what quantity is plotted, what the axes represent, and whether the graph shows a snapshot in space or a history in time.

### 2.1 Equilibrium and displacement

An equilibrium is a state in which the net force or net rate of change of the relevant quantity is zero.

For a simple mechanical oscillator, let x represent displacement from equilibrium. If a restoring force points back toward equilibrium and is proportional to displacement, then:

\[
F=-kx
\]

where k is the spring constant.

The minus sign means the force is opposite the displacement.

This is Hooke's law for an ideal linear spring. It is an approximation for real springs over a limited range; sufficiently large deformation can produce nonlinear behavior.

The equilibrium is the reference around which the oscillation occurs. Without stating that reference, the meaning of displacement and amplitude is incomplete.

## 3. Periodic motion: repetition in time

A motion is periodic when it repeats after a fixed time interval T.

The period T is measured in seconds.

Frequency f is the number of cycles per second:

\[
\boxed{f=\frac{1}{T}}
\]

The SI unit of frequency is the hertz:

\[
1\ \mathrm{Hz}=1\ \mathrm{s}^{-1}
\]

Angular frequency is:

\[
\boxed{\omega=2\pi f=\frac{2\pi}{T}}
\]

Angular frequency is measured in radians per second.

The factor \(2\pi\) appears because one complete cycle corresponds to \(2\pi\) radians of phase.

### 3.1 A simple harmonic oscillator

For an ideal mass–spring system with mass m and spring constant k, Newton's second law gives:

\[
m\frac{d^2x}{dt^2}=-kx
\]

or:

\[
\frac{d^2x}{dt^2}+\frac{k}{m}x=0
\]

The solution is sinusoidal:

\[
x(t)=A\cos(\omega_0t+\phi)
\]

where:

- A is the amplitude;
- \(\omega_0\) is the natural angular frequency of the ideal undamped oscillator;
- \(\phi\) is the initial phase.

The natural angular frequency is:

\[
\boxed{\omega_0=\sqrt{\frac{k}{m}}}
\]

and the natural frequency is:

\[
\boxed{f_0=\frac{1}{2\pi}\sqrt{\frac{k}{m}}}
\]

The ideal period is:

\[
\boxed{T=2\pi\sqrt{\frac{m}{k}}}
\]

The mass and spring stiffness determine the ideal natural frequency. Increasing mass lowers the natural frequency; increasing stiffness raises it.

### 3.2 What the phase tells us

The phase is the position within a cycle.

Two oscillators can have the same frequency and amplitude but different phases. They may reach their maximum displacement at different times.

For two sinusoidal signals:

\[
x_1(t)=A_1\cos(\omega t+\phi_1)
\]

\[
x_2(t)=A_2\cos(\omega t+\phi_2)
\]

their phase difference is:

\[
\Delta\phi=\phi_2-\phi_1
\]

A phase difference of zero means they are in phase. A phase difference of \(\pi\) radians means they are opposite in phase.

Phase becomes important when waves overlap, when signals are compared, and when an external driver acts on an oscillator.

### 3.3 Amplitude is not frequency

Amplitude measures the maximum displacement or magnitude relative to the reference state. Frequency measures how rapidly cycles repeat.

A larger-amplitude oscillation is not necessarily a higher-frequency oscillation.

For an ideal linear mass–spring oscillator, the natural frequency does not depend on amplitude. For nonlinear systems, frequency can depend on amplitude.

**Self-correction:** We must not treat amplitude, frequency, energy, and loudness as synonyms. They are related in particular systems, but each is a distinct quantity.

## 4. From oscillation to wave: propagation through space

An oscillator can repeat at one location without producing a traveling wave. A wave involves a disturbance or pattern propagating through space or through a field.

A wave transfers energy and momentum. In many ordinary wave situations, the medium's material does not travel from source to destination along with the wave. Instead, local parts of the medium move or change while the disturbance propagates.

For example, a pulse traveling along a rope carries energy along the rope, while each small section of rope moves mainly transverse to the direction of propagation.

This statement needs care: waves can transport matter in some situations, and fluid waves can produce net drift under particular conditions. The general point is that propagation of a disturbance is not identical to bulk transport of the medium.

### 4.1 A traveling sinusoidal wave

A one-dimensional sinusoidal wave traveling in the positive x direction can be represented as:

\[
y(x,t)=A\cos(kx-\omega t+\phi)
\]

where:

- A is amplitude;
- k is the wave number;
- \(\omega\) is angular frequency;
- \(\phi\) is phase constant;
- x is position;
- t is time.

The wave number is:

\[
\boxed{k=\frac{2\pi}{\lambda}}
\]

where \(\lambda\) is wavelength.

The phase is:

\[
kx-\omega t+\phi
\]

A point of constant phase moves in the positive x direction with phase velocity:

\[
v_p=\frac{\omega}{k}
\]

Using \(\omega=2\pi f\) and \(k=2\pi/\lambda\):

\[
\boxed{v_p=f\lambda}
\]

This relationship is fundamental.

It says that wave speed, frequency, and wavelength are linked. For a given wave speed, increasing frequency corresponds to decreasing wavelength.

### 4.2 A snapshot is not a time history

The function \(y(x,t)\) contains both space and time.

- Holding t fixed gives a snapshot of the wave across space.
- Holding x fixed gives the motion at one location over time.

A single photograph of a wave does not by itself establish its frequency. A time record at a fixed location, or repeated spatial measurements with a known propagation model, is needed.

This distinction is part of measurement alignment: the quantity, location, time, and reference must be known.

## 5. The wave equation

Many wave systems are described, under appropriate assumptions, by a wave equation.

For a one-dimensional disturbance y:

\[
\boxed{
\frac{\partial^2y}{\partial t^2}
=v^2\frac{\partial^2y}{\partial x^2}
}
\]

where v is the propagation speed in the model.

This equation states that the local time curvature of the disturbance is related to its spatial curvature.

It is not a universal equation for every possible wave. It describes systems whose dynamics reduce to this form under stated assumptions.

### 5.1 Wave on an ideal string

For a uniform, flexible string under tension \(\mathcal T\), with small transverse displacement and negligible bending stiffness and damping, the transverse wave speed is:

\[
\boxed{v=\sqrt{\frac{\mathcal T}{\mu}}}
\]

where \(\mu\) is mass per unit length.

Increasing tension raises the wave speed. Increasing mass per unit length lowers it.

The result depends on the ideal-string assumptions. A real string may have stiffness, damping, nonuniform density, and finite-amplitude effects.

### 5.2 Wave speed belongs to the system and medium

The wave speed is not always determined by frequency alone.

For an ideal string, it depends on tension and linear density. For sound in a fluid, it depends on the fluid's compressibility and density. For electromagnetic waves in vacuum, it is determined by the electromagnetic constants.

In a dispersive medium, different frequencies can have different phase velocities.

**Self-correction:** The equation \(v=f\lambda\) is a relationship among the phase velocity, frequency, and wavelength for a sinusoidal traveling wave. It does not mean that changing frequency must change speed in every system. In a nondispersive medium, speed is approximately independent of frequency over the relevant range; wavelength then changes with frequency.

## 6. Mechanical waves and electromagnetic waves

The word wave describes a broad class of propagating behavior. It does not mean every wave is the same physical object.

### 6.1 Mechanical waves

Mechanical waves require a material medium whose components can move or interact.

Examples include:

- sound in air;
- waves on a string;
- seismic waves in Earth;
- water-surface waves;
- elastic waves in solids.

Sound in air is primarily a longitudinal pressure and density disturbance. Particles of air oscillate back and forth approximately along the direction in which the sound wave propagates.

A wave on an ideal stretched string is transverse: the string's displacement is perpendicular to the direction of propagation.

In solids, both longitudinal and transverse elastic waves can propagate because solids can resist compression and shear.

Mechanical sound does not propagate through a perfect vacuum because there is no material medium to support the ordinary pressure wave.

### 6.2 Electromagnetic waves

Electromagnetic waves are disturbances in electric and magnetic fields.

They do not require a material medium and can propagate through vacuum.

In vacuum, an ideal plane electromagnetic wave has electric and magnetic fields perpendicular to each other and to the direction of propagation.

Their magnitudes satisfy:

\[
E=cB
\]

and their speed is:

\[
c=\frac{1}{\sqrt{\mu_0\varepsilon_0}}
\]

as derived in Investigation 009.

In matter, electromagnetic propagation depends on the material's electromagnetic response. The phase velocity may differ from c and may depend on frequency.

### 6.3 A comparison

| Feature | Mechanical wave | Electromagnetic wave |
|---|---|---|
| What changes? | A mechanical quantity such as displacement, pressure, or density | Electric and magnetic fields |
| Requires a material medium? | Yes, for ordinary mechanical waves | No |
| Can travel in vacuum? | No | Yes |
| Example | Sound in air | Visible light |
| Speed determined by | Mechanical properties of the medium and wave mode | Vacuum constants in vacuum; material response in matter |
| Energy transport | Through mechanical interactions in the medium | Through electromagnetic fields |

The comparison reveals a common mathematical description of propagation while preserving the distinct physical mechanisms.

## 7. Superposition, interference, and phase alignment

For linear wave systems, when two or more waves overlap, the resulting displacement or field is the sum of their individual contributions.

This is the principle of superposition.

For two waves:

\[
y_{\mathrm{total}}=y_1+y_2
\]

The waves can reinforce or partially cancel depending on their relative phase.

### 7.1 Constructive interference

When two waves of the same frequency arrive in phase, their amplitudes add.

For equal amplitudes A:

\[
A_{\mathrm{result}}=2A
\]

This is constructive interference.

### 7.2 Destructive interference

When two equal-amplitude waves arrive exactly opposite in phase, their contributions cancel at that location:

\[
A_{\mathrm{result}}=0
\]

This is destructive interference.

The cancellation is local to the combined wave pattern. It does not mean energy has been destroyed. Energy is redistributed through the interference pattern and the wider system.

### 7.3 Interference is not automatically resonance

Interference concerns the superposition of waves. Resonance concerns the response of a system to driving near one of its characteristic frequencies.

The two can occur together, especially in cavities and coupled oscillators, but they are not the same phenomenon.

**ALIGNMENT finding:** Relative phase determines whether overlapping wave contributions reinforce or cancel at a location. The physical system and its boundaries determine which wave patterns can persist.

## 8. Standing waves and boundary conditions

A standing wave can form when waves of the same frequency travel in opposite directions and superpose.

For two equal-amplitude waves traveling in opposite directions:

\[
y_1=A\cos(kx-\omega t)
\]

\[
y_2=A\cos(kx+\omega t)
\]

Their sum is:

\[
\boxed{y(x,t)=2A\cos(kx)\cos(\omega t)}
\]

This expression separates the spatial pattern from the time oscillation.

Some positions remain at zero displacement. These are nodes.

Positions with maximum oscillation amplitude are antinodes.

### 8.1 A string fixed at both ends

For an ideal string of length L fixed at both ends, the ends must be nodes.

Allowed wavelengths are:

\[
\lambda_n=\frac{2L}{n}
\]

where n is a positive integer:

\[
n=1,2,3,\ldots
\]

The corresponding frequencies are:

\[
\boxed{f_n=\frac{nv}{2L}}
\]

The lowest frequency is the fundamental:

\[
f_1=\frac{v}{2L}
\]

Higher allowed frequencies are harmonics in this ideal system.

The integer relationship comes from the boundary conditions. Not every wavelength fits the system while satisfying both fixed-end constraints.

### 8.2 Boundary conditions select possible patterns

A pipe open at both ends, a pipe closed at one end, a drumhead, a guitar string, and an electromagnetic cavity have different boundary conditions.

Those conditions determine which modes are permitted and their frequencies.

The system's geometry is therefore part of the explanation. A frequency cannot be predicted from the material alone if the boundaries and dimensions are unknown.

## 9. Resonance: the response of a driven system

Resonance occurs when a system responds strongly to periodic driving near one of its natural frequencies or resonant modes.

A familiar example is a swing. A person pushing at suitable times can add energy efficiently. Pushing at poorly timed intervals may add little energy or even oppose the motion.

The important variables include:

- natural frequencies of the system;
- driving frequency;
- driving amplitude;
- phase relationship;
- damping and energy loss;
- and the system's boundary conditions.

### 9.1 The driven, damped oscillator

A simple driven mass–spring–damper system is described by:

\[
m\frac{d^2x}{dt^2}
+b\frac{dx}{dt}
+kx=F_0\cos(\omega t)
\]

where:

- m is mass;
- b is the damping coefficient;
- k is spring stiffness;
- \(F_0\) is the driving-force amplitude;
- \(\omega\) is the driving angular frequency.

For the ideal undamped oscillator:

\[
\omega_0=\sqrt{\frac{k}{m}}
\]

Damping removes energy from the oscillation, for example through friction or conversion to heat.

For a steady sinusoidal response, the displacement amplitude is:

\[
\boxed{
X(\omega)=
\frac{F_0}{
\sqrt{(k-m\omega^2)^2+(b\omega)^2}
}
}
\]

This equation shows why the response depends on the driving frequency and damping.

For weak damping, the amplitude becomes largest near the undamped natural frequency. With stronger damping, the peak is lower and broader, and the frequency of maximum displacement is shifted below \(\omega_0\).

For this model, when the system is underdamped, the free oscillation frequency is:

\[
\omega_d=\sqrt{\omega_0^2-\left(\frac{b}{2m}\right)^2}
\]

This damped free-oscillation frequency is not exactly the same as the frequency at which the driven displacement amplitude reaches its maximum.

**Self-correction:** It is common to say resonance occurs exactly at the natural frequency. That is a useful approximation for lightly damped systems, but the precise peak depends on the system, the measured response quantity, and damping.

### 9.2 Damping limits the response

An ideal undamped oscillator driven exactly at its natural frequency can gain energy continuously in the mathematical model, causing its amplitude to grow without bound.

Real systems have losses and nonlinear limits. Damping prevents unbounded steady-state growth in ordinary physical systems.

Damping can arise from:

- friction;
- air resistance;
- internal material losses;
- electrical resistance;
- radiation of energy;
- coupling to other modes or surroundings.

Damping is not merely an inconvenience. It is a physical part of the system and must be included when predicting its response.

### 9.3 Quality factor

The quality factor Q describes how lightly damped or sharply resonant a system is.

For a lightly damped oscillator:

\[
Q\approx\frac{\omega_0}{\Delta\omega}
\]

where \(\Delta\omega\) is the resonance bandwidth measured between the half-power frequencies, under the standard resonance convention.

For the simple mass–spring–damper model:

\[
Q=\frac{m\omega_0}{b}
\]

A higher Q generally indicates lower damping, a narrower resonance peak, and more sustained oscillation.

A lower Q indicates stronger damping and a broader, less pronounced resonance.

The exact definition and measurement procedure must be stated for the system being studied.

## 10. Resonance in electrical circuits

Investigation 009 introduced voltage, current, resistance, capacitance, and inductance. Those components provide another example of resonance.

An ideal series RLC circuit contains:

- resistance R;
- inductance L;
- capacitance C.

Its undamped natural angular frequency is:

\[
\boxed{\omega_0=\frac{1}{\sqrt{LC}}}
\]

and the corresponding frequency is:

\[
\boxed{f_0=\frac{1}{2\pi\sqrt{LC}}}
\]

At series resonance in the ideal sinusoidal steady-state circuit, the inductive and capacitive reactances have equal magnitudes and opposite signs:

\[
X_L=\omega L
\]

\[
X_C=\frac{1}{\omega C}
\]

At resonance:

\[
X_L=X_C
\]

so the net reactance is zero and the impedance is purely resistive:

\[
Z=R
\]

In a real circuit, resistance and other losses limit the response and determine the bandwidth and Q.

### 10.1 Why this connects the map

The mechanical oscillator and the RLC circuit are described by mathematically similar differential equations.

| Mechanical system | Series RLC circuit |
|---|---|
| Mass m | Inductance L |
| Damping b | Resistance R |
| Spring stiffness k | Reciprocal capacitance \(1/C\) |
| Displacement x | Charge q |
| Velocity | Current |
| Applied force | Applied voltage |

This is a mathematical correspondence between idealized models. It does not mean mass is physically an inductor or a spring is physically a capacitor.

The same mathematical structure lets us transfer methods of analysis from one domain to another while preserving the physical meaning of each variable.

## 11. Sound, frequency, and what is actually measured

Sound is a mechanical wave. In air, it is a longitudinal variation in pressure and density.

The frequency of a sound wave is related to perceived pitch, but pitch is a perceptual attribute and does not always map one-to-one onto a single physical frequency, especially for complex sounds.

The amplitude of pressure variation contributes to sound intensity, but perceived loudness also depends on frequency, duration, context, and human hearing sensitivity.

For a plane progressive sound wave in a simple fluid, average intensity is related to pressure amplitude and the medium's acoustic impedance. The exact relation depends on whether amplitude is peak or root-mean-square and on the wave assumptions.

### 11.1 Frequency and wavelength of sound

For a sound wave:

\[
v=f\lambda
\]

The speed depends on the medium's properties and conditions, including temperature in gases.

If sound travels from one medium into another, the frequency is generally fixed by the source and remains continuous across a stationary boundary, while speed and wavelength can change.

This is another example of the importance of specifying what remains fixed and what changes at an interface.

### 11.2 Doppler effect

When a wave source and observer move relative to one another, the observed frequency can differ from the emitted frequency.

This is the Doppler effect.

For sound in a stationary medium, with source and observer moving along the line between them, one common form is:

\[
f_{\mathrm{obs}}=
f_{\mathrm{src}}
\frac{v+v_o}{v-v_s}
\]

where:

- v is sound speed in the medium;
- \(v_o\) is observer velocity toward the source;
- \(v_s\) is source velocity toward the observer.

The signs shown assume both are moving toward one another. Other directions require corresponding sign changes.

For light, the Doppler relationship must be treated using the appropriate relativistic description when speeds are significant relative to c.

The Doppler effect shows why reference frames and relative motion matter when interpreting measured frequency.

## 12. Fourier analysis: complex signals as combinations of frequencies

Not every real-world signal is a pure sine wave.

A musical tone, vibration record, radio signal, or seismic trace may contain multiple frequency components.

Fourier analysis represents suitable signals as combinations or integrals of sinusoidal components.

For a periodic signal, a Fourier series has the general form:

\[
x(t)=a_0+
\sum_{n=1}^{\infty}
\left[
a_n\cos(n\omega_0t)+
b_n\sin(n\omega_0t)
\right]
\]

The coefficients describe the contribution of each harmonic.

For nonperiodic signals, the Fourier transform provides a continuous frequency-domain representation under appropriate mathematical conditions.

This gives us another alignment:

- a time-domain record shows how a signal changes over time;
- a frequency-domain representation shows which frequencies contribute;
- phase information helps reconstruct how the components combine.

A frequency spectrum is not a replacement for the original signal. It is another representation of the same information, with assumptions and limitations that must be respected.

## 13. Energy transport and the limits of simple pictures

Waves transport energy. The details depend on the physical system.

For a mechanical wave on a string, energy is associated with the kinetic energy of moving string elements and the elastic energy stored in the deformation.

For electromagnetic waves, energy is carried by the fields. In vacuum, the Poynting vector is:

\[
\mathbf S=\frac{1}{\mu_0}\mathbf E\times\mathbf B
\]

as introduced in Investigation 009.

For sound, energy is transported through pressure and particle-velocity variations in the medium.

These are different physical mechanisms. Their common feature is that a propagating disturbance can transfer energy from one region to another.

**Self-correction:** A wave should not be pictured as a little object traveling through space in every case. The mathematical wave pattern describes the propagation of a physical disturbance or field configuration. What is moving, what is oscillating, and what carries energy depend on the system.

## 14. The ALIGNMENT analysis

| Witness question | Finding for waves and resonance |
|---|---|
| **What is the system?** | An oscillator, medium, field, cavity, circuit, or coupled collection of components. |
| **What is the reference?** | Equilibrium, undisturbed state, coordinate frame, time standard, and boundary conditions. |
| **What changes?** | Displacement, pressure, density, electric field, magnetic field, charge, current, or another measurable quantity. |
| **What repeats?** | A periodic variation characterized by period and frequency. |
| **What propagates?** | A disturbance or field pattern carrying energy and momentum. |
| **What sets the speed?** | The governing dynamics and material or field properties. |
| **What sets allowed modes?** | Geometry, boundaries, and the system's governing equations. |
| **What produces resonance?** | Driving near a characteristic mode, with the response determined by phase, damping, and coupling. |
| **What limits the response?** | Damping, nonlinear behavior, finite energy, changing material properties, and coupling to other modes. |
| **What is measured?** | Displacement, pressure, field strength, frequency, wavelength, phase, amplitude, energy, and response bandwidth. |
| **What could challenge a model?** | Dispersion, nonlinear response, unmodeled damping, incorrect boundaries, or inaccurate measurement. |

The central ALIGNMENT finding is:

> **A wave's behavior aligns its spatial pattern, temporal repetition, propagation speed, medium or field, and boundary conditions. Resonance occurs when a system's response is strongly driven near an allowed characteristic frequency, with damping and coupling setting the actual response.**

## 15. Findings: established, supported, open, and unsupported

### Established mathematically within stated models

- Frequency is the reciprocal of period.
- Angular frequency is \(2\pi\) times frequency.
- Wavelength is the spatial period of a repeating wave.
- For a sinusoidal traveling wave, phase velocity satisfies \(v_p=f\lambda\).
- The ideal mass–spring oscillator has natural angular frequency \(\sqrt{k/m}\).
- The ideal string model has wave speed \(\sqrt{\mathcal T/\mu}\).
- Linear superposition applies to solutions of linear wave equations.
- Boundary conditions determine the allowed modes of idealized systems.
- The driven, damped oscillator has a frequency-dependent steady-state response.
- An ideal series RLC circuit has natural angular frequency \(1/\sqrt{LC}\).

### Supported by observation and experiment

- Mechanical disturbances propagate through suitable materials.
- Electromagnetic waves propagate through vacuum.
- Waves can interfere and form standing-wave patterns.
- Real oscillators lose energy through damping mechanisms.
- Driven systems can exhibit resonance peaks.
- Sound frequency, wavelength, and speed are measurable.
- Moving sources and observers can produce Doppler shifts.
- Complex signals can be analyzed into frequency components.

### Supported but conditional interpretation

- A common mathematical form can describe different physical systems.
- Similar differential equations can connect mechanical and electrical oscillator models.
- The resonance peak of a real system depends on damping and on what response quantity is measured.
- A frequency spectrum can reveal components that are not obvious from a time-domain plot.
- Alignment of phase can reinforce or cancel wave contributions in linear systems.

### Open questions and active research areas

- How can waves in strongly nonlinear, turbulent, or disordered media be predicted?
- How do waves interact with complex materials whose response changes with frequency, temperature, or field strength?
- How can energy localization and wave propagation be controlled in engineered structures?
- How do coupled oscillators synchronize, desynchronize, or develop collective modes?
- How can wave-based sensing distinguish a real signal from noise and model error?
- How do quantum descriptions of waves relate to classical wave behavior in different regimes?

### Unsupported conclusions from this investigation alone

- That all waves require a material medium.
- That all waves are electromagnetic.
- That all oscillations produce traveling waves.
- That a wave carries the medium bodily from source to destination in every case.
- That resonance always occurs at exactly the undamped natural frequency.
- That resonance necessarily causes destructive failure.
- That interference and resonance are the same phenomenon.
- That a large amplitude necessarily means a high frequency.
- That every natural system can be reduced to a simple sinusoid.
- That a shared equation proves two physical systems have the same mechanism.
- That the mathematical use of frequency or resonance, by itself, establishes a theological conclusion.

## 16. Conclusion: the relationship among oscillation, waves, and resonance

We began by asking what is oscillating, what carries a disturbance, what determines its frequency and speed, and how a system responds to periodic driving.

A periodic process repeats in time. Its period and frequency describe that repetition. A wave extends a disturbance through space, linking spatial wavelength and temporal frequency through its propagation speed.

Different wave systems have different physical foundations. Mechanical waves depend on a material medium. Electromagnetic waves are changes in fields and can propagate through vacuum.

When waves overlap, phase determines whether their contributions reinforce or cancel. When boundaries constrain a system, only certain standing-wave modes are allowed. When an external periodic force drives an oscillator near one of its characteristic frequencies, the response can become large. Damping, coupling, and nonlinear effects determine the actual behavior.

The central finding for ALIGNMENT is:

> **Periodic motion, wave propagation, interference, standing modes, and resonance are connected through frequency, phase, system dynamics, and boundary conditions—but each describes a distinct part of the physical relationship.**

The Witness method requires us to distinguish:

- period from frequency;
- frequency from amplitude;
- angular frequency from ordinary frequency;
- a snapshot from a time record;
- an oscillation from a traveling wave;
- a mechanical wave from an electromagnetic wave;
- phase velocity from the motion of material particles;
- interference from resonance;
- a natural frequency from a driven response peak;
- ideal models from damped, nonlinear, real systems;
- and mathematical correspondence from physical identity.

The next investigation can now ask what remains constant when systems interact, transform, or evolve.

## 17. How this investigation aligns the whole Science map

The guiding observation remains:

> **Every piece of the map aligns the whole map and makes it easier to "see" the next piece.**

For science, this means each investigation contributes a defined relationship that can be compared with other relationships. It does not mean every subject is governed by one identical mechanism.

| Investigation | Subject | Relationship added to the map |
|---|---|---|
| 001 | π and the circle | A stable geometric ratio between circumference and diameter in Euclidean geometry. |
| 002 | φ and phyllotaxis | A mathematical proportion whose appearances in nature require measurement and careful qualification. |
| 003 | Euler's number and exponential change | A quantity related to its own rate of change in exponential models. |
| 004 | Symmetry and invariance | Properties that remain unchanged under specified transformations. |
| 005 | Fractals and self-similarity | Structure described across different scales, exactly or approximately. |
| 006 | Fibonacci sequence and φ | A recurrence whose ratios converge toward a limiting proportion. |
| 007 | Mandelbrot set | Repeated application of a mathematical rule classifies long-term behavior. |
| 008 | Gravity and orbital mechanics | Mass, reference frame, initial conditions, and gravitational motion align in predictive models. |
| 009 | Electromagnetism | Charge, current, fields, material response, and energy transfer align through Maxwell's equations. |
| 010 | Waves, frequency, and resonance | Temporal repetition, spatial propagation, phase, boundaries, and system response align in wave behavior. |

### 17.1 The bridges now visible

- **π → periodic motion:** a complete cycle is measured in radians as \(2\pi\), connecting circular measure with phase.
- **e → damped and driven systems:** exponential functions appear in the transient response of many linear differential-equation models.
- **symmetry → modes:** boundary geometry and symmetry can constrain which wave patterns are allowed.
- **fractals → wave complexity:** irregular and scale-dependent structures can affect wave propagation and scattering, though the mechanism must be established for each system.
- **Mandelbrot → dynamical systems:** iteration remains a mathematical tool for studying repeated transformations and long-term behavior.
- **gravity → waves:** orbital motion is periodic in ideal bound systems, while gravitational waves are a distinct prediction of general relativity, not ordinary mechanical waves in a material.
- **electromagnetism → waves:** Maxwell's equations predict electromagnetic propagation in vacuum.
- **waves → conservation:** wave interactions and resonant systems require careful accounting of energy transfer, storage, and dissipation.

### 17.2 The next investigation

The next subject in the First Science Study is:

**011 — Conservation Laws: Energy, Momentum, Angular Momentum, and the Conditions for Conservation.**

We should ask:

> **Which physical quantities remain constant in a defined system, what symmetries or governing laws are connected to those conservation statements, and how do we account for transfers across the system boundary?**

This follows naturally from the current investigation. Waves carry energy and momentum; damping transfers energy into other forms; resonators store and exchange energy; and coupled systems can redistribute momentum.

The next study must distinguish a conserved quantity from a quantity that merely remains constant in a particular example. It must also identify whether the system is isolated, whether external forces or torques act, and whether energy crosses the chosen boundary.

This is how the next piece becomes visible: not by guessing what the map must say, but by following the relationships already established and asking what they require us to investigate next.

---

## References and further reading

1. OpenStax, *University Physics Volume 1*. Sections on oscillations, simple harmonic motion, energy in simple harmonic motion, and damped and forced oscillations. https://openstax.org/details/books/university-physics-volume-1

2. OpenStax, *University Physics Volume 1*. Sections on waves, wave speed, superposition, standing waves, and sound. https://openstax.org/details/books/university-physics-volume-1

3. OpenStax, *University Physics Volume 2*. Sections on electromagnetic waves and the electromagnetic spectrum. https://openstax.org/details/books/university-physics-volume-2

4. Halliday, D., Resnick, R., & Walker, J. *Fundamentals of Physics*. Wiley. Chapters on oscillations, waves, sound, and electromagnetic waves.

5. French, A. P. (1971). *Vibrations and Waves*. W. W. Norton & Company. A systematic introduction to oscillatory motion, wave propagation, superposition, and resonance.

6. Feynman, R. P., Leighton, R. B., & Sands, M. (1964). *The Feynman Lectures on Physics, Volume I*. Addison-Wesley. Discussions of oscillations, resonance, waves, and coupled systems.

7. National Institute of Standards and Technology (NIST), SI Units. The hertz is the SI derived unit for frequency, equal to one reciprocal second. https://www.nist.gov/pml/owm/metric-si/si-units

8. National Aeronautics and Space Administration (NASA), “The Electromagnetic Spectrum.” Background on electromagnetic radiation and its frequency and wavelength ranges. https://science.nasa.gov/ems/

**Source discipline:** The equations are stated for the idealized systems named in each section. Real systems may be damped, nonlinear, dispersive, anisotropic, or coupled to their surroundings. The investigation does not claim new experiments or measurements; it summarizes established mathematical models and experimentally observed classes of behavior.
