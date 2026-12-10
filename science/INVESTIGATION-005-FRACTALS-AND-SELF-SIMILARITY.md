# Scientific Investigation 005
## Fractals and Self-Similarity: Measuring Pattern Across Scale

**Research field:** Mathematics, geometry, physics, and natural systems  
**Framework:** GUA-W — God's Unified Architecture of Witness  
**Controlling concept:** ALIGNMENT  
**Status:** Foundational investigation; mathematical definitions, measured patterns, proposed mechanisms, and interpretations are distinguished.

---

## 1. The question before us

The First Science Study identifies fractals and self-similarity as a subject in the initial research map. It asks how structure can repeat across scales and how scale-dependent pattern can be measured in natural objects and processes.

The preceding investigations examined:

- π — a geometric ratio;
- φ — a proportion and its relation to certain arrangements;
- e — the relationship between a quantity and a proportional rate of change;
- symmetry — properties preserved under specified transformations.

We now ask:

> **What is a fractal, what does self-similarity mean, and how can we test whether a pattern persists across different scales?**

The central ALIGNMENT question is:

> **When the scale of observation changes, which structural relationships remain similar, how is that similarity measured, and where does it stop?**

We must avoid a common mistake at the outset: a natural object that looks irregular, branching, or detailed is not automatically a mathematical fractal. Nor does a repeated visual pattern establish that the same physical mechanism operates at every scale.

## 2. What is a fractal?

The word *fractal* is associated with the mathematician Benoît Mandelbrot, who developed and popularized the modern study of fractal geometry.

There is no single short definition that captures every mathematical object called a fractal. In broad terms, fractal geometry studies sets and structures whose detail, scaling behavior, or dimensions cannot be adequately described by ordinary smooth Euclidean geometry alone.

Many fractals display some form of self-similarity: parts of the structure resemble the whole or resemble other parts when viewed at different scales.

But self-similarity is not the only feature considered in fractal geometry, and not every self-similar object is necessarily treated as a fractal in every mathematical context.

A careful investigation therefore defines the property being tested instead of relying on the label.

## 3. Self-similarity: the central idea

A structure is self-similar when portions of it resemble the larger structure under a change of scale.

In an exactly self-similar mathematical object, smaller parts may be scaled copies of the whole or of other parts.

For example, the ideal mathematical construction of the Sierpiński triangle repeats a triangular pattern at progressively smaller scales.

<AsyncImage query="Sierpinski triangle mathematical fractal recursive self similarity black white diagram" aspectRatio="5:4" width="100%" />

The resemblance is not merely an impression. It is built into the construction rule.

### 3.1 Exact self-similarity

Exact self-similarity means that the smaller structures are exact scaled copies according to a specified mathematical rule.

A simple example is the middle-third Cantor set:

1. Begin with a line segment.
2. Remove its open middle third.
3. Repeat the same operation on each remaining segment.
4. Continue without end in the mathematical construction.

At every stage, the remaining segments are scaled copies of the original construction pattern.

This is exact because the repetition is part of the definition.

### 3.2 Approximate self-similarity

Natural systems are different.

A tree's branches may resemble the overall branching structure, but they are not exact scaled copies. Branch thickness, angle, leaf distribution, and growth conditions vary.

A river network may have branching patterns at multiple scales, but local geology, rainfall, terrain, and history affect its form.

These examples may display approximate or statistical self-similarity over a limited range of scales.

The phrase **over a limited range** is essential. A tree does not continue branching into smaller branches without limit. At sufficiently small scales, the structure becomes wood, cells, vessels, and molecules. At sufficiently large scales, the tree is part of a forest and landscape.

The scale range must be stated.

## 4. A mathematical example: the Sierpiński triangle

The Sierpiński triangle is constructed by repeatedly removing the central inverted triangle from a triangle and applying the same rule to the remaining smaller triangles.

<AsyncImage query="Sierpinski triangle iterations stages 0 1 2 3 4 mathematical construction diagram" aspectRatio="16:9" width="100%" />

At each iteration, every remaining triangle is one-half the side length of its parent triangle.

