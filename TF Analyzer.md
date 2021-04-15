# tf_analyzer

The script tf_analyzer.py acts as an interface for the user to call the entire pipeline.

### Dependencies

- pandas
- argparse
- os
- xmlrpc.client
- subprocess
- natsort
- tabulate
- numpy
- regex
- sys

### Arguments

A Full list of arguments can be found [here](#full-list-of-arguments)

#### help

| Argument     | Usage                                                                          |
| ------------ | ------------------------------------------------------------------------------ |
| `-h, --help` | outputs a help message describing the program call and the possible parameters |

#### data selection

| Argument           | Usage                                                                                                                                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-g, --genome`     | one genome, default is 'hg19', available genomes can be found on [DeepBlue](https://deepblue.mpi-inf.mpg.de/dashboard.php#ajax/deepblue_view_genomes.php)                                                           |
| `-b, --biosource`  | List ob biosources divided by space, default is 'all', available biosources can be found on [DeepBlue](https://deepblue.mpi-inf.mpg.de/dashboard.php#ajax/deepblue_view_biosources.php)                             |
| `-t, --tf`         | list of transcription factors divided by space, default is 'all', available transcription factors can be found on [DeepBlue](https://deepblue.mpi-inf.mpg.de/dashboard.php#ajax/deepblue_view_epigenetic_marks.php) |
| `-c, --chromosome` | list of chromosomes divided by space, default is 'all'                                                                                                                                                              |

When passing 'all' as a parameter for biosource, transcription factor or chromosome, all data available on DeepBlue will be selected in default mode. When running in offline mode, passing 'all' will only select data that has already been downloaded in previous runs.
In case of an incorrect entry, valid alternatives are suggested to the user. For a better overview, only a limited number of suggestions are output for the biosources and transcription factors. In order to select these suggestions as sensibly as possible, mainly those biosources and transcription factors are output that contain the characters entered by the user.

#### analysis

| Argument                | Usage                                                                                                                                                                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-w, --width`           | This parameter defines the size of the areas to be examined on the chromosomes. The start position is obtained by subtracting the width from the summit of the peak, and the end position is calculated by adding the width to the summit. default is 50 |
| `-cs, --component_size` |                                                                                                                                                                                                                                                          |

#### output

| Argument            | Usage                                                                           |
| ------------------- | ------------------------------------------------------------------------------- |
| `-o, --output_path` | the path to store the downloaded data in, default is the path of the repository |

#### modes

| Argument      | Usage                                                             |
| ------------- | ----------------------------------------------------------------- |
| `--offline`   | performs the analysis in offline mode for already downloaded data |
| `--visualize` | launches the visualization for already analyzed data              |

#### auxiliary functions

| Argument                 | Usage                                                                                                                                                                |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--redo_file_validation` | This parameter revalidates the downloaded files and sorts them into folders.                                                                                         |
| `--check_local_files`    | A path can be passed to this parameter containing already downloaded data to be copied and used in the analysis directory.                                           |
| `--list_chromosomes`     | With this parameter, all chromosomes contained in DeepBlue are output sorted by genome. This provides the user with an overview of his selection options.            |
| `--list_downloaded_data` | This parameter displays all already downloaded data within the path specified by -o / --outpath in a table. Thus the user is given an overview of the existing data. |

### How it works

During the analysis, the script generate_data.py is called first, which is used to download and process new data as required and to call the normalization.
Once this part is complete, the scripts score.py for calculating the scores and analyze_main.py for analyzing the scores and creating the plots are called. Finally, the visualization is started.

##### Full list of Arguments

| Argument                 | Usage                                                                                                                                                                                                                                                    |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `-h, --help`             | outputs a help message describing the program call and the possible parameters                                                                                                                                                                           |
| `-g, --genome`           | one genome, default is 'hg19', available genomes can be found on [DeepBlue](https://deepblue.mpi-inf.mpg.de/dashboard.php#ajax/deepblue_view_genomes.php)                                                                                                |
| `-b, --biosource`        | List ob biosources divided by space, default is 'all', available biosources can be found on [DeepBlue](https://deepblue.mpi-inf.mpg.de/dashboard.php#ajax/deepblue_view_biosources.php)                                                                  |
| `-t, --tf`               | list of transcription factors divided by space, default is 'all', available transcription factors can be found on [DeepBlue](https://deepblue.mpi-inf.mpg.de/dashboard.php#ajax/deepblue_view_epigenetic_marks.php)                                      |
| `-c, --chromosome`       | list of chromosomes divided by space, default is 'all'                                                                                                                                                                                                   |
| `-w, --width`            | This parameter defines the size of the areas to be examined on the chromosomes. The start position is obtained by subtracting the width from the summit of the peak, and the end position is calculated by adding the width to the summit. default is 50 |
| `-cs, --component_size`  |                                                                                                                                                                                                                                                          |
| `-o, --output_path`      | the path to store the downloaded data in, default is the path of the repository                                                                                                                                                                          |
| `--offline`              | performs the analysis in offline mode for already downloaded data                                                                                                                                                                                        |
| `--visualize`            | launches the visualization for already analyzed data                                                                                                                                                                                                     |
| `--redo_file_validation` | This parameter revalidates the downloaded files and sorts them into folders.                                                                                                                                                                             |
| `--check_local_files`    | A path can be passed to this parameter containing already downloaded data to be copied and used in the analysis directory.                                                                                                                               |
| `--list_chromosomes`     | With this parameter, all chromosomes contained in DeepBlue are output sorted by genome. This provides the user with an overview of his selection options.                                                                                                |
| `--list_downloaded_data` | This parameter displays all already downloaded data within the path specified by -o / --outpath in a table. Thus the user is given an overview of the existing data.                                                                                     |
