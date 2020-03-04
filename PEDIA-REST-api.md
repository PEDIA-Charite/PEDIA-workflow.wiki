# PEDIA REST api
Please follow these four steps to obtain the PEDIA results of your case.
For any question, please contact Tzung-Chien Hsieh (thsieh@uni.bonn.de).
1. [Authentication](#Authentication)
1. [Create patient](#Create-patient)
1. [Upload vcf file](#Upload-vcf-file)
1. [Get results](#Get-results)


## Authentication
### get token
**Get**  https://pedia-study.org/api/auth?user={}&key={}

For the authentication key, please contact thsieh@uni-bonn.de.
```
https://pedia-study.org/api/auth?user=username&key=user_key
```
### Response
200
```
{token: blablabla}
```
400
```
{msg: Unauthorized.}
```

## Create patient
**POST** https://pedia-study.org/api/patients

```
https://pedia-study.org/api/patients

# Header
Authorization: Bearer {token you received}

# Body
# Please send the data in the following format.
# The following is the example of data you will receive from PhenoBot
# If you want to use the exact format from PhenoBot, please contact us.
{
  "source": "Phenobot",
  "case_id": "123",
  "user_selected": {
    "syndromes": [],
    "features": {
      "rejected": [],
      "accepted": [
        {
          "hpo_id": "HP:0003155",
          "algo_source": [
            "feature_search"
          ],
          "synonyms": "Elevated alkaline phosphatase;Greatly elevated alkaline phosphatase;High serum alkaline phosphatase;Hyperphosphatasemia;Hyperphosphatasia;Increased alkaline phosphatase;Increased serum alkaline phosphatase",
          "name": "Elevated alkaline phosphatase"
        },
        {
          "hpo_id": "HP:0001249",
          "algo_source": [
            "feature_search"
          ],
          "synonyms": "Dull intelligence;Intellectual disability;Low intelligence;Mental deficiency;Mental retardation;Mental retardation, nonspecific;Mental-retardation;Nonprogressive intellectual disability;Nonprogressive mental retardation;Poor school performance",
          "name": "Intellectual disability"
        },
        {
          "hpo_id": "HP:0001250",
          "algo_source": [
            "feature_search"
          ],
          "synonyms": "Epilepsy;Seizure;Seizures",
          "name": "Seizures"
        }
      ]
    },
    "genes": []
  },
  "suggested": {
    "syndromes": [
      {
        "omim_ids": [
          239300,
          615716,
          614749,
          614207,
          616025
        ],
        "title": "Hyperphosphatasia with Mental Retardation Syndrome",
        "algo_source": "full_gestalt",
        "gestalt_score": 0.9392172416,
        "score": 0.9392172416,
        "omim_id": null,
        "feature_score": 0,
        "omim_ps_id": "PS239300"
      },
      {
        "omim_ids": [
          616331,
          268310,
          180700
        ],
        "title": "Robinow Syndrome",
        "algo_source": "full_gestalt",
        "gestalt_score": 0.4144802601,
        "score": 0.4144802601,
        "omim_id": null,
        "feature_score": 0,
        "omim_ps_id": "PS268310"
      },
      {
        "omim_ids": [],
        "title": "CHARGE Syndrome",
        "algo_source": "full_gestalt",
        "gestalt_score": 0.402812439,
        "score": 0.402812439,
        "omim_id": 214800,
        "feature_score": 0,
        "omim_ps_id": null
      }
    ],
    "features": [
      {
        "hpo_id": "HP:0100543",
        "algo_source": "full_gestalt",
        "synonyms": [
          "Abnormality of cognition",
          "Cognitive abnormality",
          "Cognitive defects",
          "Cognitive deficits",
          "Cognitive impairment",
          "Intellectual impairment",
          "Mental impairment"
        ],
        "score": 0.3,
        "name": "Cognitive impairment"
      },
      {
        "hpo_id": "HP:0000316",
        "algo_source": "full_gestalt",
        "synonyms": [
          "Excessive orbital separation",
          "Increased distance between eye sockets",
          "Increased distance between eyes",
          "Increased interpupillary distance",
          "Ocular hypertelorism",
          "Wide-set eyes",
          "Widely spaced eyes",
          "Widened interpupillary distance"
        ],
        "score": 0.2833333333,
        "name": "Hypertelorism"
      },
      {
        "hpo_id": "HP:0000486",
        "algo_source": "full_gestalt",
        "synonyms": [
          "Cross-eyed",
          "Heterotropia",
          "Squint",
          "Squint eyes"
        ],
        "score": 0.2777777778,
        "name": "Strabismus"
      }
    ],
    "genes": [
      {
        "algo_source": "full_gestalt",
        "score": "0.60000",
        "symbol": "PIGW",
        "omim_id": 610275
      },
      {
        "algo_source": "full_gestalt",
        "score": "0.53306",
        "symbol": "PGAP3",
        "omim_id": 611801
      },
      {
        "algo_source": "full_gestalt",
        "score": "0.47367",
        "symbol": "PGAP2",
        "omim_id": 615187
      }
    ]
  },
  "algo_version": "19.1.1",
  "lab_info": {
    "lab_contact": "Your name",
    "lab_phone": "",
    "lab_address2": "",
    "lab_address1": "Address",
    "lab_id": 0,
    "lab_zip_code": "zip code",
    "lab_state": "",
    "lab_name": "Lab Name",
    "lab_city": "",
    "lab_email": "Your email",
    "lab_country": "Germany"
  },
  "sample_id": "",
  "posting_user": {
    "userDisplayName": "",
    "userInstitution": "",
    "userEmail": "",
    "userPhone": null,
    "userCountry": "Germany",
    "userState": null
  }
}

```

### Response

200
```
# Create new case
{msg: PEDIA case created successfully.}
# Update exsited case
{msg: Update PEDIA case successfully.}
```
400
```
# Some problems with parsing and saving patinet data
# Perhaps check the format
{msg: Unable to save patient information. Please check the data.}
```
401
```
# Token expired, please get a new token.
{msg: Token expired.}

# Invalid token, please check if you provide the correct token.
{msg: Invalid token.}
```
## Upload vcf file
**POST** https://pedia-study.org/api/vcf_file

Once you upload the vcf file, the PEDIA service will be triggered.
It might take up to 10 minutes to complete. If you send the case
for the second time and the VCF file is the same. The annotation
process will be skipped, then the whole process will be done in 
3 minutes.
```
https://pedia-study.org/api/patients

# Header
Authorization: Bearer {token you received}

# Body
file: your vcf file
case_id: case id in the JSON data you send
lab_id: lab id in the JSON data you send
```
### Response

200
```
{msg: VCF file uploaded successfully. PEDIA workflow will be triggered.}
```
400
```
# File name without extension with zip, vcf or .gz.
{msg: Invalid file}

# There is no patient for this vcf file yet.
{msg: Corresponding case does not exist. Please create the case first.}

# There is already one PEDIA service for this case running. Please retry it once
# the previous one is completed.
{msg: There is another PEDIA service for this case running. Please try it later.}
```
401
```
# Token expired, please get a new token.
{msg: Token expired.}

# Invalid token, please check if you provide the correct token.
{msg: Invalid token.}
```
## Get results
**GET** http://pedia-study.org/api/get_results?case_id={}&lab_id={}
```
# Request
http://pedia-study.org/api/get_results?case_id=123&lab_id=1000000

# Header
Authorization: Bearer {token you received}

```

### Response
200
```
[
{
        "gene_name": "TRAPPC9",
        "gene_id": "83696",
        "pedia_score": "0.7303633426956435",
        "feature_score": "0.0",
        "cadd_score": "33.0",
        "gestalt_score": "0.0",
        "boqa_score": "2.3243727146145995e-10",
        "pheno_score": "0.9979",
        "label": "0"
    },
    {
        "gene_name": "PDE11A",
        "gene_id": "50940",
        "pedia_score": "0.6583320836247606",
        "feature_score": "0.0",
        "cadd_score": "43.0",
        "gestalt_score": "0.0",
        "boqa_score": "0.0",
        "pheno_score": "0.0",
        "label": "0"
    }
]
```

400
```
# There is no PEDIA service for this patient
{msg: No PEDIA service found.}

```
401
```
# Token expired, please get a new token.
{msg: Token expired.}

# Invalid token, please check if you provide the correct token.
{msg: Invalid token.}
```
404
```
# Whenever recieve 404, PEDIA service is still running. Please keep retrying.
{msg: Initiate PEDIA service}
{msg: Preprocessing running}
{msg: Workflow running}
```
500
```
# Whenever recieve 500, there is error in PEDIA service.
# Don't retry it. Please contact us.
# PEDIA service is completed, but no results is found.
{msg: Can not find results.}

# Preprocessing failed
{msg: Preprocessing failed}

# Worklow failed, perhaps due to VCF file processing.
{msg: Workflow failed}

# PEDIA service failed with unknown issue. Perhaps it ran over 1 hour or killed by server
{msg: PEDIA failed. Unknown issue.}
```
