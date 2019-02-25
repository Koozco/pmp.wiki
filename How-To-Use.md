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

### User Defined Configuration

There are a few steps required to configure and run an experiment.

First, an _ExperimentConfig_ object specifying an election should be created. The candidates and voters can be added using appropriate methods. 

Next step is to create an _Experiment_ object, passing the specified configuration object to the Experiment’s constructor method. Then, different options, such as, the election’s parameters and the committee size or the name of the file where the results will be stored, can be set.

To run an experiment, the `run()` method needs to be called. It is also possible to use the method’s
parameters to control the experiment more.

### Using _.input_ file and the _experiment.py_ script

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

## <a id="computing-winners"> Computing Election Winners

## <a id="visualizing"> Visualizing Elections

## <a id="extending"> Extending the Package

## <a id="introspection"> Introspection

## <a id="generating"> Functions for Data Generation

