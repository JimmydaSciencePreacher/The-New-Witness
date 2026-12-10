# Scientific Investigation 018
## Probability, Statistics, and Information Theory: How Do We Move from Mathematical Possibilities to Measured Evidence?

**Research field:** Probability theory, statistics, information theory, experimental science, and quantum foundations  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** EVIDENCE  
**Status:** Eighteenth investigation by writing order; follows Investigation 017 by examining how mathematical models make predictions, how observations are collected, and how strongly the resulting evidence supports a claim.

---

## 1. Why this is the next piece

Investigation 016 examined quantum states and the Born rule: a mathematical state is used to calculate probabilities for possible measurement outcomes.

Investigation 017 examined the mathematical architecture beneath quantum theory: vectors, Hilbert spaces, inner products, operators, eigenvalues, and tensor products.

Now we need to ask a question that reaches far beyond quantum mechanics:

**How do we move from what a model says could happen to what observations actually show—and how do we decide what those observations establish?**

This investigation must not rush through probability as though it were simply a synonym for uncertainty. Probability, statistics, and information theory are related, but they answer different questions.

- **Possibility** asks whether an outcome is allowed by a model or description.
- **Probability** assigns a numerical measure to outcomes under a specified probability model.
- **Observation** is a recorded result produced by a defined procedure.
- **Statistics** uses data to describe patterns, estimate quantities, compare models, and quantify uncertainty.
- **Information theory** studies mathematical measures of uncertainty, information, and relationships among random variables.
- **Evidence** is information that bears on a claim, interpreted in light of the measurement process, assumptions, alternatives, and uncertainty.

These terms must not be collapsed into one another.

A result can be possible but very unlikely. An event can be probable but fail to occur in a particular trial. An observation can be real but noisy. A statistical association can be strong without establishing causation. A model can fit observed data and still be wrong outside the tested conditions.

Our governing discipline:

**State the claim. Define the possible outcomes. Specify the probability model. Describe the measurement. Collect the observations. Quantify uncertainty. Compare alternatives. State exactly what the evidence supports—and what it does not.**

**Every Piece of the Map is MORE of the Map.**

## 2. Possibility is not probability

Consider a standard six-sided die.

The possible outcomes are:

\[
\Omega=\{1,2,3,4,5,6\}.
\]

If the die is modeled as fair, each face is assigned probability:

\[
P(1)=P(2)=\cdots=P(6)=\frac16.
\]

The outcome 4 is possible. Its probability under this model is one sixth.

The probability is not the outcome itself. It is not a promise that a 4 will appear in the next six rolls. It is a numerical feature of the specified probability model.

### 2.1 Possible does not mean equally likely

A common mistake is to assume that if several outcomes are possible, they must be equally probable.

That conclusion does not follow.

A loaded die may have:

\[
P(6)=0.40
\]

while the other five outcomes share the remaining probability.

The outcomes are still possible, but their probabilities are not equal.

### 2.2 Probability zero and probability one require care

In a finite model with positive probability assigned to every listed outcome, probability zero means the outcome is excluded by that model.

In continuous probability models, an individual exact value can have probability zero while still being a possible observed value.

For a continuous random variable X uniformly distributed on the interval [0,1]:

\[
P(X=0.5)=0,
\]

yet a measurement can return 0.5 or a value arbitrarily close to it.

The probability of an interval is calculated using a density:

\[
P(a\leq X\leq b)=\int_a^b f(x)\,dx.
\]

This distinction prevents a serious error: probability zero in a continuous model does not automatically mean logical impossibility.

## 3. The probability space: defining the model before calculating

A probability model begins with a probability space:

\[
(\Omega,\mathcal F,P).
\]

Its components are:

1. \(\Omega\): the sample space, containing the possible outcomes.
2. \(\mathcal F\): a collection of events to which probabilities are assigned.
3. \(P\): a probability measure assigning values between zero and one.

The probability measure satisfies:

\[
P(\Omega)=1,
\]

\[
P(A)\geq0,
\]

and for mutually exclusive events \(A_1,A_2,\ldots\):

\[
P\left(\bigcup_i A_i\right)=\sum_iP(A_i).
\]

These are foundational rules of probability theory.

### 3.1 Events

An event is a subset of the sample space.

For a die roll, the event "an even number" is:

\[
E=\{2,4,6\}.
\]

For a fair die:

\[
P(E)=\frac36=\frac12.
\]

The event is not a separate physical object. It is a defined collection of outcomes within the model.

### 3.2 Why the sample space matters

A probability calculation is only as meaningful as the model that defines its outcomes.

Suppose a laboratory records whether a detector clicks. The sample space might be:

\[
\Omega=\{\text{click},\text{no click}\}.
\]

But that model may omit important details:
- detector dead time;
- background events;
- missed detections;
- false positives;
- environmental conditions;
- the time window used to count a click.

A simple sample space can be useful. It must not be mistaken for a complete description of the physical experiment.

**The first witness is the model boundary: what did we include, and what did we leave out?**

