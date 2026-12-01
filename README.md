# **Ubuntu Linux Command Line & Git Exam**

This exam tests practical Ubuntu terminal skills, progressing from basic commands to advanced Linux administration, file permissions, Git workflows, and troubleshooting.

The emphasis is on understanding commands and solving real-world engineering problems rather than memorizing syntax.

**Instructions:** Write the actual terminal command for every practical question. Multiple commands are allowed unless otherwise specified. For troubleshooting questions, explain the cause and provide a solution.

Use a temporary workspace for practical testing. Do not experiment with destructive commands or permission changes on system directories or important repositories.

**Study note:** Each Bash answer is followed by an explanation and, where useful, common alternatives. Questions are independent scenarios; example filenames, IP addresses and remote URLs must be replaced as needed. Do not run destructive or administrative commands outside an authorized test environment.

## **Section A — Basic Linux commands**

10 questions · 10 marks

**Q1.** Display your current working directory.

```bash
pwd
```

**Explanation**

`pwd` (Print Working Directory) displays the absolute path of the current directory. Bash normally reports the logical path, which can include symbolic links.

**Common alternative:** `pwd -P` reports the physical path after resolving symbolic links.

**Q2.** List all files in the current directory, including hidden files, with their permissions, sizes and ownership.

```bash
ls -la
```

**Explanation**

`ls` lists directory entries. `-l` selects the long format (file type, permissions, hard-link count, owner, group, size, modification time and name). `-a` includes hidden entries, including `.` (current directory) and `..` (parent directory).

**Common alternative:** `ls -lah` adds human-readable sizes such as `4.0K` or `2M`; `ls -lA` includes hidden files but excludes `.` and `..`.

**Q3.** Create the following directory structure using a single command.

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── navigation/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── localization/  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;└── logs/

```bash
mkdir -p robot_ws/{src/{navigation,localization},config,logs}
```

**Explanation**

`mkdir` creates directories; `-p` creates missing parent directories and accepts existing directories without error. Bash brace expansion generates the four paths from the comma-separated alternatives; nested braces create both subdirectories of `src`.

**Common alternative:** `mkdir -p robot_ws/src/navigation robot_ws/src/localization robot_ws/config robot_ws/logs` uses one command with explicit paths. `ls -R robot_ws` verifies the structure.

**Q4.** Create three empty files using a single command:

- `main.cpp`  
- `config.yaml`  
- `README.md`

```bash
touch main.cpp config.yaml README.md
```

**Explanation**

`touch` creates each named file if it does not exist. If a file already exists, it updates its timestamps without erasing its content. The files are empty only when newly created. The arguments are separate filenames in the current directory.

**Q5.** Copy the entire `robot_ws` directory into a directory called `backup`.

```bash
mkdir -p backup
cp -r robot_ws backup/
```

**Explanation**

`mkdir -p backup` ensures that the destination is a directory. `cp` means copy; `-r` recursively copies directories and their contents. The result is `backup/robot_ws`.

**Common alternative:** `cp -a robot_ws backup/` uses archive mode, preserving symbolic links, timestamps and permissions where possible. Copying into an existing backup can replace files with matching names.

**Q6.** Rename `config.yaml` to `robot_config.yaml`.

```bash
mv config.yaml robot_config.yaml
```

**Explanation**

`mv` (move) takes a source and destination. Because both names are in the same directory, the operation renames the file. If the destination already exists, it may be overwritten.

**Common alternative:** `mv -i config.yaml robot_config.yaml` asks for confirmation before overwriting an existing file.

**Q7.** Display the last 20 lines of `system.log`.

```bash
tail -n 20 system.log
```

**Explanation**

`tail` displays the end of a file. `-n 20` selects the last 20 lines. If there are fewer than 20 lines, all available lines are displayed.

**Common alternative:** `tail -f system.log` continuously displays new lines as they are appended; press Ctrl+C to stop. This is useful for monitoring robot logs.

**Q8.** Display the absolute path of the Python 3 executable that your shell would run.

```bash
type -P python3
```

**Explanation**

`type` is a Bash built-in that identifies how a command is resolved. `-P` forces a search of the executable directories in `PATH`, rather than reporting aliases or shell functions. Normally this gives the Python executable path, for example `/usr/bin/python3`; a virtual environment may change it.

**Common alternatives:** `command -v python3` shows how Bash resolves the command (which can be an alias or function); `which python3` searches for an executable on `PATH`.

**Q9.** What is the difference between these commands?

```
cd /
cd ~
cd ..
cd -
```

```bash
cd /   # Root directory
cd ~   # Home directory
cd ..  # Parent directory
cd -   # Previous working directory
```

**Explanation**

`cd` (Change Directory) is a shell built-in. `/` is the filesystem root, `~` expands to the current user's home directory, `..` refers to the parent directory, and `-` uses the previous working directory (`OLDPWD`) and prints its path.

**Common alternative:** `cd` without arguments also returns to your home directory. Use `pwd` to confirm your location.

**Q10.** Display the manual and usage information for the `chmod` command.

```bash
man chmod
chmod --help
```

**Explanation**

`man` opens the manual page for a command. Use the arrow keys or Space to navigate and `q` to exit. `chmod --help` prints a shorter usage summary and available options directly in the terminal. `chmod` means change mode.

## **Section B — Intermediate Linux commands**

10 questions · 15 marks

