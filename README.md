*This project has been created as part of the 42 curriculum by hjacinto.*

# Born2beroot

## Description

This project's objective is to introduce the world of system administration by implementing a **server** 
following a strict list of rules: no graphical interface, encrypted LVM partitions, an SSH service, 
a firewall, a strict password policy, a strong configuration for sudo, and an automated monitoring script. 

## Design Choices

- **Virtualization (VirtualBox vs. UTM):** The virtual machine was set up using VirtualBox over UTM due to its broad cross-platform compatibility, extensive documentation, and native support for standard x86_64 architectures across Linux, Windows, and Intel-based Macs.

- **Operating System (Debian vs. Rocky Linux):** Debian was chosen over Rocky Linux because it is more beginner-friendly, features a straightforward package management system (APT), and benefits from a massive community with vast troubleshooting resources.

- **Firewall (UFW):** Because Debian was selected, the firewall was configured using UFW (Uncomplicated Firewall) instead of firewalld. UFW provides a clean, easy-to-manage interface over iptables to strictly enforce incoming and outgoing traffic rules (allowing only port 4242 for SSH).

- **Mandatory Access Control (AppArmor):** To comply with Debian's native security ecosystem, AppArmor was enabled and configured instead of SELinux. AppArmor runs at boot to confine individual programs to a limited set of resources using path-based security profiles, minimizing the attack surface if a service is compromised.

- **Partitioning & Security (LVM):** Disk partitioning was structured using LVM (Logical Volume Manager) with encrypted volumes (LUKS), keeping the layout clean by isolating only the `/home` partition from the root (`/`) and swap volumes. This protects user data from filling up the core system filesystem while allowing flexible volume resizing in the future.

- **Service & Access Hardening (SSH & Sudo):** Remote access was secured via OpenSSH configured on custom port 4242 with root login explicitly disabled. Privilege escalation is strictly controlled through sudo with custom security policies, including strong password requirements, limited authentication attempts, and full I/O command logging.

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
    - Check sudo rules: `nano /etc/sudoers.d/sudo_config`
    - Check active firewall rules: `sudo service ufw status` and `sudo ufw status numbered`
    - Verify SSH service status: `sudo service ssh status`
    - Inspect LVM partitions and mount points: `lsblk`
    - Check cron job for the monitoring script: `sudo crontab -u root -e`
    - Manually run the monitoring script: `sudo /usr/local/bin/monitoring.sh`

## Resources

[Born2BeRoot Guide](https://noreply.gitbook.io/born2beroot)

### AI Usage

AI tools were used during this project to assist with structuring and proofreading this `README.md`  
documentation, as well as clarifying Linux system administration concepts.
