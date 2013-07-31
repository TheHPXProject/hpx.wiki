This page is place to work on the documentation of Numa Awareness in HPX.  This topic was brought up on our IRC channel and a transcript is posted below.  We would like to take this transcript and eventually turn it into a more concise explanation of the subject:

< mariomulansky> i have a question about the paper: http://stellar.cct.lsu.edu/pubs/isc2012.pdf <br />
< mariomulansky> I'm trying to reproduce Fig. 3<br />
< heller> ok<br />
< mariomulansky> but my single socket performance is lower and the 8-socket performance is higher g
< heller> sure, that's expected ;) <br />
< mariomulansky> than the one reported in the graph <br />
< heller> err <br />
< heller> you lost me ... <br />
< heller> are you running the jacobi examples? <br />
< mariomulansky> Fig. 3 in the paper reports memory bandwidth from STREAM <br />
< heller> ahh, yes of course <br />
< mariomulansky> so i'm running STREAM on lyra, but i get different numbers - namely a gain of factor ~9 when going from 1 to 48 threads <br />
< heller> ok <br />
< mariomulansky> i like your numbers more, what should i do to get those ;) <br />
< heller> did you set interleaved numa memory placement for the 48 threads run? <br />
< mariomulansky> how? and would that make it faster? <br />
< heller> no <br />
< heller> that would make the 48 thread run slower :P <br />
< heller> the stream benchmarks has perfect NUMA placement <br />
< heller> by default <br />
< heller> that means, there is no inter socket communication <br />
< heller> which makes it faster <br />
< mariomulansky> ah right <br />
< heller> that shouldn't matter for the 1 thread run <br />
< mariomulansky> what is the bandwidth between nodes there? <br />
< heller> the bandwidth between the nodes is neglectable <br />
< heller> it's a few GB/s <br />
< heller> the bottleneck is the bandwidth to main memory <br />
< heller> you can measure the NUMA traffic with likwid-perfctr <br />
< mariomulansky> ah well that's what i mean - the bandwidth to memory from other NUMA domains <br />
< heller> you should also set the array size to 20000000 (stream.c line 57) <br />
< heller> that is determined by the bandwidth of one memory controller <br />
< heller> which is the maximum acheivable bandwidth for one socket <br />
< mariomulansky> ok, so did you set interleaved memory placement? <br />
< mariomulansky> i'm running with 10000000 <br />
< heller> the bandwidth reported for the copy test needs to be multiplied by 1.5 <br />
< mariomulansky> why? is that the one u used? <br />
< heller> yeah <br />
< heller> well, because you have two loads and one store <br />
< mariomulansky> i see <br />
< heller> I don't remember the exact reason ... <br />
< heller> why it needs to be multiplied with 1.5 <br />
< heller> something to with caches ... <br />
< mariomulansky> boah... <br />
< mariomulansky> if i dont pin the threads on 48 runs, the performance gets much worse <br />
< heller> compare: numactl --interleave=0-7 likwid-pin -c 0-47 ./stream_omp <br />
< heller> with: likwid-pin -c 0-47 ./stream_omp <br />
< mariomulansky> numactl: command not found <br />
< heller> mariomulansky: /home/heller/bin/numactl <br />
< heller> use that one <br />
< mariomulansky> permission denied <br />
< heller> one sec <br />
< heller> try again <br />
< heller> and compare: <br />
< heller> /usr/local/bin/likwid-perfctr -g MEM -C S0:0@S1:0 ./stream_omp <br />
< heller> numactl --interleave=0,1 /usr/local/bin/likwid-perfctr -g MEM -C S0:0@S1:0 ./stream_omp <br />
< heller> numactl --membind=0 /usr/local/bin/likwid-perfctr -g MEM -C S0:0@S1:0 ./stream_omp <br />
< mariomulansky> $ ls /home/heller/bin/numactl <br />
< mariomulansky> ls: cannot access /home/heller/bin/numactl: Permission denied <br />
< heller> look at "|   Memory bandwidth [MBytes/s]   | 9075.92 | 8847.24 |" <br />
< heller> for the different cores <br />
< heller> grmp <br />
< heller> one sec <br />
< heller> mariomulansky: please try again <br />
< heller> mariomulansky: those three commands execute the same benchmark, the only difference is how the memory is placed on the different NUMA domains <br />
< heller> topology matters :P <br />
< mariomulansky> i see <br />
< heller> mariomulansky: also, the perfctr likwid tool will report the correct bandwidth ;) <br />
<@wash> one sec, will just install numactl <br />
< heller> wash: thanks <br />
< heller> mariomulansky: also, try the above commands with the NUMA or NUMA2 performance group (after the -g switch) <br />
< heller> and observe <br />
< mariomulansky> ok i see <br />
< mariomulansky> thanks a lot, this is way more complicated than i would it like to be <br />
< mariomulansky> i have to go now <br />
< mariomulansky> maybe you can tell me what settings you used for Fig. 3 :) <br />
< mariomulansky> thanks wash ! <br />
< heller> mariomulansky: didn't i already? <br />
< heller> what is it you are missing? <br />
< heller> i used interleaved memory binding <br />
< heller> which places the memory in a round robin fashion <br />
< mariomulansky> ah ok, that are your settings <br />
< mariomulansky> ok <br />
< heller> where the argument to interleave are only the number of the NUMA domains involved <br />
< heller> so, for a twelve thread run (only two NUMA domains), you only do --interleave=0,1 <br />
< heller> if you do --interleave=0-7 <br />
< heller> you'll see an increase of performance <br />
< heller> because more memory controllers are used <br />
< mariomulansky> i see - makes sense <br />
< heller> makes perfect sense once you went through the pain of looking at those performance counters with the stream benchmark ;) <br />
< heller> but it's a good exercise <br />
< heller> everyone in this channel should have done this at least once ;) <br />
< mariomulansky> so even if i run on one thread i can use memory from other sockets <br />
< heller> sadly, no one except me did that :( <br />
< heller> yes <br />
< mariomulansky> with numactl <br />
< heller> yup <br />
< mariomulansky> ok <br />
< heller> note, numactl is just a tool that uses the libnuma user level API <br />
< mariomulansky> i will look into that further later <br />
< mariomulansky> now i have to go <br />
< mariomulansky> thanks a lot! <br />
< mariomulansky> bye <br />
< heller> you could even manually place your memory with this (documented) API <br />
< heller> enjoy! <br />
< mariomulansky> thanks :) <br />
< mariomulansky> caio <br />
< heller> aserio: btw, you could pick that conversation up and put into some kind of documentation form ;) <br />