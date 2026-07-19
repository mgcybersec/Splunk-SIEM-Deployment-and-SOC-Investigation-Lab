# Splunk-SIEM-Deployment-and-SOC-Investigation-Lab
Built a Splunk SIEM home lab using Splunk Enterprise, Universal Forwarder, and a Windows VM. Configured log forwarding, monitored inputs, firewall rules, and TCP 9997; troubleshot connectivity and used SPL to validate ingestion and investigate simulated security incidents.
# Splunk Lab: Universal Forwarder, Windows Firewall & BOTS v3 Troubleshooting

A hands-on lab documenting the setup and troubleshooting of a two-machine Splunk environment: a Windows VM running **Splunk Universal Forwarder** sending logs to a separate laptop running **Splunk Enterprise**, plus exploration of the **BOTS v3** SOC investigation dataset.

## TL;DR

| Item | Details |
|---|---|
| **Lab source host** | Windows VM (`MS11`) running Splunk Universal Forwarder |
| **Splunk receiver** | Separate laptop running Splunk Enterprise |
| **Working receiver** | `192.168.1.94:9997` (TCP) |
| **BOTS v3 fix** | `index=botsv3 earliest=0` (dataset is historical — default time range hides it) |
| **Main lesson** | Forwarder setup, dataset ingestion, and VM monitoring are three *separate* concepts that fail independently |

---

## Table of Contents

