# Netronome Installation Verification Guide

This tool helps to setup some very basic use cases to help the user get started using our product.
Various test cases are illustrated in this repository to demonstrate the advantage of Netronome Agilio Smart NIC technology and Accelerated Agilio OVS (AOVS)
The script can be run on one of the two devices connected back to back, or alternatively on a third device.

### To get started using this repo, first clone it:
```
git clone https://github.com/netronome-support/IVG
```
### AOVS only
#### Download AOVS packages and kernel packages from https://support.netronome.com/

>Download AOVS packages to /root of the device executing the script.  
>If the IVG script prompts for kernel packages, they can be downloaded from the Netronome support site.

### AOVS-TC
>All AOVS-TC firmware will be up streamed in linux-firmware package if version is > RHEL 7.5 or Ubuntu 18.04. If not the firmware package will need to be obtained through the Netronome support site. 
>https://support.netronome.com


### Run the TMUX script to start the guided IVG
```
cd /IVG/aovs2.6_B/
./run_ivg.sh
```

### The script menu
```
Please choose a option

O) Toggle between AOVS / OVS_TC          Setting: OVS_TC
o) Toggle between VM operating systems   Setting: ubuntu
f) Change number of Openflow rules to install:   Setting: 64000

a) Connect to DUT's
b) Install/Re-install Agilio-OVS
B) Install OVS-TC
c) Create backing image for test VM's (Only done once)

1) Test Case 1 (Simple ping between hosts)
2) Test Case 2 (DPDK-pktgen VM-VM uni-directional SR-IOV)
3) Test Case 3 (DPDK-pktgen VM-VM uni-directional SR-IOV VXLAN)
6) Test case 6 (DPDK-pktgen VM-VM uni-directional XVIO)
7) Test Case 7 (DPDK-pktgen VM-VM uni-directional XVIO VXLAN)

r) Reboot host machines
d) Set up DPDK OVS
x) Exit

Enter choice:

```

### Execution
#### a) Connect to DUT's 

>Select option a)  

>Enter the two IP addresses of the test devices when prompted.  

#### b/B) Download and install Agilio OVS

>Download the applicable file from the Netronome support site to the /root directory of the device executing the script.  

>Select option b)  

>If the hosts are running a outdated kernel the script may prompt the user to download a compatible kernel using a script provided.

>Please use option r) to reboot the devices after installing a new kernel and AOVS respectively.  

#### c) Create backing image 
>Select the preferred VM operating system using option o).

>Select option c) to create a backing image for the VM's that will be used in the test cases.

#### Test cases
>Execute the respective test cases. It is recommended that they be executed in order.  

>They can also be run manually from the IVG directory.  

>The test results will be stored in /root/IVG/aovs_2.6B on the device executing the script.  


### Test Case 4 & 8
> Please note that test case 4 & 8 involve setting up an IXIA™ testing device. Many customers do not own such a device and thus we have removed them from the menu. Please contact us should you like to test our device using your IXIA™ testing device.

