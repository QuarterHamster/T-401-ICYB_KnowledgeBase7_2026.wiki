|Path|Description|
|----|-----------|
|https://www.geeksforgeeks.org/operating-systems/virtual-machines-in-operating-system/| A good read to get the feel of how virtual machines and hypervisors work|
|https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/virtualization-vulnerabilities-sy0-701/| A good read on virtualization vulnerabilities that explains them well (also has a youtube video)|
|https://www.atlassian.com/microservices/cloud-computing/containers-vs-vms| The difference between containers and virtual machines and their pros and cons|
|https://www.virtualbox.org/manual/| VirtualBox User Manual: installing VirtualBox, creating VMs, snapshots and VBoxManage (Lecture 2 reading)|
|https://www.virtualbox.org/manual/topics/storage.html| VirtualBox manual on virtual storage and disk image formats such as VDI, VMDK and VHD (Lecture 2 reading)|
|https://www.qemu.org/docs/master/tools/qemu-img.html| qemu-img documentation: creating, inspecting and converting disk images (Lecture 2 reading)|
|https://www.redhat.com/en/topics/virtualization/what-is-virtualization| Red Hat – What is virtualization? A short introduction to hypervisors and virtual machines (Lecture 2 reading)|

---

### Further Research / Study Notes
- **Question / Prompt:** Side channels and shared hardware (N02).
- **Key Takeaway:** Virtual machines on one host share CPU caches, branch predictors and memory. A malicious guest can time these shared parts to leak data from another guest or the host, as Spectre and Meltdown showed in 2018. Mitigations: microcode and OS patches, disabling hyper-threading, and not sharing CPU cores between tenants. Source: [Meltdown and Spectre](https://meltdownattack.com/).

- **Question / Prompt:** Can you trust a container image? (N02)
- **Key Takeaway:** Only as far as you trust who built it and what is inside. An image can carry outdated packages, leaked secrets or malware. Use official or verified publishers, pin images by digest, scan them for known vulnerabilities, and verify signatures before running them. Sources: [Docker Content Trust](https://docs.docker.com/engine/security/trust/), [Sigstore](https://docs.sigstore.dev/).
