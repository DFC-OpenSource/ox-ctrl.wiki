OX is organized in layers and represented in the code as follow (all paths start in the root directory):

* Core Files:  
`core.c, cmd_args.c, include/ssd.h`

* NVMe, LightNVM support, command parsers:  
`nvme.c, nvme_cmd.c, lightnvm.c, include/nvme.h, include/lightnvm.h`

* DFC PCIe Interconnect Handler:  
`pcie_dfc/<pci_dfc.c, pcie_dfc.h>`

* DFC NAND Media Manager:  
`mmgr/dfcnand/<dfc_nand.c, dfc_nand.h, nand_dma.a, nand_dma.c, nand_dma.h>`

**For Open-Channel SSD, OX implements a raw FTL (ftl_lnvm) containing only the NVMe to MMGR I/O Command Translation (other FTL responsibilities may be implemented in the device. For now, the full-fledged FTL must be implemented in the host. Refer to ‘pblk’ in LightNVM for a full FTL implementation in the host side). See section 6.2 for further details.**

* LightNVM FTL (ftl_lnvm):  
`ftl/lnvm/<ftl_lnvm.c, ftl_lnvm.h>`

* Tests:  
`test/<test_core.c, test_admin.c, test_lightnvm.c, test_mmgr.c, include/tests.h>`