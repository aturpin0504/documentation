---
layout: default
title: Essential CLI Tools
parent: Quick Reference
grand_parent: RHEL
nav_order: 1
---

# Essential Command-Line Tools

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Authorized administrators are normally in `wheel` and begin administrative work with `sudo -i`. Unless noted otherwise, state-changing commands run from the resulting root shell. Do not prepend routine commands with `sudo` after entering that shell.

## Administrative Sessions

| Task | Command |
|---|---|
| Start a root login shell | `sudo -i` |
| Verify the effective account | `whoami` |
| Exit the root shell | `exit` |

Running `whoami` in the root shell outputs `root`.

## Command Syntax and Help

Most commands follow the general syntax `command [options] [arguments]`. Square brackets in documentation indicate optional values; do not type them unless explicitly required.

| Task | Command |
|---|---|
| Locate a command in `PATH` | `command -v <command>` |
| Identify an alias, builtin, function, or executable | `type <command>` |
| List all matching commands in `PATH` | `type -a <command>` |
| Display supported command help | `<command> --help` |
| Display a manual page | `man <command>` |
| Display a specific manual-page section | `man <section> <command>` |
| Search installed man-page names/descriptions | `man -k <keyword>` or `apropos <keyword>` |
| Rebuild the local man-page index | `mandb` |
| Display GNU Info documentation | `info <command>` |
| Display Bash builtin help | <code>help &lt;builtin&gt;</code> |

Examples:

```bash
# List /etc in long format, view manual pages, and search by keyword
ls -l /etc
man systemctl
man 5 sshd_config
man -k firewall
apropos filesystem
```

### Man Page Navigation

| Key | Action |
|---|---|
| `Space` or `Page Down` | Forward one page |
| `b` or `Page Up` | Back one page |
| `g` / `G` | Beginning / end |
| `/pattern` | Search forward |
| `n` / `N` | Next / previous match |
| `q` | Quit |

## Command History

| Task | Command |
|---|---|
| Display history | `history` |
| Search displayed history | <code>history &#124; grep -i &lt;pattern&gt;</code> |
| Interactive history search | `Ctrl-r` |
| Re-run a command by number | <code>!&lt;number&gt;</code> |
| Delete a specific in-memory history entry | <code>history -d &lt;entry_number&gt;</code> |
| Clear in-memory history | `history -c` |
| Write in-memory history to the history file | `history -w` |

{: .warning }
> <code>!&lt;number&gt;</code> immediately executes the selected command; review the number with `history` first. Running `history -c` followed by `history -w` can permanently remove entries from that account's history file—use only when authorized and permitted by retention requirements.

- After using <code>history -d &lt;entry_number&gt;</code>, run `history -w` to persist the deletion to the current account's history file.
- Under this guide's administrative workflow, commands run after `sudo -i` affect root's Bash history file (`/root/.bash_history`), while commands run before `sudo -i` affect the invoking user's history file.
- Other open Bash sessions for the same account may write previously retained entries back to the history file when they exit. Close those sessions or remove the entry from each session if needed.

## I/O Redirection, Pipes, and Pagers

| Redirector | Description |
|---|---|
| `>` or `1>` | Redirect STDOUT; overwrite the destination |
| `>>` or `1>>` | Redirect STDOUT; append to the destination |
| `2>` / `2>>` | Redirect STDERR; overwrite / append |
| `2>&1` | Send STDERR to STDOUT's destination |
| `<` | Redirect STDIN from a file |
| <code>&#124;</code> | Send one command's STDOUT to another command's STDIN |

| Task | Command |
|---|---|
| Overwrite a file with command output | `<command> > <file>` |
| Append command output to a file | `<command> >> <file>` |
| Discard STDERR | `<command> 2> /dev/null` |
| Redirect STDOUT and STDERR to one file | `<command> &> <file>` |
| Save STDOUT and discard STDERR | `<command> > <file> 2> /dev/null` |
| Append STDOUT and STDERR to one file | `<command> &>> <file>` |
| Page command output | <code>&lt;command&gt; &#124; less</code> |
| Page a file | `less <file>` |
| Find processes by name | `pgrep -a <process-name>` |
| Page current-boot journal output | <code>journalctl -b &#124; less</code> |
| Search command output | <code>&lt;command&gt; &#124; grep -i &lt;pattern&gt;</code> |

