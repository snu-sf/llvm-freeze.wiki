### 0. Benchmarks

- SPEC2006 : Use C/C++ benchmarks (400.perlbench , 401.bzip2, 403.gcc, 429.mcf, 445.gobmk, 456.hmmer, 458.sjeng, 462.libquantum, 464.h264ref, 471.omnetpp, 473.astar, 483.xalancbmk, 433.milc, 444.namd, 447.dealII, 450.soplex, 453.povray, 470.lbm, 482.sphinx3)
- Single File Benchmark : 
    - sqlite3 : http://sqlite.org/2016/sqlite-amalgamation-3140100.zip
    - bzip2, gzip, oggenc, gcc : http://people.csail.mit.edu/smcc/projects/single-file-programs/

### 1. freeze1 server

#### Environment : 
- Hardware : Intel Core i7 CPU 870 @ 2.93GHz, 8GB RAM
- OS : Ubuntu 16.04.1 LTS
- `uname -a` : `Linux ubuntu-freeze1 4.4.0-31-generic #50-Ubuntu SMP Wed Jul 13 00:07:12 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux`
- Linux ASLR disabled, HyperThreading disabled, no Ubuntu GUI

#### Single File Benchmark, Compilation time : 
- Sep. 1 : https://docs.google.com/spreadsheets/d/14SaX4J41tLn3ucEtk28pJDA0d5vsdvos804KSO961LQ/edit?usp=sharing
    - There's no `gzip.c` here due to compilation error
- Sep. 3 : https://docs.google.com/spreadsheets/d/1H1s3vOXSllqx3qnAPoXatFUW6dHwdrGVRe_5lAy9IgU/edit?usp=sharing
    - `gzip.c` added
- Sep. 12 : https://drive.google.com/open?id=1Y4l4NxRJQlvukNmhHvCQcB1ns6CxtdqCPuXhkadQDZA
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added

#### Single File Benchmark, Compiler Memory Footprint : 
- Sep. 1 : https://docs.google.com/spreadsheets/d/1QG3kZGafmA52WaKIYt8r4iKlnAA-eP_cg3nArwnVD_E/edit?usp=sharing
    - There's no `gzip.c` here due to compilation error
- Sep. 3 : https://docs.google.com/spreadsheets/d/1xh-AaaGzbaQFzWp8zdpDR5TL-p86gG9IS8NMDaRC_DY/edit?usp=sharing
    - `gzip.c` added
- Sep. 12 : https://drive.google.com/open?id=1_v7Oh4GvcnDOZpz_OALXKEIiskklUbUj5mlKdR0NKHk
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added
    - I think this result is somewhat abnormal.. I'll rerun other branches again (base, LU+select, ...)
- Sep. 13 : https://docs.google.com/spreadsheets/d/1M10vzNdbGRs-gMRSPaznn0A7-RCpDZ0op49TFWYs_4Y/edit?usp=sharing
    - Estimated memory usage for every 0.05 sec (previously it was 0.5 sec)

#### Single File Benchmark, Object File Size : 
- Sep. 6 : https://docs.google.com/spreadsheets/d/1QfNRInKdQ3PooP6k4F1bYZTdFl88Af9wzlc1GebnVvo/edit?usp=sharing
- Sep. 12 : https://drive.google.com/open?id=17gNdQw9PyLRAtyup0RB_sLAtGWRkDJVBuDOFjKqySgM
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added

#### SPEC2006, Compilation time : 
- ~~Aug. 25~~ : https://docs.google.com/spreadsheets/d/1U0mBLphZYkA1PDdYb9FU757vO83lBxub5o_KSJDTV-0/edit?usp=sharing
    - First estimation of compilation time ; One trial (two more trials are needed)
- Aug. 26 : https://docs.google.com/spreadsheets/d/101zC2gxvV-SPql5cwQfJkcdlBediWtlibYRb7madQP4/edit?usp=sharing
    - Ran with DEBUG ; Need RELEASE

#### SPEC2006, Running time : 
- Aug. 25 : https://docs.google.com/spreadsheets/d/1tXm4XUPcwER_gypb6UR1yd8Rx-SyzclIwlStXrHaI-k/edit?usp=sharing
    - `conservative-select` updated
