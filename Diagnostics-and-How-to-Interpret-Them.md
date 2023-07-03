The `hmer` package allows for diagnostics to be performed on trained emulators before using them to propose new points. The value of diagnostics is two-fold:
- Ensuring that emulators pass diagnostics is crucial to ensure that the proposed points truly represent the full space of parameter sets: poorly trained emulators may miss parts of parameter space, resulting in non-robust inference or even the full parameter space being incorrectly ruled out;
- The ways in which emulators over- or under-estimate predicted quantities can give an insight into the space and the simulator itself, by highlighting aspects of the model which would not be clear from an ensemble of runs.

However, it is not necessarily clear what the best method is for dealing with emulators with poor diagnostic performance. Here, we detail some potential ways to analyse such emulators, as well as ways to modify them to ensure a robust result.

*Emulator diagnostics, and responding to them, is as much an art as a science. How we approach modifying emulators depends as much on the diagnostic results as it does our beliefs about the simulator they approximate. We try to highlight when certain methodologies are preferable to others, but use your own judgement about your model to make the final determination!*

## Example of diagnostics
The `validation_diagnostics` function typically returns three plots for each emulator. In what follows, we assume a 'validation' or 'hold-out' set is being used to test the emulators - however, many of the statements below also hold if we are instead using leave-one-out or k-fold cross validation.
- Comparison diagnostics: the emulator predictions (with uncertainty) plotted against simulator results. We would expect *most* of the emulator predictions to lie 'suitably close' to the simulator output.
- Classification diagnostics: we may compare the emulator implausibility to a 'simulator implausibility': key here is that we would not expect the emulators to rule out as implausible parameter sets that the simulator would not.
- Standardised errors: a more condensed measure of the emulators' performance, via a histogram of standardised errors. The ideal is that our standardised errors are not too large (suggesting overconfidence or poor regression performance) or small (suggesting underconfidence or an uninformative emulator).

The syntax for the function is `validation_diagnostics(emulators, targets = targets, validation = validation_set)`.