## 4. Random variables: translating outcomes into numbers

A random variable is a function that assigns a numerical value to each outcome in a sample space.

\[
X:\Omega\rightarrow\mathbb R.
\]

For a die roll, X may simply return the number on the upper face.

For a detector experiment, X might count the number of clicks in a ten-second interval.

Random variables allow probability theory to describe quantities that can vary from trial to trial.

### 4.1 Discrete random variables

A discrete random variable takes values from a finite or countable set.

For a fair die:

\[
P(X=x)=\frac16,
\quad x\in\{1,2,3,4,5,6\}.
\]

### 4.2 Continuous random variables

A continuous random variable is described by a probability density function, when such a density exists.

A density is not itself the probability at an exact point. Probabilities are obtained by integration over intervals.

\[
P(a\leq X\leq b)=\int_a^b f_X(x)\,dx.
\]

The total area under a normalized probability density is one:

\[
\int_{-\infty}^{\infty}f_X(x)\,dx=1.
\]

### 4.3 Distribution functions

The cumulative distribution function is:

\[
F_X(x)=P(X\leq x).
\]

It tells us the probability that the random variable is no greater than a specified value.

This is useful because a probability distribution is more than a single average. It describes how probability is distributed across possible values.

## 5. Conditional probability: what changes when information is known?

Conditional probability asks for the probability of an event given that another event has occurred.

For events A and B with \(P(B)>0\):

\[
P(A\mid B)=\frac{P(A\cap B)}{P(B)}.
\]

The vertical bar means "given."

### 5.1 A simple example

Draw one card from a standard 52-card deck.

Let:
- A = the card is a king;
- B = the card is a face card.

There are 12 face cards and 4 kings.

Therefore:

\[
P(A\mid B)=\frac4{12}=\frac13.
\]

The information that the card is a face card changes the relevant sample space.

### 5.2 Conditional probability is not automatically causation

If two events are associated, learning that one occurred may change the probability assigned to the other.

That does not establish that one event caused the other.

For example, ice-cream sales and swimming activity may both rise during hot weather. The association does not mean ice-cream purchases cause swimming. Temperature may influence both.

A conditional probability describes a relationship in a model. Causal claims require additional assumptions, design, or evidence.

## 6. Independence: when knowing one event gives no probability update

Events A and B are independent when:

\[
P(A\cap B)=P(A)P(B).
\]

Equivalently, when the conditional probability is defined:

\[
P(A\mid B)=P(A).
\]

Independence is a mathematical relationship, not merely a statement that two events look unrelated.

### 6.1 Independent die rolls

If a fair die is rolled twice and the rolls are modeled as independent, the probability of getting a 6 on both rolls is:

\[
P(6\text{ then }6)=\frac16\times\frac16=\frac1{36}.
\]

The first result does not change the modeled probability of the second.

### 6.2 Independence must be justified

Real measurements can be dependent because of:
- shared environmental conditions;
- instrument drift;
- memory effects;
- sample reuse;
- feedback between trials;
- temporal correlations;
- common hidden variables.

A dataset containing one thousand measurements does not automatically contain one thousand independent observations.

The design of the experiment matters.

## 7. Bayes' theorem: updating a probability when evidence arrives

Bayes' theorem follows from the definition of conditional probability:

\[
P(H\mid E)=\frac{P(E\mid H)P(H)}{P(E)}.
\]

Where:
- H is a hypothesis;
- E is observed evidence;
- \(P(H)\) is the prior probability;
- \(P(E\mid H)\) is the likelihood of the evidence under the hypothesis;
- \(P(H\mid E)\) is the posterior probability after considering the evidence.

Bayes' theorem gives a precise mathematical account of probability updating.

### 7.1 A medical screening example

Consider a hypothetical screening test.

Assume:
- prevalence of a condition: 1%;
- sensitivity: 90%;
- specificity: 95%.

Sensitivity means:

\[
P(+\mid D)=0.90.
\]

Specificity means:

\[
P(-\mid \neg D)=0.95.
\]

Therefore the false-positive rate is:

\[
P(+\mid\neg D)=0.05.
\]

The probability of a positive result is:

\[
P(+)=P(+\mid D)P(D)+P(+\mid\neg D)P(\neg D).
\]

Substitute:

\[
P(+)=0.90(0.01)+0.05(0.99)
\]

\[
P(+)=0.009+0.0495=0.0585.
\]

The probability of having the condition given a positive result is:

\[
P(D\mid+)=\frac{0.90(0.01)}{0.0585}
\]

\[
P(D\mid+)\approx0.1538.
\]

That is approximately 15.4%.

Even though the test has 90% sensitivity and 95% specificity, a positive result in this hypothetical low-prevalence population corresponds to a probability of the condition of about 15.4%.

### 7.2 Why this matters

The positive result is evidence. It is not the same thing as certainty.

The prior prevalence and the false-positive rate matter.

This example illustrates why the question:

"How accurate is the test?"

is incomplete.

We must also ask:

