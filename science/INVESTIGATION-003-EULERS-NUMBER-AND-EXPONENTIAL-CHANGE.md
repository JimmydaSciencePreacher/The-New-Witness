# Scientific Investigation 003
## Euler's Number (e), Continuous Change, and the Alignment of Rate to Quantity

**Research field:** Mathematics, calculus, physics, and biological modeling  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Focused investigation; mathematical derivation, empirical observation, proposed mechanism, and model assumptions are kept distinct.

---

## 1. The question before us

The First Science Study identified three mathematical constants for our opening sequence:

1. π — the ratio of a circle's circumference to its diameter in Euclidean geometry;
2. φ — the golden ratio and its mathematical relationship to Fibonacci ratios and the golden angle;
3. e — Euler's number, which appears naturally in exponential functions, continuous growth, and continuous decay models.

Investigation 001 examined π. Investigation 002 examined φ and phyllotaxis. We now turn to e.

Our central questions are:

> **What is Euler's number, why does it arise when a quantity changes at a rate proportional to its current amount, and what does that mathematical relationship establish about physical or biological systems?**

And, keeping ALIGNMENT at the center:

> **In a process of continuous change, how is the rate of change related to the quantity changing, and what reference makes that relationship measurable?**

We will not assume that every growing system follows an exponential curve. We will establish the mathematics first, examine examples, and then identify where the model succeeds or fails.

## 2. Define the mathematical subject: Euler's number

Euler's number is written as e. It is an irrational mathematical constant with the approximate value:

\[
e\approx 2.718281828459045\ldots
\]

One way to define e is through the limit:

\[
e=\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n
\]

This limit is connected to the mathematics of repeated compounding as the number of compounding intervals increases while the total time period remains fixed.

Another defining property appears in calculus:

\[
\frac{d}{dx}e^x=e^x
\]

The natural exponential function is its own derivative. Its instantaneous rate of change at each point is equal to its value at that point.

This property is central to the investigation. It gives us a precise mathematical relationship between a quantity and its rate of change.

### 2.1 The natural logarithm

The natural logarithm, written ln(x), is the logarithm with base e.

\[
\ln(e^x)=x
\]

and, for positive x,

\[
e^{\ln x}=x
\]

The natural logarithm allows us to solve exponential equations and determine the time required for a modeled quantity to reach a specified value.

### 2.2 A necessary distinction

Euler's number is not a physical substance, energy, force, or instruction acting upon matter.

It is a mathematical constant. Its usefulness in science comes from the properties of the exponential function and from the fact that many measured processes can be modeled by relationships involving proportional rates of change.

The appearance of e in an equation does not, by itself, identify the physical mechanism responsible for the process.

## 3. From a changing quantity to a differential equation

Let Q(t) represent a quantity measured at time t.

Examples might include:

- the number of organisms in a population;
- the amount of a radioactive isotope remaining;
- the concentration of a substance in a controlled process;
- the temperature difference between an object and its surroundings;
- or the balance in a continuously compounded mathematical model.

The symbol Q is only a placeholder. The physical meaning and units must be specified for each application.

Suppose the rate of change of Q is proportional to the current value of Q.

\[
\frac{dQ}{dt}=kQ
\]

Here:

- Q(t) is the quantity at time t;
- dQ/dt is its instantaneous rate of change;
- k is a constant proportionality rate;
- t is time.

This is a differential equation because it relates a function to its derivative.

The equation states something precise: the rate of change is proportional to the quantity currently present.

If k is positive, the modeled quantity increases. If k is negative, it decreases.

### 3.1 Solve the equation

Starting with:

\[
\frac{dQ}{dt}=kQ
\]

Separate the variables:

\[
\frac{1}{Q}\,dQ=k\,dt
\]

Integrate both sides:

\[
\int\frac{1}{Q}\,dQ=\int k\,dt
\]

\[
\ln|Q|=kt+C
\]

Exponentiating gives:

\[
Q(t)=Ae^{kt}
\]

