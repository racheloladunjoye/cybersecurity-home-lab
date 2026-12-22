# Linux Server Hardening

## Project Overview

This project demonstrates the implementation and validation of security controls within a virtualised Ubuntu Server environment to reduce security risks and strengthen system access.

## Objectives

- Reduce the server's attack surface.
- Secure remote access and authentication.
- Implement network access controls.
- Develop practical Linux security administration skills.
- Document security configurations and validation results.

## Technologies Used

- Ubuntu Server
- UTM
- Linux CLI
- UFW
- Fail2ban
- OpenSSH
- Ed25519 SSH keys
- GitHub

## Security Controls Implemented

| Security Control | Status |
|---|---|
| System updates | Completed |
| Firewall configuration | Completed |
| Restricted SSH network access | Completed |
| Fail2ban configuration | Completed |
| Direct root SSH login disabled | Completed |
| SSH key-based authentication | Completed |
| SSH key rotation and revocation | Completed |
| Password-based SSH authentication disabled | Completed |
| Authentication security testing | Completed |
| Temporary shared directory removal | Completed |

## Security Validation

- Verified active firewall policies.
- Confirmed Fail2ban service and SSH jail status.
- Validated SSH configuration syntax.
- Successfully authenticated using an authorised SSH key.
- Verified access following SSH key rotation.
- Confirmed rejection of password-based SSH authentication.

## Evidence and Documentation

- [UFW Firewall Configuration](evidence/ufw-status.md)
- [Fail2ban Configuration](evidence/fail2ban-sshd-config.md)
- [Fail2ban Service Verification](evidence/fail2ban-status.md)
- [SSH Server Hardening](evidence/ssh-hardening.md)
- [SSH Key Authentication](evidence/ssh-key-authentication.md)

## Skills Developed

- Linux system administration
- Network security
- Access control
- Secure authentication
- Credential management
- Security configuration and validation
- Technical troubleshooting
- Technical documentation

## Limitations

This project represents an introductory security hardening exercise within a controlled home lab environment. It does not constitute a comprehensive security audit. Fail2ban configuration and service status were verified, but actual IP banning behaviour was not tested.

## Conclusion

Successfully implemented and validated multiple security controls to strengthen a virtual Linux server, reduce exposure to unauthorised access and establish a secure foundation for future cybersecurity projects.

**Project Status: Completed**
