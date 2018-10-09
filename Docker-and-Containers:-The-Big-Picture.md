- vmware: multiple apps running safely on the same server
  - Hypervisors virtualization model: a single physical server (processors, memory, diskspace) will be sliced into multiple VMs
    - 4 vms on a single server configured to take 25% of the physical server's processors, memory, disk space
    - Each vm need it's own OS (Windows,linux etc..): uses CPU, RAM, disk space and also requires a license
- Containers: Several containers are created on the physical server which are shared by single OS
  - More apps on the same physical server compared to vm(s)
  - Docker: Earlier dotCloud. From 2013, a open source containerization tool.
  - Authentication: DCT - Docker Content Trust

### Docker Containers
- Cloud
  - Build: engine, Swarm etc..
  - Ship: Dockerhub, Quay.io, Like an app store for Docker Images
  - Run: Tutum etc
- On Premises
  - Build: engine, Swarm etc..  
  - Ship: Docker Trusted Registry (DTR)
  - Run: Docker Universal Control Panel

### Container Orchestration
  - Docker Machine: Provisions Docker hosts/engines
  - Docker Compose: Compose multi-container apps
  - Docker Swarm: Schedule containers over multiple docker engines
  - Docker Tutum: UI to control and manage everything
  - More: Kubernetes, Mesosphere DCOS, (CoreOS fleet, etcd..), OpenStack Magnum..  
  
### Links
  - https://github.com/docker