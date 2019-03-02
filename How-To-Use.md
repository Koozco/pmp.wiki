## Contents

1. [Running a Single Experiment](#single-experiment)
2. [Running Series of Experiments](#series-experiments)
3. [Computing Election Winners](#computing-winners)
4. [Visualizing Elections](#visualizing)
5. [Extending the Package](#extending)
6. [Introspection](#introspection)
7. [Functions for Data Generation](#generating)

## <a id="single-experiment"> Running a Single Experiment

Running a single experiment can be done in two different ways - one is to use the
experiment.py script and the .input file, the other one is to write a script defining the
experiment on your own.

#### User Defined Configuration

There are a few steps required to configure and run an experiment.

First, an _ExperimentConfig_ object specifying an election should be created. The candidates and voters can be added using appropriate methods. 

Next step is to create an _Experiment_ object, passing the specified configuration object to the Experiment’s constructor method. Then, different options, such as, the election’s parameters and the committee size or the name of the file where the results will be stored, can be set.

To run an experiment, the `run()` method needs to be called. It is also possible to use the method’s
parameters to control the experiment more.

#### Using _.input_ file and the _experiment.py_ script

The _experiment.py_ program runs a single experiment based on the election configuration provided in the input file. This file needs to be in the [_.input_ format](https://github.com/Koozco/pmp/wiki/File-formats#input).

Program _experiment.py_ is invoked as follows:

```console
foo@bar:~$ python -m pmp.scripts.experiment < test.input
```

or if the user has a copy of the _experiment.py_ or is in its location, then it is also possible to use:

```console
foo@bar:~$ python experiment.py < test.input
```

where the _test.input_ is the file in the _.input_ format that specifies how the experiment should be conducted. The main outcomes of running the experiment are:
  - _.win_ files containing the sets of candidates and voters, and the winner set,
  - _.png_ files containing visualizations of the election results.


## <a id="series-experiments"> Running Series of Experiments

Using the library, it is possible to compute the results of a number of rules on a single election. It can be done similarly to running a single experiment (check the section _[Running a single experiment](#single-experiment)_). The user can choose between writing a script with experiment configuration on their own and using the _experiment.py_ script and creating an [_.input_](https://github.com/Koozco/pmp/wiki/File-formats#input) file.

#### User Defined Configuration

To run the experiment multiple times using a user-defined configuration script, the `run()` method needs to be called with proper parameters, such as _n_ that allows the user to specify how many times the election should be computed. To change the rule and the committee size of a currently used election, the user should use the `set_election()` method.

#### Using _.input_ file and the _experiment.py_ script

To run a series of experiments using the _experiment.py_ script, lines setting the rules and the committee size should be added. It is done by repeating the line describing these parameters. For each time the user wants to repeat computation, they need to add these lines.


## <a id="computing-winners"> Computing Election Winners

To compute the result of an election, the `find_committee()` method should be called on the appropriate rule object and have the committee size _k_, the profile, and optionally the method of computation that should be used. 

First step is to provide the lists of the preferences and of the candidates. Having the preferences and the candidates, a `Profile` object needs to be created. The last required object is the chosen rule object. After creating the rule object, the `find_committee()` needs to be called on it to compute the election's winners.

## <a id="visualizing"> Visualizing Elections

To visualize the results of an election, the `visualize()` function should be used. The user needs to provide the candidates, the voters, the winners, the name of a file where visualization will be generated, and the path to it.

If the user runs an experiment, it is also possible to visualize the results by calling `run()` method with `visualization` parameter set to ```True```. In case of running an experiment when using the _experiment.py_ file, the visualization is done automatically, but only if it can be done.

## <a id="extending"> Extending the Package

## <a id="introspection"> Introspection

## <a id="generating"> Functions for Data Generation