- Accurate in which population?
- What is the prevalence?
- What is the false-positive rate?
- What is the false-negative rate?
- Was the test validated under the same conditions?
- What are the consequences of an incorrect classification?

Bayesian updating does not make a hypothesis true. It shows how probabilities change under specified assumptions and evidence.

## 8. Frequency and probability: related but not identical

Suppose a fair coin is tossed repeatedly.

The relative frequency of heads after n tosses is:

\[
f_n=\frac{N_H}{n},
\]

where \(N_H\) is the number of heads observed.

For a fair coin, the probability model assigns:

\[
P(H)=\frac12.
\]

As the number of independent tosses increases, the relative frequency tends toward the modeled probability with high probability under the usual assumptions. This is connected to the law of large numbers.

### 8.1 The law of large numbers

For independent, identically distributed random variables with a finite expected value, the sample average converges to the expected value under the standard forms of the law of large numbers.

\[
\overline X_n=\frac1n\sum_{i=1}^nX_i.
\]

Under suitable conditions:

\[
\overline X_n\rightarrow E[X]
\]

as the sample size grows.

This does not mean the sample average must move closer to the expectation after every new observation.

It means that the probability of a large deviation becomes small under the specified assumptions as the sample grows.

### 8.2 The gambler's fallacy

If a fair coin lands heads five times in a row, the probability of heads on the next independent toss remains:

\[
P(H)=\frac12.
\]

The coin does not owe us tails.

A long sequence of one outcome does not, by itself, change the next-trial probability in an independent model.

### 8.3 What frequency does not establish

Observed frequency can estimate a probability under a model, but the estimate depends on:
- representative sampling;
- correct event definitions;
- stable conditions;
- adequate measurement;
- appropriate independence assumptions;
- sufficient data.

A biased sampling process can produce a precise estimate of the wrong population quantity.

## 9. Expected value: the long-run average predicted by a model

For a discrete random variable X:

\[
E[X]=\sum_x xP(X=x).
\]

For a continuous random variable with density f:

\[
E[X]=\int_{-\infty}^{\infty}xf(x)\,dx,
\]

when the expectation exists.

### 9.1 A die example

For a fair six-sided die:

\[
E[X]=\frac16(1+2+3+4+5+6)=3.5.
\]

A single die roll cannot produce 3.5.

The expected value is an average over the probability distribution, not a claim about a typical individual outcome.

### 9.2 Expected value is not a guarantee

A game may have an expected gain of $2 per play, but an individual play can lose money.

Expected value summarizes a distribution. It does not tell us exactly what happens in a particular trial.

It also does not describe the whole risk profile. Two investments, games, or physical processes can have the same expected value and very different variances and tail risks.

## 10. Variance and standard deviation: how spread out are the outcomes?

The variance of X is:

\[
\operatorname{Var}(X)=E[(X-E[X])^2].
\]

An equivalent expression, when the moments exist, is:

\[
\operatorname{Var}(X)=E[X^2]-(E[X])^2.
\]

The standard deviation is:

\[
\sigma_X=\sqrt{\operatorname{Var}(X)}.
\]

Variance measures squared spread around the mean. Standard deviation expresses spread in the original units of the variable.

### 10.1 Why the average is not enough

Imagine two systems with the same average measured output.

System A produces values tightly clustered around the average.

System B produces values that vary widely.

Their means may be identical, but their behavior is not.

A scientific report should not present the mean alone when variation is important.

### 10.2 Outliers and heavy tails

Some distributions produce rare but very large deviations.

In such settings:
- the mean can be strongly affected by extreme values;
- the variance may be large or even undefined;
- normal-distribution assumptions may be poor;
- medians, quantiles, and robust methods may be more informative.

The distribution matters, not just its center.

## 11. Sampling: what does the data actually represent?

A population is the full group or process about which we want to make a statement.

A sample is the subset of observations actually collected.

The goal of statistical inference is often to use the sample to learn about the population or the process that generated it.

### 11.1 Random sampling

A probability sample uses a defined selection mechanism that gives units known chances of inclusion.

Random sampling can help reduce selection bias and support inference to a target population.

But random sampling does not automatically fix:
- nonresponse;
- measurement error;
- missing data;
- poor question wording;
- an incorrect target population;
- changes in the population over time.

### 11.2 Convenience samples

A convenience sample collects whatever observations are easiest to obtain.

Such samples can be useful for exploration or pilot work, but their results may not generalize to the broader population.

For example, surveying only people who visit one particular website cannot automatically establish what all adults believe.

### 11.3 Sample size is not the same as sample quality

A very large biased sample can give a highly precise estimate of a biased quantity.

Increasing the number of observations reduces some forms of random sampling uncertainty. It does not necessarily reduce systematic error.

**More data cannot automatically repair a flawed measurement process.**

## 12. Measurement: the bridge between the physical world and the dataset

An observation is not simply a number that appears in a spreadsheet.

A measurement requires:
- a defined quantity;
- an operational procedure;
- an instrument or observation method;
- calibration;
- units;
- a stated resolution;
- an uncertainty assessment;
- conditions under which the measurement was made.

