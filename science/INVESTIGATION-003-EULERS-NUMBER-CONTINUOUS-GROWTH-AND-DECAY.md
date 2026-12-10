# Scientific Investigation 003
## Euler's Number (e): Continuous Growth, Decay, and the Mathematics of Change

**Research field:** Mathematics, physics, chemistry, biology, and applied modeling  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Third focused investigation; mathematical definitions are distinguished from physical mechanisms, empirical measurements, and model assumptions.

---

## 1. The question before us

The first science study identified Euler's number, **e**, as the next mathematical constant for investigation. The first two investigations examined π and φ. We now turn to a number that appears throughout mathematics used to describe change.

Our central question is:

> **Why does e arise in continuous growth and decay, and what does its appearance in physical and biological models actually establish?**

We must also keep the question raised at the end of Investigation 002 before us:

> **When mathematics describes a natural process with remarkable precision, what have we actually discovered about the process—and what have we merely described mathematically?**

We will not treat e as a force that makes things grow or decay. We will establish its mathematical role, examine the assumptions behind exponential models, and then consider real processes that can be modeled with exponential equations.

Our governing commitment remains:

**We do not make the evidence fit GUA-W. We use GUA-W to investigate what the evidence actually witnesses.**

## 2. Define the subject

Euler's number is the mathematical constant:

\[
e=2.718281828459045\ldots
\]

It is irrational and transcendental. Its decimal expansion continues without terminating or repeating. These are established mathematical theorems, not conclusions drawn from a finite decimal approximation. Hermite proved the transcendence of e in 1873; this investigation records that result but does not reproduce Hermite's proof. [8]

One way to define e is through the limit:

\[
e=\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n
\]

This limit arises from a mathematical model of repeated compounding as the number of compounding intervals increases while the total time remains fixed.

The exponential function also has the power-series representation

\[
e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}
=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots,
\]

which converges for every real (and complex) value of x. Setting x=1 gives

\[
e=\sum_{n=0}^{\infty}\frac{1}{n!}
=1+1+\frac{1}{2!}+\frac{1}{3!}+\cdots.
\]

This series provides a second exact representation, not merely a decimal approximation. It also explains why factorials appear in accurate numerical calculations of e. [1]

Another definition comes from the natural logarithm and the exponential function. The natural exponential function is commonly written:

\[
y=e^x
\]

It has a defining calculus property:

\[
\frac{d}{dx}e^x=e^x
\]

The function is its own derivative. This makes it especially useful in describing processes where the instantaneous rate of change is proportional to the amount currently present.

These definitions are mathematically connected, but they illuminate different aspects of the same constant.

## 3. How does e arise from continuous compounding?

Consider a simplified financial example. Suppose an initial amount is 1 unit and it earns 100% interest over one year.

If interest is added once at the end of the year, the final amount is:

\[
1(1+1)=2
\]

If the interest is added twice, at 50% each time:

\[
\left(1+\frac{1}{2}\right)^2=2.25
\]

If it is added four times:

\[
\left(1+\frac{1}{4}\right)^4\approx2.4414
\]

If it is added n times:

\[
\left(1+\frac{1}{n}\right)^n
\]

As the number of compounding intervals increases without bound, the expression approaches e:

\[
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e
\]

This is the mathematical origin of the familiar continuous-compounding expression.

### 3.1 From discrete compounding to the continuous model

For an initial amount \(P\), nominal annual interest rate \(r\), elapsed time \(t\) measured in years, and \(m\) compounding periods per year, the finite-compounding formula is

\[
A_m(t)=P\left(1+\frac{r}{m}\right)^{mt},
\]

assuming \(mt\) is an integer number of compounding periods. The rate \(r\) is expressed per year, so each period applies the nominal rate \(r/m\). Taking the limit as the compounding frequency increases gives

