These are **obsolete** instructions describing setup of linux machines to serve as Ambisonics decoders in DXARTS sound labs. They were copied here from department's old Wiki

Intro
========================================

 
These are instructions for setting up the linux decoder machines in 113/117/205. Software setup is fairly similar in these rooms.

Differences are marked as

*   **113:**
*   **117:**
*   **205:**

as they occur throughout the page.

**Text in bold** indicates either commands that should be entered in terminal, contents of configuration files or parameters to be set.

  

Installation
============

*   [Ubuntu Studio 12.04.02 64bit LTS](http://cdimage.ubuntu.com/ubuntustudio/releases/12.04.2/release/ubuntustudio-12.04.2-dvd-amd64.iso) (LTS - Long Term Support; supported until 2017)
*   hostnames:
    *   **113:** dx113decoder.dxarts.washington.edu
    *   **117:** dx117decoder.dxarts.washington.edu
    *   **205:** dx205decoder.dxarts.washington.edu
*   IP and network configuration:
    *   (refer to DXARTS staff)
*   user: audioadmin
*   password: (refer to DXARTS staff)
*   system preparation: enable UEFI boot, configure CPU fan speed, disable hyperthreading!
*   set all case fans to lowest setting (seems to provide more than enough cooling anyway) - optionally disable top fan if still too loud (but check temperatures afterwards!)
*   in this system Internet is connected to the built in LAN port (eth0) and internal network (mostly for netjack) is connected to PCIe card LAN port (eth1)
*   **UPDATES:**  
    use Update Manager application; in settings keep only security updates. Update with caution, this might break things (particularly audio driver in 205).  
    Quick reference: to reinstall the driver, run  
    **sudo make install**
    from driver's source directory (should be in ~/src).

Post-installation
=================

*   provide updated packages (most notably jakckd2) - seems stable so far
    * instructions at [https://help.ubuntu.com/community/UbuntuStudioPreparation](https://help.ubuntu.com/community/UbuntuStudioPreparation)
    * **sudo add-apt-repository ppa:kxstudio-team/ppa**
    * **sudo apt-get update**
    * **sudo apt-get dist-upgrade**
*   get additional packages
    *   general:  
    ****sudo apt-get install** chromium-browser mesa-utils** **emacs git**
    *   networking:  
    **sudo apt-get install netatalk afpfs-ng-utils ssh x11vnc apache2 git**
    *   for creating packages from compiled software  
    **sudo apt-get install checkinstall**
    *   install ruby (needed for OscPipe class):  
    **sudo apt-get install ruby1.9.1**
    *   install jconvolver for convolution-based dsp  
    **sudo apt-get install jconvolver**
*   general usability tweaks
    *   leave default xfce desktop
    *   enable auto login for user **audioadmin**  
    (either during installation or through Users and Groups)
    *   in **Additional Drivers** disable proprietary nvidia driver (if used)
*   set governor (CPU frequency scaling) to "performance" - needed for smooth 96k operation
    *   **sudo apt-get install cpufrequtils**
    *   set the governor at startup:  
    **sudo gedit /etc/default/cpufrequtils**  
    then put this content in it:  
    **\# valid values: userspace conservative powersave ondemand performance  
    \# get them from cat /sys/devices/system/cpu/cpu0/cpufreq/scaling\_available\_governors  
    GOVERNOR="performance"**
    *   disable auto set governor to "ondemand"  
    **sudo update-rc.d -f ondemand remove**
    *   make sure there's no activated cpu scaling panels in Application Autostart (Settings - Settings Manager - Session and Startup)
    *   save and reboot
    *   check the cpu freq settings: **cpufreq-info**
*   get the current soundlab files from the git repository
    *   **cd ~/Documents**
    *   **git clone git@<our.git.server>:soundlab.git**
    *   refer to get cheat sheet if you need to update the repository... in a nutshell, after making changes:
        *   go to soundlab directory  
        **cd ~/Documents/soundlab/**
        *   add files  
        **git add .**
        *   commit changes  
        **git commit -m "comment what was changed"**
        *   push changes  
        **git push**
        *   also, to pull changes from the server:  
        **git pull**
*   jack
    *   currently should be at version 1.9.9.5 (or 1.9.10) - thanks to kxstudio ppa (look above)
    *   !! IMPORTANT !! set security limits...  
        In the file  
        **sudo gedit /etc/security/limits.conf**  
        add following:  
        **@audio -rtprio 99  
        @audio -nice -19  
        @audio -memlock unlimited**
    *   also make sure user audioadmin is in "audio" group
*   supercollider
    *   prerequisites  
    **sudo apt-get install build-essential libqt4-dev libqtwebkit-dev libjack-jackd2-dev libsndfile1-dev libasound2-dev libavahi-client-dev libicu-dev libreadline6-dev libfftw3-dev libxt-dev pkg-config cmake **cmake-curses-gui**subversion git**
    *   clone git repository (stable branch)  
    **git clone --recursive -b 3.6 [https://github.com/supercollider/supercollider.git](https://github.com/supercollider/supercollider.git)**
    *   configure  
    **mkdir build**  
    **cd build**
    **ccmake ..**
    *   make  
    **make**
    *   install  
    **sudo checkinstall**
    change package name to **supercollider-common** and version to **1:3.6.5** (or another applicable, otherwise system will try to update it to an old one from the main repository)
    *   get sc3-plugins  
    **git clone --recursive [https://github.com/supercollider/sc3-plugins.git](https://github.com/supercollider/sc3-plugins.git)**
    *   configure and install like SC
    *   make Ubuntu never try to upgrade this package  
    Open Synaptic package manager  
    Find supercollider  
    Select it  
    Menu Package -> Lock version
    *   Quarks:  
    AmbIEM, Ctk, LinuxExternal, Tendency,  
    custom classes (should eventually be attached to this page?):  
    SoundLab, SoundLabHardware, SoundLabGUI, OscPipe, interface.sc
    *   symlink classes from the git repository to SC's extensions folder:  
    **ln -s ~/Documents/soundlab/SoundLab\_classes/ ~/.local/share/SuperCollider/Extensions/**  
    or use file manager (Nautilus) for that
    *   create directory for additional (support) files  
    **mkdir ~/Documents/SoundLabSupport**
    *   put support files in the directory above and if necessary symlink them to SC's extensions folder.
        *   **~/Documents/SoundLabSupport/SoundLabKernelsNew** - kernels
        *   various test files can go in this directory as well
    *   set up system to start on SC start: 
        *   open SuperCollider IDE
        *   File -> Open startup file
        *   put following in it:  
            **l = SoundLab.new(48000);**
        *   save
*   **205:** audio card - currently using RME HDSPe MADI FX with beta driver
    *   driver and instructions at [https://github.com/adiknoth/madifx](https://github.com/adiknoth/madifx)
*   node.js (for SC web interface - to be phased out once a better solution is found)
    *   **sudo apt-get install npm** (should pull node.js as well)
    *   **npm install ws connect omgosc midi** (for web interface - note: those will be installed from the directory you invoke them - I think it needs to be in the directory where node server is located - in Extensions: interface.js.sc/server)
    *   user programs can't usually listen to traffic on ports lower than 1024; our web gui listens by default on port 8080, so can be accessed at [http://computername.local:8080](http://computername.local:8080/); to make it easier, we'll use apache and a simple website (see below) to redirect user to port 8080 when s/he request [http://computername.local](http://computername.local/)
*   web interface
    *   used only to redirect we requests to port 8080
    *   change apache configuration so default address ([http://localhost](http://localhost/)) points to www directory in the SoundLab folder  
    **cd /etc/apache2/sites-available/**  
    **sudo cp default default.old**  
    **sudo gedit default**  
    replace all occurences of  
    **/var/www**  
    with  
    **/home/audioadmin/Documents/soundlab/www**  
    save; then restart apache  
    **sudo service apache2 restart**
*   network
    *   configure network (if not done already) - see information on top of the page
    *   setup sharing for internal subnet: Right click network icon in top right -> Network Setting -> Network Connections -> Choose connection NOT used for external network; Edit -> IP4 settings -> Method: shared to other computers
    *   firewall  
    **sudo ufw enable**  
    **sudo ufw allow 22** //ssh  
    **sudo ufw allow 5353** //zerconf service discovery  
    **sudo ufw allow 548** //afp (file transfer)  
    **sudo ufw allow in on eth1 to any** //to open firewall on local network... for vnc and anything else  
    [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)
    *   set hostname (see top of the page)  
    **sudo gedit /etc/hostname**
    *   set hostname also in hosts file (not sure if necessary)  
    **sudo gedit /etc/hosts**
*   afp share
    *   if doesn't exist, create folder in audioadmin's home folder:  
    **Public**
    *   edit afpd.conf  
    **sudo gedit /etc/netatalk/afpd.conf**
    *   add as last line:  
    **\- -tcp -noddp -uamlist uams\_randnum.so,uams\_guest.so,uams\_dhx.so,uams\_dhx2.so -nosavepassword**
    (! note no spaces between module names !)
    *   edit AppleVolumes.default  
    **sudo gedit /etc/netatalk/AppleVolumes.default**
    *   add as the last line  
    **/home/audioadmin/Public/ "Shared" allow:nobody**
*   vnc
    *   create password for vnc: x11vnc -storepasswd (used same password as for audioadmin user... there are some security considerations to this...) - store it in default location
    *   to start it (test):  
    **x11vnc -usepw -safer -cursorpos -forever -loop -repeat -avahi**
    *   create file:  
    **sudo gedit /etc/lightdm/display-setup-script.sh**
    with following contents:  
    **#!/bin/sh/**
    **ps cax | grep x11vnc >/dev/null**
    **if \[ "$?" -eq "0" \]; then**
    **echo "x11vnc already running"**
    **else**
    **echo "starting x11vnc"**
    **nohup x11vnc -usepw -safer -cursorpos -forever -loop -repeat -avahi -rfbauth /home/audioadmin/.vnc/passwd -auth /var/run/lightdm/root/:0 > /var/log/x11vncbackground.log &**
    ****fi**  
    this will start x11vnc before login, but only if it's not already running; it should run presistently
    *   Important: make the file executable!  
    **sudo chmod +x** **/etc/lightdm/display-setup-script.sh**
    *   edit file  
    **sudo gedit /etc/lightdm/lightdm.conf**  
    then add line  
    **display-setup-script = /etc/lightdm/display-setup-script.sh**  
    to the file
    *   notes:
        *   recent version of X11vnc seems to be fairly robust...
        *   X11vnc should start before login, so it should work fairly transparently
        *   currently X starts without monitor and sets default resolution at 1024x768; this can be changed "per session" by typing in terminal  
        **xrandr -d :0 --fb 1400x900** (example resolution)
        *   also, to use the physical monitor, it needs to be connected before logging in
*   Automatically start SuperCollider on boot and adjust other automatically starting apps
    *   go to **Application menu -> Settings -> Settings Manager -> Session and Startup -> Application autostart**  
    Click **Add**  
    Name: **SuperCollider**  
    Command: **scide**
    *   unselect: **PulseAudio Sound System, XFCE Volume Daemon, Update Notifier, Check for new hardware drivers, Printer Queue Applet, Zeitgeist Datahub**
*   to check temperatures
    *   set up lm-sensors  
    **sudo apt-get install lm-sensors**  
    **sudo sensors-detect**  (yes to all questions, then reboot so kernel extension loads)
    *   check temperatures under stress  
    for cpu load use _stress:  
    **sudo apt-get stress**  
    **stress --cpu 4 --timeout 60s**  
    then check temperature while this is running, in another terminal  
    **sensors**

NetJack testing notes - left for reference purposes
===================================================
*   using dedicated audio interface (as opposed to netjack) between user machine and the decoder yields a much more robust system (more stability and less cpu load)
*   network performance
    *   preliminary tests on internal network showed ~300MBit transfer between MacBook Pro (Core 2 duo) and the decoder machine. Could be better... but might depend on MacBook more than anything else.  
    to perform the test:
        *   on the server run:  
        (**sudo apt-get install netcat-traditional** if needed)  
        **nc.traditional -v -v -l -n -p 2222 > /dev/null**
        *   on client (OS X) run  
        **time yes | nc -v -v -n 10.42.0.1 2222 > /dev/null** (substituting IP if necessary)
        *   after couple seconds close the connection from client, then calculate transmitted data / time
*   In general - NetJack is not that stable. It's fairly easy to get audio dropouts, especially with higher channel counts.
*   Changing MTU size (turning on Jumbo Frames of 9000) didn't make any change (2013.07.05)
*   Tested parameters - maximum number of channels  
    machines: 113 decoder (WIP) and MacPro 1.1  
    Generally higher channel counts result in 12-20% cpu load on the slave computer.  
    
   | Outputs/Inputs (Slave) | Period size (Master) | Network latency | Sampling rate | notes                           |
|------------------------|----------------------|-----------------|---------------|---------------------------------|
| 28/2                   | 128                  | 5               | 96 kHz        | low period size - CPU demanding |
| 28/2                   | 256                  | 1               | 96 kHz        |                                 |
| 20/2                   | 512                  | 1               | 96 kHz        | dropouts when >20 channels      |
| 4/2                    | 512                  | 1               | 96 kHz        | seems relatively stable         |