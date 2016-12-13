# Welcome to the OpenRIO wiki!
I have just added some basic information about the existing branches and the most important files.

## Branches
The master branch contains code that is known to work. Only bug fixes are made here.
The development branch contains code that is currently under development. New features are added and tested here first before being merged into the master branch.

## Overview of the blocks

### rtl/vhdl/RioWbBridge.vhd
This file contains a RapidIO to Wishbone bridge IP.  It converts NREAD/NWRITE(R) RapidIO packets into Wishbone accesses. The original version of this IP was to convert into an 8-bit Wishbone bus. The newer version is 64-bit instead and uses generic blocks for the RapidIO packet processing, making it easier to build new endpoints and to extend an existing endpoint with new functionality.
It has been synthesized to Spartan-6 and Virtex-6. 

### rtl/vhdl/RioLogicalCommon.vhd
This file contains a module that removes and inserts packet CRC. It also pushes the packet information into a configurable number of packet handlers that can process a packet further.

### rtl/vhdl/RioLogicalPackets.vhd
This file contains modules that handle parsing and generation of RapidIO packets. They fit into the interface of the RioLogicalCommon module and makes it possible to write reusable packet handler code.

### rtl/vhdl/RioLogicalMaintenance.vhd
This file contains a module that converts RapidIO maintenance packets into a simple, Wishbone similar, bus. It connects to inbound and outbound maintenance packet handlers in RioLogicalPackets.

### rtl/vhdl/RioSwitch.vhd
This file contains a basic RapidIO switch IP. The development-branch contains a RapidIO switch IP with support for the hot-swap feature. This version should work but has not yet been merged into the master branch.
It has been synthesized to Spartan-6. 

### rtl/vhdl/RioPacketBuffer.vhd
This file contains a RapidIO packet queue IP with support for a sliding window and one priority level. It is used between the other blocks to provide a packet FIFO.
It has been synthesized to Spartan-6 and Virtex-6. 

### rtl/vhdl/RioSerial.vhd
This file contains a basic RapidIO LP-serial protocol IP. The LP-serial protocol parts, which are independent of the physical transmission channel, have been isolated from the PCS (Physical Coding Sublayer) to make it easy to tailor to different architectures. High-speed transceivers are usually device specific. This also makes it possible to write a custom made PCS tailored to for example a proprietary transmission channel that does not necessarily follow the RapidIO standard. 
It has been synthesized to Spartan-6 and Virtex-6. 

### rtl/vhdl/srio_pcs_struct.vhd
This file contains a RapidIO PCS IP written to use a Xilinx GTX tranceiver. There are some problems with this that Arnaud has tried to fix in his "samama" branch. This branch is waiting to be merged into master.
It has been synthesized to Virtex-6. 

### rtl/vhdl/RioPcsUart.vhd
This file contains a RapidIO PCS IP written to use a standard 8-bit data, no parity, one stop-bit UART. It is similar to PPP using byte-stuffed data to send control characters. It can be used to interface a standard microcontroller with a UART using a RapidIO software stack and the codec in sw/codec/riocodecuart.c. 
It has been synthesized to Spartan-6.

### sw/stack/riostack.c
This file contains a software implementation of the transmission independent LP-serial protocol. It functions transparently and forwards all received packets to higher levels of software. It is written in generic C-code to make it easy to compile in different compilers to different processor architectures.
Has been compiled to both ARM and Freescale devices.

### sw/stack/riopacket.c
This file contains a software implementation to create and parse RapidIO packets. The riostack.c module uses these packets as a container of information. The implementation is generic and can also be used for socket communication.
Has been compiled to both ARM and Freescale devices.

### sw/codec/riocodecuart.c
This file contains a software implementation matched to the VHDL IP RioPcsUart.vhd to be used in a microcontroller. It serves as a template to write a custom codec that suites the particular processor architecture. 
Has been compiled to both ARM and Freescale devices.