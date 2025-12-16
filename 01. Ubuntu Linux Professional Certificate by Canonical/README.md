# Ubuntu Linux Professional Certificate by Canonical

## 📚 Overview

This repository contains comprehensive study materials for the Ubuntu Linux Professional Certificate by Canonical. The content is organized into four main courses covering Linux command line fundamentals, operating system basics, storage management, and user/group management.

## 📋 Table of Contents

- [Syllabus](#syllabus)
- [Course 1: Learning Linux Command Line](#course-1-learning-linux-command-line)
- [Course 2: Ubuntu Linux Operating System Basics](#course-2-ubuntu-linux-operating-system-basics)
- [Course 3: Ubuntu Linux Storage Management](#course-3-ubuntu-linux-storage-management)
- [Course 4: Ubuntu Linux User and Group Management](#course-4-ubuntu-linux-user-and-group-management)

---

## 📖 Syllabus

### Course 1: Learning Linux Command Line

1. **Introduction**

   - Learning Linux command line
   - What you should know
   - A Quick Intro to Linux
2. **Setting up your Environment**

   - Creating a Linux virtual machine
   - Following along on other platforms
   - Using GitHub Codespaces with this course
3. **Command Line Basics**

   - What is Command Line
   - Understand how commands are structured
   - Write commands in a shell at the prompt
   - Finding Help for Commands
   - Helpful keyboard shortcuts in the terminal
4. **Files Directories and Permissions**

   - The Linux File System
   - Understanding File Paths
   - Navigating the File System
   - Create and remove directories
   - Copy, move, and delete files and directories
   - Find files from the Command Line
   - Understand user roles and sudo
   - Understanding File Permission
   - Modify File Permission
   - Create hard and symbolic links
5. **Command Command Line Tasks and Tools**

   - The Unix philosophy
   - Use pipes to connect commands together
   - View text files with cat, head, tail, and less
   - Search for text in files and streams with grep
   - Manipulate text with awk, sed, and sort
   - Edit text with Vim
   - Edit text with nano
   - Working with tar and zip archives
   - Output redirection
   - Exploring environment variables and PATH
6. **Advance Topics**

   - Find information about your Linux distribution
   - Find system hardware and disk information
   - Install and update software with a package manager
7. **Conclusion**

   - Next Steps

### Course 2: Ubuntu Linux Operating System Basics

1. **Introduction**

   - Welcome
   - Environment Setup
2. **Booting and Starting Up**

   - Booting the System
   - Configuring and modifying the BootLoader
   - Manage the Startup Process
   - Update the Kernel
   - Change Kernel Parameters
3. **Software and Updates**

   - Updating Softwares
   - Installing From Source
   - Understanding Shared Libraries
   - Explore App Armor
4. **Resources and Reports**

   - Examine Resource Utilization
   - Working With Processes
   - Explore Resource Bottlenecks
   - Explore System Hardware
   - Upgrade or Add Hardware
   - Explore System Log Files
   - Monitor security and audit the system
   - System usage reporting
5. **Automation And Scheduling**

   - Scheduling and Verify Tasks
   - Configuration management and automation
6. **Recovery and Support**

   - Consider a disaster recovery plan
   - Train team members and document changes
   - Incident management
7. **Conclusion**

   - Summary

### Course 3: Ubuntu Linux Storage Management

1. **Introduction**

   - Welcome
   - Understanding storage terminology
   - Lab Setup
2. **Working with Partitions and File Systems**

   - Explore and identify block devices
   - Create and modify partitions
   - Create, modify, and mount filesystems
   - Create and mount an encrypted partition
   - Configure disk mounting
   - Mount volumes on demand
   - Reconfigure swap space
   - Create redundant storage with RAID
3. **Logical Volume Management**

   - Understanding LVM
   - Creating a physical volume, volume group, and logical volume
   - Extending a volume group and logical volume
   - Migrating and replace a physical volume
4. **File System Security and Backups**

   - Access Control Lists
   - Exploring disk quotas
   - Diagnosing file access issues
   - Backup Data
5. **Conclusions**

   - Next Steps

### Course 4: Ubuntu Linux User and Group Management

1. **Introduction**

   - Welcome
   - Users and groups
   - Environment Setup
2. **Local Users and Groups**

   - Create user accounts
   - Modify and delete user accounts
   - Create and modify groups
   - Home folder templating and global environment configuration
   - Configure and monitor user resources
   - Configure permissions to allow group collaboration
   - Granting users and groups sudo access
3. **Authentication Tools**

   - Explore pluggable authentication modules (PAM)
   - Use LDAP for user authentication
   - Authenticate clients with Kerberos
4. **Conclusions**

   - Tools for exploring user logins
   - Next steps

---

## 🖥️ Course 1: Learning Linux Command Line

### 1. Introduction

**No specific commands** - Introductory content

### 2. Setting up your Environment

**No specific commands** - Setup instructions

### 3. Command Line Basics

#### What is Command Line

- No specific commands - Conceptual lesson

#### Understand how commands are structured

- **Pattern**: `command [options] [arguments]`
- **Options**: Start with `-` (short) or `--` (long)
- **Arguments**: Files, paths, or other data the command operates on
- Examples: `ls`, `ls -l`, `ls -a`, `ls -h`, `ls -lah`, `grep -i`

#### Write commands in a shell at the prompt

```bash
ls                    # List directory contents (basic)
ls -l                 # List directory contents with long format (detailed listing)
clear                 # Clear the terminal screen
pwd                   # Print working directory (show current location)
date                  # Display current date and time
```

#### Finding Help for Commands

```bash
man <command>         # Display manual page (comprehensive documentation) for a command
<command> --help      # Show brief help information for a command
help                  # Show help for Bash built-in commands
apropos <keyword>     # Search for commands by keyword in their descriptions
man -k <keyword>      # Alternative to apropos (same function)
```

#### Helpful keyboard shortcuts in the terminal

- **Ctrl+C**: Cancel current command
- **Ctrl+D**: Exit/logout
- **Ctrl+L**: Clear screen
- **Ctrl+A**: Move to beginning of line
- **Ctrl+E**: Move to end of line
- **Ctrl+U**: Delete to beginning of line
- **Ctrl+K**: Delete to end of line
- **Tab**: Auto-complete
- **Up/Down arrows**: Command history

### 4. Files Directories and Permissions

#### The Linux File System

```bash
file <filename>       # Determine the type of a file
stat <filename>       # Display detailed information about a file
ls /                  # List contents of root directory
ls /home              # List user home directories
ls /etc               # List configuration files directory
ls /bin               # List basic system binaries
ls /usr/bin           # List user binaries
~                     # Tilde represents current user's home directory
```

#### Understanding File Paths

- **Absolute paths**: Start with `/` (e.g., `/home/username/Documents`)
- **Relative paths**: Relative to current directory (e.g., `Documents/file.txt`)
- **Home directory**: `~` or `$HOME`
- **Current directory**: `.`
- **Parent directory**: `..`

#### Navigating the File System

```bash
cd <directory>        # Change to specified directory
cd                    # Change to home directory
cd ~                  # Change to home directory (explicit)
cd -                  # Change to previous directory
cd ..                 # Change to parent directory (one level up)
cd ../..              # Change up two directory levels
pwd                   # Print working directory (show current location)
ls                    # List contents of current directory
ls -R                 # List directory contents recursively (all subdirectories)
ls -R <directory>     # List specific directory recursively
cd "directory name"   # Change to directory with spaces (using quotes)
cd directory\ name   # Change to directory with spaces (escaping space)
```

#### Create and remove directories

```bash
mkdir <name>          # Create a directory in current working directory
mkdir <path>          # Create a directory at specified path
mkdir dir1 dir2 dir3  # Create multiple directories at once
mkdir -p <path>       # Create directory and all parent directories if needed
rmdir <name>          # Remove an empty directory
rmdir <path>          # Remove empty directory at specified path
rmdir dir1 dir2 dir3  # Remove multiple empty directories
rm -r <directory>     # Remove directory and all contents (recursive)
```

#### Copy, move, and delete files and directories

```bash
cp <source> <destination>              # Copy file to new location or name
cp file.txt newfile.txt                # Create copy with different name
cp file.txt /path/to/directory/        # Copy file to different directory (keeps name)
cp file.txt /path/to/directory/newname.txt  # Copy file with new name to directory
mv <source> <destination>              # Move file to new location or rename
mv file.txt directory/                 # Move file to directory
mv oldname.txt newname.txt             # Rename file
mv file.txt .                         # Move file to current directory
mv *.txt directory/                   # Move all .txt files to directory (wildcard)
rm <filename>                         # Delete a file (permanent, no undo)
rm file1 file2 file3                 # Delete multiple files
rm *.txt                              # Delete all .txt files (wildcard)
rm poems?.txt                         # Delete files matching pattern (one character)
rm -r <directory>                     # Delete directory and all contents (recursive)
rm -r directory/                      # Remove entire directory structure
*                                     # Wildcard: matches any number of characters
?                                     # Wildcard: matches exactly one character
.                                     # Represents current directory
```

#### Find files from the Command Line

```bash
find <path> -name <pattern>           # Find files by name pattern
find . -name "*.txt"                  # Find all .txt files in current directory
find /home -name "file*"              # Find files starting with "file" in /home
find <path> -type f                   # Find only files
find <path> -type d                   # Find only directories
find <path> -size +100M               # Find files larger than 100MB
find <path> -mtime -7                   # Find files modified in last 7 days
find <path> -user <username>          # Find files owned by user
locate <pattern>                      # Find files using database (faster)
updatedb                              # Update locate database
which <command>                       # Find location of executable
whereis <command>                      # Find binary, source, and manual page
```

#### Understand user roles and sudo

```bash
whoami                                # Display current username
id                                    # Display current user ID and groups
sudo <command>                        # Execute command as superuser
sudo -i                               # Start interactive root shell
sudo -u <user> <command>              # Execute command as specific user
su                                    # Switch to root user
su -                                  # Switch to root with login environment
su <username>                         # Switch to another user
exit                                  # Exit current shell/session
```

#### Understanding File Permission

```bash
chmod 644 <file>                      # Set permissions: owner rw-, group r--, others r--
chmod 755 <file>                      # Set permissions: owner rwx, group r-x, others r-x
chmod 700 <file>                      # Set permissions: owner rwx, group ---, others ---
chmod u+x <file>                      # Add execute permission for owner (symbolic)
chmod g=r <file>                      # Set group permissions to read only (symbolic)
chmod o-rwx <file>                    # Remove all permissions from others (symbolic)
chmod a=rwx <file>                    # Set all (user, group, others) to rwx (symbolic)
chmod +x <file>                       # Add execute permission for all (no prefix = all)
ls -l                                 # List files with permission strings visible
```

#### Modify File Permission

```bash
chmod 644 <file>                      # Set permissions to rw-r--r-- (remove execute)
chmod 755 <file>                      # Set permissions to rwxr-xr-x (common for executables)
chmod 244 <file>                      # Set permissions to -w-r--r-- (unusual: owner write only)
chmod a-x <file>                      # Remove execute permission from all (symbolic)
chmod -x <file>                       # Remove execute from all (shorthand, no prefix = all)
chmod u-r <file>                       # Remove read permission from owner (symbolic)
chmod u+x <file>                      # Add execute permission for owner (symbolic)
chmod +x <file>                       # Add execute permission for all
sudo chown <user> <file>              # Change file owner (requires sudo)
sudo chown root <file>                # Change owner to root user
sudo chown user:group <file>          # Change both owner and group
chgrp <group> <file>                  # Change file group
touch <file>                          # Create empty file (or update timestamp)
ls -l <file>                          # List file with detailed permissions and ownership
stat <file>                           # Show detailed file information including permissions
```

#### Create hard and symbolic links

```bash
ln <target> <linkname>                # Create hard link
ln -s <target> <linkname>             # Create symbolic (soft) link
ln -s /path/to/file symlink           # Create symbolic link to file
ln -s /path/to/dir symdir             # Create symbolic link to directory
readlink <link>                       # Display target of symbolic link
ls -l                                 # Show links (symbolic links show -> target)
```

### 5. Command Command Line Tasks and Tools

#### The Unix philosophy

- No specific commands - Conceptual lesson about Unix design principles

#### Use pipes to connect commands together

```bash
command1 | command2                  # Pipe output of command1 to input of command2
echo "text" | wc                      # Send text to word count command
cat file.txt | grep pattern          # Search for pattern in file using pipe
command1 | command2 | command3        # Chain multiple commands with pipes
wc                                    # Word count (lines, words, characters)
|                                     # Pipe character (vertical bar)
```

#### View text files with cat, head, tail, and less

```bash
cat <file>                            # Display entire file contents
cat -n <file>                         # Display file with line numbers
head <file>                           # Display first 10 lines of file
head -n<N> <file>                     # Display first N lines of file
tail <file>                           # Display last 10 lines of file
tail -n<N> <file>                     # Display last N lines of file
less <file>                           # Interactive pager for viewing file (page by page)
cat <file> | less                      # Display file in less pager via pipe
cat <file> | head -n5                 # Display first 5 lines via pipe
cat <file> | tail -n5                 # Display last 5 lines via pipe
cat <file> | cat -n | tail -n5       # Number all lines, then show last 5
cat <file> | tail -n5 | cat -n        # Show last 5 lines, then number them
```

#### Search for text in files and streams with grep

```bash
grep "pattern" <file>                 # Search for pattern in file (case-sensitive)
grep -i "pattern" <file>              # Case-insensitive search
grep -n "pattern" <file>               # Search and show line numbers
grep -v "pattern" <file>              # Show lines that DON'T match (invert)
grep -vi "pattern" <file>             # Case-insensitive invert match
grep -E "pattern" <file>              # Use extended regular expressions
grep -E "[abc]" <file>                # Match any character in brackets (character class)
grep -E "\w{6,}" <file>               # Match words 6+ characters (regex example)
command | grep "pattern"              # Filter command output with grep
cat file.txt | grep "pattern"        # Search file contents via pipe
grep "pattern" file1 file2            # Search multiple files
```

#### Manipulate text with awk, sed, and sort

```bash
awk '{print $2}' <file>                # Print second column (field) from file
awk '{print $1, $3}' <file>           # Print first and third columns
awk '{print "Label:", $2}' <file>     # Print column with label text
awk '{print $2 "\t" $1}' <file>       # Print columns with tab separator, reordered
sed 's/old/new/' <file>                # Substitute first occurrence of "old" with "new"
sed 's/pattern/replacement/' <file>   # Find and replace pattern
sort <file>                           # Sort file alphabetically by first character
sort -k2 <file>                       # Sort by second column (key)
sort -k2 -n <file>                    # Sort by second column numerically
sort -n <file>                      # Sort numerically (by first field)
sort -u <file>                        # Sort and show only unique lines (remove duplicates)
rev <file>                            # Reverse characters in each line
tac <file>                            # Reverse order of lines (last line first)
tr 'a' 'A' < file.txt                 # Translate characters (example: a to A)
awk '{print $2}' file.txt | sort -n   # Extract column and sort numerically
```

#### Edit text with Vim

```bash
vim <file>                            # Open file in Vim editor
vi <file>                             # Open file in Vi editor
# Vim modes:
# - Normal mode: ESC (default mode)
# - Insert mode: i, a, o, O
# - Command mode: : (colon)
# - Visual mode: v
# Basic commands:
# - i: Insert before cursor
# - a: Insert after cursor
# - o: Insert new line below
# - O: Insert new line above
# - :w: Save file
# - :q: Quit
# - :wq: Save and quit
# - :q!: Quit without saving
# - dd: Delete line
# - yy: Yank (copy) line
# - p: Paste
# - /pattern: Search forward
# - ?pattern: Search backward
# - n: Next match
# - N: Previous match
```

#### Edit text with nano

```bash
nano <file>                           # Open file in nano editor
# Nano shortcuts (shown at bottom):
# - Ctrl+O: Save (Write Out)
# - Ctrl+X: Exit
# - Ctrl+W: Search
# - Ctrl+K: Cut line
# - Ctrl+U: Paste
# - Ctrl+\: Search and replace
```

#### Working with tar and zip archives

```bash
tar -cf archive.tar files/            # Create tar archive
tar -czf archive.tar.gz files/        # Create compressed tar archive (gzip)
tar -cjf archive.tar.bz2 files/       # Create compressed tar archive (bzip2)
tar -xf archive.tar                   # Extract tar archive
tar -xzf archive.tar.gz               # Extract compressed tar archive
tar -tf archive.tar                   # List contents of tar archive
zip archive.zip files/                # Create zip archive
unzip archive.zip                     # Extract zip archive
unzip -l archive.zip                     # List contents of zip archive
```

#### Output redirection

```bash
command > file                        # Redirect stdout to file (overwrite)
command >> file                       # Redirect stdout to file (append)
command 2> file                       # Redirect stderr to file
command > file 2>&1                  # Redirect both stdout and stderr to file
command < file                        # Redirect file to stdin
command1 | command2                   # Pipe output to another command
```

#### Exploring environment variables and PATH

```bash
env                                   # Display all environment variables
echo $VARIABLE                        # Display value of environment variable
export VARIABLE=value                 # Set environment variable
unset VARIABLE                        # Unset environment variable
echo $PATH                            # Display PATH variable
export PATH=$PATH:/new/path           # Add directory to PATH
printenv                              # Print all environment variables
set                                   # Display all variables (including shell variables)
```

### 6. Advance Topics

#### Find information about your Linux distribution

```bash
cat /etc/os-release                   # Display OS release information
lsb_release -a                        # Display LSB (Linux Standard Base) information
uname -a                              # Display system information
hostnamectl                           # Display hostname and system information
cat /etc/issue                        # Display system identification
```

#### Find system hardware and disk information

```bash
lscpu                                 # Display CPU information
free -h                               # Display memory information (human-readable)
df -h                                 # Display disk space usage (human-readable)
du -h <directory>                     # Display directory size (human-readable)
lsblk                                 # List block devices
fdisk -l                              # List disk partitions
lspci                                 # List PCI devices
lsusb                                 # List USB devices
dmidecode                             # Display DMI (SMBIOS) information
```

#### Install and update software with a package manager

```bash
sudo apt update                       # Update package list
sudo apt upgrade                      # Upgrade all packages
sudo apt install <package>           # Install package
sudo apt remove <package>            # Remove package
sudo apt search <keyword>            # Search for packages
apt show <package>                   # Show package information
apt list --installed                 # List installed packages
sudo apt autoremove                  # Remove unused packages
sudo apt clean                       # Clean package cache
```

### 7. Conclusion

**No specific commands** - Summary and next steps

---

## 🖥️ Course 2: Ubuntu Linux Operating System Basics

### 1. Introduction

**No specific commands** - Welcome and environment setup

### 2. Booting and Starting Up

#### Booting the System

```bash
shutdown -h now                       # Halt (power off) the system immediately
shutdown -r now                       # Reboot the system immediately
shutdown -h +N                        # Schedule shutdown in N minutes
shutdown -h HH:MM                     # Schedule shutdown at specific time (24-hour format)
shutdown -c                           # Cancel a pending shutdown
man runlevel                          # Display runlevel information and systemd target mappings
systemctl isolate <target>            # Switch to a specific systemd target immediately
systemctl set-default <target>        # Set the default target for system boot
systemctl get-default                 # Display the current default target
systemctl isolate reboot.target        # Reboot the system using systemd
systemctl isolate rescue.target       # Switch to rescue mode
systemctl isolate graphical.target    # Switch to graphical mode
systemctl set-default graphical.target # Set graphical mode as default boot target
```

#### Configuring and modifying the BootLoader

```bash
sudo update-grub                      # Update GRUB configuration
cat /etc/default/grub                 # View GRUB configuration
sudo nano /etc/default/grub            # Edit GRUB configuration
sudo grub-install <device>            # Install GRUB bootloader
grub-mkconfig                         # Generate GRUB configuration
```

#### Manage the Startup Process

```bash
systemctl list-units                  # List all systemd units
systemctl list-unit-files             # List all unit files
systemctl status <service>            # Check service status
systemctl start <service>             # Start a service
systemctl stop <service>              # Stop a service
systemctl restart <service>           # Restart a service
systemctl enable <service>            # Enable service to start on boot
systemctl disable <service>           # Disable service from starting on boot
systemctl is-enabled <service>        # Check if service is enabled
systemctl is-active <service>         # Check if service is active
```

#### Update the Kernel

```bash
uname -r                              # Display current kernel version
apt list --installed | grep linux-image # List installed kernel images
sudo apt install linux-image-generic  # Install kernel package
sudo update-grub                      # Update GRUB after kernel update
```

#### Change Kernel Parameters

```bash
cat /proc/cmdline                     # View current kernel parameters
sudo nano /etc/default/grub           # Edit GRUB to add kernel parameters
sudo update-grub                      # Apply kernel parameter changes
sysctl -a                             # Display all kernel parameters
sysctl <parameter>                    # Display specific kernel parameter
sudo sysctl -w <parameter>=<value>    # Set kernel parameter temporarily
```

### 3. Software and Updates

#### Updating Softwares

```bash
sudo apt update                       # Refresh the package list from all configured repositories
apt list --upgradeable                # List all packages that have newer versions available
sudo apt upgrade                      # Upgrade all upgradeable packages to their latest versions
sudo apt upgrade <package>            # Upgrade a specific package to its latest version
sudo apt dist-upgrade                 # Perform full system upgrade including distribution upgrades
sudo apt-mark hold <package>          # Prevent a package from being automatically updated
sudo apt-mark unhold <package>        # Remove the hold on a package, allowing updates
apt search <keyword>                  # Search for packages by name or description
apt show <package>                    # Display detailed information about a package
apt list --installed                  # List all installed packages
apt list <package>                    # Show information about a specific package
sudo apt install <package>           # Install a package from repositories
sudo apt install --download-only <package> # Download package without installing
sudo dpkg -i <package-file>           # Install a package from a downloaded .deb file
sudo apt remove <package>             # Remove a package (keeps configuration files)
sudo apt purge <package>              # Remove a package and its configuration files
sudo dpkg -r <package>                 # Remove a package using dpkg
ls /var/cache/apt/archives/           # List downloaded package files
sudo apt install -f                   # Fix broken package dependencies
sudo apt clean                        # Clean the package cache
```

#### Installing From Source

```bash
./configure                           # Configure source code for compilation
make                                  # Compile the source code
sudo make install                     # Install compiled software
make clean                            # Clean build files
```

#### Understanding Shared Libraries

```bash
ldd <binary>                          # Display shared library dependencies
ldconfig                             # Update library cache
cat /etc/ld.so.conf                   # View library configuration
sudo ldconfig                         # Update dynamic linker cache
```

#### Explore App Armor

```bash
sudo aa-status                        # Display AppArmor status
sudo apparmor_status                  # Display AppArmor profiles status
sudo aa-enforce <profile>             # Enforce AppArmor profile
sudo aa-complain <profile>            # Set AppArmor profile to complain mode
sudo aa-disable <profile>             # Disable AppArmor profile
```

### 4. Resources and Reports

#### Examine Resource Utilization

```bash
top                                   # Display system resource usage and processes
htop                                  # Interactive process viewer (if installed)
free -h                               # Display memory usage (human-readable)
df -h                                 # Display disk space usage (human-readable)
du -h <directory>                     # Display directory size (human-readable)
iostat                                # Display I/O statistics
vmstat                                # Display virtual memory statistics
```

#### Working With Processes

```bash
ps                                    # Display current processes
ps aux                                # Display all processes with details
ps -ef                                # Display all processes (alternative format)
top                                   # Interactive process viewer
kill <PID>                            # Terminate process by process ID
kill -9 <PID>                         # Force kill process
killall <process-name>                # Kill all processes by name
pkill <pattern>                       # Kill processes matching pattern
nice -n <priority> <command>          # Run command with specified priority
renice <priority> <PID>               # Change priority of running process
jobs                                  # Display background jobs
fg                                    # Bring job to foreground
bg                                    # Send job to background
```

#### Explore Resource Bottlenecks

```bash
iostat -x                             # Extended I/O statistics
iotop                                 # Display I/O usage by process
sar                                   # System activity reporter
netstat                               # Display network connections
ss                                    # Display socket statistics
lsof                                  # List open files
```

#### Explore System Hardware

```bash
lscpu                                 # Display CPU information
lshw                                  # Display hardware information
lsblk                                 # List block devices
lspci                                 # List PCI devices
lsusb                                 # List USB devices
dmidecode                             # Display DMI (SMBIOS) information
hwinfo                                # Display hardware information (if installed)
```

#### Upgrade or Add Hardware

```bash
lsmod                                 # List loaded kernel modules
modinfo <module>                      # Display module information
modprobe <module>                     # Load kernel module
rmmod <module>                        # Remove kernel module
insmod <module>                       # Insert kernel module
```

#### Explore System Log Files

```bash
journalctl                            # View systemd journal
journalctl -u <service>               # View logs for specific service
journalctl -f                         # Follow journal logs (like tail -f)
journalctl -b                         # View logs from current boot
journalctl --since "2023-01-01"       # View logs since date
journalctl --until "2023-01-01"       # View logs until date
tail -f /var/log/syslog               # Follow system log
tail -f /var/log/auth.log             # Follow authentication log
cat /var/log/messages                 # View messages log
less /var/log/syslog                  # View system log interactively
```

#### Monitor security and audit the system

```bash
sudo apt install auditd               # Install audit daemon
sudo systemctl start auditd           # Start audit daemon
sudo systemctl enable auditd           # Enable audit daemon
ausearch                              # Search audit logs
aureport                              # Generate audit reports
sudo auditctl                         # Control audit system
```

#### System usage reporting

```bash
sar                                   # System activity reporter
iostat                                # I/O statistics
vmstat                                # Virtual memory statistics
mpstat                                # CPU statistics
```

### 5. Automation And Scheduling

#### Scheduling and Verify Tasks

```bash
crontab -e                            # Edit user's crontab
crontab -l                            # List user's crontab
crontab -r                            # Remove user's crontab
sudo crontab -e                       # Edit root's crontab
at <time>                             # Schedule one-time task
atq                                   # List pending at jobs
atrm <job-id>                         # Remove at job
systemctl list-timers                 # List systemd timers
systemctl status <timer>              # Check timer status
```

#### Configuration management and automation

```bash
ansible-playbook <playbook.yml>       # Run Ansible playbook
puppet apply <manifest>                # Apply Puppet manifest
chef-client                           # Run Chef client
```

### 6. Recovery and Support

#### Consider a disaster recovery plan

- **No specific commands** - Planning and documentation

#### Train team members and document changes

- **No specific commands** - Documentation and training processes

#### Incident management

- **No specific commands** - Process and procedures

### 7. Conclusion

**No specific commands** - Summary

---

## 💾 Course 3: Ubuntu Linux Storage Management

### 1. Introduction

**No specific commands** - Welcome, terminology, and lab setup

### 2. Working with Partitions and File Systems

#### Explore and identify block devices

```bash
blkid                                 # Display attributes of all block devices (UUID, type, label)
blkid -i <device>                     # Show input/output parameters and sector sizes for device
blkid -p <device>                     # Read device information directly (not from cache)
lsblk                                 # List block devices in tree format
lsblk --help                          # Show available columns and options for lsblk
ls -l /sys/block                      # List block devices in /sys filesystem
ls -l /sys/dev/block                  # List devices organized by major:minor numbers
ls /sys/fs                            # List filesystem types known to system
ls -l /dev/disk                       # List devices organized in /dev/disk directory
udevadm info <device>                # Display detailed device information
cat /proc/devices                     # View major device numbers (check block devices section)
ls -l /dev                            # View devices with major:minor numbers
```

#### Create and modify partitions

```bash
gparted                               # Launch graphical partition editor
apt install gparted                   # Install gparted package
parted                                # Start parted partition editor (interactive)
parted /dev/sdc                       # Start parted on specific device
print                                 # Print partition table (in parted)
print all                             # Print partition tables for all devices
select /dev/sdc                       # Select device in parted
rm <number>                           # Remove partition (in parted)
mktable msdos                         # Create MBR partition table
mktable gpt                           # Create GPT partition table
mkpart                                # Create partition interactively (in parted)
fdisk /dev/sdc                        # Start fdisk on device
p                                     # Print partition table (in fdisk)
d                                     # Delete partition (in fdisk)
n                                     # Create new partition (in fdisk)
t                                     # Change partition type (in fdisk)
o                                     # Create MBR partition table (in fdisk)
g                                     # Create GPT partition table (in fdisk)
w                                     # Write changes to disk (in fdisk)
q                                     # Quit without saving (in fdisk)
x                                     # Enter expert mode (in fdisk)
r                                     # Return from expert mode (in fdisk)
cfdisk /dev/sdc                       # Start cfdisk on device (curses interface)
```

#### Create, modify, and mount filesystems

```bash
mkfs.ext4 <device>                    # Create ext4 filesystem
mkfs.xfs <device>                     # Create XFS filesystem
mkfs.btrfs <device>                   # Create Btrfs filesystem
mkfs -t <type> <device>              # Create filesystem of specified type
mke2fs -j <device>                    # Create ext3 filesystem
mount <device> <mountpoint>            # Mount filesystem
mount -t <type> <device> <mountpoint>  # Mount filesystem with type specified
umount <mountpoint>                    # Unmount filesystem
umount <device>                       # Unmount filesystem by device
mount -a                              # Mount all filesystems in /etc/fstab
df -h                                 # Display mounted filesystems and usage
lsblk                                 # List block devices and mount points
```

#### Create and mount an encrypted partition

```bash
sudo apt install cryptsetup           # Install encryption tools
sudo cryptsetup luksFormat <device>   # Create LUKS encrypted partition
sudo cryptsetup luksOpen <device> <name> # Open encrypted partition
sudo cryptsetup luksClose <name>     # Close encrypted partition
sudo mkfs.ext4 /dev/mapper/<name>     # Create filesystem on encrypted device
sudo mount /dev/mapper/<name> <mountpoint> # Mount encrypted filesystem
```

#### Configure disk mounting

```bash
cat /etc/fstab                        # View filesystem table
sudo nano /etc/fstab                  # Edit filesystem table
sudo mount -a                         # Test fstab configuration
blkid                                 # Get UUID for fstab entries
```

#### Mount volumes on demand

```bash
systemctl enable autofs              # Enable automatic mounting
systemctl start autofs                # Start automatic mounting service
cat /etc/auto.master                  # View autofs master configuration
```

#### Reconfigure swap space

```bash
swapon                                # Display swap usage
swapon <device>                       # Enable swap on device
swapoff <device>                      # Disable swap on device
free -h                               # Display memory and swap usage
mkswap <device>                       # Create swap on device
```

#### Create redundant storage with RAID

```bash
sudo apt install mdadm                # Install RAID management tools
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1 # Create RAID
cat /proc/mdstat                      # Display RAID status
sudo mdadm --detail /dev/md0          # Display RAID details
sudo mdadm --stop /dev/md0            # Stop RAID array
```

### 3. Logical Volume Management

#### Understanding LVM

- **No specific commands** - Conceptual lesson

#### Creating a physical volume, volume group, and logical volume

```bash
sudo pvcreate <device>                # Create physical volume
sudo pvs                               # Display physical volumes
sudo pvdisplay                        # Display detailed physical volume information
sudo vgcreate <vg-name> <pv>          # Create volume group
sudo vgs                               # Display volume groups
sudo vgdisplay                        # Display detailed volume group information
sudo lvcreate -L <size> -n <lv-name> <vg-name> # Create logical volume
sudo lvs                               # Display logical volumes
sudo lvdisplay                        # Display detailed logical volume information
sudo mkfs.ext4 /dev/<vg-name>/<lv-name> # Create filesystem on logical volume
sudo mount /dev/<vg-name>/<lv-name> <mountpoint> # Mount logical volume
```

#### Extending a volume group and logical volume

```bash
sudo vgextend <vg-name> <new-pv>      # Extend volume group with new physical volume
sudo lvextend -L +<size> /dev/<vg-name>/<lv-name> # Extend logical volume
sudo resize2fs /dev/<vg-name>/<lv-name> # Resize filesystem (ext2/3/4)
sudo xfs_growfs <mountpoint>          # Resize XFS filesystem
```

#### Migrating and replace a physical volume

```bash
sudo pvmove <old-pv>                  # Move data from physical volume
sudo vgreduce <vg-name> <old-pv>      # Remove physical volume from volume group
sudo pvremove <old-pv>                # Remove physical volume
```

### 4. File System Security and Backups

#### Access Control Lists

```bash
sudo apt install acl                  # Install ACL tools
getfacl <file>                        # Display ACL for file
setfacl -m u:<user>:<perms> <file>   # Set ACL for user
setfacl -m g:<group>:<perms> <file>  # Set ACL for group
setfacl -x u:<user> <file>            # Remove ACL for user
setfacl -b <file>                     # Remove all ACLs
```

#### Exploring disk quotas

```bash
sudo apt install quota                 # Install quota package
mount -o usrquota <device> <mountpoint> # Mount filesystem with user quota support
mount -o grpquota <device> <mountpoint> # Mount filesystem with group quota support
quotacheck -c <mountpoint>            # Create quota files on filesystem
edquota <username>                     # Edit quota for user (opens editor)
quotaon <mountpoint>                  # Enable quotas on filesystem
quota -s                              # Display current user's quota (human-readable)
repquota -a                           # Display quota report for all users and filesystems
```

#### Diagnosing file access issues

```bash
ls -l <file>                          # Check file permissions
getfacl <file>                        # Check ACL permissions
id <user>                             # Check user ID and groups
groups <user>                          # Check user's group memberships
sudo -u <user> <command>              # Test command as specific user
```

#### Backup Data

```bash
tar -czf backup.tar.gz <directory>    # Create compressed backup
rsync -av <source> <destination>      # Synchronize files (backup)
dd if=<source> of=<destination>       # Create disk image backup
```

### 5. Conclusions

**No specific commands** - Next steps

---

## 👥 Course 4: Ubuntu Linux User and Group Management

### 1. Introduction

**No specific commands** - Welcome, users and groups concepts, environment setup

### 2. Local Users and Groups

#### Create user accounts

```bash
adduser <username>                     # Create regular user account (interactive)
adduser --system <username>            # Create system user account (UID <1000, no login)
useradd <username>                     # Alternative command (lower-level, more options)
id <username>                          # Display user ID and group information
su <username>                          # Switch to user account (test login)
cat /etc/adduser.conf                 # View adduser configuration file
ls /etc/skel                           # View skeleton directory contents
man adduser                           # View manual page for adduser command
```

#### Modify and delete user accounts

```bash
passwd                                # Change current user's password
passwd <username>                     # Administrator changes user's password
sudo passwd <username>                # Change user password with sudo
chsh                                  # Change current user's shell
chsh <username>                       # Administrator changes user's shell
chfn <username>                        # Change user's full name and GECOS information
usermod -l <newname> <oldname>        # Rename user (change login name)
usermod -d <new-home> <username>       # Change user's home directory
usermod -m -d <new-home> <username>   # Move home directory to new location
usermod -L <username>                 # Lock user account
usermod -U <username>                  # Unlock user account
usermod -e <date> <username>           # Set account expiration date
userdel <username>                    # Delete user account
userdel -r <username>                 # Delete user account and home directory
```

#### Create and modify groups

```bash
addgroup <groupname>                  # Create new group
groupadd <groupname>                  # Alternative command to create group
groupmod -n <newname> <oldname>       # Rename group
groupdel <groupname>                  # Delete group
usermod -aG <group> <user>           # Add user to group
gpasswd -a <user> <group>            # Add user to group (alternative)
gpasswd -d <user> <group>            # Remove user from group
groups <user>                         # Display user's group memberships
id <user>                             # Display user ID and all groups
getent group <group>                  # Display group information
cat /etc/group                        # View group file
```

#### Home folder templating and global environment configuration

```bash
ls /etc/skel                          # View skeleton directory contents
mkdir /etc/skel/<folder>              # Create folder in skeleton (copied to new users)
nano /etc/skel/<file>                 # Create file in skeleton
cat /etc/profile                      # View main profile script
ls /etc/profile.d/                    # List profile.d scripts
nano /etc/profile.d/<script>.sh       # Create profile.d script
source /etc/profile                   # Reload profile (or logout/login)
adduser <username>                    # Create new user (tests skeleton and profile)
```

#### Configure and monitor user resources

```bash
top                                   # Display system resource usage and processes
top -u <username>                     # Show only processes for specific user
ps -u <username>                      # List processes for specific user
kill <PID>                            # Terminate process by process ID
kill -9 <PID>                         # Force kill process
nano /etc/security/limits.conf        # Edit resource limits configuration
apt install quota                     # Install quota package
mount -o usrquota <device> <mountpoint> # Mount filesystem with user quota support
mount -o grpquota <device> <mountpoint> # Mount filesystem with group quota support
quotacheck -c <mountpoint>            # Create quota files on filesystem
edquota <username>                    # Edit quota for user (opens editor)
quotaon <mountpoint>                  # Enable quotas on filesystem
quota -s                              # Display current user's quota (human-readable)
repquota -a                           # Display quota report for all users and filesystems
man limits.conf                       # View manual for limits.conf (all limitable items)
```

#### Configure permissions to allow group collaboration

```bash
mkdir <directory>                     # Create directory for collaboration
chgrp <group> <directory>             # Set group ownership on directory
chmod g+w <directory>                 # Add write permission for group
chmod g+s <directory>                 # Set setgid bit (files inherit directory's group)
chmod g+ws <directory>                # Add group write and setgid (combined)
chmod 2775 <directory>                # Set permissions with setgid (octal: 2 = setgid)
ls -ld <directory>                    # List directory with details (shows setgid as 's')
usermod -aG <group> <user>            # Add user to group (for collaboration)
id <user>                             # Verify user's group memberships
```

#### Granting users and groups sudo access

```bash
visudo                               # Safely edit sudoers file (validates syntax)
usermod -aG sudo <username>           # Add user to sudo group (Ubuntu - grants sudo access)
usermod -aG admin <username>         # Add user to admin group (some systems)
groups <username>                     # Verify user's group memberships
sudo <command>                        # Execute command with superuser privileges
sudo -l                               # List user's sudo privileges
cat /etc/sudoers                      # View sudoers file (read-only, use visudo to edit)
```

### 3. Authentication Tools

#### Explore pluggable authentication modules (PAM)

```bash
cat /etc/pam.d/<service>              # View PAM configuration for specific service
ls /etc/pam.d/                        # List all PAM configuration files
cat /etc/pam.d/common-auth            # View common authentication configuration
cat /etc/pam.d/common-account         # View common account management
cat /etc/pam.d/common-password        # View common password management
cat /etc/pam.d/common-session         # View common session management
pam-auth-update                       # Manage PAM modules (enable/disable)
man pam.conf                          # View PAM configuration manual
man <pam-module>                      # View manual for specific PAM module
```

#### Use LDAP for user authentication

```bash
apt install ldap-utils slapd          # Install LDAP server and utilities
dpkg-reconfigure slapd                 # Reconfigure LDAP server
apt install phpldapadmin              # Install web-based LDAP management tool
apt install nscd ldap-auth-client     # Install LDAP client software
dpkg-reconfigure ldap-auth-config     # Reconfigure LDAP client
nano /etc/nsswitch.conf                # Edit name service switch configuration
pam-auth-update                       # Manage PAM authentication modules
systemctl restart nscd                 # Restart name service cache daemon
grep ldap /etc/pam.d/*                # Check LDAP configuration in PAM files
id <ldap-username>                    # Verify LDAP user (shows UID from LDAP)
```

#### Authenticate clients with Kerberos

```bash
nano /etc/hosts                       # Edit hosts file (set hostname for KDC)
apt install krb5-kdc krb5-admin-server # Install Kerberos KDC and admin server
dpkg-reconfigure krb5-kdc             # Reconfigure Kerberos KDC
krb5_newrealm                         # Create new Kerberos realm
kadmin.local                          # Local Kerberos administration (on KDC)
addprinc <username>                   # Add principal in kadmin.local
exit                                  # Exit kadmin.local
apt install krb5-user krb5-config     # Install Kerberos client software
dpkg-reconfigure krb5-config          # Reconfigure Kerberos client
kinit -p <principal>@<REALM>          # Initialize Kerberos session (get ticket)
klist                                 # List current Kerberos tickets
apt install libpam-krb5               # Install PAM module for Kerberos authentication
apt install libpam-ccreds             # Install credential caching (optional, for offline)
```

### 4. Conclusions

#### Tools for exploring user logins

```bash
who                                   # Display currently logged-in users
whoami                                # Display current username
w                                     # Display logged-in users with more details (what they're doing)
last                                  # Display historical login information
last <username>                       # Display login history for specific user
last -n <number>                      # Display last N login entries
lastlog                               # Display last login time for all users
lastlog -u <username>                 # Display last login for specific user
cat /var/run/utmp                     # View current sessions file (binary, use who instead)
cat /var/log/wtmp                     # View login history file (binary, use last instead)
```

#### Next steps

- **No specific commands** - Review commands from all previous lessons

---

## 📝 Notes

- All commands should be executed with appropriate permissions (use `sudo` when needed)
- Always verify commands before executing, especially those that modify or delete data
- Practice commands in a safe environment before using in production
- Refer to manual pages (`man <command>`) for detailed command options and usage
- Some commands may vary slightly between different Linux distributions

## 🔗 Additional Resources

- [Ubuntu Documentation](https://help.ubuntu.com/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [GNU Core Utilities](https://www.gnu.org/software/coreutils/)

## 📄 License

This repository contains educational materials for the Ubuntu Linux Professional Certificate by Canonical.

---

**Last Updated**: 2024
**Repository**: Ubuntu Linux Professional Certificate by Canonical Study Materials
