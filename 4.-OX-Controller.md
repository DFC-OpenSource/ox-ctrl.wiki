OX is a LightNVM-enabled SSD controller that exposes the device, either as Open-Channel or as a standard block device. OX implements the NVMe interface and comprises several layers running their own responsibilities. Each layer registers an entry point for global functions, avoiding redundant calls. Figure 3 depicts the OX layers.

![OX Controller Layers](https://i.imgsafe.org/53cdca47bc.png)
_Figure 3. OX Controller Layers_

* **Media managers (MMGR):** Identifies the non-volatile memory, and registers a channel abstraction with its geometry to be available to the stack. Media managers implement read/write/erase commands to specific pages and blocks. OX may have several media managers exposing channels from different sources.

* **Flash Translation Layers (FTL):** Manages MMGR channels, accepts IO commands (a command may have several pages) and sends page-level commands to the media managers. It implements responsibilities such as WL, L2P, GC, BB and ECC. Several FTLs may run within OX and be responsible to manage different MMGR channels.

* **Interconnect handlers (ICH):** Communication between controller and host. This layer implements responsibilities such as NVMe register mapping and MSI interruptions. It gathers data from the host and sends it to the command parser layer.

* **NVMe queue support:** ​ Read/write NVMe registers mapped by the ICH, manage admin/IO NVMe queue(s) and perform the DMA data transfer.

* **Command parsers (CP):** Parses commands coming from the ICH and call the right FTL instance to handle it.

