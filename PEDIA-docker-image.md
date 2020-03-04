## PEDIA docker image
[https://hub.docker.com/repository/docker/la60312/pedia](https://hub.docker.com/repository/docker/la60312/pedia)

Build: v1.0.0 on commit master:24bf96eeebe3eec1fe6b1a529560ece5949df12c

## PEDIA data setup
Download the metadata from the following link. **Requirement: at least 14GB for metadata.**

[PEDIA metadata v1.2 (11G)](https://uni-bonn.sciebo.de/s/7rIvJo1kd99xYpz)
MD5Sum: 4a58ea6f1d36454f5cbf000eedf5de92

### Sample data
There is a demo sample in data/tests/124.json and data/tests/124.vcf.gz. You could use the following command to test it.
* data/tests/124.json is the file you will receive from PhenoBot. You could find the file in docker image and also here in the repo [124.json](https://github.com/PEDIA-Charite/PEDIA-workflow/blob/master/tests/data/cases/124.json). **Please add case_id: xxx in JSON data before running PEDIA.** 
* data/tests/124.vcf.gz is the VCF file. **Please use hg19 or GRCh37 for the reference genome.**

## Structure
* Working directory: /app/
* Volume for metadata: /app/data/, the position you mount in the following command. Please mount the metadata you download to this position.
* Output folder: data/output_folder_name, you could put the output folder name in data (The same folder of metadata).
* Input folder: data/input_folder_name, you could put the input folder name here. JSON file and VCF are not necessary to be in the same folder. You can specify the path with -s JSON_file and -v VCF_file.

## Run PEDIA
* `-v` to mount the metadata (docker command)
* `-s` path of JSON file (we mount data folder to /app/data and working directory is /app, so you have to add data/ as prefix. It also applies to -v and -o)
* `-v` path of VCF file
* `-o` path of output
* `--phenobot-format` (Please remember to use this flag if your data is from PhenoBot)

```
# /data2/project/pedia/data is the location of your metadata
docker run -i -t -v /data2/project/pedia/data:/app/data la60312/pedia -s data/tests/124.json -v data/tests/124.vcf.gz -o data/output --phenobot-format
```

**Help**
```
docker run -i -t -v /data2/project/pedia/data:/app/data la60312/pedia
```

**Console mode**

You could also use the following command to enter the console to have better understanding about the structure.
```
docker run -i -t -v /data2/project/pedia/data:/app/data --entrypoint /bin/bash la60312/pedia
```

## Results
You will find the results in data/output/results/124/ folder. The PEDIA score could be found in 124.csv file.
BOQA and Phenomizer are deprecated. We won't use them in the next version.
```
gene_name, gene_id, pedia_score, feature_score, cadd_score, gestalt_score, boqa_score,pheno_score,label
PIGO,      84720,   3.911,       0.727,         29.3,       0.7743715756,  ,,0
PIGW,      284098,  0.846,       0.727,         0.0,        0.7743715756,  ,,0
PGAP3,     93210,   0.846,       0.727,         0.0,        0.7743715756,  ,,0
PGAP2,     27315,   0.846,       0.727,         0.0,        0.7743715756,  ,,0
PIGV,      55650,   0.846,       0.727,         0.0,        0.7743715756,  ,,0
ZNF423,    23090,   0.774,       0.422,         24.3,       0.2988210644,  ,,0
TMEM231,   79583,   0.319,       0.422,         19.95,      0.2988210644,  ,,0
SPECC1L,   23384,   0.296,       0.469,         33.0,       0.0,           ,,0
PTPRJ,     5795,   -0.102,       0.0,           34.0,       0.0,           ,,0
```