![DiagnosticExample](https://github.com/andy-iskauskas/hmer/assets/14112279/7d32f71f-2af7-443b-b041-009de31f6536)

The example above demonstrates these three diagnostics for emulators of three outputs of a given model. Generally, these diagnostics are colour-coded by suitability: in the case above, the proliferation of blue and absence of red tells us that the emulators are suitable for representing the outputs. Any individual points that would be flagged as potentially problematic are highlighted in red, as shown in the more worrying plots below.

![DiagnosticsPotentialProblems](https://github.com/andy-iskauskas/hmer/assets/14112279/3c30fdcd-19b1-4a92-b9c3-9634ffb2ecfd)

We will go through each of the plots in turn and highlight the main features.

## Comparison Diagnostics

This plot is comparing an emulator's expectation, $\mathbb{E}[f(x)]$, against the actual simulator value, $f(x)$, for each validation point $x$. Error bars correspond to the emulator's uncertainty, $\text{Var}[f(x)]$ at the given point. More specifically, the error bars are equivalent to $3\sigma$ bounds. Points highlighted in red correspond to parameter sets satisfying two properties:
- The emulator prediction is more than $3\sigma$ away from the actual simulator result: that is, the simulator prediction is not contained within the error bars;
- The simulator result is close enough to our target value for us to care about it: if an emulator prediction is more than $3\sigma$ away from the simulator result, but that result is a large distance away from the region of interest, it will not be flagged.

Our first check on this plot is therefore whether any points are highlighted in red. One or two points highlighted in red is not necessarily a problem: recall that the emulator predictions can be thought of as arising from a generic unimodal distribution with expectation $\mathbb{E}[f(x)]$ and variance $\text{Var}[f(x)]$, so by Pukelsheim's $3\sigma$ rule we would expect $95\%$ of predictions to lie within $3\sigma$ of the truth<sup>[1](#pukelsheim)</sup>. If we have a large number of validation points, we would not be surprised to see one or two points not within the bounds. We can see that this is the case for the first collection of emulators by omitting the `targets` argument from the function, thus removing the second stipulation for a point to be flagged. We can plot this for the first set of emulators.

![ValidationDiagNoTarget](https://github.com/andy-iskauskas/hmer/assets/14112279/b5a90514-3cee-4dcf-9b91-b149e8e3486a)

We first see that we only obtain two plots per emulator: this is because we cannot calculate implausibility in the absence of targets to compare against so the classification diagnostic is not run. In the example above, we can see that across the full space of output values each emulator has a handful of points whose predictions do not contain the simulator results. Perhaps we should be concerned about the number of flagged points in the final row: the first two emulators, however, are entirely acceptable.

### Examining Flagged Points in Comparison Diagnostics
There are a number of things to consider when looking at the comparison diagnostics, before we move to fixing the issues.
- How many points are being flagged?
- How far away from acceptable are the predictions?
- Where are the points in parameter space?
- For each point, how many emulators have them flagged?

Each of these is dealt with in turn.
#### How many points?
If there are only a handful of points, we may deem this acceptable as described above. The exception is if we see a cluster of points that have systematic behaviour: for example, a collection in the centre of the plot where all predictions are overestimates of the simulator output. This might suggest that the regression part of the emulator is not adequate for representing this part of output space.
#### How far away?
The extent to which points fail to pass diagnostics is also important. In the presence of flagged points, it may be worthwhile to re-run diagnostics considering $2\sigma$ or $4\sigma$ bounds to examine the overall accuracy of the emulator. In `validation_diagnostics`, this can be achieved by providing the additional argument `stdev = n`, where $n$ is the desired multiple of $\sigma$:
```{r}
validation_diagnostics(ems, targs, valid, stdev = 2)
```
We would expect roughly smooth decreases in the number of flagged points for increasing $n$; a sharp 'cliff' at a certain value may indicate similar problems in the regression surface to those detailed above.
#### Where are the points?
It can often be the case that 'corners' of the space cause problems for emulation, due to strange model behaviour at the edges of allowed parameter space. This is particularly prevalent in early waves, where the extreme behaviour in the parameter space has yet to be ruled out. A quick examination of the location of flagged points can be considered using the `validation_pairs` function, which provides pairs plots for the validation points coloured by diagnostics and implausibility.

```{r}
validation_pairs(ems, valid, targs)
```

![ValidationPairs](https://github.com/andy-iskauskas/hmer/assets/14112279/c0841143-a4f3-4aaa-afe9-a37b082a64ea)

We can see here that the worst-performing point seems to be near the boundary in all input parameters. If we expect this to arise due to extreme, unrealistic, simulator behaviour in this region, we may deem this acceptable. If, however, we anticipate that this region of space may prove informative in matching to our outputs, higher weight should be given to the point. We might choose to do additional simulator runs in the neighbourhood of this point to provide as additional training points, to ensure the behaviour is being captured. An example of the latter behaviour is shown in the "Emulation Handbook" vignette in the package (`vignette("emulationhandbook", package = "hmer")`).
#### How many emulators?
Just because a point is flagged by one emulator does not immediately mean that it requires attention. A common case is that in which a single emulator fails to adequately represent the output at a single point, but the emulators for the other outputs can accurately represent their response at that point. We would not necessarily be as concerned in this case (notwithstanding any considerations above). An additional consideration is how the other emulators classify the point. If a flagged point is (presumably accurately) deemed to be implausible with respect to our other emulators, then the relatively poor performance by this emulator will have no impact on our inference: that point would be correctly ruled out anyway. We might check the points' performance relative to the other emulators as follows:
```{r}
for (i in seq_along(ems)) {
  invalid_points <- validation_diagnostics(ems[[i]], targs, valid, which_diag = 'cd')
  if (!nrow(invalid_points) == 0) {
    pt_implausibilities <- nth_implausible(ems[-i], invalid_points, targs, nth = 1) # Could change this to nth = 2 for caution
    actually_invalid <- invalid_points[pt_implausibilities < 3,]
  }
  print(actually_invalid)
}
```
Of course, this code snippet does not deal with the situation where a point fails diagnostics on more than one emulator, but it would be possible to modify this code to accommodate that or one would check such points by hand.

In the example plots we have given, the first set of emulators gives no cause for concern. Certainly, no points that matter are inadequately represented and, in the absence of targets, there is not enough of a systematic problem to consider making wholesale changes (we may slightly inflate the variance of the final one if we feel particularly conservative; see below). The second set demonstrates issues that may make us rethink our emulator structure: in particular, there are clear deviations away from predictions being independent of output magnitude; points that are flagged are clustering and have the same properties with respect to the simulator; and there are some large deviations away from the ideal.

### Examining Flagged Points in Classification Diagnostics
Classification diagnostics has the most relevance when we consider proposing points: the results can be seen as a surrogate for how robust our next non-implausible region will be. In some senses, this can therefore be considered as the most important test of the emulators. There are a few aspects of flagged points to consider, and some have overlap with the comparison diagnostics considerations above. In the below, we will assume that both the emulator and simulator implausibility have a cutoff of $3$ (this would be the default case when a target is provided as a value and an uncertainty). Generally speaking, we would expect a rough correlation between emulator and simulator implausibilities: a line of points passing through the intersection of the two plotted lines. However, this stipulation is not as informative as it is in the comparison diagnostics: much depends on the structure of the uncertainties. What we should (at least initially) focus on is any misclassifications from the emulator, which will be highlighted in red.
#### How implausible are the points?
Suppose that we have a situation where the emulator implausibility for a point is just over $3$. Then, if the simulator implausibility is close to (but below) $3$, it may be that the emulator is slightly too overconfident in its predictions. If, however, the simulator implausibility is comfortably below $3$ this could be suggestive of a failing in the regression surface to represent that part of parameter space. The same consideration would be applicable if we have extremely high implausibility with respect to the emulator and simulator implausibility close to $3$ (as is seen in the second diagnostic plot). This can be investigated in the plots without any further code snippets.
#### Is the point non-implausible for other outputs?
If the point is to be deemed non-implausible with respect to $m$ outputs in our proposal stage, then it must be deemed non-implausible by $m-n$ emulators (where $n$ is the choice of $n$-th implausibility). If sufficiently many other emulators correctly rule this point out as implausible, then the misclassification for a single emulator is not a concern. A similar code block to that in "How many emulators?" above would allow us to test this.
#### Are the points clustered in any fashion?
Clusters of points with similarly unsatisfactory classification behaviour could indicate a similar problem as clustering points in the comparison diagnostics: namely, a region of parameter space not well handled by the emulator's regression surface. This could arise from a corner of the parameter space, which may represent extreme simulator behaviour, or the points could reside in the centre of the region, in which case we may consider them more carefully. In either case, we may check using the `validation_pairs` function.
#### What proportion of the space do we expect to rule out?
A converse problem comes from the aim of history matching. At each wave, we want to rule out parts of parameter space: therefore emulators that technically `pass' the classification diagnostic but only by virtue of having all emulator implausibilities less than $3$ are scarcely better than not including the emulator at all. This often arises due to underconfidence of the emulator, and would be backed up by large error bars in the comparison diagnostics: it may be worthwhile reducing the uncertainty, if possible, to produce an informative emulator.

Both the over- and under-confident emulators can be dealt with using the same procedure: modification of the base uncertainty $\sigma$. The `mult_sigma` option allows us to do this for a given emulator `em`.
```{r}
em <- em$mult_sigma(m)
```
where `m > 1` represents an increase in uncertainty (to handle overconfident emulators) and `m < 1` a decrease in uncertainty.

As in the comparison diagnostics, there is little of concern in the first set of plots. The second set, however, has some definite issues: some points have large emulator implausibility and minimal simulator implausibility, and there are suggestions of clusters in those flagged points.

### Interpreting Standardised Errors
These plots are slightly different, in that there is no point-flagging. Instead, the standardised errors aim to give an overview of the emulator's performance across the full set of validation points. The vague ideal is for our standardised errors to be unimodal, centred around $0$, and with extent neither too large nor too small<sup>[2](#notnormal)</sup>. The plots actually consist of two histograms, the latter overlaid in blue: this second histogram consists of the standardised errors for the subset of the validation points whose simulator prediction is close to the output of interest. This can give us a focus of investigation - for instance, if we have only one point whose standardised error is large but the simulator result at that point is close to our output value, this should carry more weight than a point expected to be far from the output.
#### What shape do we see?
In general, without recourse to any distributional assumptions, we would expect the plot to be unimodal, symmetric around $0$, and with small tails. Deviation from this structure should be considered carefully. A second mode occurring at the extrema of the plot could indicate issues in a particular part of parameter space; fatter tails could be an indication of overconfidence; any modal deviation from $0$ could suggest a systematic failing in the regression surface (i.e. over- or under-estimation of the output). If we do see significant skew, then `validation_pairs` may be used to check if it is due to a particular part of parameter space being misrepresented.
#### What is the overall extent of the errors?
Both overly small and overly large extent can be of concern, even if the shape is correct. A collection of standardised errors with large extent (beyond $3$, say) can be indicative of overconfident emulators; standardised errors which are consistently below $1.5$ or even $1$ suggests that the emulator uncertainty is too large for the output. The `mult_sigma` command can be used here.
#### Where are the points of interest?
The blue histogram should, in some senses, replicate the overall structure of the complete histogram (notwithstanding that there are likely fewer standard errors comprising it). A situation where the standardised errors across the space are acceptable but the collection of relevant points exhibits some skew away from that may be an indication that the emulator is sub-optimal in the region of interest.

### Modifying Emulators in Light of Diagnostics
If we have considered each of these factors and determine that we should make changes to our emulator structure, then we have a few options depending on the diagnostic results. The general options, used in the below, are as follows:

- Modify the hyperparameters of the correlation structure: `mult_sigma`, `set_sigma`, change correlation length $\theta$
- Train, test, combine, test again
- Check for high-leverage points in the validation set
- Perform a handful of additional simulator runs at key points to add to the training set
- Explore the neighbourhood of validation points
- Discard a pathological emulator

#### A few points 'not too far away'
If there are a couple of points that we care about enough to make changes whose predictions are close to being acceptable, we may simply inflate the prior emulator variance. This guards against overfitting by giving slightly more weight to the weakly stationary part of the emulator. This can be achieved simply by using the `em$set_sigma()` or `em$mult_sigma()` function for the problem emulator `em`. Of course, any inflation of the uncertainty reduces the inferential power of the emulator in question: it is seldom appropriate, therefore, to simply inflate until there are no red points in our plots.
#### A few points with structure
If we see that there is systematic behaviour in the outputs of the flagged points, we might concentrate on the regression surface. Perhaps an important term has been omitted or its regression coefficient not estimated correctly. One can examine the basis functions and coefficients used in the emulator using the print statement of the emulator, `print(em)` or simply `em`: if we believe that a particular missing term should have been included and has not, we may retrain this emulator stipulating that the term is included (see the `emulator_from_data` documentation for details on this). If we do not have any strong beliefs about which terms should be included, we might instead retrain the emulators using the same training set but **including the flagged points**; if the regression surface of the newly trained emulator contains more or fewer terms, or if their coefficients are very different, then this might indicate the deficiency. Remember that we would want to perform diagnostics on this new emulator and have reduced the size of the validation set; we may need to perform a handful of additional runs from the simulator to check diagnostics. An alternative is to instead propose additional points that are close to any flagged points: this has the advantage of addressing the issues in diagnostics while potentially providing more information about the structure. If a flagged point is close to a boundary of the parameter space, then we might include a point in the training set that interpolates between the flagged point and the boundary, to investigate whether the boundary behaviour is markedly different from that in the bulk.
#### Many points, no structure
Depending on the scale of divergence from simulator results, it may be appropriate to simply inflate the uncertainty, accepting the concomitant loss of predictive power. If there are small clusters of points in input parameter space (as would be highlighted with `validation_pairs`, we may also consider changing the correlation length, $\theta$. A larger $\theta$ means that neighbouring training points have higher influence on predictions at unseen points: by reducing $\theta$ we would treat the points more independently and thus unseen points would have greater uncertainty attached to them. Reducing the correlation length reduces the predictive influence of our correlation structure compared to the global regression surface, so this should be done with caution: if we do not have confidence in our regression terms then this approach can be dangerous.
#### Many points, strong structure
This suggests that the regression surface has missed key aspects of the simulator output, and no amount of playing with the correlation structure is going to help. Given the comparative efficiency of training emulators from data, we may reshuffle the training and validation sets to see if the problem persists with a different partition of our simulator runs; however, this sort of situation is likely to persist. Again, we can try to retrain emulators, augmenting the training set with some/all of the validation points, and see how the regression surface changes; we might also look at the raw summary of the regression surface to see how suitable it is. A straightforward measure is the adjusted $R^2$ of the regression model, accessible using `summary(em$model)`: a low value of this (dependent on personal preference, but likely anything below $0.9$) would be suggestive of a poor regression surface.

An alternative in this situation is to consider whether it is reasonable to expect the output to be representable by a collection of polynomial basis functions. Outputs with strong exponential behaviour over parameter space are unlikely to be well-approximated by an emulator, and we should not be surprised if the diagnostics are unsatisfactory: however, in such situations a transformation of the output may result in an easily-emulatable surface. In particular, if an output is naturally bounded (for example, a ratio of two model outputs will have hard bounds at $0$ and $1$) a `logit` transformation could result in an informative emulator.

### Discarding Emulators
In some situations (again, particularly at early waves) the simulator behaviour may be so volatile that no amount of tweaking the emulator structure or the training set is going to produce an acceptable emulator. In this case, we should not be afraid to ignore this output for this wave of emulation - the history matching framework means that introducing this output at later waves does not invalidate the inference. Typically, as the input parameter space is reduced, volatile simulator behaviour settles down and their outputs can be more reliably emulated. **It is better to leave out a misbehaving output and reintroduce it at a later stage than it is to produce a non-informative emulator for it.**

## Sample Diagnostic Workflow
Included is a collection of commands that may be used to modify emulators. Here, we assume a collection of emulators `ems`, the emulator in question `em_diag`, training points `train`, validation points `valid`, and output targets `targs`.

```{r}
problem_points <- validation_diagnostics(em_diag, targs, valid)
nrow(problem_points) # Check how many
validation_diagnostics(em_diag, targs, valid, stdev = 2) # Reduce the allowed error bars
nth_implausible(subset_emulators(ems, names(ems)[!names(ems) == em_diag$output_name]), problem_points, targs) # Check the implausibility w.r.t. remaining emulators
em_diag$implausibility(problem_points, targs[[em_diag$output_name]]) # Check this emulator implausibility
validation_pairs(ems, valid, targs) # Look at structure
sumamry(em_diag$model) # Check the model fit
em_diag <- em_diag$mult_sigma(1.2) # Increase sigma by 20%
em_diag <- em_diag$set_hyperparams(list(theta = 0.4)) # Reduce correlation length to 0.4
point_ranges <- em_diag$ranges
extra_points <- setNames(data.frame(t(apply(problem_points, 1, function(x)
 x + purrr::map_dbl(point_ranges, ~runif(1, .[[1]], .[[2]])/100)))),
names(point_ranges)) # Put points in neighbourhood of each flagged point
## We would put extra_points into the simulator to get extra_runs...
## The ... below would be any additional arguments to emulator_from_data. Not to be included verbatim!
new_em <- emulator_from_data(rbind(train, extra_points), c(em_diag$output_name), point_ranges, ...)
print(em_diag)
print(new_em) # Comparison of regression terms
ems[[em_diag$output_name]] <- new_em
## Alternatively, retrain all emulators
new_ems <- emulator_from_data(rbind(train, extra_points), names(targs), point_ranges, ...)
## Rerun validation diagnostics and repeat if necessary
## Transforming outputs - eg log transformation
trafo_data <- train
trafo_data[,em_diag$output_name] <- log(trafo_data[,em_diag$output_name])
log_em <- emulator_from_data(#etc etc
## Bad output at this wave: give up on it
ems <- subset_emulators(ems, names(ems)[!names(ems) == em_diag$output_name])
## Continue with history match
```

<a name="pukelsheim">1</a>: Remember that this is less stringent than the usual $3\sigma$ rule that arises from a normal distribution!

<a name="notnormal">2</a>: Again, the emulators are not based on a normal distribution so we should not hold too tightly to the idea that this should be a normally distributed collection of errors, and the stipulation, say, that $95\%$ of errors should lie within $[-2,2]$ is not appropriate. The vague concepts of shape and scale that would come from normality, however, are useful.