# SSH Key Authentication and Access Hardening

## Objective

Strengthen remote server access by implementing key-based authentication and disabling password-based SSH logins.

## Security controls implemented

- Generated an Ed25519 SSH key pair protected by a passphrase.
- Configured restricted SSH access through the UFW firewall.
- Verified the server's SSH host fingerprint.
- Installed the authorised public key using SSH.
- Rotated SSH credentials and revoked the previous public key.
- Disabled password-based authentication and direct root login.

## Hardened configuration

Configuration file:

`/etc/ssh/sshd_config.d/00-home-lab.conf`

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
```

## Security validation

| Security test | Result |
|---|---|
| SSH configuration syntax check | Passed |
| Key-based authentication | Successful |
| Access after key rotation | Successful |
| Previous key removal | Verified |
| Password-based authentication | Rejected |
| Direct root login configuration | Disabled |

## Security benefits

- Reduced exposure to password-based attacks.
- Restricted remote access.
- Improved credential management.
- Strengthened authentication controls.

## Conclusion

SSH key-based authentication was successfully implemented and tested. Password-based SSH access was rejected while authorised key-based access remained operational.
