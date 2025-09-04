Install NFS to server and client
###########################
sudo apt update
sudo apt install nfs-kernel-server
sudo apt install nfs-common

# Marking share directory
sudo chown nobody:nogroup $YOUR_SHARE_DIRECTORY
# Naming sharing directory on file
sudo nano /etc/exports   add string etc-->  /srv/nfs/share 192.168.1.38(rw,sync)    |  directory client(option)
sudo exportfs -ra
# Open ports 111 and 2049 on server
sudo ufw allow 111
sudo ufw allow 2049
# Restarting NFS-Kernel on srever
sudo systemctl restart nfs-kernel-server

# CLIENT SETUP
#######################
# Setup mount point
sudo mkdir -p /mnt/nfs/share
# Direction NFS-Server
sudo mount $IP_NFS_SERVER:/$ROUTE_SHARE_DIRECTORY $ROUTE_MOUNT_DIRECTORY
# For automatic mount on every restaring add this string in file /etc/fstab:
$IP_SERVER:/EXPORT_DIRECTORY MOUNT_DIRECTORY nfs defaults 00         | etc: 192.168.1.38:/srv/nfs/share /mnt/nfs/share nfs defaults 0 0
# Testing
df -h

# SETUP WEB-SERVER VIEW
apt install apache2
# MOUNT AVAILIBLE NFS DIRECTORY IN DIRECTORY FOR WEB-SERVER (ETC /var/www/html/nfs)
sudo mkdir -p /var/www/html/nfs
sudo mount -t nfs $IP_NFS_SERVER:/PATH/TO/NFS /MOUNT/DIRECTORY
