# Find S3 Security Misconfigurations with Prowler

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/ceda9874-cfc7-43ae-b0d4-518680c2a513" />

## Objectives

    1. Configure the AWS CLI with the credentials the lab gives you
    2. Install Prowler and list the S3 checks it can run
    3. Run Prowler's S3 checks against the lab bucket
    4. Read the findings in the Prowler dashboard and in the JSON report
    5. Name the 4 S3 misconfigurations that the scan found

## Scenario

You've just joined an organization and it's your first month on the job. Your first task is to find security misconfigurations and potential vulnerabilities in the organization's AWS environments, starting with Amazon S3 buckets. This lab has an S3 bucket that isn't following the security best practices we've learned about in this course. Using the open-source tool Prowler, find all 4 misconfigurations.

## Configure your CLI

<img width="723" height="113" alt="image" src="https://github.com/user-attachments/assets/66fe73f5-d2bf-42c7-a454-f83bbc2f9d9b" />

## Install Prowler
Refer to installation instructions from github: *https://github.com/prowler-cloud/prowler?tab=readme-ov-file#-installation*
### From GitHub

  Python >=3.10, <3.14 is required with uv:

    git clone https://github.com/prowler-cloud/prowler
    cd prowler
    uv sync
    source .venv/bin/activate
    python prowler-cli.py -v

### Verify Prowler installation

<img width="1172" height="78" alt="image" src="https://github.com/user-attachments/assets/d3c5d713-1174-4754-b97e-02682d131d35" />

<img width="1163" height="831" alt="image" src="https://github.com/user-attachments/assets/1c180def-95a9-43c0-8d8d-8f555cd224b3" />

## List the bucket in our lab

<img width="1163" height="79" alt="image" src="https://github.com/user-attachments/assets/acc63825-a0a6-421c-b8cc-37025f4e4034" />

## Run the security assessment

<img width="1173" height="1147" alt="image" src="https://github.com/user-attachments/assets/b3f28728-4ae9-46d5-a7c4-7c5b339148f0" />

## View the results

<img width="1170" height="414" alt="image" src="https://github.com/user-attachments/assets/5b6f3ff9-5d8a-44d9-a07f-2fe3245e7f8f" />

<img width="2559" height="1286" alt="image" src="https://github.com/user-attachments/assets/8ce5982b-f8db-41c0-a441-057adfa19c0c" />

Alternatively, you could use text editors or cat command to read the json or csv files save on your machine

<img width="1169" height="224" alt="image" src="https://github.com/user-attachments/assets/ef8ce49b-30c2-4c59-b598-209f904c5060" />