- [1. Lab Objective](#1-lab-objective)
- [2. Topology & Traffic Direction](#2-topology--traffic-direction)
- [3. Windows Firewall Configuration](#3-windows-firewall-configuration)
- [4. Network Troubleshooting: Ping vs. Port](#4-network-troubleshooting-ping-vs-port)
- [5. Universal Forwarder Configuration](#5-universal-forwarder-configuration)
- [6. Faulty Forwarding Address — Root Cause & Fix](#6-faulty-forwarding-address--root-cause--fix)
- [7. Test Folder Monitoring & Verification](#7-test-folder-monitoring--verification)
- [8. Searching Received Data](#8-searching-received-data)
- [9. BOTS v3 Dataset Troubleshooting](#9-bots-v3-dataset-troubleshooting)
- [10. Beginner BOTS v3 Investigation Workflow](#10-beginner-bots-v3-investigation-workflow)
- [11. Troubleshooting Checklist](#11-troubleshooting-checklist)
- [12. Glossary](#12-glossary)
- [13. Quick Command Reference](#13-quick-command-reference)

---

## 1. Lab Objective

Configure a Windows VM (`MS11`, VirtualBox) running **Splunk Universal Forwarder** to send logs to a separate physical laptop running **Splunk Enterprise**. Afterward, install and troubleshoot the **BOTS v3** dataset inside Splunk Enterprise for SOC investigation practice.

| Component | Role |
|---|---|
| VM / `MS11` | Splunk Universal Forwarder — sends selected logs/monitored files to Splunk Enterprise |
| Splunk Enterprise laptop | Receives forwarded data on TCP `9997`, hosts Splunk Web on TCP `8000` |
| BOTS v3 | Preloaded historical dataset installed **locally** on the Enterprise laptop — not collected from the VM |

## 2. Topology & Traffic Direction

Data flows one direction only — outbound from the VM to the receiver:

```
MS11 VM (Universal Forwarder)
    │  outbound TCP 9997
    ▼
Splunk Enterprise laptop — receiver 192.168.1.94:9997
    │
    ▼
Splunk Web search results
```

> **Key insight:** the receiver never needs to *initiate* contact with the VM. The only requirement is that the VM can reach the receiver on TCP `9997`.

## 3. Windows Firewall Configuration

A host can respond to `ping` while still blocking a specific TCP port — or block ICMP entirely while forwarding still works fine. Ping and port-level connectivity are unrelated.

| Machine | Rule needed |
|---|---|
| Splunk Enterprise laptop | Allow **inbound** TCP `9997` (receives forwarded logs) |
| MS11 VM | Allow **outbound** TCP `9997` (sends logs) |
| *(optional)* | TCP `8000` — Splunk Web UI |
| *(optional)* | TCP `8089` — Splunk management/API port |
| *(optional)* | Allow ICMP Echo Request if ping replies are expected |

Firewall rule for the receiver:

```powershell
New-NetFirewallRule -DisplayName "Splunk TCP 9997" -Direction Inbound -Protocol TCP -LocalPort 9997 -Action Allow
```

## 4. Network Troubleshooting: Ping vs. Port

The VM could ping the receiver, but not vice versa — which initially looked like a connectivity failure. It wasn't: **ping (ICMP) and Splunk forwarding (TCP/9997) are independent checks.**

**Test TCP connectivity directly** (from the VM):

```powershell
Test-NetConnection 192.168.1.94 -Port 9997
```
Expected: `TcpTestSucceeded : True`

**Confirm the receiver is actually listening** (on the Enterprise laptop):

```powershell
netstat -ano | findstr :9997
```
Expected: `0.0.0.0:9997 LISTENING`

## 5. Universal Forwarder Configuration

**Verify install path** — initial config attempts failed with path errors:

```powershell
Test-Path "C:\Program Files\SplunkUniversalForwarder\bin"
Test-Path "C:\Program Files\Splunk\bin"
Get-ChildItem "C:\Program Files" -Directory | Where-Object {$_.Name -like "*Splunk*"}
```

**CLI login failures** — the `-auth` flag needs the *local forwarder's* credentials, not the Splunk Enterprise Web login:

```powershell
.\splunk.exe add forward-server 192.168.1.94:9997
# — or, non-interactively —
.\splunk.exe add forward-server 192.168.1.94:9997 -auth admin:ActualPassword
```

## 6. Faulty Forwarding Address — Root Cause & Fix

The forwarder had **two configured destinations** — one correct and active, one stale and inactive:

```
Active forwards:              192.168.1.94:9997   ✅ correct receiver
Configured but inactive:      192.168.1.25:9997   ❌ stale/incorrect
```

The `.25` address was likely a leftover from installer input, a copied adapter IP, or a prior DHCP lease.

**Fix:**

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
.\splunk.exe remove forward-server 192.168.1.25:9997
.\splunk.exe restart
.\splunk.exe list forward-server
```

Expected final state:
```
Active forwards:              192.168.1.94:9997
Configured but inactive:      None
```

## 7. Test Folder Monitoring & Verification

Created a test log to confirm the forwarder actually ships data end-to-end:

```powershell
mkdir C:\splunk-test
echo hello-from-ms11-vm > C:\splunk-test\test.log
.\splunk.exe add monitor C:\splunk-test
.\splunk.exe restart
```

Verify in Splunk Enterprise:
```spl
index=* hello-from-ms11-vm
```

### ⚠️ The forwarder does not monitor the entire PC

Installing the Universal Forwarder only makes a host **capable** of forwarding — it doesn't watch anything by default.

```
Forwarder installed    = capable of sending logs
Forward-server set     = knows WHERE to send logs
Inputs configured      = knows WHAT logs to collect
```

```powershell
.\splunk.exe list monitor                    # what's currently monitored
.\splunk.exe btool inputs list --debug       # detailed input config
```

## 8. Searching Received Data

Splunk Search shows data **already received** — it can't reveal configured monitors that haven't produced events yet. Use the forwarder CLI for config, Search for actual events.

| Field | Meaning |
|---|---|
| `index` | Storage bucket for events (`main`, `_internal`, `botsv3`, …) |
| `source` | File path, directory, or log source |
| `host` | Machine that generated/sent the event |
| `sourcetype` | Splunk's classification of the log format |
| `earliest=0` | Search from the earliest available event, ignoring the time picker |

```spl
| eventcount summarize=false index=*
| stats sum(count) as events by index
| sort - events
```

```spl
index=* earliest=0
| stats count by host
| sort - count
```

```spl
index=* earliest=0
| stats count by index host source sourcetype
| sort - count
```

### 8.1 Searching file paths

Use `source=`, never `index=`, for file/directory paths:

```spl
index=* source="C:\\splunk-test\\test.log" earliest=0
index=* source="C:\\splunk-test\\*" earliest=0
index=* source="*splunk-test*" earliest=0
```

## 9. BOTS v3 Dataset Troubleshooting

BOTS v3 appeared under Apps in Splunk Web, but searches initially returned **0 events**.

| Item | Details |
|---|---|
| Location | Installed locally on the **Enterprise laptop**, not the VM |
| Purpose | Historical SOC investigation dataset — not live VM data |
| Symptom | `index=botsv3` returned nothing with the time picker on "Last 24 hours" |
| Fix | `index=botsv3 earliest=0`, or set the time picker to **All time** |

### 9.1 Root Cause

BOTS v3 events are old. Splunk filters by `_time`, so a "Last 24 hours" window silently excludes historical data that is otherwise present and correctly indexed.

```spl
❌ Too narrow:              index=botsv3
✅ Correct for historical:  index=botsv3 earliest=0
```

### 9.2 Searching ≠ Monitoring

Searching BOTS v3 doesn't trigger new data collection — the dataset was already fully loaded at install time. `earliest=0` just widens the *view* into data that already exists.

### 9.3 Exploration Searches

```spl
index=botsv3 earliest=0 | stats count by sourcetype | sort - count
index=botsv3 earliest=0 | stats count by host | sort - count
index=botsv3 earliest=0 | stats count by source | sort - count
index=botsv3 earliest=0 | table _time host sourcetype source
index=botsv3 earliest=0 | timechart span=1h count
```

## 10. Beginner BOTS v3 Investigation Workflow

1. Confirm events are visible: `index=botsv3 earliest=0`
2. List sourcetypes present
3. List hosts in the simulated environment
4. List sources logs came from
5. `timechart` to see when activity occurred
6. Investigate specific terms (failed login, powershell, download, malware)

```spl
index=botsv3 earliest=0 fail* OR failed OR failure
| table _time host source sourcetype user src_ip dest_ip action
```

```spl
index=botsv3 earliest=0 powershell
| table _time host user process command_line
```

```spl
index=botsv3 earliest=0 download OR downloaded OR wget OR curl
| table _time host src_ip dest_ip url user
```

## 11. Troubleshooting Checklist

- [ ] Confirm Splunk Enterprise laptop IP with `ipconfig`
- [ ] Confirm receiving port `9997` is enabled in Splunk Web
- [ ] Confirm Windows Firewall allows **inbound** `9997` on the receiver
- [ ] Confirm Windows Firewall allows **outbound** `9997` from the VM
- [ ] `Test-NetConnection <Splunk-IP> -Port 9997` → `TcpTestSucceeded: True`
- [ ] `netstat -ano | findstr :9997` → shows `LISTENING`
- [ ] `.\splunk.exe list forward-server` → correct active forwarder
- [ ] Remove any stale/inactive forward-server entries
- [ ] `.\splunk.exe list monitor` → confirms correct folder/log source
- [ ] Create a test log, confirm it's searchable in Splunk Enterprise
- [ ] Use `source=`, not `index=`, for file paths
- [ ] For historical datasets (e.g. BOTS v3), always use `earliest=0` or **All time**

## 12. Glossary

| Term | Meaning |
|---|---|
| **Universal Forwarder** | Lightweight Splunk component that collects selected logs and forwards them to Splunk Enterprise |
| **Splunk Enterprise** | The server/indexer/search head that receives, indexes, and searches logs |
| **Receiver / Indexer** | The Splunk instance receiving forwarded data, typically on TCP `9997` |
| **Port 9997** | Standard Splunk receiving port for forwarder data |
| **Port 8000** | Default Splunk Web port |
| **Port 8089** | Splunk management/API port |
| **`index`** | Storage bucket for events, e.g. `index=botsv3` |
| **`source`** | Original file path or log source, e.g. `source="*splunk-test*"` |
| **`host`** | System that generated/sent the event, e.g. `host=MS11` |
| **`sourcetype`** | Splunk's classification of the log data format |
| **`_time`** | Event timestamp used by the time picker and time-based searches |
| **`earliest=0`** | Search modifier — search from the earliest available event |
| **`outputs.conf`** | Forwarder config file defining where data is sent |
| **`inputs.conf`** | Config file defining what data is collected/monitored |
| **BOTS v3** | "Boss of the SOC v3" — historical SOC investigation dataset installed locally in Splunk Enterprise |

## 13. Quick Command Reference

<details>
<summary><strong>Click to expand full command/search reference</strong></summary>

**Check VM → Splunk port connectivity**
```powershell
Test-NetConnection 192.168.1.94 -Port 9997
```

**Check receiver is listening**
```powershell
netstat -ano | findstr :9997
```

**Forwarder bin folder**
```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
```

**Add / remove / list forward-server**
```powershell
.\splunk.exe add forward-server 192.168.1.94:9997
.\splunk.exe remove forward-server 192.168.1.25:9997
.\splunk.exe list forward-server
```

**Restart forwarder**
```powershell
.\splunk.exe restart
```

**Create & monitor a test log**
```powershell
mkdir C:\splunk-test
echo hello-from-ms11-vm > C:\splunk-test\test.log
.\splunk.exe add monitor C:\splunk-test
```

**List configured monitors / detailed input config**
```powershell
.\splunk.exe list monitor
.\splunk.exe btool inputs list --debug
```

**Search BOTS v3 (all time)**
```spl
index=botsv3 earliest=0
```

**Search test log text**
```spl
index=* hello-from-ms11-vm
```

**Search a specific file path**
```spl
index=* source="C:\\splunk-test\\test.log" earliest=0
```

**Search a folder path**
```spl
index=* source="*splunk-test*" earliest=0
```

**List received data by source**
```spl
index=* earliest=0 | stats count by source | sort - count
```

**List received data by index/host/source/sourcetype**
```spl
index=* earliest=0 | stats count by index host source sourcetype | sort - count
```

**List BOTS v3 sourcetypes**
```spl
index=botsv3 earliest=0 | stats count by sourcetype | sort - count
```

**List all indexes with data**
```spl
| eventcount summarize=false index=*
| stats sum(count) as events by index
| sort - events
```

</details>

---

*Lab environment: Windows VM (`MS11`) + VirtualBox, Splunk Universal Forwarder → Splunk Enterprise (separate laptop), BOTS v3 dataset.*