**Q11.** Find all `.cpp` files inside your home directory, including its subdirectories.

```bash
find "$HOME" -type f -name '*.cpp'
```

**Explanation**

`find` searches a directory tree recursively. `$HOME` expands to your home directory. `-type f` restricts results to regular files; `-name '*.cpp'` matches names ending in `.cpp`. Single quotes stop Bash from expanding the wildcard before `find` receives it.

**Common alternative:** use `-iname '*.cpp'` instead of `-name` for case-insensitive filename matching.

**Q12.** Search recursively for the word `ERROR` inside all `.log` files in a directory, ignoring case.

```bash
grep -riw --include='*.log' 'ERROR' .
```

**Explanation**

`grep` searches text for a pattern. `-r` searches recursively, `-i` ignores case, and `-w` matches whole words. `--include='*.log'` limits the search to log files, and `.` is the starting directory. Output contains matching lines and, in recursive searches, their filenames.

**Common alternative:** add `-n` to show matching line numbers; omit `-w` if substring matches such as `ERROR_CODE` should also count.

**Q13.** Count the number of lines containing `WARNING` in `robot.log`.

```bash
grep -c 'WARNING' robot.log
```

**Explanation**

`grep -c` counts matching lines, not the total number of occurrences. A line containing `WARNING` twice contributes one to the count. Matching is case-sensitive unless `-i` is added.

**Common alternative:** `grep 'WARNING' robot.log | wc -l` counts the lines printed by `grep`. `grep -c` is simpler.

**Q14.** Explain the difference between:

```
echo "Robot started" > robot.log
echo "Robot started" >> robot.log
```

```bash
echo "Robot started" > robot.log   # Overwrite
echo "Robot started" >> robot.log  # Append
```

**Explanation**

`echo` writes text to standard output. Bash handles `>` and `>>` as redirections: `>` creates a file or truncates its previous content before writing; `>>` creates a missing file or appends to an existing file. Both write a newline after the message here. Use `>>` for ongoing logs when previous records must be preserved.

**Q15.** Execute a command and save its standard output and standard error into two separate files.

```
python3 navigation.py
```

Expected output files:

`output.log` and `errors.log`

```bash
python3 navigation.py > output.log 2> errors.log
```

**Explanation**

`python3 navigation.py` runs the script. Linux programs normally use file descriptor 0 for standard input, 1 for standard output, and 2 for standard error. `>` is shorthand for `1>`; `2>` redirects errors separately. Both output files are created or overwritten.

**Common alternative:** `python3 navigation.py >> output.log 2>> errors.log` appends instead. `python3 navigation.py > combined.log 2>&1` combines both streams into a single file; it does not meet the separate-files requirement.

**Q18.** Display the available disk space and the total size of the `robot_ws` directory in human-readable format.

```bash
df -h
du -sh robot_ws
```

**Explanation**

`df` reports filesystem capacity and free space; `-h` displays human-readable sizes. `du` estimates disk usage of a directory and its contents; `-s` gives only the total and `-h` makes it readable. They answer different questions: filesystem free space versus directory space consumed.

**Common alternative:** `df -h .` reports the filesystem containing the current directory. `du -h --max-depth=1 robot_ws` breaks usage down by immediate subdirectory.

**Q19.** Compress the `robot_ws` directory into `robot_backup.tar.gz`, then write the command to extract it.

```bash
tar -czf robot_backup.tar.gz robot_ws
tar -xzf robot_backup.tar.gz
```

**Explanation**

`tar` combines files into an archive. `-c` creates, `-x` extracts, `-z` uses gzip compression, and `-f` specifies the archive filename. Creation includes the whole `robot_ws` directory; extraction recreates it in the current directory. Extract in a fresh directory to avoid overwriting existing files.

**Common alternative:** `tar -tzf robot_backup.tar.gz` lists the archive without extracting; add `-C destination_directory` to extract into an existing destination.

**Q20.** Explain the purpose of each symbol and give an example.

| Symbol | Purpose |
| :---- | :---- |
| `\|` | ? |
| `&&` | ? |
| `\|\|` | ? |
| `&` | ? |
| `*` | ? |
| `$` | ? |

```bash
ls | wc -l             # Pipe output to the next command
mkdir test && cd test  # Run next command on success
cd missing || pwd      # Run next command on failure
sleep 10 &             # Run in background
ls *.cpp               # Wildcard matching
echo "$HOME"           # Expand a variable
```

**Explanation**

`|` connects the standard output of one command to the standard input of the next; `wc -l` counts lines. `&&` runs the next command only when the previous exit status is zero; `||` runs it only on failure. `&` starts a background job so the shell can accept another command. `*` is a shell glob matching zero or more characters in filenames (normally excluding leading dots). `$HOME` expands a variable; `$(command)` substitutes a command's output. Quote variable expansions when used as paths.

`jobs` lists jobs started by the current shell; `fg` brings a background job into the foreground.

## **Section C — Advanced Linux commands**

10 questions · 20 marks

**Q21. Finding large files**

Find all regular files larger than 500 MB inside `/home` and display their paths without displaying permission-denied errors.

```bash
find /home -type f -size +500000000c 2>/dev/null
```

**Explanation**

`find /home` searches under `/home`. `-type f` selects regular files, and `-size +500000000c` selects files larger than 500,000,000 bytes (`c` means bytes, `+` means strictly greater). `2>/dev/null` discards standard error, including permission-denied messages; it also hides other errors, so remove it when diagnosing a problem.

