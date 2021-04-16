# Linkage and download of Deepblue data

## Background

The [Deepblue Epigenomic Data Server](https://deepblue.mpi-inf.mpg.de/) stores over 50,000 experiments related to epigenomic analysis, including roughly 40,000 ChIP-seq, about 3,800 DNAse-seq and 242 ATAC-seq experiments (as of 16.4.2021). The Deepblue API can be accessed with Python and R (via a dedicated package) to facilitate the process of filtering and downloading data directly from the server.

Our TF Analyzer uses this data to combine ChIP-seq and DNA accessibility experiments for available transcription factors. Genomes, chromosomes, biosources and transcription factors picked by the user are passed on to two R scripts that handle the entire process of accessing and downloading corresponding Deepblue experiments:

* **generate_linking_table.r**: Links ChIP-seq and ATAC/DNAse-seq experiments and saves output as a ";"-separated CSV file
* **download_deepblue_data.r**: Downloads data from Deepblue as specified in CSV.

## generate_linking_table.r

In the TF Analyzer pipeline, this script the first to be executed by `generate_data.py`, unless the analyzer is run in offline mode (in which case both scripts are skipped).

### <a name="depend">Dependencies</a>

**generate_linking_table.r** requires the following R packages:

* data.table (requires R ≥ 3.1.0)
* [BiocManager](https://www.bioconductor.org/install/)
* [DeepblueR](https://bioconductor.org/packages/release/bioc/vignettes/DeepBlueR/inst/doc/DeepBlueR.html) (requires BiocManager)

These are installed by default.

### Arguments

| Argument                 | Usage                                                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `-g, --genome`           | Genome to download, default hg19                                                                                                                                         |
| `-c, --chromosomes`      | List of chromosomes to include (e.g. chr1, chr10, chrX), default: all                                                                                                    |
| `-b, --biosources`       | List of biosources to include (e.g. kidney, liver, b cell), default: all                                                                                                 |
| `-t, --type`             | File type for ChIP experiments (default: "peaks")                                                                                                                        |
| `-a, --atactype`         | File type for ATAC/DNAse experiments (default: "signal")                                                                                                                 |
| `-m, --marks`            | List of epigenetic marks (i.e. transcription factors, e.g. ctcf, ar, creb1), default: all                                                                                |
| `-d, --directory`        | Output directory (default: working directory)                                                                                                                            |
| `-o, --output`           | Output filename (default: "linking_table.csv")                                                                                                                           |
| `--append`               | read old CSV if one exists, only append new experiments (default: overwrite)                                                                                             |
| `--skip_verification`    | don't check if requested chromosomes, biosources, transcription factors exist in the Deepblue database (default: always check, may stall the pipeline for a few seconds) |
| `--generate_chrom_sizes` | generates tab-separated text file containing chromosome sizes for all chromosomes of the given genome (default: don't generate)                                          |

If no arguments are provided, the script will attempt to create a CSV file containing ChIP-seq experiments of all currently available transcription factors and ATAC/DNAse-seq experiments of all corresponding biosources, multiplied by the number of chromosomes currently available for the hg19 genome.

The final three arguments are always provided when `generate_data.py` calls this script. This is because `tf_analyzer.py`, the main script of this pipeline, will already have verified the user input. Furthermore, the `chrom.sizes` file is required for subsequent scripts to work (e.g. `merge_reads.py`).

### How it works

![**Fig. 1**: Linking ChIP-seq and ATAC/DNAse-seq. data](https://user-images.githubusercontent.com/26332337/114277880-698d3600-9a2d-11eb-8b7d-8845e1b8a67b.jpg)

**Fig. 1**: Linking ChIP-seq and ATAC/DNAse-seq data

The linkage between ChIP-seq and ATAC/DNAse-seq experiments is done in three steps. From the user-requested biosources (top), only the biosources for which ATAC/DNAse-seq data exists are retained (middle). These biosources are used to find ChIP-seq experiments and finally, the remaining biosources are used to link ChIP and ATAC/DNAse experiments together (bottom). Each column of cells in Fig. 1 represents one biosource.

![**Fig. 2**: Excerpt of a CSV output file.](https://user-images.githubusercontent.com/26332337/114278349-b3771b80-9a2f-11eb-832b-6b8147a05243.png)

**Fig. 2**: Excerpt of a CSV output file

(the full file can be found  [here](https://github.com/loosolab/jlu-bda-2020/files/6290295/example.csv.txt))

This CSV was created with the command

```bash
$ Rscript generate_linking_table.r -m arnt2 deaf1 tcf7 -c chr12 chr13
```

The biosources were retrieved by linking the available ChIP data to all available ATAC/DNAse data. The example CSV shows multiple DNAse-seq experiments for the same biosource and even sample ID (one biosource can be grouped into multiple sample IDs), as shown in the last 4 lines.
The **format**s are relevant for downloading process, since the columns that are to be extracted need to be specified for each file.

## download_deepblue_data.r

In the TF Analyzer pipeline, this script is called after *generate_linking_table.r*, regardless of whether a new CSV file has been created or not.

### Dependencies

(see [generate_linking_table.r](#depend))

### Arguments

| Argument                  | Usage                                                                                                                      |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `-i, --input`             | Input filename (default: "linking_table.csv")                                                                              |
| `-o, --output`            | Output directory (default: working directory)                                                                              |
| `-g, --genome`            | One genome, default: hg19                                                                                                  |
| `-c, --chromosomes`       | List of chromosomes to include (e.g. chr1, chr10, chrX), default: all                                                      |
| `-b, --biosources`        | List of biosources to include (e.g. kidney, liver, b cell), default: all                                                   |
| `-m, --marks`             | List of epigenetic marks (i.e. transcription factors, e.g. ctcf, ar, creb1), default: all                                  |
| `-l, --check_local_files` | External directory where local files are stored. Files in queue will be copied to the output directory and not downloaded. |
| `--chunk_size`            | Chunk size (in nucleobases) for ATAC/DNAse files (default: 10000000)                                                       |



In a TF Analyzer run, the genome, chromosome, biosource and epigenetic mark arguments should equal the ones previously used with `generate_linking_table.r` . In the event that a previous run was terminated because of an error or manual interruption, the user may want to download a smaller (or different) set of data. The arguments are repeated here, so that it is always ensured that only data matching arguments from the current run is downloaded.

ATAC/DNAse-seq files are often significantly larger than their ChIP-seq counterparts, so they are downloaded in chunks by default. The default chunk size results in files that range from 1 to 50 megabytes. These chunks are later merged into a single file by `convert_files.sh`.

### How it works

**Creating the queue**

The initial queue is based on the CSV entries. Files that already exist inside the output directory are removed from that list. A file is considered "existing" if a corresponding `<filename>.meta.txt` file is found. This is done for two reasons (besides their use as metadata files):

* For ChIP-seq: An experiment may not have yielded peaks/signals on some chromosomes (i.e. all values are 0). The returned file would be empty. A `meta.txt` file is downloaded for these experiments regardless so that this script does not attempt to download them (without success) on each run.

* For ATAC-seq: If the merging process has not taken place for any reason, the download script would attempt to re-download the entire file even if all chunks were successfully downloaded before, due to their different filenames. A `meta.txt` file is created after a full download so that this does not happen.

**Checking for local files**

After the queue has been created (and is not empty), the optional `--check_local_files` argument comes into play. This is useful if the user already has access to a local (or remote) directory containing Deepblue files that may be part of the queue. Fis this is the case, those files are copied to the output directory and removed from the download queue, saving time.

Using the same directory for both the `--output` and `--check_local_files` arguments is pointless, since checking the files takes place after creation of the queue and before the actual download. `--check_local_files` is meant to be used with an external directory.

**Download**

![**Fig. 3**: Workflow of the download process.](https://user-images.githubusercontent.com/26332337/114321423-04177300-9b1b-11eb-80dd-b2ad480d7cb5.png)

**Fig. 3**: Workflow of the download process
