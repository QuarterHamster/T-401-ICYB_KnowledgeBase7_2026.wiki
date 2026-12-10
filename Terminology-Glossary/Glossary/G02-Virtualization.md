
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


### OS-Level Virtualization
- **Definition:** Shares the host OS kernel but isolates applications in ”containers.”
- **Context/Example:** Docker containers allow different applications to run in isolated environments while sharing the host operating system's kernel.
- **Related Concepts:** Containers
- **Source:** Lecture 2 slides

### Emulation
- **Definition:** Simulates an entire hardware platform, often for different CPU architectures.
- **Context/Example:** An emulator allows someone to run software designed for an older gaming console on a modern computer.
- **Related Concepts:** Full Virtualization
- **Source:** Lecture 2 slides

### Container Escape
- **Definition:** out of the guest, onto the host.
- **Context/Example:** A malicious application exploits a vulnerability in the container runtime to access files or resources on the host machine.
- **Related Concepts:** Host machine, Guest machine
- **Source:** Lecture 2 slides

### Resource Exhaustion
- **Definition:** One guest consuming all resources, that should be shared.
- **Context/Example:** A container uses all available memory on a server, causing other applications to slow down or crash.
- **Related Concepts:** Guest machine
- **Source:** Lecture 2 slides

### Containers
- **Definition:** One kernel is shared, so a kernel exploit crosses every container; the orchestrator is a high-value target.
- **Context/Example:** A developer uses Docker to package a web application so it can run consistently across different environments.
- **Related Concepts:** orchestrator, OS-Level Virtualization
- **Source:** Lecture 2 slides

### Patch Management
- **Definition:** Keep hypervisors, hosts, guests, and containers up-to-date.
- **Context/Example:** An administrator regularly installs security updates on the host operating system, hypervisor, virtual machines, and container software.
- **Related Concepts:** Hypervisor, Host machine, Guest machine, Containers Virtual machine
- **Source:** Lecture 2 slides

### Network Segmentation
- **Definition:** Isolate management networks, guest networks, and host networks.
- **Context/Example:** A company separates its production servers, employee computers, and guest Wi-Fi networks so that a security incident in one section does not easily spread to another.
- **Related Concepts:** Host machine, Guest machine
- **Source:** Lecture 2 slides


### Secure Image
- **Definition:** Scan for vulnerabilities, use trusted sources.
- **Context/Example:** A company creates a container image using an updated operating system, removes unnecessary packages, and scans it for known vulnerabilities before deployment.
- **Related Concepts:** Hypervisor, Containers
- **Source:** Lecture 2 slides

### Monitoring & Logging
- **Definition:** Detect unusual activity, VM escapes, or resource abuse.
- **Context/Example:** An administrator monitors CPU and memory usage while reviewing system logs to identify repeated failed login attempts or suspicious container activity.
- **Related Concepts:** Containers
- **Source:** Lecture 2 slides











