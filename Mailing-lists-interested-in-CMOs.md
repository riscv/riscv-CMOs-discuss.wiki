When I sent out the first broadcast email about   a CMO working group, I went through the master list of all RISC-V mailing list groups.
It is interesting to note here why I think such and such a group will be interested in CMOs.
Many,  certainly majority, nearly all, groups I have an interest in CMOs.
Enough that if I haven't indicated a reason why the group is interested in CMOs, it causes me to wonder if I've missed something.



Group Name	Email

* Functional Safety	sig-safety@lists.riscv.org

* HPC	sig-hpc@lists.riscv.org
HPC (supercomputers to an old fogey like me)  care about CMOs  because
   * many HPC systems  are not globally cache coherent.
       * Indeed, they may have hierarchies of nodes that are hardware coherent, nodes that share caches or memories that can be software coherent, and an even larger scale they may not even be shared memory at all.
   * prefetches...
   * Glew anecdote:  I learned many of the more aggressive forms of cache management and prefetch from involvement with HPC systems.

* Vector Extension	tech-vector-ext@lists.riscv.org
  *  vectors  are closely entwined with HPC, and HPC likes prefetching and CMOs
  *  furthermore
     *  the CMO instructions in the current proposal might be suitable for unit stride or other uniform stride vectors
     *  however, vector prefetch instructions might be desirable for
        * strides > cache line
	* scatter/gather vector accesses (RISC-V "indexed" vector  memory access instructions)




* Privileged Architecture	tech-privileged@lists.riscv.org

* Unprivileged Architecture	tech-unprivileged@lists.riscv.org

* Security	tech-security@lists.riscv.org

* Software	software@lists.riscv.org

* Trace & Debug	trace-debug@lists.riscv.org

* Compliance	tech-compliance@lists.riscv.org

* Base ISA Ratification	tech-base-isa@lists.riscv.org

* Bitmanip	tech-bitmanip@lists.riscv.org

* Compliance Tests	tech-compliance@lists.riscv.org

* Configuration Structure	tech-config@lists.riscv.org

* Cryptographic Extensions	tech-crypto-ext@lists.riscv.org

* Debug	tech-debug@lists.riscv.org

* Fast Interrupt	tech-fast-int@lists.riscv.org

* Formal Specification	tech-formalspec@lists.riscv.org

* J(IT) (Java, C#, etc) Extension 	tech-j-ext@lists.riscv.org

* Memory Model	tech-memory-model@lists.riscv.org

* Nexus	tech-nexus@lists.riscv.org

* Packed SIMD Extension	tech-p-ext@lists.riscv.org

* Processor Trace	tech-trace@lists.riscv.org

* Trusted Execution Environment	tech-tee@lists.riscv.org

* UNIX-Class Platform Specification	tech-unixplatformspec@lists.riscv.org

* Virtual Memory	tech-virt-mem@lists.riscv.org
  *  while  virtual memory and caches might seem to be nonoverlapping...
  *  virtual memory is definitely discussing placing  memory types for cacheability in PTEs
  *  TLBs are really just a specialized cache
     *  one might argue that TLB flushes should be done by something like CMO.VAR.TLB...
     * although we are trying to  leave that out of scope for the moment


Groups that may not be interested in CMOs


* Zfinx	tech-zfinx@lists.riscv.org

* Soft CPU	sig-soft-cpu@lists.riscv.org
