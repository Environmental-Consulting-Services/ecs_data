# ECSD Data (MongoDB Backups)

This repository contains MongoDB database backups for the ECSD platform. Backups are stored as compressed `.tgz` archives and tracked using **Git Large File Storage (Git LFS)**.

---

## Prerequisites: Git LFS

1. Install Git LFS from [https://git-lfs.github.com](https://git-lfs.github.com) or via your OS package manager.
2. Run the following command to initialize Git LFS:
   ```bash
   git lfs install
   ```

---

## Cloning the Repository and Pulling Backups

```bash
git clone https://github.com/LlamaLogic/ecsd_data.git
cd ecsd_data
git lfs pull
```

After pulling, you should see a `.tgz` file in the `db_backup/` directory (e.g., `ECSD-Cluster-0-2025-01-15T18-47-59.142Z.tgz`).

---

## Extracting the Backup

Use `tar` to extract the contents:

```bash
tar -xvzf db_backup/ECSD-Cluster-0-2025-01-15T18-47-59.142Z.tgz
```

This will create a folder containing the BSON and metadata files.

---

## Restoring the Backup with `mongorestore`

### Restore to Local MongoDB

```bash
mongorestore --db <YourDatabaseName> path/to/extracted_folder
```

Replace `<YourDatabaseName>` with the name from the `MONGODB_DB_NAME` environment variable defined in the `ecsd_api` environment config.

### Restore to Remote MongoDB Atlas

```bash
mongorestore --uri "mongodb+srv://<user>:<password>@<cluster>/<YourDatabaseName>" path/to/extracted_folder
```

Be sure to replace the placeholders with actual values from your Atlas setup.

---

## Important Notes

- **Database Name:** The database name you restore to **must match** the value of `MONGODB_DB_NAME` used by the `ecsd_api` application.
- **Current Structure:** Currently, this repository contains a single backup in the `db_backup/` folder.
- **Future Structure:** In the future, this repository may contain environment-specific folders such as `staging/`, `prod/`, etc. Please use the appropriate folder for your restore needs.

---

## Questions?

For any issues related to data restoration, please contact the LlamaLogic development team.
