# Linux Quick Revision Guide (Beginner Friendly)

A simple, single-file guide to Linux terminal commands. Every command includes what it does in plain English, what common flags mean, and easy examples you can copy and try.

## Quick Tip Before You Start
- **Linux is case-sensitive:** `Notes.txt` and `notes.txt` are two different files.
- **Flags change how a command behaves:** Adding `-l`, `-a`, or `-h` after a command gives extra options.
- **Stop a stuck command:** Press `Ctrl + C`.
- **Auto-complete names:** Press `Tab` while typing a file or folder name.

## Table of Contents
- [1. Moving Around (Navigation)](#1-moving-around-navigation)
- [2. Working With Files & Folders](#2-working-with-files--folders)
- [3. Reading & Searching Inside Files](#3-reading--searching-inside-files)
- [4. Zipping & Extracting Files](#4-zipping--extracting-files)
- [5. Permissions & Users (Who Can Do What)](#5-permissions--users-who-can-do-what)
- [6. Checking Running Programs & System Health](#6-checking-running-programs--system-health)
- [7. Internet & Remote Connections](#7-internet--remote-connections)
- [8. Handy Shortcuts & Installing Software](#8-handy-shortcuts--installing-software)
- [9. Common Beginner Mistakes & Fixes](#9-common-beginner-mistakes--fixes)
- [10. Quick Self-Check Quiz](#10-quick-self-check-quiz)

---

## 1. Moving Around (Navigation)

### `pwd` — "Where am I right now?"
Prints the full path of your current folder.
```bash
pwd
```

### `ls` — "Show me what is in this folder"
Think of it like opening File Explorer to see files and folders.
- `-l` = long list (shows size, date, permissions)
- `-a` = show hidden files (files starting with a dot like `.gitignore`)
```bash
ls          # basic list
ls -la      # detailed list including hidden files
```

### `cd` — "Go into a folder"
Changes your current folder.
```bash
cd Documents    # go into Documents folder
cd ..           # go up one folder (back)
cd ~            # jump straight to your home folder
```

### `mkdir` — "Create a new folder"
- `-p` = creates parent folders too if they do not exist yet.
```bash
mkdir practice
mkdir -p projects/salesforce/logs
```

### `rmdir` — "Delete an empty folder"
Only works if the folder has nothing inside it.
```bash
rmdir old_empty_folder
```

---

## 2. Working With Files & Folders

### `touch` — "Create a blank file"
Creates an empty file (or updates the modified time if it already exists).
```bash
touch notes.txt
```

### `cp` — "Copy and paste"
- `-r` = copy a folder and everything inside it (recursive)
- `-i` = ask before overwriting an existing file
```bash
cp notes.txt backup.txt
cp -r myfolder/ myfolder_backup/
```

### `mv` — "Cut and paste" OR "Rename"
If you move a file to the same folder with a new name, it renames it.
```bash
mv old.txt new.txt             # rename
mv new.txt Documents/          # move into Documents
```

### `rm` — "Delete permanently" (Be careful: no Recycle Bin!)
- `-r` = delete a folder and everything inside it
- `-i` = ask "are you sure?" before deleting each item
```bash
rm demo.txt
rm -ri old_folder/
```

### `ln` — "Create a shortcut / link"
- **Soft link (`-s`):** Like a Windows desktop shortcut. If you delete the original file, the shortcut breaks.
- **Hard link (no `-s`):** Points directly to the same file data. Even if you delete the original name, the hard link still works.
```bash
ln -s notes.txt notes_shortcut.txt
ln notes.txt notes_hardlink.txt
```

---

## 3. Reading & Searching Inside Files

### `cat` — "Print the whole file on screen"
Best for short files.
```bash
cat notes.txt
```

### `less` — "Read a long file page by page"
Press `Space` to scroll down, `q` to quit.
```bash
less large_file.log
```

### `head` and `tail` — "Peek at the top or bottom"
Default is 10 lines. Use `-n` to pick a number.
- `tail -f` watches a log file live as new lines appear.
```bash
head -n 5 notes.txt
tail -n 10 app.log
tail -f app.log
```

### `grep` — "Ctrl + F inside files"
Finds lines that match a word or pattern.
- `-i` = ignore uppercase/lowercase
- `-n` = show line numbers
```bash
grep -in "error" app.log
```

### `wc` — "Count lines, words, and characters"
```bash
wc -l notes.txt    # count lines
wc -w notes.txt    # count words
wc -m notes.txt    # count characters
```

### `sort`, `diff`, `cmp`, and `comm`
- `sort`: puts lines in A-Z order (`sort -n` for numbers).
- `diff`: shows the exact line differences between two files.
- `cmp`: tells you the first place two files differ.
- `comm`: compares two sorted files (left = only file 1, middle = only file 2, right = both).
```bash
sort names.txt
sort -n numbers.txt
diff file1.txt file2.txt
cmp file1.txt file2.txt
comm sorted1.txt sorted2.txt
```

### `cut`, `awk`, and `sed` (Quick Text Helpers)
- `cut`: grab a column (example: grab usernames before `:` in `/etc/passwd`).
- `awk`: print or process specific words/columns in each line.
- `sed`: find and replace text.
```bash
cut -d":" -f1 /etc/passwd
awk "{print \$1}" access.log
sed "s/old/new/g" notes.txt
```

---

## 4. Zipping & Extracting Files

### `tar` (Common Linux archive format)
- `-c` = create, `-x` = extract, `-v` = show progress, `-f` = filename
```bash
tar -cvf backup.tar file1.txt file2.txt   # create archive
tar -xvf backup.tar                       # extract archive
```

### `zip` and `unzip`
```bash
zip backup.zip file1.txt file2.txt
unzip backup.zip
```

---

## 5. Permissions & Users (Who Can Do What)

### `whoami` and `id`
- `whoami`: prints your current username.
- `id`: shows your user ID and groups.
```bash
whoami
id
```

### `sudo` — "Run as Administrator"
Runs one command with admin (root) power. It will ask for your password.
```bash
sudo apt update
```

### `chmod` — "Change who can Read / Write / Run a file"
- `+x` = make a script runnable (executable).
- Numbers shortcut: `4` = Read, `2` = Write, `1` = Execute. So `755` = owner can do all (7), others can read & run (5).
```bash
chmod +x myscript.sh
chmod 755 myscript.sh
```

### `chown` — "Change the owner of a file"
```bash
sudo chown user:group notes.txt
```

### Managing User Accounts
```bash
sudo useradd -m alex                 # add a new user with a home folder
sudo passwd alex                     # set password for alex
sudo usermod -aG sudo alex           # give alex admin access
groups alex                          # see which groups alex is in
```

---

## 6. Checking Running Programs & System Health

### `ps`, `top`, and `htop` — "Task Manager for the terminal"
- `ps aux`: one-time snapshot of running programs.
- `top` / `htop`: live updating view of CPU and RAM usage (press `q` to quit).
```bash
ps aux
top
```

### `kill` and `killall` — "End Task"
```bash
kill 1234          # stop the program with Process ID (PID) 1234
killall sleep      # stop all programs named sleep
```

### `free`, `df`, and `du` — "Check RAM and Disk Space"
- `-h` = human-readable (shows MB/GB instead of raw bytes).
```bash
free -h            # free vs used RAM
df -h              # free vs used disk space
du -sh Documents/  # total size of one folder
```

### `systemctl` and `journalctl` — "Background Services & Logs"
```bash
systemctl status ssh   # check if SSH service is running
journalctl -xe         # view recent system errors/logs
```

### `uname` and `uptime`
```bash
uname -a           # OS and system version info
uptime             # how long the computer has been on
```

---

## 7. Internet & Remote Connections

```bash
ping google.com                          # check if internet works
ip a                                     # show your IP address
ss -tuln                                 # see which ports are open
curl -O [https://example.com/file.zip](https://example.com/file.zip)     # download a file
wget -c [https://example.com/file.zip](https://example.com/file.zip)     # download (and resume if dropped)
ssh user@server-ip                       # connect to a remote Linux computer
scp file.txt user@server-ip:/home/user/  # copy a file securely to a remote server
rsync -avz src/ user@server-ip:/backup/  # sync folders (only copies changes)
traceroute example.com                   # see network hops to a website
nslookup example.com                     # look up a website IP address
sudo ufw allow 80                        # allow web traffic (port 80) in firewall
```

---

## 8. Handy Shortcuts & Installing Software

### Daily Helpers
```bash
clear                      # wipe the screen (does not delete files)
echo "Hello Linux"         # print text on screen
history                    # see commands you ran earlier
alias ll="ls -la"          # create your own shortcut command
man ls                     # open the official help manual for ls (q to quit)
whatis sudo                # one-line summary of what a command does
whereis ls                 # find where a command is installed
cal                        # show this month calendar
date                       # show current date and time
export APP_ENV=dev         # set an environment variable
```

### Installing Software (Depends on Your Linux Version)
| Linux Family | Example Command |
| :--- | :--- |
| Ubuntu / Debian | `sudo apt install <package>` |
| Red Hat / CentOS / Fedora | `sudo yum install <package>` (or `dnf`) |
| Arch | `sudo pacman -S <package>` |

---

## 9. Common Beginner Mistakes & Fixes
1. **`command not found`:** You either made a typo, or the tool is not installed yet. Check with `which <command>` or install it with `sudo apt install <package>`.
2. **`Permission denied`:** Your user does not own the file or lacks permission. Check with `ls -l`, or run with `sudo` if it is an admin task.
3. **Deleted something by mistake with `rm`:** Linux does not have a Recycle Bin in the terminal. Use `rm -i` while learning so it asks first.
4. **Stuck inside `man` or `less` or `top`:** Press **`q`** to quit back to the prompt.

---

## 10. Quick Self-Check Quiz
- **Q1:** You want to see all files and folders in your current directory. Which command do you run? **A:** `ls`
- **Q2:** How do you check your current folder path? **A:** `pwd`
- **Q3:** What is the difference between `cp` and `mv`? **A:** `cp` makes a copy; `mv` moves or renames.
- **Q4:** How do you check free RAM in easy-to-read GB/MB? **A:** `free -h`
- **Q5:** How do you search for the word `"error"` inside `app.log`? **A:** `grep "error" app.log`