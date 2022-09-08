# Overview

Extreme value analysis typically begins by defining a set of extreme values using
either the Block Maxima or Peaks Over Threshold method.

**Block Maxima** extreme values are extracted by selecting a block size (typically 1 year),
then partitioning your time series data into equal consecutive blocks of this size
and taking the maximum value from each block.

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