where A is a constant determined by the initial condition.

If the initial quantity at time zero is Q₀, then:

\[
Q(0)=Q_0
\]

and therefore A = Q₀. The model becomes:

\[
\boxed{Q(t)=Q_0e^{kt}}
\]

This is the exponential growth or decay model.

The equation is not merely a curve chosen because it looks like a natural pattern. It is the mathematical solution to a specific rate relationship: the instantaneous rate of change is proportional to the current quantity.

## 4. The ALIGNMENT question: what is related to what?

We now identify the elements of the relationship.

| Element | Meaning in this investigation |
|---|---|
| **System** | A defined quantity or process that changes over time. |
| **Reference** | A specified starting time, measurement scale, and unit of time. |
| **Quantity** | Q(t), the amount or state being measured. |
| **Rate** | dQ/dt, the instantaneous change in that quantity per unit time. |
| **Relationship** | The rate is proportional to the current quantity: dQ/dt = kQ. |
| **Parameter** | k, the proportional rate constant, with units of inverse time. |
| **Observable witness** | Measurements of Q at specified times, with uncertainty and method recorded. |
| **Model test** | Whether the measured rate relationship remains consistent with the exponential model over the stated interval. |

In this investigation, alignment is not a claim that two objects point in the same direction. It describes a defined mathematical relationship between a quantity and its rate of change.

The reference matters. A rate stated per second is not numerically the same as a rate stated per hour. The units must be consistent.

The proportionality constant k has units of 1/time. This is necessary because the exponent kt must be dimensionless.

\[
[k]=\frac{1}{\text{time}}
\]

If t is measured in hours, k must be expressed per hour. If t is measured in seconds, k must be expressed per second.

A number without its units and reference interval is not a complete scientific measurement.

## 5. What makes exponential change different?

Compare two different mathematical relationships.

### 5.1 Constant additive change

If a quantity increases by the same fixed amount during every equal time interval, a simple model is:

\[
Q(t)=Q_0+ct
\]

Here c is a constant additive rate.

For example, adding 5 liters per minute produces a linear increase, assuming the rate remains constant.

### 5.2 Change proportional to the current quantity

If a quantity increases by the same percentage during equal time intervals, the model is exponential:

\[
Q(t)=Q_0e^{kt}
\]

The absolute increase becomes larger as the quantity becomes larger, because the rate depends on the current amount.

This is the critical difference:

- linear change adds a fixed amount per unit time;
- exponential change applies a fixed proportional rate to the current amount.

A graph may help us recognize the difference, but the underlying rate relationship is what defines the model.

## 6. A worked example: doubling

Suppose a population or quantity doubles every three hours, and its initial value is Q₀.

After three hours:

\[
Q(3)=2Q_0
\]

Using the exponential model:

\[
2Q_0=Q_0e^{3k}
\]

Divide by Q₀:

\[
2=e^{3k}
\]

Take the natural logarithm:

\[
\ln 2=3k
\]

Therefore:

\[
k=\frac{\ln 2}{3}
\]

The model is:

\[
Q(t)=Q_0e^{(\ln 2)t/3}
\]

Equivalently:

\[
Q(t)=Q_0\,2^{t/3}
\]

At six hours, the quantity is four times its initial value under this model. At nine hours, it is eight times its initial value.

This is a mathematical consequence of the stated constant doubling-time assumption. It is not a claim that a real population can continue doubling indefinitely.

### 6.1 Doubling time in general

For a positive growth constant k, the doubling time T₂ satisfies:

\[
2Q_0=Q_0e^{kT_2}
\]

Therefore:

\[
\boxed{T_2=\frac{\ln 2}{k}}
\]

The formula shows that a larger positive growth constant corresponds to a shorter doubling time.

## 7. Exponential decay: the same relationship with the opposite sign

If a quantity decreases at a rate proportional to the amount remaining, then:

\[
\frac{dQ}{dt}=-kQ
\]

where k is positive.

The solution is:

