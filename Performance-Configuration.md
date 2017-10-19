# Performance considerations
There are several BIOS settings that influence the processor's control of the CPU frequency and power consumption. The following BIOS settings has the largest impact on performance:

### NUMA node considerations
For maximum performance, all the CPU’s dedicated for VirtIO-relay and VM’s must belong to
the same NUMA node on which the Agilio Smart-NIC is installed.

### Functional: 
* Intel Virtualization Technology

> Intel Virtualization Technology (Intel VT) represents a growing portfolio of technologies and features that make
> virtualization practical by eliminating performance overheads and improving security. Intel VT provides hardware assist
> to the virtualization software, reducing its size, cost, and complexity. CPU virtualization features enable faithful 
> abstraction of the full prowess of Intel CPU to a virtual machine (VM). All software in the VM can run without any 
> performance or compatibility hit, as if it was running natively on a dedicated CPU. Live migration from one Intel CPU 
> generation to another, as well as nested virtualization, is possible.

* Hyper-Threading

> Intel Hyper-Threading Technology uses processor resources more efficiently, enabling multiple threads to run on each 
> core. As a performance feature, it also increases processor throughput, improving overall performance on threaded 
> software. Intensive workloads competing for processor time allocation on hyperthread siblings can result in severe
> latency penalties.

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
* isolcpus=(NUMA node X CPUs)
* turn off IRQ balancing


### Virtual Machine CPU Pinning
The VM only receives enough cores to run DPDK Pktgen. Some CPU cores are pinned to the VM. They will be used 100% during the tests as they are used to generate traffic. Usually 4 cores are given to the VM.

### VirtIO Relay (XVIO) CPU pinning
To enable optimal performance 2 cores are pinned to VirtIO Relay PMD. This enables the PMD to achieve optimal performance. These CPU’s will run with DPDK poll-mode-driver so it is expected that CPU load will be 100% for them.




