---
layout: default
title: SolarWinds Agent Deployment
parent: RHEL
nav_order: 4
permalink: /rhel/solarwinds-agent-deployment/
---

# SolarWinds Agent Deployment (Hardened RHEL)

Deploy the SolarWinds Agent on STIG/DoD-hardened RHEL machines by configuring `firewalld`, SELinux contexts, `fapolicyd` rules, a native `systemd` unit, and temporary `/tmp` execution permissions.

> **Scope:** STIG/DoD-hardened RHEL 8–10 systems using `firewalld`, SELinux, `fapolicyd`, and `systemd`.  
> **Workflow:** Run host configuration commands from the root shell after `sudo -i`.

{: .note }
> **Prerequisite:** Copy the installer archive (`swiagent.tar.gz`) to your user's home directory on the target RHEL server (e.g., `/home/[username]/swiagent.tar.gz`) using SCP before starting host-side steps.

## Download the Agent Installer

Before accessing the RHEL server command line, download the official installation archive from the SolarWinds Orion console:

1. Click **Settings > All Settings** in the Orion menu bar.
2. Under **Product Specific Settings**, click **Agent & Remote Collector**, then click **Download Agent Software** on the **Agent Management** view.
3. Click **Unix/Linux**, then click **Next**.
4. Click **Manually Install by Downloading Files via URL**, then click **Next**.
5. Click **Download Agent Software File for Manual Installation** to download `swiagent.tar.gz` to your local computer.
6. Use an SCP client (such as SecureCRT) or command-line `scp` to copy `swiagent.tar.gz` to `/home/[username]/` on the target RHEL server.

## Prepare and Extract

{: .warning }
> **Critical migration prerequisite:** If this server is currently monitored in Orion via **SNMP or ICMP**, **delete the existing node from SolarWinds** before installing the agent. Failing to delete the old SNMP node first causes a database GUID conflict, leaving the agent discovery page stuck on a `"Wait..."` loop. Go to **Manage Nodes**, select the old server, and click **Delete** before proceeding.

Prepare `/root/swi-installer/`, extract the archive, and run the base installer:

```bash
mkdir -p /root/swi-installer/
tar -xzvf /home/[username]/swiagent.tar.gz -C /root/swi-installer/
cd /root/swi-installer/
chmod +x install.sh
./install.sh
```

## Initialize the Agent

{: .note }
> **Credential prerequisite:** Before running initialization, retrieve the **SW Application Default Local Admin Account** credentials from your password vault.

Because standard SysV init scripts in `/etc/init.d/` are blocked, run the compiled binary directly:

```bash
/opt/SolarWinds/Agent/bin/swiagent init
```

Provide the following responses at the interactive prompts:

- **Option 1:** `1` (Agent Initiated)
- **Option 2:** Orion Server IP (e.g., `[ORION_SERVER_IP]`)
- **Option 3:** `17778`
- **Option 4 & 5:** Username and Password from your password vault
- **Option 7:** Save Changes and Exit

## Security and OS Hardening Configuration

Configure `firewalld`, shared memory directory permissions, SELinux contexts, and `fapolicyd` rules so the agent can run its discovery plugins:

