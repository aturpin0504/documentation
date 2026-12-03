---
layout: default
title: Essential CLI Tools
parent: Quick Reference
grand_parent: RHEL
nav_order: 1
---

# Essential Command-Line Tools

> **Scope:** RHEL 8–10 systems using Bash.
>
> **Administrative workflow:** Authorized system administrators are members of the `wheel` group and begin administrative work with `sudo -i`. Unless otherwise noted, commands that change system state in this guide are intended to run from the resulting root shell.

## Administrative Session Workflow

Start an administrative root-login shell:

```bash
sudo -i
```

Verify the effective account:

```bash
whoami
```

Expected output:

```text
root
```

Exit the root shell when administrative work is complete:

```bash
exit
```

> **Note:** Once in a root shell, do not prepend routine administrative commands with `sudo`. Run the command directly.

## Command Syntax Basics

| Task | Command |
|---|---|
| General command structure | `command [options] [arguments]` |
| Example command | `ls -l /etc` |
| Locate a command in `PATH` | `command -v ls` |
| Identify whether a name is an alias, shell builtin, function, or executable | `type ls` |
| List every matching command in `PATH` | `type -a ls` |

> **Note:** Square brackets in documentation generally indicate an optional value. Do not type the brackets unless a command's documentation explicitly requires them.

## Getting Help

| Task | Command |
|---|---|
| Display command help, when supported | `<command> --help` |
| Display a manual page | `man <command>` |
| Search locally installed manual-page names and descriptions | `man -k <keyword>` |
| Search locally installed manual-page names and descriptions | `apropos <keyword>` |
| Rebuild the local manual-page index, if needed | `mandb` |
| Display GNU Info documentation, when available | `info <command>` |
| Display a specific manual-page section | `man <section> <command>` |

Examples:

```bash
man systemctl
man 5 sshd_config
man -k firewall
apropos filesystem
```

### Man Page Navigation

| Key | Action |
|---|---|
| `Space` or `Page Down` | Move forward one page |
| `b` or `Page Up` | Move backward one page |
| `g` | Go to the beginning |
| `G` | Go to the end |
| `/pattern` | Search forward for a pattern |
| `n` | Go to the next match |
| `N` | Go to the previous match |
| `q` | Quit |

## Command History

| Task | Command |
|---|---|
| Display command history | `history` |
| Search displayed history | <code>history &#124; grep -i &lt;pattern&gt;</code> |
| Search interactively in Bash history | `Ctrl-r` |
| Re-run a command by history number | `!<number>` |
| Clear in-memory history | `history -c` |
| Write current in-memory history to the history file | `history -w` |

> **Warning:** `!<number>` immediately executes the selected command. Review the command number with `history` before using it.

> **Warning:** `history -c` and `history -w` can permanently remove commands from the current user's history file. Use them only when authorized and when history retention requirements permit.

## I/O Redirection

| Redirector | Description |
|---|---|
| `>` or `1>` | Redirect standard output (STDOUT); overwrite the destination file |
| `>>` or `1>>` | Redirect STDOUT; append to the destination file |
| `2>` | Redirect standard error (STDERR); overwrite the destination file |
| `2>>` | Redirect STDERR; append to the destination file |
| `2>&1` | Send STDERR to the same destination as STDOUT |
| `<` | Redirect standard input (STDIN) from a file |
| <code>&#124;</code> | Send STDOUT from one command to STDIN of another command |

| Task | Command |
|---|---|
| Write STDOUT to a file | `printf '%s\n' "example output" > output.txt` |
| Append STDOUT to a file | `printf '%s\n' "additional output" >> output.txt` |
| Discard STDERR | `ls /does-not-exist 2> /dev/null` |
| Redirect STDOUT and STDERR to the same file | `ls /etc /does-not-exist &> command.log` |
| Save STDOUT while discarding STDERR | `ls /etc /does-not-exist > output.txt 2> /dev/null` |
| Append STDOUT and STDERR to the same file | `ls /etc /does-not-exist &>> command.log` |

