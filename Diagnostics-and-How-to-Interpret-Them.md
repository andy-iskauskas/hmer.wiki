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

Our first check on this plot is therefore whether any points are highlighted in red. One or two points highlighted in red is not necessarily a problem: recall that the emulator predictions can be thought of as arising from a generic unimodal distribution with expectation $\mathbb{E}[f(x)]$ and variance $\text{Var}[f(x)]$, so by Pukelsheim's $3\sigma$ rule we would expect $95\%$ of predictions to lie within $3\sigma$ of the truth[^1]. If we have a large number of validation points, we would not be surprised to see one or two points not within the bounds. We can see that this is the case for the first collection of emulators by omitting the `targets` argument from the function, thus removing the second stipulation for a point to be flagged. We can plot this for the first set of emulators.

![ValidationDiagNoTarget](https://github.com/andy-iskauskas/hmer/assets/14112279/b5a90514-3cee-4dcf-9b91-b149e8e3486a)

We first see that we only obtain two plots per emulator: this is because we cannot calculate implausibility in the absence of targets to compare against so the classification diagnostic is not run. In the example above, we can see that across the full space of output values each emulator has a handful of points whose predictions do not contain the simulator results. Perhaps we should be concerned about the number of flagged points in the final row: the first two emulators, however, are entirely acceptable.

[^1]: Remember that this is less stringent than the usual $3\sigma$ rule that arises from a normal distribution!