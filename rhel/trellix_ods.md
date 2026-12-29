---
layout: default
title: Trellix On-Demand Scans
parent: RHEL
nav_order: 3
permalink: /rhel/trellix-on-demand-scans/
---

# Trellix On-Demand Scans

This page documents how to manage, monitor, and review Trellix Endpoint Security on-demand scan (ODS) tasks on Red Hat Enterprise Linux (RHEL) 8–10 systems.

> **Scope:** RHEL 8–10 systems using Trellix Endpoint Security (`/opt/McAfee/ens/tp/bin/mfetpcli`).  
> **Workflow:** Commands that create, modify, start, or stop scan tasks are assumed to run from a root shell. Start an approved administrative session with `sudo -i` before running state-changing commands.

## Trellix Command-Line Utility

The Trellix Threat Prevention command-line utility is typically located at:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli
```

For brevity, the examples on this page use the full path.

List configured tasks:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --listtasks
```

Example output:

```text
---------------------------------------------------------------------------------------------------------------------------------------
|Index  Task Name                                  Task Type                     Task Status     Last Run                              |
---------------------------------------------------------------------------------------------------------------------------------------
|1      quick scan                                 ODS                           Not Started     Mon Jul 13 16:52:35 2026              |
|2      full scan                                  ODS                           Running         Fri Oct  2 11:44:58 2026              |
|3      Default Client Update task                 DAT and Engine Update         Completed       Fri Oct  2 00:15:01 2026              |
---------------------------------------------------------------------------------------------------------------------------------------
```

{: .warning }
> Task indexes are local to each server and can change when tasks are added or removed. Do not assume that a task uses the same index on every RHEL server.

## View an On-Demand Scan Task

Use the task index to view its configuration.

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --showtask --index <task-index>
```

Example:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --showtask --index 2
```

Review the following settings before starting or modifying a scan:

- Scan paths
- Scan subfolders
- Compressed archive scanning
- Scan-cache usage
- Exclusions
- Primary and secondary remediation actions
- Maximum CPU limit
- Scan time limit
- Global Threat Intelligence (GTI) status, if enabled by approved policy

{: .warning }
> A task configured with `clean` as its primary action and `delete` as its secondary action can modify or remove files. Confirm the target path, exclusions, data-owner approval, and recovery options before running a remediation-enabled scan.

## Start or Stop an Existing ODS Task

Start an existing scan task:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --runtask --index <task-index>
```

Example:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --runtask --index 2
```

Stop a running scan task:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --stoptask --index <task-index>
```

Example:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --stoptask --index 2
```

Verify task status after starting or stopping a task:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --listtasks
```

{: .warning }
> Stopping a scan produces an incomplete result set. Record the reason for stopping the task and rerun it when operationally appropriate.

## Identify an ODS Task by Name

Use the following command to display the index, task name, type, status, and last-run time for an ODS task by name.

```bash
TaskName='full scan'

/opt/McAfee/ens/tp/bin/mfetpcli --listtasks |
awk -F'|' -v task="$TaskName" '
function trim(value) {
    gsub(/^[[:space:]]+|[[:space:]]+$/, "", value)
    return value
}
$0 ~ /^\|/ {
    index = trim($2)
    name = trim($3)
    type = trim($4)
    status = trim($5)
    last_run = trim($6)

    if (name == task && type == "ODS") {
        printf "Index: %s\nTask: %s\nType: %s\nStatus: %s\nLast Run: %s\n", index, name, type, status, last_run
    }
}'
```

Change the value of `TaskName` to match the desired ODS task.

## Create a Targeted ODS Task

Use a targeted scan task when scanning a specific directory, such as a repository artifact path, staging directory, file share mount point, or other location requiring investigation.

The following example creates a task that scans a specified directory and all subdirectories.

```bash
TaskName='targeted_artifact_scan'
ScanPath='/path/to/scan'

/opt/McAfee/ens/tp/bin/mfetpcli --addodstask \
    --name "$TaskName" \
    --scanpaths "$ScanPath" \
    --scanlocaldrives disable \
    --scansubfolders enable \
    --scantmpfolders disable \
    --scannetworkdrives disable \
    --usescancache enable \
    --primaryaction clean \
    --secondaryaction delete \
    --setmaxcpulimit 100 \
    --state enable
```

If GTI is enabled and approved for the environment, add the `--gti` option:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --modifyodstask \
    --index <task-index> \
    --gti
```

{: .note }
> RHEL systems without approved external connectivity may not be able to use GTI. Follow local endpoint-security policy before enabling it.

List tasks to identify the index assigned to the new task:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --listtasks
```

View the new task configuration:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --showtask --index <task-index>
```

Start the targeted scan:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --runtask --index <task-index>
```

## Modify Scan Paths

Update a task to scan one directory:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --modifyodstask \
    --index <task-index> \
    --scanpaths "/path/to/scan"
```

Update a task to scan multiple directories:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --modifyodstask \
    --index <task-index> \
    --scanpaths "/path/to/scan-one,/path/to/scan-two"
