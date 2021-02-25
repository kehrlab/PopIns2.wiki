## Troubleshooting / FAQ

- **Q1:** Where do I install _SeqAn_ and _Bifrost_ for PopIns2? **A:** The C++ libraries SeqAn and Bifrost have to be found by your compiler, i.e. they should usually be located in your system's `local/include` and `local/lib` folders. The respective website and github page (see [Requirements](https://github.com/kehrlab/PopIns2/blob/master/README.md#requirements)) provide more details.

- **Q2:** Why do I get an _Illegal instruction (core dump)_ error if I distribute PopIns2 jobs among a HPC cluster? **A:** PopIns2, by default, uses the `-march=native` compiler option to build the binary. This option opitimizes the code using the processor architecture of the machine it is compiled on. If you distribute PopIns2 jobs among cluster nodes you have to make sure that all nodes support the same CPU instructions like the machine that the binary was built on.

- **Q3:** Why do I get linker errors like _Kmer::toString\[abi:cxx11\]()_? **A:** We noticed this problem only with GCC 7.3.0 so far and the additional compiler flag `-D_GLIB_CXX_USE_CXX11_ABI=0` solved the problem when added to the `CXXFLAGS` list within the Makefile. 


---
[Back to main](https://github.com/kehrlab/PopIns2/wiki)