- **Bash shorthand:** `&> <file>` overwrites a file with both STDOUT and STDERR, and `&>> <file>` appends both (`> <file> 2>&1` is equivalent but unnecessary in Bash).
- **Process lookup:** Prefer `pgrep -a <process-name>` over `ps ... | grep ...` when only locating a process by name.

Examples:

```bash
# Write and append text to a file
printf '%s\n' "example output" > output.txt
printf '%s\n' "additional output" >> output.txt

# Redirect STDOUT and STDERR
ls /does-not-exist 2> /dev/null
ls /etc /does-not-exist &> command.log
ls /etc /does-not-exist > output.txt 2> /dev/null
ls /etc /does-not-exist &>> command.log

# Page output and files
ls -la /etc | less
less /etc/passwd
```

### `printf` Formatted Text

`printf` is a Bash builtin that writes formatted text to STDOUT using the syntax `printf '<format>' [argument]...`. Use `>` or `>>` to redirect its output to a file.

In the format string, `%s` writes an argument as text and `\n` writes a newline. Always use a fixed format string and pass variables as separate arguments—avoid `printf "$variable\n"`, because if the variable contains `%`, `printf` interprets it as a format specification.

```bash
printf '%s\n' "$variable"
```

## Environment Variables and Shell Configuration

| Task | Command |
|---|---|
| List exported variables | `printenv` |
| Display one exported variable | `printenv <variable>` |
| Display a shell-expanded variable | `echo "$<variable>"` |
| Display a shell variable definition | `declare -p <variable>` |

`printenv` displays exported variables; use `echo "$<variable>"` for the value expanded by the current shell.

```bash
printenv PATH
echo "$PATH"
```

### Global Variables and `PATH`

For system-wide login-shell variables, create a `.sh` file in `/etc/profile.d/` rather than editing `/etc/profile`. This separates local configuration from operating system-managed files.

`PATH` is a colon-separated directory list searched when a command is entered without its full path. For example, adding `/opt/<application>/bin` lets users run `<command>` instead of `/opt/<application>/bin/<command>`.

| Task | Command |
|---|---|
| Edit a global profile drop-in | `vi /etc/profile.d/custom_env.sh` |
| Set a global variable | `export MY_GLOBAL_VAR="value"` |
| Append to `PATH` | `export PATH="$PATH:/opt/<application>/bin"` |
| Prepend to `PATH` | `export PATH="/opt/<application>/bin:$PATH"` |
| View `PATH` | `echo "$PATH"` |
| Confirm a command location | `command -v <command>` |
| List matching commands | `type -a <command>` |

Example `/etc/profile.d/custom_env.sh`:

```bash
# /etc/profile.d/custom_env.sh
export MY_GLOBAL_VAR="value"
export PATH="$PATH:/opt/<application>/bin"
```

The drop-in file must be owned by `root:root` and readable by users whose login shells source `/etc/profile`; mode `0644` lets `root` modify it while others can read it. Apply ownership, mode, and the default SELinux context:

```bash
# Set ownership, permissions, and SELinux context
chown root:root /etc/profile.d/custom_env.sh
chmod 0644 /etc/profile.d/custom_env.sh
restorecon -v /etc/profile.d/custom_env.sh
```

Start a new login session to apply changes, or test in the current Bash shell:

```bash
# Load in the current shell and verify resolution
source /etc/profile.d/custom_env.sh
command -v <command>
```

- **Recommended `PATH` order:** Append trusted third-party directories (`$PATH:/opt/<application>/bin`) to preserve standard RHEL command precedence.
- **When to prepend:** Prepend only when intentionally overriding an existing command, and check existing matches first with `type -a <command>`.

