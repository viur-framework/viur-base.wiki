# Setup

1. Create a bucket named "backup-dot-YOUR-APPID" in Google Cloud Storage
2. Set the following permissions on [Google Cloud Console IAM](https://console.cloud.google.com/iam-admin/iam) for the user **YOUR-APPID@appspot.gserviceaccount.com**:
   - Datastore > Cloud Datastore Import Export Admin
   - Storage > Storage Admin

![Screenshot of how the settings should look like](https://docs.viur.is/images/backup-settings.png)

__Note:__ This will only work on App Engine projects that are associated with a billing account.

# Backup handling using gcloud SDK

## Creating a backup in Google Cloud Storage
```bash
gcloud datastore export --project YOUR-APPID --namespaces="(default)" "gs://backup-dot-YOUR-APPID.appspot.com/`date +"%Y-%m-%d_%H-%M-%S"`"
```

## Download a backup from Google Cloud Storage to local file system
```bash
# This has to be done before to use gsutil correclty...
gcloud config set project YOUR-APPID
gsutil cp -r gs://backup-dot-YOUR-APPID/BACKUP-FOLDER .
```
## Upload a backup from local filesystem into Google Cloud Storage
```bash
gcloud datastore import gs://backup-dot-YOUR-APPID.appspot.com/BACKUP-FOLDER/BACKUP-FOLDER.overall_export_metadata
```