```bash
# 1. Allow loopback IPC traffic in firewalld (required for internal plugin comms)
# Assign 'lo' to 'trusted' while keeping physical interface 'ens192' in 'drop'
firewall-cmd --permanent --zone=trusted --add-interface=lo
firewall-cmd --reload

# 2. Create executable directory on /var for agent shared memory & temp files
mkdir -p /var/opt/SolarWinds/shm
chmod 777 /var/opt/SolarWinds/shm

# 3. Configure SELinux contexts for daemon binaries, PID files, and plugins
semanage fcontext -a -t bin_t "/opt/SolarWinds/Agent/bin(/.*)?"
semanage fcontext -a -t initrc_var_run_t "/opt/SolarWinds/Agent/bin/swiagentd\.pid"
semanage fcontext -a -t textrel_shlib_t "/opt/SolarWinds/Agent/bin/Plugins(/.*)?"
semanage fcontext -a -t textrel_shlib_t "/opt/SolarWinds/Agent/bin/appdata(/.*)?"
restorecon -R -v /opt/SolarWinds/

# 4. Whitelist SolarWinds directories in fapolicyd
cat > /etc/fapolicyd/rules.d/95-solarwinds.rules <<'EOF'
allow perm=any uid=root : dir=/opt/SolarWinds/Agent/bin/
allow perm=any uid=swiagent : dir=/opt/SolarWinds/Agent/bin/
allow perm=any uid=root : dir=/opt/SolarWinds/Agent/bin/Plugins/Python3/bin/
allow perm=any uid=swiagent : dir=/opt/SolarWinds/Agent/bin/Plugins/Python3/bin/
allow perm=any uid=root : dir=/var/opt/SolarWinds/shm/
allow perm=any uid=swiagent : dir=/var/opt/SolarWinds/shm/
EOF

# 5. Add directories to fapolicyd's trusted DB and reload
fapolicyd-cli --file add /opt/SolarWinds/
fapolicyd-cli --file add /var/opt/SolarWinds/
fagenrules --update
fagenrules --load
fapolicyd-cli --update
systemctl restart fapolicyd
```

## Systemd Service Creation and Plugin Installation

Create a native `systemd` unit file with custom environment paths and temporarily allow execution in `/tmp` so Orion can push and install `.apkg` metric plugins:

```bash
# 1. Create the systemd service file
cat > /etc/systemd/system/swiagentd.service <<'EOF'
[Unit]
Description=SolarWinds Agent Daemon
After=network.target

[Service]
Type=forking
Environment="WNET_SHM_DIR=/var/opt/SolarWinds/shm"
Environment="TMPDIR=/var/opt/SolarWinds/shm"
ExecStart=/opt/SolarWinds/Agent/bin/swiagent /detach pidfile=/opt/SolarWinds/Agent/bin/swiagentd.pid
PIDFile=/opt/SolarWinds/Agent/bin/swiagentd.pid
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

# 2. Temporarily allow execution in /tmp for Orion plugin extraction
mount -o remount,exec /tmp

# 3. Reload systemd, enable, and start the service
systemctl daemon-reload
systemctl enable swiagentd.service
systemctl start swiagentd.service
```

Wait 2 to 3 minutes for Orion to push the plugins, then check **Orion Web Console > Manage Agents > View installed agent plug-ins** and proceed once all plugins show a green **Installed** checkmark.

{: .note }
> **SELinux PID workaround:** If the service fails to start or restart cleanly due to an `unlink` denial on the PID file, generate and install a custom `systemd` SELinux module:
> ```bash
> ausearch -c 'systemd' --raw | audit2allow -M swiagent-systemd && semodule -i swiagent-systemd.pp
> ```

## Orion Web Console Configuration (Choose Resources)

Once the agent plugins are installed, select which metrics the node monitors:

1. Navigate to **Settings > All Settings > Manage Agents**.
2. Select your newly registered server and click **Choose Resources**.
3. Configure resource selection as follows:
   - **Select:** **CPU & Memory** (handles core RAM/CPU health)
   - **Select:** **Status & Response Time Agent**
   - **Select:** **Physical network interfaces** (e.g., `ens192`; leave `lo` unchecked)
   - **Select:** **Physical Storage Volumes** (`/`, `/var`, `/var/log`, `/var/log/audit`, `/tmp`, `/home`, `/boot`, and any application-specific data mounts)
   - **Select:** **Swap space**
   - **Unselect:** **Physical memory** under Volumes (due to Linux active disk buffering, it reports 100% full and triggers false alerts)
   - **Do not monitor:** `/dev`, `/dev/shm`, `/run`, `/var/tmp`, `/sys/fs/cgroup`, or other memory sub-buffers
   - **Do not monitor:** `/run/user/[UID]` (temporary user-specific directories mounted in RAM that are deleted by `systemd` on logout and trigger false `"Volume Down/Missing"` alerts)
4. Click **Submit / Save**.

## Final Security Lockdown and Cleanup

Re-lock `/tmp` with `noexec` and remove the temporary installer files:

```bash
# 1. Re-lock /tmp partition
mount -o remount,noexec /tmp

# 2. Remove installer files
cd /root
rm -rf /root/swi-installer/
```