\[
\boxed{Q(t)=Q_0e^{-kt}}
\]

The quantity decreases over time, but the rate of decrease also becomes smaller in absolute magnitude as less of the quantity remains.

### 7.1 Half-life

Half-life is the time required for a modeled quantity to decrease to half its initial value.

Set:

\[
\frac{Q_0}{2}=Q_0e^{-kT_{1/2}}
\]

Cancel Q₀ and take the natural logarithm:

\[
\ln\left(\frac{1}{2}\right)=-kT_{1/2}
\]

Thus:

\[
\boxed{T_{1/2}=\frac{\ln 2}{k}}
\]

The same positive expression appears in the doubling-time formula, but its interpretation differs:

- for growth, it is the time to double;
- for decay, it is the time to halve.

Radioactive decay is a well-established application of exponential modeling. At the level of an individual unstable nucleus, the time of decay is probabilistic; for a sufficiently large ensemble, the expected number remaining follows the exponential decay law.

That distinction matters. The smooth curve describes the statistical behavior of a large population of nuclei, not a deterministic schedule for each individual nucleus.

## 8. Physical and biological examples—and their boundaries

The mathematical model is useful because several different processes can exhibit the same proportional-rate structure. But similar equations do not mean identical mechanisms.

### 8.1 Radioactive decay

For a radioactive isotope, the rate at which the number of undecayed nuclei decreases is proportional to the number of undecayed nuclei present.

\[
\frac{dN}{dt}=-\lambda N
\]

Here λ is the decay constant.

The solution is:

\[
N(t)=N_0e^{-\lambda t}
\]

The model is supported by extensive physical measurements and is fundamental to describing radioactive decay.

The mechanism is nuclear instability and probabilistic decay, not a force exerted by the number e. The exponential equation describes the statistical law for the population of nuclei.

### 8.2 Cooling toward an environment

Newton's law of cooling, under appropriate conditions, states that the rate at which an object's temperature changes is proportional to the difference between its temperature and the surrounding temperature.

\[
\frac{dT}{dt}=-k(T-T_a)
\]

where Tₐ is the ambient temperature and k is a positive constant.

The temperature itself does not generally decay toward zero in this model. Rather, the temperature difference from the surroundings decays:

\[
T(t)-T_a=(T_0-T_a)e^{-kt}
\]

This is an important correction to a common oversimplification. The reference temperature matters. The object approaches the ambient temperature, not necessarily zero degrees.

The model assumes conditions such as a sufficiently stable surrounding temperature and an appropriate range of heat-transfer behavior. Real systems may require more detailed models.

### 8.3 Population growth

A population can approximately follow exponential growth over an interval when its per-capita growth rate is roughly constant.

But populations encounter limits:

- available food and nutrients;
- space and habitat;
- competition;
- disease;
- predation;
- environmental changes;
- age structure and reproduction differences.

When growth slows as a population approaches an environmental limit, a logistic model may be more appropriate.

One common logistic equation is:

\[
\frac{dP}{dt}=rP\left(1-\frac{P}{K}\right)
\]

where K is the carrying-capacity parameter in the model.

When P is much smaller than K, the term in parentheses is near one, and the equation can approximate exponential growth. As P approaches K, the growth rate slows.

This is why an exponential model can be useful over a limited interval without being a valid description forever.

## 9. The mathematical constant does not supply the mechanism

We must keep four levels separate:

1. **Mathematical constant:** e is the base of the natural exponential function.
2. **Mathematical relationship:** a quantity whose derivative is proportional to itself has an exponential solution.
3. **Physical or biological mechanism:** the actual process that produces the observed change.
4. **Measurement:** the evidence used to determine whether the model describes the system over a stated interval.

For radioactive decay, the mechanism is nuclear decay. For cooling, the mechanism involves heat transfer. For population growth, the mechanisms include reproduction, survival, and environmental constraints.

All may be described with exponential functions under suitable conditions. That does not make their physical mechanisms identical.

A shared mathematical form is not proof of a shared physical cause.

