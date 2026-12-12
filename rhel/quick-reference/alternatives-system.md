---
layout: default
title: Alternatives
parent: Quick Reference
grand_parent: RHEL
nav_order: 23
---

# Alternatives Management

Manage interchangeable command implementations, RHEL OpenJDK selection, Elasticsearch Java configuration, and Kibana runtime considerations.

> **Scope:** RHEL 8–10 systems using Bash.  
> **Administrative workflow:** Run system-wide alternatives, package, and service changes from the root shell after `sudo -i`.  
> **Content source:** Install packages from approved Satellite repositories. Do not assume direct internet access.

## Overview

`alternatives` manages a generic command name through centrally managed symbolic links (`/usr/bin/<command>` → `/etc/alternatives/<command>` → selected implementation). Use it when multiple implementations provide the same generic command, such as `java`, `vi`, or a locally managed application command.

> **Note:** Do not manually replace alternatives-managed links. Use `alternatives` or the owning RPM package.

## Inspect and Select Alternatives

| Task | Command |
|---|---|
| List registered alternatives | `alternatives --list` |
| Display links, targets, priority, and mode | `alternatives --display <name>` |
| Interactively select an implementation | `alternatives --config <name>` |
| Select an implementation noninteractively | `alternatives --set <name> <target-path>` |
| Return a group to automatic selection | `alternatives --auto <name>` |
| Confirm resolved command path | `command -v <name>` |
| Resolve the final symlink target | `readlink -f "$(command -v <name>)"` |

Examples:

```bash
alternatives --display java
alternatives --config java
readlink -f "$(command -v java)"
```

| Mode | Behavior |
|---|---|
| Automatic | Uses the highest-priority registered implementation. |
| Manual | Retains the administrator-selected implementation until changed or removed. |

> **Caution:** Alternatives changes the managed command link; it does not automatically change application-specific runtime paths, service environments, bundled runtimes, or `JAVA_HOME`.

## Create and Remove Custom Alternatives

Create custom alternatives only when your organization owns the generic link and all target implementations. Do not create alternatives for RPM-owned commands unless an approved package procedure requires it.

```bash
# Register two locally managed versions
alternatives --install \
  /usr/local/bin/mytool \
  mytool \
  /opt/mytool-legacy/bin/mytool \
  10

alternatives --install \
  /usr/local/bin/mytool \
  mytool \
  /opt/mytool-current/bin/mytool \
  99

# Inspect or select a version
alternatives --display mytool
alternatives --config mytool
alternatives --set mytool /opt/mytool-legacy/bin/mytool

# Return to automatic selection
alternatives --auto mytool

# Remove one target or the entire group
alternatives --remove mytool /opt/mytool-legacy/bin/mytool
alternatives --remove-all mytool
```

> **Recommendation:** Use `/usr/local/bin` for locally managed generic links. Package-managed software should manage its own alternatives entries.

## Java Alternatives

Multiple RHEL OpenJDK major versions can coexist. Java RPM packages register available implementations with `alternatives`.

```bash
# Inspect available and installed OpenJDK packages
dnf list --available 'java-*-openjdk*'
dnf list --installed 'java-*-openjdk*'

# Inspect and select command-line Java
alternatives --display java
alternatives --config java

# Confirm selected Java
java -version
readlink -f "$(command -v java)"
```

Install an approved JDK when needed:

```bash
# Examples; confirm availability and approved major version first
dnf install -y java-17-openjdk
dnf install -y java-21-openjdk

# Development tools, when required
dnf install -y java-17-openjdk-devel
dnf install -y java-21-openjdk-devel
```

### Automatic Versus Manual Java Selection

- Installing OpenJDK registers the implementation with the Java alternatives group.
- In **automatic** mode, the highest-priority registered implementation is selected.
- In **manual** mode, the selected Java implementation remains active when another major version is installed.
- RPM updates normally maintain the selected major-version implementation and its underlying versioned target.
- Changing the global Java alternative can affect scripts, build tools, and applications that use `/usr/bin/java`.

