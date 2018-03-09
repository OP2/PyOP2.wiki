| Instructions  | V1 count    | V1 flops | V4 count | V4 flops |
| :------------- |-------------:|-----:|-----:|-----:|
| flops 1 double  | 15,694,561,280 | 15,694,561,280 | 344,064,000 | 344,064,000 |
| flops 2 double  | 3,932,160,000 | 7,864,320,000 | 0 | 0 |
| flops 4 double  | 2,372,403,200 | 9,489,612,800 | 4,620,943,360 | 18,483,773,440 |
| fma 1 double  | 13,995,868,160 | 27,991,736,320 | 0 | 0 |
| fma 2 double  | 655,360,000 | 2,621,440,000 | 0 | 0 |
| fma 4 double  | 3,040,870,400 | 24,326,963,200 | 8,349,286,400 | 66,794,291,200 |
| total | 39,691,223,040  | 87,988,633,600 | 13,314,293,760 | 85,622,128,640 |


## I'm in the middle of re-organizing this, apologies for the mess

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
Here I plot the ratio of achieved flop rate with batch size 4 against the spec flop peak, using different compilers. For ISPC, I only used the instruction level parallelism by iterating through elements with `foreach`. Note that the ISPC kernels do not require batching. They do require some minor changes, e.g. labelling data with `uniform` when appropriate.
![helmholtz_quad_compiler](https://github.com/tj-sun/image/blob/master/helmholtz_quad_compiler.png?)

### Case study of compiler performance
I try to look into the generated code from different compilers in order to make sense of the difference in performance. The example is P9 on quads. The chart above indicates ICC > Clang > GCC in terms of performance. Data from Intel SDE. The numbers are instruction counts in millions.

| instructions  | gcc | icc | clang | gcc - icc | clang - icc |
| ------------- |:-------------:|:-----:|:-----:|:-----:|:-----:|
| mem read 4 bytes | 54.0 | 102.4 | 102.2 | -48.4 | -0.1
| mem read 8 bytes | 681.1 | 498.0 | 611.0 | 183.1 | 113.0
| mem read 32 bytes | 1447.8 | 1346.3 | 1620.6 | 101.5 | 274.4
| mem write 4 bytes | 0.1 | 0.4 | 0.1 | -0.2 | -0.2
| mem write 8 bytes | 60.5 | 106.1 | 107.1 | -45.6 | 1.0
| mem write 16 bytes | 175.0 | 0.0 | 0.0 | 175.0 | 0.0
| mem write 32 bytes | 999.8 | 630.5 | 824.0 | 369.2 | 193.5
| total | 3418.3 | 2683.6 | 3265.1 | 734.6 | 581.5

Firstly, it looks like GCC and Clang are doing more memory access than ICC. If we look into the move instructions only. For memory reads, we have:

| instructions  | gcc | icc | clang | gcc - icc | clang - icc |
| ------------- |:-------------:|:-----:|:-----:|:-----:|:-----:|
| VMOVAPD_YMMqq_MEMqq | 354.2 | 0.0 | 692.8 | 354.2 | 692.8
| VMOVDQU_YMMqq_MEMqq | 6.0 | 0.0 | 0.0 | 6.0 | 0.0
| VMOVUPD_YMMqq_MEMqq | 0.0 | 689.8 | 0.0 | -689.8 | -689.8
| VMOVAPS_YMMqq_MEMqq | 0.0 | 0.0 | 85.0 | 0.0 | 85.0
| total | 360.2 | 689.8 | 777.8 | -329.5 | 88.0

and for memory writes:

| instructions  | gcc | icc | clang | gcc - icc | clang - icc |
| ------------- |:-------------:|:-----:|:-----:|:-----:|:-----:|
| VMOVAPD_MEMqq_YMMqq | 999.8 | 0.0 | 597.4 | 999.8 | 597.4
| VMOVUPD_MEMqq_YMMqq | 0.0 | 630.5 | 0.0 | -630.5 | -630.5
| VMOVAPS_MEMqq_YMMqq | 0.0 | 0.0 | 226.3 | 0.0 | 226.3
| VMOVDQA_MEMqq_YMMqq | 0.0 | 0.0 | 0.4 | 0.0 | 0.4
| total | 999.8 | 630.5 | 824.0 | 369.2 | 193.5

Note that ICC is issuing unaligned memory operations because *I think* there is no performance penalty for unaligned operations if the data is actually properly aligned. From these two tables, it looks like GCC is issuing less memory reads but more memory writes, and overall GCC has ~ 40 million more move instructions. Clang on the other hand has more memory reads and more memory writes.

Now we look at the FMA instructions. Note that some of these have memory operands, and therefore contribute to the overall memory access statistics:

 | instructions  | gcc | icc | clang | gcc - icc | clang - icc |
 | ------------- |:-------------:|:-----:|:-----:|:-----:|:-----:|
 | VFMADD132PD_YMMqq_YMMqq_MEMqq | 1.5 | 0.0 | 76.2 | 1.5 | 76.2
 | VFMADD132PD_YMMqq_YMMqq_YMMqq | 12.5 | 0.0 | 0.0 | 12.5 | 0.0
 | VFMADD213PD_YMMqq_YMMqq_MEMqq | 412.5 | 125.0 | 125.0 | 287.5 | 0.0
 | VFMADD231PD_YMMqq_YMMqq_MEMqq | 178.5 | 427.5 | 576.2 | -249.0 | 148.8
 | VFMADD231PD_YMMqq_YMMqq_YMMqq | 450.0 | 526.1 | 264.8 | -76.1 | -261.4
 | VFMADD213PD_YMMqq_YMMqq_YMMqq | 0.0 | 163.9 | 175.2 | -163.9 | 11.4
 | VFMADD213SD_XMMdq_XMMq_MEMq | 0.0 | 0.0 | 37.5 | 0.0 | 37.5
 | VFMADD231SD_XMMdq_XMMq_XMMq | 0.0 | 0.0 | 37.5 | 0.0 | 37.5
 | total | 1055.0 | 1242.5 | 1292.5 | -187.5 | 50.0

Here firstly we observe that GCC issues less FMA instructions, Clang does better but some of the FMA are actually on 2 doubles rather than 4 (XMM registers instead of YMM). ICC has more FMA instructions between registers, i.e. it has less memory accesses.

Indeed, we see GCC and Clang have more ADD and MUL instructions, many of which have memory operand:

 | instructions  | gcc | icc | clang | gcc - icc | clang - icc |
 | ------------- |:-------------:|:-----:|:-----:|:-----:|:-----:|
 | VADDPD_YMMqq_YMMqq_MEMqq | 250.0 | 0.0 | 0.0 | 250.0 | 0.0
 | VMULPD_YMMqq_YMMqq_MEMqq | 217.5 | 90.0 | 52.5 | 127.5 | -37.5
 | VMULPD_YMMqq_YMMqq_YMMqq | 200.0 | 140.0 | 252.5 | 60.0 | 112.5
 | VADDPD_YMMqq_YMMqq_YMMqq | 0.0 | 0.5 | 0.0 | -0.5 | -0.5
 | total | 667.5 | 230.5 | 305.0 | 437.0 | 74.5

So in summary:

| instructions  | gcc | icc | clang | gcc - icc | clang - icc |
| ------------- |:-------------:|:-----:|:-----:|:-----:|:-----:|
| mem write 32 bytes | 999.8 | 630.5 | 824.0 | 369.2 | 193.5
| -- mem write MOV | 999.8 | 630.5 | 824.0 | 369.2 | 193.5
| mem read 32 bytes | 1447.8 | 1346.3 | 1620.6 | 101.5 | 274.4
| -- mem read MOV | 360.2 | 689.8 | 777.8 | -329.5 | 88.0
| -- mem read FMA | 592.5 | 552.5 | 777.5 | 40.0 | 225.0
| -- mem read ADD | 250.0 | 0.0 | 0.0 | 250.0 | 0.0
| -- mem read MUL | 217.5 | 90.0 | 52.5 | 127.5 | -37.5

It is still unclear where the performance difference comes from, but we can hypothesize that:
- ICC does register allocation and/or arithmetic reordering better, so that it spills to memory less
- GCC misses some opportunities to issue FMA instructions
- Some of the arithmetic expressions in the kernel are quite long, which means the instructions will have long dependencies. I suspect this should run faster on Broadwell because it has lower latency (3 cycles for ADD and MUL vs 5 cycles on Haswell), which reduces register pressure.

If these are true, it feels like a uphill battle to drive GCC to get comparable performance against ICC. ISPC might be the solution.

### Some other forms
Linear elasticity on quadrilaterals, batch size 4, comparing between current master branch, cross element vectorized with GCC and ICC.
![elasticity_quad_master](https://github.com/tj-sun/image/blob/master/elasticity_quad_master.png?)

### Compare with dolfin

Speed up of wall times vs dolfin. Action of helmholtz operator on triangles.

Running dolfin using the docker image. Changed form compiler setting `cpp_optimize_flags` to `O3` from `O2` (this improves performance by roughly 10%), other parameters seem okay. Dolfin run out of memory for degree > 7, which I thought might be due to number of quadrature points, but specifying quadrature degree doesn't fix the problem. It's possible that I'm doing something wrong.

![helmholtz_walltime_dolfin](https://github.com/tj-sun/image/blob/master/helmholtz_walltime_dolfin.png?)

### Yet to investigate
- [ ] How to get competitive performance on GCC vs ICC
- [ ] avx512 (skylake-x)

### Fabio's comments
- Do you do padding+data alignment in ``master``?

Yes (it does what coffee does)
- Do you use ``#pragma omp simd`` in ``master``?

No, here I'm only using it to ask the compiler to vectorize the inner most loop instead of trying to do other clear things. It's less obvious which loop you want to vectorize for current master.

I don't think we want to spend more time on improving master, of course you can get better performance if trying really hard for certain examples, but the argument is precisely that you can do this more generally by batching. And we have bigger fish to fry (GPUs etc).

(Fabio): I disagree as you're doing a performance comparison (as far as I understand) between cross-element vectorisation and intra-element vectorisation. For an apple-to-apple comparison, you want intra to be as good as it can be. Without a ``#pragma omp simd``, how can you even be sure a loop (the innermost) was vectorised?
I'm not even sure whether we can talk about a generalisation, as you're interchanging the loop ordering to do batch vectorisation.

Why do you think that vectorizing the innermost loop gives the better performance *in general*? Don't you need to try vectorizing the outer loop as well since that might be better? To go down that rabbit hole, I would argue that we need to change instruction scheduling among other things, to "be sure" that we have the best performance possible for the intra-element case. Again, the argument is precisely that inter-element allows us to do better without thinking too hard, as we know that vectorizing the innermost loop will give better performance in most cases.

To batch the kernel, we introduce another loop dimension which results in a different loop anyway, what do you mean by interchanging loop ordering?

(Fabio)
> Why do you think that vectorizing the innermost loop gives the better performance *in general*

I don't

> Don't you need to try vectorizing the outer loop as well since that might be better

Yes. It might be. 

> I would argue that we need to change instruction scheduling among other things

Not sure what you mean by that, or at least what would it imply

>>>>> Again, the argument is precisely that inter-element allows us to do better without thinking too hard, as we know that vectorizing the innermost loop will give better performance in most cases.

>>>> I disagree again. *We* are the compiler, so we *do have* to think to generate what's best, in each case. That "inter-element allows us to do better" is a worrying statement because it's very, very general (what problem, what discretisation, etc)

>>> To clarify (again), I'm not saying the master code represents the best possible performance on intra-vectorization. I agree that trying something simple such as marking the inner-most loop with simd is a valid test case. But you have to stop somewhere unless you can argue that there is a good heuristics (weighted by implementation cost) which works for most cases. 

>> Yes, stopping to padding+data alignment+pragma simd (as my paper suggests) is a good point. Not doing these very basic yet particularly effective things would make the comparison weak (in my view). 

> I don't agree this is basic, the concept is simple, but which loop to add pragma simd? which dimension to pad and align? Why not do loop interchange? Why not do loop fusion? I will of course do some checks to make sure that the compiler is not doing something complete stupid, but I have ZERO interest in trying to reason about all these to make intra run as fast as possible. Not having to do these is precisely why we want to do inter.

My paper shows a very good way to do intra-kernel vectorisation. Of course you can completely ignore both the paper and what I'm saying here; in the end, it's your work.

> At the end of the day, what matters is what we can deploy in production.

Deploying is surely fundamental, but a solid experimentation is at least as important.

> To batch the kernel, we introduce another loop dimension which results in a different loop anyway, what do you mean by interchanging loop ordering?

I was merely arguing about saying one is a generalisation of the other