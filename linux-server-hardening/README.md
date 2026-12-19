# Linux Server Hardening

## Project Overview
This project explores the process of securing an Ubuntu Server environment through basic Linux security configurations and defensive controls.

## Environment
- Operating System: Ubuntu Server 26.04.1 LTS
- Virtualisation: UTM
- Host Machine: MacBook Pro (Intel)
- RAM allocated: 2GB

## Security Implementations

### 1. System Updates
Updated the Ubuntu operating system using APT to install available software updates.

### 2. Firewall Configuration
Configured UFW (Uncomplicated Firewall).

- Default incoming traffic: Denied
- Default outgoing traffic: Allowed
- Firewall status: Active

### 3. SSH Protection
Installed and configured Fail2ban to monitor SSH authentication failures.

Configuration:
- Maximum failed attempts: 5
- Detection period: 10 minutes
- Ban duration: 10 minutes

## Verification
Used the following commands to verify the security configurations:

```bash
sudo ufw status verbose
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

## Learning Outcomes
- Gained experience using Linux terminal commands.
- Learned how to configure a basic firewall.
- Explored SSH security and authentication protection.
- Learned how Fail2ban helps protect against repeated failed login attempts.
- Practised verifying security configurations.

## Future Improvements
- Configure SSH key-based authentication.
- Review Linux user permissions.
- Explore system log monitoring.
- Investigate firewall rules in greater detail.

## Project Status
Initial hardening configuration completed. Further testing and improvements are ongoing.
