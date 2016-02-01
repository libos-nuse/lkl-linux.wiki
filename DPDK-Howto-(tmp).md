This wiki page describes how to prepare, setup, and use Intel DPDK software with LKL. Since DPDK support in LKL is still not stable, which means you may need a couple of manual instructions to use it, the wiki is for the record of a particular experience during the development of this feature.


# * limitation
# - only tested dpdk-2.2.0, on vmxnet3 driver.
# - e1000/e1000e weren't working

# * todo
# - need to implement RX interrupt mode PMD (but vmxnet3 doesn't support in 2.2.
0)

# how to build it
#- ./scripts/dpdk-sdk-build.sh
#- make dpdk=yes


# How to configure dpdk
#sudo modprobe uio
#sudo insmod dpdk-2.2.0/build/kmod/igb_uio.ko
#
## setup hugepage
#sudo ./dpdk-2.2.0/tools/setup.sh
#
#sudo ifconfig eno16777984 down
## check your nic's address
#sudo ./dpdk-2.2.0/tools/dpdk_nic_bind.py --status
#sudo ./dpdk-2.2.0/tools/dpdk_nic_bind.py -u 0000:03:00.0
#sudo ./dpdk-2.2.0/tools/dpdk_nic_bind.py -b igb_uio 0000:03:00.0
