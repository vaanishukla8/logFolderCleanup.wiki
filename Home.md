Welcome to the logFolderCleanup wiki!

The steps to be accomplished in this project are:
## a) If there are no jobs running in the OKM indexer:
### 1. Check folder size, if it's > 2 GB
#### - Backup (copy) the folder
#### - Delete the original folder
#### - Restart the server instance

## b) If there is a job running in the indexer:
### 1. Retry/check after some time.

## c) Deploy this code to either an IM Batch Job or as a batch file in Windows Task Scheduler