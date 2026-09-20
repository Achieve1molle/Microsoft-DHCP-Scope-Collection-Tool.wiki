Welcome to the DHCP Scope Inventory Toolkit wiki!

# DHCP Scope Inventory Collector Wiki

## Overview

`Collect_DHCP_Scope_Inventory_Rev_092126.ps1` provides a repeatable, non-interactive method for collecting IPv4 DHCP scope configuration and utilization data from multiple Microsoft DHCP servers. The collector is designed for Windows Server 2022 and Windows PowerShell 5.1 environments where the `DhcpServer` module is already installed.

The companion file `DHCP_Server_List_Example_Rev_092126.csv` supplies the list of DHCP servers to query.

## Solution architecture

```mermaid
flowchart LR
    A[Administrator] -->|Runs PowerShell 5.1 collector| B[Collect_DHCP_Scope_Inventory_Rev_092126.ps1]
    C[DHCP_Server_List_Example_Rev_092126.csv] -->|Server names| B

    subgraph Collection[Read-Only Collection Engine]
        B --> D[Validate and deduplicate server list]
        D --> E[Enumerate IPv4 scopes]
        E --> F[Collect scope configuration]
        F --> G[Collect DHCP options and DNS settings]
        G --> H[Collect failover configuration]
        H --> I[Collect lease and availability statistics]
        I --> J[Build normalized scope record]
    end

    subgraph Infrastructure[Microsoft DHCP Infrastructure]
        K[DHCP Server A]
        L[DHCP Server B]
        M[Additional DHCP Servers]
    end

    E <-->|DhcpServer module| K
    E <-->|DhcpServer module| L
    E <-->|DhcpServer module| M

    J --> N[Consolidated Scope Inventory CSV]
    J --> O[Detailed Error CSV]
    N --> P[Compare failover partners]
    N --> Q[Identify unique scopes]
    N --> R[Reporting and reconciliation]
```

## Detailed wire flow

```mermaid
sequenceDiagram
    autonumber
    actor Administrator
    participant Collector as PowerShell Collector
    participant CSV as Server List CSV
    participant DHCP as Current DHCP Server
    participant Results as Consolidated Results
    participant Errors as Error Evidence

    Administrator->>Collector: Start collection
    Collector->>Collector: Import DhcpServer module
    Collector->>CSV: Import server list
    CSV-->>Collector: Return CSV rows
    Collector->>Collector: Select supported header
    Collector->>Collector: Remove blanks and duplicate names

    loop Each DHCP server
        Collector->>DHCP: Get-DhcpServerv4Scope
        alt Scope enumeration succeeds
            DHCP-->>Collector: Return zero or more IPv4 scopes
            loop Each returned scope
                Collector->>DHCP: Get-DhcpServerv4OptionValue
                DHCP-->>Collector: Gateway, DNS, and other options
                Collector->>DHCP: Get-DhcpServerv4DnsSetting
                DHCP-->>Collector: Effective DNS registration settings
                Collector->>DHCP: Get-DhcpServerv4ScopeStatistics -Failover
                alt Failover statistics request succeeds
                    DHCP-->>Collector: Scope and failover-aware statistics
                else Failover statistics request fails
                    Collector->>DHCP: Retry standard scope statistics
                    DHCP-->>Collector: Standard scope statistics
                end
                Collector->>DHCP: Get-DhcpServerv4Failover by ScopeId
                alt Scope belongs to a failover relationship
                    DHCP-->>Collector: Relationship, mode, role, partner, state
                else Scope is not failover enabled
                    DHCP-->>Collector: No relationship
                end
                Collector->>Collector: Normalize returned properties
                Collector->>Collector: Append SourceDhcpServer as final field
                Collector->>Results: Stage scope record
            end
        else Scope enumeration fails
            Collector->>Errors: Record server and error details
        end
    end

    Collector->>Results: Sort by SourceDhcpServer and ScopeId
    Collector->>Results: Export inventory CSV
    opt Errors were recorded
        Collector->>Errors: Export error CSV
    end
    Results-->>Administrator: Scope inventory
    Errors-->>Administrator: Query diagnostics
```

## Components

### PowerShell collector

File:

```text
Collect_DHCP_Scope_Inventory_Rev_092126.ps1
```

Responsibilities:

- Import and validate the server-list CSV.
- Query each unique DHCP server.
- Enumerate every IPv4 scope visible to the running account.
- Retrieve scope configuration, DHCP options, DNS settings, failover details, and scope statistics.
- Preserve the server of origin in `SourceDhcpServer`.
- Export consolidated inventory and error evidence.