> **Bash shorthand:** Use `&> file` to redirect both STDOUT and STDERR to a file, overwriting existing content. Use `&>> file` to append both STDOUT and STDERR to a file.
>
> The explicit form, `> file 2>&1`, is equivalent but is not necessary for this Bash-only RHEL 8–10 reference.

## Pipes and Pagers

| Task | Command |
|---|---|
| View command output one screen at a time | <code>ls -la /etc &#124; less</code> |
| View a text file with the `less` pager | `less /etc/passwd` |
| Search running processes by name | `pgrep -a <process-name>` |
| Search journal output interactively | <code>journalctl -b &#124; less</code> |
| Search command output for a pattern | <code>&lt;command&gt; &#124; grep -i &lt;pattern&gt;</code> |

Example:

```bash
journalctl -b | grep -i "failed"
```

> **Tip:** Prefer `pgrep -a <process-name>` over `ps ... | grep ...` when the goal is simply to find a process by name.

## Environment Variables and Shell Configuration

### Displaying Environment Variables

| Task | Command |
|---|---|
| List exported environment variables | `printenv` |
| Display one exported environment variable | `printenv PATH` |
| Display a variable as expanded by the current shell | `echo "$PATH"` |
| Display a shell variable definition | `declare -p <variable>` |

> `printenv` displays exported environment variables. Use `echo "$VARIABLE"` to display the value expanded by the current shell.

### Set Global Environment Variables and `PATH`

Run the following procedures from the administrative root shell.

For system-wide login-shell environment variables, create a `.sh` drop-in file under `/etc/profile.d/` instead of editing `/etc/profile` directly. This keeps local configuration separate from operating system-managed files.

`PATH` is a colon-separated list of directories that the shell searches when you enter a command without its full path.

For example, if an approved application executable is located at `/opt/<application>/bin/<command>`, adding `/opt/<application>/bin` to `PATH` allows users to run:

```bash
<command>
```

instead of:

```bash
/opt/<application>/bin/<command>
```

| Task | Command or file content |
|---|---|
| Edit a global profile drop-in | `vi /etc/profile.d/custom_env.sh` |
| Set a global environment variable | `export MY_GLOBAL_VAR="value"` |
| Append a directory to `PATH` | `export PATH="$PATH:/opt/<application>/bin"` |
| Prepend a directory to `PATH` | `export PATH="/opt/<application>/bin:$PATH"` |
| View the current `PATH` | `echo "$PATH"` |
| Confirm a command location | `command -v <command>` |
| List all matching commands | `type -a <command>` |
| Recommended owner | `root:root` |
| Recommended mode | `0644` |

Example `/etc/profile.d/custom_env.sh` content:

```bash
export MY_GLOBAL_VAR="value"
export PATH="$PATH:/opt/<application>/bin"
```

Set ownership, permissions, and the default SELinux context after creating or modifying the file:

```bash
chown root:root /etc/profile.d/custom_env.sh
chmod 0644 /etc/profile.d/custom_env.sh
restorecon -v /etc/profile.d/custom_env.sh
```

The file must be readable by users whose login shells source `/etc/profile`. Mode `0644` allows `root` to modify the file while allowing other users to read it.

Start a new login session to apply the change. To test the file in the current Bash shell, run:

```bash
source /etc/profile.d/custom_env.sh
```

Then verify that the expected executable is found:

```bash
command -v <command>
```

> **Recommended `PATH` order:** Append third-party application directories by default:
>
> ```bash
> export PATH="$PATH:/opt/<application>/bin"
> ```
>
> This preserves the precedence of standard RHEL system commands.

> **When to prepend:** Prepend a directory only when you intentionally need its executables to override an existing command:
>
> ```bash
> export PATH="/opt/<application>/bin:$PATH"
> ```
>
> Run `type -a <command>` before making that decision.

> **Security:** Add only trusted, administrator-controlled directories to `PATH`. Do not add writable locations such as `/tmp`, a user's Downloads directory, or the current directory (`.`), especially at the beginning of `PATH`.

