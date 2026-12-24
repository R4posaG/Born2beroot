*This project has been created as part of the 42 curriculum by hjacinto.*

# Born2beroot

## Description

This project's objective is to introduce the world of system administration by implementing a **server** 
following a strict list of rules: no graphical interface, encrypted LVM partitions, an SSH service, 
a firewall, a strict password policy, a strong configuration for sudo, and an automated monitoring script. 

## Design Choices

#### **Virtualization**  
The virtual machine was set up using **VirtualBox** due to its broad cross-platform compatibility, extensive documentation, and native support for standard x86_64 architectures.

#### **Operating System**
**Debian** was chosen over Rocky Linux because it is more beginner-friendly, features a straightforward package management system (APT), and benefits from a massive community with vast troubleshooting resources.

#### **Partitioning**
Disk partitioning was structured using LVM (Logical Volume Manager) with encrypted volumes (LUKS), keeping the layout clean by isolating only the `/home` partition from the root (`/`) and swap volumes. This protects the core system from running out of space because of user data while allowing flexible volume resizing in the future.

#### **Sudo Policy**
Privilege escalation is strictly controlled through sudo with custom security policies configured in `/etc/sudoers.d/sudo_config`: 3 attempts maximum, custom error message, TTY required, restricted `secure_path`, and input/output logs stored in `/var/log/sudo/`.

#### **Mandatory Access Control**
To comply with Debian's native security ecosystem, **AppArmor** was enabled and configured. AppArmor runs at boot to confine individual programs to a limited set of resources using path-based security profiles, minimizing the attack surface if a service is compromised.

#### **Firewall**
Because Debian was selected, the firewall was configured using **UFW** (Uncomplicated Firewall). It provides a clean, easy-to-manage interface over iptables to strictly enforce incoming and outgoing traffic rules (allowing only port 4242 for SSH).

#### **Services**
- Remote access was secured via OpenSSH configured on custom port 4242 with root login explicitly disabled (`PermitRootLogin no`).  
  
- A script `/usr/local/bin/monitoring.sh` runs every 10 minutes via **cron** and broadcasts system information (architecture, CPUs, memory, disk, CPU load, last boot, LVM, TCP connections, users, network and sudo commands) to all terminals with `wall`.

## System & Tools Comparisons

#### VirtualBox vs. UTM

| Feature | VirtualBox | UTM |
| :--- | :--- | :--- |
| **Platform Support** | Cross-platform (Windows, macOS, Linux) | macOS and iOS only |
| **Architecture Focus** | Native x86_64 virtualization (with ARM support) | Built on QEMU; excels at Apple Silicon (ARM64) and cross-architecture emulation |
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

#### APT vs. aptitude
 
| Feature | apt | aptitude |
| :--- | :--- | :--- |
| **Interface** | Command line only, simple and direct | Command line plus an interactive text-based interface |
| **Dependency Resolution** | Straightforward; fails on conflicts | More elaborate; proposes solutions to resolve conflicts |

## Instructions

### Prerequisites

