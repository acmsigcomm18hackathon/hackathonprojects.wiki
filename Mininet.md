*BL Note: I don't entirely understand all of these ideas, but can provide my best guess!
Also note these are just suggestions - if you have your own Mininet feature you would like
to add or project you'd like to work on, please do so and I can try to assist (via hackathon
slack?) as best I can given the time difference.*

### Useful Mininet References

- [Mininet Documentation](docs.mininet.org)
- [Introduction to Mininet](/mininet/mininet/wiki/Introduction-to-Mininet)
- [Subclassing for Fun and Profit](https://docs.google.com/presentation/d/1T9MSwVesvNZAasgB6UyGwpZpK4E2pMKRkVqTX8pf4OA/)

## Enhancements to Mininet

- Enhance `ServerNode` (host with enhanced isolation)
  - get it to work with Ubuntu 16.04 and 18.04 LTS
  - rebase and merge against master

- Native/upstream support for P4 switches in Mininet (there is some existing work in ONOS)
   - BMv2
   - TAP4S
   - eBPF
   - Intel DPDK switch (need to get you more details)

- Better support for IPv6
  - make sure `IP()` and `setIP()` work properly
  - automatic IPv6 address assignment
  
- New (heavyweight) host/node types
  - `DockerHost` (there are multiple existing implementations of this)
  - `LxcHost`
  - `KvmHost`

- New Switch/Router types
  - `QuaggaRouter`
  - Some prior work in ONOS

- Easy support for AS modeling (including BGP)
  - Some prior work in ONOS, Faucet

- `MiniEdit` (GUI) enhancements?

- Upstream support for new controllers (e.g. Faucet, ONOS)

- Running Mininet in Docker (or with Docker)
   - In industry, helpful for CI testing and deployment
   - Make research more reproducible (how?)

- Cluster edition; there is a lot of prior work, but still opportunities to enhance or try new approaches
   - Could use Kubernetes or Docker Swarm?

- Vagrant support for Mininet environment (lower priority) ?

- 'Pure Python' Mininet
  - rewrite `mnexec` in python

- Fix interoperability between `TCLink` and OVS's bandwidth limits
  - there is prior work on this

- Fix interoperability between `TCLink` and `UserSwitch` queues

## Applications on Mininet

- Projects that leverage OpenFlow or P4Runtime for SDN are good candidates (some examples of using Mininet in ONOS project)

## Applications on ONOS

- Closed-loop network automation and enhancement using ML
  - ONOS for network control and telemetry; Tensorflow? for model training
- Implement a new network control-plane protocol from recent research (as an ONOS application)