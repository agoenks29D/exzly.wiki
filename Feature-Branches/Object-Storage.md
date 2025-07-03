## S3 (Amazon S3 or S3-compatible services)

### New Environment

| **Variable**           | **Description**                                                   | **Example Value**                          | **Actions secrets and variables** |
| ---------------------- | ----------------------------------------------------------------- | ------------------------------------------ | --------------------------------- |
| **Object storage: S3** |                                                                   |                                            |                                   |
| `S3_REGION`            | S3 bucket region (e.g., for AWS or custom S3-compatible services) | `ap-southeast-1`                           | `secret`                          |
| `S3_ENDPOINT`          | S3 endpoint URL (e.g., AWS S3 or custom endpoint like MinIO)      | `https://s3.ap-southeast-1.amazonaws.com`  | `secret`                          |
| `S3_ACCESS_KEY`        | Access key ID used to authenticate with the S3 service            | `AKIAIOSFODNN7EXAMPLE`                     | `secret`                          |
| `S3_SECRET_KEY`        | Secret access key used to authenticate with the S3 service        | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` | `secret`                          |
| `S3_BUCKET_NAME`       | Name of the S3 bucket used to store uploaded files                | `exzly-storage`                            | `secret`                          |

## Google Cloud Storage (GCS)

### New Environment

| **Variable**               | **Description**                                                            | **Example Value**                     | **Actions secrets and variables** |
| -------------------------- | -------------------------------------------------------------------------- | ------------------------------------- | --------------------------------- |
| **Object storage: GCloud** |                                                                            |                                       |                                   |
| `GOOGLE_SERVICE_ACCOUNT`   | Path to the service account JSON key file used to authenticate with GCloud | `secrets/gcloud-service-account.json` | `secret`                          |
| `GOOGLE_CLOUD_BUCKET_NAME` | Name of the Google Cloud Storage bucket used to store uploaded files       | `my-gcloud-bucket`                    | `secret`                          |

### Setup Instructions

#### CI/CD (GitHub Actions)

When using CI (e.g., GitHub Actions), the workflow will automatically generate the service account key file from a secret and store it at: `secrets/gcp-key.json`

To enable this:

1. Add the **entire content of your Google service account JSON file** to your GitHub repository secrets under the name:

   `GOOGLE_SERVICE_ACCOUNT`

2. The CI workflow will run the following command to create the key file:

   `echo "${{ secrets.GOOGLE_SERVICE_ACCOUNT }}" > secrets/gcp-key.json`

3. Then, the `.env` file will include:

   `GOOGLE_SERVICE_ACCOUNT = secrets/gcp-key.json`

This allows the Google Cloud SDK (e.g., @google-cloud/storage, Firebase Admin SDK, etc.) to authenticate correctly during CI execution.

#### Manual Setup (Local Development)

If you're running the application locally or on a non-CI environment, follow these steps:

1. Download your Google Cloud service account key file and save it manually, for example at:

   `secrets/service-account-key.json`

2. In your local `.env` file, set the variable:

   `GOOGLE_SERVICE_ACCOUNT = secrets/service-account-key.json`

3. Alternatively, you can export it in your terminal:

   `export GOOGLE_SERVICE_ACCOUNT = secrets/service-account-key.json`

This ensures that your application can authenticate with Google Cloud during development or manual deployment.
