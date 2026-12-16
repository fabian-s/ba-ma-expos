Topics for BA or MA Theses
================
Working Group FDA

Last update: 2026-12-16

Please contact [Fabian
Scheipl](mailto:fabian.scheipl@stat.uni-muenchen.de) if you’re
interested in one of these BA or MA thesis topics or if you want to
discuss (related) ideas of your own.  
Please also confirm that you are formally qualified to start your thesis
(BA: passing grades in modules P3, P7, P8, P9, P16; MA: P1, P2, P3)
first.  
For BA theses, we would keep the focus on refactoring, evaluating and
describing existing implementations and/or applying them to real data.  
For MA theses, either novel developments with detailed theory along with
clean and performant implementations would be expected, or more
challenging analyses of more complex data sets with advanced methods.

## Overview

| Topic Area                                 | Topic                                                                                                                                                                                                                  | Suitable for |
|:-------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|
| Improving `tidyfun` and related packages   | [Implementing and comparing functional principal component-based representations for functional data](#topic-implementing-and-comparing-functional-principal-component-based-representations-for-functional-data-bama) | BA/MA        |
|                                            | [Fast covariance estimation via the TReK algorithm](#topic-fast-covariance-estimation-via-the-trek-algorithm-ma)                                                                                                       | MA           |
|                                            | [Markov-regularized covariance estimation for functional data](#topic-markov-regularized-covariance-estimation-for-functional-data-ma)                                                                                 | MA           |
|                                            | [Smooth-and-sparse multivariate FPCA via functional SVD](#topic-smooth-and-sparse-multivariate-fpca-via-functional-svd-bama)                                                                                           | BA/MA        |
|                                            | [Fast and fair simultaneous confidence bands for functional means in `tf`](#topic-fast-and-fair-simultaneous-confidence-bands-for-functional-means-in-tf-bama)                                                         | BA/MA        |
|                                            | [Implementing and comparing quantile methods for functional data](#topic-implementing-and-comparing-quantile-methods-for-functional-data-bama)                                                                         | BA/MA        |
|                                            | [Optimal transport-based depths and quantiles for functional data](#topic-optimal-transport-based-depths-and-quantiles-for-functional-data-ma)                                                                         | MA           |
|                                            | [Robust elastic registration of functional data via low-rank SRSF criteria](#topic-robust-elastic-registration-of-functional-data-via-low-rank-srsf-criteria-ma)                                                       | MA           |
|                                            | [Sobolev-regularized pairwise alignment of functional data](#topic-sobolev-regularized-pairwise-alignment-of-functional-data-ma)                                                                                       | MA           |
|                                            | [Representation and computation for probability densities in Bayes space](#topic-representation-and-computation-for-probability-densities-in-bayes-space-ba-maybe-ma)                                                  | BA, maybe MA |
| Regression Models with/for functional data | [Robust hypothesis tests for `pffr()` under within-curve dependence](#topic-robust-hypothesis-tests-for-pffr-under-within-curve-dependence-ma)                                                                         | MA           |
|                                            | [Validating and extending `fastFMM::fui`](#topic-validating-and-extending-fastfmmfui-ma)                                                                                                                               | MA           |
|                                            | [Conformal prediction bands for functional responses with partial observation](#topic-conformal-prediction-bands-for-functional-responses-with-partial-observation-ma)                                                 | MA           |
|                                            | [Fast GEE-based inference for large longitudinal functional datasets](#topic-fast-gee-based-inference-for-large-longitudinal-functional-datasets-ma)                                                                   | MA           |
|                                            | [Spatio-temporal regression for distribution-valued responses](#topic-spatio-temporal-regression-for-distribution-valued-responses-ma)                                                                                 | MA           |
|                                            | [Density-on-scalar regression with inference for density data](#topic-density-on-scalar-regression-with-inference-for-density-data-ma)                                                                                 | MA           |
| Network Functional Data                    | [Network-constrained FPCA for functional data on graphs](#topic-network-constrained-fpca-for-functional-data-on-graphs-ma)                                                                                             | MA           |
|                                            | [Neighbourhood-based principal components for spatial functional data](#topic-neighbourhood-based-principal-components-for-spatial-functional-data-bama)                                                               | BA/MA        |
|                                            | [Network-weighted smoothing for functional data](#topic-network-weighted-smoothing-for-functional-data-bama)                                                                                                           | BA/MA        |
|                                            | [Data structures for network functional data in `tidyfun`](#topic-data-structures-for-network-functional-data-in-tidyfun-ba)                                                                                           | BA           |
| Improving `manifun` (BA/MA)                | [Improved interactive visualization of functional data embeddings](#topic-improved-interactive-visualization-of-functional-data-embeddings-ma)                                                                         | MA           |
|                                            | [Diagnostic tools for nonlinear dimension reduction of functional data](#topic-diagnostic-tools-for-nonlinear-dimension-reduction-of-functional-data-bama)                                                             | BA/MA        |
| (FDA) Outlier Detection                    | [Implementing the AUMVC framework](#topic-implementing-the-aumvc-framework-ma)                                                                                                                                         | MA           |
|                                            | [Criterion for structural outlyingness](#topic-criterion-for-structural-outlyingness-ba)                                                                                                                               | BA           |
|                                            | [Multivariate Functional Outlier Visualization and Detection](#topic-multivariate-functional-outlier-visualization-and-detection-ba)                                                                                   | BA           |

# Topic Area: Improving `tidyfun` and related packages

[`tidyfun`](https://tidyfun.github.io/tidyfun/) is an `R` package for
functional data analysis currently under development. Some of the issues
tracked on Github for this and its underlying infrastructure package
[`tf`](https://github.com/tidyfun/tf) could also be good topics for
theses: see [here](https://github.com/tidyfun/tf/issues) or
[here](https://github.com/tidyfun/tidyfun/issues).

### Topic: Implementing and comparing functional principal component-based representations for functional data (BA/MA)

Functional data $x_i(t)$ can be represented very efficiently in terms of
their eigenfunctions (*functional principal components*: FPCs), but this
requires estimating their auto-covariance function
$\text{Cov}(x_i(t), x_i(t'))$ from potentially noisy and/or partially
missing data. The functional data literature contains a multitude of
proposals on how to do so (E.g. [Shang
(2014)](https://link.springer.com/article/10.1007/s10182-013-0213-1)
provides a slightly out-of-date review of background and basic
approaches.).  
For your thesis, you will describe the most important algorithms,
(re-)implement some of them for use in `tf` (or: write glue code to
integrate existing implementations into `tf`), and compare their
performance in an extensive benchmark study on real and synthetic data
sets.

The topic is suitable for a wide range of programming skills and
scientific ambitions. If both are high, this topic can even be extended
to something that could result in a publication, especially if extended
to FPC representations for non-Gaussian data like [Dey et al.,
2024](https://doi.org/10.1002/sim.10240), or to NN-based covariance
estimators like [Sarkar et al.,
2022](https://doi.org/10.1111/rssb.12551).

### Topic: Fast covariance estimation via the TReK algorithm (MA)

Estimating the auto-covariance function $\text{Cov}(x_i(t), x_i(t'))$
from noisy and/or sparse functional data is often the main computational
bottleneck for FPCA. The TReK (Tensorized-and-Restricted Krylov)
algorithm [(Yun & Panaretos, 2025)](https://arxiv.org/abs/2501.08265) is
a recent approach that aims to be both fast and memory-efficient for
sparse designs.

In this thesis, you would:

- summarize the core idea of the TReK algorithm and its assumptions
- implement TReK-style covariance estimation for `tf` objects (with
  careful numerical tests)

Extensions could include multivariate functional data, adaptive
tuning/bandwidth selection, and/or more extensive investigations of
robustness to sampling designs.

### Topic: Markov-regularized covariance estimation for functional data (MA)

Estimating covariance functions is a central bottleneck in functional
data analysis, especially for prediction, kriging, FPCA, and regression
methods that require stable inversion of the covariance operator. A
recent proposal by [Naepels & Panaretos
(2026)](https://arxiv.org/abs/2604.18229) replaces classical smoothness
assumptions by a Markov constraint on the functional covariance
structure: for Gaussian processes, Markovianity induces a
low-dimensional shape constraint on the covariance kernel and
corresponds, on finite grids, to a tridiagonal precision matrix. In this
thesis, you would summarize the Markov-transform estimator and its
assumptions, implement it for regular and irregular `tf` objects, and
benchmark it against empirical, smoothed, and FPCA/PACE-style covariance
estimators. A central question would be whether Markov-regularized
covariance estimation is useful beyond exactly Markov processes,
especially for inverse-covariance-driven tasks such as kriging, curve
completion, and prediction from sparse observations. A natural extension
would be to develop shrinkage estimators interpolating between a
conventional covariance estimator and its Markov projection, allowing a
data-adaptive bias–variance tradeoff under model misspecification. The
thesis would combine theory, careful `R` implementation, and simulation
studies varying sampling density, noise level, degree of Markov
misspecification, and downstream task performance.

### Topic: Smooth-and-sparse multivariate FPCA via functional SVD (BA/MA)

Multivariate functional PCA ([Happ & Greven,
2018](https://doi.org/10.1080/01621459.2016.1273115)) summarizes several
curves per subject by a few shared components and one score per subject
and component. [Zhao et al. (2026)](https://arxiv.org/abs/2609.14815)
estimate these components with a penalized SVD and add a new twist: a
sparsity penalty that sets the *scores* of some subjects exactly to
zero, so that each component describes only the subjects it is relevant
for. The method is available in the CRAN package
[`ReMFPCA`](https://cran.r-project.org/package=ReMFPCA).

For your thesis, you would:

- summarize the method and how it relates to standard (smoothed) MFPCA
- make `ReMFPCA` usable with `tf`/`tidyfun` objects and validate the
  interface
- test the method in settings the original paper does not cover, in
  particular when there is no subject group structure for the sparsity
  to find
- apply it to a real multivariate functional dataset

An MA thesis would also address open methodological questions, such as
how the two penalties should be tuned jointly and how to handle
incompletely observed curves.

Full literature and design details are available on request.

### Topic: Fast and fair simultaneous confidence bands for functional means in `tf` (BA/MA)

Simultaneous confidence bands for a mean function are a basic tool in
functional data analysis, and `tf` does not have them yet. Two
properties matter most in practice. A band should be *fair*: its
false-positive rate should be spread evenly along the domain, not used
up in one rough region. And it should stay valid for *rough* curves
observed on fine grids, where many classical methods become very
conservative. [Liebl & Reimherr
(2023)](https://doi.org/10.1093/jrsssb/qkad026) obtain fast and fair
bands from Kac–Rice crossing formulas (R package
[`ffscb`](https://github.com/lidom/ffscb)). Their method assumes a
functional central limit theorem and smooth error processes. [Bastian
(2026)](https://arxiv.org/abs/2612.14908) drops both assumptions and
proposes two grid-based alternatives:

- *discrete crossings*: the critical values for each sub-interval come
  from a union bound over threshold crossings between neighbouring grid
  points. Only the correlations between neighbouring grid points are
  needed: no resampling, no full covariance and no derivatives. This
  makes it extremely fast and usable for fragmentary curves.
- a *regional multiplier bootstrap*: it uses the full correlation
  structure and keeps parametric width even when the curves are rough,
  for example fractional Brownian motion. Crossing-based bands, both the
  discrete version and the Kac–Rice version, become steadily more
  conservative as the grid is refined in this case.

The paper’s evidence for these claims is a single simulation study and
an unrefereed preprint, so an independent implementation and evaluation
is valuable in its own right.

For your thesis, you would:

- summarize the notion of fairness, the two constructions, and how they
  relate to the Kac–Rice bands of Liebl & Reimherr
- implement discrete-crossing and multiplier-bootstrap bands (and
  possibly the width-optimized variant) for `tfd` objects. This includes
  an interface for user-specified partitions and the corresponding
  `tidyfun` plotting methods.
- compare them against competitors such as `ffscb`, the bands of [Degras
  (2011)](https://doi.org/10.5705/ss.2009.207) and [Cao et
  al. (2012)](https://doi.org/10.1080/10485252.2011.638071)
  (cf. [`SCBmeanfd`](https://cran.r-project.org/package=SCBmeanfd)), a
  nonparametric sup-$t$ bootstrap, Bonferroni-adjusted and pointwise
  intervals
- first replicate the paper’s simulation study and then extend it. The
  study should report global and region-wise coverage, mean width and
  runtime, and vary curve roughness, tail heaviness, sample size, grid
  size, grid irregularity and the number of sub-intervals.
- apply the bands to at least one real dataset

A BA thesis would focus on a clean, tested implementation and the
replication. An MA thesis would go further. It could handle irregular or
fragmentary observation (where the crossing method should shine but
needs neighbour correlations estimated from incomplete pairs),
pre-smoothed curves on top of the raw grid data, or bands for
differences of group means and for coefficient functions from `tf`-based
regression.

### Topic: Implementing and comparing quantile methods for functional data (BA/MA)

The functional data literature contains many possible definitions of
“function-valued quantiles”, e.g. [(Arribas-Gil & Romo,
2014)](https://arxiv.org/abs/1306.1718), [(Gijbels & Nagy,
2017)](https://projecteuclid.org/journals/statistical-science/volume-32/issue-4/On-a-General-Definition-of-Depth-for-Functional-Data/10.1214/17-STS625.full).
We would pick out some of the most relevant/interesting of these,
summarize the relevant theory behind them, implement them for use within
`tidyfun`, and perform a comparison based on real and/or synthetic data
sets.

A minimal BA thesis in this topic area could be re-implementing,
documenting and validating (most of) the methods in the
[`rainbow`](https://cran.r-project.org/web/packages/rainbow/index.html)
package integrated into / as an add-on package for `tf` & `tidyfun`.  
MA theses about this topic would go deeper into the theory of functional
data depths [(e.g. Nieto-Reyes & Battey,
2018)](https://www.sciencedirect.com/science/article/pii/S0047259X21000166))
and/or tackle additional complicating factors such as methods for
incompletely observed curves (e.g. [(Elías et al.,
2022)](https://www.mate.polimi.it/biblioteca/add/qmox/50-2022.pdf),
[(Elías et al., 2021)](https://arxiv.org/abs/2108.11050)).

### Topic: Optimal transport-based depths and quantiles for functional data (MA)

Optimal transport (OT) provides a principled way to define multivariate
depths, ranks, and quantiles, e.g. via Monge–Kantorovich depth and
OT-quantile functions [(Chernozhukov et al.,
2017)](https://doi.org/10.1214/16-AOS1450). For functional data, a key
practical question is how these ideas behave (and can be computed
efficiently) once curves are represented in finite-dimensional form
(common grids, basis coefficients, or FPCA scores).

In this thesis, you would:

- define a concrete representation strategy for `tf` objects (e.g. dense
  grid vectors and/or FPCA score vectors)
- implement OT-based depths/ranks and a small set of OT-based quantile
  curves for these representations
- develop an efficient computation strategy (e.g. entropic
  regularization / Sinkhorn iterations; sensible approximations for
  larger $n$)
- provide visualizations that make OT-quantiles and OT-depth rankings
  interpretable for functional data
- benchmark against classical functional depths/quantiles (stability of
  ranks, outlier detection performance, runtime scaling) on synthetic
  and real datasets

Stretch goals could include partial/irregular observation schemes and
links to OT regression (e.g. additive OT regression ideas).

### Topic: Robust elastic registration of functional data via low-rank SRSF criteria (MA)

Functional registration aims to separate amplitude from phase variation
by estimating smooth time-warping functions. Existing practical
approaches often either optimize fairly local matching criteria that can
over-register noisy wiggles, or rely on the full elastic SRSF/SRVF
machinery without exploiting the fact that the dominant shape variation
is often low-dimensional. A promising thesis topic is to develop and
study registration criteria that operate in the square-root slope /
velocity framework of [(Srivastava et al.,
2011)](https://doi.org/10.1109/TPAMI.2010.184) and [(Marron et al.,
2015)](https://doi.org/10.1214/15-STS524), but stabilize alignment by
targeting only the first one or few principal modes of SRSF variation,
in the spirit of joint amplitude-phase PCA ideas such as [(Tucker et
al., 2013)](https://doi.org/10.1016/j.csda.2012.12.001) and [(Lee &
Jung, 2017)](https://arxiv.org/abs/1603.01775). This could be especially
useful for noisy data, where low-rank criteria may reduce
over-registration by ignoring high-frequency noise directions. Recent
Bayesian work on noisy registration such as [(Tucker et al.,
2021)](https://doi.org/10.1016/j.csda.2021.107298) provides additional
background and possible benchmarks.

For this thesis, you would:

- formulate and justify one or more low-rank elastic registration
  criteria in SRSF space (e.g. alignment to the current mean SRSF, to
  PC1, or to the subspace spanned by the first $k$ PCs)
- implement these criteria in a performant and well-documented `R`
  workflow, ideally integrated with `tf` / `tidyfun`
- compare them to existing registration approaches such as
  `fda::register.fd`-style criteria and `fdasrvf` / `fdasrsf` elastic
  registration
- design simulation studies that vary noise level, phase variability,
  amplitude variability, and degree of local wiggliness in order to
  quantify over-registration, warp recovery, and downstream impact on
  FPCA or regression
- apply the best-performing methods to at least one real dataset and
  investigate whether the low-rank elastic criteria lead to more
  interpretable aligned curves and warping functions

This topic combines methodological work, careful software
implementation, and benchmarking. Depending on scope and results, it
could plausibly be developed into a publishable methods/software paper.

### Topic: Sobolev-regularized pairwise alignment of functional data (MA)

Functional registration is often easiest to formulate as a pairwise
alignment problem: find a smooth, strictly increasing warping function
that maps one curve onto another while avoiding pathological local
distortions. A recent proposal by [Wu
(2026)](https://arxiv.org/abs/2604.11990) uses a centered log-ratio
(CLR) representation of warping functions together with Sobolev
penalties on the centered log-derivative. This makes it possible to
optimize over unconstrained coefficients while still obtaining valid
monotone warps, and it avoids the numerical differentiation of noisy
curves required by derivative-based SRSF/SRVF approaches. The paper
studies several related objective functions, including standard $L^2$,
symmetric $L^2$, isometry-preserving, and Jacobian-weighted
formulations.

For this thesis, you would:

- summarize the CLR/Sobolev registration framework, its assumptions, and
  its relation to existing elastic registration methods
- implement the main pairwise alignment objectives in a clean,
  reproducible `R` workflow, ideally with interfaces for `tf` /
  `tidyfun` objects
- investigate numerical choices such as basis dimension, Sobolev penalty
  weights, optimization routines, and initialization strategies
- compare the method to existing registration approaches such as
  `fda::register.fd`-style criteria and `fdasrvf` / `fdasrsf` elastic
  registration
- design simulation studies that vary noise level, phase variability,
  amplitude variability, sampling grid, and local wiggliness in order to
  quantify warp recovery, over-registration, robustness, runtime, and
  downstream effects on FPCA or regression
- apply the best-performing variants to at least one real functional
  dataset and assess whether the estimated warps and registered curves
  are interpretable

The thesis can be shaped in two directions. A theory-oriented version
would focus on understanding the objective functions, the Sobolev
geometry of the warp representation, existence and consistency
arguments, and the limitations of finite-dimensional approximations. An
implementation- and benchmark-oriented version would focus on a stable
`R` implementation, careful empirical comparisons, tuning
recommendations, and reusable examples for the `tf` / `tidyfun`
ecosystem.

### Topic: Representation and computation for probability densities in Bayes space (BA, maybe MA)

The *Bayes Space* paradigm developed by v.d. Boogaart, Hron, Egozcue and
others (e.g. [v.d. Boogaart et
al. (2014)](https://onlinelibrary.wiley.com/doi/abs/10.1111/anzs.12074),
[Hron et al. (2016)](https://doi.org/10.1016/j.csda.2015.07.007))
represents probability densities (relative to a reference measure) as
elements of a vector space, with suitably defined addition
(“perturbation”) and scalar multiplication (“powering”). This enables
simple summary statistics (means etc) as well as methods such as PCA or
linear regression for probability-density-valued data – i.e. the unit of
observation is represented by an entire probability distribution, not a
single value, and the inferential goal is typically to understand how
other covariates are associated with changes in these distributions.
This has many interesting applications, for example see [Maier et
al. (2025a)](https://doi.org/10.1214/24-AOAS1979) for the distribution
of the woman’s share in a couple’s total labor income in East and West
Germany, or [Menafoglio et
al. (2021)](https://doi.org/10.1016/j.spasta.2021.100494) for an
application to groundwater chemistry.  
In practice, densities are usually mapped to ordinary square-integrable
functions via the centered log-ratio (clr) transformation;
clr-transformed densities integrate to zero. Spline bases that respect
this zero-integral constraint (*ZB-splines* or *compositional splines*)
exist for univariate densities, and [Škorňa et
al. (2026)](https://doi.org/10.1007/s10260-025-00830-z) extend them to
*bivariate* densities. A bivariate density can be split into an
independent part, the product of its two *geometric marginals* (the
Bayes-space analogue of marginal densities, which in general differ from
the usual marginals), and an *interactive part* that captures the
dependence between the two variables [(Hron et al.,
2023)](https://doi.org/10.1007/s00362-022-01359-z) – loosely similar to
the separation of marginals and copula. The spline basis of Škorňa et
al. respects this decomposition.  
A thesis on this topic would

- summarize the necessary theoretic background and literature
- implement functionality for `tf` and `tidyfun` that represents density
  data and performs arithmetic operations as well as basic statistics in
  Bayes space, including univariate ZB-splines. An MA thesis could add
  the bivariate compositional splines of [Škorňa et
  al. (2026)](https://doi.org/10.1007/s10260-025-00830-z) and their
  decomposition into geometric marginals and interactive part.
- apply this to an interesting real-world data set (or: replicate a
  published analysis in this context with the new implementation).

A natural follow-up to this topic is the regression topic
[Density-on-scalar regression with inference for density
data](#topic-density-on-scalar-regression-with-inference-for-density-data-ma)
below.

# Topic Area: Regression Models with/for functional data

### Topic: Robust hypothesis tests for `pffr()` under within-curve dependence (MA)

Recent work in this group put point-wise confidence intervals for
`pffr()` on solid footing: the model-based intervals `pffr()` reports by
default treat every evaluation point of a curve as independent,
understating uncertainty whenever curves are dependent within themselves
– the rule, not the exception, in functional data – and the problem gets
worse, not better, as the response grid is refined. A family of
cluster-robust sandwich covariances built on the penalized likelihood,
now shipped in `refund`, fixes the *interval*. It does nothing for
`pffr()`’s significance *tests*: the per-term test `summary.gam()`
reports is a quadratic form built from the very covariance block the
sandwich work replaces, so it should be too liberal under exactly the
same dependence structures that made the old intervals too narrow – an
effect nobody has measured yet.

For this thesis, you would:

- work out precisely how `mgcv`’s term-test statistic is constructed for
  `pffr()` fits (rank truncation, reference distribution, `p.type`
  choices)
- show why naively substituting the robust covariance into that
  statistic does not by itself restore correct calibration, and
  implement a Satterthwaite-type correction (as used for related tests
  in the `clubSandwich` package) adapted to the penalized setting
- implement a bootstrap-calibrated alternative building on this group’s
  existing refit-free cluster bootstrap, including a simultaneous-band
  exclusion test that also localizes *where* a functional term is
  significant, not just whether it is
- run a simulation study measuring empirical size and power of the
  default test against these robust alternatives, and illustrate the
  practical difference on a real dataset

Full literature and design details are available on request.

### Topic: Validating and extending `fastFMM::fui` (MA)

Fast univariate inference (FUI) [(Cui et al.,
2022)](https://doi.org/10.1080/10618600.2021.1950006) fits pointwise
mixed models for longitudinal functional responses, smooths the
coefficient estimates, and constructs analytic or bootstrap confidence
bands. The current
[`fastFMM`](https://cran.r-project.org/package=fastFMM) also supports
*concurrent* functional covariates: a predictor measured at response
coordinate $s$ acts on the response at the same $s$ [(Xin et al.,
2026)](https://elifesciences.org/reviewed-preprints/109428v1). [Verace,
McMahon & Cui (2026)](https://arxiv.org/abs/2605.00765) developed the
more general longitudinal function-on-function model with an integral
effect $\int W(u)\gamma(s,u)\,du$ and have already released its [ELFFR
implementation](https://github.com/leif-verace/ELFFR).

The thesis would **validate the current `fui` implementation and add an
uncertainty-aware second-stage smoother**:

- implement a penalized spline smoother that weights each raw pointwise
  coefficient estimate by the inverse of its estimated **variance**,
  with safeguards for unstable standard errors. Compare it with the
  current unweighted smoother under constant and varying pointwise
  precision;
- evaluate point estimates, pointwise intervals, and simultaneous bands
  from Gaussian analytic and subject-level bootstrap inference under
  varying numbers of subjects and visits, coefficient shapes,
  within-curve dependence, and response-grid resolution. Analytic
  covariance must be propagated through the weighted smoother; bootstrap
  replicates must re-estimate the weights;
- study computation time and memory use, with a matched `refund::pffr`
  comparison on a manageable subset of settings;
- audit how `fui` uses response-grid coordinates: the [current
  manual](https://stat.ethz.ch/CRAN/web/packages/fastFMM/refman/fastFMM.html)
  supports supplied `argvals` for bootstrap inference but not for its
  analytic path. If time and the covariance calculations permit, extend
  that path to a **shared, non-equidistant grid**;
- document the results in a reproducible simulation study and one
  real-data application.

Different observation grids for individual subjects would require
additional modelling or preprocessing and are outside this core scope.
*Domain selection* also needs a precise target: zero intervals of a
scalar predictor’s coefficient curve $\beta(s)$ differ from zero regions
of a function-on-function coefficient surface $\gamma(s,u)$. Both have
existing methods, including [Wang et
al. (2023)](https://doi.org/10.1111/biom.13684) and [Bernardi, Canale &
Stefanucci (2023)](https://doi.org/10.1080/10618600.2022.2130926); it
would be a separate, more specialized extension rather than the starting
point of this thesis.

### Topic: Conformal prediction bands for functional responses with partial observation (MA)

Conformal prediction yields distribution-free prediction sets with
finite-sample coverage. Recent work extends conformal methods to
functional responses and partially observed curves (e.g. [Wang et al.,
2025](https://arxiv.org/abs/2502.15000)), but practical challenges
remain for partially observed / irregularly sampled curves.

For this thesis, you would:

- implement split conformal prediction bands for fully observed
  functional responses in a `tf`-compatible workflow (wrapping a simple
  point prediction method such as a functional regression fit)
- specify and justify suitable conformity scores for functional
  residuals (e.g. sup-norm on a grid vs integrated norms)
- develop and compare two strategies for partially observed responses:
  - impute-then-conformal (e.g. PACE-style completion before
    calibration)
  - observed-domain conformity scores (with appropriate normalization /
    weighting)
- evaluate coverage and efficiency (band width) in simulation under
  varying sampling designs (sparsity, dropout, irregular grids)
- demonstrate the method on at least one real longitudinal functional
  dataset

### Topic: Fast GEE-based inference for large longitudinal functional datasets (MA)

Generalized Estimating Equations (GEE) provide robust inference for
correlated/longitudinal data without full likelihood specification.
Recent work adapts GEE ideas to regression models with functional
responses, enabling scalable inference on large datasets.

For this thesis, you would:

- validate an existing fast GEE implementation for functional regression
  (e.g. `fastFGEE`) against `refund::pffr` on small and moderate
  benchmark datasets
- extend the implementation in one or two clearly scoped directions
  (e.g. add smooth nonlinear scalar effects; add historical effects)
- add missing user-facing tooling expected for model objects (`predict`,
  `resid`, `summary`, diagnostics)
- benchmark runtime and memory on a large dataset (e.g. German Mouse
  Clinic ABR curves) and document best practices

### Topic: Spatio-temporal regression for distribution-valued responses (MA)

In many monitoring problems the natural response at each site and time
is an entire *distribution*, e.g. all weekly pollutant readings at a
station in a given month. Representing each distribution by its quantile
function turns this into functional regression with a shape constraint:
quantile functions must be increasing. [Ghosal, Majumder & Sahoo
(2026)](https://arxiv.org/abs/2609.15961) propose a Bayesian model for
such responses observed at many sites and repeatedly over time
(*spatially-indexed longitudinal distributional outcome regression*,
SILDOR). They apply it to nitrate concentrations at 92 US monitoring
stations (public EPA CASTNet data).

For your thesis, you would:

- summarize regression for quantile-function responses and the SILDOR
  model
- build penalized-likelihood counterparts in `refund::pffr()`/`mgcv`
  (with and without spatial correlation) and compare them with the
  published SILDOR results and with simpler models
- study whether the uncertainty statements hold up when, realistically,
  errors of empirical quantile functions are correlated and much larger
  in the tails
- re-analyse the CASTNet data, including a version that keeps the
  year-to-year variation the paper averages away

Full literature and design details are available on request.

### Topic: Density-on-scalar regression with inference for density data (MA)

*Density-on-scalar regression* models how an entire probability density
(e.g. the income distribution in a region and year) changes with scalar
covariates. Formulating the model in a Bayes Hilbert space guarantees
that fitted and predicted densities are always valid densities, and
covariate effects become interpretable as multiplicative
(odds-ratio-type) changes of the density. Two recent approaches by Sonja
Greven’s group:

- [Maier et al. (2025a)](https://doi.org/10.1214/24-AOAS1979) fit
  additive models of this kind to *density data*, i.e. when each
  observation is an (estimated) density, by gradient boosting. This
  allows many flexible effects and variable selection, but no formal
  inference.
- [Maier et al. (2025b, preprint)](https://arxiv.org/abs/2510.14502)
  instead start from the *individual observations* behind the densities
  (or binned counts of them) and fit the model by penalized maximum
  likelihood, with asymptotic theory and confidence regions. This is the
  more common setting in practice.

When only (pre-smoothed) densities are available, a simpler route is to
treat the clr-transformed densities as functional responses and fit them
by penalized least squares, i.e. with a Gaussian *working* likelihood on
the clr scale (see e.g. [Talská et al.,
2018](https://doi.org/10.1016/j.csda.2018.01.018)). Combined with the
mixed-model machinery of `mgcv` / `refund::pffr()`, this would give
automatic (REML) smoothing parameter selection and confidence intervals
for effects. However, no readily usable implementation of this
combination exists yet, and it is not clear how well its uncertainty
statements hold up.

For your thesis, you would:

- summarize Bayes Hilbert spaces, the clr transformation, and the model
  classes above
- implement a zero-integral-constrained (ZB-spline) smooth class for
  `mgcv` and use it for clr-transformed density responses in `mgcv` /
  `refund::pffr()`
- deal with the practical problems of density data: densities must be
  strictly positive on a bounded support for the clr transformation to
  work, and the estimation error of the observed densities depends on
  sample sizes and varies along the support
- check in simulations (where the densities themselves are estimated
  from samples) whether the resulting pointwise and simultaneous
  intervals achieve their nominal coverage, and compare with the
  approaches of Maier et al. (2025a, b) where feasible
- apply the method to a real density dataset

For an ambitious thesis, the model could be extended to *bivariate*
densities with the compositional splines of [Škorňa et
al. (2026)](https://doi.org/10.1007/s10260-025-00830-z), so that
covariate effects on the geometric marginals and on the dependence
structure (the interactive part) can be modelled and tested separately.

Ideally, this would build on or feed into the Bayes-space functionality
for `tf` / `tidyfun` described in the topic [Representation and
computation for probability densities in Bayes
space](#topic-representation-and-computation-for-probability-densities-in-bayes-space-ba-maybe-ma)
above.  
This topic would be coordinated with Sonja Greven’s group at HU Berlin.

# Topic Area: Network Functional Data

Network functional data arises when functional observations are
associated with nodes in a network (e.g. brain regions, geographic
locations, road segments, sensor networks). The goal in these topics is
to incorporate network structure into smoothing and/or representation of
functional observations.

### Topic: Network-constrained FPCA for functional data on graphs (MA)

Develop FPCA methods where latent representations are encouraged to vary
smoothly across the network. One concrete approach is to penalize
differences of subject-specific FPCA score vectors between neighboring
nodes via a graph Laplacian penalty (in addition to the usual smoothness
over the function domain).

A thesis on this topic would:

- specify a concrete model/estimator (what is penalized; how tuning is
  performed; what assumptions are made about repeated curves per node)
- implement the estimator for `tf` objects linked to a network
  (e.g. adjacency matrix or `igraph` object)
- provide a principled tuning strategy (CV or likelihood-style criteria)
- design simulation experiments that quantify recovery and robustness
  (graph structure; noise; sampling design)
- compare to baselines (standard FPCA + post-hoc network smoothing;
  independent fits per node) and apply to at least one real dataset

### Topic: Neighbourhood-based principal components for spatial functional data (BA/MA)

When every cell of a spatial grid carries a whole curve (annual
temperature cycles on an ocean grid, vegetation trajectories from
satellite images, …), ordinary FPCA ignores that neighbouring curves are
similar. [Pathmanathan et al. (2026)](https://arxiv.org/abs/2609.14986)
propose SFGDPC: each curve is reconstructed from a single latent value
at its own cell and at the neighbouring cells, and the size of the
neighbourhood is chosen from the data. It builds on the generalized
dynamic principal components of [Peña & Yohai
(2016)](https://doi.org/10.1080/01621459.2015.1072542). On its own
simulation design and on Indian Ocean temperature data it reconstructs
the data better than spectral spatial FPCA ([Kuenzer, Hörmann &
Kokoszka, 2021](https://doi.org/10.1080/01621459.2020.1732395)); on a
stationary benchmark the two are about equal for one component.

For your thesis, you would:

- summarize the method and its relation to spectral spatial FPCA
- implement it efficiently in `R` for `tf` objects
- design a *fair* comparison: the published comparisons measure how well
  each method fits the data it was estimated on, although the methods
  differ a lot in flexibility. You would add out-of-sample criteria and
  simple baselines.
- apply it to real gridded temperature data

An MA thesis would also extend the method to irregularly placed
locations or general graphs, and/or develop a better criterion for
choosing the neighbourhood size.

Full literature and design details are available on request.

### Topic: Network-weighted smoothing for functional data (BA/MA)

Implement smoothing/denoising operators that borrow strength across
network neighbors (e.g. via graph Laplacian penalties) when estimating
mean functions or individual curves.

Thesis goals could include:

- implement a network-regularized smoother for `tf` objects with a clear
  objective function
- develop cross-validation routines for tuning network and domain
  smoothness
- evaluate improvements in reconstruction error and downstream tasks
  (e.g. clustering/outlier detection) in simulation
- demonstrate the method on a real dataset with natural network
  structure

For BA theses, the focus would be on implementation, documentation, and
empirical evaluation.  
For MA theses, methodological extensions (e.g. directed/weighted graphs,
uncertainty quantification) could be included.

### Topic: Data structures for network functional data in `tidyfun` (BA)

Create the foundational data structures needed to represent and
manipulate network functional data within the `tidyfun` ecosystem.

A thesis on this topic would:

- design a `tf`-compatible way to link curves to network nodes (and
  store the network structure)
- implement basic verbs (subsetting by neighborhoods, aggregating over
  regions/communities, joins with node attributes)
- add visualization helpers (e.g. embedding/graph views linked to
  curves)
- write documentation and a vignette demonstrating a simple, end-to-end
  workflow

# Topic Area: Improving `manifun` (BA/MA)

[`manifun`](https://github.com/HerrMo/manifun) is a small, unpublished
`R` package for dimension reduction and embedding visualization
(primarily) for functional data. Possible tasks include implementing
suitable interfaces to `mlr3` and/or
[`tidyfun`](https://github.com/tidyfun/tidyfun). *Implementing AUMVC
framework* could be included in this topic area as well.

### Topic: Improved interactive visualization of functional data embeddings (MA)

The central goal of the project is to improve existing and implement new
embedding (i.e. dimension reduction) visualization approaches. Fairly
flexible, interactive versions of the kind of visualization shown below:
![](images/paste-B407D3ED.png) that includes e.g. tooltips/interactive
highlighting when hovering over specific data points, brushing for
selecting and highlighting specific embedding regions or curves, etc
have already been implemented in a previous MA thesis [(`EmbedIt`,
Jennert 2023)](https://jukaje.shinyapps.io/Embed_it2/).

Thesis goals could include:

- Re-implementing `EmbedIt` based on more performant software like D3.js
  or refactoring it for better responsiveness etc
- Adding interactive 3D visualizations
- Implementing a “grand tour” and other classic multivariate exploration
  tools (c.f. [`tourr`](https://ggobi.github.io/tourr/))
- Adding pre-processing and embedding steps to the existing app
- Writing up interesting case studies based on real world datasets
  (e.g. mouse brain stem audiograms, bodyweight fitness movement
  patterns, story arc data, …)

### Topic: Diagnostic tools for nonlinear dimension reduction of functional data (BA/MA)

Nonlinear dimension reduction methods (e.g. t-SNE/UMAP) can produce
visually compelling embeddings, but it is often unclear what aspects of
the data they preserve or distort. The `quollr` package and paper
[(Gamage et al., 2025)](https://arxiv.org/abs/2506.22051) provides
tour-based diagnostics for evaluating embeddings; integrating similar
ideas into `manifun` would make embedding workflows more transparent and
reproducible.

A thesis on this topic would:

- implement standard NLDR diagnostics (e.g. trustworthiness/continuity;
  neighborhood preservation) in a `manifun`-friendly form
- connect diagnostics to functional-data-relevant distances (e.g. L2
  distances between curves; derivative-based distances) and visualize
  how these relate to embedding distances
- add a small suite of diagnostic plots (static and, for MA theses,
  optionally tour-based / interactive)
- create 1–2 case studies on real functional datasets, showing how
  diagnostics guide method and hyperparameter choices

# Topic Area: (FDA) Outlier Detection

Beyond the methodological/theoretical topics below, we could develop
more applied thesis topics in this context together with external
partners that deal with large functional data sets such as the German
Mouse Clinic (e.g. [auditory brain stem response
curves](https://zenodo.org/records/5779876)) or with (partners of)
Prof. Christian Müller’s group at the Institute of Statistics.

### Topic: Implementing the AUMVC framework (MA)

The area-under-the-mass-volume-curve (AUMVC,
[pdf](https://arxiv.org/abs/1607.01152)) can be used to tune outlier
detection algorithms. Yet, a major caveat is that it relies on MC
simulations for approximating integrals and is thus not applicable to
high-dimensional settings. Combining it with dimension reduction and
manifold learning may allow to solve this issue.  
The goal of this project is to implement the AUMVC framework in
`manifun` and to conduct initial experiments. The central questions to
be answered are:

- How robust is the AUMVC approach to the ambient dimensionality of the
  data? This could be assessed by comparing results on image and
  functional data.
- A further question, which may be investigated: are there any distance
  measures for complex data such as images, which can be used to induce
  suitable bias for AUMVC to work on (embeddings of) such data?
- stretch goal: can AUMVC be adapted to sample only from the *relevant*
  space so it scales better to (nominally) high-dimensional data?
  e.g. by simulating data uniformly from the (convex hull) of the
  observed data or from lower dimensional (but: almost losslessly
  compressed) representations/embeddings of the data?

### Topic: Criterion for structural outlyingness (BA)

Multi-dimensional scaling (MDS) can be used to represent the outlier
structure of functional datasets
([pdf](https://arxiv.org/abs/2109.06849)). However, MDS embeddings
represent the entire data structure (… *hopefully*, at least), not
*just* structural outlyingness. Since MDS embedding dimensions are
sorted by decreasing amount of “explained structure”, this might lead to
components of structural outlyingness being represented only in “late”
embedding dimensions in datasets with few outliers and complex
structured variation of high rank.  
You would develop and evaluate a procedure for identifying embedding
dimensions (or 2D-subspaces of such embeddings) in which structural
outlyingness is reflected, i.e. the goal is to find relevant
(combinations of) embedding dimensions for outlier
visualization/detection (and, possibly, for tuning AUMVC if embeddings
are too high-dimensional, see below). Possible approaches:

- use something like HiCS
  ([Link](https://ieeexplore.ieee.org/abstract/document/6228154); this
  is computationally heavy)
- run Local Outlier Factor (LOF) or similar methods on each 2D-subspace
  and pick the ones where upper-tail (!) dependencies with global LOF
  scores are maximal – “upper-tail” only because the strength of
  association between global LOF scores and corresponding subspace LOF
  scores for low/intermediate values is irrelevant for this issue.

### Topic: Multivariate Functional Outlier Visualization and Detection (BA)

Replicate the simulation study and application examples of [Aléman-Gomez
et al. (2021)](https://onlinelibrary.wiley.com/doi/pdf/10.1002/sim.9342)
based on a less arbitrary [geometrical-topological
approach](https://arxiv.org/pdf/2109.06849) and compare results.