**Common alternative:** `-size +500M` uses GNU find's MiB units (1 MiB = 1,048,576 bytes), not decimal MB. Neither command bypasses access restrictions.

**Q22. Advanced filtering**

You have the following file, `robots.txt`:

```
robot1,active,80
robot2,inactive,30
robot3,active,95
robot4,active,65
robot5,inactive,20
```

Using terminal commands, display only the names of active robots whose battery level is greater than 70\.

Expected output:

```
robot1
robot3
```

```bash
awk -F, '$2 == "active" && $3 > 70 {print $1}' robots.txt
```

**Explanation**

`awk` processes text one record (normally one line) at a time. `-F,` sets the field separator to a comma. `$1`, `$2` and `$3` represent the robot name, status and battery value. == tests equality; `&&` requires both conditions; `> 70` excludes batteries exactly at 70. `{print $1}` prints only the name. The expected result is `robot1` and `robot3`.

**Q25. Symbolic and hard links**

Consider:

```
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

Which links will still work after deleting the original file? Explain why and describe the relationship between links and inodes.

```bash
# hardlink.txt still works; symlink.txt is dangling.
# Hard links share the same inode; a symbolic link stores a target path.
ls -li hardlink.txt symlink.txt
```

**Explanation**

An inode represents a filesystem object and its metadata; a directory entry maps a name to an inode. `ln original.txt hardlink.txt` creates another name for the same inode. `ln -s` creates a separate symbolic link that contains a target pathname. `rm` removes the original directory entry, not the data while another hard link exists. Consequently, the hard link remains usable but the symbolic link points to a missing path. `ls -li` displays inode numbers (`-i`) and long details (`-l`).

**Common alternative:** `readlink symlink.txt` displays the stored target path. Hard links normally cannot cross filesystems; symbolic links can.

**Q26. Network troubleshooting**

A ROS 2 application cannot communicate with another computer on the same network.

Write commands to check the local IP address, network interfaces, remote host connectivity, routing table and listening TCP/UDP ports.

```bash
ip -br address
ip link show
ping -c 4 REMOTE_IP
ip route
ss -tuln
```

**Explanation**

`ip -br address` shows interface names, states and addresses in brief format; `ip link show` displays network interfaces and link-layer details. `ping -c 4 REMOTE_IP` sends four ICMP echo requests (replace `REMOTE_IP` with the other computer's actual IP). `ip route` shows the routing table. `ss -tuln` displays listening/unconnected server sockets: `-t` TCP, `-u` UDP, `-l` listening, `-n` numeric addresses and ports.

**Common alternative:** `sudo ss -tulnp` adds process information where available. A successful ping does not guarantee ROS 2 DDS communication: domain IDs, discovery, multicast, firewall and network configuration may still matter. A failed ping can also result from ICMP filtering.

**Q27. Find and delete**

Write a command to find all `.log` files older than seven days inside `~/robot_ws/logs`.

First display the matching files, then write a separate command to delete them.

```bash
find ~/robot_ws/logs -type f -name '*.log' ! -newermt '7 days ago' -print
# Run only after checking the matches in your test workspace.
find ~/robot_ws/logs -type f -name '*.log' ! -newermt '7 days ago' -delete
```

**Explanation**

`find` searches the specified log directory recursively. `-type f` selects regular files, `-name '*.log'` limits the names, and `! -newermt '7 days ago'` selects modification times at or before the seven-day cutoff. `-print` lists matches; `-delete` removes them. Run the first command and inspect the results before even considering the second. Only use the actual test directory; do not delete real robot logs.

**Common alternative:** `-mtime +7` is often used for age filtering but counts completed 24-hour periods, so its boundary differs from the timestamp-based expression above.

**Q28. System resources**

Your Ubuntu computer becomes extremely slow while running Gazebo.

Write commands to identify:

- CPU consumption per process.  
- RAM consumption per process.  
- Available memory.  
- GPU utilization (NVIDIA).  
- Disk usage.  
- The five processes consuming the most memory.

```bash
ps aux --sort=-%cpu
ps aux --sort=-%mem
free -h
nvidia-smi
df -h
ps aux --sort=-%mem | head -n 6
```

**Explanation**

`ps aux` gives a snapshot of processes: `a` includes processes with terminals beyond your own, `u` selects user-oriented columns, and `x` includes processes without a terminal. `--sort=-%cpu` and `--sort=-%mem` sort descending by CPU and memory percentages. `free -h` reports memory, including the important `available` estimate. `nvidia-smi` reports NVIDIA GPU usage when compatible drivers are installed. `df -h` reports filesystem space. `head -n 6` keeps the header plus five process rows.


**Q29. Bash scripting**

Write a Bash script that checks whether a directory called `robot_ws` exists in the current working directory.

If it exists, create a compressed backup containing the current date in its filename. Otherwise, print an error message and return a nonzero exit status.

```bash
#!/bin/bash
if [ -d robot_ws ]; then
    tar -czf "robot_backup_$(date +%F).tar.gz" robot_ws
else
    echo "Error: robot_ws does not exist." >&2
    exit 1
