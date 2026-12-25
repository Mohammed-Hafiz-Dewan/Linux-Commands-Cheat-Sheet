![Banner Linux Commands](screenshots/banner-linux-commands.png)

<h1 align="center">Linux Commands: Basic to Advanced</h1>

A practical command reference for my Home Lab. Examples use Ubuntu, Debian, and Kali Linux (`apt`, `systemd`).

> **Warning:** Commands marked ⚠️ can destroy data or lock you out. Practise them only in a virtual machine, and take a snapshot first.

## Contents

- [Level 1: Basic](#level-1-basic)
- [Level 2: Intermediate](#level-2-intermediate)
- [Level 3: Advanced](#level-3-advanced)
- [Practice Tasks](#practice-tasks)

---

## Level 1: Basic

### Getting Help

```bash
man ls                  # Read the manual for a command
ls --help               # Quick list of options
whatis ls               # One-line description
apropos network         # Search manuals by keyword
type cd                 # Show whether a command is built in, an alias, or a file
history                 # Show previous commands
clear                   # Clear the screen
```

### Navigation

```bash
pwd                     # Show the current directory
ls                      # List files
ls -lah                 # Detailed list, including hidden files
cd /etc                 # Go to a directory
cd ..                   # Go up one level
cd ~                    # Go to your home directory
cd -                    # Go back to the previous directory
```

### Files and Directories

```bash
touch file.txt          # Create an empty file
mkdir project           # Create a directory
mkdir -p a/b/c          # Create nested directories
cp file.txt copy.txt    # Copy a file
cp -r dir1 dir2         # Copy a directory
mv old.txt new.txt      # Rename or move
rm file.txt             # Delete a file
rm -r folder            # ⚠️ Delete a directory and its contents
rmdir empty_folder      # Delete an empty directory
file notes.txt          # Identify the file type
stat notes.txt          # Show detailed file information
```

### Viewing and Editing Files

```bash
cat file.txt            # Print the whole file
less file.txt           # Scroll through a file (q to quit)
head -n 20 file.txt     # First 20 lines
tail -n 20 file.txt     # Last 20 lines
tail -f app.log         # Follow new lines as they arrive
nano file.txt           # Beginner-friendly editor
vim file.txt            # Advanced editor (:wq saves and quits)
```

### System Information

```bash
whoami                  # Current user
hostname                # Computer name
uname -a                # Kernel information
cat /etc/os-release     # Distribution and version
uptime                  # How long the system has been running
date                    # Date and time
lscpu                   # CPU details
free -h                 # Memory usage
df -h                   # Disk space
```

---

## Level 2: Intermediate

### Searching and Text Processing

```bash
grep "error" app.log                 # Find matching lines
grep -rin "password" /etc 2>/dev/null   # Recursive, ignore case, line numbers
find /home -name "*.txt"             # Find files by name
find / -type f -size +100M 2>/dev/null  # Files larger than 100 MB
which python3                        # Location of a program
wc -l file.txt                       # Count lines
sort file.txt | uniq -c              # Count duplicate lines
cut -d: -f1 /etc/passwd              # Extract the first field
awk -F: '{print $1, $7}' /etc/passwd # Print selected columns
sed 's/old/new/g' file.txt           # Replace text (prints the result)
diff a.txt b.txt                     # Compare two files
```

### Redirection and Pipes

```bash
echo "Hello" > file.txt          # ⚠️ Write, overwriting the file
echo "World" >> file.txt         # Append to the file
command 2> errors.log            # Save error messages
command > all.log 2>&1           # Save output and errors
ls -l | less                     # Send output to another command
ls | tee list.txt                # Show and save output
```

### Users and Groups

```bash
sudo command                     # Run as administrator
id                               # User ID and groups
sudo adduser alice               # Create a user
passwd                           # Change your password
sudo usermod -aG sudo alice      # Give a user sudo access
su - alice                       # Switch user
sudo deluser alice               # Remove a user
sudo groupadd developers         # Create a group
```

### Permissions and Ownership

Permission values: `r = 4`, `w = 2`, `x = 1`

```bash
ls -l                            # View permissions
chmod +x script.sh               # Make a file executable
chmod 644 file.txt               # Owner read/write, others read
chmod 755 script.sh              # Owner full, others read/execute
chmod 600 secret.key             # Only the owner can read/write
sudo chown alice:developers file.txt   # Change owner and group
umask                            # Show default permission mask
```

### Package Management

```bash
sudo apt update                  # Refresh package lists
sudo apt upgrade                 # Upgrade installed packages
sudo apt install tree            # Install a package
sudo apt remove tree             # Remove a package
sudo apt autoremove              # Remove unused dependencies
apt search nginx                 # Search packages
apt show nginx                   # Package details
sudo dpkg -i package.deb         # Install a local .deb file
```

### Archives and Compression

```bash
tar -czvf backup.tar.gz folder/  # Create a compressed archive
tar -xzvf backup.tar.gz          # Extract it
tar -tzvf backup.tar.gz          # List its contents
gzip file.txt                    # Compress a file
gunzip file.txt.gz               # Decompress it
zip -r backup.zip folder/        # Create a zip
unzip backup.zip                 # Extract a zip
```

### Processes

```bash
ps aux                           # List all processes
top                              # Live process monitor
pgrep -a ssh                     # Find processes by name
sleep 300 &                      # Run in the background
jobs                             # List background jobs
fg %1                            # Bring job 1 to the foreground
kill 1234                        # Ask process 1234 to stop
kill -9 1234                     # ⚠️ Force stop
nohup ./script.sh &              # Keep running after logout
```

---

## Level 3: Advanced

### Services and Logs

```bash
systemctl status ssh             # Service status
sudo systemctl start ssh         # Start a service
sudo systemctl stop ssh          # Stop a service
sudo systemctl restart ssh       # Restart a service
sudo systemctl enable --now ssh  # Start now and at every boot
systemctl --failed               # List failed services
journalctl -u ssh                # Logs for one service
journalctl -f                    # Follow system logs
sudo dmesg | tail                # Recent kernel messages
```

### Networking

```bash
ip a                             # IP addresses
ip route                         # Routing table
ping -c 4 8.8.8.8                # Test connectivity
traceroute google.com            # Show the network path
dig example.com                  # DNS lookup
ss -tulnp                        # Listening ports
curl -I https://example.com      # Show HTTP headers
wget https://example.com/file    # Download a file
sudo tcpdump -i eth0 -c 20       # Capture 20 packets
nmap -sV 192.168.1.10            # Scan services (only systems you may test)
```

Interface names vary. Check yours with `ip a`.

### Remote Access

```bash
sudo apt install openssh-server      # Install the SSH server
ssh user@192.168.1.10                # Connect to a machine
ssh-keygen -t ed25519                # Create an SSH key pair
ssh-copy-id user@192.168.1.10        # Copy your public key
scp file.txt user@192.168.1.10:/tmp/ # Copy a file
rsync -avz folder/ user@192.168.1.10:/backup/   # Sync directories
```

### Firewall (UFW)

```bash
sudo apt install ufw             # Install UFW
sudo ufw allow ssh               # Allow SSH first, to avoid lockout
sudo ufw enable                  # Turn the firewall on
sudo ufw status numbered         # List rules
sudo ufw allow 80/tcp            # Open port 80
sudo ufw delete 2                # Delete rule number 2
```

### Disks and Filesystems

```bash
lsblk                            # List disks and partitions
sudo blkid                       # Show UUIDs and filesystem types
du -sh /var/log                  # Size of a directory
sudo fdisk -l                    # Partition tables
sudo fdisk /dev/sdb              # ⚠️ Edit partitions
sudo mkfs.ext4 /dev/sdb1         # ⚠️ Format (erases data)
sudo mount /dev/sdb1 /mnt        # Mount a partition
sudo umount /mnt                 # Unmount it
sudo dd if=image.iso of=/dev/sdX bs=4M status=progress   # ⚠️ Overwrites the target
```

For permanent mounts, edit `/etc/fstab`, then test with `sudo mount -a`.

### Scheduling Tasks

```bash
crontab -e                       # Edit scheduled jobs
crontab -l                       # List scheduled jobs
```

```text
# minute hour day month weekday command
0 2 * * * /home/user/backup.sh
```

### Advanced Permissions and Security

```bash
find / -perm -4000 -type f 2>/dev/null   # Find SUID files
chmod g+s shared_dir             # New files inherit the group
chmod +t shared_dir              # Only owners can delete their files
getfacl file.txt                 # View access control lists
setfacl -m u:alice:rw file.txt   # Give one user access
sha256sum file.iso               # Verify file integrity
gpg -c secret.txt                # Encrypt a file with a passphrase
last                             # Login history (may need the wtmpdb package)
sudo -l                          # Show your sudo rights
```

### Performance Troubleshooting

```bash
vmstat 1 5                       # CPU, memory, and I/O summary
ps aux --sort=-%mem | head       # Top memory users
ps aux --sort=-%cpu | head       # Top CPU users
sudo lsof -i :80                 # What is using port 80
strace -p 1234                   # Trace system calls (may need sudo)
```

### Shell Scripting

```bash
#!/bin/bash
# backup.sh: back up a directory with today's date
set -euo pipefail

source_dir="${1:?Usage: $0 <directory>}"
backup_file="backup-$(date +%F).tar.gz"

if [[ -d "$source_dir" ]]; then
    tar -czf "$backup_file" "$source_dir"
    echo "Saved: $backup_file"
else
    echo "Directory not found: $source_dir" >&2
    exit 1
fi

for f in *.tar.gz; do
    ls -lh "$f"
done
```

```bash
chmod +x backup.sh
./backup.sh Documents
```

---

## Practice Tasks

- [ ] Create a user and give them sudo access
- [ ] Set up SSH key login between two VMs
- [ ] Configure UFW to allow only SSH and HTTP
- [ ] Schedule a daily backup with cron
- [ ] Find the error messages in the system logs
