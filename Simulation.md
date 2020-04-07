Once a model has defined its kinetics (a mathematical expression defined for each rule after `@` sign), it is possible to simulate the model.

## Stochastic Simulation
The  [stochastic simulation](https://en.wikipedia.org/wiki/Stochastic_simulation) run after entering the following command: 

`python simulation [MODEL.bcs] [OUTPUT.txt] 's' [RUNS] [TIME]`, where:
1. .bcs model
1. the output file
1. means you have chosen the stochastic 's' simulation
1. number of runs
1. max time

## Deterministic Simulation
The  [deterministic simulation](https://en.wikipedia.org/wiki/Deterministic_simulation) run after entering the following command: 

`python simulation [MODEL.bcs] [OUTPUT.txt] 'd' [RUNS] [TIME] [VOLUME]`, where:
1. .bcs model
1. the output file
1. means you have chosen the deterministic 'd' simulation
1. number of runs
1. max time
1. volume of the studied area