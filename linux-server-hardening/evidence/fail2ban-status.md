# Fail2ban Service Verification

## Purpose

Fail2ban helps protect the server against repeated failed authentication attempts by monitoring logs and applying temporary IP bans.

## Service verification

Command used:

`sudo systemctl status fail2ban`

Result:

The Fail2ban service was confirmed as active (running).

## SSH jail verification

Command used:

`sudo fail2ban-client status sshd`

Result:

The SSH jail was confirmed as active.

The status command displayed:
- Current failed attempts
- Total failed attempts
- Currently banned IP addresses
- Total banned IP addresses

## Conclusion

Fail2ban was successfully installed, configured and verified.

The SSH jail is active. No claim is made that an actual IP ban has been tested.
