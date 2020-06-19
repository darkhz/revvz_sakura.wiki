For **ROM developers** who wish to use this source,

For a more optimal experience for your ROMs while using a kernel compiled with this source,you'll have to make
certain changes to your **init.qcom.post-boot.sh**,which is located in your **/vendor** partition.

There is a tunable of particular interest in this scenario:
     
           sched_rt_default_util_clamp_min.

The values you set for this tunable determine what overall experience (or performance to battery backup ratio) you get out of your device.The compiled kernel uses UClamp, not SchedTune as with most other Android kernels,so tuning this properly is important.

**sched_rt_default_util_clamp_min:** This tunable controls the minimum amount of **RT**(real-time) tasks in the system.It was mainly created for embedded devices,such that RT tasks don't hog most of the CPU, and dron't drain battery as a result. For more information, read [this article](https://lwn.net/Articles/818831/), which explains everything about this tunable.

Our priority here is to ensure that:

- **_RT tasks don't drain the battery_**, by always pushing the CPU frequencies to the maximum, since that is the
default behaviour of the scheduler.

- _**All tasks get adequate utilization**_, and as a result are able to provide good performance, without
framedrops or excess jitter, for example.

The default value I've selected for my device is:
           
           sched_rt_default_util_clamp_min = 128.

set in **/vendor/bin/init.qcom.post-boot.sh** as:
           
           sysctl -w sched_rt_default_util_clamp_min=128

This has been tested and work well on a Redmi 6 Pro (sakura), giving adequate battery life, 
jitter <= 0.9 and virtually no framedrops.