Return to automatic selection:

```bash
# Return to automatic priority-based selection and verify
alternatives --auto java
alternatives --display java
java -version
```

Select Java 17 noninteractively:

```bash
# Target OpenJDK package name
PKG_NAME=java-17-openjdk

# Locate the matching alternative path
JAVA_TO_SELECT=$(
    alternatives --display java | \
    grep "family ${PKG_NAME}" | \
    cut -d' ' -f1
)

# Abort if no matching alternative was found
test -n "${JAVA_TO_SELECT}" || {
    echo "No Java alternative found for ${PKG_NAME}."
    exit 1
}

# Apply the selection and verify
alternatives --set java "${JAVA_TO_SELECT}"
java -version
```

## `JAVA_HOME`

`JAVA_HOME` is an application or shell environment variable; it is separate from the system-wide Java command selected by `alternatives`.

```bash
# Example stable RHEL Java-major path
JAVA_HOME=/usr/lib/jvm/java-17-openjdk

# Validate the path and resolved Java executable
test -x "${JAVA_HOME}/bin/java" && \
  readlink -f "${JAVA_HOME}/bin/java"

"${JAVA_HOME}/bin/java" -version
```

Stable major-version paths commonly include `/usr/lib/jvm/java-17-openjdk` and `/usr/lib/jvm/java-21-openjdk`.

> **Recommendation:** When an application requires a specific Java major version, configure its application-specific Java path instead of relying on the global `/usr/bin/java` alternative.

## Elasticsearch and Java Alternatives

Elasticsearch includes a bundled JDK, which is the default and recommended Elastic runtime. If an approved requirement requires the RHEL-managed JDK, set `ES_JAVA_HOME` to a stable approved Java-major path.

Do **not** dynamically derive `ES_JAVA_HOME` from the global Java alternatives selection. A global `/usr/bin/java` change could otherwise alter Elasticsearch's runtime major version unexpectedly.

### Validate the Approved RHEL JDK

```bash
# Java 17 example
test -x /usr/lib/jvm/java-17-openjdk/bin/java && \
  readlink -f /usr/lib/jvm/java-17-openjdk/bin/java

/usr/lib/jvm/java-17-openjdk/bin/java -version
```

For Java 21:

```bash
# Java 21 example
test -x /usr/lib/jvm/java-21-openjdk/bin/java && \
  readlink -f /usr/lib/jvm/java-21-openjdk/bin/java

/usr/lib/jvm/java-21-openjdk/bin/java -version
```

### Configure `ES_JAVA_HOME`

For an Elasticsearch RPM installation, edit `/etc/sysconfig/elasticsearch` (for example, with `vi /etc/sysconfig/elasticsearch`).

Example Java 17 configuration:

```bash
ES_JAVA_HOME=/usr/lib/jvm/java-17-openjdk
```

Example Java 21 configuration:

```bash
ES_JAVA_HOME=/usr/lib/jvm/java-21-openjdk
```

Validate and restart during approved maintenance:

```bash
# Verify configured path
grep -E '^[[:space:]]*ES_JAVA_HOME=' /etc/sysconfig/elasticsearch

# Restart Elasticsearch and verify service state and logs
systemctl restart elasticsearch
systemctl status elasticsearch --no-pager
journalctl -u elasticsearch -b --no-pager -n 100
```

- Leave `ES_JAVA_HOME` unset to use the bundled JDK when no requirement exists to use the RHEL JDK.
- Use a supported, approved Java LTS release when overriding the bundled JDK.
- Use stable major-version paths, not fully versioned RPM directories.
- Restart Elasticsearch after JDK updates; a running JVM does not adopt an updated JDK.
- Use approved rolling maintenance for multi-node clusters; do not restart all nodes simultaneously.
- Confirm Elasticsearch release, plugins, and application compatibility before changing Java versions.