{: .warning }
> **Security:** Add only trusted, administrator-controlled directories to `PATH`. Do not add writable locations such as `/tmp`, a user's Downloads directory, or `.`, especially at the beginning of `PATH`.

### Shell Configuration Files

| File | Purpose |
|---|---|
| `/etc/profile` | System-wide login-shell configuration |
| `/etc/profile.d/*.sh` | System-wide login-shell drop-ins |
| `/etc/bashrc` | System-wide interactive Bash configuration |
| `~/.bash_profile` | Per-user Bash login-shell configuration |
| `~/.bashrc` | Per-user interactive Bash configuration |
| `~/.bash_history` | Per-user Bash history |
| `~/.bash_logout` | Actions when a Bash login shell exits |

Execute a changed configuration file in the current shell with `source` or `.`:

```bash
# Reload ~/.bashrc in the current session
source ~/.bashrc
. ~/.bashrc
```

{: .warning }
> `source` executes every command in the file with the current shell's permissions and environment. Review the file first.

## Console Commands

| Task | Command |
|---|---|
| Current username | `whoami` |
| Logged-in users and sessions | `who` |
| Logged-in users and activity | `w -u` |
| Your user ID and groups | `id` |
| A user's identity and groups | `id <username>` |
| Your group names only | `id -Gn` |
| A user's group names only | `id -Gn <username>` |
| Current terminal device | `tty` |
| Current working directory | `pwd` |
| Static hostname | `hostnamectl --static` |

## Root Access and `wheel`

Authorized local administrators normally use `wheel` membership for full administrative access through `sudo`. Active Directory (AD) users and groups can receive equivalent access through a sudoers drop-in, but that does not make them literal members of the local `wheel` group.

| Task | Command |
|---|---|
| Start a root login shell | `sudo -i` |
| Verify the effective user | `whoami` |
| Display local `wheel` membership | `getent group wheel` |
| Check a local user's groups | `id <username>` |
| Add a local user to `wheel` | `usermod -aG wheel <username>` |
| Remove a local user from `wheel` | `gpasswd -d <username> wheel` |
| End a user's sessions after a group change | `loginctl terminate-user <username>` |

A local user added to `wheel` must log out and back in before the new membership applies to a normal login session.

### `wheel` Sudoers Policy

The following rule in `/etc/sudoers` lets local `wheel` members run commands as any user or group:

```sudoers
%wheel ALL=(ALL) ALL
```

| Task | Command |
|---|---|
| Check for the `wheel` rule | `grep -E '^[[:space:]]*%wheel' /etc/sudoers` |
| Edit main sudoers policy (only when necessary) | `visudo` |

{: .warning }
> Do not use `NOPASSWD` unless explicitly required by approved organizational policy. Password prompts provide an additional privileged-execution control.

### Active Directory Sudo Access

Use the exact identity format returned by `getent` when writing AD sudoers rules.

| Task | Command |
|---|---|
| Verify AD user resolution | `getent passwd '<ad-user>@<ad-domain>'` |
| Verify AD group resolution | `getent group '<ad-group>@<ad-domain>'` |

Examples:

```bash
# Example AD user and group lookup
getent passwd 'jdoe@ad.example.com'
getent group 'Linux Server Admins@ad.example.com'
```

| Principal | Rule format |
|---|---|
| AD user with full access | `"<ad-user>@<ad-domain>" ALL=(ALL) ALL` |
| AD group with full access | `"%<ad-group>@<ad-domain>" ALL=(ALL) ALL` |

Example `/etc/sudoers.d/ad_admins`:

```sudoers
# Active Directory user
"jdoe@ad.example.com" ALL=(ALL) ALL

# Active Directory group
"%Linux Server Admins@ad.example.com" ALL=(ALL) ALL
```

Validate and review:

```bash
# Validate drop-in syntax and effective sudo privileges
visudo -c -f /etc/sudoers.d/ad_admins
sudo -l -U 'jdoe@ad.example.com'
```

- **Recommended approach:** Grant approved AD administrator groups full access rather than duplicating rules for individual accounts. Manage membership in AD, then permit group members to run `sudo -i`.
- **Offline operation:** AD identity resolution on disconnected hosts depends on available SSSD cache data. Confirm resolution with `getent` before changing sudoers policy.

