This section describes the syntax of model files (the `.bcs` format). Every model file has to contain the following parts: a set of rules, definition of the initial state, declaration of parameters. The model is so-called [rule-based](https://en.wikipedia.org/wiki/Rule-based_modeling), i.e. there are rules operating over groups of objects and therefore there are multiple options how the rule can be used.

***

### `#! rules`
Contains the definitions of biochemical reactions. Each reaction has to start in a new line and has to be written according to BCSL syntax given by the following grammar:

* `rule` **::=** `side` **=>** `side` **@** `rate`
* `side` **::=** `side` **+** `c` `complex` **|** **∅** **|** `c` `complex`
* `complex` **::=** `sequence` **::** `compartment`
* `sequence` **::=** `agent` **|** `agent` **.** `sequence`
* `agent` **::=** `atomic` **|** `structure`
* `structure` **::=** `s_name`**()** **|** `s_name`**(** `composition` **)**
* `composition` **::=** `atomic` **|** `atomic` **,** `composition`
* `atomic` **::=** `a_name`**{** `state` **}** **|** `a_name`
* `rate` **::=** `f`/`f` **|** `f`
* `f` **::=** `c` **|** `param` **|** **[**`complex`**]** **|** `f` **+** `f` **|** `f` **×** `f` **|** `f`ᶜ

where `c` ∈ ℕ is a constant, `a_name` is an atomic name, `s_name` is a structure name, `compartment` is a compartment name, and `param` is a parameter name. We limit ourselves to only finite rules due to practical reasons.


***

### `#! inits`
This section represents the initial number of each agent. The form is: 

  `numeric_value agent`

The `numeric_value` can be either an integer or floating-point number, depending on the character of the model. The integer value represents the _number_ of agents and it is recommended when the _stochastic_ simulation [ref] will be applied. The real value, on the other hand, is relevant in the _deterministic_ simulation [ref] and represents the _concentration_ of the agent.

***

### `#! defs`
Definitions declare the values of the _parameters_ in rates. Each definition starts on a new line. They need to be formed as followed: 

  `parameter_name = parameter_value`
The `parameter_value` are arbitrary floating-point numbers.


***

Examples of such models are in `Examples` directory.