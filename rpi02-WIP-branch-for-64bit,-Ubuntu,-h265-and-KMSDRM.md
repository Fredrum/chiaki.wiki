### NEW AND ENTIRELY IN PROGRESS CHIAKI VERSION for the Raspberry Pi - RPI02  
(and I'm working very slowly)  
  
The point of doing this new version is to pick up the latest RPi and other updates for Mesa, FFmpeg and maybe SDL2 to enable the following improvements over the previous rpi01 version of Chiaki:  

* Ability to run on Raspberry 64bit OS's, such as Ubuntu.
* Being able to use the more efficient h265/hevc video codec.
* Rendering directly to screen from the tty/cli without needing --platform eglfs.

The current (rpi01 version) hardware decode and display is using mmal/ilclient which is an old API that doesn't work on 64bit OS's and also is not maintained and therefore never will. The Raspberry team has instead been improving and promoting the v4l2m2m hardware decoders. Additionally support for kmsdrm rendering, ie straight to screen rendering when not under X11, has been established as a new standard and support for that has also improved.  
    
Planned features:     
* Both h264 and h265 codecs. (HDR with h265 will not work until the RPi engineers figure that one out)  
* Some standard setting choices in a GUI.  
* Some kind of v4l2+OpenGL decode and Display on the Desktop.  
* KMSDRM rendering in the CLI screen.  (No X11)  


Dependencies:
- Mesa 21.3.0 as minimum. (I haven't tested any lower. the drm path is dependent on recent Mesa)  
- Recent ffmpeg.  
- SDL2 2.0.17  
- libevdev-dev, libevdev, libudev


  
  



## Some BUILD Hints:

For Raspberry Pi Zero 2 - Bullseye  
Found SDL2: /usr/lib/arm-linux-gnueabihf/cmake/SDL2/sdl2-config.cmake (found version "2.0.14")  
Could NOT find FFMPEG (missing: avformat) (found version "56.51.100")  
Need:  sudo apt install libavformat-dev  
And:   sudo apt install libswscale-dev  
Also:  sudo apt install libdrm-dev  
Get:   nanogui-sdl - add to include paths:  /home/pi/dev/nanogui-sdl/  
and Move that 'Cursor' stuct in common.h  
Need to commit my edited drm_vout  
apt install libsdl2-image-dev libsdl2-ttf-dev  
add the cmake find files for sdl2 ttf and image  






### MESA Build Notes:

sudo pip3 install mako  
sudo apt install bison byacc flex  
sudo apt install libxcb-glx0-dev libxcb-shm0-dev libxcb-dri2-0-dev libxcb-present-dev  
sudo apt install libxshmfence-dev  

git clone https://github.com/mesa3d/mesa.git  
cd mesa  

meson --prefix /usr --libdir lib -Dplatforms=x11 -Dvulkan-drivers=broadcom -Ddri-drivers= -Dgallium-drivers=v3d,kmsro,vc4,zink -Dbuildtype=release build  
  
sudo ninja -C build -j3  
sudo ninja -C build install  
  
sudo apt install mesa-utils (for glxinfo)  
glxinfo -B  

The main hurdle was to figure out why the install doesn't trump the distro included old mesa. Also I'm wondering why that seems to be installed in two locations on Rasberry OS,  
/lib/arm-linux-gnueabihf  
/usr/lib/arm-linux-gnueabihf  

The one you build will get installed in the location pointed to by '--prefix /usr' seen above.  

Then what I did was,  
sudo nano /etc/ld.so.conf.d/000-AAA-Mesa.conf  
and just add  
/usr/lib  
Basically pointing to where you install the new mesa.  
I actually doubled up and also added '/usr/lib' to
/etc/ld.so.conf  
(I'm not 100% these worked though)  
  
sudo ldconfig  
Reboot  
  
Then if you run glxinfo -B you should get something like this at the printout bottom,  
`OpenGL vendor string: Broadcom`  
`OpenGL renderer string: V3D 4.2`  
`OpenGL version string: 2.1 Mesa 21.3.0-devel (git-c679dbe09c)`  