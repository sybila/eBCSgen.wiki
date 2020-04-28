Probability Sampling is a tool dedicated for the sampling of computed
probability function of parameters as a result of Parameter Synthesis. A step by step
Galaxy tour showing how to use the tool can be found
[here](https://biodivine-vm.fi.muni.cz/galaxy/tours/TSG). The tool is available [here](https://github.com/sybila/RegionSampling).

## Input specification

  - **Storm results file**: Selected PCTL Parameter Synthesis result in
    `.storm.sample` format.

  - **Intervals**: An interval of allowed values have to be specified
    for each unknown parameter in the function, together forming
    parameter space to be sampled. Moreover, for each interval, it has
    to be specified how many samples should be taken.

## Output specification

The result of this tool is an `html` file containing a graphical output
of the sampling. The output is similar to [Parameter synthesis plot](Parameter-synthesis-plot),
but the legend of the visualisation is different – there is a scale
assigning a colour to probability values.

![](https://www.fi.muni.cz/~xtrojak/files/pics/sampling.png)

---

## Command line arguments

```
usage: run.py [-h] --storm_file STORM_FILE --output OUTPUT --params PARAMS

Region sampling

required arguments:
  --storm_file STORM_FILE
  --output OUTPUT
  --params PARAMS
```