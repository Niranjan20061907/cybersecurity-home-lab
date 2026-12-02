<div align="center">

<img src=".github/banner.svg" width="100%" alt="SafeLine WAF Home Lab: attacker and defender web-security lab on VMware Fusion" />

<img src="https://img.shields.io/badge/attacker-Kali_Linux_ARM-0D1219?style=flat-square&logo=kalilinux&logoColor=00FF9C&labelColor=080B10" alt="Kali Linux ARM" />
<img src="https://img.shields.io/badge/target-Ubuntu_Server_ARM-0D1219?style=flat-square&logo=ubuntu&logoColor=00D9FF&labelColor=080B10" alt="Ubuntu Server ARM" />
<img src="https://img.shields.io/badge/hypervisor-VMware_Fusion-0D1219?style=flat-square&logo=vmware&logoColor=9D7CFF&labelColor=080B10" alt="VMware Fusion" />
<img src="https://img.shields.io/badge/status-in_progress-0D1219?style=flat-square&labelColor=080B10" alt="In progress" />

</div>

## Objective

Build a self-contained lab for **offensive and defensive web security**: attack a deliberately vulnerable web application from Kali, then put a **SafeLine web application firewall** in front of it as a reverse proxy and compare what gets through, what gets blocked, and what shows up in the logs.

## Target architecture

```mermaid
flowchart LR
    subgraph HOST["macOS host · VMware Fusion · NAT network"]
        K["Kali Linux<br/>attacker"] -->|HTTP attacks| W["SafeLine WAF<br/>reverse proxy"]
        subgraph U["Ubuntu Server"]
            W --> A["Apache + PHP"]
            A --> D["DVWA"]
            D --> DB[("MySQL")]
        end
    end
    W -.->|block / alert logs| L["analysis"]

    classDef done fill:#0B2A1F,stroke:#00FF9C,color:#E6EDF3
    classDef todo fill:#161B22,stroke:#3A4350,color:#8B949E
    class K done
    class W,A,D,DB,L todo
```

<sub>Green border: in place · grey: planned.</sub>

## Progress

| Stage | Item | Status |
|---|---|:---:|
| Infrastructure | VMware Fusion | done |
| | Kali Linux (ARM) VM | done |
| | Ubuntu Server (ARM) VM | done |
| | NAT networking between VMs | done |
| | SSH access | done |
| Target stack | Apache | — |
| | PHP | — |
| | MySQL | — |
| | DVWA | — |
| Defence | SafeLine WAF as reverse proxy | — |

## Planned exercises

1. Baseline: run SQL injection, XSS and command-injection attacks against DVWA directly, and record the access logs.
2. Put SafeLine in front of the application and repeat the same attacks.
3. Compare blocked vs. passed requests, tune the rules, and document any bypasses and false positives.

## Skills exercised

Linux administration · virtual networking · Apache · web application security · SQL injection · reverse proxies · web application firewalls

---

<div align="center"><sub><code>01 // SECURITY ENGINEERING</code> · part of <a href="https://github.com/Niranjan20061907">Niranjan K's portfolio</a></sub></div>
