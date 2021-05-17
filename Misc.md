`lscpu` display information about the CPU architecture.  

## How to create a bootable usb 
First find out the device this USB corresponds to.   
`lsblk` or `diskutil list` on macOS can be used for this.  
Unmount the USB device `umount /dev/sda`.  
Using dd utility write iso to the USB drive.  
`dd if=CentOS-8.2.2004-x86_64-boot.iso of=/dev/disk2 bs=1m`