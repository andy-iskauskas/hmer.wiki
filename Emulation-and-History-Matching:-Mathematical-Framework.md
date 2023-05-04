*The information presented here gives a (brief) overview of the ideas behind emulation and history matching. Many more detailed papers exist for an interested reader: for example **Add some papers**.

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

$$g(x) = \sum_{i=1}^{p}\beta_i h_i(\mathbf{x_A}) + u(\mathbf{x_A}) + w(x).$$

Here $x_A\subseteq x$ denotes the set of **active** variables for the output, and we have introduced an additional term , $w(x)$: this 'nugget' term accounts for any residual variation on the output due to the inactive variables.