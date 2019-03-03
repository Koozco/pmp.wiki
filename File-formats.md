## File formats

1. [_.input_](#input)
2. [_.in_](#in)
3. [_.out_](#out)
4. [_.win_](#win)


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

## <a id="in"> _.in_

This type of file contains lists of the candidates and voters. It starts with a line:
```
m n
```

where _m_ is the number of the candidates, and _n_ is the number of the voters.

Following _m_ lines are descriptions of the candidates. Each line contains numbers describing the candidate's position and the text (for example a party that they belong to) associated with the candidate.

Next _n_ lines describe the voters, in the same manner as it is done with the candidates.


## <a id="out"> _.out_

This type of file contains lists of the candidates and the voters' preferences. It starts with a line:
```
m n
```

where _m_ is the number of the candidates, and _n_ is the number of the voters' preferences.

Following _m_ lines are descriptions of the candidates. Each line contains the number of the candidate, the numbers describing the candidate's position and the text (for example a party that they belong to) associated with the candidate.

Next _n_ lines describe the voters' preferences. Each line lists the IDs of the candidates from the most preferred one by the voter to the least preferred one. These preferences are then followed by the numbers describing the voter's position and the word associated with the voter.


## <a id="win"> _.win_

This type of file contains lists of the candidates, the voters' preferences and the winning committee. The _.win_ files contain all the information about the election. It starts with a line:
```
m n k
```

where _m_ is the number of candidates, _n_ is the number of the voters' preferences, and _k_ is the size of the winning committee.

Following _m_ lines are descriptions of the candidates. Each line contains the number of the candidate, the numbers describing the candidate's position and the text (for example a party that they belong to) associated with the candidate.

Next _n_ lines describe the voters' preferences. Each line lists the IDs of the candidates from the most preferred one by the voter to the least preferred one. These preferences are then followed by the numbers describing the voter's position and the word associated with the voter.

The last _k_ lines contain the information about the winning candidates. They are sorted by their scores. Each line starts with the ID of the candidate. It is followed by the numbers describing the candidate's position and the associated word.