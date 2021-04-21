# Project PEDIA
PEDIA: Prioritization of Exome Data by Image Analysis (https://www.nature.com/articles/s41436-019-0566-2) investigates the value of computer-assisted analysis
of medical images and clinical features in the diagnostic workup of patients with rare genetic disorders.
We integrate the facial gestalt analysis from the DeepGestalt approach
(https://www.nature.com/articles/s41591-018-0279-0) in Face2Gene with the other phenotypic analysis
tools and deleteriousness scores from the molecular level to prioritize potential disease genes.

This tool is already integrated in Face2Gen LAB and https://pedia-study.org.
For the user who would like to utilize it to analyze your patients,
please contact Prof. Peter Krawitz (pkrawitz@uni-bonn.de)
in Institute for Genomic Statistics and Bioinformatics for more details.

## How to use PEDIA
There are two main components in PEDIA, **PhenoBot** and **PEDIA workflow**.
* **PhenoBot** is the widget developed by Face2Gene which allows users to upload patient photos and HPO terms to perform facial and feature analysis. It will return the results with gestalt scores and feature scores in JSON format.
* **PEDIA** workflow takes the results from PhenoBot in JSON format and VCF file as input to perform PEDIA analysis. The PEDIA score for each gene will be stored in csv file for each patient.

### PhenoBot
PEDIA requires facial image analysis from Face2Gene. In order to obtain the gestalt scores and HPO terms from Face2Gene, the user has to send patient data to Face2Gene and get the results back. For the users who don't want to use Face2Gene LABs, Face2Gene provides a browser plugin (PhenoBot) for them to upload images and annotate HPO terms. It further analyzes the patient's data and you could further get the results back in JSON format. The following two images are the screenshot of PhenoBot. However, the documentation of PhenoBot is not public and the authentication key for PhenoBot is issued by Face2Gene by request. Please contact us for the documentation and authentication key. 

<img src="https://user-images.githubusercontent.com/8877903/75869477-e6e97e80-5e09-11ea-9b9a-7da0bb79d446.png" width=300>
<img src="https://user-images.githubusercontent.com/8877903/75869993-a63e3500-5e0a-11ea-9445-0a41f3e2cd37.png" width=300>

### How to install PEDIA
The workflow of the PEDIA project uses [snakemake](https://snakemake.readthedocs.io/) to run a pipeline together with [conda/bioconda](https://bioconda.github.io/) for the necessary packages. 
We provide **PEDIA docker image** and **PEDIA REST api** for you to integrate PEDIA into your exome analysis workflow. You could choose either PEDIA docker image to install in your server and run PEDIA on your local site, or PEDIA REST api to send the patient data and VCF file to our server. Once the process is finished, you can use api to fetch the results.

#### PEDIA docker image
If you would like to run everything on your local machine, you can choose to use PEDIA docker image. Docker image and all the metadata require at least 14GB in total.

* PEDIA docker image 
 
  [https://hub.docker.com/repository/docker/la60312/pedia](https://hub.docker.com/repository/docker/la60312/pedia)
 Build: v1.0.0 on commit master:24bf96eeebe3eec1fe6b1a529560ece5949df12c

* Download the metadata from the following link. **Requirement: at least 14GB for metadata.**
 
  [PEDIA metadata v1.2 (11G)](https://uni-bonn.sciebo.de/s/7rIvJo1kd99xYpz)
 MD5Sum: 4a58ea6f1d36454f5cbf000eedf5de92

For more detail, please visit wiki page [PEDIA docker image](https://github.com/PEDIA-Charite/PEDIA-workflow/wiki/PEDIA-docker-image).

#### PEDIA REST api
For the users who don't want to install in their server, another solution is using the PEDIA REST api. By sending the JSON data received from PhenoBot and the VCF file via PEDIA api, our sever will perform the PEDIA workflow. Once the process is done, you can fetch the results back in JSON format via api. The run time varies from 5 minutes to 30 minutes. It depends on the number of the variants in VCF file. It takes around 8 minutes for processing a patient which contains 20k variants in VCF file.

For more detail, please check this wiki page [PEDIA REST api](https://github.com/PEDIA-Charite/PEDIA-workflow/wiki/PEDIA-REST-api).
