# Analysis
This page describes the methods and workflow of the Analysis.

 The Idea of the analysis part is to observe and analyse ATAC-seq and CHIP-seq data, regarding transcriptionfactor(TF) activity. Therefore, scores dedicated to a location in a reference genome have been calculated from ATAC-seq and CHIP-seq data previous.

 These scores can be used as point-vectors, colocated forming a distribution. This distribution could give us insight towards the activity of a TF, by combined observation of ATAC-seq and CHIP-seq data.

 After considering what to expect from such distributions regarding the TF activity, it could give an insight towards repressor activity, activator activity and a combined activity. A repressor activity is expected if the CHIP-seq scores are high and related ATAC-seq scores low. An activator activity is expected, while CHIP-seq and related ATAC-seq scores are high. The last case of a combined activity can be observed by a distribution containing multiple high-density spots related to repressor or activator activity.

 To facilitate the observation of the distribution by a plot, the distribution is analysed by a Gaussian Mixture Model algorithm (sklearn.mixture GaussianMixture(1.)). The algorithm is fitting gaussian distributions into the distribution to be analysed. Each distribution is called a component. The number of components has to be either evaluated or set manually. The location, covariance matrice and weight of each component is then returned from the algorithm.

## Analyse_main

### Dependencies

- pandas
- numpy
- os
- time

### Workflow

The main script of the analysis part is called analyse_main.py, it is executed by tf_analyser.py and illustrated in **Fig. 1** . First of all the scores of every TF are combined. If a number of components is given by the user the analysis by ema.py is executed immediately, otherwise the number of components is evaluated by components_fit.py.

After analysing data of a single TF the results are returned as a dataframe. Finally the distribution is visualized by *visualize_data.py* and saved as svg. Results of single analysed TFs are combined afterwards and appended to a result.csv.

![**Fig. 1**: Analyse_main.py Workflow](https://user-images.githubusercontent.com/30217573/114693620-51f1ce00-9d09-11eb-8a79-98d5effbb4a1.png)

**Fig. 1**: Analysis main workflow

## Components fit

### Dependencies

- numpy
- sklean (GaussianMixture)
- kneed (KneeLocator)

### Workflow

This script includes methods to evaluate the number of components to be used by the gaussian mixture model to achieve best possible results. To archive that we go with an elbow-method (2.) approach.

On the distribution to be analysed the Gaussian Mixture Model algorithm is applied multiple times using a different number of components. The algorithm starts using only a single component, increasing the amount of components with every run. A maximum of 7 components (n_components) are used to save time. A dataframe containing means, covariance matrices and weights of each component is returned.

In the next step a reference distribution is made by multiple gauss distributions using the latter dataframe as parameters. To compare the two distributions each is divided in 100 intervals. Subsequently the distance between every interval and their counterpart of the other distribution are summarized. After receiving the total distance between the distributions, the result is appended to a list and the loop goes on until reaching 7 components. Finally the evaluation is done using KneeLocator by kneed(3), to get the amount of components forming a knee when the distances are plotted (see **Fig. 3**).

![**Fig. 2**: getDifference from components_fit.py](https://user-images.githubusercontent.com/30217573/114693920-95e4d300-9d09-11eb-803f-fe786c3a0eae.png)

**Fig. 2**: getDifference from components_fit.py

![**Fig. 3**: Plot of total distances of a distribution related to a referende distribution using different numbers of components](https://user-images.githubusercontent.com/30217573/114694045-b6149200-9d09-11eb-9d04-4842bec94861.png)

**Fig. 3**: Plot of total distances of a distribution related to a referenced distribution using different numbers of components

## Minor components

#### ema.py

##### Dependencies

- sklean (GaussianMixture)
- pandas

##### Workflow

This script executes the Gaussian Mixture Model algorithm and wraps the results into a dataframe, by the method emAnalyse. As mentioned previously the module GaussianMixture by a sklearn is used here.

#### visualize_data.py

##### Dependencies

- matplotlib
- scipy
- numpy
- sklean
- os
- uuid

##### Workflow

This python script is used toto visualize distributions of ATAC-seq and CHIP-seq scores. Therefore 3 different plots are generated. All plots are generated using `matplotlib.pyplot`.

The first plot is a density scatter plot, color scheme correlates from blue for low point density to yellow for high point density. The second plot is an altitude plot, density regions are shown by contour lines confine region. Finally a 3 dimensional contour plot is generated.

#### modify_csv.py

##### Dependencies

- Pandas
- os

Script to delete old entry in the result.csv if a run is using the same parameters as before.

#### data_interface.py

##### Dependencies

- numpy
- pandas
- os

Script to read result.csv as a pandas Dataframe maintaining correct formats ([float64, ... etc]).
