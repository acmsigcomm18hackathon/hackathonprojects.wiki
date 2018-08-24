## Enhancements to Mininet

- Enhance "ServerNode" (host with enhanced isolation)
- Native/upstream support for P4 switches in Mininet (there is some existing work in ONOS)
   - BMv2
   - TAP4S
   - Intel DPDK switch (need to get you more details)
- Support for Docker hosts
- Running Mininet in Docker (or with Docker)
   - Make research more reproducible
   - In industry, helpful for CI testing and deployment
- Vagrant support for Mininet environment (lower priority)
- Cluster edition; there is a lot of prior work, but still opportunities to enhance or try new approaches
   - Could use Kubernetes or Docker Swarm?
- Upstream support for new controllers (e.g. Faucet, ONOS)

## Applications on Mininet

- Projects that leverage OpenFlow or P4Runtime for SDN are good candidates (some examples of using Mininet in ONOS project)

## Applications on ONOS

- Closed-loop network automation and enhancement using ML
  - ONOS for network control and telemetry; Tensorflow? for model training
- Implement a new network control-plane protocol from recent research (as an ONOS application)