*This project has been created as part of the 42 curriculum by hjacinto.*

# Born2beroot

## Description

This project's objective is to introduce the world of virtualization by implementing our first  
Virtual Machine using **VirtualBox**. For this I chose to implement a **Debian** server following a  
strict list of rules: no graphical interface, encrypted LVM partitions, an SSH service, a UFW  
firewall, a strict password policy, a strong configuration for sudo, and an monitoring script.  

## Design Choices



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
