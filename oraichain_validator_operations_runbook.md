# Oraichain Validator Operations Runbook

This runbook is intended to help Oraichain validators operate their infrastructure more reliably by providing a practical checklist for monitoring, upgrades, maintenance, and incident response.

> This guide is an operational reference. Always verify commands, service names, file paths, and chain-specific values against your server environment before making changes.

---

## Overview

Running a validator is more than keeping a node online. Reliable operations usually include:

- monitoring validator and node health
- checking sync status
- watching for missed blocks
- preparing for chain upgrades
- backing up critical files securely
- performing safe migration and maintenance
- responding quickly to incidents

This document collects those tasks into a single workflow-oriented guide.

---

## Recommended Directory and Service Assumptions

This runbook assumes the validator node runs as a systemd service and that the node home directory is similar to:

```bash
~/.oraid
```

Example service name:

```bash
oraid
```

If your environment differs, replace commands accordingly.

---

## Daily Validator Health Checklist

Use this checklist at least once per day.

### 1. Confirm the node process is running

```bash
sudo systemctl status oraid
```

If the service is not running:

```bash
sudo journalctl -u oraid -n 100 --no-pager
```

Review the recent logs for startup errors, missing files, or crash loops.

---

### 2. Confirm the node is synced

Example local status check:

```bash
curl -s localhost:26657/status | jq '.result.sync_info'
```

What to verify:

- the node is not catching up
- latest block height is increasing
- the validator is present and signing

If your node is still catching up, verify peers, persistent peers, seeds, and system resources.

---

### 3. Check validator signing status

Look for signs that your validator is:

- bonded
- not jailed
- not missing excessive blocks
- voting consistently

Check logs for missed blocks or consensus warnings:

```bash
sudo journalctl -u oraid -n 200 --no-pager | grep -Ei "missed|jailed|error|panic|consensus"
```

Query bonded status and signing info directly:

```bash
oraid query staking validator <your-valoper-address>
oraid query slashing signing-info $(oraid tendermint show-validator)
```

---

### 4. Check disk, memory, and CPU pressure

```bash
df -h
free -h
top
```

Watch for:

- disk nearing full
- swap pressure
- CPU saturation
- abnormal memory growth

Low disk space is a common avoidable outage cause.

---

### 5. Confirm alerting is active

Make sure your monitoring and alerting stack is functioning:

- Tenderduty or equivalent is running
- alert webhooks are valid
- notification channels are reachable
- no recent alert delivery failures

---

## Monitoring Best Practices

A validator should be monitored from both the inside and the outside.

### What to monitor

- node process availability
- RPC health
- sync status
- latest block height
- validator signing participation
- missed blocks
- peer count
- disk usage
- memory usage
- CPU usage
- alert delivery success

### Good alert conditions

Set alerts for situations like:

- node service stopped
- node stuck at one block height for too long
- node falls behind network height
- validator begins missing blocks
- validator is jailed
- disk usage exceeds threshold
- memory usage becomes abnormal
- RPC stops responding

---

## Pre-Upgrade Checklist

Before any software or chain upgrade, complete this checklist.

### 1. Read the upgrade announcement fully

Document:

- target version
- upgrade height
- required binaries
- dependencies
- any config changes
- whether Cosmovisor is supported
- rollback expectations

### 2. Confirm backups exist

Back up critical files before changing anything.

Important files commonly include:

```bash
config/config.toml
config/app.toml
config/client.toml
config/genesis.json
data/priv_validator_state.json
config/priv_validator_key.json
config/node_key.json
```

Example backup command:

```bash
BACKUP_DIR=~/validator-backups/$(date +%F)
mkdir -p "$BACKUP_DIR"
cp -r ~/.oraid/config "$BACKUP_DIR"/
cp ~/.oraid/data/priv_validator_state.json "$BACKUP_DIR"/
```

> Store validator key material securely and never place it in public repositories, shared screenshots, or unsecured storage.

### 3. Verify available disk space

```bash
df -h
```

Make sure there is enough room for logs, binaries, backups, and any rollback artifacts.

### 4. Stage the new binary

If using a manual binary replacement workflow, download and verify the new binary before the upgrade height.

If using Cosmovisor, make sure:

- the upgrade directory is correct
- the binary is executable
- file ownership and permissions are correct

### 5. Test restart behavior

Before the actual upgrade window, verify the service can restart cleanly:

```bash
sudo systemctl restart oraid
sudo systemctl status oraid
```

---

## Example Upgrade Run Procedure

### Manual upgrade workflow

1. Stop the service at the required time.
2. Confirm the process is fully stopped.
3. Replace the binary with the approved version.
4. Verify permissions.
5. Start the service.
6. Monitor logs and sync state.

Example:

```bash
sudo systemctl stop oraid
sudo cp ./new-oraid-binary /usr/local/bin/oraid
sudo chmod +x /usr/local/bin/oraid
sudo systemctl start oraid
sudo journalctl -u oraid -f
```

### Post-upgrade checks

Immediately verify:

