Welcome to the qnap-backup-recovery-tool wiki!

QNAP-BACKUP-RECOVERY-TOOL is a Powershell based application to restore backup records saved by QNAP from Amazon S3 and Amazon S3 Glacier.

What makes the scripts specific for QNAP is that they have been tested with file backups/archives created by *Hybrid Backup Sync (HBS)*, *S3 Plus*, and *Glacier* backup apps on QNAP network attached storage systems. Having that said, it should not be hard to make the tool work for any file recovery from Amazon Cloud File Storage Services based on S3 and S3 Glacier. Some adaption might be required however, for file decompression and file decryption if any.