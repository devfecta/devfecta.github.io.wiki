### Ubuntu Display Issues
If a monitor isn't displaying correctly after a new install or update.

Identify graphics card model and recommended driver.
```
ubuntu-drivers devices
```
Install all recommended drivers.
```
sudo ubuntu-drivers autoinstall
```
Install a specific driver.
```
sudo apt install nvidia-driver-510
```
### Change Time Zone
```
sudo dpkg-reconfigure tzdata
```
### Get LSB (Linux Standard Base) and distribution-specific information
```
lsb_release -a
```
### Install *htop*
*htop* is an interactive real-time process monitoring application.
```
sudo apt install htop
```
### Find Running Processes and Get the PID
```
ps aux | grep node
```
### Stop the Process
```
sudo kill -9 <PID>
```
# Make a Bootable USB Drive from an ISO
Make sure to verify the drive's location beforehand.
```
umount /dev/sdb*  // Unmount the drive.
sudo mkfs.ext4 -t /dev/sdb –I  // Format the drive.
sudo dd if=<location and name of ISO file> of=<location of the USB drive Example: /dev/sdb> status="progress" bs=4M; sync
```