### 12.1 Accuracy and precision

Accuracy concerns closeness to the true or accepted reference value.

Precision concerns the spread or repeatability of measurements.

An instrument can be precise but inaccurate if it is consistently miscalibrated.

For example, repeated measurements may cluster tightly around 10.8 when the accepted reference is 10.0.

The measurements are precise, but biased.

### 12.2 Random and systematic error

Random error produces variation among repeated measurements.

Systematic error shifts measurements in a consistent direction or according to a reproducible pattern.

Repeating a measurement can help characterize random variation.

Repeating the same flawed procedure does not necessarily reveal a systematic error.

### 12.3 Uncertainty is not ignorance to be hidden

Measurement uncertainty should be reported, not concealed.

A result might be written:

\[
x=10.24\pm0.03
\]

where the meaning of the uncertainty interval must be specified. It might represent a standard uncertainty, expanded uncertainty, or another defined interval.

The plus/minus notation is incomplete unless the uncertainty convention and coverage are explained.

## 13. The normal distribution: useful, but not universal

The normal distribution has density:

\[
f(x)=\frac{1}{\sigma\sqrt{2\pi}}
\exp\left[-\frac{(x-\mu)^2}{2\sigma^2}\right].
\]

Its parameters are:
- mean \(\mu\);
- standard deviation \(\sigma\).

It is symmetric around its mean and has a characteristic bell-shaped curve.

### 13.1 The empirical rule

For a normal distribution:
- approximately 68% of values lie within one standard deviation of the mean;
- approximately 95% lie within two standard deviations;
- approximately 99.7% lie within three standard deviations.

These percentages are properties of the normal distribution, not universal laws for every dataset.

### 13.2 Why the normal distribution appears so often

The central limit theorem explains why, under suitable conditions, standardized sums or sample means of many independent contributions can approach a normal distribution.

One common form states that for independent, identically distributed random variables with finite mean and variance, the standardized sample mean approaches a standard normal distribution as the sample size grows.

The theorem does not say every raw dataset becomes normally distributed.

It concerns the distribution of suitably standardized sums or averages under specified conditions.

### 13.3 When normal assumptions fail

Normal models can be poor descriptions for:
- strongly skewed measurements;
- count data;
- bounded proportions;
- rare-event processes;
- heavy-tailed phenomena;
- multimodal populations.

A bell curve should be justified by the data-generating process or model, not selected because it is familiar.

## 14. Confidence intervals: what does a 95% interval mean?

A confidence interval is produced by a procedure designed to have a specified long-run coverage probability under its assumptions.

A 95% confidence procedure, in repeated applications under the model, produces intervals that contain the fixed target parameter approximately 95% of the time.

For a simple sample mean with known population standard deviation under a normal model, a familiar interval is:

\[
\overline x\pm1.96\frac{\sigma}{\sqrt n}.
\]

This is a 95% confidence interval under the stated assumptions.

### 14.1 The correct interpretation

In the frequentist framework, the parameter is treated as fixed and the interval varies from sample to sample.

The 95% describes the long-run coverage of the procedure.

It does not strictly mean that a particular computed interval has a 95% probability of containing the fixed parameter.

A Bayesian credible interval has a different interpretation and uses a posterior probability distribution.

### 14.2 Wider and narrower intervals

All else equal:
- larger sample sizes often reduce standard errors;
- greater variation increases uncertainty;
- higher confidence levels generally produce wider intervals.

But a narrow interval can still be misleading if the sample is biased, the model is wrong, or the measurement is systematically inaccurate.

Precision is not the same as validity.

## 15. Hypothesis testing: what does a p-value actually tell us?

A statistical hypothesis test begins with a null hypothesis and an alternative hypothesis.

For example:

\[
H_0:\mu=\mu_0
\]

against:

\[
H_1:\mu\neq\mu_0.
\]

A test statistic is calculated from the observed data.

The p-value is the probability, assuming the null model and its assumptions are true, of obtaining a test statistic at least as extreme as the one observed, according to the test's definition.

### 15.1 What a p-value is not

A p-value is not:
- the probability that the null hypothesis is true;
- the probability that the result occurred "by chance" in an unrestricted sense;
- the probability that the research hypothesis is false;
- a measure of the size or importance of an effect;
- a guarantee that a result will replicate.

### 15.2 Statistical significance and practical significance

A very small effect can become statistically significant in a very large sample.

A potentially important effect can fail to reach a chosen significance threshold in a small or noisy sample.

Therefore, report:
- effect size;
- uncertainty interval;
- sample size;
- measurement method;
- assumptions;
- statistical test;
- relevant context.

A threshold such as 0.05 is a convention, not a boundary between truth and falsehood.

### 15.3 Multiple comparisons

If researchers test many hypotheses, some small p-values may occur even when all null hypotheses are true.

For example, under independent tests with a 5% false-positive rate, testing 20 true null hypotheses gives a probability:

\[
1-(1-0.05)^{20}\approx0.642.
\]