- service is running
- node resumes block processing
- no database or genesis errors
- validator continues signing
- block height is progressing

---

## Safe Maintenance Checklist

When performing regular maintenance:

- announce a maintenance window for your team if relevant
- verify backups exist
- record current block height
- review recent logs
- stop services gracefully when needed
- avoid making multiple untested changes at once
- restart and validate health before ending maintenance

Good practice:

- change one thing at a time
- record every change
- keep rollback notes

---

## Node Migration Checklist

When moving a validator to a new server:

### Preparation

- build and patch the new server fully
- install dependencies
- copy required configuration files securely
- sync the new node as needed
- verify RPC, P2P, and service configuration
- test observability and alerting on the new host

### Critical safety rule

> ⚠️ **DANGER:** Never run the same validator signing key on two active validator nodes at the same time. Doing so creates double-signing risk and can lead to severe slashing penalties.

### Migration flow

1. Prepare the new node fully.
2. Stop the old validator node.
3. Confirm the old process is no longer signing.
4. Move validator key material securely if required.
5. Start the new node.
6. Watch logs closely for signing behavior.
7. Confirm the validator is signing normally.
8. Keep the old node offline until you are certain the migration is complete.

### After migration

- confirm block signing has resumed
- verify monitoring targets now point to the new host
- archive old logs and configs
- document the migration date and server details

---

## Backup Guidance

Backups should protect configuration and state without exposing secrets.

### Important items to protect

- validator key
- node key
- config files
- state file
- upgrade notes
- service definitions
- firewall and infrastructure notes

### Good backup practices

- encrypt backups containing validator keys
- keep multiple copies in separate secure locations
- test restore procedures periodically
- never store validator secrets in plaintext in GitHub repos

---

## Incident Response Playbook

### Scenario: node process stopped

Check service status and logs:

```bash
sudo systemctl status oraid
sudo journalctl -u oraid -n 200 --no-pager
```

Actions:

- identify the error
- restore missing dependencies or files
- fix permissions if needed
- restart the service
- confirm block height moves again

---

### Scenario: node is falling behind

Check sync and connectivity:

```bash
curl -s localhost:26657/status
```

Review:

- peer count
- network connectivity
- disk latency
- CPU pressure
- memory pressure
- recent chain halt or upgrade announcements

Actions:

- verify P2P settings
- restart only if logs justify it
- compare local height with a known healthy peer
- consider state sync or snapshot recovery if severely behind and appropriate for your setup

---

### Scenario: validator missed blocks

Investigate:

- CPU spikes
- disk IO delays
- memory exhaustion
- clock skew
- unstable networking
- service restarts during signing windows

Useful checks:

```bash
timedatectl
df -h
free -h
top
sudo journalctl -u oraid -n 300 --no-pager
```

Actions:

- stabilize the host
- reduce resource contention
- correct time synchronization issues
- monitor signing recovery

---

### Scenario: validator jailed

Actions:

1. determine the cause
2. confirm node stability before doing anything else
3. review chain-specific unjail requirements
4. only unjail after you are confident the issue is fixed
5. monitor closely after recovery

Track the root cause in your incident notes.

---

## Logging Tips

Useful commands:

```bash
sudo journalctl -u oraid -f
sudo journalctl -u oraid -n 500 --no-pager
sudo journalctl -u oraid --since "1 hour ago"
```

Look for recurring patterns such as:

- consensus timeouts
- database errors
- peer disconnect loops
- signature issues
- panics
- out-of-memory conditions

---

## Change Management Notes

A simple change log helps reduce repeat mistakes.

For each change, record:

- date and time
- server name
- current block height
- reason for the change
- exact command or file edited
- whether rollback steps were documented
- outcome after restart

Example template:

```md
### Change Record

- Date:
- Host:
- Current height:
- Change made:
- Reason:
- Commands used:
- Validation performed:
- Result:
- Rollback required:
```

---

## Suggested Operational Cadence

### Daily

- confirm service health
- confirm sync status
- review alerts
- review disk usage

### Weekly

- review logs in more depth
- validate backups
- apply security updates as appropriate
- confirm monitoring destinations are working

### Monthly

- review validator performance
- audit firewall and access controls
- test restore procedures for critical files
- review upgrade readiness

---

## Security Reminders

- never expose validator key files
- avoid password authentication where possible
- use SSH hardening
- restrict firewall rules
- separate validator and sentry roles if your architecture supports it
- keep the server patched
- document access and rotate credentials where appropriate

---

## Contributing Improvements

This runbook should evolve over time. Useful additions may include:

- sample Tenderduty configuration
- sample Cosmovisor layouts
- sentry architecture examples
- upgrade-specific checklists
- alert webhook examples
- validator troubleshooting patterns from real incidents

If you have operational improvements, please open a pull request with tested notes and clearly described assumptions.

---

## Disclaimer

This document is a practical operations guide and does not replace official chain upgrade announcements, validator policies, or release-specific instructions. Always verify chain-specific requirements before making changes to production validator infrastructure.
