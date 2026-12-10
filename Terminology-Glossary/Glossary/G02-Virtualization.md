
### Hypervisor
- **Definition:** The software layer that creates, runs, and manages virtual machines.
- **Context/Example:** VMware
- **Related Concepts:** Virtual Machine, Host Machine, Guest Machine, Type 1 Hypervisor, Type 2 Hypervisor.
- **Source:** Lecture 2 slides

### Host machine
- **Definition:** The physical machine the hypervisor runs on.
- **Context/Example:** your own computer running VMware
- **Related Concepts:** Virtual Machine, Guest Machine, Hypervisor
- **Source:** Lecture 2 slides

### Guest machine
- **Definition:** An isolated computer system running on the host.
- **Context/Example:** If a Linux server runs inside a virtual machine on a Windows host, the Linux virtual machine is the guest machine.
- **Related Concepts:** Virtual Machine, Host Machine, Hypervisor
- **Source:** Lecture 2 slides

### Orchestration
- **Definition:** Automates deploying, scaling and networking containers.
- **Context/Example:** Kubernetes automatically deploys containers, distributes workloads, restarts failed containers, and manages application scaling.
- **Related Concepts:** Containers
- **Source:** Lecture 2 slides

### Type 1 Hypervisor (Bare-Metal Hypervisor)
- **Definition:** Hypervisor that runs directly on the host hardware, without an underlying operating system
- **Context/Example:** VMware uses Type 1 Hypervisors
- **Related Concepts:** Hypervisor, Type 2 Hypervisor, Virtual Machine
- **Source:** Lecture 2 slides


### Type 2 Hypervisor (Hosted Hypervisor)
- **Definition:** Hypervisor that runs as an application on top of a conventional host operating system.
- **Context/Example:** Oracle VirtualBox uses Type 2 Hypervisor (Hosted Hypervisor)
- **Related Concepts:** Hypervisor, Type 1 Hypervisor, Virtual Machine
- **Source:** Lecture 2 slides

### Full Virtualization
- **Definition:** Hypervisor fully simulates hardware, guest OS runs unmodified
- **Context/Example:** A user can install and run Windows inside a virtual machine without modifying the Windows operating system
- **Related Concepts:** Hypervisor, Virtual Machine, Hardware-Assisted Virtualization, Emulation
- **Source:** Lecture 2 slides

### Hardware-Assisted Virtualization
- **Definition:** Leverages special CPU instructions (Intel VT-x, AMD-V) to accelerate virtualization
- **Context/Example:** Intel VT-x and AMD-V allow a computer's processor to support virtual machines more efficiently
- **Related Concepts:** Full Virtualization, Hypervisor, Virtual Machine
- **Source:** Lecture 2 slides


### Paravirtualization
- **Definition:** Guest OS is modified/aware it is virtualized, communicates directly with hypervisor.
- **Context/Example:** A virtual machine uses paravirtualized drivers to communicate more efficiently with virtual storage and network devices.
- **Related Concepts:** Full Virtualization, Hypervisor
- **Source:** Lecture 2 slides




