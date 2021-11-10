### NEW AND ENTIRELY IN PROGRESS CHIAKI VERSION for the Raspberry Pi - RPI02  
(and I'm working very slowly)  
  
The point of doing this new version is to pick up the latest RPi and other updates for Mesa, FFmpeg and maybe SDL2 to enable the following improvements over the previous rpi01 version of Chiaki:  

* Ability to run on Raspberry 64bit OS's, such as Ubuntu.
* Being able to use the more efficient h265/hevc video codec.
* Rendering directly to screen from the tty/cli without needing --platform eglfs.

The current (rpi01 version) hardware decode and display is using mmal/ilclient which is an old API that doesn't work on 64bit OS's and also is not maintained and therefore never will. The Raspberry team has instead been improving and promoting the v4l2m2m hardware decoders. Additionally support for kmsdrm rendering, ie straight to screen rendering when not under X11, has been established as a new standard and support for that has also improved.  
  
I have tested my rpi02 branch version on Ubuntu 21.04 64bit and Raspberry OS 32bit.  
It is early days for me on this and it currently has the **following limitations**:  

**Only DRM rendering. Ie only from the tty/cli. Doesn't work on the Desktop.**  
**No GUI so no selectable settings. PS4 + H264 is currently hardcoded in.**  
**CPU use is higher now with v4l2+ffmpeg so might not work on RPi Zero for example**
  
Planned features:     
* Both h264 and h265 codecs. (HDR h265 will not work until the RPi engineers figure that one out)  
* Some standard setting choices in a GUI.  
* Support for MMAL/Ilclient decoder on the 32bit OS's.  
  
Maybe Features:  
* Some kind of v4l2+OpenGL decode and Display on the Desktop. This might be a tad laggy.  
* Investigate if Wayland can do DRM rendering on the Desktop.  


Dependencies needed:
- Mesa 21.3.0 as minimum. (I haven't tested any lower. the drm path is dependent on recent Mesa)  
- Custom ffmpeg from https://github.com/jc-kynesim/rpi-ffmpeg,  branch named "test/4.3.2/rpi_main".  
  
  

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





Hopefully these dependencies will be fullfilled once the Raspberry OS rolls over to Bullseye.  
I just updated my Ubuntu and it seems like the Mesa version is already there. Check that before you build a custom one if you're using Ubuntu.  

### FFMPEG Build notes:  

sudo apt update  
sudo apt full-upgrade  
  
sudo apt install cmake  (sudo apt install build-essential)  
sudo apt install meson libepoxy-dev libxcb-dri3-dev libxcb1-dev libx11-dev libx11-xcb-dev libdrm-dev  
sudo apt install libudev-dev  
sudo apt install libglfw3-dev libgles2-mesa-dev  
sudo apt install libsdl2-dev  
  
pi-util/conf_native.sh --noshared

NOTE should change the --prefix path to somethings like /usr, also try w/o noshared  
(**look for out device vout_drm and vout_egl**)  
cd out/armv7-buster-static-rel  (or other on aarch64/Ubuntu)  
make -j3  
  
In the main chiaki/CMakeLists.txt near the top there's a place to set the path to your own ffmpeg build:  
`#temp`  
`set(RPI_FFMPEG_PATH "/home/ubuntu/dev/rpi-ffmpeg/out/arm64-hirsute-shared-rel/")`  
  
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


### Configuring the Raspberry Pi  

You'll need to add some config settings on your raspberry Pi too. These are found in slightly different locations for Raspberry OS and Ubuntu.  
Under Raspberry OS edit this file:  
`/boot/config.txt`  
  
But under Ubuntu you can find the same file here:  
`/boot/firmware/config.txt`  
  
The settings you want to add is at a minimum:
`dtoverlay=rpivid-v4l2`  
This loads the v4l2 hardware decode drivers.  
  
You might also need to increase your GPU memory split to 128mb  
and possibly increase your CMA memory allocation. I don't have reliable advice for this.  

Then you'll finally need to add a new temporary config file,  
`~/.config/Chiaki/rpi_settings.conf`  
Which needs to have the following two lines:  
(with the actual info taken from your original 'Chiaki.conf')  
`registkey:427f381f`  
`rpKey_morning:\xf1@\xf8\a\\\x9cT\x72z\x18\x5\xb5\xbc\x60\xca\x15`  
  

I'm interested to hear if you are not able to build and make this work on your Raspberries and what Linux distros you're trying so if you're having problems please put a new post under the 'Issues' section.  
  
To be continued...