### DHCP server-list CSV

File:

```text
DHCP_Server_List_Example_Rev_092126.csv
```

Preferred content:

```csv
DHCPServer
dhcp01.contoso.com
dhcp02.contoso.com
```

Supported headers:

```text
DHCPServer
Server
ComputerName
HostName
Name
```

Only one supported server-name column is required.

### Consolidated inventory CSV

The collector writes one row for every scope returned by every source server. Therefore, a failover-enabled scope can have two rows when both partners are queried.

The final column is always:

```text
SourceDhcpServer
```

This field is the lineage marker used to distinguish partner records and trace each row back to the server that returned it.

### Error CSV

The error file records recoverable query failures without stopping the complete inventory. Review this file after every execution, even when the main CSV was created successfully.

## Installation and preparation

1. Copy the following files into a working directory:

```text
Collect_DHCP_Scope_Inventory_Rev_092126.ps1
DHCP_Server_List_Example_Rev_092126.csv
```

2. Edit `DHCP_Server_List_Example_Rev_092126.csv` and replace the example entries with the required DHCP server names.
3. Confirm the `DhcpServer` module is available:

```powershell
Get-Module -ListAvailable DhcpServer
```

4. Confirm that the running account can query each server:

```powershell
Get-DhcpServerv4Scope -ComputerName dhcp01.contoso.com
```

5. Confirm network and name-resolution connectivity to every listed DHCP server.

## Execution

### Standard execution

```powershell
Set-Location C:\Staging

.\Collect_DHCP_Scope_Inventory_Rev_092126.ps1 `
    -ServerListPath .\DHCP_Server_List_Example_Rev_092126.csv `
    -OutputPath .\DhcpScopeInventory.csv `
    -Verbose
```

### Timestamped output

```powershell
.\Collect_DHCP_Scope_Inventory_Rev_092126.ps1 `
    -ServerListPath .\DHCP_Server_List_Example_Rev_092126.csv
```

### Custom error-log path

```powershell
.\Collect_DHCP_Scope_Inventory_Rev_092126.ps1 `
    -ServerListPath .\DHCP_Server_List_Example_Rev_092126.csv `
    -OutputPath .\DhcpScopeInventory.csv `
    -ErrorLogPath .\DhcpScopeInventory_Errors.csv