### Sudoers Drop-Ins

Use `/etc/sudoers.d/` for local exceptions or supplemental policy. Always use `visudo` to edit and validate sudoers files.

| Task | Command |
|---|---|
| Edit main sudoers policy | `visudo` |
| Create or edit a drop-in | `visudo -f /etc/sudoers.d/<filename>` |
| Validate all sudoers policy | `visudo -c` |
| Validate one drop-in | `visudo -c -f /etc/sudoers.d/<filename>` |

{: .warning }
> **`/etc/sudoers.d/` naming and permissions**
>
> - Do not use periods (`.`) or a trailing tilde (`~`) in filenames.
> - Use descriptive names with underscores or hyphens, such as `ad_admins` or `50_ad_admins`.
> - Manually created or copied files must be owned by `root:root` and mode `0440`.

```bash
# Set ownership, permissions, and validate all sudoers files
chown root:root /etc/sudoers.d/ad_admins
chmod 0440 /etc/sudoers.d/ad_admins
visudo -c
```

## Power Management

{: .warning }
> Power-management actions can interrupt users, services, and remote administration. Confirm maintenance-window, notification, and change-control requirements first.

| Task | Command |
|---|---|
| Reboot immediately | `systemctl reboot` |
| Power off immediately | `systemctl poweroff` |
| Halt without powering off | `systemctl halt` |
| Schedule a reboot | `shutdown -r +<minutes> "<message>"` |
| Cancel a scheduled shutdown or reboot | `shutdown -c` |

Example:

```bash
# Reboot in 15 minutes with a broadcast message
shutdown -r +15 "Scheduled maintenance reboot in 15 minutes"
```

## `tmux` Terminal Multiplexer

Use `tmux` to keep long-running commands active across SSH disconnects or idle timeouts. Most keyboard commands begin with `Ctrl-b`.

| Task | Command |
|---|---|
| Install `tmux` | `dnf install -y tmux` |
| Start an unnamed session | `tmux` |
| Start a named session | `tmux new-session -s <session-name>` |
| List sessions | `tmux ls` |
| Reattach to a session | `tmux attach -t <session-name>` |
| Detach without stopping commands | `Ctrl-b d` |
| Terminate a session | `tmux kill-session -t <session-name>` |

Examples:

```bash
# Install tmux and start a named session
dnf install -y tmux
tmux new-session -s scap-scan
```

Detach with `Ctrl-b d`, then reconnect:

```bash
tmux attach -t scap-scan
```

- **Package availability:** `tmux` must be available through enabled repositories synchronized and made available by Satellite or another approved internal repository source. Where Content Views are used, confirm the applicable Content View includes the package before changing host configuration.
- **Package management:** Use `dnf` on RHEL 8–10. Managed systems obtain packages and metadata only from enabled approved internal repositories; do not assume direct internet access.

## References

| Topic | Reference |
|---|---|
| RHEL 8 documentation | [Red Hat Enterprise Linux 8 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/) |
| RHEL 9 documentation | [Red Hat Enterprise Linux 9 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/) |
| RHEL 10 documentation | [Red Hat Enterprise Linux 10 documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/) |
| Managing software with DNF | [Red Hat Enterprise Linux 10: Managing software with the DNF tool](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_software_with_the_dnf_tool/) |
| Managing sudo access | [Red Hat Enterprise Linux 9: Managing sudo access](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-sudo-access_configuring-basic-system-settings) |
| Bash shell | `man bash` |
| Manual page viewer | `man man` |
| Search manual pages | `man apropos` |
| Manual page index | `man mandb` |
| `sudo` command | `man sudo` |
| Sudoers policy syntax | `man sudoers` |
| Safe sudoers editor | `man visudo` |
| Systemd control | `man systemctl` |
| System shutdown and reboot | `man shutdown` |
| Terminal multiplexer | `man tmux` |
| `printf` builtin | `help printf` |
