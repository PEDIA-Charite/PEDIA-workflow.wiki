## Download dataset
Please download the PEDIA datasets we used in PEDIA paper in the following link
[https://pedia-study.org/pedia_services/download](https://pedia-study.org/pedia_services/download).
The download link requires registration to pedia-study.org.
The PEDIA datasets contain the following two data sets.
 * PEDIA cohort
 * Deep-Gestalt publication test set

## PEDIA cohort
In pedia_jsons_v1.2/jsons/1KG/CV folder, there are 679 json files simulated by 1KGP dataset.
For each case, you will find 'geneList' in case_id.json which contains the scores from five
different scoring methods for each gene.
The dataset could be used for cross-validation evaluation which is performed in PEDIA paper.
In addition to the cross-validation, it could be also used for training the model and
further testing on the new patient.

```
  # 679 cases in PEDIA cohort
  pedia_jsons_v1.2/jsons/1KG/CV/*.json

  # Performed 10 fold cross-validation
  python pedia.py pedia_jsons_v1.2/jsons/1KG/CV/ 1KG -c 10 -o output_dir --cv-cores 5 -p 5
```

## Deep-Gestalt publication test set
In Deep-Gestalt paper ([Gurovich et al.](https://www.nature.com/articles/s41591-018-0279-0)),
they provided 329 cases with frontal images for evaluation.
We selected 260 out of 329 cases which is suitable for exome sequencing analysis.
The cases with the disorders that are confirmed by other tests than exome
sequencing such as Down syndrome were removed in this analysis.

In order to compare the performance between Deep-Gestalt and PEDIA, we randomly selected the
cases in PEDIA cohort with the same diagnosis as the one in Deep-Gestalt publication test set,
and further assigned the features and disease-causing mutations to the case in Deep-Gestalt test set.
Then we took the PEDIA cohort as the training set.
To avoid over-fitting, we removed the cases with the same disease-causing mutations in PEDIA
cohort because the same mutation leads to the same CADD score.
The number of cases in training set ranges from 381 to 404 due to random selection.

In publication_simulation folder, there are 10 folder with REP prefix and number as
suffix which contains the deep gestalt publication data set simulated by the PEDIA cohort.
We simulated the cases randomly, so we ran the experiments for ten times.
The suffix indicates the number of run. In this experiment, we train on the PEDIA cohort,
then test the model with the simulated Deep-Gestalt cases.

```
  # training and testing set
  publication_simulation_v1.2/REP_0/jsons/1KG/train/
  publication_simulation_v1.2/REP_0/jsons/1KG/test/

  # Train on training set and test on deepgestalt publication test set
  python pedia.py publication_simulation_v1.2/REP_0/jsons/1KG/train/ 1KG -t publication_simulation_v1.2/REP_0/jsons/1KG/test/ -o output_dir -p 5
```