- Aug. 29 : https://docs.google.com/spreadsheets/d/1y4aWJOLJjZxOeOQYqdzYQto3dANY2S6DUABjBd0bZnM/edit?usp=sharing
    - `codegen` updated
- Sep. 12 : https://drive.google.com/open?id=11kA4uNJtKfjRFxt461lFCc_1DXFxOHamXxFGxX9FnmE
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added

----

### 2. freeze2 server 

#### Environment : 
- Hardware : Intel Core i5-6600 CPU @ 3.30GHz, 8GB RAM							
- OS : Ubuntu 16.04.1 LTS
- `uname -a` : `Linux ubuntu-freeze2 4.4.0-31-generic #50-Ubuntu SMP Wed Jul 13 00:07:12 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux`
- Linux ASLR disabled, HyperThreading disabled, no Ubuntu GUI

#### Single File Benchmark, Compilation time : 
- Sep. 1 : https://docs.google.com/spreadsheets/d/1kvHzIgpX7_QSgbh34oC4aJwJksHogLqNodA2POJoawo/edit?usp=sharing
    - There's no `gzip.c` here due to compilation error
- Sep. 3 : https://docs.google.com/spreadsheets/d/10bzOgIVCqW3eVzh9lsPioXV6mpew_DKFjIhyG5Ds5aE/edit?usp=sharing
    - `gzip.c` added
- Sep. 10 : https://drive.google.com/open?id=1-pmFmQPDLsM6vdu7B_OzXvZJ9i_DnozkJ8BfVI_3D1o
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added

#### Single File Benchmark, Compiler Memory Footprint : 
- Sep. 1 : https://docs.google.com/spreadsheets/d/18IPJ4WY57eyVrb2wMqJtuVIrMu654PiR0IFabdVMqX4/edit?usp=sharing
    - There's no `gzip.c` here due to compilation error
- Sep. 3 : https://docs.google.com/spreadsheets/d/1FWu-jqcrx2jmPoLMDijM_bbW3DG4rONqFBHQpStdCsc/edit?usp=sharing
    - `gzip.c` added
- Sep. 10 : https://drive.google.com/open?id=1Kfn4xbLLQN6vf3T3dxtLpkxHgsGD2qM6l5wgPs_8PSg
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added
- Sep. 13 : https://docs.google.com/spreadsheets/d/1tMDEaBVy_fj-IL8DdRDtM8H_a8ZalKGc93fqGku97zI/edit?usp=sharing
    - Estimated memory usage for every 0.05 sec (previously it was 0.5 sec)

#### Single File Benchmark, Object File Size : 
- Sep. 6 : https://docs.google.com/spreadsheets/d/1fxZHy7R5QiPuQ_QcDcFqxk_baMXRtGcKdG4RRGQYmOo/edit?usp=sharing
- Sep. 12 : https://docs.google.com/spreadsheets/d/10o1mMCI6AQ_I2_dN9I63SdQncg_LriuBdcxr4pH-29U/edit?usp=sharing
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added

#### SPEC2006, Compilation time : 
- ~~Aug. 25~~ : https://docs.google.com/spreadsheets/d/1UWLBr4hTOvSxeqSknPfLGR8cavMShpZIvg_t_3DQyiE/edit?usp=sharing
    - First estimation of compilation time ; One trial (two more trials are needed)
- Aug. 26 : https://docs.google.com/spreadsheets/d/1QbGGZBOrSfwW0_NCEz3_DI_Q6ycXoHwhjYxr1zH94zQ/edit?usp=sharing
    - 403.gcc
    - Ran with DEBUG ; Need RELEASE

#### SPEC2006, Running time : 
- Aug. 25 : https://docs.google.com/spreadsheets/d/1Wn7X7gupXXBzK4LhAdpdajjk6Zx1aiJKbEV1J8kEuFQ/edit?usp=sharing
    - `conservative-select` updated
- Aug. 29 : https://docs.google.com/spreadsheets/d/19Z5tAwMEyiTrD0vZQGp3bEbgZLo7kxWdM9HfQvSGZ_c/edit?usp=sharing
    - `codegen` updated
- Sep. 10 : https://drive.google.com/open?id=1y3styLx67tlYjey2hyi1LVBgSNHT1nxmG9Y2jpFdCpI
    - `SelDag(FREEZE->CopyFromReg+CopyToReg)` added
    - `LU(Loop Unswitching only)` added