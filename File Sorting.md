# Sorting Files

## Background
The files used by the pipeline are stored in a folderstructure that represents the association of files regarding the *Biosource*, *Genome*, *Technique* and *Epigenetic mark* of a file.

![**Fig. 1**: Folderstructure](https://user-images.githubusercontent.com/30217573/114704471-2a553280-9d16-11eb-90b2-2fd740119b3d.png)

**Fig. 1**: Folderstructure

This allows the user to have an overview of the files already downloaded. The location of the data folder can be given to *TF Analyzer* (`-o, --ooutput_path`) in case the Files should be stored separately from the program (eg. NAS).

### How it works

The script `sort_files.sh` is responsible for moving the files to their proper location after they have been validated, converted and if needed merged. It works by reading every line in *./data/temp/linking_table.csv* and moving the file to the right location depending on genome, biosource, techinque, etc ... .

In doing that it skips files that do not exist (which can happen when merging reads), and ensures every file is only added once to *./data/linking_table.csv*.