- [Oracle VM VirtualBox](https://www.virtualbox.org/) installed on the host machine.
- The latest stable Debian ISO image.

### Installation
1. Create a new VM and boot it from the Debian ISO.
2. Add a port-forwarding rule: host port `4242` → guest port `4242`.
3. Follow the non-graphical installer. Partition the disk with `Guided - use entire disk and set up encrypted LVM`, or manually.
4. Do not install any desktop environment.
5. Install the GRUP boot loader and finish installation.

### Setup

Log in as root (`su`) and configure the system:

1. **Packages:**
   ```bash
   apt update && apt install sudo ufw libpam-pwquality openssh-server
   ```
2. **Users and groups:**
   ```bash
   adduser <login>
   groupadd user42
   adduser <username> sudo
   adduser <username> user42  
   ```
3. **SSH:**  
   in `/etc/ssh/sshd_config` set `Port 4242` and `PermitRootLogin no`, then run `systemctl restart ssh`.
4. **Firewall:**  
   `ufw allow 4242` followed by `ufw enable`.
5. **Password expiry:**  
   in `/etc/login.defs` set `PASS_MAX_DAYS 30`, `PASS_MIN_DAYS 2` and `PASS_WARN_AGE 7`.
   For existing users: `chage -M 30 -m 2 -W 7 <username>`.
6. **Password complexity:**  
   in `/etc/pam.d/common-password`, add to the `pam_pwquality.so` line:
   ```
   retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
   ```
8. **Sudo:**  
   create the log folder `/var/log/sudo` and edit `/etc/sudoers.d/sudo_config` to set:
     ```
     Defaults  passwd_tries=3
     Defaults  badpass_message="Mensaje de error personalizado"
     Defaults  logfile="/var/log/sudo/sudo_config"
     Defaults  log_input, log_output
     Defaults  iolog_dir="/var/log/sudo"
     Defaults  requiretty
     Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
     ```
9. **Monitoring:**  
   configure `/usr/local/bin/monitoring.sh` and make it executable, run `sudo crontab -e` and add
   `*/10 * * * * /usr/local/bin/monitoring.sh` to it.


### Execution

 1. Launch the Virtual Machine and enter the disk-encryption passphrase.
 2. Log in with your user
 3. From the host terminal, connect through SSH 
(port forwarding must map host `4242` to guest `4242`):
```bash
   ssh <username>@localhost -p 4242
```

### Verification

  - OS in use: `uname --kernel-version`
  - Hostname: `hostname`
  - User and groups: `getent group sudo user42`
  - Sudo installed: `which sudo`
  - Sudo rules: `/etc/sudoers.d/sudo_config`
  - Sudo logs: `/var/log/sudo/`  
  - Password min and max days: `/etc/login.defs`
  - Password complexity (PAM): `/etc/pam.d/common-password`
  - UFW status and rules: `sudo service ufw status`
  - SSH service status: `sudo service ssh status`
  - SSH server config: `/etc/ssh/sshd_config`
  - AppArmor status: `sudo aa-status`
  - Partitions and mount points: `lsblk`
  - Cron job for the monitoring script: `sudo crontab -e`
  - Monitoring script: `/usr/local/bin/monitoring.sh`

## Resources

### References
- [Born2BeRoot Guide](https://noreply.gitbook.io/born2beroot)  
- [Virtual Machine](https://www.vmware.com/topics/virtual-machine)  
- [Hypervisor](https://www.vmware.com/topics/hypervisor)  
- [Server](https://www.techtarget.com/news/server/871827/)   
- [LVM](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/overview-of-logical-volume-management_configuring-and-managing-logical-volumes)  
- [Mount point](https://www.techtarget.com/news/mount-point/871741/)  
- [Swap](https://www.geeksforgeeks.org/operating-systems/swap-space-in-operating-system/)  
- [AppArmor](https://apparmor.net/)  
- [SELinux](https://www.geeksforgeeks.org/linux-unix/what-is-selinux/)  
- [Sudo](https://www.sudo.ws/) and 
[Sudoers](https://www.sudo.ws/docs/man/sudoers.man/)  
- [UFW](https://wiki.ubuntu.com/UFW)  
- [firewalld](https://firewalld.org/)  
- [iptables](https://www.geeksforgeeks.org/linux-unix/iptables-command-in-linux-with-examples/) 
- [nftables](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/getting-started-with-nftables_configuring-and-managing-networking)  
- [SSH](https://www.ssh.com/academy/ssh) and 
[OpenSSH](https://www.ssh.com/academy/ssh/openssh) 
- [TCP](https://www.geeksforgeeks.org/computer-networks/what-is-transmission-control-protocol-tcp/) 
- [UDP](https://www.fortinet.com/resources/cyberglossary/user-datagram-protocol-udp)    
- [Cron/Crontab](https://www.w3schools.com/bash/bash_cron.php)  
- [Bash](https://www.w3schools.com/bash/)  


### AI Usage

AI tools were used during this project to assist with structuring and proofreading this `README.md`  
documentation, as well as clarifying Linux system administration concepts.
