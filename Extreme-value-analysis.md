# Overview

Extreme value analysis typically begins by defining a set of extreme values using
either the Block Maxima or Peaks Over Threshold method.

**Block Maxima** extreme values are extracted by selecting a block size (typically 1 year),
then partitioning your time series data into equal consecutive blocks of this size
and taking the maximum value from each block.
This is the simpler / more common method.

**Peaks Over Threshold** extreme values are extracted by choosing a threshold and selecting values higher or lower
(depending on which extreme process is analysed) than the threshold value.
The selected values are then de-clustered by specifying a minimum distance between adjacent clusters (e.g. 2 days),
which means that the model assumes that clusters of exceedences separated by this distance or larger are independent.

Once you've got your set of extreme values,
the next step is to fit a statistical model to those data.
For Block Maxima extremes the **Generalised Extreme Value Distribution** (GEVD) family of continuous probability distributions is used,
whereas for Peaks Over Threshold it's the **Generalised Pareto Distribution** (GPD) family.
The fitting itself is performed using either **Maximum Likelihood Estimation** (MLE) or **Probability Weighted Moments** (PWM).

> **The GEV distribution**
>
> The GEV distribution unites the Gumbel,
> [Fréchet](https://en.wikipedia.org/wiki/Fr%C3%A9chet_distribution) and
> [Weibull](https://statisticsbyjim.com/probability/weibull-distribution/)
> distributions into a single family to allow a continuous range of possible shapes.
> These three distributions are also known as type I, II and III extreme value distributions.
> The GEV distribution is parameterized with a shape parameter, location parameter and scale parameter.
> The shape parameter gives an indication of which distribution was used
> (greater than 0 is Fréchet, less than 0 is Weibull and zero is Gumbel because it only has two parameters),
> the scale parameter indicates how spread out the distribution and
> the location gives an idea of the central tendency (i.e. close to where the mean/median is).

# Software

In terms of Python packages for performing extreme value analysis,
**xclim** has basic [frequency analysis](https://xclim.readthedocs.io/en/stable/notebooks/frequency_analysis.html)
functionality that scales to large arrays using xarray and dask.
It's presumably built upon the [scipy genextremes](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.genextreme.html) library.
What's missing from xclim is any functionality for assessing extreme value analysis,
such as goodness of fit metrics, confidence intervals,
[QQ-plots](https://en.wikipedia.org/wiki/Q%E2%80%93Q_plot) or
[PP-plots](https://en.wikipedia.org/wiki/P%E2%80%93P_plot).
Much of this is included with [pyextremes](https://georgebv.github.io/pyextremes/),
but it's really only setup to handle a single time series (as opposed to gridded data)
so it's necessary to extract a grid point of interest.

There are a bunch of other libraries that look either incomplete or no longer supported such as
[scikit-extremes](https://scikit-extremes.readthedocs.io/),
[evt](https://evt.readthedocs.io) and
[thresholdmodeling](https://github.com/iagolemos1/thresholdmodeling).
It doesn't appear the [extremes value functionality from NCL](https://www.ncl.ucar.edu/Document/Functions/extval.shtml)
has been implemented in geocat-comp.

# Evaluation