That is about 64.2% probability of at least one false positive under this simplified independent-test model.

Multiple-testing procedures, preregistration, replication, and transparent reporting help address this problem.

## 16. Correlation and causation: association is not an explanation

Correlation measures aspects of statistical association.

The Pearson correlation coefficient is:

\[
r=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y},
\]

when the standard deviations are nonzero.

It ranges from -1 to +1.

- +1 indicates perfect positive linear association;
- -1 indicates perfect negative linear association;
- 0 indicates no linear correlation.

A zero Pearson correlation does not rule out every possible nonlinear relationship.

### 16.1 The third-variable problem

Suppose X and Y rise together.

A third variable Z may influence both.

The observed association between X and Y does not establish a direct causal relationship.

### 16.2 What supports causal inference?

Causal conclusions may be supported by:
- randomized controlled experiments;
- carefully designed natural experiments;
- longitudinal evidence;
- causal models with explicit assumptions;
- mechanisms supported by independent evidence;
- replication across methods and settings.

Randomization can help balance confounding factors on average, but experimental design, implementation, missingness, compliance, and external validity still matter.

**A correlation is an observed relationship. A causal claim is a stronger claim requiring stronger justification.**

## 17. Information theory: measuring uncertainty and information

Probability describes distributions of possible outcomes.

Information theory studies mathematical quantities associated with uncertainty and information.

For a discrete random variable X with outcomes x and probabilities p(x), Shannon entropy is:

\[
H(X)=-\sum_xp(x)\log_2p(x).
\]

Entropy is measured in bits when the logarithm is base two.

### 17.1 A fair coin

For a fair coin:

\[
p(H)=p(T)=\frac12.
\]

Therefore:

\[
H(X)=-\frac12\log_2\frac12
-\frac12\log_2\frac12=1\text{ bit}.
\]

The outcome has one bit of Shannon entropy.

### 17.2 A certain outcome

If an event has probability one, its entropy is:

\[
H(X)=-1\log_2(1)=0.
\]

There is no uncertainty in the distribution.

### 17.3 A biased coin

For a coin with:

\[
p(H)=0.9,\qquad p(T)=0.1,
\]

the entropy is:

\[
H(X)=-0.9\log_2(0.9)-0.1\log_2(0.1)
\]

\[
H(X)\approx0.469\text{ bits}.
\]

The outcome is less uncertain than for a fair coin.

Entropy measures uncertainty in a probability distribution. It is not automatically a measure of physical disorder, meaningfulness, truth, or human knowledge.

## 18. Information from an individual event

The self-information of an event with probability p is:

\[
I(x)=-\log_2p(x).
\]

A less probable event carries more self-information when it occurs, under this mathematical measure.

For example:
- an event with probability 1/2 has 1 bit of self-information;
- an event with probability 1/8 has 3 bits.

This does not mean rare events are automatically important or causally explanatory.

A rare observation may be:
- a genuine discovery;
- a measurement error;
- an unmodeled event;
- a data-processing artifact.

The probability model and measurement procedure still need examination.

## 19. Joint entropy, conditional entropy, and mutual information

For two random variables X and Y, joint entropy is:

\[
H(X,Y)=-\sum_{x,y}p(x,y)\log_2p(x,y).
\]

Conditional entropy is:

\[
H(Y\mid X)=H(X,Y)-H(X).
\]

It measures the remaining uncertainty in Y after X is known.

Mutual information is:

\[
I(X;Y)=H(X)-H(X\mid Y).
\]

Equivalently:

\[
I(X;Y)=H(Y)-H(Y\mid X).
\]

It measures how much knowing one variable reduces uncertainty about the other.

### 19.1 Independence and mutual information

For discrete random variables, if X and Y are independent:

\[
I(X;Y)=0.
\]

If they are statistically dependent, their mutual information is positive, subject to the usual definitions and existence conditions.

Mutual information can detect relationships that Pearson correlation does not capture.

But mutual information does not establish causation.

## 20. Relative entropy: comparing probability models

The Kullback–Leibler divergence from distribution P to distribution Q is:

\[
D_{KL}(P\|Q)
=\sum_xP(x)\log\frac{P(x)}{Q(x)}.
\]

For suitable distributions, this quantity is nonnegative.

It measures a form of discrepancy between probability distributions.

It is not symmetric in general:

\[
D_{KL}(P\|Q)\neq D_{KL}(Q\|P).
\]

It is also not a metric because it does not generally satisfy the symmetry and triangle properties of a distance.

### 20.1 Why it matters

Relative entropy appears in:
- statistical model comparison;
- coding theory;
- machine learning;
- Bayesian inference;
- information geometry;
- statistical physics.

It gives us another way to examine the relationship between a model and an alternative distribution.

But a low divergence relative to a chosen candidate does not prove that the candidate is true. The comparison depends on which models were considered and how the data were generated.

## 21. The connection to quantum mechanics: the Born rule

Investigation 016 introduced the Born rule.

