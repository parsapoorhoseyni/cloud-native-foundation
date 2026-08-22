# LPIC-1 Linux Commands Cheat Sheet

> Practical Linux commands for LPIC-1 level administration.

---

## 1. System Information

```bash
uname -a
uname -r
hostname
hostnamectl
uptime
whoami
id
date
timedatectl
```

### CPU / Memory

```bash
lscpu
free -h
cat /proc/cpuinfo
cat /proc/meminfo
```

---

# 2. Filesystem Navigation

```bash
pwd
ls
ls -l
ls -la
ls -lh
ls -ltr
cd /path
cd ..
cd ~
cd -
```

---

# 3. File and Directory Management

## Create

```bash
touch file.txt
mkdir dir
mkdir -p dir/subdir
```

## Copy

```bash
cp file1 file2
cp file /tmp/
cp -r dir1 dir2
cp -a source destination
```

## Move / Rename

```bash
mv old new
mv file /path/
```

## Remove

```bash
rm file
rm -r dir
rm -rf dir
rmdir empty-dir
```

---

# 4. View File Contents

```bash
cat file
less file
more file
head file
head -n 20 file
tail file
tail -n 20 file
tail -f /var/log/syslog
```

---

# 5. Search Files

## find

```bash
find /path -name "file.txt"
find / -name "*.conf"
find /var/log -type f
find /tmp -type d
```

### By size

```bash
find / -size +100M
```

### By modification time

```bash
find /var/log -mtime -1
```

### Execute command

```bash
find . -name "*.log" -exec rm {} \;
```

---

## locate

```bash
locate passwd
updatedb
```

---

## which / whereis

```bash
which bash
whereis bash
type ls
```

---

# 6. Text Processing

## grep

```bash
grep "text" file
grep -i "error" file
grep -v "text" file
grep -n "text" file
grep -r "text" /path
grep -E "error|warning" file
```

---

## cut

```bash
cut -d ':' -f1 /etc/passwd
cut -c1-10 file
```

---

## sort

```bash
sort file
sort -r file
sort -n numbers.txt
sort -u file
```

---

## uniq

```bash
uniq file
uniq -c file
sort file | uniq -c
```

---

## wc

```bash
wc file
wc -l file
wc -w file
wc -c file
```

---

## tr

```bash
tr 'a-z' 'A-Z'
tr ':' '\n'
```

Example:

```bash
echo "hello" | tr 'a-z' 'A-Z'
```

---

## sed

```bash
sed 's/old/new/' file
sed 's/old/new/g' file
sed -n '1,10p' file
sed '/pattern/d' file
```

Edit file directly:

```bash
sed -i 's/old/new/g' file
```

---

## awk

```bash
awk '{print $1}' file
awk -F ':' '{print $1}' /etc/passwd
awk '$3 > 1000 {print $1}' /etc/passwd
```

---

# 7. Redirection and Pipes

## stdout

```bash
command > file
command >> file
```

## stderr

```bash
command 2> error.log
command 2>> error.log
```

## stdout + stderr

```bash
command > output.log 2>&1
```

Modern Bash:

```bash
command &> output.log
```

---

## Pipes

```bash
command1 | command2
```

Example:

```bash
ps aux | grep nginx
```

---

## tee

```bash
command | tee file
command | tee -a file
```

Example:

```bash
echo "test" | sudo tee /etc/example.conf
```

---

# 8. Wildcards / Globbing

```bash
*
?
[]
```

Examples:

```bash
ls *.txt
ls file?.txt
ls file[1-5].txt
```

---

# 9. File Permissions

## View permissions

```bash
ls -l
```

## chmod

Symbolic:

```bash
chmod u+x script.sh
chmod g+w file
chmod o-r file
chmod a+r file
```

Numeric:

```bash
chmod 644 file
chmod 755 script.sh
chmod 700 private
```

---

## chown

```bash
chown user file
chown user:group file
chown -R user:group directory
```

---

## chgrp

```bash
chgrp developers file
```

---

# 10. Special Permissions

## SUID

```bash
chmod u+s file
chmod 4755 file
```

## SGID

```bash
chmod g+s directory
chmod 2755 directory
```

## Sticky Bit

```bash
chmod +t directory
chmod 1777 directory
```

Example:

```bash
ls -ld /tmp
```

---

# 11. Default Permissions / umask

