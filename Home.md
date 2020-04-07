**eBSCgen** is a tool for maintenance and analysis of Biochemical Space Language (`BCSL`) models. `BCSL` is a rule-based language with focus on the human-readability and compactness of the description. 

The tool is designed as a command line tool, but a user-friendly front-end is provided by an instance of [Galaxy Platform](https://usegalaxy.org/). All supported functionality is [available online](http://pithya.ics.muni.cz/galaxy) (among other tools developed by [Sybila team](https://sybila.fi.muni.cz/)).

The model file is specified [here](Model-syntax). The editing of the model is enabled in a modified Ace editor with automatic syntax highlighting and syntax error messaging. This editor can be used directly in Galaxy platform.

The supported analysis methods for a `BCSL` model are the following:

* Transition System generator - explicit [transition system](Labelled-Transition-System) generating in means of `DTMC`, stored in a JSON file
* Reachability Analysis - reachability analysis from the initial state
* [Simulation](Simulation) - stochastic or deterministic simulation
* [Static analysis](Static-Analysis)
    * Non-reachability analysis
    * Rule redundancy elimination
    * Context based reduction
* [PCTL model checking](PCTL-Model-Checking)

The software supports interactive visualisation of the most of output files

* Simulation plot - visualisation of the `.csv` time series produced by simulation
* Transition system visualisation - generated transition system can be visualised with possible inspection of individual nodes and edges