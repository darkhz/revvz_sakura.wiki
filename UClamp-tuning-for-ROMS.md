For **ROM developers** who wish to use this source,

For a more optimal experience for your ROMs while using a kernel compiled with this source,you'll have to make
certain changes to your **init.qcom.post-boot.sh**,which may be located in your **/vendor** or **/system** partition.It depends on how your ROM's device tree is implemented.

There are two tunables of particular interest in this scenario:
     
           sched_util_clamp_min, and
           sched_rt_default_util_clamp_min.

The values you set for these two tunables determine what overall experience (or performance to battery backup ratio) you get out of your device.This kernel source uses UClamp, not SchedTune as with most other Android kernels,so tuning these two values properly is important.

**sched_util_clamp_min:** This tunable controls the minimum amount of utilization of **ANY** task in a system.

**sched_rt_default_util_clamp_min:** This tunable controls the minimum amount of **RT**(real-time) tasks in the system.It was mainly created for embedded devices,such that RT tasks don't hog most of the CPU, and dron't drain battery as a result. For more information, read https://lwn.net/Articles/818831/, which explains everything about this tunable.

Our priority here is to ensure that:

- **_RT tasks don't drain the battery_**, by always pushing the CPU frequencies to the maximum, since that is the
default behaviour of the scheduler.

- _**All tasks get adequate utilization**_, and as a result are able to provide good performance, without
framedrops or excess jitter, for example.

The default values I've selected for my device are:
           
           sched_util_clamp_min = 250, and 
           sched_rt_default_util_clamp_min = 450.

set in **/vendor/bin/init.qcom.post-boot.sh** as:
           
           sysctl -w sched_util_clamp_min=250
           sysctl -w sched_rt_default_util_clamp_min=450

These values have been tested and work well on a Redmi 6 Pro (sakura), giving adequate battery life, 
jitter <= 0.9 and virtually no framedrops.