\[
\lim_{m\to\infty}P\left(1+\frac{r}{m}\right)^{mt}
=P\left[\lim_{m\to\infty}\left(1+\frac{r}{m}\right)^m\right]^t
=Pe^{rt}.
\]

Equivalently, if \(n\) is the total number of equal compounding intervals over the entire elapsed time \(t\), each interval has length \(t/n\), and the finite formula is \(P(1+rt/n)^n\). These are two descriptions of the same schedule; the meanings of \(m\) and \(n\) must not be confused.

The discrete formula describes a finite number of compounding steps; the limiting expression describes the mathematical ideal as the step size approaches zero. It does not claim that a real financial account performs infinitely many separate transactions. It defines the continuous model.

For initial amount \(P\), annual rate \(r\), and time \(t\), continuous compounding is:

\[
A(t)=Pe^{rt}
\]

This formula assumes a constant rate under the stated model. Real financial products may compound at discrete intervals, include fees, change rates, or apply other contractual rules.

**Mathematical finding:** e arises naturally as the limit of increasingly frequent compounding in this particular model.

**Boundary:** this derivation does not mean that money, interest, or any other physical quantity is inherently compelled to grow at e. The rate and model conditions determine whether the equation applies.

### 3.2 Numerical check: finite versus continuous compounding

Take \(P=\$1{,}000\), \(r=0.05\ \text{year}^{-1}\), and \(t=2\ \text{years}\).

With monthly compounding, \(m=12\):

\[
A_{12}(2)=1000\left(1+\frac{0.05}{12}\right)^{24}
\approx \$1{,}104.94.
\]

With continuous compounding:

\[
A(2)=1000e^{0.05(2)}
\approx \$1{,}105.17.
\]

The difference is about \(\$0.23\) under these assumptions. This numerical comparison checks the corrected finite formula against its continuous limit. The exponent \(rt\) is dimensionless because the annual rate is multiplied by time in years.

## 4. The deeper calculus relationship

The most important mathematical feature of the exponential function is its relationship to its rate of change.

For:

\[
y=e^x
\]

we have:

\[
\frac{dy}{dx}=e^x=y
\]

In words: the instantaneous rate of change equals the current value.

More generally, if the rate is proportional to the amount, with proportionality constant \(k\), then:

\[
\frac{dy}{dt}=ky,\qquad y(0)=y_0.
\]

Separating variables for \(y\ne0\) gives \(dy/y=k\,dt\). Integrating from the initial state to time \(t\) gives \(\ln|y(t)|-\ln|y_0|=kt\), and therefore

\[
y(t)=y_0e^{kt}.
\]

The zero initial condition also gives the zero solution. The constant \(k\) has units of inverse time, so the exponent \(kt\) is dimensionless. If time is measured in years, for example, \(k\) must be expressed per year. The initial condition is essential: the differential equation specifies a family of solutions until an initial value is supplied.

- If \(k>0\), the model describes exponential growth.
- If \(k<0\), it describes exponential decay.
- If \(k=0\), the quantity remains constant under this model.

The constant e is built into the solution because it is the base of the exponential function whose derivative has the same form.

This is not an arbitrary coincidence in the calculation. It follows from the mathematical structure of the differential equation.

### 4.1 Why not use another base?

An exponential function can be written using another positive base, such as 10 or 2. But the derivative then introduces an additional constant:

\[
\frac{d}{dx}a^x=a^x\ln(a)
\]

When the base is e, \(\ln(e)=1\), so:

\[
\frac{d}{dx}e^x=e^x
\]

The natural exponential is therefore the simplest base for calculus descriptions of proportional rates of change.

## 5. Exponential growth: what does the model say?

For positive k:

\[
y(t)=y_0e^{kt}
\]

The quantity increases, and its rate of increase also increases because the rate is proportional to the growing amount.

Examples where exponential growth may be a useful approximation include:

