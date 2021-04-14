# File Validation

##  Background

The Files downloaded from the Deepblue Epigenomic Data Server often do not have proper filenames and/or the right format. To enable the pipleline to properly use these files they have to be validated and if necessary converted into proper files first. The script `convert_files.sh`is responsible for that step.

### Dependencies

*convert_files* requires the following dependencies:

* bash
* awk
* ucsc-bedgraphtobigwig
* ucsc-bedremoveoverlap
* util-linux

### Arguments
[filetype to convert to] [path to files]
#					  [genome.chrom.size folder path] [name of csv]

*convert_files* requires multible arguments in the correct order to function properly:

`filetype` The filetype the files should have to be processed in the pipeline
`path to files` The path to the files that should be validated(this refers to the download folder where `download_deepblue_data.r` saves the files to)
`output path` The path where the data is stored. This refers to the /data path that contains the /temp/ and the /chromsizes/ folders.
`csv name` The name given to the linking table in the run. By default this is *linking_table.csv*.


### How it works

![**Fig. 1**: Workflow of Validation and Conversion](https://user-images.githubusercontent.com/30217573/114701755-bebd9600-9d12-11eb-83dc-e1f2fccf970e.png)

The Script first strips the .txt of downloaded chunks. After that the chunks are merged into a single file (chunks are used to split the download of large files).

Then it goes through the csv and validates the format given in the *FORMAT* column against the format of known filetypes. If the filetype is a .bed file that has to be converted into a bedgraph the header of the file is looked at to ensure the right line is cut into the bedfile. This has to be done since the actual format of the file does not always match the format specified in the *FORMAT* column.

Then the files are cut into .bedgraph if necessary. The .bedgraph files are then converted into .bw (bigwig) files with the help of ucsc-bedGraphToBigWig. This can sometimes fail if the file contains overlapping regions. In this case ucsc-bedRemoveOverlaps is used to fix the overlapping regions before the file is converted.

After that the .bed and the .bw file are entered into a new *linking_table.csv* with updated filepaths.
