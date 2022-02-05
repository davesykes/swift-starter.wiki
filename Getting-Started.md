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
1. Install swift https://www.swift.org/download/   https://gist.github.com/Jswizzy/408af5829970f9eb18f9b45f891910bb
    1. Download ubuntu 20.04 version of swift (click on the ubuntu 20.04 name in the first column)
    1. start terminal on ubuntu
    1. go to your downloads folder: `cd ~/Downloads`
    1. decompress the archive: `tar xfz swift-5.5.2-RELEASE-ubuntu20.04.tar.gz`
    1. move it to a good place: `sudo mv swift-5.5.2-RELEASE-ubuntu20.04 /usr/share/swift`
    1. add it to your path: `echo export PATH=/usr/share/swift/usr/bin:$PATH` >> ~/.bashrc
    1. reload shell context: `source ~/.bashrc`
    1. test it: `swift -v`
    1. this should show some bits about your running environment (eg it's on linux), you are now running the swift REPL (Read–eval–print loop) shell
    1. test it: `1+2` should return 3
    1. exit it: `:exit`
1. Install Vapor cli helper
    1. see https://docs.vapor.codes/4.0/install/linux
    1. start terminal on ubuntu
    1. `cd ~/Downloads`
    1. `git clone https://github.com/vapor/tooolbox.git`
    1. `cd toolbox`
    1. `git checkout 13.8.8` Use the latest version number see: https://github.com/vapor/toolbox/tags
    1. `make install`
1. Install VSCode
    1. see https://code.visualstudio.com/docs/setup/linux
    1. in a browser go to https://code.visualstudio.com/Download and download the .deb file (just save the file, not run it)
    1. start terminal on ubuntu
    1. `cd ~/Downloads`
    1. `sudo apt install ./code<tab>` use the tab autocomplete to fill in the filename
    1. check it runs OK
    1. `code .` - starts vs code in the current folder
    1. when it's running right click on the vs code icon in the favourites bar on the left and add to favourites
1. Set up git
    1. start terminal on ubuntu
    1. `git config --global user.email xyz@abc.com`
    1. `git config --global user.name xyz`
1. Create test vapor program
    1. start terminal on ubuntu
    1. `cd ~`
    1. `mkdir projects` or whatever you want to call it
    1. `cd projects`
    1. `vapor new hello -n`
    1. `cd hello`
    1. `swift run`
    1. wait for it to say `[ NOTICE ] Server starting on http://127.0.0.1:8080` (might be worth fiddling with VirtualBox settings to allocate more cpus to this box)
    1. Copy the address, open a browser and paste it in and open the page, it should display `It works!`
1. Make a change
    1. CTRL+C to stop the running program
    1. `code .` to open VS Code in this folder
    1. Open Sources->App->routes.swift
    1. Copy the "Hello" block of code, in the new block change Hello to your name, and make the message something interesting
    1. CTRL+S to save
    1. go back to the terminal window
    1. `swift run`
    1. in the browser go to http://localhost:8080/<yourname> and it should show your interesting message

    

