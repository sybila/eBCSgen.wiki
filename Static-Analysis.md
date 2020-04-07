### Static Non-reachability analysis
The non-reachability analysis decides whether the agent is _NOT_ reachable from the given initial state. This can be decided without the enumeration of the entire transition system of the model. An agent is non-reachable if for all agents on the right-hand side of any rule hold that they are not compatible with the given agent (except the trivial case when the agent is already present in the initial state).

This analysis has the following command:

`static_analysis.py [MODEL.bcs] "1" ["AGENT"]`, where:
1. the .bcs model file
1. the Agent we want to find out its non-reachability

The result is thrown as the output.

***

### Rule Redundancy Elimination

There might be redundant rules defined in a model. Redundant means that
semantically equal or more general rule already exists in the model. This
might be done for example by the inattention of modeller in combination
with a high level of abstraction the language uses. These rules do not cause
any semantic difference, but can possibly slow down dynamic and/or static
analysis, eventually undesirably affecting the results of the analysis.

This analysis has the following command:

`static_analysis.py [MODEL.bcs] "2" [OUTPUT.bcs]`, where:
1. the .bcs model file
1. the output file in the .bcs format, containing reduced model

***

### Context-Based Reduction
There might be cases when eliminating the context of the given BCSL model preserves some properties while making the analysis of the model simpler. This context elimination is enabled by changing all specified states of
agents to unspecified.

This analysis has the following command:

`static_analysis.py [MODEL.bcs] "3" [OUTPUT.bcs]`, where:
1. the .bcs model file
1. the output file in the .bcs format, with the changed model