## Virtual machine
a software-based computer that runs inside a physical computer and acts just like a separate machine. Some software that runs a virtual machine is VMware and Oracle virtualbox

## Disk image
a single file that stores an exact copy of a storage device or partition. 

## Snapshots
Captures the state of a virtual machine's state and data at a point-in-time, like a checkpoint.

## Tools
| Command / Tool | Purpose | Basic Syntax / Usage Example | Flags / Options | Operating System(s) | Documentation |
|---|---|---|---|---|---|
| <a name="vboxmanage"></a>**VBoxManage** | Command-line control of VirtualBox: list, start and snapshot virtual machines. | `VBoxManage list vms` | `startvm "name" --type headless` starts a VM without a window; `snapshot "name" take "snap"` takes a snapshot. | Windows, macOS, Linux | [VirtualBox User Manual](https://www.virtualbox.org/manual/) |
| <a name="qemu-img"></a>**qemu-img** | Creates, inspects and converts virtual disk images. | `qemu-img info disk.vdi` | `convert -f vdi -O qcow2 in.vdi out.qcow2` converts formats; `create -f qcow2 disk.qcow2 20G` makes a new disk. | Linux, macOS, Windows | [qemu-img documentation](https://www.qemu.org/docs/master/tools/qemu-img.html) |
