1. Boot the OSS vm with `CentOS-7-x86_64-Minimal-1708.iso` as a live CD
2. Install CentOS and reboot
3. Configure network
4. Install dependencies and recommended packages and tools
```bash
## dependencies from http://lustre.ornl.gov/lustre101-courses/content/C1/L3/LustreBasicInstall.pdf, page 10
yum install perl libgssglue net-snmp libyaml sg3_utils openmpi lsof rsync
## useful tools
yum install wget net-tools telnet 
```
5. Configure the system
```bash
## Ensure that each machine has a non-loopback entry for itself in /etc/hosts
echo "" > /etc/hosts
## Create an entry in /etc/modprobe.d/lustre.conf
echo "options lnet networks=tcp" > /etc/modprobe.d/lustre.conf
## Disable firewall
systemctl disable firewalld
systemctl stop firewalld
## Disable SELinux
sed -i '/^SELINUX=/c\SELINUX=disabled' /etc/sysconfig/selinux
```
6. Get Lustre RPM packages
```bash
> cat to_download
https://downloads.hpdd.intel.com/public/lustre/latest-release/el7/server/RPMS/x86_64/lustre-2.10.2-1.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/lustre/latest-release/el7/server/RPMS/x86_64/lustre-iokit-2.10.2-1.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/lustre/latest-release/el7/server/RPMS/x86_64/lustre-osd-ldiskfs-mount-2.10.2-1.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/lustre/latest-release/el7/server/RPMS/x86_64/lustre-tests-2.10.2-1.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/lustre/latest-release/el7/server/RPMS/x86_64/kmod-lustre-2.10.2-1.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/lustre/latest-release/el7/server/RPMS/x86_64/kmod-lustre-osd-ldiskfs-2.10.2-1.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el7/RPMS/x86_64/e2fsprogs-1.42.13.wc6-7.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el7/RPMS/x86_64/e2fsprogs-libs-1.42.13.wc6-7.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el7/RPMS/x86_64/libcom_err-1.42.13.wc6-7.el7.x86_64.rpm
https://downloads.hpdd.intel.com/public/e2fsprogs/latest/el7/RPMS/x86_64/libss-1.42.13.wc6-7.el7.x86_64.rpm
> wget $(cat to_downloads)
```
Lustre servers uses a modified linux kernel as their OS. 

7. Install lustre kernel RPM
```bash
yum localinstall lustre-2.10.2-1.el7.x86_64.rpm
```