# Setup the Environment

## BIOS configurations  
The Linux driver expects the BIOS to setup the BAR for the following configuration:  
(This is for Xeon E5, v2, v3, v4 and Xeon D [Broadwell based])  
Split BAR enabled  
BAR2/3: 4M  
BAR4: 1M  
BAR5: Don't care  
CBDMA on and DCA off (2 locations) for using IOATDMA  

Skylake does not require split BAR enable:  
BAR2/3: 4M  
BAR4/5: Don't care (4M or less for ntb_transport unless VTD is on)  

# Configuring the kernel  
Enable the following config options for your kernel.  

CONFIG_NTB_NETDEV=m  
CONFIG_NTB=m  
CONFIG_NTB_INTEL=m  
CONFIG_NTB_PINGPONG=m  
CONFIG_NTB_TOOL=m  
CONFIG_NTB_TRANSPORT=m  
CONFIG_NTB_PERF=m  

If you want to use the IOATDMA (CBDMA) in NTB, enable the following option:  
CONFIG_INTEL_IOATDMA=m  

Enable all the CPUs if on dual socket:  
CONFIG_MAXSMP=y  

### CMA (Continous Memory Allocator)  
If BAR2 is configured greater than 4M, then the driver needs CMA to be
enabled in order to allocate the properly aligned memory. Memory pointed
to by the XLAT registers must be BAR size aligned. For example, an 8M
memory must be 8M aligned.  

CONFIG_CMA=y  
CONFIG_CMA_AREAS=2  
CONFIG_CMA_SIZE_MBYTES=8  
CONFIG_CMA_SIZE_SEL_MBYTES=y  
CONFIG_CMA_ALIGNMENT=11  

The alignment is page order size, 4096 * 2^N. So an 8M alignment would be 4096 * 2^11. Sometimes Linux may not satisfy the alignment and a larger sized memory may be needed. For example, at times 8M allocation will fail and having a 16M CMA area allocated may help.  

Enabling VTd can help with the large memory allocation. However, earlier BIOSes do not support NTB correctly. You need to make sure that your BIOS has the proper updates to support NTB under VTd.  


