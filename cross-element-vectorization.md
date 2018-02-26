### Preliminary cross-element vectorization results

**Assembling action of Helmholtz**

* Hardware: Haswell i7-4790
* GCC 7.2 -std=c99 -march=native -O3 -ffast-math -mavx2 -fopenmp
* ICC 18.0 -std=c99 -march=core-avx2 -O3 -ffast-math -fopenmp
* clang 5.0 -std=c99 -march=native -O3 -ffast-math -mavx2 -fopenmp

   Need to decorate element (inner most) loop with `#pragma omp simd`, otherwise GCC (and ICC as well, though slightly better) tries unroll the element loop and vectorize the outer loop.

* Single core STREAM triad bandwidth: 10.4 GB / s

* Single core peak performance (package): 57.6 GFlops _(=3.6 GHz x 4 (avx2) x 2 (fma) x 2 (issue))_

   Note that avx2 instructions run at lower frequency. [reference](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/performance-xeon-e5-v3-advanced-vector-extensions-paper.pdf)

* Single core peak performance (LINPACK): 51.0 GFlops

We plot % of peak flops achieved against polynomial degree P, on different meshes.

Some notes for the data:
- old: current version (similar to master branch, but generated through loopy)
- new: kernel operating on group of 4 elements
- flop: number of flops per element, from loopy (verified with COFFEE)
- mem: number of memory operations of doubles per element, from loopy
- byte: sum of sizes of all args in PyOP2 (data + maps)
- bandwidth / peak (lower bound) computed as bytes / time
This assume we only need to load data from RAM once, all subsequent accesses are cache hits (i.e. perfect sharing between elements).
- bandwidth / peak (upper bound) computed as mem x 8 x cells / time. 
This assumes all accesses are cache misses. Note that the local arrays are accesses multiple times in the kernel, most of them should be in registers or cache, thus this number is likely to be too high (>>100%).

[link](https://docs.google.com/spreadsheets/d/1psUQ22wFbNpwkOEHkSj2uFL_RWS18NU-RfSK0NlcA-k/edit?usp=sharing) to raw data

[link](https://gist.github.com/tj-sun/a0c4231d6276f15004e9e21a73346e15) to example code generated (on quads)

**hexahedral, gcc and icc**

![helmholtz_hex](https://github.com/tj-sun/image/blob/master/helmholtz_hex.png?)

![helmholtz_hex_icc](https://github.com/tj-sun/image/blob/master/helmholtz_hex_icc.png?)

![helmholtz_hex_speedup](https://github.com/tj-sun/image/blob/master/helmholtz_hex_speedup.png?)

![helmholtz_hex_speedup_icc](https://github.com/tj-sun/image/blob/master/helmholtz_hex_speedup_icc.png?)

**quadrilateral, gcc and icc**

![helmholtz_quad](https://github.com/tj-sun/image/blob/master/helmholtz_quad.png?)

![helmholtz_quad_icc](https://github.com/tj-sun/image/blob/master/helmholtz_quad_icc.png?)

![helmholtz_quad_speedup](https://github.com/tj-sun/image/blob/master/helmholtz_quad_speedup.png?)

![helmholtz_quad_speedup_icc](https://github.com/tj-sun/image/blob/master/helmholtz_quad_speedup_icc.png?)

**batch size 4 vs 8**

![helmholtz_quad_8](https://github.com/tj-sun/image/blob/master/helmholtz_quad_8.png?)

![helmholtz_hex_8](https://github.com/tj-sun/image/blob/master/helmholtz_hex_8.png?)

**vectorize across layers gives better performance than within layers**

![helmholtz_hex_layers](https://github.com/tj-sun/image/blob/master/helmholtz_hex_layers.png?)

**with and without `# pragma omp simd` for the element loop, icc**
![helmholtz_quad_icc_omp](https://github.com/tj-sun/image/blob/master/helmholtz_quad_icc_omp.png?)

**compare `current` with master branch (i.e. codegen via coffee)**

![helmholtz_hex_master](https://github.com/tj-sun/image/blob/master/helmholtz_hex_master.png?)

![helmholtz_quad_master](https://github.com/tj-sun/image/blob/master/helmholtz_quad_master.png?)

**instruction mix for selected data points**

P4 on hex, 200 x 200 x 200, repeat 10

data from intel SDE tool

| instructions  | count         | flops | flops % |
| ------------- |:-------------:|:-----:|:-----:|
| elements_fp_double_1  | 10,500,000,000 | 10,500,000,000 | 0.4% |
| elements_fp_double_4  | 395,820,000,000 | 1,583,280,000,000 | 60.6% |
| fma | 254,800,000,000 |   1,019,200,000,000 | 39.0% |
| total | 661,120,000,000  | 2,612,980,000,000 | 100.0% |

- \# flops counted in kernel is 2,677,600,000,000, which is 2% different from what SDE reports.
- Only 0.4% of total flops are scalar
- fma instructions account for 39.0% of total flops. Using this ratio, the adjusted single core peak flops on this machine is 40.0 GFlops, and achieved flops % is up to 38.5% (from 26.7%) of peak performance.

**Observations:**
- For P3 on quads (current code), GCC managed to vectorize the outer loop (over quadratures, which is trip count 4), thus much better performance than ICC, but comparable to ICC with cross-element.
- Compiled without openmp on ICC, compiler choose to unroll several element loops and interchange with outer loops (this is "pre-vector"), which seems to help a lot on P2, but not for higher orders. (see source code and optimization report [here](https://gist.github.com/tj-sun/8c3901547b0ddcc04c840515165ad7e8)).

### Compiler zoo
Here we plot the ratio of achieved flop rate with batch size 4 against the spec flop peak, using different compilers. For ISPC, I only used the instruction level parallelism by iterating through elements with `foreach`. Note that the ISPC kernels do not require batching. They do require some minor changes, e.g. labelling data with `uniform` when appropriate.
![helmholtz_quad_compiler](https://github.com/tj-sun/image/blob/master/helmholtz_quad_compiler.png?)

### Yet to investigate
- [ ] How to get competitive performance on GCC vs ICC
- [ ] avx512 (skylake-x)
