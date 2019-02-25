## File formats

1. [_.input_](#input)


## <a id="input"> _.input_

This type of file specifies how the experiment should be conducted. It contains information about what election to generate, which rules to run, what the names of the files to save the results are, and what committee sizes to use.

To generate candidates, the file should contain two lines:
```
candidates
<generation method>
```

where instead of <generation method> the adequate method should be inserted. The first line indicates that the library should save the result to the candidates’ list. This could be repeated any number of times in the file - the library will generate new candidates and add them to the existing collection.

To generate voters, the file should contain two lines:
```
voters
<generation method>
```

where, similarly to candidates generation, instead of \<generation method> the adequate method should be inserted. The first line indicates that the library should save the result to the voters list.

To save the generated points to an .in file and to generate a preference-based election and save
it to _.out_ file, the _.input_ file should contain a line:
```
generate <filename>
```

where instead of the <filename> there should be the name of a file that should be created to save
these data in.

To choose the rule and the size of the winning committee, the file should contain a line:
```
<rule> <size> <filename>
```

where instead of the \<rule> there should be the name of a one of the available in the library rules
(it is important that the name is written correctly), instead of the \<size> an integer specifying
the size of the winning committee, and instead of the \<filename> there should be a name of the
file that the generated results will be saved in.