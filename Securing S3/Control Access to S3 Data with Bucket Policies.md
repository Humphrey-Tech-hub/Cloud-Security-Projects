# Control Access to S3 Data with Bucket Policies
<img width="1254" height="1254" alt="image" src="https://github.com/user-attachments/assets/273df447-692f-47db-96f4-a921a16fd3c3" />

## Objectives
    1. Assume an IAM role with the AWS CLI and set up a profile for its temporary credentials.
    2. Read an S3 bucket policy and find the statement that blocks a principal.
    3. Write and upload a bucket policy that gives a role access to a bucket and its objects.
    4. Explain how a bucket policy, an identity policy, and a trust policy work together to control access to S3 data.

## Scenario
The lab account holds an S3 bucket and a role named AssumableS3Role. The role must be able to list, read, and upload the bucket's objects, but it must not change the bucket's settings. At the moment the bucket policy denies the role. Use the AWS CLI to prove that the role is blocked, then write and upload a bucket policy that gives it the access it needs.

## Configure your AWS CLI

<img width="740" height="229" alt="image" src="https://github.com/user-attachments/assets/096424f7-b4bd-43f2-abba-13a8b151a6d6" />

## Assume the role

<img width="1158" height="775" alt="image" src="https://github.com/user-attachments/assets/b8a5f0e0-6cbd-44ca-affe-492025657098" />

## Configure the temporary credentials & Ensure Credentials are working

<img width="1154" height="255" alt="image" src="https://github.com/user-attachments/assets/5f6d205e-c78a-4afb-b971-ddd82ad0497f" />

## Attempt to access and upload objects

<img width="1141" height="164" alt="image" src="https://github.com/user-attachments/assets/8d406d97-13c7-4713-bb25-2607bc16cb2f" />

## Retrieve the bucket policy

<img width="1169" height="127" alt="image" src="https://github.com/user-attachments/assets/8081e508-be9d-4777-bb16-ae53c0a4dcf5" />

## Create the bucket policy

<img width="1154" height="381" alt="image" src="https://github.com/user-attachments/assets/e9cad83b-1738-494e-8551-76be6128e868" />

## Upload the S3 bucket policy

<img width="1171" height="162" alt="image" src="https://github.com/user-attachments/assets/02ca913c-aeac-4487-b1a6-401b50b337b5" />

## Validate that it worked

<img width="1153" height="835" alt="image" src="https://github.com/user-attachments/assets/d6690193-6032-446f-b7ae-5aba7c046937" />

