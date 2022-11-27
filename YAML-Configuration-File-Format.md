How `gremlin` runs is dictated by YAML configuration files, which contain run-time parameters that control how the program behaves.  For example, the evolutionary algorithm population sizes and the number of generations are specified in these files.  Moreover, [LEAP](https://github.com/AureumChaos/LEAP) related parameters are given in these config files, such as LEAP `Problem` and `Representation` classes as well as the sequence of LEAP pipeline operators for creating new individuals.

Here we describe the YAML configuration file format.

## General evolutionary algorithm parameters

* `pop_size`
    This dictates the EA population size.
* `algorithm`
    This parameter is either the string `bygen` or `async`.  If the former, then a standard by-generation approach is used.  If the latter, then an asynchronous steady-state EA is used.  Both of these have their own respective parameters, which are detailed later.
* `problem`
* `representation`
* `pop_file`
* `imports`
* `preamble`
* `pipeline`

## By-generation parameters

## Asynchronous steady-state parameters

## Stacking multiple config files

