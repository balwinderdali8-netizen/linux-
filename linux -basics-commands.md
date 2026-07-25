# Linux Essential Commands

This file contains some essential Linux commands useful for beginners, DevOps learners, practical work, and interviews.

> **Important:** Expected output may vary depending on your system, user, directory, and files.

---

## 1. `pwd`

### Command Name
`pwd`

### Purpose
Displays the full path of the current working directory.

### Syntax
```bash
pwd
```

### Example
```bash
pwd
```

### Expected Output
```text
/home/ubuntu
```

### Important Options
`pwd` is normally used without options.

### Notes to Remember
- `pwd` means **Print Working Directory**.
- Use it whenever you are unsure about your current location.

---

## 2. `ls`

### Command Name
`ls`

### Purpose
Lists files and directories.

### Syntax
```bash
ls [options] [path]
```

### Example
```bash
ls -la
```

### Expected Output
```text
drwxr-xr-x 2 ubuntu ubuntu 4096 Jul 26 10:00 .
drwxr-xr-x 3 root   root   4096 Jul 26 09:00 ..
-rw-r--r-- 1 ubuntu ubuntu  120 Jul 26 10:00 notes.txt
```

### Important Options
- `-l` — long listing format
- `-a` — show hidden files
- `-h` — human-readable sizes
- `-R` — list directories recursively
- `-t` — sort by modification time

### Notes to Remember
- Hidden files begin with a dot, such as `.bashrc`.
- `ls -lah` is one of the most commonly used forms.

---

## 3. `cd`

### Command Name
`cd`

### Purpose
Changes the current directory.

### Syntax
```bash
cd [directory]
```

### Example
```bash
cd /var/log
```

### Expected Output
```text
No output if successful
```

### Important Options
- `cd ..` — move one directory up
- `cd ~` — move to the home directory
- `cd -` — move to the previous directory
- `cd /` — move to the root directory

### Notes to Remember
- `cd` is a shell built-in command.
- Use `pwd` after `cd` to confirm your location.

---

## 4. `mkdir`

### Command Name
`mkdir`

### Purpose
Creates a new directory.

### Syntax
```bash
mkdir [options] directory_name
```

### Example
```bash
mkdir -p projects/linux
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-p` — create parent directories when required
- `-v` — show a message for each created directory

### Notes to Remember
- Without `-p`, the command fails if the parent directory does not exist.
- `mkdir -p` does not show an error if the directory already exists.

---

## 5. `rmdir`

### Command Name
`rmdir`

### Purpose
Removes an empty directory.

### Syntax
```bash
rmdir [options] directory_name
```

### Example
```bash
rmdir oldfolder
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-p` — remove directory and empty parent directories
- `-v` — show removed directories

### Notes to Remember
- `rmdir` removes only empty directories.
- Use `rm -r` for non-empty directories, but use it carefully.

---

## 6. `touch`

### Command Name
`touch`

### Purpose
Creates an empty file or updates a file's timestamp.

### Syntax
```bash
touch [options] file_name
```

### Example
```bash
touch notes.txt
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-a` — change access time only
- `-m` — change modification time only
- `-c` — do not create the file if it does not exist

### Notes to Remember
- If the file does not exist, `touch` creates it.
- If it exists, its timestamp is updated.

---

## 7. `cat`

### Command Name
`cat`

### Purpose
Displays, combines, or creates text file content.

### Syntax
```bash
cat [options] [file]
```

### Example
```bash
cat notes.txt
```

### Expected Output
```text
Linux is an operating system.
```

### Important Options
- `-n` — show line numbers
- `-b` — number non-empty lines
- `>` — overwrite output into a file
- `>>` — append output to a file

### Notes to Remember
- `cat file1 file2 > combined.txt` merges files.
- Be careful with `>` because it overwrites existing content.

---

## 8. `less`

### Command Name
`less`

### Purpose
Displays a file one screen at a time.

### Syntax
```bash
less [file]
```

### Example
```bash
less /var/log/syslog
```

### Expected Output
```text
The file opens in an interactive viewer
```

### Important Options
- `/word` — search forward
- `n` — move to the next search result
- `q` — quit
- `g` — go to the beginning
- `G` — go to the end

### Notes to Remember
- `less` is better than `cat` for large files.
- It does not modify the file.

---

## 9. `head`

### Command Name
`head`

### Purpose
Displays the first lines of a file.

### Syntax
```bash
head [options] file
```

### Example
```bash
head -n 5 notes.txt
```

### Expected Output
```text
First five lines of notes.txt
```

