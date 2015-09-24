To play optical disks it is necessary to tell MBMP which optical drive to read from.  There are several ways of doing that which are described below.  **If you only have a single drive in your system you may skip the Playing section as MBMP will default to /dev/sr0.**

## Specifying the Drive
### Command Line
If you wish to specify the drive location from the command line use the -C command line option for the Audio CD drive and -D for the DVD drive.  Format would be: `-C /dev/sr0` and `-D /dev/sr0`.  Replace /dev/sr0 with the path to the CD and DVD drives in your system.

### From the Player Window
On startup MBMP will scan your system looking for optical drives and will present the results in the selection boxes at the bottom of the GUI window.  Simply select the the proper drive for each.

### From Saved Settings
The drive locations may be set in the preferences dialog box.  If set here the setting will be retained between boots provided the **Use Start Options** is checked.

## Playing
To play a disk insert it into the drive, make sure the drive agrees with what you've told the program, then select the start button immediately to the right of the selecton box in the GUI. 

If an error box pops up it does not necessarily mean that you can't play the disk.  Close the box and try again, for some DVD's this needs to be done several times.  It sometimes takes a while for your system to register that you've inserted a disk, and we've noticed the problem is worse with DVD's, but that may just be a function of the specific hardware we are running.

## Disk Controls
![](https://cloud.githubusercontent.com/assets/6935544/10061646/b85fcca4-6228-11e5-93ee-3c7fb130235c.png)