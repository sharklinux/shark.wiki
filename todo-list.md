**TODO list**
---------

**shark:**
- make install
- kill bpf_helper.h runtime dependency
- pcap for http/tcp/udp packet capture
- new module for print in event handler
- generate executable
- process.stdin event
- http module rewrite
- Documentation
- debian/rpm package
- ppt
- website

**perf module:**
- kprobe/uprobe/pmu/ftrace
- e.execname
- userspace callchain
- get process exec arg(high level event)
- get stdio/stdout/stderr raw data
- e.walltime: local time to wall time (sched_process_exec)
  not possible now, perf clock is local clock


**sharkcloud visualization(sharkly.io):**
- real time heatmap (https://fastly.github.io/epoch/real-time/#heatmap)
- schedule timeline
- sharkly.io dashboard
- packet analysis in cloud
- system hierarchy viewing
- shark-agent(communicate with sharkcloud)