### Important Options
- `-n 5` — show first 5 lines
- `-c 20` — show first 20 bytes

### Notes to Remember
- Default output is the first 10 lines.
- Useful for quickly checking large files.

---

## 10. `tail`

### Command Name
`tail`

### Purpose
Displays the last lines of a file.

### Syntax
```bash
tail [options] file
```

### Example
```bash
tail -f /var/log/syslog
```

### Expected Output
```text
New log entries appear continuously
```

### Important Options
- `-n 20` — show last 20 lines
- `-f` — follow new content in real time
- `-F` — follow by filename and retry

### Notes to Remember
- `tail -f` is widely used for live log monitoring.
- Press `Ctrl + C` to stop following.

---

## 11. `cp`

### Command Name
`cp`

### Purpose
Copies files and directories.

### Syntax
```bash
cp [options] source destination
```

### Example
```bash
cp -r project backup/
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-r` — copy directories recursively
- `-i` — ask before overwriting
- `-v` — display copied files
- `-p` — preserve permissions and timestamps
- `-a` — archive mode

### Notes to Remember
- Use `cp -r` for directories.
- `cp -a` is useful for backups.

---

## 12. `mv`

### Command Name
`mv`

### Purpose
Moves or renames files and directories.

### Syntax
```bash
mv [options] source destination
```

### Example
```bash
mv oldname.txt newname.txt
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-i` — ask before overwriting
- `-v` — show moved files
- `-n` — do not overwrite existing files

### Notes to Remember
- Moving within the same filesystem is usually fast.
- `mv` is also used to rename files.

---

## 13. `rm`

### Command Name
`rm`

### Purpose
Removes files and directories.

### Syntax
```bash
rm [options] file_or_directory
```

### Example
```bash
rm -r oldproject
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-r` — remove directories recursively
- `-f` — force removal without confirmation
- `-i` — ask before removal
- `-v` — show removed files

### Notes to Remember
- Deleted files usually do not go to a recycle bin.
- Be extremely careful with `rm -rf`.

---

## 14. `file`

### Command Name
`file`

### Purpose
Identifies the type of a file.

### Syntax
```bash
file file_name
```

### Example
```bash
file script.sh
```

### Expected Output
```text
script.sh: Bourne-Again shell script, ASCII text executable
```

### Important Options
- `-b` — brief output
- `-i` — show MIME type

### Notes to Remember
- Linux normally identifies files by content, not only by extension.
- Useful when a file has an unknown or misleading extension.

---

## 15. `find`

### Command Name
`find`

### Purpose
Searches for files and directories.

### Syntax
```bash
find [path] [conditions]
```

### Example
```bash
find /home -type f -name "*.txt"
```

### Expected Output
```text
/home/ubuntu/notes.txt
/home/ubuntu/docs/info.txt
```

### Important Options
- `-name` — search by name
- `-iname` — case-insensitive name search
- `-type f` — files only
- `-type d` — directories only
- `-user` — search by owner
- `-perm` — search by permissions
- `-mtime` — search by modification time
- `-exec` — run a command on results

### Notes to Remember
- Put wildcards inside quotes, such as `"*.log"`.
- `find` searches the live filesystem.

---

## 16. `grep`

### Command Name
`grep`

### Purpose
Searches text for a pattern.

### Syntax
```bash
grep [options] pattern [file]
```

### Example
```bash
grep -i "error" application.log
```

### Expected Output
```text
ERROR: Connection failed
```

### Important Options
- `-i` — ignore case
- `-n` — show line numbers
- `-v` — show non-matching lines
- `-r` — search recursively
- `-c` — count matching lines
- `-w` — match whole words
- `-E` — use extended regular expressions

### Notes to Remember
- `grep` is one of the most important troubleshooting commands.
- It works well with pipes.

---

## 17. `sort`

### Command Name
`sort`

### Purpose
Sorts lines of text.

### Syntax
```bash
sort [options] file
```

### Example
```bash
sort -n numbers.txt
```

### Expected Output
```text
2
10
25
100
```

### Important Options
- `-n` — numeric sort
- `-r` — reverse order
- `-u` — remove duplicate lines while sorting
- `-k` — sort by a specific field
- `-h` — sort human-readable sizes

### Notes to Remember
- Without `-n`, numbers are sorted as text.
- Original file is not modified unless output is redirected.

---

## 18. `uniq`

### Command Name
`uniq`

### Purpose
Removes or reports adjacent duplicate lines.

### Syntax
```bash
uniq [options] file
```

### Example
```bash
sort names.txt | uniq
```

### Expected Output
```text
Aman
Balwinder
Rahul
```

