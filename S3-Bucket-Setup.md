# S3 Bucket Setup

## AWS Academy Learner Lab

The Amazon S3 bucket for this project was created and configured using the AWS Academy Learner Lab environment. The AWS Management Console was accessed through the Learner Lab to create the bucket and upload the project files.

## S3 Bucket Details

| Item | Details |
|---|---|
| AWS Environment | AWS Academy Learner Lab |
| AWS Service | Amazon S3 |
| Bucket name | `YOUR-BUCKET-NAME` |
| AWS Region | `YOUR-AWS-REGION` |
| Purpose | Store the project website files |

## Opening the AWS Console

The AWS Management Console was opened from the AWS Academy Learner Lab.

![AWS Academy Learner Lab console](<img width="892" height="457" alt="image" src="https://github.com/user-attachments/assets/13a36078-2e7d-48c1-9a09-aea9a55db5c1" />)

## Creating the S3 Bucket

An S3 bucket was created in the AWS Management Console for storing the project files.

![Created S3 bucket](<img width="891" height="451" alt="image" src="https://github.com/user-attachments/assets/c8bc1ddd-0e6a-41b7-995a-4f9d11e0d84c" />)

The bucket name and AWS Region are shown in the screenshot above.

## Building and Uploading the Project to S3

Before uploading the project to Amazon S3, the production build was created using the project terminal.

The following command was executed in the project folder:

```bash
npm run build
```

## Uploading Project Files

The completed website files were uploaded to the S3 bucket.

![Uploaded project files](<img width="887" height="450" alt="image" src="https://github.com/user-attachments/assets/4335fdb6-c1ee-41a2-bf46-7ae115dba6dd" />)

<img width="896" height="447" alt="image" src="https://github.com/user-attachments/assets/a0c7873b-9e49-45ee-8ca0-e0440ed53194" />

The following screenshot shows the files and folders Successfully uploaded inside the S3 bucket.

<img width="892" height="447" alt="image" src="https://github.com/user-attachments/assets/83f2d270-7091-49c2-83b2-cc4652b7bf00" />

The uploaded files include:

- HTML files
- CSS files
- JavaScript files
- React build files
- Images
- Other supporting project files

## 5. Build Folder Uploaded to S3

After running the following command in the project terminal:

```bash
npm run build
```

## S3 Bucket Contents

The following screenshot shows the files and folders currently stored inside the S3 bucket.

![S3 bucket contents](<img width="892" height="447" alt="image" src="https://github.com/user-attachments/assets/16a5e025-763b-4615-af9f-4f79bcca6a3a" />)

## Static Website Hosting Configuration

Static website hosting was enabled for the S3 bucket through the AWS Management Console.

The hosting type was set to **Host a static website**, and `index.html` was entered as the index document.

![S3 static website hosting configuration](<img width="900" height="452" alt="image" src="https://github.com/user-attachments/assets/99b2d523-07ee-4b98-9aef-8ef8f38f60c3" />)

The static website hosting configuration allows the uploaded project files to be served as a website from the Amazon S3 bucket.

## S3 Website Endpoint

After enabling static website hosting, Amazon S3 generated a website endpoint for the bucket.

The bucket properties show:

- Static website hosting: **Enabled**
- Hosting type: **Bucket hosting**
- Requester pays: **Disabled**

![S3 static website endpoint](<img width="896" height="460" alt="image" src="https://github.com/user-attachments/assets/cc39dff9-6c65-40d2-8a48-b602e43043fa" />)

The website can be accessed through the following S3 website endpoint:

[Open the FitCheck S3 website](http://fitcheck-project1-s3.s3-website-us-east-1.amazonaws.com/)

# S3 Troubleshooting

During the S3 website deployment, several configuration and file-upload issues were identified and resolved.

## Issue 1: 403 Forbidden Error

### Problem

When the S3 static website hosting endpoint was opened, the browser returned a **403 Forbidden** error. The website could not be accessed publicly.

### Root Cause

The S3 bucket did not have public read access permissions. Amazon S3 buckets are private by default.

### Solution

A bucket policy was added with the `s3:GetObject` permission. This allowed users to read the website objects through the S3 website endpoint.

## Issue 2: Block Public Access Settings

### Problem

The bucket policy could not be saved because the S3 bucket had **Block Public Access** settings enabled.

### Root Cause

Amazon S3 uses Block Public Access settings to prevent accidental public exposure of bucket contents.

### Public Access Policy Blocked

The following screenshot shows the S3 bucket policy editor. A public-read policy using the `s3:GetObject` permission was entered for the bucket.

![S3 public read bucket policy](<img width="891" height="447" alt="image" src="https://github.com/user-attachments/assets/5ff38e3a-ceee-41c7-8379-b7ac1ff92daa" />)

<img width="895" height="447" alt="image" src="https://github.com/user-attachments/assets/c83b0d20-df55-4a57-b0b4-020cfa825e1d" />

The policy was intended to allow public read access to all objects in the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::fitcheck-project1-s3/*"
    }
  ]
}
```

### Solution

The following steps were completed:

1. Opened the S3 bucket.
2. Selected the **Permissions** tab.
3. Opened **Block public access (bucket settings)**.
4. Disabled the required Block Public Access settings.
5. Confirmed the warning message.
6. Saved the public-read bucket policy.

> Public access should only be enabled when required for the project. The bucket should be made private again after the assignment if public access is no longer needed.

## Issue 3: 404 Not Found Error

### Problem

After fixing the 403 error, the website returned a **404 Not Found** error. The `index.html` file was not being served.

### Root Cause

The complete `build` folder was uploaded as a nested folder:

```text
s3://fitcheck-project1-s3/build/index.html
```

However, S3 static website hosting searches for index.html at the root level of the bucket.

### Solution

The incorrectly uploaded objects were removed. The files inside the local build folder were then uploaded directly to the root of the S3 bucket.

## Issue 4: Incorrect File Upload Structure

### Problem

The React production files were uploaded with an incorrect folder structure, creating a nested build/ folder in the S3 bucket.

Incorrect Structure:

```text
s3://fitcheck-project1-s3/build/index.html
s3://fitcheck-project1-s3/build/static/js/main.xxxxx.js
s3://fitcheck-project1-s3/build/static/css/main.xxxxx.css
```

Correct Structure:

```text
s3://fitcheck-project1-s3/index.html
s3://fitcheck-project1-s3/static/js/main.xxxxx.js
s3://fitcheck-project1-s3/static/css/main.xxxxx.css
```

## Verification

After uploading the contents of the build folder directly to the S3 bucket root, the following structure was verified:
* index.html was located at the bucket root.
* The static folder was uploaded successfully.
* JavaScript and CSS files were available.
* The S3 static website endpoint was tested again.
* The website loaded successfully.

## Website Link

[Open the deployed website](http://fitcheck-project1-s3.s3-website-us-east-1.amazonaws.com/)

## Conclusion

The AWS Academy Learner Lab was used to create the Amazon S3 bucket and upload the project website files. The bucket contains the required files for the project website.