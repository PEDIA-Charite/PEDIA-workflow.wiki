# Project PEDIA
PEDIA: Prioritization of Exome Data by Image Analysis (https://www.nature.com/articles/s41436-019-0566-2) investigates the value of computer-assisted analysis
of medical images and clinical features in the diagnostic workup of patients with rare genetic disorders.
We integrate the facial gestalt analysis from DeepGestalt approach
(https://www.nature.com/articles/s41591-018-0279-0) in Face2Gene with the other phenotypic analysis
tools and deleteriousness scores from the molecular level to prioritize potential disease genes.

This tool is already integrated in Face2Gen LAB and https://pedia-study.org.
For the user who would like to utilize it to analyze your patients,
please contact Prof. Peter Krawitz (pkrawitz@uni-bonn.de)
in Institute for Genomic Statistics and Bioinformatics for more details.

## Contents
* [General information](#general-information)
* [Environment setup](#environment-setup)
* [Install PEDIA](#how-to-install-pedia)

## General Information
The whole workflow of the PEDIA project uses [snakemake](https://snakemake.readthedocs.io/) to run a pipeline together with [conda/bioconda](https://bioconda.github.io/) for the necessary programs. Here, we provide PEDIA docker image and PEDIA api for you to integrate into your exome analysis workflow. We will describe them in detail in the following paragraph.

## How to install PEDIA
We provide PEDIA docker image and PEDIA REST api for you to integrate PEDIA into your exome analysis workflow. You could choose PEDIA docker image to install it in your server and run PEDIA in your local site. Or you could use PEDIA REST api to send the patient data and VCF file to our server. Once the process is finished, you can use api to fetch the results.

### PhenoBot (Important)
PEDIA requires the facial image analysis from Face2Gene. In order to obtain the gestalt score and HPO terms from Face2Gene, we have to send patient data to Face2Gene and get the results back. For the users who don't want to use Face2Gene LABs, Face2Gene provides a browser plugin (PhenoBot) for user to upload images and annotate HPO terms. It can collect and analyze the patients data and you could further get the results back in JSON format. However, the documentation of PhenoBot is not public and the authentication key for PhenoBot is issued by Face2Gene by request. Please contact us for the documentation and authentication key.

### PEDIA docker image
If you would like to run everything on your local machine, you can choose to use PEDIA docker image. 
For more detail, please visit [PEDIA docker image](https://github.com/PEDIA-Charite/PEDIA-workflow/wiki/PEDIA-docker-image).

### PEDIA REST api
[PEDIA REST api](https://github.com/PEDIA-Charite/PEDIA-workflow/wiki/PEDIA-REST-api)
