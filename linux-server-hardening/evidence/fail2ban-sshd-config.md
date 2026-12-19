# Fail2ban SSH Configuration Evidence

## Configuration file

Location: `/etc/fail2ban/jail.d/sshd.local`

```ini
[sshd]
enabled = true
port = ssh
maxretry = 5
findtime = 10m
bantime = 10m
```

## Explanation

- `enabled = true`: Enables the SSH protection jail.
- `port = ssh`: Applies the jail to SSH traffic.
- `maxretry = 5`: Sets five failed attempts as the threshold.
- `findtime = 10m`: Counts failures within a ten-minute window.
- `bantime = 10m`: Sets the ban duration to ten minutes.

## Verification

The configuration was checked using:

```bash
sudo fail2ban-client status sshd
```

The SSH jail was reported as active.
