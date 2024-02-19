## Backup and Restore Inspextor with Database

### Overview
Inspector provides a convenient feature allowing admin users to perform backups of the database as local SQL files. Additionally, users can restore instances from locally stored database backup files. This feature is crucial for maintaining data integrity and provides a safety net in case of unforeseen issues.

## How to Download Database Backup?

1. **Navigate to Inspector Settings Page:**
   - Go to the Inspector settings page where various configuration options are available.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re01.png)

2. **Click Save Database Backup Button:**
   - Locate and click on the "Save Database Backup" button. This initiates the process of creating a backup of the Inspector instance database.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re02.png)

3. **Specify File Name:**
   - A popup will appear, prompting the user to specify a file name for the database backup.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re03.png)

4. **Download Location:**
   - Once the file name is specified, the backup file will be generated and automatically downloaded to the user's computer. 

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re04.png)

   - Check your browser's download location for the saved file.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re05.png)

## How to Restore from a Backup File?

1. **Access Inspector Settings Page:**
   - Visit the Inspector settings page where various configurations are managed.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re01.png)

2. **Click Restore from Local DB Button:**
   - Locate and click on the "Restore from Local DB" button. This signals the intent to restore the Inspector instance from a locally stored database backup file.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re06.png)

3. **Upload File:**
   - A popup will appear, allowing the user to upload the previously downloaded database backup file.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re07.png)

4. **Initiate Restore:**
   - Select and upload the backup file. The system will initiate the restore process, which may take some time depending on the size of the database.

![Image](https://github.com/AK-Khalis/mht-inx-wiki/blob/main/backup_restore/bu_re08.png)

### Important Note: Restore from File

- **Caution:**
  - Restoring from a backup file will overwrite existing instance data. Users should exercise caution and be aware that this action is irreversible. Ensure that you have a recent backup and fully understand the consequences before proceeding with the restore.

### Conclusion

The Backup and Restore Database File feature in Inspector enhances data management capabilities for admin users. Regularly creating and maintaining backups is a good practice to prevent data loss and facilitate the recovery of instances. However, users should exercise caution during the restore process, as it involves overwriting existing data. Always refer to the documentation for the latest guidance on backup and restore procedures in Inspector.
