# NTRDMA

Welcome to the NTRDMA wiki!

## Overview

### The Drivers

* **ntb:** PCIe NTB bus driver
* **ntb\_hw\_intel:** Intel NTB driver
* **ioatdma:** Intel IO Acceleration Technology DMA engine driver
* **ntc:** Abstract "non-transparent channel" bus driver
* **ntc\_virt:** Kernel-virtual memory mapping library for ntc
* **ntc\_phys:** Physical dma-mapping library for ntc
* **ntc\_tcp:** TCP socket NTC driver for development without hardware
* **ntc\_ntb\_msi:** NTB NTC driver with some hardware-specific workarounds
* **ntrdma:** Infiniband verbs driver for PCIe non-transparent bridge

## Quick Start: NTRDMA over TCP

### Installation

```sh
git clone https://github.com/ntrdma/ntrdma.git
cd ntrdma
make olddefconfig
cat >> .config <<EOF
CONFIG_NTC=m
CONFIG_NTC_TCP=m
CONFIG_NTRDMA=m
CONFIG_INFINIBAND=m
CONFIG_INFINIBAND_USER_ACCESS=m
EOF
make olddefconfig
make all
sudo make modules_install
sudo make install
```

```sh
git clone https://github.com/ntrdma/libntrdma.git
cd libntrdma
libtoolize
aclocal
autoconf
autoheader
automake
./configure --libdir=/usr/lib64
make
sudo make install
sudo cp ntrdma.driver /etc/libibverbs.d
```

### Module Loading

Replace `192.168.0.7` with an ip address already configured on one of the
computers.  Both the client and server side configuration should specify the
server-side ip address.

```sh
sudo tee /etc/modprobe.d/ntc_tcp.conf <<EOF
options ntc_tcp config='s:192.168.0.7:3000'
EOF
sudo modprobe ntc_tcp
sudo modprobe ntrdma
sudo modprobe ib_uverbs
```

```sh
sudo tee /etc/modprobe.d/ntc_tcp.conf <<EOF
options ntc_tcp config='c:192.168.0.7:3000'
EOF
sudo modprobe ntc_tcp
sudo modprobe ntrdma
sudo modprobe ib_uverbs
```

### Quick test

```sh
ibv_rc_pingpong
```

```sh
ibv_rc_pingpong 192.168.0.7
```

## Quick Start: NTRDMA over PCIe NTB

### Installation

```sh
git clone https://github.com/ntrdma/ntrdma.git
cd ntrdma
make olddefconfig
cat >> .config <<EOF
CONFIG_DMA_ENGINE=y
CONFIG_INTEL_IOATDMA=m
CONFIG_NTB=m
CONFIG_NTB_INTEL=m
CONFIG_NTC=m
CONFIG_NTC_NTB_MSI=m
CONFIG_INFINIBAND=m
CONFIG_INFINIBAND_USER_ACCESS=m
CONFIG_NTRDMA=m
EOF
make olddefconfig
make all
sudo make modules_install
sudo make install
```

```sh
git clone https://github.com/ntrdma/libntrdma.git
cd libntrdma
libtoolize
aclocal
autoconf
autoheader
automake
./configure --libdir=/usr/lib64
make
sudo make install
sudo cp ntrdma.driver /etc/libibverbs.d
```

### Module Loading

The ntc\_ntb\_msi module requires that the ntb\_hw\_intel module has been
loaded with specific parameters.  The parameters are the same on both sides.

```sh
sudo tee /etc/modprobe.d/ntc_tcp.conf <<EOF
TODO: copy from my config
EOF
sudo modprobe ioatdma
sudo modprobe ntb_hw_intel
sudo modprobe ntc_ntb_msi
sudo modprobe ntrdma
sudo modprobe ib_uverbs
```

### Quick test

```sh
ibv_rc_pingpong
```

```sh
ibv_rc_pingpong 192.168.0.7
```

## RDMA Basic Performance Testing

```sh
numactl -m1 -N1 -- qperf
```

```sh
numactl -m1 -N1 -- qperf rc_lat
TODO: fill in the rest
```

In the above commands, `numactl` will force the process to execute and allocate
memory closest to "node 1", which is usually the second socket of a dual socket
motherboard.  If there are two non-transparent bridges enabled, usually the
second one appears first in the list of rdma devices.  Try changing 1 to 0 on
the client and server side if you have a different hardware configuration.

## Ethernet Basic Performance Testing

The NTRDMA driver creates a network device as well as an RDMA device.  After
loading the NTRDMA driver, look for some new network interfaces to configure.
Here, we will assume the new device is eth0.

```sh
sudo ip addr set eth0 169.254.0.1/24
```

```sh
sudo ip addr set eth0 169.254.0.2/24
ping 169.254.0.1
```

```sh
numactl -m1 -N1 -- netperf
```

```sh
numactl -m1 -N1 -- netperf
TODO: fill in the rest
```

## Troubleshooting

TODO: copy from various emails
