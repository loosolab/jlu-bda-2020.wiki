## What to keep in mind:

- Transcription factors have to be analysed together, analysing a single transcription factors will not work
- Analysis can be done using multiple factors, with additional comparisons
- Using known repressors or activators can be used as reference while analysing
# Interpreting the Data
After a successful run of the pipeline results have to be interpreted.

The results are displayed as plots and tables.

The plots show a distribution of multiple points out of CHIP-seq data for the Y-axis and ATAC-seq data for the X-axis.

- CHIP-seq data gives insight about the binding probability of a protein at a certain locus on the genome.
- ATAC-seq data gives insight into the state of the chromatin, wether it is condensed (not suitable for transcription) or uncondensed (suitable for transcription).

Assuming that, while binding on the DNA,  transcription factors are able to alter the state of the chromatin , Transcription could be regulated by such an process.

Regarding the interpretation, we are expecting 4 different possible results.

- high scores for CHIP-seq and ATAC-seq, could classify an activator.
- high scores for CHIP-seq and low scores for ATAC-seq, could classify an repressor.
- low scores regarding CHIP-seq and any ATAC-seq score, shows that the transcriptionfactor do not interact with the DNA.
- a mixture of the three cases described before.

The latter could tell us that the transcription factor has multiple activities, depending on the genomic locus.

![Possible result interpretation](https://user-images.githubusercontent.com/30217573/115009078-6796fd00-9e9b-11eb-8db1-c6930a570350.png)

**Fig. 1**: Visual representation of possible Results

---
The tabular based output, as mentioned in the analysis part, describes Gaussian distributions which rebuild the input distribution.

Values for ATAC and CHIP can be referred as ratio. Ratios around 1 could point towards activator activity. Low ratios could tell us it is an repressor and ratios greater 1, if there is no interaction. Multiple observations are shown by multiple lines in the table.

If latter is the case a weight gives us an insight about the impact of the component.
Covariances of the components and additional plots can be found in the results directory.
