1. perf
   Extend perf is very hard, see many subcommands in there: perf-sched, perf-kvm, perf-top, perf-kmem, perf-timechart, etc. Note that all these subcommands can be implemented by shark easily, just few lines lua script. shark opens the perf gate.

2. sysdig
   - sysdig need out of tree kernel module support, shark never need kernel module
   - sysdig don't support tracepoint, sysdig support all tracepoints
   - you need follow many rules and remember many event fields name when write your script, sysdig is much  much simpler.
   - sysdig have some features which shark don't support now, but eventually shark will support those features after ebpf became more powerful.

3. systemtap/dtrace
   We believe that ebpf will eventually rules Linux tracing world. shark already integrated ebpf(access ebpf map as lua table).

4. ebpf
   shark integrated ebpf support, we can access ebpf map as lua table, and programming userspace part by lua instead of C.
   ebpf will have its own frontend tools and tracing language, we believe shark and ebpf would not become competition tools but is complementary.

 