There are three copies at the next scale, each with a linear scale factor of one-half.

This gives the similarity dimension D through:

\[
N=s^{-D}
\]

where:

- N is the number of self-similar copies;
- s is the linear scale factor, with 0 < s < 1;
- D is the similarity dimension.

For the Sierpiński triangle:

\[
3=\left(\frac{1}{2}\right)^{-D}=2^D
\]

Therefore:

\[
D=\frac{\ln 3}{\ln 2}\approx1.585
\]

This is a mathematical result for the ideal construction.

### 4.1 What does a dimension of approximately 1.585 mean?

The Sierpiński triangle is embedded in a two-dimensional plane, but its similarity dimension is between one and two.

This dimension describes how the number of self-similar pieces changes as the scale changes.

It does not mean that the triangle is literally a fraction of a physical dimension, nor that every fractal must have a non-integer dimension.

Different definitions of dimension exist, and they answer different mathematical questions. For sufficiently regular self-similar constructions, the similarity dimension can agree with other dimension measures. In more general settings, dimensions may differ.

## 5. Fractal dimension and measurement

Ordinary Euclidean geometry uses familiar dimensions:

- a line has dimension 1;
- a plane has dimension 2;
- ordinary three-dimensional space has dimension 3.

Fractal geometry often uses dimension measures that describe how detail or covering requirements change with scale.

One widely used practical approach is the **box-counting dimension**.

### 5.1 Box-counting method

Imagine covering a pattern with a grid of square boxes of side length ε.

Count how many boxes N(ε) are needed to cover the pattern.

Repeat the measurement with smaller boxes.

For an object that exhibits box-counting scaling over a range of scales, the dimension is estimated from:

\[
D_B=\lim_{\varepsilon\to0}
\frac{\ln N(\varepsilon)}{\ln(1/\varepsilon)}
\]

when the limit exists.

In practical measurement, we cannot make ε infinitely small. We estimate a slope over a finite range of observed scales:

\[
\ln N(\varepsilon)\approx D_B\ln(1/\varepsilon)+C
\]

The slope is the estimated box-counting dimension.

### 5.2 What the measurement can and cannot establish

A roughly straight line on a log-log plot can support a scale-scaling model over the measured range.

It does not prove that the pattern continues at every smaller or larger scale.

The estimate can be affected by:

- image resolution;
- the choice of grid placement;
- thresholding and segmentation;
- measurement noise;
- the finite size of the specimen;
- the range of scales selected;
- and the method used to count occupied boxes.

A responsible report records the method and uncertainty rather than presenting one dimension estimate as an exact universal property.

## 6. The ALIGNMENT question: what remains related across scale?

In this investigation, alignment is the measurable relationship between structure and scale.

| Element | Meaning in this investigation |
|---|---|
| **System** | A mathematical set, image, specimen, or natural process. |
| **Reference** | A defined scale, measurement unit, observation window, and scale range. |
| **Transformation** | A change in scale, sometimes combined with translation or rotation. |
| **Pattern** | The structural feature being compared across scales. |
| **Similarity** | The degree to which smaller and larger structures correspond under the stated comparison. |
| **Measurement** | Copy count, box count, scaling ratio, dimension estimate, or another defined metric. |
| **Observable witness** | Repeated images, measurements, or mathematical construction steps. |
| **Limit** | The range of scales over which the similarity is supported. |

The central question is not simply whether two forms look alike.

It is:

> **Which measurable features remain related when the scale changes, and across what interval does that relationship hold?**

For exact mathematical constructions, the rule may hold at every iteration by definition. For natural systems, the relationship must be measured and its finite range reported.

## 7. The difference between self-similar, self-affine, and statistically similar patterns

These terms should not be treated as interchangeable.

### 7.1 Self-similar

A self-similar structure repeats under uniform scaling, possibly with rotations or translations.

The ideal Sierpiński triangle is a standard example.

### 7.2 Self-affine

A self-affine structure repeats under scaling that differs by direction.

For example, horizontal and vertical dimensions may scale by different factors.

A simplified transformation might be:

\[
(x,y)\mapsto(a x,b y)
\]