fi
```

**Explanation**

`#!/bin/bash` selects Bash when the script is executed directly. `if [ -d robot_ws ]; then` tests whether the relative path is a directory. `date +%F` prints the date as YYYY-MM-DD; `$(...)` inserts it into the filename. `tar -czf` creates a gzip-compressed archive. `else` handles a missing directory, `>&2` sends the error message to standard error, `exit 1` signals failure, and `fi` closes the conditional. A tar failure also returns a nonzero status. A second backup on the same date can overwrite the first.

**To run the script:** save it as `backup.sh`, then use `bash backup.sh`. Alternatively, `chmod +x backup.sh` followed by `./backup.sh` runs it directly.

**Q30. Command analysis**

Explain every component of this command and its final output:

```
ps aux | sort -nrk 3 | head -n 5
```

How would you modify it to sort by memory usage instead of CPU usage?

```bash
# ps aux: list processes; |: pipe; sort -nrk 3: numeric, reverse, key 3 (%CPU).
# head -n 5: first five output lines; the header may affect the result.
ps aux | sort -nrk 4 | head -n 5
```

**Explanation**

`ps aux` prints process rows; column 3 is `%CPU` and column 4 is `%MEM`. The pipe sends this text to `sort`. In `-nrk 3`, `-n` means numeric sorting, `-r` reverses the order, and `-k 3` starts the sort key at column 3. `head -n 5` selects five lines, not necessarily five processes because the original header is also sorted. Changing the key to column 4 sorts by memory instead.

## **Section D — Linux permissions and ownership**

Very hard

10 questions · 25 marks

**Q31. Understanding permissions**

You execute `ls -l` and obtain:

\-rwxr-x---

Owner
**rwx**
Value \= ?

Group
**r-x**
Value \= ?

Others
 **---**
Value \= ?

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?

b. Can a member of the `robotics` group modify the file?

c. Can another user outside the group execute it?

d. What is the numerical representation of these permissions?

```bash
# Owner: rwx = 7 (read, write, execute).
# Group: r-x = 5 (read, execute); cannot modify the file.
# Others: --- = 0 (no permissions); cannot execute the file.
# Numeric permission: 750.
```

**Explanation**

The first character `-` identifies a regular file. The remaining nine characters are three groups (owner, group, others). `r` = read (4), `w` = write (2), `x` = execute (1), and `-` = absent (0). Add each group's values: 4+2+1 = 7, 4+1 = 5, and 0 = 0. Thus `750` grants full owner access and read/execute group access. Assuming normal discretionary permissions, group members cannot change file contents and other users cannot execute it. Directory permissions separately govern deletion and renaming.

**Q32. Permission conversion**

Complete the following table.

| Numeric permission | Symbolic permission |
| :---- | :---- |
| `755` | ? |
| `644` | ? |
| `700` | ? |
| `640` | ? |
| ? | `rwxrwx---` |
| ? | `rw-r-----` |
| ? | `r-xr-xr-x` |
| ? | `rw-------` |

```bash
# 755 = rwxr-xr-x
# 644 = rw-r--r--
# 700 = rwx------
# 640 = rw-r-----
# 770 = rwxrwx---
# 640 = rw-r-----
# 555 = r-xr-xr-x
# 600 = rw-------
```

**Q33. Setting specific permissions**

A file called `controller.py` must have the following permissions:

| User | Read | Write | Execute |
| :---- | :---- | :---- | :---- |
| Owner | Yes | Yes | Yes |
| Group | Yes | No | Yes |
| Others | Yes | No | No |

Write two commands to achieve this:

a. Using numerical permissions.

b. Using symbolic permissions.

```bash
chmod 754 controller.py
chmod u=rwx,g=rx,o=r controller.py
```

**Explanation**

`chmod` (change mode) modifies permission bits. `754` grants owner `7` (rwx), group `5` (r-x), others `4` (r--). In symbolic notation `u` is owner, `g` group, `o` others, and = sets each class exactly. Commas combine the operations in one command. The two commands are alternatives, not both required for a single change.

Use `ls -l controller.py` or `stat -c '%a' controller.py` to verify the result.

**Q34. Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.

b. Remove read permission from others.

c. Add write permission to the group.

d. What is the final numerical permission after all three operations?

```bash
chmod u+x filename
chmod o-r filename
chmod g+w filename
# Final permission: 760.
```

**Explanation**

`chmod u+x` adds owner execution; `chmod o-r` removes others' read permission; `chmod g+w` adds group write permission. `+` adds bits and `-` removes bits without replacing other existing bits. Starting at `644`, the modes become `744`, `740`, and finally `760`. Replace `filename` with the actual file name.

**Common alternative:** `chmod u+x,o-r,g+w filename` combines all three operations.

**Q35. Ownership and groups**

A directory has the following ownership:

```
drwxr-x--- root root robot_ws
```

You have a user called `developer` and a group called `robotics`.

Write commands to:

a. Change the owner to `developer`.

b. Change the group to `robotics`.

c. Apply ownership changes recursively.

d. Add `developer` to the `robotics` group without removing existing group memberships.

e. Verify that the user belongs to the group.

```bash
sudo chown developer robot_ws
sudo chgrp robotics robot_ws
sudo chown -R developer:robotics robot_ws
sudo usermod -aG robotics developer
id developer
```

**Explanation**

`sudo` runs a command with elevated privileges when authorized. `chown` changes the owner; `chgrp` changes the group. `chown -R developer:robotics robot_ws` changes both recursively. `usermod -aG` appends a supplementary group (`-a` append, `-G` groups); omitting `-a` can remove existing supplementary memberships. `id developer` shows the user's UID, primary and supplementary groups. A new login is normally needed for existing sessions to gain new group membership. Run administrative examples only in an authorized test VM.

