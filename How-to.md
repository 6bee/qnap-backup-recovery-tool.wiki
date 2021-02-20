## Generate Configuration Template
Run **Generate-AWS-Configuration-Template.cmd** to generate a template json file to be configured and used for data recovery.

## Restore S3 Buckets
1. Save a json configuration file with the following structure:
```json
{
  "AccessKey": "123456",
  "SecretKey": "123456/abcdef",
  "S3Buckets": [
    { "S3Uri": "s3://bucket_1" },
    { "S3Uri": "s3://bucket_2/foo/bar" }
  ],
  "DecryptionPassword": "abcdefghijklmnopqrstuvwxyz",
  "RestoreDirectory": "C:/restore-decrypted-decompressed/S3"
}
```
2. Run the configuration for data recovery from Amazon S3 to local restore directory. You may do so by either double clicking **Restore-S3-Bucket.cmd** or simply drag'n'drop the config file onto this batch file.

## Restore Glacier Vaults
Data recovery from Amazon S3 Glacier requires multiple process to run:
1. Run **GlacierRestore-Run-BackgroundTasks.cmd** to run background processes and monitor progress.
2. Save a json configuration file with the following structure:
```json
{
  "AccountId": "123456789012",
  "Region": "eu-central-1",
  "AccessKey": "123456",
  "SecretKey": "123456/abcdef",
  "Vaults": [
    { "VaultName": "vault_1" },
    { "VaultName": "vault_2" }
  ],
  "DecryptionPassword": "abcdefghijklmnopqrstuvwxyz",
  "RestoreDirectory": "C:/restore-decrypted-decompressed/Glacier"
}
```
3. Run the configuration with **GlacierRestore-Start-VaultRestore.cmd** to trigger asynchronous data recovery from AWS Glacier to local restore directory. You may do so by either double clicking **GlacierRestore-Start-VaultRestore.cmd** or simply drag'n'drop the config file onto this batch file.

### If anything goes wrong

As long the data remains provisioned for recovery on AWS Glacier, *GlacierRestore-Run-BackgroundTasks.cmd* may be re-launched to resume on data recovery triggered earlier.

All processing is file based. Each process step takes it's input from the file system and writes it's output, as the next step's input, to the file system too. Each step's input file is moved along a folder structure, representing it's current state: 

1. `pending` contains json requests to be processed.
2. `processing` contains json requests which are currently being processed.
3. `success` contains json requests which have completed successfully.
4. `failure` contains json requests which have been processed unsuccessfully.
5. `data` contains the process step's results, e.g. downloaded files, decompressed files, etc.

To resume a failed request, the corresponding json file may simply be moved from *failure* directory back to *pending* to be picked-up and processed again.

A log file as well as all job files are stored under *%temp%\qnap-backup-recovery-tool*.

### File Name Recovery
Since Glacier does not deal with files but handles binary blobs only, QNAP stores file information in the so called `ArchiveDescription` field which is part of the metadata than can be set for each blob:
```json
{
  "ArchiveId": "abc...",
  "ArchiveDescription": "{\"path\": \"/sample/1234.pdf\", \"type\": \"file\"}",
  "CreationDate": "2016-05-01T10:00:59Z",
  "Size": 8388,
  "SHA256TreeHash": "5ad1a94..."
 }
```

Hence, recovery scripts are extracting file name and path from the *ArchiveDescription*.

However, depending on the application and version used to create the backup, *ArchiveDescription* may be stored in different formats. While the above sample was created using the "Glacier" backup app, "Hybrid Backup Sync (HBS)" apparently sets the *ArchiveDescription* as xml with the file path encoded in *base64*:

```json
{
  "ArchiveId": "abc...",
  "ArchiveDescription": "<m><v>4</v><p>L3NhbXBsZS8xMjM0LnBkZg==</p><lm>20190501T100059Z</lm></m>",
  "CreationDate": "2019-05-01T10:00:59Z",
  "Size": 8388,
  "SHA256TreeHash": "5ad1a94..."
 }
```
The two cases documented are handled transparently by the tool.