- a population growing under nearly constant per-capita growth conditions;
- an early-stage chain reaction under specified conditions;
- money under continuous compounding at a constant rate;
- an idealized process in which each unit contributes proportionally to the production of more units.

The phrase **may be a useful approximation** matters. Each example has conditions and limits.

### 5.1 Population growth

If a population is modeled as a continuous quantity with a constant net per-capita growth rate and no important density-dependent constraint over the interval being modeled, then:

\[
\frac{dN}{dt}=rN,\qquad N(0)=N_0
\]

has the solution:

\[
N(t)=N_0e^{rt}
\]

Here:

- \(N(t)\) is the modeled population at time \(t\);
- \(N_0\) is the population at the chosen initial time \(t=0\);
- \(r\) is the net per-capita growth rate, with units of inverse time.

In a simple birth-death description, \(r\) can represent per-capita birth rate minus per-capita death rate. The model also assumes that immigration, emigration, age structure, and changing environmental conditions either are negligible or have been incorporated appropriately. It is a deterministic approximation to population change, not a claim that individual births and deaths occur continuously. [4]

But real populations encounter limits: food, space, disease, competition, predation, environmental change, and age structure. The constant-rate assumption can fail.

A logistic model may be more appropriate when growth slows as a population approaches a carrying capacity:

\[
\frac{dN}{dt}=rN\left(1-\frac{N}{K}\right)
\]

where K is the carrying capacity in the model.

The logistic equation is not simply another name for exponential growth. It describes a different relationship between population size and growth rate. Early in the process, when N is much smaller than K, logistic growth can approximate exponential growth. Near K, the growth rate slows.

**Witness distinction:** an exponential curve fitting an early portion of population data does not establish that the population will continue growing exponentially indefinitely.

## 6. Exponential decay: what does the model say?

If k is negative, the solution decreases over time.

It is often written:

\[
N(t)=N_0e^{-\lambda t}
\]

where \(\lambda>0\) is the decay constant.

The half-life is the time required for the quantity to fall to half its initial value. Setting \(N(t)=N_0/2\):

\[
\frac{1}{2}=e^{-\lambda t_{1/2}}
\]

Taking natural logarithms:

\[
\ln(2)=-\lambda t_{1/2}
\]

Therefore:

\[
t_{1/2}=\frac{\ln 2}{\lambda}
\]

This is a mathematical relationship between the decay constant and half-life under the exponential-decay model.

For example, if \(\lambda=0.10\ \text{year}^{-1}\), then

\[
t_{1/2}=\frac{0.693147\ldots}{0.10\ \text{year}^{-1}}
\approx 6.93\ \text{years}.
\]

The units are years because dividing a dimensionless logarithm by a rate in inverse years produces years. This is a calculation from the model parameter, not a new measurement of a particular isotope.

### 6.1 Radioactive decay

For a collection of radioactive nuclei, the expected number of undecayed nuclei is modeled by:

\[
\mathbb{E}[N(t)]=N_0e^{-\lambda t},
\]

where \(N_0\) is the initial number (or expected initial number) and \(\lambda>0\) is the decay constant. The model assumes a constant decay probability per unit time for each nucleus and independent decay events in the standard description. The decay constant has units of inverse time. Individual nuclear decay events are probabilistic: the actual count in a finite sample fluctuates around the expected curve. The smooth exponential is an ensemble/statistical law, not a promise that an individual sample follows a perfectly smooth curve at every instant. [3,6]

This distinction is important:

- The equation predicts the expected statistical pattern for a sufficiently large ensemble under the model.
- It does not identify the exact time at which a particular nucleus will decay.
- A measured sample will exhibit statistical variation.
- The physical basis and applicability of radioactive decay are matters of nuclear physics and experiment, not consequences of the symbol e alone.

### 6.2 Cooling and other relaxation processes

Newton's law of cooling states, in a simplified setting, that the rate at which an object's temperature changes is proportional to the difference between its temperature and the surrounding temperature.

