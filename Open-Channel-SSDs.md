SSDs are composed of tens of flash chips wired in parallel to a controller through channels. Flash memory is organized as shown in Figure 1. An embedded FTL abstracts the non-volatile memory and exposes a flat address space to the host. This arbitration shields the host from dealing with physical media.

![Solid-State Drive Geometry](https://i.imgsafe.org/53ae14b1ea.png)
_Figure 1. Solid-State Drive Geometry_

A new generation of SSDs known as Open-Channel are emerging in the storage market. These new devices expose their media geometry to the host and allow applications to decide how to place and manage data among their chips, dies, blocks, and pages. FTL responsibilities such as wear leveling (WL), logical to physical mapping (L2P), garbage collection (GC), bad block management (BB), error correction codes (ECC), among others, may be implemented on the host side or be kept in the device controller. These decisions depend on the application needs and will result in different generations of Open-Channel SSDs. ​ Open-Channel SSDs implements the PPA I/O interface​. Please refer to [Open-Channel SSDs](http://openchannelssd.readthedocs.io/en/latest/)​ for further details.
