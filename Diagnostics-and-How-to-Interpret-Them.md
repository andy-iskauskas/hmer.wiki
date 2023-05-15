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