For a normalized quantum state \(|\psi\rangle\) and a measurement outcome represented by a projector \(P_i\):

\[
p(i)=\langle\psi|P_i|\psi\rangle.
\]

For a discrete observable with eigenstates \(|a_i\rangle\), in a nondegenerate idealized case:

\[
p(a_i)=|\langle a_i|\psi\rangle|^2.
\]

These are probabilities assigned to possible measurement outcomes.

Investigation 017 supplied the mathematical architecture:
- complex Hilbert spaces;
- inner products;
- operators;
- eigenvectors;
- projectors.

Investigation 018 now supplies the probability and statistical architecture needed to compare those predictions with experimental data.

### 21.1 Prediction versus observation

Suppose a quantum model predicts:

\[
p(0)=0.7,
\qquad
p(1)=0.3.
\]

In 100 independent repetitions under the same preparation and measurement conditions, the expected counts are:

\[
E[N_0]=70,
\qquad
E[N_1]=30.
\]

But an actual experiment need not return exactly 70 and 30.

The observed counts fluctuate.

For a binomial model with n independent trials and success probability p:

\[
P(K=k)=\binom nkp^k(1-p)^{n-k}.
\]

The predicted distribution tells us which count patterns are more or less likely under the model.

The observations allow us to test whether the model's predictions are compatible with the data.

### 21.2 What the Born rule does not settle

The Born rule gives probabilities for measurement outcomes.

It does not, by itself, settle every interpretive question about:
- what the quantum state represents;
- why one particular outcome is recorded;
- whether the state is ontic, epistemic, relational, or otherwise understood;
- how to interpret the measurement update.

Those questions belong to the foundations and interpretation of quantum theory.

We must not present an interpretation as though it were simply another measured result.

## 22. Statistical evidence in an experiment: a complete chain

Consider a simplified experiment designed to test whether a detector's click probability is 0.5.

A careful investigation proceeds in stages.

### Stage 1: State the hypothesis

\[
H_0:p=0.5.
\]

A competing hypothesis might be:

\[
H_1:p\neq0.5.
\]

### Stage 2: Define the event

A click must be operationally defined:
- what counts as a click;
- which detector is used;
- what time window applies;
- how overlapping events are handled;
- how background events are identified.

### Stage 3: Define the trial

The experiment must specify:
- preparation;
- trial boundaries;
- detector reset conditions;
- whether trials can influence one another;
- how missing or invalid trials are treated.

### Stage 4: Collect the observations

Suppose 100 valid trials produce 62 clicks.

The observed relative frequency is:

\[
\hat p=\frac{62}{100}=0.62.
\]

### Stage 5: Quantify uncertainty

Under a simple independent Bernoulli model with p = 0.5, the number of clicks follows a binomial distribution.

The standard deviation of the count is:

\[
\sigma_K=\sqrt{np(1-p)}
=\sqrt{100(0.5)(0.5)}=5.
\]

The observed count of 62 is 12 above the expected count of 50, or 2.4 standard deviations above it.

This standardized comparison is informative, but it is not by itself a complete analysis.

An exact or otherwise appropriate test, a confidence interval, and the experiment's design assumptions should be reported.

### Stage 6: Examine alternative explanations

Could the result arise from:
- detector bias;
- calibration drift;
- selective exclusion of trials;
- environmental changes;
- dependence between trials;
- a faulty randomization process;
- a genuine difference in the underlying probability?

The statistical calculation cannot decide among explanations that the experimental design did not distinguish.

### Stage 7: State the finding carefully

The correct conclusion is not automatically:

"The detector is biased."

A more disciplined statement is:

"Under the specified independent-trial binomial model, the observed count is compared with the prediction p = 0.5. The strength of the evidence depends on the chosen test, measurement validity, trial independence, and the treatment of alternative explanations."

This wording may be less dramatic, but it is more faithful to what the evidence can establish.

## 23. Replication: does the finding survive another test?

A scientific result becomes more persuasive when it can be reproduced under appropriately controlled conditions.

Replication can take several forms:
- repeating the same procedure;
- repeating the analysis with the same data;
- using an independent sample;
- using a different instrument;
- testing the same prediction in another laboratory;
- using a different method that probes the same claim.

A successful replication does not prove a claim with absolute certainty.

A failed replication does not automatically prove the original result was fraudulent or meaningless.

Differences in populations, instruments, procedures, statistical power, and environmental conditions may matter.

The purpose is to test the stability and generality of the result.

## 24. The evidence ladder: what does each level actually support?

We can organize the reasoning from a scientific claim to a conclusion.

| Level | Question | What it can establish |
|---|---|---|
| 1. Definition | What exactly is being claimed? | A clear proposition |
| 2. Model | What assumptions and rules are used? | A conditional prediction |
| 3. Measurement | What procedure produced the data? | A recorded observation |
| 4. Analysis | How do observations compare with predictions? | A quantified comparison |
| 5. Uncertainty | What errors and limitations remain? | A bounded statement of precision and reliability |
| 6. Alternatives | What else could explain the data? | Strength or weakness of competing explanations |
| 7. Replication | Does the result recur? | Evidence about robustness |
| 8. Conclusion | What is justified? | A claim no stronger than the accumulated evidence |

