# Migrating from an Intel Mac to Apple Silicon (AArch64)

## Overview

This document summarizes a pragmatic migration approach from an Intel-based Mac to an Apple Silicon (AArch64) Mac.

The primary goals are:

- Preserve user data and settings.
- Minimize migration downtime.
- Avoid bringing unnecessary Intel-era baggage forward.
- Rebuild the new machine cleanly where practical.
- Re-establish backups and encryption before regular use.

## Pre-Migration Preparation

### Verify Backups

Before starting the migration:

- Perform a fresh Time Machine backup.
- Verify that the Time Machine backup completes successfully.
- If possible, keep at least one additional backup copy on a separate disk.
- copy your password manager and critical files on an external encrypted thumb-drive

Time Machine can be used for either:

- Full Migration Assistant restore.
- Selective restoration of files and user data.

### Record Critical Credentials

Before beginning the migration, ensure the following information is available outside the old machine:

- Apple ID credentials.
- Recovery methods associated with the Apple ID.
- Wi-Fi passwords.
- VPN credentials.
- Password manager recovery information.
- Disk encryption recovery keys where applicable.

Do not assume the old machine will remain available during the migration.

### Create an Application Inventory

Prepare a list of currently installed applications.

Examples:

- Productivity applications.
- Development tools.
- Communication software.
- Virtualization software.
- Media software.
- Security tools.

This inventory becomes the post-migration checklist.

### Inventory Homebrew and MacPorts

If Homebrew is used:

```bash
brew bundle dump --force
```

If MacPorts is used:

```bash
port installed > macports-installed.txt
```

If you have a mix of both, decide what you will use. I decided to stick with brew.

Create an inventory before migration even if you do not intend to restore everything.

This helps identify:

- Applications that must be reinstalled.
- Intel-only tools.
- Obsolete packages.
- Software no longer actively used.

### Reduce Legacy Tooling

Where practical, clean up before migration.

Recommended actions:

- Remove unused Homebrew packages.
- Remove unused MacPorts ports.
- Remove abandoned software.
- Remove duplicate applications.

A smaller application set simplifies the migration considerably.

## Migration

### Use a Simple Temporary Password

During initial setup and migration:

- Use a simple temporary account password.
- Avoid special characters if the keyboard layout is not yet configured.
- Avoid relying on password manager integrations until migration is complete.

This is particularly useful when:

- Migrating to a machine with an unfamiliar keyboard layout.
- Repeatedly entering passwords during setup.
- Troubleshooting early migration issues.

The temporary password can be changed later.

### Run Migration Assistant

Use Migration Assistant and the most recent Time Machine backup.

Restore:

- User accounts.
- Documents.
- Pictures.
- General application data.
- Preferences where appropriate.

Avoid treating Migration Assistant as a requirement to preserve every installed package.

The objective is data migration, not necessarily software migration.

## Post-Migration Cleanup

### Reinstall Applications Deliberately

Treat the new Apple Silicon machine as a fresh platform.

Reinstall required applications from current sources.

Prefer:

- Native Apple Silicon builds.
- Current vendor installers.
- Current App Store versions.

Avoid blindly restoring Intel-specific tooling.

### Rebuild Homebrew Environment

Review the previously exported Brewfile.

Install only packages that are still required.

Example:

```bash
brew bundle install
```

Expect some package selections to change after migration.

### Rebuild MacPorts Environment

Review:

```bash
macports-installed.txt
```

Install only the ports still needed.

Avoid restoring development tools merely because they existed on the Intel machine.

## System Hardening

### Change the Temporary Password

After the system is operational:

- Change the temporary password.
- Verify Apple ID authentication.
- Verify password manager access.
- Verify recovery options.

### Enable FileVault

Enable FileVault and store recovery information securely.

Verify:

- FileVault status.
- Recovery methods.
- Recovery key storage.

### Configure Backup Disks

Reconnect backup disks.

Re-enable:

- Time Machine.
- Encrypted backup destinations. Ensure your backup destination has 2 times more storage than the source.
- Off-machine backup workflows if applicable.

Where possible:

- Encrypt backup disks.
- Verify successful backup completion.

## Validation Checklist

- Apple ID working.
- Wi-Fi networks restored or recreated.
- Required applications installed.
- Homebrew environment rebuilt.
- MacPorts environment reviewed.
- Documents present.
- Photos present.
- Password manager operational.
- FileVault enabled.
- Backup disks configured.
- At least one successful backup completed.

## Recommended Philosophy

Do not treat an Apple Silicon migration as a system clone operation.

Use the migration as an opportunity to:

- Remove obsolete software.
- Retire Intel-specific tooling.
- Simplify Homebrew and MacPorts usage.
- Rebuild only what is actively needed.
- Establish clean backups and encryption from the beginning.

A smaller, cleaner Apple Silicon system is usually easier to maintain than a perfectly replicated Intel installation.