### Important Options
- `-c` — count occurrences
- `-d` — show duplicated lines only
- `-u` — show unique lines only

### Notes to Remember
- Duplicate lines must be next to each other.
- Usually use `sort file | uniq`.

---

## 19. `wc`

### Command Name
`wc`

### Purpose
Counts lines, words, characters, and bytes.

### Syntax
```bash
wc [options] file
```

### Example
```bash
wc -l users.txt
```

### Expected Output
```text
25 users.txt
```

### Important Options
- `-l` — count lines
- `-w` — count words
- `-c` — count bytes
- `-m` — count characters

### Notes to Remember
- Useful with pipes, for example `ps aux | wc -l`.
- `wc` means **Word Count**.

---

## 20. `chmod`

### Command Name
`chmod`

### Purpose
Changes file or directory permissions.

### Syntax
```bash
chmod [options] permissions file
```

### Example
```bash
chmod 755 script.sh
```

### Expected Output
```text
No output if successful
```

### Important Options
- Numeric mode: `755`, `644`, `600`
- Symbolic mode: `u+x`, `g-w`, `o+r`
- `-R` — apply recursively

### Notes to Remember
- Read = `4`, Write = `2`, Execute = `1`.
- `755` means owner has `rwx`; group and others have `r-x`.
- Use recursive permission changes carefully.

---

## 21. `chown`

### Command Name
`chown`

### Purpose
Changes the owner and group of a file or directory.

### Syntax
```bash
chown [options] owner:group file
```

### Example
```bash
sudo chown ubuntu:developers app.log
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-R` — apply recursively
- `--reference=file` — copy ownership from another file

### Notes to Remember
- Usually requires root or sudo privileges.
- `owner:group` changes both owner and group.

---

## 22. `chgrp`

### Command Name
`chgrp`

### Purpose
Changes the group ownership of a file or directory.

### Syntax
```bash
chgrp [options] group file
```

### Example
```bash
sudo chgrp developers project.txt
```

### Expected Output
```text
No output if successful
```

### Important Options
- `-R` — apply recursively
- `-v` — display changed files

### Notes to Remember
- Use `ls -l` to verify group ownership.
- The group must already exist.

---

## 23. `id`

### Command Name
`id`

### Purpose
Displays user ID, group ID, and group memberships.

### Syntax
```bash
id [username]
```

### Example
```bash
id ubuntu
```

### Expected Output
```text
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu),27(sudo)
```

### Important Options
- `-u` — show user ID only
- `-g` — show primary group ID only
- `-G` — show all group IDs
- `-n` — show names instead of numbers

### Notes to Remember
- UID `0` belongs to root.
- Useful when troubleshooting permission problems.

---

## 24. `whoami`

### Command Name
`whoami`

### Purpose
Displays the currently logged-in effective username.

### Syntax
```bash
whoami
```

### Example
```bash
whoami
```

### Expected Output
```text
ubuntu
```

### Important Options
`whoami` is normally used without options.

### Notes to Remember
- Useful after using `su` or `sudo`.
- It shows the effective user, not all logged-in users.

---

## 25. `sudo`

### Command Name
`sudo`

### Purpose
Runs a command with elevated privileges.

### Syntax
```bash
sudo command
```

### Example
```bash
sudo apt update
```

### Expected Output
```text
Package repository information is updated
```

### Important Options
- `sudo -i` — open a root login shell
- `sudo -u user command` — run as another user
- `sudo -l` — list permitted sudo commands

### Notes to Remember
- `sudo` means **Superuser Do**.
- Use elevated access only when necessary.

---

## 26. `ps`

### Command Name
`ps`

### Purpose
Displays running processes.

### Syntax
```bash
ps [options]
```

### Example
```bash
ps aux
```

### Expected Output
```text
USER       PID %CPU %MEM COMMAND
root         1  0.0  0.1 /sbin/init
ubuntu    1200  0.1  0.2 bash
```

### Important Options
- `aux` — show detailed processes for all users
- `-ef` — full-format listing
- `-u username` — show processes for a user

### Notes to Remember
- PID means **Process ID**.
- `ps` shows a snapshot, not continuously updating information.

---

## 27. `top`

### Command Name
`top`

### Purpose
Shows real-time process and system resource usage.

### Syntax
```bash
top
```

### Example
```bash
top
```

### Expected Output
```text
Real-time CPU, memory, load average, and process information
```

### Important Options
- `P` — sort by CPU
- `M` — sort by memory
- `k` — kill a process
- `q` — quit
- `1` — show individual CPU cores

### Notes to Remember
- `top` continuously updates.
- Press `q` to exit.