### Shell Configuration Files

| File | Purpose |
|---|---|
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/profile.d/*.sh` | System-wide login-shell drop-in configuration |
| `/etc/bashrc` | System-wide interactive Bash configuration |
| `~/.bash_profile` | Per-user Bash login-shell configuration |
| `~/.bashrc` | Per-user interactive Bash configuration |
| `~/.bash_history` | Per-user Bash command-history file |
| `~/.bash_logout` | Per-user actions when a Bash login shell exits |

After editing a shell configuration file, use `source` (or `.`) to execute it in the **current shell**:

```bash
source ~/.bashrc
. ~/.bashrc
```

> **Caution:** `source` executes all commands in the specified file with the permissions and environment of the current shell. Review the file before sourcing it.

## Console Commands

| Task | Command |
|---|---|
| Show the current username | `whoami` |
| Show logged-in users and sessions | `who` |
| Show logged-in users and activity | `w -u` |
| Show your user ID, primary group, and supplementary groups | `id` |
| Show a specific user's identity and groups | `id <username>` |
| Show only your group names | `id -Gn` |
| Show only a specific user's group names | `id -Gn <username>` |
| Show the current terminal device | `tty` |
| Show the current working directory | `pwd` |
| Show the current hostname | `hostnamectl --static` |

## Root Access and `wheel` Group Administration

Authorized system administrators normally use membership in the local `wheel` group to obtain full administrative access through `sudo`.

Active Directory users and groups can also be granted equivalent full administrative access through a `sudoers` drop-in rule. A direct AD rule grants sudo privileges but does not make the AD identity a literal member of the local `wheel` group.

| Task | Command |
|---|---|
| Start an interactive root login shell | `sudo -i` |
| Verify the current effective user | `whoami` |
| Display local `wheel` group membership | `getent group wheel` |
| Check whether a local user is in `wheel` | `id <username>` |
| Add a local administrator to `wheel` | `usermod -aG wheel <username>` |
| Remove a local user from `wheel` | `gpasswd -d <username> wheel` |
| Terminate a user's sessions after a group-membership change | `loginctl terminate-user <username>` |

> **Note:** A local user added to `wheel` must log out and back in before the new group membership applies to a normal login session.

### `wheel` Sudoers Policy

The following `sudoers` rule grants all local members of `wheel` the ability to run commands as any user or group:

```sudoers
%wheel ALL=(ALL) ALL
```

Check for the `wheel` rule:

```bash
grep -E '^[[:space:]]*%wheel' /etc/sudoers
```

Edit the main policy only when needed:

```bash
visudo
```

A typical enabled `wheel` rule is:

```sudoers
%wheel ALL=(ALL) ALL
```

> **Warning:** Do not use `NOPASSWD` unless it is explicitly required by approved organizational policy. Password prompts provide an additional control for privileged command execution.

### Active Directory Sudo Access

Use the identity format returned by `getent` when creating rules for Active Directory users or groups.

Verify that the host can resolve the intended AD identity:

```bash
getent passwd '<ad-user>@<ad-domain>'
getent group '<ad-group>@<ad-domain>'
```

Examples:

```bash
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
```

| Principal type | Rule format |
|---|---|
| Active Directory user with full administrative access | `"<ad-user>@<ad-domain>" ALL=(ALL) ALL` |
| Active Directory group with full administrative access | `"%<ad-group>@<ad-domain>" ALL=(ALL) ALL` |
| Active Directory group with spaces in its name | `"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL` |

Example `/etc/sudoers.d/ad_admins` content:

```sudoers
# Active Directory user
"jdoe@ad.example.com" ALL=(ALL) ALL

# Active Directory group
"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL
```

Validate the AD sudoers policy:

```bash
visudo -c -f /etc/sudoers.d/ad_admins
```

Review the configured privileges for an AD user:

```bash
sudo -l -U 'jdoe@ad.example.com'
```

> **Recommended approach:** Grant full administrative access to an approved AD administrator group instead of assigning identical rules to individual AD user accounts. Manage membership through Active Directory, then permit group members to run `sudo -i` on RHEL hosts.

> **Offline operation:** On a disconnected RHEL host, AD user and group resolution depends on available SSSD cache data. Validate identity resolution with `getent` before modifying `sudoers` policy.

### Creating and Modifying `sudoers` Drop-In Files

Use `/etc/sudoers.d/` for local policy exceptions or supplemental configuration. Always use `visudo` to edit and validate sudoers policy.

| Task | Command |
|---|---|
| Edit the main sudoers file | `visudo` |
| Create or edit a sudoers drop-in file | `visudo -f /etc/sudoers.d/<filename>` |
| Validate the complete sudoers policy | `visudo -c` |
| Validate one sudoers drop-in file | `visudo -c -f /etc/sudoers.d/<filename>` |

{: .warning }
> **Naming and permissions for `/etc/sudoers.d/`**
>
> - Do not use periods (`.`) in a sudoers drop-in filename.
> - Do not use filenames ending in a tilde (`~`).
> - Use descriptive names with underscores or hyphens, such as `ad_admins` or `50_ad_admins`.
> - Ensure manually created or copied files are owned by `root:root` and use mode `0440`.

```bash
chown root:root /etc/sudoers.d/ad_admins
chmod 0440 /etc/sudoers.d/ad_admins
visudo -c
```

## Power Management

{: .warning }
> Power-management commands can interrupt users, services, and remote administrative access. Confirm maintenance-window, notification, and change-control requirements before proceeding.

Run these commands from the administrative root shell.

| Task | Command |
|---|---|
| Reboot the system immediately | `systemctl reboot` |
| Power off the system immediately | `systemctl poweroff` |
| Halt the OS without powering off the machine | `systemctl halt` |
| Schedule a reboot | `shutdown -r +<minutes> "<message>"` |
| Schedule a reboot in 15 minutes | `shutdown -r +15 "Scheduled maintenance reboot in 15 minutes"` |
| Cancel a scheduled shutdown or reboot | `shutdown -c` |

## `tmux`: Terminal Multiplexer

Use `tmux` to keep long-running commands active after an SSH disconnect or idle timeout. Most `tmux` keyboard commands begin with `Ctrl-b`.

| Task | Command |
|---|---|
| Install `tmux` from the root shell | `dnf install -y tmux` |
| Start an unnamed session | `tmux` |
| Start a named session | `tmux new-session -s <session-name>` |
| List active sessions | `tmux ls` |
| Reattach to a named session | `tmux attach -t <session-name>` |
| Detach without stopping commands | `Ctrl-b d` |
| Terminate a named session | `tmux kill-session -t <session-name>` |

> **Note:** The installation command requires `tmux` to be available through an enabled repository in the system's assigned Satellite content view. If the package is unavailable, confirm repository and content-view availability before changing the host configuration.

Example:

```bash
dnf install -y tmux
tmux new-session -s scap-scan
```

Detach from the active session with `Ctrl-b d`, then reconnect later:

```bash
tmux attach -t scap-scan
```

> **Note:** Use `dnf` for package-management procedures on RHEL 8, RHEL 9, and RHEL 10.
>
> On managed systems, `dnf` obtains packages and metadata only from enabled repositories made available through the approved Satellite content view or other approved internal repository source. Do not assume direct internet access.

## References

- [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/)
- [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/)
- [Red Hat Enterprise Linux 10 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/)
- [Red Hat Enterprise Linux 10: Managing software with the DNF tool](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_software_with_the_dnf_tool/)
- [Red Hat Enterprise Linux 9: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-sudo-access_configuring-basic-system-settings)
- `man bash`
- `man man`
- `man apropos`
- `man mandb`
- `man sudo`
- `man sudoers`
- `man visudo`
- `man systemctl`
- `man shutdown`
- `man tmux`
