# Basic 4-bit accumulation

This code will accumulate 0-15 through the A Register. The result of each accumulation is shown in the Ouput Register

* 0: LDB  1
* 1: CLR  0
* 2: ADDC 0
* 3: LDB  0
* 4: OUT  0
* 5: PFIX 0
* 6: JUNC 0