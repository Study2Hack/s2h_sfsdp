# Command Line Essentials for Web Developers

This document covers the most commonly used command-line commands that web developers use in real-world development environments.  
These commands are essential for navigating projects, managing files, running applications, debugging APIs, and collaborating with teams.

---

## File & Directory Navigation

```bash
pwd                 # Show current working directory
ls                  # List files and directories
ls -la              # List all files with details
cd folder-name      # Move into a folder
cd ..               # Move up one directory
cd ~                # Go to home directory
clear               # Clear the terminal screen
```

## File & Folder Management

```bash
mkdir project-name          # Create a directory
mkdir -p src/components    # Create nested directories
touch index.html            # Create a new file
rm file.txt                 # Remove a file
rm -r folder-name           # Remove a folder recursively
cp file1.js file2.js        # Copy a file
mv old-name new-name        # Rename or move a file/folder
```

## Viewing & Editing Files

```bash
cat file.txt        # Display file contents
less file.txt       # View file with scrolling
head file.txt       # Show first lines
tail file.txt       # Show last lines
nano file.txt       # Edit file (beginner-friendly editor)
vim file.txt        # Edit file (advanced editor)
code .              # Open current folder in VS Code
```

## Networking & Web Debugging

```bash
curl https://example.com
curl -X GET https://api.example.com
curl -X POST https://api.example.com
ping google.com
ifconfig
ip a
netstat -tulnp
```

## Node.js & NPM Commands

```bash
node -v
npm -v
npm init -y
npm install package-name
npm install
npm uninstall package-name
npm run dev
npm run build
```

## Git & Version Control

```bash
git init
git status
git add .
git commit -m "commit message"
git branch
git checkout -b feature-branch
git pull
git push
git clone repository-url
```

## PostgreSQL (Intro Commands)

```bash
psql postgres
psql -U username -d database_name
\l
\dt
```

## Environment Variables & Permissions

```bash
env
printenv
export KEY=value
chmod +x script.sh
whoami
```

---
© 2026 Study2Hack, LLC, brand. Confidential and Proprietary. All Rights Reserved.