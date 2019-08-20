**Refer to my PhD Thesis for a full description of OX System:**  
[OX PhD Thesis by Ivan Picoli](https://itu.dk/research/dfc-data/IvanPicoli-PhDThesis-08-Jul-19-final.pdf)

# Table of Contents:

**[1.1. Introduction (OX v1.4)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/1.1.-Introduction-(OX-v1.4))**  

**[1.2. Introduction (OX v2.x)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/1.2.-Introduction-(OX-v2.x))**

**[2. Open-Channel SSDs](https://github.com/DFC-OpenSource/ox-ctrl/wiki/2.-Open-Channel-SSDs)**  
_Figure 1. Solid-State Drive Geometry_

**[3. LightNVM](https://github.com/DFC-OpenSource/ox-ctrl/wiki/3.-LightNVM)**  
_Figure 2. LightNVM Ecosystem (Matias Bjørling, 2016)_

**[4. OX Controller](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.-OX-Controller)**  
_Figure 3. OX Controller Layers_

**[4.1. OX Libraries (OX v2.x)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.1.-OX-Libraries-(OX-v2.x))**

**[4.2. The LNVM FTL (OX v1.4)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.2.-The-LNVM-FTL-(OX-v1.4))**  
_Figure 4. NVMe to MMGR I/O Translation_  
_Table 1. nvm_io_cmd Fields_  
_Table 2. nvm_mmgr_io_cmd Fields_  

**[4.3. DFC Implementation](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.3.-DFC-Implementation)**  
_Table 3. Latest DFC firmware tested with OX_

**[4.4. I/O Flow (OX v1.4)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.4.-I-O-Flow-(OX-v1.4))**    
_Figure 5. OX I/O Command Flow_

**[4.5. OX Installation](https://github.com/DFC-OpenSource/ox-ctrl/wiki/4.5.-OX-Installation)** 

**[5.1. OX Commands (OX v1.4)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/5.1.-OX-Command-Line-(OX-v1.4))**  
_Start and Debug_  
_Admin_  
_Tests_  

**[5.2. OX Commands (OX v2.x)](https://github.com/DFC-OpenSource/ox-ctrl/wiki/5.2.-OX-Command-Line-(OX-v2.x))**  
_Binary Commands_  
_Runtime Commands_  

**[6. OX Logs](https://github.com/DFC-OpenSource/ox-ctrl/wiki/6.-OX-Logs)**

**[7. OX-App: A Framework for Application-specific FTLs](https://github.com/DFC-OpenSource/ox-ctrl/wiki/7.--OX-App:-A-Framework-for-Application-specific-FTLs)**  

**[7.1. OX-Block: The AppNVM full-fledged FTL](https://github.com/DFC-OpenSource/ox-ctrl/wiki/7.1.-OX-Block:-The-AppNVM-full-fledged-FTL)**  
**7.1.1. Overview**  
_Figure 6: FTL Global View_  

**7.1.2. Bad Block Table (Module 1)**    
_Figure 7: Bad Block Table layout_  

**7.1.3. Block Metadata (Module 2)**  
_Figure 8: Block Metadata layout_  

**7.1.4. Provisioning (Modules 3 and 4)**  
_Figure 9: Channel Provisioning design_  
_Figure 10: Global Provisioning design_  

**7.1.5. Logical to physical mapping (Modules 5 and 6)**  
_Figure 11: Mapping Strategy_  

**7.1.6. Back-end PPA I/O (Module 7)**  
_Figure 12: Read LPIO command flow_  

**7.1.7. Front-end LBA I/O (Module 8)**  
_Figure 13: Read and write path at the front-end_  

**7.1.8. Garbage collection (GC) (Module 9)**  
_Figure 14: Channel-based GC strategy_  

**7.1.9. GC configuration**  