where a and b are not necessarily equal.

This matters because many natural patterns are not equally scaled in every direction.

### 7.3 Statistical self-similarity

A natural pattern may not repeat exactly, but its statistical properties may remain similar across a range of scales.

The individual branches of a tree are not identical copies. Yet a statistical description of branch lengths, angles, or density may show scaling behavior.

Statistical similarity is therefore a statement about distributions or measured relationships, not exact identity of parts.

### 7.4 Why the distinctions matter

A claim of exact self-similarity is much stronger than a claim of approximate visual resemblance.

A claim of statistical self-similarity requires a specified statistic and scale range.

A claim of self-affinity requires the scaling behavior to be defined separately in different directions.

The words should follow the measurement, not replace it.

## 8. Natural examples: what is actually being witnessed?

### 8.1 Branching in trees

Tree branching is often used as an example of fractal-like organization.

The branching pattern can be described through:

- branch length distributions;
- branch diameter;
- branching angles;
- number of branches at successive levels;
- spatial density;
- and the relationship between branch size and the whole tree.

However, tree architecture is influenced by species, age, sunlight, water, nutrients, wind, injury, competition, and developmental processes.

The pattern is not an infinite exact copy of itself.

A useful investigation must identify the measurable feature and the scale range. It must not claim that all trees have one universal fractal dimension.

### 8.2 River networks

River systems often show branching drainage patterns across multiple spatial scales.

Possible measurements include:

- tributary number;
- channel length;
- drainage area;
- branching order;
- basin geometry;
- and scaling relationships between stream order and channel dimensions.

These patterns are influenced by topography, geology, climate, vegetation, erosion, and the history of the landscape.

A fractal or scaling model may describe aspects of the network. It does not replace the physical explanation of how the river system formed.

### 8.3 Coastlines

Coastlines can appear more detailed as the measuring ruler becomes shorter.

A long ruler bridges over bays and inlets. A shorter ruler follows more of the irregular boundary and records a longer measured path.

This is related to the classic coastline measurement problem.

However, the measured length depends on the measurement scale and the operational definition of the coastline. Tides, waves, map resolution, and the selected shoreline boundary all matter.

A coastline should not be assigned one exact fractal dimension without specifying the data, method, and scale range.

### 8.4 Clouds and other irregular natural forms

Cloud boundaries, lightning paths, porous materials, and some geological structures can display scaling behavior.

But an irregular appearance alone is insufficient evidence.

The investigator must ask:

- What feature is being measured?
- Is the pattern self-similar, self-affine, or only irregular?
- Does a scaling relationship fit the observations?
- Over what range of scales?
- Does the relationship survive independent measurement?

The label fractal should be earned through analysis.

## 9. The Mandelbrot set: a compact rule with intricate structure

The First Science Study specifically lists the Mandelbrot set as a mathematical subject.

It is defined through iteration of a complex-number equation:

\[
z_{n+1}=z_n^2+c
\]

with initial value:

\[
z_0=0
\]

The parameter c is a complex number.

The Mandelbrot set consists of those values of c for which the iterated sequence remains bounded.

<AsyncImage query="Mandelbrot set full mathematical fractal black white boundary image" aspectRatio="16:9" width="100%" />

A simple iterative rule produces a boundary with intricate detail.

### 9.1 What is established by the definition?

The set is a precisely defined mathematical object.

Its membership is determined by the behavior of the iteration for a given complex parameter.

For the quadratic iteration above, if an iterate has magnitude greater than 2, the sequence escapes to infinity. This provides a practical escape criterion for identifying points outside the set.

The mathematical boundary has complex structure and is associated with fractal geometry.

### 9.2 What the Mandelbrot set does not establish

The Mandelbrot set is not a physical object growing in space.

It is not a tree, river, coastline, or biological organism.

A natural object may display a scaling pattern that can be studied using fractal methods, but visual similarity to a Mandelbrot image does not establish a common mechanism or cause.

The Mandelbrot set demonstrates what a compact mathematical rule can generate. It does not, by itself, explain why a particular natural pattern exists.

## 10. A practical measurement protocol