```bash
umask
umask 022
umask 027
```

---

# 12. Users

## Information

```bash
id user
who
w
users
last
lastlog
```

---

## Create user

```bash
useradd user
useradd -m user
useradd -m -s /bin/bash user
```

---

## Modify user

```bash
usermod -aG sudo user
usermod -s /bin/bash user
usermod -L user
usermod -U user
```

---

## Delete user

```bash
userdel user
userdel -r user
```

---

## Password

```bash
passwd
passwd user
passwd -l user
passwd -u user
```

---

# 13. Groups

```bash
groupadd developers
groupdel developers
groupmod -n new old
groups
groups user
```

Add user to group:

```bash
usermod -aG group user
```

---

# 14. User Databases

```bash
cat /etc/passwd
cat /etc/group
sudo cat /etc/shadow
```

Useful tools:

```bash
getent passwd
getent passwd user
getent group
```

---

# 15. Processes

## View processes

```bash
ps
ps aux
ps -ef
```

Tree:

```bash
pstree
pstree -p
```

Interactive:

```bash
top
```

If installed:

```bash
htop
```

---

## Process IDs

```bash
pgrep nginx
pidof nginx
```

---

## Kill process

```bash
kill PID
kill -TERM PID
kill -KILL PID
kill -9 PID
killall nginx
pkill nginx
```

---

# 16. Job Control

Run in background:

```bash
command &
```

Suspend foreground process:

```text
Ctrl + Z
```

List jobs:

```bash
jobs
```

Resume in foreground:

```bash
fg
fg %1
```

Resume in background:

```bash
bg
bg %1
```

Keep running after logout:

```bash
nohup command &
```

---

# 17. Process Priority

View priority:

```bash
ps -l
```

Start with priority:

```bash
nice -n 10 command
```

Change priority:

```bash
renice 5 PID
renice -n 10 -p PID
```

---

# 18. Signals

List signals:

```bash
kill -l
```

Common signals:

```text
SIGHUP   = 1
SIGINT   = 2
SIGKILL  = 9
SIGTERM  = 15
SIGSTOP  = 19
SIGCONT  = 18
```

---

# 19. Disk Usage

```bash
df
df -h
df -T
```

Directory size:

```bash
du -sh directory
du -h --max-depth=1 /var
```

Largest directories:

```bash
du -h /var | sort -h | tail
```

---

# 20. Block Devices

```bash
lsblk
lsblk -f
blkid
```

Kernel view:

```bash
cat /proc/partitions
```

---

# 21. Partition Management

## fdisk

```bash
fdisk -l
fdisk /dev/sdb
```

## parted

```bash
parted /dev/sdb
print
```

---

# 22. Filesystems

Create filesystem:

```bash
mkfs.ext4 /dev/sdb1
mkfs.xfs /dev/sdb1
```

Check ext filesystem:

```bash
fsck /dev/sdb1
e2fsck /dev/sdb1
```

Filesystem information:

```bash
tune2fs -l /dev/sdb1
```

---

# 23. Mount / Unmount

```bash
mount
mount /dev/sdb1 /mnt
umount /mnt
```

Mount all filesystems from fstab:

```bash
mount -a
```

View configuration:

```bash
cat /etc/fstab
```

---

# 24. Swap

View:

```bash
swapon --show
free -h
```

Enable:

```bash
swapon /dev/sdb2
```

Disable:

```bash
swapoff /dev/sdb2
```

Create swap:

```bash
mkswap /dev/sdb2
swapon /dev/sdb2
```

---

# 25. Links

## Hard Link

```bash
ln file hardlink
```

## Symbolic Link

```bash
ln -s target link
```

View:

```bash
ls -li
```

---

# 26. Inodes

```bash
ls -i file
df -i
stat file
```

---

# 27. Archive and Compression

## tar

Create:

```bash
tar -cvf archive.tar directory
```

Extract:

```bash
tar -xvf archive.tar
```

gzip:

```bash
tar -czvf archive.tar.gz directory
tar -xzvf archive.tar.gz
```

bzip2:

```bash
tar -cjvf archive.tar.bz2 directory
tar -xjvf archive.tar.bz2
```

---

## gzip

```bash
gzip file
gunzip file.gz
```

---

## bzip2

```bash
bzip2 file
bunzip2 file.bz2
```

---

## xz

```bash
xz file
unxz file.xz
```