If ambient temperature is constant, material properties and the heat-transfer coefficient are approximately constant, and the object's internal temperature is sufficiently uniform, the lumped-capacitance approximation gives:

\[
T(t)-T_{\text{ambient}}=(T_0-T_{\text{ambient}})e^{-kt}.
\]

For a simple convective lumped system, \(k=hA_s/(\rho Vc_p)\), where \(h\) is the convective heat-transfer coefficient, \(A_s\) is surface area, \(\rho\) is density, \(V\) is volume, and \(c_p\) is specific heat capacity. Thus \(k\) has units of inverse time. A common check for the uniform-internal-temperature approximation is a small Biot number, \(Bi=hL_c/k_s\lesssim0.1\), where \(L_c=V/A_s\) and \(k_s\) is the solid's thermal conductivity. If this condition is not met, internal temperature gradients may be important and a spatial heat-conduction model may be required. [7]

The model may also be inadequate when ambient temperature changes, radiation or other heat-transfer modes are important, or material properties and boundary conditions vary.

Again, e is part of the mathematical solution. Heat transfer is the physical process being modeled.

## 7. What does the natural logarithm do?

The natural logarithm is the inverse of the exponential function:

\[
y=e^x\quad\Longleftrightarrow\quad x=\ln(y)
\]

It answers the question: **To what power must e be raised to obtain this positive number?**

For example:

\[
\ln(e^3)=3
\]

The natural logarithm is useful for determining elapsed time, rates, and proportional changes in exponential models.

For exponential decay:

\[
N(t)=N_0e^{-\lambda t}
\]

we can solve for time:

\[
t=\frac{1}{\lambda}\ln\left(\frac{N_0}{N(t)}\right)
\]

This is useful when the initial amount, remaining amount, and decay constant are known.

The logarithm does not cause the process to change. It is the mathematical inverse used to calculate the exponent.

## 8. What does e tell us about a physical process?

This is the central interpretive question.

Suppose experimental data are well described by:

\[
y(t)=y_0e^{kt}
\]

What have we learned?

Potentially, we have learned that:

1. The measured quantity changes in a way consistent with a constant proportional rate over the tested interval.
2. The parameter k can summarize that rate within the model.
3. The exponential equation can predict values within a validated range and stated uncertainty.
4. The model may help compare conditions or make testable predictions.

But the equation alone does not establish:

- what physical mechanism produces the rate;
- whether the rate remains constant outside the measured interval;
- whether another model would explain the data equally well or better;
- whether the system is isolated from outside influences;
- whether the model's parameters have been measured independently;
- why the universe has the mathematical structure it does.

To learn about the process itself, researchers need observations, experiments, mechanism-specific evidence, and comparison with alternative explanations.

### 8.1 Description is not mechanism

Consider a falling object's position. A mathematical equation may describe its motion very accurately under specified assumptions. That equation does not, by itself, identify every physical interaction affecting the object.

Likewise, an exponential equation can describe a population, a radioactive sample, or cooling. The same mathematical form can arise in different fields even though the underlying mechanisms are not the same.

**A shared equation is not proof of a shared physical mechanism.**

This is a central safeguard for GUA-W. Alignment must be defined within each scientific system, not used to collapse different processes into one supposed cause.

## 9. How do scientists test an exponential model?

A useful model must face evidence that could show it is inadequate.

A disciplined test includes:

1. **Define the quantity.** What exactly is being measured—population, temperature difference, number of undecayed nuclei, concentration, or something else?
2. **Define the system boundary.** What is included? What enters or leaves? What external conditions matter?
3. **State the model.** Is the proposed equation exponential growth, exponential decay, or another model?
4. **Identify assumptions.** Is the rate constant? Is the system sufficiently well mixed? Are resources or external conditions stable?
5. **Measure over time.** Collect data with calibrated instruments or a transparent counting method.
6. **Estimate parameters.** Determine initial value and rate using an appropriate method.
7. **Examine residuals.** Compare model predictions with observations. Look for systematic patterns rather than relying only on a high fit statistic.
8. **Compare alternatives.** Consider logistic growth, multi-stage decay, changing rates, mechanistic models, or other explanations when appropriate.
9. **Validate predictions.** Test the model on data not used to fit it.
10. **Report uncertainty and limits.** State the time range, measurement uncertainty, and conditions under which the model was tested.

