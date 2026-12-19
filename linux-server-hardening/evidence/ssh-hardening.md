# SSH Server Hardening Evidence

## Objective

Improve SSH security by preventing direct root account login.

## Configuration change

Configuration file:

`/etc/ssh/sshd_config`

Setting applied:

`PermitRootLogin no`

## Verification

Syntax check:

`sudo sshd -t`

Result: No errors were reported.

Effective configuration check:

`sudo sshd -T | grep '^permitrootlogin'`

Result:

`permitrootlogin no`

## Security benefit

Disabling direct root SSH login reduces the risk of attackers attempting to access the server through the root account.

Administrators should use their individual accounts and `sudo` when elevated privileges are required.

## Status

Configuration updated and syntax-checked successfully.