**Q36. Directory permissions**

Consider the following directory:

```
drwxr--r-- ahmed robotics workspace
```

A member of the `robotics` group attempts to execute:

```
cd workspace
```

They receive:

```
Permission denied
```

Explain why this happens even though they have read permission.

Explain what read, write and execute permissions mean for a directory compared with a regular file.

```bash
# Directory: r = list names; w = modify entries; x = traverse/access entries.
# File: r = read contents; w = modify contents; x = execute.
# The group lacks directory execute permission, so cd fails.
chmod g+x workspace
```

**Explanation**

For a directory, read permits listing entry names, write permits creating/removing/renaming entries when combined with execute, and execute permits traversal and lookup of known names. For a regular file, read accesses its contents, write modifies its contents, and execute permits execution subject to the file format and other system restrictions. Since the group has `r--` but lacks `x`, `cd workspace` fails. `chmod g+x workspace` adds the missing traversal permission; it must be run by the owner or an authorized administrator.

**Q37. Recursive permission challenge**

You have the following project:

robot\_ws/  
&nbsp;&nbsp;&nbsp;&nbsp;├── src/  
&nbsp;&nbsp;&nbsp;&nbsp;│   ├── main.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── controller.cpp  
&nbsp;&nbsp;&nbsp;&nbsp;├── config/  
&nbsp;&nbsp;&nbsp;&nbsp;│   └── params.yaml  
&nbsp;&nbsp;&nbsp;&nbsp;└── scripts/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── start.sh  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── stop.sh

Configure permissions according to these requirements:

| Type | Required permission |
| :---- | :---- |
| All directories | `755` |
| Regular non-script files | `644` |
| Shell scripts | `755` |

Write commands that work regardless of how many nested directories or files exist.

Why would the following command be inappropriate?

```
chmod -R 755 robot_ws
```

```bash
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f ! -name '*.sh' -exec chmod 644 {} +
find robot_ws -type f -name '*.sh' -exec chmod 755 {} +
# chmod -R 755 also makes non-script files executable.
```

**Explanation**

`find -type d` selects directories and applies `755`. `-type f` selects regular files; `! -name '*.sh'` excludes shell-script filenames, and the last command selects them. `-exec chmod ... {} +` passes matched paths as arguments to `chmod` in batches; `{}` represents the paths. Quoting `*.sh` prevents early expansion by Bash. This assumes shell scripts are identified by the `.sh` extension, as in the question. `chmod -R 755` would unnecessarily mark source and configuration files executable. Apply the commands to a test project, not an entire real repository with special file modes.

**Q38. Understanding umask**

A user executes:

```
umask 027
touch test.txt
mkdir test_dir
```

Assuming normal file creation modes and no inherited ACLs:

a. What is the permission of `test.txt`?

b. What is the permission of `test_dir`?

c. Why are the permissions different?

d. How would you configure the default permissions so that only the owner has access?

```bash
# test.txt: 640 (0666 masked by 0027).
# test_dir: 750 (0777 masked by 0027).
# Regular files are normally created without execute permission.
umask 077
```

**Explanation**

`umask` removes permission bits from the mode requested when creating new files or directories. Ordinary files normally request `666` and directories `777`. Applying `027` gives `640` and `750`, respectively (bitwise masking, not general arithmetic subtraction). `umask 077` masks all group/other permissions, normally producing files with `600` and directories with `700`. It affects the current shell and its descendants, not existing files. Programs may request more restrictive modes; inherited default ACLs can change this behavior.

Run `umask` to inspect the current mask, or `umask -S` to display it symbolically.

**Q39. Special permissions**

Explain the following special Linux permissions:

| Permission | Numeric value | Purpose |
| :---- | :---- | :---- |
| SUID | `4000` | ? |
| SGID | `2000` | ? |
| Sticky bit | `1000` | ? |

Then explain these permission outputs:

```
-rwsr-xr-x
drwxrwsr-x
drwxrwxrwt
```

Why does `/tmp` normally have the sticky bit enabled?

```bash
# SUID (4000): executable runs with the file owner's effective UID.
# SGID (2000): executable uses file group; directories pass group to new entries.
# Sticky bit (1000): restricts deletion/renaming in shared directories.
# -rwsr-xr-x = 4755; drwxrwsr-x = 2775; drwxrwxrwt = 1777.
# /tmp: users cannot delete others' entries merely because /tmp is writable.
```

**Explanation**

SUID (set-user-ID, `4000`) allows a suitable executable to run with the owner's effective user ID. SGID (set-group-ID, `2000`) gives a suitable executable the file group's effective GID; on directories it makes new entries inherit the directory's group (and new subdirectories usually inherit SGID). The sticky bit (`1000`) limits deletion/renaming in a writable directory to the entry owner, directory owner or privileged user. Lowercase `s`/`t` means the corresponding execute bit is set; uppercase `S`/`T` means it is not. `/tmp` is shared and writable, so the sticky bit prevents ordinary users from deleting each other's entries just because they can write to the directory.


**Q40. Shared engineering workspace**

You are managing a robotics engineering team.

There are three users:

`ahmed`, `omar`, `sara`

Create a shared directory:

```
/opt/robot_project
```

