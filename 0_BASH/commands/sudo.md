# sudo

`sudo` (superuser do) is used to execute commands with elevated privileges, typically as the root user.

It allows regular users to perform administrative tasks without logging in as root.

## Basic Usage

    sudo command

Example:

    sudo apt update

This runs `apt update` with root privileges.

## How sudo Works

- `sudo` checks the user's permissions defined in the sudoers configuration.
- If permitted, the command is executed with elevated privileges.
- The user is usually prompted for their own password, not the root password.

## Common Options

- `-u user`  
  Run a command as a specific user.

        sudo -u www-data whoami

- `-k`  
  Invalidate the cached credentials (force password prompt next time).

        sudo -k

- `-l`  
  List commands the current user is allowed to run with sudo.

        sudo -l

## Security Notes

- `sudo` follows the principle of least privilege.
- Users should be granted only the permissions they need.
- Avoid running unnecessary commands with sudo.
- Misconfigured sudo permissions can lead to privilege escalation.

## Notes

- Sudo permissions are defined in `/etc/sudoers` or files under `/etc/sudoers.d/`.
- The `visudo` command should always be used to edit sudoers files.
- Direct root login is often disabled on modern systems in favor of sudo.

## Learning

- man sudo
- man sudoers