## Kibana

Kibana does **not** use Java and has no `ES_JAVA_HOME` equivalent. It runs on Node.js, and the supported Kibana package includes its required Node.js runtime.

For standard Kibana RPM deployments:

- Do not set `JAVA_HOME` or `ES_JAVA_HOME` for Kibana.
- Do not manage Kibana's Node.js runtime through RHEL `alternatives`.
- Do not replace Kibana's package-provided Node.js runtime with a separately maintained system Node.js installation.
- Keep Kibana and Elasticsearch at compatible Elastic Stack versions.

```bash
# Service status and logs
systemctl status kibana --no-pager
journalctl -u kibana -b --no-pager -n 100

# Compare installed Kibana and Elasticsearch versions
rpm -q kibana
rpm -q elasticsearch
```

## Troubleshooting

| Check | Command |
|---|---|
| List all alternative selections | `alternatives --get-selections` |
| Inspect Java alternatives | `alternatives --display java` |
| Interactively switch Java | `alternatives --config java` |
| Verify active `java` path and version | `readlink -f "$(command -v java)"` and `java -version` |
| List available Java homes | `ls -ld /usr/lib/jvm/java-*-openjdk*` |
| Find `java` binaries under `/usr/lib/jvm` | `find /usr/lib/jvm -maxdepth 3 -type f -name java -print` |
| Check Elasticsearch `ES_JAVA_HOME` | `grep -E '^[[:space:]]*ES_JAVA_HOME=' /etc/sysconfig/elasticsearch` |
| Check Elasticsearch status and logs | `systemctl status elasticsearch --no-pager` and `journalctl -u elasticsearch -b --no-pager -n 100` |
| Check Kibana status and logs | `systemctl status kibana --no-pager` and `journalctl -u kibana -b --no-pager -n 100` |

## Important Tips

- Use `alternatives` for managed generic command links; do not modify managed symlinks manually.
- Package installation registers Java alternatives, but manual selection can prevent a newly installed Java major version from becoming active.
- Use application-specific Java paths when an application must remain on a specific Java major version.
- Prefer Elasticsearch's bundled JDK unless an approved requirement calls for the RHEL JDK.
- When using RHEL Java for Elasticsearch, set `ES_JAVA_HOME` to a stable major-version path and restart Elasticsearch after JDK updates.
- Do not connect Elasticsearch's Java runtime to the global `java` alternatives choice.
- Kibana does not use Java; do not manage its bundled Node.js runtime through alternatives.
- Test alternatives, Java, Elasticsearch, and Kibana changes during approved maintenance and retain a known-good rollback path.

## References

| Topic | Reference |
|---|---|
| Alternatives overview | [Red Hat: Introduction to the alternatives command in Linux](https://www.redhat.com/en/blog/alternatives-command) |
| Configuring OpenJDK 17 on RHEL | [Red Hat build of OpenJDK 17: Configuring OpenJDK on RHEL](https://docs.redhat.com/en/documentation/red_hat_build_of_openjdk/17/html-single/configuring_red_hat_build_of_openjdk_17_on_rhel/index) |
| Installing OpenJDK 17 on RHEL | [Red Hat build of OpenJDK 17: Installing OpenJDK on RHEL](https://docs.redhat.com/en/documentation/red_hat_build_of_openjdk/17/html/installing_and_using_red_hat_build_of_openjdk_17_on_rhel/installing-openjdk-on-rhel_openjdk) |
| Installing Elasticsearch | [Elastic: Install Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/current/install-elasticsearch.html) |
| Configuring Elasticsearch | [Elastic: Configure Elasticsearch](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/configure-elasticsearch) |
| Installing Kibana | [Elastic: Install Kibana](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana) |
| `alternatives` command | `man alternatives` |
| `java` command | `man java` |
| Systemd control | `man systemctl` |
| Journal logs | `man journalctl` |
