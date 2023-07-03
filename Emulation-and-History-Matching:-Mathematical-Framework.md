The information presented here gives a (brief) overview of the ideas behind emulation and history matching. Many more detailed papers exist for an interested reader, including its implementation in `hmer` [here](https://arxiv.org/abs/2209.05265).

## Emulation
Emulation is a tool to allow for complex, often slow to evaluate, models (which we often refer to as *simulators*) to be approximated by a faster surrogate. An emulator can explore the simulator output of parameter sets orders of magnitude faster than the simulator itself can, which allows for a more in-depth exploration of the space. Of course, one could express concern at the 'approximate' nature of the emulator, but fortunately the framework of emulation allows us to make predictions of the simulator output as well as quantify our uncertainty about that prediction.

Formally, let us suppose that a single output of a simulator is represented as $f(x)$, where $x$ is a vector of input parameters. Then we write an emulator for $f(x)$ in the schematic form

$$g(x) = \sum_{i=1}^{p}\beta_i h_i(x) + u(x).$$

Some explanation of these terms is helpful:
* $h_i(x)$ for $i=1,\dots,p$ are $p$ (known) basis functions of the inputs $x$: there is no real restriction on their form but we typically choose polynomial terms up to a determined order.
* $beta_i$ are the associated regression coefficients for the $h_i$, which we generally assume to be unknown. These terms, in conjunction with the basis functions, are interpreted as accounting for the 'global' response of the  simulator output to the input parameters.
* $u(x)$ is a [https://en.wikipedia.org/wiki/Stationary_process](weakly stationary second-order process) which accounts for local deviations away from the global behaviour. This is a random quantity whose distribution we may choose: for instance, by specifying it to be a zero-mean Gaussian process.

### Active Variables
It is often the case that, though the simulator has $N$ input parameters, only some subset $m\lt N$ contribute in a meaningful capacity to a given output. If this is true, then it makes sense to split the emulator structure further:

$$g(x) = \sum_{i=1}^{p}\beta_i h_i(x_A) + u(x_A) + w(x).$$

Here $x_A\subseteq x$ denotes the set of **active** variables for the output, and we have introduced an additional term , $w(x)$: this 'nugget' term accounts for any residual variation on the output due to the inactive variables.

### Prior Statements and (Bayes Linear) Updates
The description above is purely schematic, and we may (in principle) specify the structure of these pieces as we see fit. The quantities $\beta$, $u(x)$, and $w(x)$ are random quantities and we could, for instance, have strong beliefs about the distributions of these objects. In that case, having specified them we could use simulator data to update our prior beliefs using Bayes' theorem.

However, for complex models it is difficult to specify any information for these pieces, let alone make full distributional statements about them. The `hmer` package operates using the Bayes Linear framework, where we demand only **second-order** specifications: that is, expectations, variances, and covariances. This represents a much lower burden of specification. We can no longer use Bayes' theorem, but instead have the *Bayes linear update equations* given data $D$:

$$\mathbb{E}_D[g(x)] = \mathbb{E}[g(x)] + \text{Cov}[g(x), D]\text{Var}[D]^{-1}(D - \mathbb{E}[D]),$$

$$\text{Var}_D[g(x)] = \text{Var}[g(x)] - \text{Cov}[g(x), D]\text{Var}[D]^{-1}\text{Cov}[D, g(x)].$$

Given prior beliefs about expectations and variances, and a collection of runs from the simulator itself, we obtain updated predictions $\mathbb{E}_D[g(x)]$ at unseen points in parameter space as well as how uncertain we should be about those predictions, $\text{Var}_D[g(x)]$.

Making even these more simple specifications might still be difficult; the `hmer` package is designed to streamline the process of prior specification, as we will discuss later.

## History Matching
The idea behind using this framework is to find parts of parameter space which agree with observational data; originally the applications were on time-series data, whence the name 'history matching'. The subtlety is that we have uncertain predictions and therefore might not want to search explicitly for the 'best' point as determined by the emulator predictions. To circumvent this, history matching operates via complementarity by aiming to address the following question:

*Given observed data corresponding to a simulator output, what combinations of input parameters could give rise to an output consistent with this observation?*

This is different from searching for 'good' points; instead we only seek to rule out parameter sets if the output of the simulator at that point cannot be consistent with the observed data. This consistency requirement bears further discussion, and justifies the use of approximate emulators in determining suitability.

Consider a simulator $f(x)$, representing a real-life process $y$. No simulator is perfect; we would not expect the simulator to exactly replicate every facet of the real-world phenomenon, and so we might symbolically represent a relationship between $f(x)$ and $y$ as

$$y = f(x) + \epsilon,$$

where $\epsilon$ is some error term, referred to as the *model discrepancy*. Similarly, it is often the case that observations made of a real-life process are made with error - we may link observations $z$ to the real-life process via

$$z = y + e$$

where $e$ is the *observation error*. Then linking the simulator to the observations we wish to match to gives a schematic relation

$$z = f(x) + \epsilon + e.$$

Finally, since we have an emulator representing the simulator output, we may replace $f(x)$ with the emulator $g(x)$ in this relation. We therefore have more than one source of uncertainty in our calibration task, of which the emulator uncertainty is just one. To try to find acceptable matches to data, then, we should not simply search for a point with a 'good' prediction - instead, we should search for any points where the prediction is 'close enough' to our observation.

The notion of 'close enough' is codified in a measure referred to as an *implausibility* measure: for a point $x$ the corresponding implausibility is<sup>[1](#imp)</sup>

$$I^2(x) = \frac{(\mathbb{E}[g(x)] - z)^2}{\text{Var}[g(x)] + \text{Var}[\epsilon] + \text{Var}[e]}.$$

Considering the structure of this equation, we see that a high implausibility means that *even taking into account the various uncertainties*, the parameter set is unlikely to yield a good match to data. A low implausibility does not mean the point is 'good'; merely that given the uncertainties in the model, emulator, and observation, we cannot rule out the parameter set. Such a point is termed *non-implausible*. The implausibility can be low for two reasons: either the numerator is small, suggesting a prediction close to the observation, or because the denominator is large, suggesting a large amount of uncertainty at the parameter set. Both are informative, for different reasons: in the former case, these points could be considered 'good' and warrant further investigation; in the latter case, the parameter set is in a part of parameter space that is not very well explored and we would benefit from investigating its neighbourhood more closely.

## Waves of Emulation and History Matching
How, then, do we proceed? We can train emulators that predict at unseen points with varying levels of confidence; we can define an implausibility measure which characterises how unlikely a parameter set is to yield useful results. This does not directly correlate to finding good points. However, if we propose a collection of parameter sets using this measure, we can run the simulator on these points to verify their suitability; once done we have a collection of points in the region of interest. These can be used to train new, more accurate, emulators over the space of interest, whose uncertainty will be lower, and these in turn can rule out more space.

The process thus proceeds in iterations, or *waves* of training emulators and ruling out space. The formal algorithm is below.
1. Let $\chi_0$ be the initial domain of interest, and set $k=1$;
2. Generate an appropriate design over $\chi_{k-1}$;
3. Identify a collection of information outputs, $Q_k$, and obtain the corresponding simulator evaluations for these outputs at the design points;
4. Construct new, more accurate, emulators for outputs $Q_k$ over $\chi_{k-1}$;
5. Use the trained emulators to calculate implausibility across the entirety of $\chi_{k-1}$, discarding points with high implausibility to obtain a smaller non-implausible region, $\chi_k$.
6. If any stopping criteria have been met, continue to step 7. Otherwise, set $k=k+1$ and return to step 2.
7. Generate a large design for $\chi_k$, sampled appropriately.

By definition, $\chi_0 \supset \chi_1 \supset\dots\supset\chi_k$, so we iteratively remove bad parts of parameter space to arrive at the full space of acceptable matches to observation, given all the uncertainties in the system.

### Stopping Conditions
Step 6 refers to stopping conditions for the algorithm; the most common such conditions are detailed here.
- Emulator uncertainty is small: as the waves progress, the emulators on the space typically become more accurate and therefore their uncertainty reduces. Since $\text{Var}_D[g(x)]$ is the only non-fixed uncertainty in the denominator of the implausibility measure, if we reach a stage where the emulator uncertainty is highly subdominant to the other uncertainties in the system, then no further waves will be beneficial;
- Simulator evaluations are acceptable: as we propose points and run the simulator on them, we may notice that the output from the simulator is consistently close to the desired observations. If we wish to have a representative sample of points from the acceptable space of a certain size, and this is reached, then further waves may not be necessary. We should, however, ensure that the space has been adequately explored; a final step may be to resample the space before using them for inference or prediction;
- Computational resources have been exhausted: if we are operating to a limited timeframe, we may only have time for a fixed number of evaluations of the simulator. Techniques to maximise the information content of each simulator run notwithstanding, we may stop when we cannot perform Step 3 of the algorithm.

<a name="imp">1</a>: We have made some simplifying assumptions here: namely that the observation error and model discrepancy are zero-mean objects and are mutually uncorrelated among themselves and with the emulator uncertainty. The generalisation is straightforward.