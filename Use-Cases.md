# Use Cases:

## 1. Build your own tracing tool(extend perf easily)
  Linux perf is great, but it combined all functionality into one binary, it's really hard to write your
  own perf binary, The only way to extend perf is upstream your feature into perf subcommand.
  (see perf subcommands: perf-kvm, perf-top, perf-timechart, perf-kmem)

  Using shark, extending perf would never be so easy, many perf subcommands(perf-kvm, perf-top, perf-timechart, perf-kmem) can be written by shark with one simple lua script. 

## 2. Build monitoring application
  Shark is based on event mode, similar as nodejs, this design is fundamental useful for monitoring application. And user don't need to write C or other low level language.

  Shark engine is real time, fast, and memory efficient. These three elements is fundamental important for system monitoring application.

## 3. Build networking protocol parsing application
  User can capture network packet in real time by write lua script, remembering tcpdump/wireshark lua plugin? (Unfortunately although tcpdump/wireshark is a mature open source project, but currently there don't have any real time packet scripting capture engine with stable API)

## 4. Build cloud and distributed product
  Want to build your own cloud monitoring product, check sharkly.io flamegraph and heatmap examples.
  There have many todo items on this area, checkout it.