---

# 28. Package Management - Debian / Ubuntu

## apt

```bash
apt update
apt upgrade
apt install nginx
apt remove nginx
apt purge nginx
apt search nginx
apt show nginx
```

---

## dpkg

```bash
dpkg -i package.deb
dpkg -r package
dpkg -l
dpkg -L package
dpkg -S /path/to/file
```

---

# 29. Package Management - RHEL / RPM

## rpm

```bash
rpm -ivh package.rpm
rpm -Uvh package.rpm
rpm -e package
rpm -qa
rpm -qi package
rpm -ql package
rpm -qf /path/file
```

---

## yum / dnf

```bash
dnf install nginx
dnf remove nginx
dnf update
dnf search nginx
dnf info nginx
```

Older systems:

```bash
yum install nginx
```

---

# 30. Shared Libraries

```bash
ldd /bin/ls
ldconfig
ldconfig -p
```

Library configuration:

```bash
cat /etc/ld.so.conf
ls /etc/ld.so.conf.d/
```

---

# 31. Shell Environment

View variables:

```bash
env
printenv
set
```

Create variable:

```bash
NAME=value
```

Export:

```bash
export NAME=value
```

Remove:

```bash
unset NAME
```

---

# 32. PATH

```bash
echo $PATH
```

Add directory:

```bash
export PATH="$PATH:/opt/bin"
```

---

# 33. Shell Configuration Files