## 10. A practical measurement protocol

The following is a proposed protocol for testing whether a measured process is consistent with exponential change. It is not an experiment claimed to have been performed for this document.

### 10.1 Define the quantity

Specify exactly what Q represents.

Examples:

- number of organisms;
- mass of a substance;
- number of undecayed nuclei in a sample;
- temperature difference from ambient conditions;
- concentration of a chemical.

Record the unit.

### 10.2 Define the reference and time scale

Record:

- the starting time;
- the time unit;
- the measurement method;
- the system boundary;
- the environmental conditions relevant to the process.

Do not combine measurements made under different conditions without explaining the change.

### 10.3 Collect measurements

Measure Q at multiple time points.

Record:

- each observed value;
- the time of each observation;
- sample size or instrument resolution;
- measurement uncertainty;
- missing observations;
- any changes in experimental conditions.

A single starting value and ending value cannot establish that the process followed an exponential path between them.

### 10.4 Test the proportional-rate relationship

If measurements are positive and sufficiently reliable, examine whether the natural logarithm of Q is approximately linear in time.

Starting from:

\[
Q(t)=Q_0e^{kt}
\]

take the natural logarithm:

\[
\ln Q(t)=\ln Q_0+kt
\]

Thus, a plot of ln(Q) against time should be approximately a straight line if the exponential model is appropriate over the tested interval.

The slope estimates k.

This is a diagnostic method, not an automatic proof. Measurement errors, correlated observations, changing conditions, and the choice of fitting method must be considered.

### 10.5 Examine residuals and alternatives

After fitting the model, examine the differences between observed and predicted values.

Ask:

- Are deviations random or systematic?
- Does the rate change over time?
- Is there evidence of a limiting capacity?
- Is the measurement process itself changing?
- Would a linear, logistic, or mechanistic model fit better?
- Does the model predict new observations accurately?

A good fit to existing data is not enough if the model fails when tested against additional observations.

## 11. The GUA-W alignment analysis

| Witness question | Finding for exponential change |
|---|---|
| **What is the system?** | A defined quantity changing over time. |
| **What is the boundary?** | The measured population, sample, object, or process and its stated conditions. |
| **What is the reference?** | Initial condition, time origin, and unit of time. |
| **What is being related?** | The quantity Q and its instantaneous rate of change dQ/dt. |
| **What relationship is proposed?** | dQ/dt = kQ, or dQ/dt = -kQ for decay. |
| **What is the mathematical result?** | Q(t) = Q₀e^(kt), with the sign of k determining growth or decay. |
| **What is the mechanism?** | Depends on the system: reproduction, nuclear decay, heat transfer, or another process. |
| **What is the witness?** | Repeated measurements across time, with uncertainty and conditions recorded. |
| **What could challenge the model?** | A changing proportional rate, limiting resources, external inputs, changing conditions, or systematic residuals. |

The central ALIGNMENT relationship in this investigation is:

> **The rate is related to the current quantity through a specified proportionality rule, measured against a defined time reference.**

This is a precise mathematical statement. Whether a real system exhibits that relationship is an empirical question.

## 12. Findings: what is established, supported, open, and unsupported?

### Established mathematically

- e is an irrational constant approximately equal to 2.718281828459045.
- The natural exponential function eˣ is its own derivative.
- The differential equation dQ/dt = kQ has the exponential solution Q(t) = Q₀e^(kt).
- A negative proportional rate produces exponential decay.
- Doubling time and half-life follow from the natural logarithm of two when the relevant rate is constant.

### Supported by scientific evidence

- Radioactive decay is described by an exponential law at the population level.
- Under appropriate conditions, temperature difference from an environment can be modeled by exponential decay.
- Some populations and processes exhibit approximately exponential change over limited intervals.
- Exponential models are widely useful across science, but their suitability depends on the assumptions and conditions of the system.

### Supported but conditional interpretation

