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
The extent to which points fail to pass diagnostics is also important. In the presence of flagged points, it may be worthwhile to re-run diagnostics considering $2\sigma$ or $4\sigma$ bounds to examine the overall accuracy of the emulator. In `validation_diagnostics`, this can be achieved by providing the additional argument `stdev = n`, where $n$ is the desired multiple of $\sigma$. We would expect roughly smooth decreases in the number of flagged points for increasing $n$; a sharp 'cliff' at a certain value may indicate similar problems in the regression surface to those detailed above.
#### Where are the points?
It can often be the case that 'corners' of the space cause problems for emulation, due to strange model behaviour at the edges of allowed parameter space. This is particularly prevalent in early waves, where the extreme behaviour in the parameter space has yet to be ruled out. A quick examination of the location of flagged points can be considered using the `validation_pairs` function, which provides pairs plots for the validation points coloured by diagnostics and implausibility.

![ValidationPairs](https://github.com/andy-iskauskas/hmer/assets/14112279/c0841143-a4f3-4aaa-afe9-a37b082a64ea)

We can see here that the worst-performing point seems to be near the boundary in all input parameters. If we expect this to arise due to extreme, unrealistic, simulator behaviour in this region, we may deem this acceptable. If, however, we anticipate that this region of space may prove informative in matching to our outputs, higher weight should be given to the point. An example of the latter behaviour is shown in the "Emulation Handbook" vignette in the package (`vignette("emulationhandbook", package = "hmer")`).
#### How many emulators?
Just because a point is flagged by one emulator does not immediately mean that it requires attention. A common case is that in which a single emulator fails to adequately represent the output at a single point, but the emulators for the other outputs can accurately represent their response at that point. We would not necessarily be as concerned in this case (notwithstanding any considerations above). An additional consideration is how the other emulators classify the point. If a flagged point is (presumably accurately) deemed to be implausible with respect to our other emulators, then the relatively poor performance by this emulator will have no impact on our inference: that point would be correctly ruled out anyway.

In the example plots we have given, the first set of emulators gives no cause for concern. Certainly, no points that matter are inadequately represented and, in the absence of targets, there is not enough of a systematic problem to consider making wholesale changes (we may slightly inflate the variance of the final one if we feel particularly conservative; see below). The second set demonstrates issues that may make us rethink our emulator structure: in particular, there are clear deviations away from predictions being independent of output magnitude; points that are flagged are clustering and have the same properties with respect to the simulator; and there are some large deviations away from the ideal.

### Modifying Emulators in Light of Diagnostics
If we have considered each of these factors and determine that we should make changes to our emulator structure, then we have a few options depending on the diagnostic results. The general options, used in the below, are as follows:

- Modify the hyperparameters of the correlation structure: `mult_sigma`, `set_sigma`, change correlation length $\theta$
- Train, test, combine, test again
- Check for high-leverage points in the validation set
- Perform a handful of additional simulator runs at key points to add to the training set
- Discard a pathological emulator

#### A few points 'not too far away'
If there are a couple of points that we care about enough to make changes whose predictions are close to being acceptable, we may simply inflate the prior emulator variance. This guards against overfitting by giving slightly more weight to the weakly stationary part of the emulator. This can be achieved simply by using the `em$set_sigma()` or `em$mult_sigma()` function for the problem emulator `em`. Of course, any inflation of the uncertainty reduces the inferential power of the emulator in question: it is seldom appropriate, therefore, to simply inflate until there are no red points in our plots.
#### A few points with structure
If we see that there is systematic behaviour in the outputs of the flagged points, we might concentrate on the regression surface. Perhaps an important term has been omitted or its regression coefficient not estimated correctly. One can examine the basis functions and coefficients used in the emulator using the print statement of the emulator, `print(em)` or simply `em`: if we believe that a particular missing term should have been included and has not, we may retrain this emulator stipulating that the term is included (see the `emulator_from_data` documentation for details on this). If we do not have any strong beliefs about which terms should be included, we might instead retrain the emulators using the same training set but **including the flagged points**; if the regression surface of the newly trained emulator contains more or fewer terms, or if their coefficients are very different, then this might indicate the deficiency. Remember that we would want to perform diagnostics on this new emulator and have reduced the size of the validation set; we may need to perform a handful of additional runs from the simulator to check diagnostics.
#### Many points, no structure
Depending on the scale of divergence from simulator results, it may be appropriate to simply inflate the uncertainty, accepting the concomitant loss of predictive power. If there are small clusters of points in input parameter space (as would be highlighted with `validation_pairs`, we may also consider changing the correlation length, $\theta$. A larger $\theta$ means that neighbouring training points have higher influence on predictions at unseen points: by reducing $\theta$ we would treat the points more independently and thus unseen points would have greater uncertainty attached to them. Reducing the correlation length reduces the predictive influence of our correlation structure compared to the global regression surface, so this should be done with caution: if we do not have confidence in our regression terms then this approach can be dangerous.
#### Many points, strong structure
This suggests that the regression surface has missed key aspects of the simulator output, and no amount of playing with the correlation structure is going to help. Given the comparative efficiency of training emulators from data, we may reshuffle the training and validation sets to see if the problem persists with a different partition of our simulator runs; however, this sort of situation is likely to persist. Again, we can try to retrain emulators, augmenting the training set with some/all of the validation points, and see how the regression surface changes; we might also look at the raw summary of the regression surface to see how suitable it is. A straightforward measure is the adjusted $R^2$ of the regression model, accessible using `summary(em$model)`: a low value of this (dependent on personal preference, but likely anything below $0.9$) would be suggestive of a poor regression surface.

In some situations (again, particularly at early waves) the simulator behaviour may be so volatile that no amount of tweaking the emulator structure or the training set is going to produce an acceptable emulator. In this case, we should not be afraid to ignore this output for this wave of emulation - the history matching framework means that introducing this output at later waves does not invalidate the inference. Typically, as the input parameter space is reduced, volatile simulator behaviour settles down and their outputs can be more reliably emulated. **It is better to leave out a misbehaving output and reintroduce it at a later stage than it is to produce a non-informative emulator for it.**

<a name="pukelsheim">1</a>: Remember that this is less stringent than the usual $3\sigma$ rule that arises from a normal distribution!