A curve that looks exponential is a starting observation, not a complete explanation.

## 10. GUA-W application: identify the reference and relationship

GUA-W is applied here as an investigative architecture. It does not replace differential equations, experimental design, or the standards of the relevant scientific discipline.

| GUA-W element | Application to exponential change |
|---|---|
| **System** | A specified quantity changing over time, such as population, temperature difference, or number of undecayed nuclei. |
| **Boundary** | The defined population, sample, object, or process and the interval being studied. |
| **Reference** | The initial condition, time reference, measured environment, and proposed rate law. |
| **Variables** | Time, measured quantity, initial amount, and rate parameter. |
| **Relationship** | The proposed proportional-rate relationship \(dy/dt=ky\). |
| **Response or behavior** | Exponential increase when k is positive; exponential decrease when k is negative. |
| **Mechanism** | The actual biological, physical, chemical, or financial process; it must be investigated separately in each case. |
| **Observable outcome** | Measured values over time and their agreement or disagreement with model predictions. |
| **Test** | Parameter estimation, residual analysis, alternative-model comparison, and independent prediction. |

In this investigation, **alignment** means the degree to which the model's predictions correspond to measured behavior under stated conditions. It does not mean that e is a universal force, nor that different exponential processes share one physical cause.

## 11. What has this investigation actually established?

### Established mathematically

- e is a precisely defined mathematical constant, approximately 2.71828.
- It can be defined by the limit of increasingly frequent compounding.
- The natural exponential function satisfies \(d(e^x)/dx=e^x\).
- The differential equation \(dy/dt=ky\) has exponential solutions.
- Exponential growth and decay formulas follow from the proportional-rate model.
- The half-life relationship follows mathematically from the exponential-decay equation.
- The natural logarithm is the inverse of the natural exponential.

### Established in appropriate scientific settings

- Exponential models are used successfully in domains such as radioactive decay and simplified cooling processes under specified assumptions.
- Population growth can be approximately exponential over intervals in which per-capita growth is nearly constant and limiting factors are not yet dominant.
- Exponential models can make testable predictions when their parameters and assumptions are adequately established.

### Supported interpretations, with qualifications

- The appearance of e often indicates that a model involves continuous change with a rate proportional to the current amount or difference from equilibrium.
- The same mathematical structure can describe distinct physical mechanisms.
- A good fit can support the usefulness of a model over a tested range, but does not alone prove the mechanism or justify unlimited extrapolation.

### Open questions

- Which physical mechanisms produce proportional-rate behavior in a given system?
- Over what range of time and conditions does the exponential approximation remain valid?
- When do changing rates, interactions, resource limits, or multiple processes require a different model?
- How should model uncertainty be incorporated into predictions?
- Why is exponential mathematics so widely useful across unrelated fields?

### Unsupported claims from this investigation alone

- That e is a physical force or substance.
- That every growing or declining system follows an exponential law.
- That all exponential processes share one physical mechanism.
- That an exponential fit proves the model is uniquely correct.
- That a process will continue exponentially forever because it did so during one observed interval.
- That the appearance of e, by itself, proves a theological or metaphysical conclusion.

## 12. Applying the New Witness Questions

The New Witness questions must be answered directly. They are not merely headings or a checklist.

### 12.1 What system or subject is being examined?

The mathematical subject is the constant e, the natural exponential function, the natural logarithm, and the differential equation describing proportional rates of change.

