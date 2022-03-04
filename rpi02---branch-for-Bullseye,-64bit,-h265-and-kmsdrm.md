### NEW VERSION of Chiaki for the Raspberry Pi - RPI02  
  
The point of doing this new version is to pick up the latest RPi and other updates for Mesa, FFmpeg and SDL2 to enable the following improvements over the previous rpi01 version of Chiaki for the RPi:  

* Works with both h264 and h265 codecs. (HDR with h265 will not work until the RPi engineers figure that one out)  
* Gamepad navigable GUI with some basic settings.  
* Displays on the tty/CLI screen using KMSDRM.  (Ie without X11)  
* OpenGL display on the Desktop.  
* Can build on Arm 32bit and 64bit ,RPiOS and Ubuntu.  
* Does not use the legacy RPiOS display stack.
* (Still works with both PS4 & PS5 same as before)  

The previous (rpi01 version) hardware decode and display is using mmal/ilclient which is an old API that doesn't work fully on 64bit OS's and also is not maintained and therefore never will. The Raspberry team has instead been improving and promoting the v4l2m2m hardware decoders. Additionally support for kmsdrm rendering, ie straight to screen rendering when not under X11, has been established as a new standard and support for that has improved.  
  
### This RPI02 branch version is primarily meant to be run from the tty/cli.   
It works on the Desktop too but doesn't run as smooth then.  
    
Dependencies, tested versions:
- c/c++ compiler with c++17, cmake
- Mesa 21.3.0 as minimum.   (the kmsdrm display is dependent on recent Mesa)  
- Recent FFmpeg      (the one included in RpiOS Bullseye is ok)  
- SDL2 2.0.17     (2.0.18 is a safer minimum)  
- libevdev, libudev  

## Install Instructions  
Soon.  



***

Missing/ToDo's on this new version:    
- Add Rumble back.  
- Add back imu Motion Input from PS controllers.  
- Per architecture build specifics.  
- Support for more than one Playstation host in availablility list.  