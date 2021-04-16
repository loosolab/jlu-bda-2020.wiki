# File Validation

## Background

Often files downloaded from the Deepblue Epigenomic Data Server do not have proper filenames or format. To enable the pipleline to properly process these files they have to be validated and if necessary converted into the proper files first. The script `convert_files.sh`is responsible for that step.

### Dependencies

*convert_files* requires the following dependencies:

* bash
* awk
* ucsc-bedgraphtobigwig
* ucsc-bedremoveoverlap
* util-linux

### Arguments

*convert_files* requires multiple arguments in the correct order to function properly:

| Argument   | Usage                                          |
| ---------- | ---------------------------------------------- |
| filetype   | filtype the files are converted to             |
| filepath   | path to the files that should be validated and converted     |
| outputpath | path where the validated files should be saved |
| csvname    | name of the linkingtable csv to use            |

### How it works

![**Fig. 1**: Workflow of Validation and Conversion](https://user-images.githubusercontent.com/30217573/114701755-bebd9600-9d12-11eb-83dc-e1f2fccf970e.png)

**Fig. 1**: Workflow of validation and conversion

The Script first strips the `.txt` of downloaded chunks. In the next step the chunks are merged into a single file (chunks are used to split the download of large files).

Then it goes through the csv and validates the format given in the *FORMAT* column against the format of known filetypes. If the filetype is a .bed file that has to be converted into a bedgraph the header of the file is looked at to ensure the right line is cut into the bedfile. This has to be done since the actual format of the file does not always match the format specified in the *FORMAT* column.

Then the files are cut into .bedgraph if necessary. The .bedgraph files are then converted into .bw (bigwig) files with the help of *ucsc-bedGraphToBigWig*. This can sometimes fail if the file contains overlapping regions. In this case *ucsc-bedRemoveOverlaps* is used to fix the overlapping regions before the file is converted.

After that the .bed and the .bw file are entered into a new *linking_table.csv* with updated filepaths.
