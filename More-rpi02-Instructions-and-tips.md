## Set CMA memory split  
According to the Rpi engineer team you should not need to alter the GPU memory split from now on when using Bullseye. Apparently that's only for the legacy graphicas+display stack. But if you're planning on using h265/hevc decode with a PS5 you might need to increase your CMA memory allocation. So if you see some hevc decode errors you might try editing your `/boot/config.txt` from,  
  
`dtoverlay=vc4-kms-v3d`  
to  
`dtoverlay=vc4-kms-v3d,cma-256`  

