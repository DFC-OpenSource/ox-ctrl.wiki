# Table of Contents:

**[1. Introduction](https://github.com/DFC-OpenSource/ox-ctrl/wiki/1.-Introduction)**

**[2. Open-Channel SSDs](https://github.com/DFC-OpenSource/ox-ctrl/wiki/2.-Open-Channel-SSDs)**  
_Figure 1. Solid-State Drive Geometry_

**[3. LightNVM](https://github.com/DFC-OpenSource/ox-ctrl/wiki/3.-LightNVM)**  
_Figure 2. LightNVM Ecosystem (Matias Bjørling, 2016)_

**[4. OX Controller](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.-OX-Controller)**  
_Figure 3. OX Controller Layers_

**[4.1. OX Layers in the C code](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.1.-OX-Layers-in-the-C-code)**

**[4.2. The raw FTL (lnvm_ftl): NVMe to MMGR Translation](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.2.-The-raw-FTL-(lnvm_ftl):-NVMe-to-MMGR-Translation)**  
_Figure 4. NVMe to MMGR I/O Translation_  
_Table 1. nvm_io_cmd Fields_  
_Table 2. nvm_mmgr_io_cmd Fields_  

**[4.3. DFC Implementation](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.3.-DFC-Implementation)**  
_Table 3. Latest DFC firmware tested with OX_

**[4.4. I/O Command Flow](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.4.-IO-Command-Flow)**  
_Figure 5. OX I/O Command Flow_

**[4.5. DFC OX Installation](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.5.-DFC-OX-Installation)**

**[4.6. OX Command Line](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.6.-OX-Command-Line)**  
_Start and Debug_  
_Admin_  
_Tests_  

**[5. OX Layer Registration](https://github.com/DFC-OpenSource/ox-ctrl/wiki/5.-OX-Layer-Registration)**

**[6. OX Logs](https://github.com/DFC-OpenSource/ox-ctrl/wiki/6.-OX-Logs)**

**[7. AppNVM: A Framework for Application-specific FTLs](https://github.com/DFC-OpenSource/ox-ctrl/wiki/7.--AppNVM:-A-Framework-for-Application-specific-FTLs)**  

**[7.1. Block: The AppNVM full-fledged FTL](https://github.com/DFC-OpenSource/ox-ctrl/wiki/7.1.-Block:-The-AppNVM-full-fledged-FTL)**  
_**7.1.1. Overview**_  
_Figure 6: FTL Global View_  
_**7.1.2. Bad Block Table (Module 1)**_  
_Figure 7: Bad Block Table layout_  
_**7.1.3. Block Metadata (Module 2)**_  
_Figure 8: Block Metadata layout_  
_**7.1.4. Provisioning (Modules 3 and 4)**_  
_Figure 9: Channel Provisioning design_  
_Figure 10: Global Provisioning design_  
_**7.1.5. Logical to physical mapping (Modules 5 and 6)**_  
_Figure 11: Mapping Strategy_  
_**7.1.6. Back-end PPA I/O (Module 7)**_  
_Figure 12: Read LPIO command flow_  
_**7.1.7. Front-end LBA I/O (Module 8)**_  
_Figure 13: Read and write path at the front-end_  
_**7.1.8. Garbage collection (GC) (Module 9)**_  
_Figure 14: Channel-based GC strategy_  
_**7.1.9. GC configuration**_  