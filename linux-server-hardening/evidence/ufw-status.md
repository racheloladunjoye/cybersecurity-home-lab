# UFW Firewall Configuration Evidence

## Firewall status

The UFW firewall is active.

## Configuration

- Logging: On (low)
- Default incoming traffic: Denied
- Default outgoing traffic: Allowed
- Routed traffic: Disabled

## Explanation

UFW (Uncomplicated Firewall) manages network traffic entering and leaving the server.

The firewall was configured to:
- Block incoming connections by default.
- Allow outgoing connections.
- Keep firewall logging enabled.

## Verification

Command used:

`sudo ufw status verbose`

The output confirmed that the firewall was active and the intended default policies were applied.
