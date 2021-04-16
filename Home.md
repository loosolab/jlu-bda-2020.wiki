# TF Analyzer

This wiki provides information about the internal structure of the tool as well as how to use it.

This page will give a rough overview of the tool and its functions. For more specific information please refer to the corresponding wiki pages.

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
If you want to know how to interpret the data please look at [[Data Interpretation|Data Interpretation]]

### Having Issues?
If you are experiencing issues it is best to start with looking at [[Problems and Solutions|Problems and Solutions]]

## How to use the tool

### Setup and Usage
To setup the tool it first has to be downloaded from GitHub. To do this you can either download the repository as a Zip file or clone via:
`git clone https://github.com/loosolab/jlu-bda-2020.git`

Alternatively head over to [releases](https://github.com/loosolab/jlu-bda-2020/releases) to download the latest release.


To simplify the setup process a conda environment file is provided that can be used to install all needed dependencies. To learn how to set up conda please refer to their [website](https://docs.conda.io/projects/conda/en/latest/user-guide/install/).


After setting up the environment with `conda create env -f /path/to/environment.yml`

it has to be activated using `conda activate tf_analyzer`.

Once the environment is activated the tool can be started with the following commands:
```
cd path/to/tool
python bin/tf_analyzer.py
```

A full list of possible arguments can be found at [[TF Analyzer|TF Analyzer]] or by using `python bin/tf_analyzer --help`.


To ensure that the tool works correctly the following example should be tested:
```
python bin/tf_analyzer.py -g hg19 -b kidney -t ar -c chr20
```
This command will download and analyze all data for transcription factor "AR", a known activator, sampled from chromosome 20 of the biosource "kidney".

### Results

 By default the Tool starts a webserver at `localhost:4200`.

The web application lets you select which transcription factors from your last run to look at.

Three figures are currently available for each TF:


The 3d Contour Plot displays the mean ATAC/DNase scores on the x-axis, the ChIP scores on the y-axis and the density of these values on the z-axis.


![ar_20_contour](https://user-images.githubusercontent.com/26332337/114243219-7f96ea00-998c-11eb-9de7-26adf0dc3483.png)

**Fig. 1**: AR Contour plot

The Density Scatter Plot shows the mean ATAC/DNase scores on the x-axis and the ChIP scores on the y-axis. The histograms on both axes are showing the distribution of respective ATAC/ChIP scores. This plot also contains a heatmap, which shows the densities of the values used. (Zooming in may be required to see the details.)

![ar_20_Scatter](https://user-images.githubusercontent.com/26332337/114243247-8aea1580-998c-11eb-80a6-bf1589a25f46.png)

**Fig. 2**: AR Scatter plot





The third output is a table containing the weigh of the individual components of the analysis.

![Table](https://user-images.githubusercontent.com/30217573/115018126-0412cc80-9ea7-11eb-8ebc-af4dd985cda7.png)

**Fig. 3**: Table with means and weights of the individual components

The results shown above are highly characteristic of a transcriptional activator due to a high degree of DNA accessibility and a high detection rate of DNA binding sites within the same genomic regions.

## Internal Structure

Internally the tool is split into two parts. The first part handles the preparation of the data and the second part is responsible for the actual analysis and visualization. Looking at the code this is represented by the wrappers *tf_analyzer.py* and *generate_data.py*, with the former being the analysis and the latter being the data preparation.

### Data preparation

Data preparation is handled by *generate_data.py*. This wrapper calls the subcomponents that are used to download, validate, merge, sort and normalize the files that are requested.
- [[Data Download|Deepblue download]] handles discovery and download of files from the [Deepblue Epigenomic Data Server](https://deepblue.mpi-inf.mpg.de/)
- [[File Validation|File Validation]] handles validation of the files, meaning proper filetypes, format and naming
- [[Merging|Forward Reverse Merging]] handles merging of paired forward/reverse reads files
- [[Sorting|File Sorting]] handles sorting files in the the proper folderstructure and ensuring no nonexisting files are entered into the linkage table
- [[Pickle Files|Generate Pickle Files]] handles the creation of pickle files, which contain information about the start, end and summit of peaks
- [[Normalization|Normalization]] handles normalizing the data downloaded so that the analysis results are not distorted

### Analysis and Presentation

Analysis and Presentation of the results is handled by *tf_analyzer.py*. This is also the entrypoint of the tool when used, see [[TF Analyzer|TF Analyzer]]

- [[Analysis|Analysis]] handles Analysis of ATAC-seq and CHIP-seq data, regarding transcriptionfactor(TF) activity
- [[Visualization|Visualization]] handles displaying the results

### Pipeline Flow

The internal structure of the pipeline is shown in **Figure 4**. Data preparation is represented on the left side and analysis/visualization on the right side.

![Full Workflow](https://user-images.githubusercontent.com/30217573/115005235-2dc3f780-9e97-11eb-8429-85a39204c90e.png)

**Fig. 4**: Full internal flow of the pipeline
