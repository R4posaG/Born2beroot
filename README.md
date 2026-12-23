*This project has been created as part of the 42 curriculum by hjacinto.*

# Born2beroot

## Description

This project's objective is to introduce the world of system administration by implementing a **server** 
following a strict list of rules: no graphical interface, encrypted LVM partitions, an SSH service, 
a firewall, a strict password policy, a strong configuration for sudo, and an automated monitoring script. 

### Design Choices

- **Virtualization:** The virtual machine was set up using VirtualBox due to its broad cross-platform compatibility, extensive documentation, and native support for standard x86_64 architectures.

- **Operating System:** Debian was chosen over Rocky Linux because it is more beginner-friendly, features a straightforward package management system (APT), and benefits from a massive community with vast troubleshooting resources.

- **Partitioning & Security:** Disk partitioning was structured using LVM (Logical Volume Manager) with encrypted volumes (LUKS), keeping the layout clean by isolating only the `/home` partition from the root (`/`) and swap volumes. This protects user data from filling up the core system filesystem while allowing flexible volume resizing in the future.

- **Sudo Policy:** 3 attempts maximum, custom error message, TTY required, restricted `secure_path`, and input/output logs stored in `/var/log/sudo/`.

- **Mandatory Access Control:** To comply with Debian's native security ecosystem, AppArmor was enabled and configured. AppArmor runs at boot to confine individual programs to a limited set of resources using path-based security profiles, minimizing the attack surface if a service is compromised.

- **Firewall:** Because Debian was selected, the firewall was configured using UFW (Uncomplicated Firewall). It provides a clean, easy-to-manage interface over iptables to strictly enforce incoming and outgoing traffic rules (allowing only port 4242 for SSH).

- **Service & Access Hardening:** Remote access was secured via OpenSSH configured on custom port 4242 with root login explicitly disabled. Privilege escalation is strictly controlled through sudo with custom security policies, including strong password requirements, limited authentication attempts, and full I/O command logging.

- **Services:** `monitoring.sh` runs every 10 minutes via cron and broadcasts system information to all terminals with `wall`.

### System & Tools Comparisons

#### VirtualBox vs. UTM

| Feature | VirtualBox | UTM |
| :--- | :--- | :--- |
| **Platform Support** | Cross-platform (Windows, macOS, Linux) | macOS and iOS only |
| **Architecture Focus** | Native x86_64 virtualization (with experimental ARM support) | Built on QEMU; excels at Apple Silicon (ARM64) and cross-architecture emulation |
| **Ecosystem & Docs** | Mature enterprise/community standard with vast troubleshooting resources | Lightweight, modern macOS-native interface with smaller documentation pool |

#### Debian vs. Rocky Linux

| Feature | Debian | Rocky Linux |
| :--- | :--- | :--- |
| **Lineage** | Independent community-driven distribution | Downstream clone of Red Hat Enterprise Linux (RHEL) |
| **Package Manager** | `APT` / `dpkg` (`.deb` packages) | `DNF` / `RPM` (`.rpm` packages) |
| **Release Cycle** | Stable releases roughly every 2 years; conservative updates | Enterprise lifecycle (10 years of support per major release) |
| **Target Use Case** | General-purpose servers, desktops, and beginner-friendly administration | Enterprise production environments and RHEL-compatible infrastructure |

#### AppArmor vs. SELinux

| Feature | AppArmor | SELinux |
| :--- | :--- | :--- |
| **Default Distribution** | Debian, Ubuntu, SUSE | Rocky Linux, RHEL, Fedora |
| **Access Control Method** | **Path-based** (restricts programs based on file paths) | **Label-based** (attaches security contexts/labels to inodes, ports, and processes) |
| **Complexity** | Simpler syntax, easier to read and configure | Highly granular and strict, steeper learning curve |
| **File Movement Behavior** | Moving a restricted file to a new path can bypass its profile | Security labels move with the file, maintaining restrictions |

#### UFW vs. firewalld

| Feature | UFW (Uncomplicated Firewall) | firewalld |
| :--- | :--- | :--- |
| **Default Distribution** | Debian, Ubuntu | Rocky Linux, RHEL, Fedora |
| **Configuration Style** | Simple, declarative/abstracted CLI rules (`ufw allow 4242`) | Dynamic, zone-based management (e.g., `public`, `home`, `trusted` zones) |
| **Runtime Changes** | Reloads rule sets when modified | Applies changes dynamically at runtime without dropping active connections |
| **Backend** | `iptables` / `nftables` | `nftables` (formerly `iptables`) |


## Instructions

### Prerequisites

- [Oracle VM VirtualBox](https://www.virtualbox.org/) installed on the host machine.
- The latest stable Debian ISO image.


### Setup & Execution

 1. **Launch the Virtual Machine:** Open VirtualBox, select the `Born2beroot` VM, and click Start.
 2. **Connect via SSH:** From the host terminal, connect to the server on port `4242`  
(ensure VirtualBox port forwarding maps host port `4242` to guest port `4242`):
```bash
   ssh <username>@localhost -p 4242
```
 3. **Verify System Configuration:**
    - Check the OS in use: `uname --kernel-version`
    - Check hostname: `hostname`
    - Check user and group: `getent group sudo user42`
    - Check that sudo is installed: `which sudo`
    - Check sudo rules: `/etc/sudoers.d/sudo_config`
    - Check password min and max days: `/etc/login.defs`
    - Check the PAM configuration file: `/etc/pam.d/common-password`
    - Check active firewall rules: `sudo service ufw status`
    - Verify SSH service status: `sudo service ssh status`
    - Check SSH configs: `/etc/ssh/sshd_config`
    - Inspect LVM partitions and mount points: `lsblk`
    - Check cron job for the monitoring script: `sudo crontab -e`
    - Manually run the monitoring script: `bash /usr/local/bin/monitoring.sh`

## Resources

[Born2BeRoot Guide](https://noreply.gitbook.io/born2beroot)  
[Hypervisor](https://www.vmware.com/topics/hypervisor) 
[VM](https://www.vmware.com/topics/virtual-machine) 
[Server](https://www.techtarget.com/news/server/871827/)  
[LVM](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/overview-of-logical-volume-management_configuring-and-managing-logical-volumes) 
[Mount-point](https://www.techtarget.com/news/mount-point/871741/) 
[Swap](https://www.geeksforgeeks.org/operating-systems/swap-space-in-operating-system/)  
[AppArmor](https://apparmor.net/) 
[SELinux](https://www.geeksforgeeks.org/linux-unix/what-is-selinux/) 
[Sudo](https://www.sudo.ws/) 
[Sudoers](https://www.sudo.ws/docs/man/sudoers.man/)  
[UFW](https://wiki.ubuntu.com/UFW) 
[firewalld](https://firewalld.org/) 
[iptables](https://www.geeksforgeeks.org/linux-unix/iptables-command-in-linux-with-examples/) 
[nftables](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/getting-started-with-nftables_configuring-and-managing-networking)  
[SSH](https://www.ssh.com/academy/ssh) 
[OpenSSH](https://www.ssh.com/academy/ssh/openssh) 
[TCP](https://www.geeksforgeeks.org/computer-networks/what-is-transmission-control-protocol-tcp/) 
[UDP](https://www.fortinet.com/resources/cyberglossary/user-datagram-protocol-udp)  
[Cron/Crontab](https://www.w3schools.com/bash/bash_cron.php) 
[Bash](https://www.w3schools.com/bash/)  


### AI Usage

AI tools were used during this project to assist with structuring and proofreading this `README.md`  
documentation, as well as clarifying Linux system administration concepts.
