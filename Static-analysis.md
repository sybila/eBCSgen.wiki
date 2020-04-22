Static analysis techniques are performed directly on the model syntax and are therefore extremely fast by definition.

## Input specification

  - **Model file**: Selected model in BCSL language (see for details).

  - **Choose static analysis method**:
    
      - **Static non-reachability**: This option computes
        non-reachability for the particular agent given in **Complex
        agent**.
    
      - **Rule redundancy elimination**: This option marks pairs of
        rules which might be redundant in the model.
    
      - **Context based reduction**: This option removes all states from
        all agents in the model, reducing context to a minimum. Rule
        with no sense (e.g. rules where left- and right-hand sides are
        equal) are removed.

## Output specification

The results of the tool depend on the particular method which was
chosen.

For Static non-reachability method, the output is textual a states
whether the agent of interest *cannot be reached* and *can possibly be
reached* in the model.

For Rule redundancy elimination method, the output is a `.bcs` model. In
the first case, just some comments are added to the file indicating
potential (if any) redundant rules.

For Context based reduction method, the output is a `.bcs` model. In the
output model, all states are absent, leaving only rules for complex
formation and dissociation, production, and degradation.