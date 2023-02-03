# Setting Up YAML Configuration Files 

How `gremlin` runs is dictated by YAML configuration files, which contain run-time parameters that control how the program behaves.  For example, the evolutionary algorithm (EA) population sizes and the number of generations are specified in these files.  Moreover, [LEAP](https://github.com/AureumChaos/LEAP) related parameters are given in these config files, such as LEAP `Problem` and `Representation` classes as well as the sequence of LEAP pipeline operators for creating new individuals.

Generally, Gremlin needs the following things in a config file:

* A LEAP [`Problem`](https://leap-gmu.readthedocs.io/en/develop/problem.html) sub-class
* A LEAP [`Representation`](https://leap-gmu.readthedocs.io/en/latest/representation.html) class
* Are you wanting a [by-generational evolutionary algorithm](https://leap-gmu.readthedocs.io/en/latest/leap_ec.html#leap_ec.algorithm.generational_ea), or an 
  [asynchronous, steady-state EA (ASEA)](https://leap-gmu.readthedocs.io/en/latest/distributed.html#asynchronous-fitness-evaluations)?
    * Depending on which algorithm you select, there will be associated mandatory config parameters, which we'll describe later
* Where are you going to write output?
* A sequence of LEAP [pipeline operators](https://leap-gmu.readthedocs.io/en/develop/concepts.html#operator-pipeline) for creating offspring
* Define population sizes
* Define a run budget, either by generations or births, depending on which algorithm is selected

There are also some ancillary or optional config file components:

* A block of python code for importing modules and defining functions and variables needed elsewhere
* If using the ASEA you can define a block of code to be executed with the Dask client.

All of the config file parameters are described [here](YAML-Configuration-File-Format).

## Stacking multiple config files

Gremlin uses [omegaconf](https://pypi.org/project/omegaconf/) to parse the 
YAML config files, which allows for merging multiple YAML config files.  For example: `gremlin.py default.yml debug.yml`  In this case, the config parameters in `debug.yml` will overwrite existing config parameters in `default.yml` or add new ones.  This is useful, say, when one wants to temporarily have runs that have an initial random population of a single individual that creates just one offspring to check that new offspring are created correctly. Here is an example `debug.yml`:

```yaml
pop_size: 1
bygen:
    max_generations: 1
    k_elites: 0
```

in that case, `debug.yml` would set the `pop_size` to one and the 
`max_generations` to two (one for the single random initial parent and for the 
offspring it generates) if the `bygen` method was being used.

## Using environment variables in config files

Another handy feature that OmegaConf provides is [substituting environment variable values](https://omegaconf.readthedocs.io/en/2.1_branch/custom_resolvers.html#oc-env) while parsing the YAML config files. For example, Gremlin runs may be controlled by a shell script that uses an environment variable, `SCHEDULER_FILE`, describing what dask scheduler file to use.  So the `async` section of a corresponding config file may look like this:

```yaml
async: # parameters for asynchronous steady-state EA
    init_pop_size: ${pop_size}
    max_births: 24
    ind_file: inds.csv # optional file for writing individuals as they are evaluated
    scheduler_file: ${oc.env:SCHEDULER_FILE}
```

So, the value for the environment variable `SCHEDULER_FILE` would be assigned to `async.scheduler_file`.