Requirements:

- All three users belong to the `robotics` group.  
- All three can read, create and modify ordinary shared project files.  
- Other users cannot access the directory.  
- Newly created files inherit the `robotics` group.  
- Newly created ordinary files are group-writable by default.  
- New subdirectories remain accessible to the team.

Write all required administration commands. Consider ownership, SGID and default ACLs.

```bash
# Authorized administration in a disposable VM; users must already exist.
sudo apt install acl
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara
sudo mkdir -p /opt/robot_project
sudo chown root:robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project
sudo setfacl -m u::rwx,g::rwx,o::--- /opt/robot_project
sudo setfacl -d -m u::rwx,g::rwx,o::--- /opt/robot_project
getfacl /opt/robot_project
```

**Explanation**

`apt install acl` installs ACL tools if needed. `groupadd -f` creates the group or succeeds if it exists. Each `usermod -aG` adds a user without replacing their other groups. `mkdir -p` creates the shared path. `chown root:robotics` assigns ownership to root and the team group. `chmod 2770` sets SGID, full access for owner/group, and no access for others. `setfacl -m` modifies the access ACL; `-d -m` configures the default ACL inherited by new entries. `u::`, `g::`, and `o::` are the owning user, owning group and others entries. `getfacl` verifies access and default ACLs. New ordinary files requested with normal `0666` creation mode inherit group write access without execute; new directories normally inherit group traversal and SGID. Programs explicitly requesting restrictive permissions can still limit access. Users must exist and log in again for updated memberships.

Administrative scenario only: use a disposable VM. SGID alone does not ensure group-writable files; the default ACL addresses that requirement.

## **Section E — Git and real-world troubleshooting**

10 questions · 30 marks

**Q41. Git fundamentals**

Explain the differences between the following four areas.

**Working directory**

Which Git command?

**Staging area**

Which Git command?

**Local repository**

Which Git command?

**Remote repository**

Write the commands required to transfer changes from the working directory to the remote repository.

```bash
git add .                     # Working directory -> staging area
git commit -m "Update project" # Staging area -> local repository
git push origin main           # Local repository -> remote repository
```

**Explanation**

The working directory contains editable files. The staging area (index) records the snapshot selected for the next commit. The local repository stores commits and references in Git's database; the remote repository is the shared repository. `git add .` stages additions, changes and removals under the current directory (subject to ignore rules). `git commit -m` records the staged snapshot and a message. `git push origin main` sends local `main` commits to the remote named `origin`; it does not send uncommitted files.

**Common inspection commands:** `git status`, `git diff` (unstaged changes), `git diff --staged` (staged changes), and `git log --oneline` (commit history).

**Q42. Git repository setup**

You have an existing project in `~/robot_ws`.

Write commands to:

a. Initialize a Git repository.

b. Configure your Git username and email.

c. Stage all files.

d. Create your first commit.

e. Rename the current branch to `main`.

f. Connect it to a remote GitHub repository.

g. Push the branch and configure upstream tracking.