The following protocol is proposed for investigating whether a natural or measured pattern exhibits scaling behavior. It is not an experiment claimed to have been performed for this document.

### 10.1 Define the object and boundary

Record:

- the specimen or image being studied;
- the physical boundary or feature being measured;
- the date and conditions of observation;
- the image or instrument resolution;
- and the method used to distinguish the object from its background.

A poor boundary definition can produce a misleading dimension estimate.

### 10.2 Define the scale range

Specify the largest and smallest usable measurement scales.

Do not extrapolate beyond the measured interval without a model and a clear statement that the result is extrapolated.

### 10.3 Select the scaling test

Choose a method appropriate to the object:

- box counting for a two-dimensional image or planar pattern;
- divider or ruler measurements for a coastline-like boundary;
- branch-order measurements for a branching network;
- directional scaling analysis for a self-affine structure;
- statistical analysis for approximate or stochastic self-similarity.

The method must match the claim.

### 10.4 Repeat measurements

Use multiple grid placements or independent images where appropriate.

Record:

- the scale ε;
- the measured count or quantity;
- repeated results;
- uncertainty;
- image resolution;
- and any preprocessing choices.

### 10.5 Test for scaling

Plot the relevant measurements on logarithmic axes when the model predicts a power-law relationship.

A power law can be written:

\[
N(\varepsilon)\propto\varepsilon^{-D}
\]

Taking logarithms gives:

\[
\ln N(\varepsilon)=-D\ln\varepsilon+C
\]

The estimated slope can provide a scaling exponent under the chosen model.

But a straight-looking segment is not enough by itself. Compare the power-law model with plausible alternatives, including exponential or characteristic-scale models.

### 10.6 Report the result honestly

State whether the result supports:

- exact self-similarity by mathematical construction;
- approximate self-similarity;
- statistical self-similarity;
- self-affinity;
- or merely irregularity without demonstrated scaling.

Report the range of scales and uncertainty. Do not call an object fractal simply because one log-log plot appears approximately straight.

## 11. The GUA-W alignment analysis

| Witness question | Finding for fractals and self-similarity |
|---|---|
| **What is the system?** | A defined mathematical construction, physical specimen, image, or natural network. |
| **What is the boundary?** | The measured set or feature, including the method used to identify it. |
| **What is the reference?** | Units, observation window, resolution, and scale interval. |
| **What changes?** | The scale of observation or measurement. |
| **What is compared?** | Structural features, counts, distributions, or geometric relationships across scales. |
| **What is the mathematical framework?** | Self-similarity, self-affinity, scaling laws, and dimension measures. |
| **What is the witness?** | Mathematical construction, repeated measurements, log-log scaling analysis, and independent replication. |
| **What could challenge the claim?** | A limited or absent scaling range, measurement artifacts, alternative models, or failure to reproduce the result. |
| **What is the limit?** | The result applies only to the stated object, feature, method, and scale interval. |

The central ALIGNMENT finding is:

> **Fractal analysis investigates whether defined structural relationships persist as the scale of observation changes. The relationship must be measured, and its scale range must be stated.**

## 12. Findings: what is established, supported, open, and unsupported?

### Established mathematically

- Exact self-similarity can be built into a mathematical construction.
- The Sierpiński triangle has a similarity dimension of ln(3)/ln(2), approximately 1.585.
- Box-counting dimension is defined through the scaling of the number of boxes required to cover a set.
- The Mandelbrot set is defined by the boundedness of the iteration z(n+1) = z(n)^2 + c with z(0) = 0.
- Self-similar, self-affine, and statistical scaling describe different forms of scale-related structure.

### Supported by observation in natural systems

- Some branching, drainage, coastline, cloud, and geological patterns display approximate or statistical scaling over finite ranges.
- Measured scaling behavior depends on the feature, scale interval, resolution, and method.
- Natural structures generally have physical limits and do not repeat without bound at every scale.

### Supported but conditional interpretation

- Fractal methods can quantify certain forms of irregularity and scale-dependent structure.
- A scaling relationship may help compare systems or constrain models.
- Similar scaling exponents do not prove that two systems share the same physical mechanism.
- A mathematical model may describe a pattern without explaining its origin.

