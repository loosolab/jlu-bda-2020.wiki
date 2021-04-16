## genrate_pickle.py

The script generate_pickle.py reads and processes all files within the created folder structure. The script is only executed when new data has been downloaded.

### Dependencies

- pickle
- os
- pandas
- collections

### How it works

##### ChIP-seq data

For the ChIP-seq data, one pickle file per biosource is created, in which the data is stored. The underlying data structure of the file is a nested dictionary.
The stored information includes the transcription factor, the respective chromosome and the name of the bigwig file belonging to the bed file. The innermost value consists of a list that stores the start value, end value and summit for each peak. The summit is either read or calculated depending on the format of the bed file. In case of calculation the midpoint between start and stop is set as summit.

##### ATAC-seq data

For the ATAC-seq data, a pickle file is also created for each biosource as well . This contains a dictionary, whose keys are the individual chromosomes. The respective value is defined as the largest bigwig file belonging to the chromosome.
