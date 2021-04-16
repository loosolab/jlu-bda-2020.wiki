# TF Analyzer

This wiki provides information about the internal structure of the tool as well as how to use and interpret it.

This page will give a rough overview of the tool, for specific sections more information is provided in the wikipages that will be linked.

* Quicklinks
    * [Interpreting the Data](#interpreting-the-data)
    * [Having Issues?](#having-issues)
* [How to use the tool](#how-to-use-the-tool)
    * [Setup and Usage](#setup-and-usage)
    * [Results](#results)
* [Internal Structure](#internal-structure)
    * [Data preparation](#data-preparation)
    * [Analysis and Presentation](#analysis-and-presentation)
### Interpreting the Data
If you want to know how to interpret the data please look at

### Having Issues?
If you are having issues it is best to look at [[Problems and Solutions|Problems and Solutions]]

## How to use the tool

### Setup and Usage
To setup the tool it first has to be downloaded from github. To do this you can either download the repository as a .zip or clone via:
`git clone https://github.com/loosolab/jlu-bda-2020.git`

Alternatively head over to [releases](https://github.com/loosolab/jlu-bda-2020/releases) to download the newest release.


To simplify the setup process a conda environment file is provided that can be used to install all needed dependencies. To learn how to set up conda please refer to their [website](https://docs.conda.io/projects/conda/en/latest/user-guide/install/).


After setting up the environment with:
`conda create env -f /path/to/environment.yml`

It has to be activated using:
`conda activate tf_analyzer`

Once the environment is activated the tool itself can be used with:
```
cd path/to/tool
python bin/tf_analyzer.py
```

A full list of possible arguments can be found at [[TF Analyzer|TF Analyzer]] or by using `python bin/tf_analyzer --help`.


To test that the tool works correctly the following example case can be used:
```
python bin/tf_analyzer.py -g hg19 -b kidney -t ar -c chr20
```
This command will download and analyze all data for transcription factor "AR", a known activator, sampled from chromosome 20 of the biosource "kidney".

### Results

The Tool starts a webserver at `localhost:4200`
The web application running lets you select the transcription factors from your last run that you want to look at. Three figures are currently available for each TF:

![ar_20_contour](https://user-images.githubusercontent.com/26332337/114243219-7f96ea00-998c-11eb-9de7-26adf0dc3483.png)

**Fig. 1**: AR Contour plot

3d Contour Plot: Displays the mean ATAC/DNase scores on the x-axis, the ChIP scores on the y-axis and the density of these values on the z-axis.

![ar_20_Scatter](https://user-images.githubusercontent.com/26332337/114243247-8aea1580-998c-11eb-80a6-bf1589a25f46.png)

**Fig. 2**: AR Scatter plot


Density Scatter Plot: Shows the mean ATAC/DNase scores on the x-axis and the ChIP scores on the y-axis. The histograms on both axes are showing the distribution of respective ATAC/ChIP scores. This plot also contains a heatmap, which shows the densities of the values used. (Zooming in may be required to see the details.)


The third output is a table containing the weights of the individual components of the analysis.


The results shown above are highly characteristic of a transcriptional activator due to a high degree of DNA accessibility and a high detection rate of DNA binding sites within the same genomic regions.

## Internal Structure

Internally the tool is split into two parts. The first part handles the preparation of the data and the second part the actual analysis. In the code this is reflected by the wrappers *tf_analyzer.py* and *generate_data.py*, with the former being the analysis and the latter being the data preparation.

### Data preparation

Data preparation is handled by *generate_data.py*. This wrapper called the subparts that are used to download, validate, merge, sort and normalize the files that are requested.
- [[Data Download|Deepblue download]] handles the finding and downloading of files from the [Deepblue Epigenomic Data Server](https://deepblue.mpi-inf.mpg.de/)
- [[File Validation|File Validation]] handles validation of the files, meaning prober filetypes, format and naming
- [[Merging|Forward Reverse Merging]] handles the merging of paired forward/reverse reads files
- [[Sorting|File Sorting]] handles sorting the files in the the proper folderstructure and ensuring no nonexisting files are still present in the linkage table
- [[Pickle Files|Generate Pickle Files]] handles the creation of pickle files, which contain information about the start, end and summit of peaks
- [[Normalization|Normalization]] handles normalizing the data downloaded so that the analysis can properly work

### Analysis and Presentation

Analysis and Presentation of the results is handled by *tf_analyzer.py*. This is also the entrypoint of the tool when used by the user, see [[TF Analyzer|TF Analyzer]]

- [[Analyse|Analyse]] handles analysation of ATAC-seq and CHIP-seq data, regarding transcriptionfactor(TF) activity
- [[Visualization|Visualization]] handles displaying the results to the user

### Pipline Flow

The internal structure of the pipline is shown in **Figure 3**. Data preparation is represented on the left side and analysis/visualization on the right side.

![Full Workflow](https://user-images.githubusercontent.com/30217573/115005235-2dc3f780-9e97-11eb-8429-85a39204c90e.png)

**Fig. 3**: Full internal flow of the pipeline