```bash
/etc/profile
/etc/bash.bashrc
~/.profile
~/.bash_profile
~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

or:

```bash
. ~/.bashrc
```

---

# 34. Command History

```bash
history
history | grep docker
```

Run previous command:

```bash
!!
```

Run specific history command:

```bash
!123
```

Search interactively:

```text
Ctrl + R
```

---

# 35. Command Substitution

```bash
$(command)
```

Example:

```bash
echo "Kernel: $(uname -r)"
```

---

# 36. Cron

Edit cron:

```bash
crontab -e
```

List:

```bash
crontab -l
```

Remove:

```bash
crontab -r
```

Format:

```text
MIN HOUR DOM MON DOW COMMAND
```

Example:

```cron
0 2 * * * /opt/scripts/backup.sh
```

System cron:

```bash
/etc/crontab
/etc/cron.d/
/etc/cron.daily/
/etc/cron.hourly/
```

---

# 37. systemd

Service status:

```bash
systemctl status nginx
```

Start / Stop:

```bash
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx
```

Enable at boot:

```bash
systemctl enable nginx
systemctl disable nginx
```

Enable immediately:

```bash
systemctl enable --now nginx
```

List units:

```bash
systemctl list-units
systemctl list-unit-files
```

---

# 38. Logs / journalctl

```bash
journalctl
journalctl -b
journalctl -f
journalctl -u nginx
journalctl -u nginx -f
journalctl --since today
journalctl --since "1 hour ago"
journalctl -p err
```

Previous boot:

```bash
journalctl -b -1
```

---

# 39. Kernel Messages

```bash
dmesg
dmesg | less
dmesg -T
```

Example:

```bash
dmesg | grep -i error
```

---

# 40. Boot / Kernel

```bash
uname -r
cat /proc/cmdline
```

Kernel modules:

```bash
lsmod
modinfo module
modprobe module
modprobe -r module
```

---

# 41. Hardware Information

```bash
lspci
lsusb
lsblk
lscpu
```

---

# 42. Network Interfaces

Modern:

```bash
ip addr
ip a
ip link
ip route
ip r
```

Bring interface up/down:

```bash
ip link set eth0 up
ip link set eth0 down
```

Add IP:

```bash
ip addr add 192.168.1.10/24 dev eth0
```

Add route:

```bash
ip route add 10.0.0.0/24 via 192.168.1.1
```

---

# 43. Network Troubleshooting

```bash
ping 8.8.8.8
ping google.com
```

Route:

```bash
traceroute google.com
tracepath google.com
```

DNS:

```bash
dig google.com
host google.com
nslookup google.com
```

---

# 44. Listening Ports / Connections

Recommended:

```bash
ss -tulnp
ss -tunap
```

Options:

```text
-t = TCP
-u = UDP
-l = listening
-n = numeric
-p = process
-a = all
```

Legacy:

```bash
netstat -tulnp
```

---

# 45. DNS Configuration

```bash
cat /etc/resolv.conf
cat /etc/hosts
cat /etc/nsswitch.conf
```

Resolve:

```bash
getent hosts example.com
```

---

# 46. Network Hostname

```bash
hostname
hostnamectl
hostnamectl set-hostname server01
```

---

# 47. SSH

Connect:

```bash
ssh user@server
```

Specific port:

```bash
ssh -p 2222 user@server
```

Execute command:

```bash
ssh user@server "uptime"
```

---

## SSH Keys

Generate:

```bash
ssh-keygen
```

Copy:

```bash
ssh-copy-id user@server
```

Files:

```bash
~/.ssh/id_rsa
~/.ssh/id_rsa.pub
~/.ssh/authorized_keys
~/.ssh/known_hosts
```

---

# 48. SCP

Upload:

```bash
scp file user@server:/tmp/
```

Download:

```bash
scp user@server:/tmp/file .
```

Directory:

```bash
scp -r directory user@server:/tmp/
```

---

# 49. Time

```bash
date
timedatectl
```

Change timezone:

```bash
timedatectl list-timezones
timedatectl set-timezone Europe/Berlin
```

---

# 50. Useful Diagnostic Commands

```bash
uptime
free -h
df -h
lsblk
ip a
ip r
ss -tulnp
ps aux
top
journalctl -p err
dmesg -T
```

A quick Linux health check:

```bash
uptime
free -h
df -h
ps aux --sort=-%mem | head
ps aux --sort=-%cpu | head
ss -tulnp
journalctl -p err -b
```

---

# 51. Command Documentation

Manual:

```bash
man ls
man chmod
man 5 passwd
```

Search manual:

```bash
apropos network
man -k network
```

Short help:

```bash
command --help
```

Shell builtins:

```bash
help cd
help export
```

---

# 52. Commands Worth Knowing by Heart

```bash
ls
cd
cp
mv
rm
mkdir
cat
less
head
tail
grep
find
sed
awk
cut
sort
uniq
wc
chmod
chown
ln
df
du
lsblk
mount
ps
kill
jobs
systemctl
journalctl
dmesg
ip
ss
ping
dig
ssh
scp
tar
apt
dnf
crontab
```

---

# 53. Useful Command Combinations

Find large files:

```bash
find / -type f -size +500M 2>/dev/null
```

Find process listening on a port:

```bash
ss -ltnp | grep ':8080'
```

Find high-memory processes:

```bash
ps aux --sort=-%mem | head
```

Find high-CPU processes:

```bash
ps aux --sort=-%cpu | head
```

Search logs:

```bash
journalctl -u nginx | grep -i error
```

Follow logs:

```bash
journalctl -fu nginx
```

Find files modified during last 24 hours:

```bash
find /etc -type f -mtime -1
```

List users:

```bash
cut -d ':' -f1 /etc/passwd
```

List users with real login shells:

```bash
awk -F ':' '$7 !~ /(nologin|false)/ {print $1,$7}' /etc/passwd
```

Check disk usage:

```bash
du -xh /var | sort -h | tail -20
```

Check failed systemd services:

```bash
systemctl --failed
```

Check listening services:

```bash
ss -lntup
```

---

# 54. LPIC-1 Files Worth Remembering

```text
/etc/passwd
/etc/shadow
/etc/group
/etc/fstab
/etc/hosts
/etc/resolv.conf
/etc/nsswitch.conf

/etc/profile
/etc/bash.bashrc

/etc/crontab
/etc/cron.d/

/etc/systemd/system/
/usr/lib/systemd/system/

/etc/ssh/ssh_config
/etc/ssh/sshd_config

/etc/apt/
/etc/yum.repos.d/

/var/log/
/proc/
/sys/
```

---

## Final Note

The goal is not to memorize every Linux command.

For LPIC-1 level administration, focus especially on:

```text
Filesystem
Permissions
Users & Groups
Processes
systemd
Logs
Storage
Package Management
Shell
Text Processing
Networking
SSH
Cron
Boot & Kernel basics
```

And more importantly, learn how commands work together:

```text
command
    |
    v
filter
    |
    v
transform
    |
    v
redirect / action
```

Example:

```bash
ps aux \
  | grep nginx \
  | grep -v grep \
  | awk '{print $2}'
```

Linux becomes useful when commands are composed, not when 300 commands are memorized independently.
