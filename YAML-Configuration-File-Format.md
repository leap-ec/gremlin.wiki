# Gremlin YAML Configuration File Parameters
(Relevant for Gremlin version v0.5 (develop) onwards.)

Here we describe the YAML configuration file parameters. How to set up such configuration  files is described [here](Setting-Up-Configuration-Files.md).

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
   This is to accommodate resolving dependencies.  **This may be deprecated in 
  the future since such imports can be done in the `preamble` section more 
  flexibly.**
* `preamble` -- _optional_ free-form block of python code executed before anything else

    This allows for defining global variables and setting any other state.  Can be used an alternative to `imports` for importing modules.

    The original motivation for `preamble` was to allow for creating Dask 
  `clients` that could be later used for distributed, parallel fitness 
  evaluations.  However, now such clients are defined in `distributed.
  client`, but the `preamble` can be used to import needed modules, to 
  define variables, and define functions.
* `pipeline` -- define the sequence of LEAP pipeline operators to create offspring
    LEAP relies on a sequence of python functions, or [pipeline operators](https://leap-gmu.readthedocs.io/en/develop/concepts.html#operator-pipeline), to create offspring from a set of parents.  This section of the config file provides a list of these functions. However, these sequences will be different based on whether `bygen` or `async` run configurations are used, and which is described in more detail in their respective sections that follow.

```YAML
pop_size: 7
algorithm: bygen # or async for asynchronous steady-state EA
problem: problem.MYproblem()
representation: representation.MYRepresentation()
pop_file: pop.csv # where we will write out each generation in CSV format
preamble: |
    import probe # need to import our probe.py so that LEAP sees our probe pipeline operator
pipeline:
    - ops.tournament_selection
    - ops.clone
    - mutate_randint(expected_num_mutations=1, bounds=representation.MYRepresentation.genome_bounds)
    - ops.evaluate
    - probe.IndividualProbeCSV('inds.csv') # our own probe to see every single created offspring
    - ops.pool(size=${pop_size})
```

## Distributed fitness evaluation parameters

Gremlin uses's LEAP's distributed fitness evaluation capabilities provided 
by Dask, and there is a separate configuration section, `distributed`, for 
dictating how Dask is used. `distributed` has two sub-options:

* `client` -- This specifies the Dask Client you want to use by giving the 
  Client constructor call along with any arguments. **This is a mandatory 
  option if you want to use any of the distributed capabilities.**  This 
  also affords the opportunity to use a Dask Client subclass such as 
  [SSHCluster](https://docs.dask.org/en/stable/deploying-ssh.html#dask.
  distributed.SSHCluster) or [job queue](https://jobqueue.dask.org/en/latest/).
* `with_client`: _optional_ text block of python code intended to be executed 
  "with the client".  This allows for setting up Dask plugins and to do 
  things like wait for so many Dask workers to become available before 
  proceeding. (In the latter case, you might be on a large supercomputer 
  like Summit, and so may want to wait until so many workers are available 
  before beginning work.)
  * Note that the variable `client` will be assigned the Dask `Client` 
    object defined in `distributed.client`.
* `scheduler_file`: _optional_ Dask scheduler filename.  Actually,
  Gremlin doesn't directly look for this, but we recommend specifying the 
  scheduler file within `distributed` to reference in setting up your 
  `Client`, as shown below.

```YAML
distributed:
  with_client: |
    client.wait_for_workers(1)
    print('We have at least one workers, so proceeding.')
  client: Client(LocalCluster(n_workers=multiprocessing.cpu_count(),
                               threads_per_worker=1,
                               processes=True,
                               silence_logs=logger.level))
```

Here's another example showing how to use a scheduler file, which is how 
Dask has the scheduler and workers communicate.  That is, first you'd start 
a scheduler with a specified file, and then newly spun up Dask workers 
are pointed to that same file to find the scheduler to register for work.

```YAML
distributed:
  with_client: |
    client.wait_for_workers(1)
    print('We have at least one workers, so proceeding.')
  scheduler_file: scheduler.json
  client: Client(scheduler_file=${distributed.scheduler_file})
```

See [this](https://docs.dask.org/en/latest/deploying.html) for more information on how to set up a Dask cluster for 
distributed, parallel fitness evaluations.

## By-generation parameters

* `max_generation` -- maximum generations for which to run
* `k_elites` -- _optional_ variable dictating how many elites carry over from generation to generation

```yaml
bygen: # parameters that only make sense for a by-generation EA
    max_generations: 5
    k_elites: 2
```

## Asynchronous steady-state parameters

* `init_pop_size`: The size of the initial population to start the run
* `max_births`: What is the budget for creating individuals (includes `init_pop_size` as births)
* `ind_file`: _optional_ CSV file for writing individuals as they are evaluated
* `ind_file_probe`:  _optional_ functor or function for writing `ind_file`
* `count_nonviable`: _optional_ boolean that dictates whether non-viable 
  individuals are counted towards the birth budget specified in `max_births`;
  defaults to `False`


```yaml
async: # parameters for asynchronous steady-state EA
    init_pop_size: ${pop_size} # default to pop size, but can be set to the number of dask workers
    max_births: 100
    ind_file: inds.csv # optional file for writing individuals as they are evaluated
    ind_file_probe: probe.log_ind # optional functor or function for writing ind_file
```

## Example config files

### Example config file for by-generation EAs

```yaml
# Gremlin config file for MNIST example
#
# Usage:
#     $ gremlin.py config.yml
pop_size: 7
algorithm: bygen
bygen: # parameters that only make sense for a by-generation EA
  max_generations: 5
  k_elites: 2 # optional parameter for specifying the number (k) elites we keep per generation
problem: problem.MNISTProblem()
representation: representation.MNISTRepresentation()
pop_file: pop.csv # where we will write out each generation in CSV format
preamble: |
  import probe # need to import our probe.py so that LEAP sees our probe pipeline operator
pipeline:
  - ops.tournament_selection
  - ops.clone
  - mutate_randint(expected_num_mutations=1, bounds=representation.MNISTRepresentation.genome_bounds)
  - ops.evaluate
  - probe.IndividualProbeCSV('inds.csv') # our own probe to see every single created offspring
  - ops.pool(size=${pop_size})
```
The above config file sets up a Gremlin run for a by-generation EA, as denoted by the `algorithm: bygen`, for finding deficiencies in a model that recognizes handwritten digits from the MNIST dataset. `pop_size` dictates that there will be seven parents that generate seven offspring (because that's how a traditional genetic algorithm works -- i.e., N parents will generate N offspring).  Since this is a by-generational EA, the `bygen` section indicates that the run will go for five generations and that we will keep two of the best from generation to generation.  (If we do not keep any of the best, then we risk losing some of the best parents. That is, then the offspring would completely replace all the parents for the next generation, including possibly some of the best individuals that were parents.) A `MNISTProblem` object will be the LEAP `Problem` instance that will be used to evaluate individuals and to compare two arbitrary individuals.  A `Representation` is specified, which specifies the means for decoding individuals' genomes into problem-relevant values, how to initialize new individuals, and what LEAP `Individual` subclass to use, if any.  Each generation of individuals will be written in CSV format to `pop.csv`.  Since we use a probe to write out every individual to `inds.csv` we need to import the corresponding `probe` module, which we do in the `preamble`.

Finally, we specify a sequence of LEAP pipeline operators that use tournament selection to select parents, which are then cloned to make offspring, which are then mutated, evaluated, printed to `inds.csv` and then collected in a "sink" that's the same size as the number of parents.  I.e., `${pop_size}` substitutes the `pop_size` configuration parameter given earlier in the config file.

### By-generation EAs and Dask

By default the `bygen` mode will _serially_ evaluate fitnesses. However, you 
can make a few modifications to the above `bygen` configuration to use Dask 
for distributed, concurrent fitness evaluations.  First, you'll need to add 
a `distributed` YAML config that creates a `distributed.client`.  Gremlin 
will detect the client and will distribute the initial random population for 
concurrent fitness evaluation.  However, that then leaves how the 
_offspring_ are to be similarly evaluated in parallel; to do that the 
pipeline needs to be changed to use the `eval_pool()` pipeline operator to 
allow for that.  And since that, in turn, needs access to the local 
`parents` variable, that variable has been exposed to the user for use in 
that and similar pipeline operators.

The above example has been modified to show how this is done:

```yaml
distributed:
  # Create as many workers as there are local cores; specifying the client
  # means that Gremlin will at least take care of distributing the _initial
  # random population_.
  client: Client(LocalCluster(n_workers=multiprocessing.cpu_count(),
                               threads_per_worker=1,
                               processes=True,
                               silence_logs=logger.level))
pop_size: 7
algorithm: bygen
bygen: # parameters that only make sense for a by-generation EA
  max_generations: 5
  k_elites: 2 # optional parameter for specifying the number (k) elites we keep per generation
problem: problem.MNISTProblem()
representation: representation.MNISTRepresentation()
pop_file: pop.csv # where we will write out each generation in CSV format
pipeline:
  - ops.tournament_selection
  - ops.clone
  - mutate_randint(expected_num_mutations=1, bounds=representation.MNISTRepresentation.genome_bounds)
  - synchronous.eval_pool(client=client, size=len(parents))
```

We removed the `preamble` because the probe was no longer referenced in the 
pipeline.  And we had to remove that probe because it expected to get one at 
a time a fully evaluated individual, when that's no longer the case. 
Moreover, `eval_pool()` combines `evaluate()` and `pool()` into a single 
step.  That is, once it accumulates a number of offspring, it sends them to 
Dask for fitness evaluation en masse.  Once all the evaluated offspring have 
been gathered, it returns the results down the pipeline. 

### Example config file for ASEAs

```yaml
#
# Used for running MNIST example with an asynchronous steady-state EA
#
# gremlin.py config.yml async.yml
#
distributed:
  with_client: |
    client.wait_for_workers(1)
    print('We have at least one workers, so proceeding.')
  client: Client(LocalCluster(n_workers=multiprocessing.cpu_count(),
                               threads_per_worker=1,
                               processes=True,
                               silence_logs=logger.level))
algorithm: async
async: # parameters for asynchronous steady-state EA
  init_pop_size: ${pop_size} # default to pop size, but can be set to the number of dask workers
  max_births: 100
  ind_file: inds.csv # optional file for writing individuals as they are evaluated
  ind_file_probe: probe.log_ind # optional functor or function for writing ind_file
pipeline:
  - ops.random_selection # randomly select from pool of prospective parents
  - ops.clone
  - mutate_randint(expected_num_mutations=1, bounds=representation.MNISTRepresentation.genome_bounds)
  - ops.pool(size=1) # for ASEA needs to be one since we're asynchronous assigning a single offspring to a worker to be evaluated
```

This is an example config file for an asynchronous, steady-state EA that uses Dask to distribute parallel evaluations.  The comment suggests "stacking" this configuration on top of the previous config file, which means some of the parameters from the first config file will be "inherited", such as `pop_size`.  That is, by invoking `gremlin.py config.yml async.yml`, `async.yml` will be merged into the config systems found in `config.yml`.   This also means that some configurations, such as the `pipeline`, will be overwritten by this config file.

The biggest difference is that the `algorithm` is now set to `async`, which means we have to specify a corresponding `async` section.  There, we set the size of the initial population, but have it default to `pop_size`, which was set in `config.yml`.  We will run until 100 individuals have been created, including those found in the initial population.  We will capture all created individuals in `inds.csv`.  We also splice in a Dask call in `with_client` to wait until we have at least one registered Dask worker before proceeding.

The `pipeline` is very different from that for the by-generation algorithm.  Here the goal is to create a single offspring that will be used to be assigned to a Dask worker that finished evaluating an individual, and so is looking for work.  In this case, we randomly selected a parent from the pool of existing parents, clone it, apply mutation, and then use `pool` to "pull" to drive this offspring creation process. 

### Example config file for debugging

```yaml
# Gremlin config file for MNIST example
#
# config_debug.yml just overrides the pop_size, max_generations, and k_elites
#
# Essentially this is for running with a very small population just to step
# through the debugger, and also demonstrates how consecutive YAML config files
# override command-line predecessors.
#
# Usage:
#     $ gremlin.py config.yml config_debug.yml
pop_size: 1
bygen: # parameters that only make sense for a by-generation EA
  max_generations: 1
  k_elites: 0
```

This shows how one can temporarily "stack" another configuration file to facilitate debugging Gremlin runs.  In this case, `config_debug.yml` is intended to override some of the configuration parameters found in `config.yml` to generate one random parent that creates one offspring and then stops; this configuration is so small because we only need to override a handful of parameters while keeping all the original values found in `config.yml`.  This is good way to "pulse" one cycle of a by-generational EA to observe how individuals are randomly initialized, selected, and offspring created.