```

## Data dictionary

### Core scope fields

- `ScopeId`: Subnet or network address for the scope.
- `ScopeName`: Friendly scope name.
- `ScopeDescription`: Optional scope description.
- `ScopeState`: Active or inactive state.
- `SubnetMask`: Scope subnet mask.
- `StartRange`: Beginning of the configured address range.
- `EndRange`: End of the configured address range.
- `LeaseDuration`: Lease lifetime in `Days.Hours:Minutes:Seconds` format.

Example:

```text
8.00:00:00 = 8 days
```

### DHCP option fields

- `GatewayOption003`: Default gateway.
- `DnsServersOption006`: DNS server list.
- `DnsDomainNameOption015`: DNS suffix or domain name.
- `DnsNbtNodeTypeOption046`: NetBIOS node type when configured.
- `DnsUpdateOption081`: DNS update and FQDN option when exposed.

### DNS behavior fields

- `DnsDynamicUpdates`
- `DnsDeleteDnsRROnLeaseExpiry`
- `DnsUpdateDnsRRForOlderClients`
- `DnsDisableDnsPtrRRUpdate`
- `DnsNameProtection`
- `DnsSettingPolicyName`

These are the effective settings returned for the scope and can include inherited server-level behavior.

### Failover fields

- `FailoverEnabled`
- `FailoverRelationshipName`
- `FailoverMode`
- `FailoverServerRole`
- `FailoverPartnerServer`
- `FailoverState`
- `FailoverReservePercent`
- `FailoverLoadBalancePercent`
- `FailoverMaxClientLeadTime`
- `FailoverStateSwitchInterval`

For Hot Standby, review active and standby roles plus reserve percentage. For Load Balance, review the load-balance percentage reported by each partner.

### Utilization fields

- `CurrentLeasesIssued`
- `CurrentAddressesAvailable`
- `ReservedAddresses`
- `PendingAddresses`
- `TotalAddresses`
- `PercentageInUse`

### Evidence fields

- `CollectedAt`: Collection timestamp.
- `SourceDhcpServer`: Server that returned the record. This is the final column by design.

## Failover reconciliation

A shared scope collected from two partners should normally produce two rows with the same `ScopeId` but different `SourceDhcpServer` values.

Recommended comparison keys:

```text
ScopeId
SubnetMask
FailoverRelationshipName
SourceDhcpServer
```

Recommended partner checks:

1. Confirm that both expected source servers returned the scope.
2. Confirm that the relationship names match.
3. Confirm that both servers report the same failover mode.
4. Confirm that the roles are complementary where applicable.
5. Confirm that both partners identify each other correctly.
6. Confirm that `FailoverState` is healthy, normally `Normal`.
7. Compare subnet, range, lease, gateway, DNS, and state fields for drift.

### Example healthy Hot Standby pair

```text
ScopeId       Mode          Role       State     SourceDhcpServer
10.20.30.0    HotStandby    Active     Normal    DHCP01.contoso.com
10.20.30.0    HotStandby    Standby    Normal    DHCP02.contoso.com
```

### Example condition requiring investigation

```text
ScopeId       Mode          Role       State                        SourceDhcpServer
10.20.30.0    HotStandby    Active     CommunicationInterrupted     DHCP01.contoso.com
```

Conditions requiring review include:

- Scope found on only one expected partner.
- `CommunicationInterrupted` or another non-normal failover state.
- Mismatched relationship names or modes.
- Both partners reporting the same role unexpectedly.
- Different subnet masks, ranges, lease durations, gateways, or DNS settings.

## Unique-scope reporting

The raw inventory intentionally contains one record per scope per source server. Preserve the raw output as evidence.

For a logical unique-scope view, group primarily by:

```text
ScopeId + SubnetMask
```

Do not use only `ScopeName` because names are not guaranteed to be unique. Keep the source records available so any merged result can be traced back to both DHCP partners.

## Troubleshooting

### DHCP module is missing

Symptom:

```text
The specified module 'DhcpServer' was not loaded
```

Action:

- Install the DHCP Server management tools on the collection host.
- Confirm the module with `Get-Module -ListAvailable DhcpServer`.

### Access is denied

Actions:

- Confirm the running account has permission to query the remote DHCP server.
- Test `Get-DhcpServerv4Scope` directly against the affected server.
- Verify that different credentials or constrained delegation are not required.

### Server cannot be contacted

Actions:

- Verify DNS resolution.
- Verify firewall and management connectivity.
- Verify that the DHCP Server service is running.
- Review the generated error CSV for the failed operation and exact message.

### Server returns zero scopes without an error

Actions:

- Confirm the server is expected to host IPv4 scopes.
- Run a direct scope query.
- Confirm that the account has visibility to the expected configuration.
- Verify that the correct server name was entered in the CSV.

### Module import produces excessive verbose output

When the script is launched with `-Verbose`, Windows PowerShell can display verbose messages for functions imported by the DHCP module. These messages are informational and do not indicate a failure. The meaningful collection messages begin with server and scope processing activity.

### Blank values in the output

A blank value can be valid. Common examples include:

- `FailoverLoadBalancePercent` for Hot Standby.
- `FailoverReservePercent` for Load Balance.
- Optional DHCP options that are not configured.
- DNS policy names when no policy applies.
- Failover fields for standalone scopes.

Investigate a blank only when the setting is expected for that specific scope or relationship.

## Validation checklist

### Before execution

- [ ] Windows PowerShell 5.1 is being used.
- [ ] `DhcpServer` module is installed.
- [ ] Input CSV contains a supported header.
- [ ] Every required DHCP server is listed.
- [ ] Both failover partners are listed where partner comparison is required.
- [ ] Name resolution and network access have been validated.
- [ ] The running account has sufficient read permissions.

### After execution

- [ ] Consolidated inventory CSV was created.
- [ ] Expected DHCP servers appear in `SourceDhcpServer`.
- [ ] Expected scope count is reasonable.
- [ ] Error CSV was reviewed if present.
- [ ] Matching failover scopes were found on both partners.
- [ ] Non-normal failover states were investigated.
- [ ] Raw output was retained before deduplication or transformation.

## Read-only operating model

The collector is intended to retrieve configuration and statistics only. The documented workflow does not perform DHCP scope creation, deletion, activation, deactivation, failover replication, or relationship modification.

Production use should still follow applicable source-control, security-review, and operational change-control standards.
