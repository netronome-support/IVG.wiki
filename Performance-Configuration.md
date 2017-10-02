# Performance considerations
There are several BIOS settings that influence the processor's control of the CPU frequency and power consumption. The following BIOS settings has the largest impact on performance:

### Functional: 
* Intel Virtualization Technology
* Hyper-Threading

### Performance:
* CPU C State Control
* CPU P State Control
* Turbo Boost

The desired BIOS settings are listed in the table below.

BIOS Setting | Recommended Value/Setting
-------------|--------------------------
Intel Virtualization Technology | Enabled
Hyper-threading | Disabled
Turbo Boost | Disabled
C-State | C0 (Fully Operational)
P-State | Disabled

### Host Performance Settings

Host performance settings are automatically adjusted with the help of the grub configuration script found in *helper_scripts*:

These changes include:
* intel_iommu=on
* iommu=pt 
* intremap=on 
* intel_idle.max_cstate=0 
* processor.max_cstate=0 
* idle=mwait 
* intel_pstate=disable
* isolcpus=

