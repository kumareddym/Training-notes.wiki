**KUBERNETES COMPLETE**

1. Kubernetes is an open source container orchestration engine for automating deployment, scaling, and management of containerized applications.
2. A Kubernetes cluster consists of a set of worker machines, called nodes, that run containerized applications. Every cluster has at least one worker 
   node.

**POD:** 

3. A Pod is the basic execution unit of a Kubernetes application--the smallest and simplest unit in the Kubernetes object model that you create or 
   deploy.
4. **Each POD many have multiple containers. But “one-container-per-Pod” is recommended.
5. Each Pod is meant to run a single instance of a given application.
6. Pods provide two kinds of shared resources for their constituent containers: networking and storage.
7. Each Pod is assigned a unique IP address. Every container in a Pod shares the network namespace, including the IP address and network ports.
8. A Pod can specify a set of shared storage volumes. All containers in the Pod can access the shared volumes, allowing those containers to share data.
9. A Pod is not a process, but an environment for running a container. A Pod persists until it is deleted.

**NODES:**

10. A node is a worker machine in Kubernetes,and node may be a VM or physical machine.
11. Each node contains the services necessary to run pods and is managed by the master components. The services on a node include the container 
    runtime, kubelet and kube-proxy.
15. Node is externally created by cloud providers.