### Open questions

- Which natural patterns display robust scaling across independent datasets?
- How should measurement uncertainty be incorporated into dimension estimates?
- Which scaling ranges are physically meaningful rather than artifacts of limited data?
- When does a power-law model outperform alternatives?
- Which mechanisms produce particular branching or scale-dependent patterns?
- How do environmental constraints set the smallest and largest scales of a natural structure?

### Unsupported conclusions from this investigation alone

- That every irregular object is a fractal.
- That every natural fractal is an exact scaled copy of itself.
- That a non-integer dimension is required for every object called a fractal.
- That a measured scaling exponent identifies the mechanism that produced the pattern.
- That two objects with similar fractal dimensions share a common cause.
- That the Mandelbrot set is a physical blueprint for natural structures.
- That fractal geometry alone proves a theological conclusion.

## 13. Conclusion: alignment across scale

We began by asking what a fractal is and how self-similarity can be tested.

The mathematical answer is that exact self-similarity can be defined through repeated scaling rules, while more general fractal analysis examines dimension and scaling behavior.

The scientific question is whether a real system displays a measurable relationship across a stated range of scales. Natural systems may be approximately or statistically self-similar, but they have boundaries, mechanisms, and physical limits.

The central finding for ALIGNMENT is:

> **Alignment across scale is a measurable correspondence between structural features at different observation scales. The claim is only as strong as its defined feature, measurement method, scale range, and reproducibility.**

The Witness method requires us to distinguish:

- exact mathematical construction from natural observation;
- visual resemblance from measured scaling;
- self-similarity from self-affinity;
- a dimension estimate from a physical mechanism;
- and a mathematical description from an explanation of origin.

The investigation does not assume that all natural structures are fractals. It asks where scaling relationships are actually witnessed and what those relationships establish.

## 14. Connection to the continuing Science sequence

The first five investigations now examine distinct mathematical relationships:

- **Investigation 001 — π:** a constant ratio in Euclidean circle geometry.
- **Investigation 002 — φ:** a proportion connected to Fibonacci ratios, the golden angle, and certain biological arrangements.
- **Investigation 003 — e:** the relationship between a quantity and a rate of change proportional to that quantity.
- **Investigation 004 — Symmetry and invariance:** properties that remain unchanged under specified transformations.
- **Investigation 005 — Fractals and self-similarity:** structural relationships measured across changing scales.

The next subject in the First Science Study's research map is **the Fibonacci sequence**. That investigation should derive the sequence, examine its mathematical relationship to φ, and test natural examples without assuming that every spiral or branching arrangement follows Fibonacci numbers.

---

## References and further reading

1. Mandelbrot, B. B. (1982). *The Fractal Geometry of Nature*. W. H. Freeman. Foundational work introducing fractal geometry to a broad scientific and mathematical audience.

2. Falconer, K. (2014). *Fractal Geometry: Mathematical Foundations and Applications* (3rd ed.). Wiley. Mathematical treatment of fractal sets, dimension, self-similarity, and measure.

3. Barnsley, M. F. (1988). *Fractals Everywhere*. Academic Press. Introduction to iterated function systems and the construction of self-similar sets.

4. The University of St Andrews, School of Mathematics and Statistics. *The Mandelbrot Set*. Mathematical background on complex iteration and the Mandelbrot set. https://www-history.mcs.st-andrews.ac.uk/HistTopics/Mandelbrot.html

5. Encyclopaedia Britannica. “Fractal.” Overview of fractal geometry, self-similarity, and examples. https://www.britannica.com/science/fractal

6. Peitgen, H.-O., Jürgens, H., & Saupe, D. (2004). *Chaos and Fractals: New Frontiers of Science* (2nd ed.). Springer. Mathematical and computational treatment of fractals, iteration, and scaling.

**Source discipline:** Exact properties of mathematical constructions follow from their definitions and proofs. Claims about natural patterns require measured data, a stated scale range, uncertainty analysis, and comparison with alternative models. No original experiment is claimed in this investigation.
