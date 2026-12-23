# **Linux Practical Lab — File and Directory Management**

**Operating System:** Amazon Linux 2023\
**Difficulty Level:** Beginner\
**Duration:** 45–60 minutes\
**Industry Role:** Application Support Engineer / DevOps Engineer

## **1. Practical scenario**

Imagine you have joined an IT company as a Linux Administrator. Your company is developing an e-commerce application, and your responsibility is to prepare the server directory structure, manage application files, maintain logs and create backups.

During this practical, you will perform these operations using Linux commands.

## **2. Target project structure**

**ecommerce**

**frontend/**

index.html

style.css

script.js

**backend/**

app.py

requirements.txt

**config/**

application.conf

**logs/**

access.log

error.log

**backup/**

**database/**

database.sql

# **Part 1 — Basic directory operations**

## **Step 1 — Check the current working directory**

```bash
pwd
```

Expected output for the default EC2 user:

```plaintext
/home/ec2-user
```

## **Step 2 — Check existing files and directories**

```bash
ls
```

Display detailed information:

```bash
ls -l
```

Display hidden files:

```bash
ls -la
```

Display human-readable file sizes:

```bash
ls -lh
```

## **Step 3 — Create the main project directory**

```bash
cd ~
```

```bash
mkdir ecommerce
```

Verify:

```bash
ls -l
```

## **Step 4 — Enter the project directory**

```bash
cd ecommerce
```

```bash
pwd
```

Expected output:

```plaintext
/home/ec2-user/ecommerce
```

## **Step 5 — Create multiple directories**

```bash
mkdir frontend backend config logs backup database
```

Verify:

```bash
ls -l
```

## **Step 6 — Create nested directories**

```bash
mkdir -p frontend/assets/images
```

```bash
mkdir -p frontend/assets/icons
```

The `-p` option creates missing parent directories automatically.

# **Part 2 — File creation**

## **Step 7 — Create frontend files**

```bash
cd frontend
```

```bash
touch index.html style.css script.js
```

```bash
ls -l
```

## **Step 8 — Create backend files**

```bash
cd ../backend
```

```bash
touch app.py requirements.txt
```

## **Step 9 — Create log files**

```bash
cd ../logs
```

```bash
touch access.log error.log
```

## **Step 10 — Create configuration and database files**

```bash
cd ../config
```

```bash
touch application.conf
```

```bash
cd ../database
```

```bash
touch database.sql
```

## **Step 11 — Verify the complete project structure**

```bash
cd ~/ecommerce
```

Install the `tree` command:

```bash
sudo dnf install tree -y
```

```bash
tree
```

Expected output:

```plaintext
ecommerce/
├── backend
│   ├── app.py
│   └── requirements.txt
├── backup
├── config
│   └── application.conf
├── database
│   └── database.sql
├── frontend
│   ├── assets
│   │   ├── icons
│   │   └── images
│   ├── index.html
│   ├── script.js
│   └── style.css
└── logs
    ├── access.log
    └── error.log
```

If `tree` is unavailable, use:

```bash
ls -R
```

# **Part 3 — Add and modify file content**

## **Step 12 — Add content using&#x20;**`echo`

```bash
cd ~/ecommerce/frontend
```

```bash
echo "Welcome to our Ecommerce Application" > index.html
```

Read the file:

```bash
cat index.html
```

## **Step 13 — Append new content**

```bash
echo "Application Version: 1.0" >> index.html
```

```bash
cat index.html
```

Expected output:

```plaintext
Welcome to our Ecommerce Application
Application Version: 1.0
```

### **Difference between&#x20;**`>`**&#x20;and&#x20;**`>>`

| Operator | Purpose                                        |
| -------- | ---------------------------------------------- |
| `>`      | Overwrites existing file content               |
| `>>`     | Appends content without removing existing data |

## **Step 14 — Modify a file using Nano**

```bash
sudo dnf install nano -y
```

```bash
nano index.html
```

Replace the existing content with:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Ecommerce Application</title>
</head>
<body>
    <h1>Welcome to our Online Store</h1>
    <p>Application Version 2.0</p>
</body>
</html>
```

Save the file:

- `Ctrl + O` — Write changes
- `Enter` — Confirm filename
- `Ctrl + X` — Exit editor

Verify:

```bash
cat index.html
```

## **Step 15 — Modify content using&#x20;**`sed`

```bash
sed -i 's/Version 2.0/Version 3.0/g' index.html
```

```bash
cat index.html
```

**Industry use:** Automatically modifying configuration files during application deployments.

# **Part 4 — Rename files and directories**

## **Step 16 — Rename a file**

```bash
cd ~/ecommerce/frontend
```

```bash
mv index.html home.html
```

```bash
ls -l
```

`index.html`

mv

`home.html`

Rename it back:

```bash
mv home.html index.html
```

## **Step 17 — Rename a directory**

```bash
cd ~/ecommerce
```

```bash
mv backend api
```

Verify:

```bash
ls -l
```

Rename it back:

```bash
mv api backend
```

**Remember:** Linux uses the `mv` command for both moving and renaming.

# **Part 5 — Copy files and directories**

## **Step 18 — Copy a file into the backup directory**

```bash
cd ~/ecommerce
```

```bash
cp frontend/index.html backup/
```

Verify:

```bash
ls -l backup/
```

**frontend/**

index.html

cp

**backup/**

index.html

The original file remains in the frontend directory.

## **Step 19 — Copy a file with a different name**

```bash
cp frontend/index.html backup/index-v3.html
```

## **Step 20 — Copy a complete directory**

```bash
cp -r frontend backup/frontend-backup
```

```bash
tree backup
```

The `-r` option copies a directory and its contents recursively.

## **Step 21 — Create a backup with file metadata**

```bash
cp -a backend backup/backend-backup
```

The `-a` option preserves attributes such as timestamps and permissions where possible.

# **Part 6 — Move files and directories**

## **Step 22 — Create an incorrectly placed file**

```bash
cd ~/ecommerce
```

```bash
touch frontend/server.conf
```

The configuration file should actually be stored inside the `config` directory.

Move it:

```bash
mv frontend/server.conf config/
```

Verify:

```bash
ls -l frontend/
```

```bash
ls -l config/
```

## **Step 23 — Move an entire directory**

```bash
mkdir temporary
```

```bash
touch temporary/test.txt
```

```bash
mv temporary backup/
```

Verify:

```bash
tree backup
```

### **Difference between copy and move**

| Operation      | Command | Original remains?         |
| -------------- | ------- | ------------------------- |
| Copy file      | `cp`    | Yes                       |
| Copy directory | `cp -r` | Yes                       |
| Move file      | `mv`    | No                        |
| Move directory | `mv`    | No                        |
| Rename         | `mv`    | Same item, different name |

# **Part 7 — Read and manage log files**

## **Step 24 — Generate sample application logs**

```bash
cd ~/ecommerce/logs
```

```bash
echo "INFO: Application Started" > access.log
```

```bash
echo "INFO: User Login Successful" >> access.log
```

```bash
echo "INFO: Product Page Loaded" >> access.log
```

```bash
echo "ERROR: Database Connection Failed" > error.log
```

```bash
echo "ERROR: Request Timeout" >> error.log
```

## **Step 25 — Read logs**

```bash
cat access.log
```

```bash
cat error.log
```

View the first two lines:

```bash
head -n 2 access.log
```

View the last two lines:

```bash
tail -n 2 access.log
```

Monitor logs continuously:

```bash
tail -f access.log
```

Press `Ctrl + C` to stop monitoring.

## **Step 26 — Search for errors**

```bash
grep "ERROR" error.log
```

Search across all project files:

```bash
grep -r "ERROR" ~/ecommerce/logs/
```

Display matching line numbers:

```bash
grep -n "ERROR" error.log
```

**Industry use:** Application Support Engineers frequently use these commands to investigate production incidents.

# **Part 8 — Search for files and directories**

## **Step 27 — Find HTML files**

```bash
cd ~/ecommerce
```

```bash
find . -type f -name "*.html"
```

## **Step 28 — Find log files**

```bash
find . -type f -name "*.log"
```

## **Step 29 — Find directories**

```bash
find . -type d
```

## **Step 30 — Find empty files**

```bash
find . -type f -empty
```

## **Step 31 — Find recently modified files**

```bash
find . -type f -mmin -10
```

This displays files modified within the last ten minutes.

# **Part 9 — Hidden files and directories**

## **Step 32 — Create a hidden configuration file**

```bash
cd ~/ecommerce
```

```bash
touch .env.example
```

```bash
mkdir .internal
```

Normal listing:

```bash
ls
```

Display hidden items:

```bash
ls -la
```

Add sample configuration:

```bash
echo "APP_ENV=development" > .env.example
```

```bash
echo "APP_PORT=8080" >> .env.example
```

Verify:

```bash
cat .env.example
```

**Industry use:** Files such as `.gitignore`, `.bashrc` and `.env` commonly begin with a dot, making them hidden from ordinary directory listings.

Hidden files are not automatically secure. Never store real credentials in a publicly shared repository.

# **Part 10 — File information and disk management**

## **Step 33 — Check file information**

```bash
file frontend/index.html
```

```bash
stat frontend/index.html
```

## **Step 34 — Check directory size**

```bash
du -sh ~/ecommerce
```

Check individual directory sizes:

```bash
du -sh ~/ecommerce/*
```

## **Step 35 — Check available disk space**

```bash
df -h
```

| Command | Purpose                        |
| ------- | ------------------------------ |
| `file`  | Identify file content type     |
| `stat`  | Detailed file metadata         |
| `du`    | File and directory space usage |
| `df`    | Filesystem disk space          |

# **Part 11 — Delete files and directories**

## **Step 36 — Delete a file**

Create a sample file:

```bash
cd ~/ecommerce
```

```bash
touch unwanted.txt
```

Delete it with confirmation:

```bash
rm -i unwanted.txt
```

Enter `y` when prompted.

## **Step 37 — Delete an empty directory**

```bash
mkdir empty-folder
```

```bash
rmdir empty-folder
```

## **Step 38 — Delete a non-empty directory**

```bash
mkdir demo-folder
```

```bash
touch demo-folder/demo.txt
```

```bash
rm -ri demo-folder
```

Read each confirmation before entering `y`.

> **Important:** Linux does not normally move files deleted using `rm` into a recycle bin. Always verify your current location using `pwd` before deleting files. Avoid unnecessary use of `rm -rf`.

# **Part 12 — Absolute and relative paths**

### **Understanding Linux paths**

**Absolute path**

`/home/ec2-user/ecommerce/frontend/index.html`

**Relative path from the ecommerce directory**

`frontend/index.html`

Practice these navigation commands:

```bash
cd ~/ecommerce
```

```bash
cd frontend
```

```bash
cd ..
```

```bash
cd /
```

```bash
cd ~
```

```bash
cd -
```

| Symbol | Meaning                              |
| ------ | ------------------------------------ |
| `/`    | Root directory                       |
| `~`    | Current user's home directory        |
| `.`    | Current directory                    |
| `..`   | Parent directory                     |
| `-`    | Previous working directory with `cd` |

# **Part 13 — Student assignment (without solution)**

## **Industry project: Hospital Management System**

You have joined an organisation as an Application Support Engineer. Create and manage the following application directory structure.

```plaintext
hospital-management/
├── application/
│   ├── index.html
│   └── app.py
├── configuration/
│   └── server.conf
├── database/
│   └── hospital.sql
├── logs/
│   ├── application.log
│   └── error.log
├── reports/
│   └── daily-report.txt
└── backup/
```

### **Student practical tasks**

## **0/16**

Create the complete directory structure.

Create all required files.

Add sample HTML content to index.html.

Add five sample entries to application.log.

Add three ERROR messages to error.log.

Rename app.py to main.py.

Rename configuration to config.

Copy the application directory into backup.

Move daily-report.txt into backup.

Modify the HTML file using nano.

Create a hidden .env.example file.

Search for all .log files using find.

Display only ERROR messages using grep.

Check the total project directory size.

Create and safely delete a temporary directory.

Display the final directory structure using tree.

Reset practical

# **Linux command cheat sheet**

| Command    | Purpose                            | Example                         |
| ---------- | ---------------------------------- | ------------------------------- |
| `pwd`      | Current directory                  | `pwd`                           |
| `ls`       | List files                         | `ls -la`                        |
| `cd`       | Change directory                   | `cd frontend`                   |
| `mkdir`    | Create directory                   | `mkdir project`                 |
| `mkdir -p` | Create nested directories          | `mkdir -p app/config`           |
| `touch`    | Create empty file                  | `touch app.py`                  |
| `cat`      | Read file                          | `cat app.py`                    |
| `echo`     | Write content                      | `echo "Hello" > file.txt`       |
| `nano`     | Edit file                          | `nano file.txt`                 |
| `sed`      | Modify text                        | `sed -i 's/old/new/g' file.txt` |
| `cp`       | Copy file                          | `cp a.txt b.txt`                |
| `cp -r`    | Copy directory                     | `cp -r app backup/`             |
| `mv`       | Move or rename                     | `mv old.txt new.txt`            |
| `rm -i`    | Delete with confirmation           | `rm -i file.txt`                |
| `rmdir`    | Delete empty directory             | `rmdir demo`                    |
| `rm -ri`   | Delete directory with confirmation | `rm -ri demo`                   |
| `find`     | Search files                       | `find . -name "*.txt"`          |
| `grep`     | Search content                     | `grep "ERROR" app.log`          |
| `head`     | Read starting lines                | `head -n 5 app.log`             |
| `tail`     | Read ending lines                  | `tail -n 5 app.log`             |
| `tail -f`  | Monitor live logs                  | `tail -f app.log`               |
| `tree`     | Visualize directory structure      | `tree`                          |
| `stat`     | Display file metadata              | `stat file.txt`                 |
| `file`     | Identify file type                 | `file app.py`                   |
| `du`       | Check directory size               | `du -sh project/`               |
| `df`       | Check filesystem space             | `df -h`                         |

**Learning outcome:** After completing this practical, students should be able to independently create, organize, modify, move, search, back up and safely delete files and directories on an Amazon Linux server without relying on a graphical interface.
