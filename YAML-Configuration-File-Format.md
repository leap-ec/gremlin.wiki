(Relevant for Gremlin version v0.5 onwards.)

How `gremlin` runs is dictated by YAML configuration files, which contain run-time parameters that control how the program behaves.  For example, the evolutionary algorithm population sizes and the number of generations are specified in these files.  Moreover, [LEAP](https://github.com/AureumChaos/LEAP) related parameters are given in these config files, such as LEAP `Problem` and `Representation` classes as well as the sequence of LEAP pipeline operators for creating new individuals.

Here we describe the YAML configuration file format.

## General evolutionary algorithm parameters

* `pop_size` -- This dictates the EA population size.
* `algorithm` -- Whether to run by generation or asynchronously
    This parameter is either the string `bygen` or `async`.  If the former, then a standard by-generation approach is used.  If the latter, then an asynchronous steady-state EA is used.  Both of these have their own respective parameters, which are detailed later.
* `problem` -- What LEAP `Problem` sub-class to use.
    The user must supply a LEAP [`Problem`](https://leap-gmu.readthedocs.io/en/develop/problem.html) sub-class. This class determines what happens when an individual is evaluated and how individuals are compared.
* `representation` -- What LEAP `Representation` sub-class to use.
    Gremlin needs to know how to initialize [`Individuals`](https://leap-gmu.readthedocs.io/en/develop/individuals.html) and to decode their genomes into phenomes to pass to the given `Problem` during evaluation. Optionally, any new `Individual` sub-class will also need to be conveyed. [`Representation`](https://leap-gmu.readthedocs.io/en/develop/representation.html#representation-convenience-class) is a convenience wrapper class where  a LEAP [`Decoder`](https://leap-gmu.readthedocs.io/en/develop/decoders.html), `initializer`, and optionally a new `Individual` subclass are specified. 
* `pop_file` -- where to write out snapshots of the population in CSV format
    This would be per-generation with the `bygen` mode, or for every N evaluated individuals for `async`. 
* `imports` -- _optional_ list of modules to be imported
   This is to accommodate resolving dependencies.
* `preamble` -- _optional_ free-form block of python code executed before anything else

    This allows for defining global variables and setting any other state.  Can be used an alternative to `imports` for importing modules.

    The original motivation for `preamble` was to allow for creating Dask `clients` that could be later used for distributed, parallel fitness evaluations.
* `pipeline` -- define the sequence of LEAP pipeline operators to create offspring
    LEAP relies on a sequence of python functions, or [pipeline operators](https://leap-gmu.readthedocs.io/en/develop/concepts.html#operator-pipeline), to create offspring from a set of parents.  This section of the config file provides a list of these functions. However, these sequences will be different based on whether `bygen` or `async` run configurations are used, and which is described in more detail in their respective sections that follow.

## By-generation parameters

* `max_generation` -- maximum generations for which to run
* `k_elites` -- _optional_ variable dictating how many elites carry over from generation to generation

## Asynchronous steady-state parameters

* `init_pop_size`: The size of the initial population to start the run
* `max_births`: What is the budget for creating individuals (includes `init_pop_size` as births)
* `ind_file`: _optional_ CSV file for writing individuals as they are evaluated
* `ind_file_probe`:  _optional_ functor or function for writing `ind_file`
* `scheduler_file`: _optional_ Dask scheduler filename 
    If no dask scheduler file is specified, assume dask workers are per-core on localhost

## Stacking multiple config files

Gremlin uses [omegaconf](https://pypi.org/project/omegaconf/) to parse the YAML config files, which allows for merging multiple YAML config files.  For example: `gremlin.py default.yml debug.yml`  In this case, the config parameters in `debug.yml` will overwrite existing config parameters in `default.yml` or add new ones.  This is useful, say, when one wants to temporarily have runs that have an initial random population of a single individual that creates just one offspring to check that new offspring are created correctly; in that case, `debug.yml` would set the `init_pop_size` to one and the `max_births` to two (one for the single random initial parent and for the offspring it generates) if the `async` method was being used.

Another handy feature that OmegaConf provides is [substituting environment variable values](https://omegaconf.readthedocs.io/en/2.1_branch/custom_resolvers.html#oc-env) while parsing the YAML config files. For example, Gremlin runs may be controlled by a shell script that uses an environment variable, `SCHEDULER_FILE`, describing what dask scheduler file to use.  So the `async` section of a corresponding config file may look like this:

```yaml
async: # parameters for asynchronous steady-state EA
  init_pop_size: ${pop_size}
  max_births: 24
  ind_file: inds.csv # optional file for writing individuals as they are evaluated
  scheduler_file: ${oc.env:SCHEDULER_FILE}
```

So, the value for the environment variable `SCHEDULER_FILE` would be assigned to `async.scheduler_file`.