This is not a universal ranking in which every field must follow identical steps.

It is a practical discipline for preventing a mathematical result, statistical association, or isolated observation from being promoted into a stronger conclusion than it warrants.

## 25. Common reasoning errors this investigation must prevent

### Error 1: Possible means probable

A possible event may have a very small probability.

### Error 2: Probable means certain

A high-probability event can fail to occur.

### Error 3: The expected value is the predicted individual result

Expected value describes an average under a distribution, not necessarily a possible single outcome.

### Error 4: A large sample guarantees truth

Large samples can reduce random uncertainty while preserving systematic bias.

### Error 5: A p-value is the probability a hypothesis is true

A p-value is calculated under a specified null model and assumptions.

### Error 6: Statistical significance means practical importance

Effect size and context matter.

### Error 7: Correlation proves causation

Association alone does not establish a causal mechanism.

### Error 8: Entropy means disorder in every context

Shannon entropy is a mathematical measure of uncertainty in a probability distribution. Its relationship to thermodynamic entropy requires additional physical definitions and assumptions.

### Error 9: Information is the same as truth

A message can carry information and still be false or misleading.

### Error 10: A model that fits the data is proven

Many different models can fit the same finite dataset. Further tests are needed to distinguish them.

## 26. What this investigation establishes—and what it does not

### Established mathematical and statistical facts

- Probability measures assign values from zero to one to events in a defined probability space.
- Random variables map outcomes to numerical values.
- Conditional probability describes probabilities given specified information.
- Independence is a mathematical property that must be justified in an application.
- Bayes' theorem relates prior probabilities, likelihoods, and posterior probabilities.
- The law of large numbers describes convergence of sample averages under suitable conditions.
- Expected value describes a distribution's mean.
- Variance and standard deviation describe aspects of spread.
- Sampling design affects the validity of population inference.
- Measurement uncertainty and systematic error must be considered.
- Confidence intervals and hypothesis tests have defined interpretations under specified assumptions.
- Correlation does not by itself establish causation.
- Shannon entropy quantifies uncertainty in a discrete probability distribution.
- Mutual information quantifies statistical dependence in information-theoretic terms.
- The Born rule connects quantum states to probabilities of measurement outcomes.

### Connections supported by the map

- Investigation 016: quantum states, measurement, and the Born rule.
- Investigation 017: Hilbert spaces, inner products, operators, and projectors.
- Investigation 011: waves, interference, and distributions of measured events.
- Investigation 012: conservation laws and comparisons between theoretical predictions and observations.
- Investigation 009: symmetry and transformations that can constrain measurable distributions.

### Not established

- That every probability model describes nature correctly.
- That every possible event has a known or objectively measurable probability.
- That long-run frequency alone settles every philosophical interpretation of probability.
- That a p-value measures the probability that a hypothesis is true.
- That statistical association establishes causation.
- That Shannon entropy is automatically equivalent to thermodynamic entropy.
- That information automatically means knowledge, truth, or understanding.
- That the Born rule settles the measurement problem.
- That statistical agreement proves a model is the only possible explanation.
- That a scientific model's success alone proves a theological conclusion.

## 27. The New Witness: the discipline of evidence

**The possibility witness:** a defined outcome may be allowed without being likely.

**The probability witness:** probability quantifies outcomes under a specified model; it does not guarantee an individual result.

**The sample-space witness:** a probability calculation depends on which outcomes and events have been defined.

**The conditional witness:** new information can change a probability without establishing causation.

**The independence witness:** repeated observations cannot be treated as independent merely because they were recorded separately.

**The Bayesian witness:** evidence updates probabilities through likelihoods and prior assumptions.

**The frequency witness:** observed relative frequencies can inform probability estimates under suitable sampling and stability assumptions.

**The measurement witness:** data are produced through procedures and instruments that have limitations.

**The uncertainty witness:** precision must be distinguished from accuracy, and random error from systematic error.

**The statistical witness:** a test result must be interpreted according to its assumptions, not according to a slogan or threshold.

**The information witness:** entropy and mutual information quantify aspects of uncertainty and dependence; they do not automatically establish truth or causation.

**The quantum witness:** the Born rule predicts probability distributions for measurement outcomes, while individual recorded outcomes and the interpretation of the quantum state remain distinct questions.

**The alignment finding:** prediction, observation, statistical inference, and interpretation are connected stages, not interchangeable claims.

**The GUA-W finding:** a trustworthy map must show not only where the pieces connect, but also how strong each connection is and what assumptions support it.

## 28. Conclusion — from possibility to evidence

We began with four words:

**Possible. Probable. Observed. Established.**

They are not synonyms.

A model can describe what is possible.

A probability measure can quantify the likelihood of outcomes under that model.

An experiment can produce observations.

Statistics can compare those observations with predictions and quantify uncertainty.

