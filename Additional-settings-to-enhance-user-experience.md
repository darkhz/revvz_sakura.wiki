Here, I outline some tweaks that I use in my kernel zips to ensure better performance and stability.

Schedutil settings:
===================
        up_rate_limit_us to 10000, and
        down_rate_limit_us to 20000 [1]

GPU settings:
=============
         default GPU governor set to simple_ondemand [2], and
         
         default powerlevel set to 6 [3]

VM settings:
============
        dirty_ratio to 40, and
        vfs_cache_pressure to 60 [4].

Misc settings:
==============
**TCP Congestion algorithm:** westwood+ [5]

Footnotes:
==========
\[1\]: [557759512e7e3e7764fa6e44d98ecff8d829f2ca](https://github.com/laststandrighthere/vimb_kernel_vince/commit/557759512e7e3e7764fa6e44d98ecff8d829f2ca)

\[2\]: Since setting to this governor activates the GPU cdev (cooling device),read its Kconfig

\[3\]: So that GPU doesn't consume too much power on idle

\[4\]: [681e4d5a45855651fe0158f6f2c924e02449e4c0](https://github.com/tytydraco/kernel_oneplus_sm8150/commit/681e4d5a45855651fe0158f6f2c924e02449e4c0)

\[5\]: Since this algorithm is very stable and highly performant, after testing