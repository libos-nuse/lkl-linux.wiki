In order to build with [clang](http://clang.llvm.org/), you need to use the alternative (experimental) branch lkl_clang. This branch is currently kept sepparate in order to make it easier to mainline lkl-specific patches.
This branch is mostly based on patches pulled in from the [LLVMlinux](http://llvm.linuxfoundation.org/index.php/Main_Page) project.


**How to build:**

Simply use
 
% make CC=clang HOSTCC=clang