The physical subjects are examples in which exponential models may apply: radioactive decay, simplified cooling, and population growth over an appropriate interval. These are distinct systems and must not be treated as one physical process.

### 12.2 What is the reference?

For the mathematical investigation, the reference is the exact definition of e and the stated differential equation:

\[
\frac{dy}{dt}=ky
\]

For a physical investigation, the reference includes the defined system boundary, initial condition, time measurement, measured environmental conditions, and the proposed rate law.

The reference must be specified before deciding whether observed data align with the model.

### 12.3 What relationship is described?

The mathematical relationship is that the instantaneous rate of change is proportional to the current quantity:

\[
\frac{dy}{dt}=ky
\]

Its solution is:

\[
y(t)=y_0e^{kt}
\]

The value of k determines whether the model describes increase, decrease, or no change. In a real application, k must have a defined meaning and units appropriate to the measured quantity and time scale.

### 12.4 What response or behavior is witnessed?

Mathematically, the solution increases for positive k and decreases for negative k.

In physical systems, researchers may observe data consistent with these patterns over a defined interval. Radioactive decay is modeled statistically by exponential decrease; simplified cooling can show exponential relaxation toward ambient temperature; populations can show approximately exponential growth when per-capita growth is nearly constant.

These observations do not establish that every system follows the same law under all conditions.

### 12.5 What outcome is reported?

The mathematical outcome is exact: for constant \(k\) and the initial condition \(y(0)=y_0\), the proportional-rate differential equation has the solution \(y(t)=y_0e^{kt}\). The limit and series representations of e are exact mathematical identities.

The scientific outcome is conditional: exponential models can accurately describe particular measured processes within defined conditions and ranges. Radioactive decay is supported by extensive experimental study; simplified cooling and population models require their own system-specific validation and stated assumptions. The model's validity must be evaluated for each system. [3,4,6,7]

This investigation does not report a new experiment or original dataset. It explains the mathematical structure and examines established classes of application. It does not claim to have measured a radioactive sample, cooled an object, or monitored a population for this study.

### 12.6 What supports the conclusion?

The mathematical claims are supported by the limit definition and power series for e, the properties of the exponential and logarithmic functions, and the solution of the proportional-rate differential equation. The finite-compounding expression above was also checked dimensionally and algebraically; the corrected form distinguishes compounding frequency per year from the total number of intervals over the elapsed period.

The radioactive-decay model has a statistical basis: a constant probability of decay per unit time leads to exponential survival probability, and the expected count follows the exponential law. NIST's historical measurement circular describes the statistical assumption and the experimentally established decay relation; the IAEA training material summarizes the decay constant and half-life relationship. [3,6]

The cooling example is a conditional lumped-capacitance model. Its applicability depends on the Biot number and thermal boundary conditions, rather than on the exponential equation alone. [7]

The population example is a deterministic approximation with a constant net per-capita rate; resource limits motivate the logistic alternative. [4]

For any specific experimental claim, the actual dataset, measurement method, model assumptions, and uncertainty must be examined. A textbook formula is not experimental evidence for a particular sample.

### 12.7 What challenges the conclusion, and what alternatives must be considered?

The mathematical derivations are exact under their definitions and assumptions. The scientific application is open to testing.

Relevant challenges include:

- the rate may change over time;
- the system may receive inputs or lose material;
- population growth may be constrained by resources;
- cooling conditions may change or heat transfer may involve several mechanisms;
- measurements may be noisy or biased;
- an exponential curve may fit a short interval while a different model better explains the full process;
- several different mechanisms may produce similar mathematical behavior.

A responsible investigation compares alternatives and tests predictions outside the data used to construct the model.

### 12.8 What remains unknown or unestablished?

This investigation does not establish:

- the mechanism behind every process that can be modeled exponentially;
- the future behavior of a system beyond the tested range;
- that a single exponential model is uniquely correct for every dataset;
- that e is a physical cause of growth or decay;
- why nature is describable by mathematical structures involving e;
- a theological conclusion from the appearance of e alone.

