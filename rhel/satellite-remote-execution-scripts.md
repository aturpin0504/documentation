---
layout: default
title: Satellite Remote Execution Scripts
parent: Satellite Remote Execution
grand_parent: RHEL
nav_order: 1
permalink: /rhel/satellite-remote-execution-scripts/
---

# Red Hat Satellite Remote Execution Scripts

Reusable scripts designed to run across managed RHEL hosts via Red Hat Satellite Remote Execution (REX).

> **Scope:** RHEL 8–10 hosts configured for Satellite Remote Execution (see [Satellite Remote Execution]({{ '/rhel/satellite-remote-execution/' | relative_url }})).  
> **Job template:** **Run Command - Script Default** (runs with effective user `root`).

---

## How to Run in Satellite

1. Navigate to **Hosts > All Hosts** (or **Monitor > Jobs > Run Job**).
2. Select the target hosts or enter a search query (for example, `hostgroup = "RHEL Servers"`).
3. Choose **Job category:** `Commands` and **Job template:** `Run Command - Script Default`.
4. Paste the script into the **command** input field and click **Submit**.

---

## 1. Firewall Report (`firewalld`)

Collects the host FQDN, timestamp, default `firewalld` zone, active zones, and full rule configuration (`--list-all`) for every active zone.

```bash
#!/bin/bash
set -u

echo "========================================"
echo "Host: $(hostname -f)"
echo "Date: $(date)"
echo "========================================"

if ! systemctl is-active --quiet firewalld; then
    echo "firewalld status: INACTIVE"
    exit 0
fi

echo "Default Zone: $(firewall-cmd --get-default-zone)"
echo ""
echo "Active Zones:"
ACTIVE_ZONES=$(firewall-cmd --get-active-zones | grep -vE '^[[:space:]]+(interfaces|sources):' | awk '{print $1}')
echo "$ACTIVE_ZONES"

for ZONE in $ACTIVE_ZONES; do
    echo ""
    echo "--- Zone Details: $ZONE ---"
    firewall-cmd --zone="$ZONE" --list-all
done
```

### Notes

- `grep -vE '^[[:space:]]+(interfaces|sources):' | awk '{print $1}'` extracts each active zone name cleanly and strips trailing labels such as `(default)` on RHEL 9–10 so `firewall-cmd --zone="$ZONE" --list-all` receives only the zone name.
- If `firewalld` is stopped on a target host, the script reports `firewalld status: INACTIVE` and exits cleanly instead of failing the job.
- For zone target and ICMP behavior reference, see [firewalld Management]({{ '/rhel/quick-reference/firewall-management/' | relative_url }}).

---

## 2. Reboot If Not Running the Latest Kernel

Compares the currently running kernel (`uname -r`) against the most recently installed `kernel` RPM and schedules a reboot in 1 minute (`shutdown -r +1`) only if they do not match.

```bash
#!/bin/bash
set -u

RUNNING_KERNEL=$(uname -r)
LATEST_KERNEL=$(rpm -q --last kernel | head -1 | awk '{print $1}' | sed 's/^kernel-//')

echo "Host: $(hostname -f)"
echo "Running kernel: $RUNNING_KERNEL"
echo "Latest kernel:  ${LATEST_KERNEL:-<none found>}"

if [ -z "$LATEST_KERNEL" ]; then
    echo "ERROR: Could not determine latest installed kernel package. Skipping reboot."
    exit 1
fi

if [ "$RUNNING_KERNEL" != "$LATEST_KERNEL" ]; then
    echo "Kernel mismatch detected. Scheduling reboot in 1 minute..."
    shutdown -r +1 "Rebooting via Satellite Remote Execution to boot latest kernel ($LATEST_KERNEL)."
else
    echo "Host is already running the latest kernel. No reboot required."
fi
```

### Notes

- **Why `shutdown -r +1`:** Delaying the reboot by 1 minute allows Satellite Remote Execution to finish collecting command output and close the SSH session cleanly with exit status `0`, rather than reporting a connection-drop error.
- **Minimal RHEL installs:** If any hosts install `kernel-core` without the `kernel` metapackage, swap `kernel` for `kernel-core` and `sed 's/^kernel-core-//'`.
- **Change control:** Confirm maintenance windows before targeting production host groups. To cancel a pending reboot within the 1-minute window, run `shutdown -c`.

---

## 3. Rotate Local User Password (Job Template)

Updates a local account's password (primarily `root`, though it works for any local user) across one or more hosts using a custom Satellite **Job Template** with a hidden password input, then reports success/failure and the next password expiration date.

### Job Template Setup

In Satellite, go to **Hosts > Templates > Job Templates > New Job Template**, set **Provider Type** to `Script`, and add these two inputs under the **Inputs** tab:

| Input Name | Required | Input Type | Hidden Value | Notes |
|---|---|---|---|---|
| `new_root_password` | Yes | User input | **Yes** | Masked in the Satellite UI and job invocation details. |
| `username` | Yes | User input | No | Local account to update (for example, `root`). |

### Template Script (ERB)

```erb
#!/bin/bash
set -u

USERNAME='<%= input("username") %>'
IFS= read -r PASSWORD <<'__SAT_REX_EOF__'
<%= input("new_root_password") %>
__SAT_REX_EOF__

echo "Host: $(hostname -f)"

if ! id "$USERNAME" &>/dev/null; then
    unset PASSWORD
    echo "ERROR: Local user '$USERNAME' does not exist."
    exit 1
fi

if printf '%s:%s\n' "$USERNAME" "$PASSWORD" | chpasswd; then
    unset PASSWORD
    echo "SUCCESS: Password updated for user '$USERNAME'."
    chage -l "$USERNAME" | grep -i "Password expires"
else
    unset PASSWORD
    echo "ERROR: Failed to update password for user '$USERNAME'."
    exit 1
fi
```

{: .warning }
> - Ensure **Hidden Value** is checked on `new_root_password` so the password is not displayed in Satellite job history.
> - Use `IFS= read -r` with a single-quoted heredoc (`<<'__SAT_REX_EOF__'`) so passwords containing `$`, `'`, `"`, `\`, or spaces are passed literally without shell expansion.
> - Satellite ERB templates require `<%= input("...") %>` (with `=`) to render the input value into the generated script.
