*This Project has been created as part of the 42 curriculum by jcronin* 
## Description
The goal of this project is to set up a virtual machine for a linux server. 
The server must host several services securely. This exercise teaches methods to install, administrate, and secure a linux machine such as:
- Setting up a virtual machine.
- Installing a linux OS to a disk.
- Setting up partitions, FDE (full disk encryption), and logical volumes.
- Modifying configurations of security vulnerable programs such as sudo and ssh.
- Managing user accounts and groups and enforcing secure policies such as password requirements.
- Setting up a firewall to restrict in- and outbound network connections.

## Instructions
The virtual machine can be started with the 'qemu-system-x86_64' command. 
Here follow explainations for flags:
#### Select the disk file
```
-drive file=disk.qcow2 
```
Optionally, the format can be specified with format=... 
I use qcow2 (Qemu Copy On Write 2) because it is space-effecient, and doesn't require preallocation of the whole disk file.

#### Select ISO file (only before install to disk)
```
-cdrom debian-13.2.0-amd64-netinst.iso
```
Specifies the ISO file to be virtually attached as cdrom. This is required to boot into the installer.
#### Resources to be allocated
```
-smp 12 -m 6G
```
-smp specifies the amount of threads to be used for the virtual machine. In the virtual machine 'nproc' will show the same amount you specify here.
-m specifies the amount of memory used. I use 6G here. Omitting this flag or specifying too little memory can cause issues, or make the VM not boot at all.
#### Kernel Virtual Machine support (optional)
```
-enable-kvm
```
On systems that support and permit KVM usage (user must be a part of the 'kvm' group), this option can make the virtual machine more responsive and use less resources.
#### Network and port-forwarding setup
```
-net nic -net user,hostfwd=tcp::4242-:4242,hostfwd=tcp::3000-:80,hostfwd=tcp::25565-:25565
```
This server exposes 3 services:
4242: SSH
3000 (80 to access from host): wordpress server
25565: minecraft server
#### Full command example
```
-smp 4 -m 2G -enable-kvm -net nic -net user,hostfwd=tcp::4242-:4242,hostfwd=tcp::3000-:80 hostfwd=tcp::25565-:25565
```

## Resources
For resources, I primarily used man pages to find the right flags for some commands, and search engines for more general information (e.g, what commands are required for LVM management).
## Project description
This project requires certain choices to be made. Here follow the reasons for the choices I made:
#### Debian vs Rocky linux
I chose debian because it is stable, mature, predictable, and has a large amount of users. It is very well documented, and issues are easy to solve. It's also very easy to install, and it's use of systemd makes it simple to manage services and create my own (as I did for the bonus). 
#### Apparmor vs SELinux
I chose apparmor because it's preinstalled and enabled on debian. It required no additional configuration or installation. It is also in general simpler than SELinux, which fits the requirements of this project well. However, If this project were to expand and require more complex and specific policies, I would consider a migration to SELinux because it is more feature-rich.
#### UFW vs firewalld
I chose UFW (Uncomplicated FireWall) because, as the name suggests, it's uncomplicated. This server only really requires a firewall that says "block all traffic except the ports I need" which is very easy to do with UFW. It doesn't require configuration files and has a very natural syntax (like: 'ufw allow 123').
#### Emulation software
I chose to use a qcow2 disk format and my own scripts that use QEMU for starting my vm because I'm used to do it that way and it's easier to see the entire configuration of my vm in a single command or script rather than fiddling around in settings. Still, a qcow2 file can be used by virtualbox, so it is allowed. Furthermore, UTM is basically a wrapper around qemu, so it's effectively the same.
#### Additional service as a part of the bonus
I chose to set up a minecraft server, because it's fun. There are several ways to start or stop it, but the recommended way is to use the systemd service that has been made in /etc/local.d/minecraft. 
The server files are located in /srv/minecraft, owned by the 'minecraft' user and group. 
Systemd starts the service in the background, which makes the server console inaccessible. To solve this, I've enabled 'rcon' (remote control) in the server configuration. The console can be accessed by running a 'rcon client', located in /srv/minecraft/mcrcon. It has execute permissions for all users. A  password is optional (set in the 'server.properties' config file), and has temporarily been set to 'password'.
