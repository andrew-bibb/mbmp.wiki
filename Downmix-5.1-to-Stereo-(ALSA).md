If your sound system is ALSA Stereo and you have trouble hearing sound from DVD's with 5.1 theater sound you need to downmix the audio.  This is not something you do in _MBMP_, rather handle the downmix with _ALSA_. There are two ways to accomplish this, and both require you to create this file: `/etc/asound.conf`.

* **Method 1 - Use vdownmix plugin** (Arch Linux package alsa-plugins).  
Add the following lines to the `asound.conf` file:

    \# surround downmix - using plugin (requires alsa-plugins)  
    pcm.!downmix51 {  
    type vdownmix  
    slave.pcm "surround51"  
    }  

    pcm.!default "plug:downmix51"

* **Method 2 - Map the channels manually**.  
Add the following lines to the `asound.conf` file:

    \#5.1 to stereo downmix - manual with no plugin  
    pcm.!default {  
    slave.pcm front  
    slave.channels 2  
    type route          \# input output  scaling  
    ttable.0.0 1        \# fl    left    100  
    ttable.1.1 1        \# fr    right   100  
    ttable.2.0 1        \# rl    left    100  
    ttable.3.1 1        \# rr    right   100  
    ttable.4.0 0.5      \# ctr   left    50  
    ttable.4.1 0.5      \# ctr   right   50  
    ttable.5.0 0.5      \# lfe   left    50  
    ttable.5.1 0.5      \# lfe   right   50  
    }