- A process may be modeled exponentially when its rate is approximately proportional to its current amount.
- A stable exponential rate over one interval does not establish that the same rate will continue indefinitely.
- The same mathematical equation can describe different systems whose physical mechanisms are not the same.

### Open questions

- Over what interval does a particular real system maintain an approximately constant proportional rate?
- Which mechanism produces the measured rate in a particular system?
- When does a system transition from exponential to logistic or another form of behavior?
- How do changing environmental conditions alter the rate parameter?
- Which measurements best distinguish competing models?

### Unsupported conclusions from this investigation alone

- That every natural process grows or decays exponentially.
- That e is a physical force or substance.
- That exponential growth can continue without limit in a resource-constrained system.
- That two systems sharing an exponential equation must share a physical mechanism.
- That a mathematical model, by itself, proves why a physical process occurs.
- That the appearance of e in a scientific equation, by itself, establishes a theological conclusion.

## 13. Conclusion: alignment between quantity and rate

We began with Euler's number and asked why it appears in continuous growth and decay.

The mathematical answer is clear: the natural exponential function is its own derivative. When a quantity changes at a rate proportional to its current value, the corresponding differential equation has an exponential solution.

The scientific question is more specific. We must determine whether a real system actually exhibits that rate relationship, over what interval, under what conditions, and through what mechanism.

The central finding for ALIGNMENT is:

> **In an exponential model, the quantity and its instantaneous rate of change are linked by a defined proportionality relationship, measured against time. The equation describes that relationship; observation tests whether a real system follows it; investigation of the mechanism explains how the system produces it.**

This preserves the distinctions required by the Witness method:

- mathematics derives the relationship;
- measurement tests the model;
- physical or biological investigation examines the mechanism;
- interpretation remains within the evidence.

The order of the mathematics is real. The limits of its application are also real. We must report both.

## 14. Connection to the continuing Science sequence

The first three focused investigations now examine three different kinds of mathematical relationship:

- **Investigation 001 — π:** a constant ratio within Euclidean circle geometry.
- **Investigation 002 — φ:** a proportion related to Fibonacci ratios, the golden angle, and certain biological arrangements.
- **Investigation 003 — e:** a mathematical constant arising naturally in the relationship between a quantity and a rate of change proportional to that quantity.

The investigations share the controlling question of ALIGNMENT, but they do not claim a common physical mechanism.

A suitable next investigation is **symmetry and invariance**: what remains unchanged when a system is transformed, how those relationships are defined mathematically, and why symmetry plays an important role in physical laws.

---

## References and further reading

1. OpenStax. *Calculus Volume 1*, Section 1.5, “Exponential and Logarithmic Functions.” Defines the natural exponential function and discusses the limit associated with e and continuous compounding. https://openstax.org/books/calculus-volume-1/pages/1-5-exponential-and-logarithmic-functions

2. OpenStax. *Calculus Volume 1*, Section 6.8, “Exponential Growth and Decay.” Develops the differential-equation model, growth and decay, doubling time, half-life, and applications. https://openstax.org/books/calculus-volume-1/pages/6-8-exponential-growth-and-decay

3. OpenStax. *Calculus Volume 2*, Section 2.8, “Exponential Growth and Decay.” Includes exponential decay and Newton's law of cooling, showing the importance of measuring temperature relative to ambient temperature. https://openstax.org/books/calculus-volume-2/pages/2-8-exponential-growth-and-decay

4. OpenStax. *Precalculus*, Section 4.1, “Exponential Functions.” Introduces continuous growth and decay models and the role of e. https://openstax.org/books/precalculus/pages/4-1-exponential-functions

5. University of Kentucky. *A First Look at Differential Equations*, Section 3.3, “Exponential Growth and Decay.” Discusses radioactive decay and the transition from simple exponential population models to models with a limiting population. https://clp.math.uky.edu/clp1/sec_ExpGthDecay.html

**Source discipline:** Textbook derivations establish the mathematical model. Scientific applications require evidence appropriate to each physical or biological process. No original measurements or new experiment are claimed in this investigation.
