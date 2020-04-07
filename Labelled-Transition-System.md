The Transition System is an [LTS](https://en.wikipedia.org/wiki/Transition_system) (Labelled transition system) generated from the BCSL model. The output file is JSON format, where there is a set of `nodes` (_states_), weighted `edges` (_transitions_), the `initial` state and a set of ordered agents called `'unique'`. 

The size of the LTS is defined by the number called `bound`. In case there is no bound definition or the bound is lower than the maximum value in the initial state, the default bound will be taken in the consideration (quantity of the most represented agent).

Each state (including the initial state) has the representation of a multiset with a unique ID. Edges contain pairs of IDs describing oriented edge (from and to) and evaluated probability.

This functionality has the following command: 
` python generate_state_space.py [MODEL.bcs] [OUTPUT.json] [BOUND]`, where
1. .bcs model
1. JSON file for storing generated state space
1. optional argument bound is an integer number, which represents the maximum number of each agent in any state

_Note:_ This feature does not inevitably require a formulated rates definition in the model.  