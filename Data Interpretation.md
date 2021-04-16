## What to keep in mind:

- Transcriptionfactors have to be analysed together, analysing single transcriptionfactors will not work
- Analysation can be done using multiple factors, with additional comparing
- Using known repressors or activators while analysing can be used as reference
# Interpreting the Data
After a successful run of the pipeline results have to be interpreted.

There is a graphical output in form of plots and a output in tabular form. The plots showing a distribution of multiple points out of CHIP-seq data for the Y-axis and ATAC-seq data for the X-axis.
- CHIP-seq data gives and insight about the binding probability of an protein at a certain locus on the genome.
- ATAC-seq data gives and insight about the state of the chromatin, if it is condensed(not suitable for transcription) or uncondensed(suitable for transcription).

Assuming that transcriptionfactors are able to alter the state of the chromatin while binding on the DNA. Transcription could be regulated by such an process. Regarding the interpretation of the tools output, we are expecting 4 different results.

- High scores for CHIP-seq and ATAC-seq, could classify an activator.
- High scores for CHIP-seq and low scores for ATAC-seq, could classify an repressor.
- Low scores regarding CHIP-seq and any ATAC-seq score, shows that the transcriptionfactor do not interact with the DNA.
- A mixture of the three cases described before.

The latter could tell us that the transcriptionfactor has multiple activity’s, depending on the genomic locus.

![Possible result interpretation](https://user-images.githubusercontent.com/30217573/115009078-6796fd00-9e9b-11eb-8db1-c6930a570350.png)

**Fig. 1**: Visual representation of possible Results

---
The tabular based output, as mentioned in the Analyse part, describes gaussian distributions which rebuild the input distribution. Values for ATAC and CHIP can be referred as ratio. Ratios around 1 could point towards activator activity. Low ratios could tell us it is an repressor and ratios greater 1, if there is no interaction. Multiple observations are shown by multiple lines in the table. If latter is the case a weight gives us an insight about the impact of the component.
Covariances of the components and additional plots can be found in the results directory.