These questions require additional evidence and reasoning appropriate to the field.

### 12.9 Witness finding

**The mathematical witness is exact:** e is the natural base for the exponential function whose derivative is itself, and proportional-rate change is described by exponential solutions.

**The scientific witness is conditional:** exponential models successfully describe some physical, chemical, biological, and financial processes under specified assumptions and over tested ranges.

**The mechanism must be identified separately:** the same equation can describe different systems without implying that those systems share one physical cause.

**The interpretive boundary must be preserved:** mathematical description can reveal regularity and support prediction, but the equation alone does not establish the mechanism, universal scope, or ultimate reason for that regularity.

## 13. Conclusion

We began with a mathematical constant and asked why it appears so often in descriptions of change.

The answer is not that e is a mysterious substance operating inside every growing or declining object. It appears because the natural exponential function has a special relationship to continuous proportional change: its rate of change is proportional to its current value, and its derivative has the same form.

That mathematical structure is useful in many fields. But the processes described by it are not therefore identical. Radioactive decay, cooling, population growth, and continuous compounding have different mechanisms, assumptions, and limits.

This investigation therefore answers the question we carried forward:

**When mathematics describes a natural process with remarkable precision, we may have discovered a real regularity in the measured behavior and a model that predicts it. But we have not necessarily discovered the complete physical mechanism, the model's unlimited range, or the ultimate reason the regularity exists.**

The New Witness requires us to keep those findings separate:

- mathematical identity;
- model assumption;
- measured behavior;
- causal mechanism;
- interpretation;
- what remains unknown.

**What we have witnessed is the mathematical power of e in describing proportional rates of change—not proof that e itself causes change or that every changing system follows an exponential law.**

### Next investigation

The next subject should move from a mathematical constant to a foundational physical relationship:

> **Scientific Investigation 004 — Newton's Laws of Motion: Force, Mass, Acceleration, and the Limits of the Model.**

We will ask what the laws state, what experiments support them, how reference frames and forces are defined, and where classical mechanics must give way to more complete theories. We will also ask whether a mathematical law describes observed behavior, explains its mechanism, or does both in a carefully limited sense.

---



---

## 14. Connections across the investigation sequence

This investigation develops the mathematical distinction introduced in Investigation 002 and prepares the transition to physical laws in Investigation 004. These connections identify shared mathematical structures; they do not imply that the systems involved share one physical mechanism.

### 14.1 Connection to Investigation 002: discrete recurrence and continuous change

[Investigation 002 — Phi, the Golden Ratio, and Phyllotaxis](INVESTIGATION-002-PHI-GOLDEN-RATIO-AND-PHYLLOTAXIS.md) examines the Fibonacci sequence, in which each term is defined from the preceding two terms. That is a discrete recurrence. The ratios of successive Fibonacci terms approach \(\phi\).

Here, Investigation 003 examines a different mathematical structure: a quantity whose instantaneous rate of change is proportional to its current value:

\[
\frac{dy}{dt}=ky
\]

Its solution is \(y(t)=y_0e^{kt}\). The discrete Fibonacci recurrence and the continuous proportional-rate differential equation are not the same rule. Both show how precise mathematical relationships can generate predictable structure, but each must be understood on its own terms.

The compounding limit in Section 3.1 provides a concrete bridge: a sequence of finite, discrete steps approaches a continuous mathematical model as the step size tends to zero.

### 14.2 Connection to Investigation 004: mathematical law and physical system

