## score.py

### Dependencies

- pickle
- pyBigWig
- os

### How it works

The score.py script reads the pickle files for the ATAC-seq and ChIP-seq data for the biosources provided by the user. 
The contained information is then filtered for the requested transcription factors and chromosomes. Afterwards, a score is calculated for each peak contained in the data. 
The size of the peaks to be considered is determined by the user via the parameter width. 
The scores for the analysis are defined as the means of all signal values within the selected range. 
The script returns a dictionary containing the selected biosources as keys. Each biosource is assigned a list as value, which contains the start and end positions of the selected peaks, as well as the calculated scores in these ranges.