```

Verify the revised task configuration:

```bash
/opt/McAfee/ens/tp/bin/mfetpcli --showtask --index <task-index>
```

{: .note }
> Verify that each path is correct before starting a scan. A broad scan of large repository, archive, backup, or artifact directories can consume significant CPU, disk I/O, and elapsed time.

## Monitor an Active Scan

### ODS Activity Log

When the ODS Activity Log is enabled, Trellix writes detailed real-time scan activity to:

```text
/var/McAfee/ens/log/tp/mfeodsactivity.log
```

Unlike high-level scan summaries, this log can show individual file operations, scan-engine state changes, exclusions, detection events, and read or scan errors.

Typical entries may include:

| Event Type | Information Captured |
|---|---|
| Scan initialization | Task startup, scan-engine information, and DAT definitions in use. |
| File scanning | Files and directories currently being inspected. |
| Archive extraction | Nested-file processing within supported archive types. |
| Detections and actions | Threat name, affected path, and the configured action taken. |
| Exclusions | Paths, files, or file types skipped by scan policy. |
| Errors | Read failures, permissions issues, missing paths, or scan-engine errors. |
| Scan completion | Scan duration, files scanned, skipped files, detections, and errors. |

Monitor the activity log in real time:

```bash
tail -F /var/McAfee/ens/log/tp/mfeodsactivity.log
```

Use `Ctrl+C` to stop viewing the log without stopping the scan.

{: .note }
> `tail -F` is preferred over `tail -f` because it continues following the log if it is rotated or recreated.

## Review Archived ODS Results

Completed or stopped ODS tasks create compressed reports under:

```text
/var/McAfee/ens/log/tp/odsreport/archive/
```

Archive names typically include the ODS task name and a timestamp, for example:

```text
<task-name>-<YYYY-MM-DD>T<HH:MM:SS>_<microseconds>.zip
```

List the available archives:

```bash
ls -lh /var/McAfee/ens/log/tp/odsreport/archive/
```

List the most recent archives first:

```bash
ls -lt /var/McAfee/ens/log/tp/odsreport/archive/
```

### Extract an Archived Report

Create a protected temporary directory:

```bash
ExtractDir="/var/tmp/trellix-ods-$(date +%Y%m%d-%H%M%S)"

install -d -m 0700 "$ExtractDir"
```

Set the archive path to the report being reviewed:

```bash
Archive='/var/McAfee/ens/log/tp/odsreport/archive/<task-name>-<timestamp>.zip'
```

List the archive contents before extracting it:

```bash
unzip -l "$Archive"
```

Extract the report:

```bash
unzip -q "$Archive" -d "$ExtractDir"
```

List the extracted files:

```bash
find "$ExtractDir" -maxdepth 2 -type f -printf '%p\n' | sort
```

Common report files include:

| File | Description |
|---|---|
| `ods_summary.log` | Final scan summary, including scan duration, scan counts, detections, actions, and errors. |
| `ods_detailed.log` | Detailed activity associated with the completed scan. File contents can vary by Trellix version and scan configuration. |

Review the summary report:

```bash
less "$ExtractDir/ods_summary.log"
```

Review the detailed report, if present:

```bash
less "$ExtractDir/ods_detailed.log"
```

Remove extracted scan data after review and in accordance with local records and incident-handling requirements:

```bash
rm -rf "$ExtractDir"
```

{: .warning }
> Archived reports can contain sensitive file paths, file names, detection details, and system information. Store, share, and dispose of scan results according to applicable handling, access-control, records, and incident-response procedures.

## Respond to a Detection

If Trellix reports a detection, especially one for which cleaning or deletion failed:

1. Record the affected host, scan-task name, detection time, file path, threat name, and action status.
2. Preserve the relevant ODS archive and activity-log entries according to incident-response procedures.
3. Prevent further use or distribution of the affected file, package, artifact, or repository content.
4. Verify whether the configured primary and secondary actions completed successfully.
5. Run a targeted scan of the affected directory and associated content, as authorized.
6. Coordinate containment, remediation, evidence handling, and recovery with the designated cybersecurity or incident-response team.
7. Validate that the affected content is removed, remediated, or otherwise dispositioned before returning it to service.

{: .warning }
> Do not rely solely on a scan status of `No Action`, `Clean Failed`, or `Delete Failed`. These statuses require review and disposition through the approved incident-response process.

## Operational Considerations

- Use targeted scans for large data stores when a full local-drive scan is unnecessary.
- Schedule large scans during approved maintenance windows when possible.
- Monitor disk I/O, CPU usage, and available storage during scans of large repositories or archive collections.
- Validate exclusions before scanning; exclusions can prevent expected content from being inspected.
- Review scan-cache behavior before relying on a scan to inspect unchanged content.
- Confirm that required DAT and engine updates have completed before starting a scan.
- Retain scan archives only as long as required by operational, security, and records-management procedures.