[Investigation 004 — Newton's Laws of Motion](INVESTIGATION-004-NEWTONS-LAWS-OF-MOTION.md) moves from mathematical constants and functions to a physical theory relating force and motion.

Investigation 003 establishes a disciplined distinction that Investigation 004 must preserve: an equation can describe a relationship and make predictions without, by itself, identifying every physical interaction responsible for the observed behavior. In exponential models, the mechanism must be investigated separately for each system. In Newtonian mechanics, the forces acting on the defined system must likewise be identified and justified.

The shared lesson is methodological: define the system, state the mathematical relationship, identify assumptions, and test predictions against observations. The exponential law and Newton's laws describe different relationships and are not interchangeable.

### 14.3 Connection to Investigation 018: models, data, and uncertainty

[Investigation 018 — Probability, Statistics, and Information Theory](INVESTIGATION-018-PROBABILITY-STATISTICS-AND-INFORMATION-THEORY.md) examines how mathematical models are compared with observations and how uncertainty affects the strength of evidence.

That later investigation can build on the model-testing discipline established here. Estimating an exponential rate from data, examining residuals, comparing alternative models, and testing predictions all require attention to measurement uncertainty and the limits of a dataset. A fitted exponential curve is not automatically proof that the model is uniquely correct.

### 14.4 What this investigation contributes to the map

Investigation 003 contributes:

1. the limit definition of \(e\) through increasingly frequent compounding;
2. the calculus property \(d(e^x)/dx=e^x\);
3. the proportional-rate differential equation and its exponential solution;
4. the distinction between discrete recurrence and continuous change;
5. examples showing why the same mathematical form can describe different physical mechanisms;
6. a model-testing discipline that later investigations can reuse.

Future investigations should identify whether they inherit a definition, a mathematical result, a model, an empirical finding, or a testing method. These have different evidential status and must not be treated as interchangeable.

**Continuity rule:** every investigation should strengthen its own subject while making its dependencies and contributions visible to the rest of the research map. A connection is valuable only when its mathematical or evidential basis is stated accurately.

## References and further reading

1. National Institute of Standards and Technology (NIST), *Digital Library of Mathematical Functions*, §4.2(iii) and equations 4.2.12–4.2.19, including the exponential power series and e — https://dlmf.nist.gov/4.2
2. OpenStax, *Calculus Volume 1*, §§1.5 and 3.9, for the limit definition, continuous compounding, and derivatives of exponential/logarithmic functions — https://openstax.org/details/books/calculus-volume-1
3. Curtiss, L. F. (1949). *Measurements of Radioactivity*, National Bureau of Standards Circular 476, especially the exponential decay law and “Statistical Nature” section — https://nvlpubs.nist.gov/nistpubs/Legacy/circ/nbscircular476.pdf
4. OpenStax, *Biology 2e*, §45.3, “Environmental Limits to Population Growth,” for exponential and logistic population models — https://openstax.org/books/biology-2e/pages/45-3-environmental-limits-to-population-growth
5. OpenStax, *Calculus Volume 2*, §4.4, “The Logistic Equation,” for the constant-rate model and its limitations — https://openstax.org/books/calculus-volume-2/pages/4-4-the-logistic-equation
6. International Atomic Energy Agency, *Nuclear Physics and Reactor Theory*, Module 1, radioactive decay and half-life — https://gnssn.iaea.org/main/bptc/BPTC%20Module%20Documents/Module01%20Nuclear%20physics%20and%20reactor%20theory.pdf
7. ASHRAE, *ASHRAE Handbook—Fundamentals* (2025), Chapter 4, “Heat Transfer,” lumped-capacitance example and Biot-number applicability — https://handbook.ashrae.org/Handbooks/F25/SI/f25_ch04/f25_ch04_si.aspx
8. O'Connor, J. J., and Robertson, E. F., “The number e,” MacTutor History of Mathematics, University of St Andrews; historical account of Hermite's 1873 proof of transcendence — https://mathshistory.st-andrews.ac.uk/HistTopics/e/

These sources provide mathematical and disciplinary foundations. A later case study should cite the specific experimental dataset, measurement method, uncertainty, and conditions for the particular system under examination.
