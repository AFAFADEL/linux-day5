# Linux Day5 Assignment - Web Application Deployment Structure

## 📌 Overview
This project demonstrates practical Linux system administration skills including:
- Directory structure creation
- Hard Links and Symbolic Links
- Inode verification
- Tar archiving (compressed and uncompressed)
- File size comparison

---

## 🗂 Step 1: Create Directory Structure

```bash
mkdir -p ~/webapp-deploy/{config,backup,bin}
```

---

## 📄 Step 2: Create Configuration File

```bash
cd ~/webapp-deploy/config
nano app_settings.conf
```

Add the following content inside the file:

```
DATABASE_HOST=localhost
DATABASE_PORT=3306
```

---

## 🔗 Step 3: Create a Hard Link

```bash
ln ~/webapp-deploy/config/app_settings.conf \
~/webapp-deploy/backup/production_settings.conf
```

### Verify Inode Numbers

```bash
ls -li ~/webapp-deploy/config/app_settings.conf \
~/webapp-deploy/backup/production_settings.conf
```

Save output:

```bash
ls -li ~/webapp-deploy/config/app_settings.conf \
~/webapp-deploy/backup/production_settings.conf \
> ~/webapp-deploy/hardlink_proof.txt
```

---

## 🔗 Step 4: Create a Symbolic Link (Relative Path)

```bash
cd ~/webapp-deploy/bin
ln -s ../config/app_settings.conf current_config
```

### Verify Symlink

```bash
cat current_config
```

Save output:

```bash
cat current_config > ~/webapp-deploy/symlink_proof.txt
```

---

## 📦 Step 5: Create Uncompressed Tar Archive

```bash
tar -cf config_backup.tar -C ~/webapp-deploy/config .
mv config_backup.tar ~/webapp-deploy/backup/
```

### Verify Archive Contents

```bash
tar -tf ~/webapp-deploy/backup/config_backup.tar
```

Save output:

```bash
tar -tf ~/webapp-deploy/backup/config_backup.tar \
> ~/webapp-deploy/archive_contents.txt
```

---

## 📦 Step 6: Create Compressed Tar Archive (.tar.gz)

```bash
tar -czf ~/webapp_deploy.tar.gz -C ~ webapp-deploy
mv ~/webapp_deploy.tar.gz ~/webapp-deploy/
```

---

## 📊 Step 7: Compare Archive Sizes

```bash
du -h \
~/webapp-deploy/backup/config_backup.tar \
~/webapp-deploy/webapp_deploy.tar.gz \
> ~/webapp-deploy/size_comparison.txt
```

---

## 📁 Final Project Structure

```
webapp-deploy/
├── README.md
├── hardlink_proof.txt
├── symlink_proof.txt
├── archive_contents.txt
├── size_comparison.txt
├── config/
├── backup/
└── bin/
```

---

## ✅ Skills Demonstrated

- Hard Link creation and inode validation
- Relative symbolic link creation
- Tar archive management
- Gzip compression
- File size comparison
- Linux file system organization

