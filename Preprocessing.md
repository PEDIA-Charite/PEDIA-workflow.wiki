# Preprocessing
Since some steps depend on the existence of API keys, running the preprocess.py
script without a configuration file will **not work**.

The **preprocess.py** script contains most information necessary for running a
conversion of json files from your Face2Gene LAB to PEDIA format.

If you add ```-v your_vcf_file```, it will automatically trigger the whole workflow.

```
# do not forget to activate the previously created virtual environment

# get a list of usable options
./preprocess.py -h

# run complete process on all the cases in your lab
./preprocess.py -l lab_name_in_config.ini

# run complete process on a single case in your lab
./preprocess.py -l lab_name_in_config.ini --lab-case-id the_lab_case_id_of_your_case

# run for a single file (specifying output folder is beneficial)
./preprocess.py -s PATH_TO_FILE -o OUTPUT_FOLDER

# run for a single file on whole PEDIA workflow with -v and specify the VCF file
./preprocess.py -s PATH_TO_FILE -o OUTPUT_FOLDER -v your_vcf_file
./preprocess.py -l lab_name_in_config.ini --lab-case-id the_lab_case_id_of_your_case -v your_vcf_file
```