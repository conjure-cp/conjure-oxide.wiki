
_Updated: Niklas Dewally, 01/10/2023_

# The Architecture in Brief

TODO: Image

# Crates inside this repository

This repository contains the code for Conjure Oxide as well as the code for
some of its dependencies and related works.

Currently, these are just Rust crates that provide low level bindings to
various solvers.

There should be a strict separation of concerns between each crate and Conjure 
Oxide. In particular, each crate in this project should be considered
a separate piece of work that could be independently published and used. Therefore: 
  * The crate should have its own complete documentation and examples.
  * The public API should be safe and make sense outside the context of
    Conjure Oxide. 

## Solver Crates

Each solver crate should have a API that matches the data structures
used by the solver itself.

Eventually, there will be a way to generically call solvers using common
functions and data structures. However, this is to be defined entirely in Conjure Oxide
and should not affect how the solver crates are written. See [Translating to a Solver](#translating-to-a-solver).

# Conjure Oxide 



## Translating To a Solver


# Improving this Article

- [ ] Add details about solution returning.