```bash
cd ~/robot_ws
git init
git config user.name "Your Name"
git config user.email "you@example.com"
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

**Explanation**

`cd` enters the existing project. `git init` creates the local repository (normally `.git`). `git config user.name` and `user.email` set commit authorship for this repository, not GitHub authentication. `git add .` stages project files; `git commit -m` creates a commit. `git branch -M main` force-renames the current branch to `main`. `git remote add origin` registers a remote URL (replace the example with your actual empty GitHub repository). `git push -u origin main` pushes and sets upstream tracking, enabling later plain `git push` and `git pull`.

**Common alternatives:** `git init -b main` selects the branch name at initialization; `git config --global user.name ...` sets a default across repositories. Review `git status` and `.gitignore` before staging. If `origin` already exists, inspect it rather than adding it again.

**Q43. Branch management**

Your repository contains a `main` branch.

Create a new branch called `feature/localization`, switch to it, commit your changes, push it to GitHub and then merge it into `main` locally.

Finally, delete the local feature branch.

```bash
git switch -c feature/localization
# Make your localization changes before staging.
git add .
git commit -m "Add localization"
git push -u origin feature/localization
git switch main
git merge feature/localization
git branch -d feature/localization
```

**Explanation**

`git switch -c` creates and checks out a new branch. After editing files, `git add .` stages the work and `git commit -m` saves it. `git push -u` publishes the branch and sets tracking. `git switch main` returns to the main branch; `git merge feature/localization` integrates the feature (fast-forward or merge commit, depending on history). `git branch -d` safely deletes the local branch after merging. The remote feature branch remains, and local merging does not publish the updated `main` automatically.


**Q44. Git merge conflicts**

Two engineers modify the same line in `controller.cpp`.

Git produces:

```
<<<<<<< HEAD
double max_speed = 1.0;
=======
double max_speed = 2.0;
>>>>>>> feature/navigation
```

Explain:

a. What happened?

b. What does `HEAD` represent here?

c. How do you resolve the conflict if the correct value is `1.5`?

d. What commands complete the merge?

e. How can you abort the merge before completing it?

```bash
# Both branches changed the same line; HEAD is the current branch's version.
nano controller.cpp
# Replace the conflict block with: double max_speed = 1.5;
git add controller.cpp
git commit -m "Resolve merge conflict"
# Alternative, before committing: git merge --abort
```

**Explanation**

Git could not automatically reconcile incompatible changes to the same region. The text between `<<<<<<< HEAD` and ======= is the current branch's version; the section after ======= is the incoming version. `nano` opens the file for manual editing (Ctrl+O, Enter to save; Ctrl+X to exit). Replace the entire conflicting block, including the markers, with the agreed line. `git add` marks the resolution as staged; `git commit` completes the merge after all conflicts are resolved. `git merge --abort` is an alternative to resolving and committing, not a command to run after the merge is complete.


**Q45. Git reset and revert**

Consider the following commit history:

Explain what happens to the commit history, staging area and working directory when executing each command independently:

```
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert HEAD
```

Which approach is preferable when commit D has already been pushed to a shared branch? Why?

```bash
# --soft: moves HEAD; keeps staging area and working tree unchanged.
# --mixed: moves HEAD; resets staging area; keeps working tree unchanged.
# --hard: moves HEAD; resets staging area and tracked working tree.
# revert: creates a new commit undoing HEAD without rewriting history.
# For shared commit D, prefer:
git revert HEAD
```

**Explanation**

Assume the current branch ends at commit D, with parent C, and the working tree starts clean. `HEAD~1` refers to the first parent of HEAD. Reset moves the current branch back to C: `--soft` leaves D's snapshot in the index and working tree (D's changes remain staged); `--mixed` resets the index to C (D's changes remain unstaged); `--hard` also resets tracked working files to C, discarding local tracked changes and potentially obstructing untracked files. `git revert HEAD` instead creates a new commit that reverses D, normally leaving a clean index/working tree after success. It preserves D in shared history and is preferable for an already-pushed shared commit. Each scenario must start independently; do not run the resets in sequence.

The original history diagram is missing. This explanation uses only the stated D and its assumed parent C. `git revert` may need conflict resolution or a mainline parent for a merge commit.

**Q46. Git stash**

You are working on `feature/slam`. Your changes are incomplete and include untracked files.

Your team leader asks you to immediately fix a bug on `main`.

Write a Git workflow that temporarily saves your current work, switches branches, fixes and commits the bug, returns to your original branch and restores your unfinished work.

Explain the difference between:

```
git stash apply
git stash pop
```

```bash
git stash push -u -m "Unfinished SLAM work"
git switch main
nano path/to/buggy_file
git add path/to/buggy_file
git commit -m "Fix bug"
git switch feature/slam
git stash pop
# apply: restores stash and keeps it; pop: drops it after successful application.
```

**Explanation**

`git stash push -u -m` temporarily saves tracked changes plus untracked files (`-u`), with a descriptive message (`-m`). Ignored files are not included. `git switch main` changes branches; edit the actual buggy file, stage it, and commit the fix. Switch back to `feature/slam`, then `git stash pop` restores the latest stash and removes its entry only if application succeeds. `git stash apply` restores changes while retaining the stash. Conflicts may need manual resolution; `--index` attempts to restore the original staged state as well.

**Common commands:** `git stash list` shows saved entries; `git stash show -p stash@{0}` inspects one. Replace the example file path with the real file.

**Q47. Git merge vs rebase**

Consider the following commit history:

Draw the resulting commit history for each scenario independently, starting from the diagram above.

Scenario A:

```
git switch main
git merge feature
```

Scenario B:

```
git switch feature
git rebase main
```

Explain which approach rewrites commit history and why rebasing a shared branch can cause problems.

```bash
# Original diagram missing; exact resulting graphs cannot be determined.
# A: merge preserves existing commits; may create a merge commit.
# B: rebase replays feature-only commits on main with new commit IDs.
# Rebasing shared commits can disrupt collaborators' histories.
# After either scenario (run independently):
git log --graph --oneline --all
```

**Explanation**

`git merge feature` integrates the feature into `main` while preserving the existing commit identities. If branches have diverged, a normal merge creates a commit with two parents; if `main` is an ancestor, a fast-forward may be possible. `git rebase main` replays feature-only commits on top of `main`, usually creating new commit IDs when the base changes. Rebasing published commits can leave collaborators with incompatible histories and duplicated work. `git log --graph --oneline --all` visualizes branches and commits.

The original diagram is missing. For illustration only, assume both branches diverged from B, with C on main and D/E on feature:

```text
Before:   A---B---C          main
               \---D---E     feature

Merge:    A---B---C------M   main
               \---D---E/    feature at E

Rebase:   A---B---C---D'---E' feature
                  ^ main
```

The scenarios are independent, and the exact original answer cannot be reconstructed without its diagram.

**Q48. GitHub authentication and permissions**

You attempt to push to a company repository:

```
git push origin feature/navigation
```

You receive:

```
remote: Permission to company/robotics.git
denied to developer.

