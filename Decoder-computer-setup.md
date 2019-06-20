_This page documents computer setup for running the SoundLab decoder._

Current instructions (as of mid-2019) describe the setup using a Mac Mini.

Table of Contents
=================

* [Installation](#installation)
* [Setup](#setup)
  * [Network](#network)
  * [Sleep](#sleep)
  * [Login](#login)
  * [Startup](#startup)
  * [Soundcard setup](#soundcard-setup)
  * [Application permissions in macOS Mojave](#application-permissions-in-macos-mojave)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc.go)

# Installation
Please refer to [README](https://github.com/mtmccrea/SoundLab.quark/blob/master/README.md) for download links.
* install drivers for the sound card used
* install JackOSX
    * because of an [issue with JackOSX](https://github.com/jackaudio/jack2/issues/424), after installation remove `JackRouter.plugin` from `/Library/Audio/Plug-Ins/HAL/`
        * `sudo mv /Library/Audio/Plug-Ins/HAL/JackRouter.plugin /Library/Audio/Plug-Ins/JackRouter.plugin`
* install JConvolver
* install SuperCollider
    * because of an issue with JackOSX, we use a custom build of SuperCollider
        * this build uses JACK backend directly
        * to obtain it, copy the SuperCollider from another decoder computer, or build it yourself, using the following CMake options:
            * ```cmake -G Xcode -DCMAKE_PREFIX_PATH=`brew --prefix qt5` -DSUPERNOVA=ON -DAUDIOAPI=jack ..```

* install prerequisites for SoundLab.quark
* install SoundLab.quark
# Setup
## Network
Currently we use self-assigned IPs for communicating from the user machine to the decoder.
On the decoder, **set the self-assigned IP manually**, to facilitate faster connection when plugging in user machine. 

Howto: let the decoder self-assign the IP, copy the address, select "use manual IP", paste IP address

Firewall can (should?) be turned on, however `Python` might need to be explicitly granted network access.
## Sleep
* computer should be set to not go to sleep when the screen turns off
* set screen to turn off after a short time
## Login
Set computer to automatically log in the desired user
## Startup
* in SuperCollider, add appropriate code to start SoundLab when SuperCollider starts (refer to [README](https://github.com/mtmccrea/SoundLab.quark/blob/master/README.md))
* set SuperCollider to start at login 
    * one way is to right-click SuperCollider's icon in the doc and select "Options > Open at Login"
## Soundcard setup
### Room 205
Currently we use soundcard's routing to permanently connect 1/8" input to the front two speakers. The connection goes as follows:

`1/8" cable` >> `Fireface inputs 1-2` >> (routed in Fireface's TotalMix) >> `Fireface SPDIF output` > `RME HDSPe MADI FX AES/EBU input` > (routed in HDSPe's TotalMix) > `outputs 76 (left) and 66 (right)`
## Application permissions in macOS Mojave
At the time of writing this (June 2019) there seem to be issues with applications in macOS not distributed by identified developers. The issues are with privacy settings, in our case with **"accessing microphone"** and controlling the computer through **"accessibility"** functionality (the latter is used to control RME Fireface settings, so applies only if Fireface is used). These settings are in `System Preferences > Security & Privacy > Privacy`.
* if sound input is not working
    * remove SuperCollider from apps having access to microphone
    * restart SuperCollider
        * if dialog shows up requesting permission for SuperCollider to use Microphone then accept
* if settings in Fireface Settings app are not adjusted
    * remove SuperCollider from apps allowed to control the computer (in `Accessibility` category)
    * restart SuperCollider
        * if dialog shows up requesting permission for SuperCollider to control this computer, accept
        * if the dialog did not show up or if the control still does not work:
            * manually add SuperCollider to the list
            * manually add `/usr/bin/osascript' to the list
    * restart SuperCollider