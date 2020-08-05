All or nearly all successful computer instruction sets have Cache Management Operations (CMOs).

Several RISC-V systems have already defined implementation and specific CMO instructions.
It is desirable to have standard CMO instructions to facilitate portable software.

CMOs do things like flushing dirty data and invalidating clean data for use cases that include 
non-coherent DMA I/O,
security (e.g. Spectre), 
power management (flush to battery backed-up DRAM), 
persistence (flush to NVRAM),
and more.

CMOs cut across several problem domains. It is desirable to have a consistent approach, rather than different idiosyncratic instructions for different problem domains.
RISC-V therefore needs a CMO working group that will coordinate with any working groups in those overlapping domains.

Here linked is a [[CMOs WG Draft Proposed Charter]].

At least one CMO proposal has been developed in some detail. It is linked to from https://github.com/riscv/riscv-CMOs, and may soon be moved to this official place.