fatal: unable to access repository:
The requested URL returned error: 403
```

Answer the following:

a. What are the possible causes of this error?

b. What is the difference between authentication and authorization?

c. How can you verify the configured remote URL?

d. Can you use your GitHub account password to authenticate Git operations over HTTPS?

e. How would you configure authentication using a personal access token or SSH?

f. Does successful authentication automatically give you write access to the repository?

g. Would executing `sudo git push` solve this problem? Explain.

```bash
# 403: wrong account, missing write access, token scope/SSO or repository policy.
# Authentication = identity; authorization = granted access.
git remote -v
# HTTPS: use a personal access token as the password, not the account password.
git push origin feature/navigation
# SSH alternative: create a key if you do not already have one.
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
# Add the public key to GitHub before testing.
ssh -T git@github.com
git remote set-url origin git@github.com:company/robotics.git
git push origin feature/navigation
# Authentication alone does not grant write access; sudo does not grant it.
```

**Explanation**

HTTP 403 indicates that access is refused. Possible causes include the wrong account, insufficient repository permissions, token permissions or organization SSO restrictions. Authentication establishes identity; authorization determines allowed operations. `git remote -v` shows fetch/push URLs. For HTTPS, a personal access token (with appropriate repository access) can be supplied when Git asks for a password, rather than the GitHub account password. Do not put tokens in URLs or commit them. `ssh-keygen -t ed25519 -C` creates an SSH key pair with an identifying comment; do not overwrite an existing key. `cat` displays only the public `.pub` key, which is added to GitHub. `ssh -T` tests authentication without opening an interactive shell. `git remote set-url` switches the repository to SSH; the subsequent `git push` still requires authorization. HTTPS and SSH are alternative methods. `sudo` changes the local execution user, not GitHub permissions.

**Common alternative:** GitHub CLI's `gh auth login` provides an interactive authentication workflow if installed. A correct SSH identity alone does not imply repository write access.

**Q49. Recovering lost commits**

You accidentally execute:

```
git reset --hard HEAD~3
```

You discover that the three removed commits contained important work.

Assuming the commits are still available locally:

a. How can you find their commit hashes?

b. How can you recover them?

c. Can Git also recover uncommitted changes discarded by `git reset --hard`?

d. What is the difference between `git log` and `git reflog`?

```bash
git reflog
git branch recovered OLD_TIP_HASH
# Replace <OLD_TIP_HASH> with the commit hash before the reset.
# To restore the current branch, if the recovered tip is a descendant:
git merge --ff-only recovered
# Uncommitted discarded changes are generally not recoverable through Git.
# log: reachable commit history; reflog: local reference movement history.
```

**Explanation**

`git reflog` records recent local movements of HEAD and other references, including resets. Identify the commit that was the branch tip immediately before the reset. `git branch recovered OLD_TIP_HASH` creates a protective branch pointing at that commit (replace the placeholder with its real hash). `git merge --ff-only recovered` restores the current branch if the recovered tip is a descendant; otherwise it refuses instead of creating a merge. `git log` shows reachable commit history; `git reflog` can show commits no longer reachable from the current branch, until entries/objects expire. Never-committed and never-staged content discarded by a hard reset is generally unavailable through Git; previously staged objects may sometimes be recoverable, but not reliably.


**Q50. Final troubleshooting challenge**

You join a robotics project and encounter the following problems:

```
$ ls -ld robot_ws
drwx------  root root  robot_ws

$ cd robot_ws
bash: cd: robot_ws: Permission denied
```

Assume you have authorized `sudo` access. After fixing the directory access, you encounter:

```
$ ./scripts/start.sh
bash: ./scripts/start.sh: Permission denied
```

After fixing the script:

```
$ git push origin main
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```

After resolving the branch synchronization issue:

```
$ git status
Changes not staged for commit:
    modified: config/params.yaml

Untracked files:
    build/
    install/
    log/
```

Your objectives:

1. Fix the project ownership and permissions without using `chmod 777`.  
2. Make the startup script executable.  
3. Synchronize your local Git branch with the remote without losing existing work.  
4. Prevent `build/`, `install/` and `log/` from being tracked.  
5. Commit only the intended configuration and repository-management changes.  
6. Successfully push your changes, assuming you have the required remote authorization.  
7. Explain why using `sudo` for every command or force-pushing to `main` is considered bad practice.

Provide the complete sequence of commands and explain your decisions.

```bash
# Authorized ownership repair for this project only.
sudo chown -R "$(id -un):$(id -gn)" robot_ws
chmod u+rwx robot_ws
cd robot_ws
chmod u+x scripts/start.sh
git fetch origin
git merge --autostash origin/main
# Resolve any conflicts before proceeding.
printf '\n/build/\n/install/\n/log/\n' >> .gitignore
git add config/params.yaml .gitignore scripts/start.sh
git diff --cached
git commit -m "Update configuration and repository settings"
git push origin main
# sudo may create root-owned files; force-push can overwrite shared history.
```

**Explanation**

`id -un` prints your username and `id -gn` your primary group; command substitution inserts them into `chown -R`, transferring ownership of the specified project to you. This is appropriate only if you are authorized to own the entire project; for a real shared project preserve the agreed team ownership. `chmod u+rwx` restores owner access to the top-level directory; `cd` enters it and `chmod u+x` makes the startup script executable by its owner. `git fetch origin` retrieves remote refs without integrating them. `git merge --autostash origin/main` temporarily saves tracked local changes if needed, merges the remote branch, and reapplies them; check `git status` and resolve any conflicts before continuing. Untracked files can still obstruct a merge, so protect valuable work separately. `printf` appends root-relative directory patterns to `.gitignore` (`\n` represents a newline). This does not untrack already tracked files, but the exercise states these directories are untracked. `git add` stages only the named configuration, ignore file and intended startup script permission change. `git diff --cached` reviews staged changes before committing. `git push origin main` publishes the local main if authorized. Running Git with `sudo` can produce root-owned files and use the wrong credentials; force-pushing can overwrite shared branch history.

