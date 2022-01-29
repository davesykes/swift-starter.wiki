1. install virtual box : https://virtualbox.org
1. download ubuntu desktop 20.04 LTS ISO file https://ubuntu.com/download/desktop
1. create virtual machine in virtual box
    1. set memory to 8 GB, disk: 10GB dynamic
    1. mount cd to ISO file downloaded in step 2. above
    1. set to install ubuntu on new machine rather than just run it
1. Once ubuntu installed, add virtual box additions https://linuxconfig.org/virtualbox-install-guest-additions-on-ubuntu-20-04-lts-focal-fossa
    1. start terminal (equivalent of Windows cmd)
    1. run Notes: $ is command prompt, don't type this; sudo puts you into root (super admin) mode, you'll need to enter your password for the first time and every x minutes since last use
```
$ sudo add-apt-repository multiverse
$ sudo apt install virtualbox-guest-dkms virtualbox-guest-x11
$ restart -r now
```

5. Resize your screen - on virtual box toolbar, click on the screen icon (single monitor one) (virtual screen 1 -> select size)
1. Install swift https://www.swift.org/download/


    

