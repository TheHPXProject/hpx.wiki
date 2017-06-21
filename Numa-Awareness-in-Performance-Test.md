This page is place to work on the documentation of Numa Awareness in HPX.  This topic was brought up on our IRC channel and a transcript is posted below.  We would like to take this transcript and eventually turn it into a more concise explanation of the subject:

> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i have a question about [the paper](https://link.springer.com/article/10.1007/s00450-012-0217-1): http://stellar.cct.lsu.edu/pubs/isc2012.pdf <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** I'm trying to reproduce [Fig. 3](https://link-springer-com.libezp.lib.lsu.edu/article/10.1007/s00450-012-0217-1#Fig7)<br />
> ![Fig. 3](https://user-images.githubusercontent.com/322657/27367339-ef6b0068-5611-11e7-8b5e-de91b8e02fbf.gif)<br />
> **&lt;[heller](https://github.com/sithhell)&gt;** ok<br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** but my single socket performance is lower and the 8-socket performance is higher g<br />
> **&lt;[heller](https://github.com/sithhell)&gt;** sure, that's expected ;) <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** than the one reported in the graph <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** err <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** you lost me ... <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** are you running the jacobi examples? <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** [Fig. 3](https://link-springer-com.libezp.lib.lsu.edu/article/10.1007/s00450-012-0217-1#Fig7) in the paper reports memory bandwidth from [STREAM](https://www.cs.virginia.edu/stream/) <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** ahh, yes of course <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** so i'm running [STREAM](https://www.cs.virginia.edu/stream/) on lyra, but i get different numbers - namely a gain of factor ~9 when going from 1 to 48 threads <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** ok <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i like your numbers more, what should i do to get those ;) <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** did you set interleaved numa memory placement for the 48 threads run? <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** how? and would that make it faster? <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** no <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** that would make the 48 thread run slower :P <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** the [stream](https://www.cs.virginia.edu/stream/) benchmarks has perfect NUMA placement <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** by default <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** that means, there is no inter socket communication <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** which makes it faster <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ah right <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** that shouldn't matter for the 1 thread run <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** what is the bandwidth between nodes there? <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** the bandwidth between the nodes is neglectable <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** it's a few GB/s <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** the bottleneck is the bandwidth to main memory <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** you can measure the NUMA traffic with `likwid-perfctr` <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ah well that's what i mean - the bandwidth to memory from other NUMA domains <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** you should also set the array size to 20000000 ([`stream.c`](https://www.cs.virginia.edu/stream/FTP/Code/stream.c) line 57) <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** that is determined by the bandwidth of one memory controller <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** which is the maximum acheivable bandwidth for one socket <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ok, so did you set interleaved memory placement? <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i'm running with 10000000 <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** the bandwidth reported for the copy test needs to be multiplied by 1.5 <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** why? is that the one u used? <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** yeah <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** well, because you have two loads and one store <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i see <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** I don't remember the exact reason ... <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** why it needs to be multiplied with 1.5 <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** something to with caches ... <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** boah... <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** if i dont pin the threads on 48 runs, the performance gets much worse <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** compare: `numactl --interleave=0-7 likwid-pin -c 0-47 ./stream_omp` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** with: `likwid-pin -c 0-47 ./stream_omp` <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** `numactl: command not found` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [mariomulansky](https://github.com/mariomulansky): `/home/[heller](https://github.com/sithhell)/bin/numactl` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** use that one <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** permission denied <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** one sec <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** try again <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** and compare: <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** `/usr/local/bin/likwid-perfctr -g MEM -C S0:0@S1:0 ./stream_omp` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** `numactl --interleave=0,1 /usr/local/bin/likwid-perfctr -g MEM -C S0:0@S1:0 ./stream_omp` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** `numactl --membind=0 /usr/local/bin/likwid-perfctr -g MEM -C S0:0@S1:0 ./stream_omp` <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** `$ ls /home/[heller](https://github.com/sithhell)/bin/numactl` <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** `ls: cannot access /home/[heller](https://github.com/sithhell)/bin/numactl: Permission denied` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** look at "`|   Memory bandwidth [MBytes/s]   | 9075.92 | 8847.24 |`" <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** for the different cores <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** grmp <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** one sec <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [mariomulansky](https://github.com/mariomulansky): please try again <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [mariomulansky](https://github.com/mariomulansky): those three commands execute the same benchmark, the only difference is how the memory is placed on the different NUMA domains <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** topology matters :P <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i see <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [mariomulansky](https://github.com/mariomulansky): also, the `perfctr likwid` tool will report the correct bandwidth ;) <br />
> **&lt;@[wash](https://github.com/brycelelbach)&gt;** one sec, will just install `numactl` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [wash](https://github.com/brycelelbach): thanks <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [mariomulansky](https://github.com/mariomulansky): also, try the above commands with the NUMA or NUMA2 performance group (after the -g switch) <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** and observe <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ok i see <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** thanks a lot, this is way more complicated than i would it like to be <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i have to go now <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** maybe you can tell me what settings you used for [Fig. 3](https://link-springer-com.libezp.lib.lsu.edu/article/10.1007/s00450-012-0217-1#Fig7) :) <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** thanks [wash](https://github.com/brycelelbach) ! <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [mariomulansky](https://github.com/mariomulansky): didn't i already? <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** what is it you are missing? <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** i used interleaved memory binding <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** which places the memory in a round robin fashion <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ah ok, that are your settings <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ok <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** where the argument to interleave are only the number of the NUMA domains involved <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** so, for a twelve thread run (only two NUMA domains), you only do `--interleave=0,1` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** if you do `--interleave=0-7` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** you'll see an increase of performance <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** because more memory controllers are used <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i see - makes sense <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** makes perfect sense once you went through the pain of looking at those performance counters with the stream benchmark ;) <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** but it's a good exercise <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** everyone in this channel should have done this at least once ;) <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** so even if i run on one thread i can use memory from other sockets <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** sadly, no one except me did that :( <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** yes <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** with `numactl` <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** yup <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** ok <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** note, numactl is just a tool that uses the libnuma user level API <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** i will look into that further later <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** now i have to go <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** thanks a lot! <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** bye <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** you could even manually place your memory with this (documented) API <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** enjoy! <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** thanks :) <br />
> **&lt;[mariomulansky](https://github.com/mariomulansky)&gt;** caio <br />
> **&lt;[heller](https://github.com/sithhell)&gt;** [aserio](https://github.com/aserio): btw, you could pick that conversation up and put into some kind of documentation form ;) <br />