Information theory can describe aspects of uncertainty and relationships among data.

But the conclusion must still be earned.

The quality of the evidence depends on the quality of the model, the measurement procedure, the sample, the analysis, and the consideration of alternatives.

This gives us an important rule for the entire New Witness project:

**Never let a conclusion outrun the evidence that supports it.**

A mathematical relationship is a witness to a mathematical structure.

A measurement is a witness to a recorded result under a procedure.

A statistical result is a witness to a comparison under assumptions.

A causal explanation requires additional support.

A philosophical or theological interpretation must be identified as interpretation rather than quietly inserted into the scientific result.

This discipline does not weaken the map.

It makes the map more reliable.

Investigation 016 gave us quantum probabilities.

Investigation 017 gave us the mathematical architecture.

Investigation 018 gives us the discipline for comparing predictions with observations.

Now the pieces are beginning to form a chain:

\[
\text{Structure}
\rightarrow
\text{Model}
\rightarrow
\text{Prediction}
\rightarrow
\text{Measurement}
\rightarrow
\text{Data}
\rightarrow
\text{Inference}
\rightarrow
\text{Conclusion}.
\]

Each arrow represents a relationship that must be examined, not assumed.

**Every Piece of the Map is MORE of the Map.**

---

## 29. The next investigation

### Scientific Investigation 019 — Signal Detection, Noise, and the Limits of Observation

**How Do We Distinguish a Real Signal from Background Variation?**

This is the natural next piece.

Investigation 018 has shown us how probability and statistics describe data. But a measurement often contains both the signal we seek and noise we did not intend to measure.

The next investigation should examine:

1. What is a signal?
2. What is noise?
3. Signal-to-noise ratio.
4. Detection thresholds.
5. False positives and false negatives.
6. Sensitivity and specificity.
7. Sampling frequency and aliasing.
8. Filtering and its limitations.
9. Fourier analysis and frequency-domain methods.
10. Background subtraction.
11. Detection limits and instrument calibration.
12. Signal detection theory.
13. The relationship between noise, uncertainty, and information.
14. Examples from astronomy, medicine, communications, and particle physics.
15. How scientists distinguish a real pattern from an artifact of measurement or analysis.

The controlling question:

**When an instrument records something, how do we establish that the recorded pattern belongs to the phenomenon under investigation rather than to the measurement process itself?**

This will connect probability and statistics to the practical limits of observation.

---

## References and further reading

1. Kolmogorov, Andrey N. *Foundations of the Theory of Probability*. 2nd English edition. Chelsea Publishing (1956).

2. Feller, William. *An Introduction to Probability Theory and Its Applications*, Volumes I and II. Wiley.

3. Jaynes, E. T. *Probability Theory: The Logic of Science*. Cambridge University Press (2003).

4. Wasserman, Larry. *All of Statistics: A Concise Course in Statistical Inference*. Springer (2004).

5. Casella, George, and Roger L. Berger. *Statistical Inference*, 2nd edition. Duxbury (2002).

6. Cox, D. R. *Principles of Statistical Inference*. Cambridge University Press (2006).

7. Fisher, Ronald A. *Statistical Methods for Research Workers*. Oliver and Boyd (1925).

8. Neyman, Jerzy, and Egon S. Pearson. "On the Problem of the Most Efficient Tests of Statistical Hypotheses." *Philosophical Transactions of the Royal Society A* 231 (1933): 289–337.

9. Shannon, Claude E. "A Mathematical Theory of Communication." *Bell System Technical Journal* 27 (1948): 379–423, 623–656.

10. Cover, Thomas M., and Joy A. Thomas. *Elements of Information Theory*, 2nd edition. Wiley (2006).

11. Kullback, Solomon, and Richard A. Leibler. "On Information and Sufficiency." *Annals of Mathematical Statistics* 22, no. 1 (1951): 79–86.

12. NIST/SEMATECH. *e-Handbook of Statistical Methods*. National Institute of Standards and Technology.

13. Joint Committee for Guides in Metrology (JCGM). *Evaluation of Measurement Data—Guide to the Expression of Uncertainty in Measurement (JCGM 100:2008)*.

14. National Academies of Sciences, Engineering, and Medicine. *Reproducibility and Replicability in Science*. National Academies Press (2019).

15. National Institute of Standards and Technology. *Engineering Statistics Handbook* and related measurement guidance.

16. Griffiths, David J., and Darrell F. Schroeter. *Introduction to Quantum Mechanics*, 3rd edition. Cambridge University Press (2018).

17. Nielsen, Michael A., and Isaac L. Chuang. *Quantum Computation and Quantum Information*, 10th anniversary edition. Cambridge University Press (2010).

These references support the mathematical, statistical, measurement, and information-theoretic material. The investigation distinguishes formal results from assumptions and from philosophical interpretations.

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
- Investigation 018 — Probability, Statistics, and Information Theory.

**Next research direction:** Signal Detection, Noise, and the Limits of Observation.

**Every Piece of the Map is MORE of the Map.**