---

## 28. `kill`

### Command Name
`kill`

### Purpose
Sends a signal to a process.

### Syntax
```bash
kill [signal] PID
```

### Example
```bash
kill -15 2450
```

### Expected Output
```text
No output if the signal is sent successfully
```

### Important Options
- `-15` — SIGTERM, graceful termination
- `-9` — SIGKILL, force termination
- `-l` — list available signals

### Notes to Remember
- Try `kill -15` before using `kill -9`.
- Find the PID with `ps`, `top`, or `pgrep`.

---

## 29. `df`

### Command Name
`df`

### Purpose
Displays filesystem disk space usage.

### Syntax
```bash
df [options] [filesystem]
```

### Example
```bash
df -h
```

### Expected Output
```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1       20G  6.5G   13G  34% /
```

### Important Options
- `-h` — human-readable sizes
- `-T` — show filesystem type
- `-i` — show inode usage

### Notes to Remember
- `df` shows filesystem-level usage.
- A filesystem can run out of inodes even if free space remains.

---

## 30. `du`

### Command Name
`du`

### Purpose
Displays disk space used by files and directories.

### Syntax
```bash
du [options] [path]
```

### Example
```bash
du -sh /var/log
```

### Expected Output
```text
250M    /var/log
```

### Important Options
- `-h` — human-readable sizes
- `-s` — summary only
- `--max-depth=1` — show one directory level

### Notes to Remember
- `df` checks filesystem usage; `du` checks file and directory usage.
- Use `sudo du` when permission errors hide data.

---

## 31. `free`

### Command Name
`free`

### Purpose
Displays physical memory and swap usage.

### Syntax
```bash
free [options]
```

### Example
```bash
free -h
```

### Expected Output
```text
               total        used        free      available
Mem:            7.7G        2.1G        3.2G          5.1G
Swap:           2.0G          0B        2.0G
```

### Important Options
- `-h` — human-readable sizes
- `-m` — show values in MB
- `-s 2` — refresh every 2 seconds

### Notes to Remember
- Focus on the `available` column rather than only `free`.
- Linux uses unused RAM for cache.

---

## 32. `systemctl`

### Command Name
`systemctl`

### Purpose
Manages systemd services and system state.

### Syntax
```bash
systemctl action service_name
```

### Example
```bash
sudo systemctl status nginx
```

### Expected Output
```text
Active: active (running)
```

### Important Options
- `start` — start a service
- `stop` — stop a service
- `restart` — restart a service
- `status` — check status
- `enable` — start at boot
- `disable` — prevent start at boot
- `is-active` — check whether running
- `is-enabled` — check whether enabled

### Notes to Remember
- `active` and `enabled` mean different things.
- Active means running now; enabled means configured to start at boot.

---

## 33. `journalctl`

### Command Name
`journalctl`

### Purpose
Displays logs collected by systemd journal.

### Syntax
```bash
journalctl [options]
```

### Example
```bash
sudo journalctl -u nginx
```

### Expected Output
```text
Logs related to the nginx service
```

### Important Options
- `-u service` — logs for a service
- `-f` — follow logs live
- `-b` — logs from current boot
- `--since "1 hour ago"` — logs from a time period
- `-p err` — error-level logs

### Notes to Remember
- Very useful for service troubleshooting.
- Use `journalctl -xe` for recent detailed system errors.

---

## 34. `ip`

### Command Name
`ip`

### Purpose
Displays and manages network interfaces, addresses, and routes.

### Syntax
```bash
ip [object] [command]
```

### Example
```bash
ip address show
```

### Expected Output
```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 192.168.1.10/24
```

### Important Options
- `ip a` — show IP addresses
- `ip link` — show interfaces
- `ip route` — show routing table
- `ip neigh` — show neighbour table

### Notes to Remember
- `ip` is the modern replacement for many `ifconfig` tasks.
- `127.0.0.1` is the IPv4 loopback address.

---

## 35. `ping`

### Command Name
`ping`

### Purpose
Tests network reachability and measures response time.

### Syntax
```bash
ping [options] host
```

### Example
```bash
ping -c 4 google.com
```

### Expected Output
```text
4 packets transmitted, 4 received, 0% packet loss
```

### Important Options
- `-c 4` — send 4 packets
- `-i 2` — wait 2 seconds between packets
- `-W 3` — wait 3 seconds for a reply
- `-4` — use IPv4
- `-6` — use IPv6

### Notes to Remember
- Successful ping proves basic connectivity, but not that a web service is working.
- Some servers block ICMP, so ping may fail even when the server is reachable
