# AD Attack Chain Training

An advanced, hands-on **Active Directory attack chain** training ("game") for the
[CyberRangeCZ Platform](https://cyberrangecz.github.io) — the successor to the
[library-demo-training](https://github.com/cyberrangecz/library-demo-training),
aimed at students who already know their way around Linux and networking.

Starting from a single leaked low-privileged credential, students walk a full
red-team progression against a small Windows domain (`corp.local`):

1. **Domain Enumeration** — SMB enumeration with leaked `intern` credentials, discovery of a hidden share
2. **Kerberoasting** — request a TGS for an SPN-holding account and crack it offline (impacket + hashcat `-m 13100`)
3. **Lateral Movement** — WinRM/SMB access to a domain-joined workstation with the cracked credentials
4. **Local Privilege Escalation** — misconfigured service with an unquoted, writable binary path → SYSTEM
5. **Attack Path Mapping** — discover a `GenericAll` ACL between two domain accounts (bloodyAD `get writable`)
6. **Account Takeover and DCSync** — reset the protected account's password and replicate domain secrets (impacket-secretsdump)
7. **Pass the Hash** — authenticate to the domain controller using only the dumped NTLM hash

Plus a TEST and a QUESTIONNAIRE assessment level. Estimated duration: ~95 minutes.

## Disclaimer

This game is for educational purposes only. The techniques taught here are used by
real attackers, but the sandbox is a fully isolated lab. Do not point these
techniques at networks you do not own or have written permission to test.

## Topology

| Host | Role | Image | Flavor | IP |
|------|------|-------|--------|----|
| `attacker` | Attack workstation | `Kali-Linux-RedTeam-Workstation-v1.0` | `mcte.webdashboard` | 192.168.50.23 |
| `dc` | Domain controller **DC01.corp.local** | `Windows-DomainController` | `mcte.domain-controller` | 192.168.40.10 |
| `member` | Workstation **WS01.corp.local** | `Windows-User-Workstation-SSH4` | `crczp.medium` | 192.168.40.20 |
| `router` | Router | `debian-12-x86_64` | `standard.small` | — |

Networks: `corp-switch` (192.168.40.0/24, not directly accessible by the user —
everything is done from Kali) and `attacker-switch` (192.168.50.0/24).

### Lab credentials (fixed, disposable)

| Account | Password | Notes |
|---------|----------|-------|
| `CORP\intern` | `Password123` | handed to students in level 3 |
| `CORP\sqlservice` | `password1` | Kerberoast target, SPN `MSSQLSvc/DC01.corp.local:1433` |
| `CORP\svc_backup` | `Backup1nt!` | students reset it via GenericAll; holds DCSync rights |
| `Administrator` | `LabAdmin#2025` | NTLM `DF3B6C24A2E0D168C52865F45FCA9C58` — the level 8 answer |
| DSRM (Safe Mode) | `DirSafe#2025` | only for lab maintenance |

The flags (`member_flag`, `privesc_flag`, `domain_flag`) are **APG variables** —
randomized per sandbox by the platform and placed by provisioning
(see [variables.yml](variables.yml)).

## Repository layout

```
├── topology.yml          # hosts, networks, mappings
├── training.json         # levels, solutions, hints, MITRE mappings, assessments
├── variables.yml         # APG variables (flags injected at sandbox creation)
└── provisioning/
    ├── playbook.yml      # per-host provisioning entry point
    ├── requirements.yml  # ansible.windows / community.windows collections
    └── roles/
        ├── ad-dc/          # promotes DC01, creates accounts/SPN/ACLs, FINANCE$ share, domain flag
        ├── ad-member/      # joins WS01 to the domain, plants LabSync misconfig + flags
        └── attacker-tools/ # Kali: netexec, hashcat, impacket, pywerview, bloodyAD, wordlists
```

## Wazuh monitoring

Provisioning enrolls `dc`, `member`, `attacker`, and `router` as uniquely named
Wazuh agents. All four images must have the manager-compatible Wazuh agent
pre-installed; provisioning validates the Linux package and required agent
files before enrollment.

The sandbox management router forwards only TCP 1514 (agent events) and 1515
(agent enrollment) to the configured manager address. Enrollment follows the
manager's current no-password authd configuration, so keep this path restricted
to the isolated training network. Agent names include the sandbox ID; the
manager may retain disconnected records after a sandbox is removed.

## Deploying

1. Upload `topology.yml`, `training.json` and `variables.yml` following the
   platform's [training documentation](https://docs.platform.cyberrange.cz).
2. The platform runs `provisioning/playbook.yml` with
   `provisioning/requirements.yml` installed first (`ansible-galaxy collection install -r requirements.yml`).

### Assumptions / things to verify on your deployment

- **Windows management**: the topology uses `Windows-DomainController`
  (`mgmt_user: Administrator`) and `Windows-User-Workstation-SSH4`
  (`mgmt_user: labadmin`). Both are managed over SSH (the platform default).
  Do not point `member` at the older `Windows-User-Workstation` image: it has
  no inbound TCP/22 firewall rule, so the platform reboot after rename times out.
  Older `-SSH*` images still have Windows Update enabled and can hang on the
  update screen after provisioning; `-SSH4` has it disabled.
- **Windows provisioning**: the AD roles use `ansible.windows` over SSH.
  Students later use WinRM (port 5985) from the attacker to WS01; the member
  role enables that listener and opens the firewall.
- **Flavors**: AD DS uses `mcte.domain-controller`, the Windows workstation uses
  `crczp.medium`, and the attacker uses `mcte.webdashboard`. Adjust these names
  to the flavors available in your deployment.
- **WAN**: a `wan` section is declared (like `library-junior-hacker`) so the
  attacker can `pip install` during training. Remove it for a fully offline lab.
- **MITRE keys**: sub-technique keys (e.g. `TA0006.T1558.003`) are used; if the
  platform only accepts parent techniques, drop the suffix (e.g. `TA0006.T1558`).

## MITRE ATT&CK coverage

| Level | Technique(s) |
|-------|--------------|
| Domain Enumeration | T1087 Account Discovery, T1135 Network Share Discovery |
| Kerberoasting | T1558.003 Steal or Forge Kerberos Tickets: Kerberoasting |
| Lateral Movement | T1021.002/.006 Remote Services: SMB/Windows Admin Shares, WinRM |
| Local Privilege Escalation | T1574.009 Unquoted Path, T1078 Valid Accounts |
| Attack Path Mapping | T1087.002 Domain Account Discovery, T1592 Gather Victim Host Info |
| Account Takeover + DCSync | T1098 Account Manipulation, T1003.006 OS Credential Dumping: DCSync |
| Pass the Hash | T1550.002 Use Alternate Authentication Material: Pass the Hash |

## Blue-team notes (for instructors)

- **Kerberoasting**: Event 4769 with RC4 encryption (0x17) for non-machine accounts.
- **DCSync**: Event 4662 with property `1131f6aa-...` / `1131f6ad-...` on the domain object.
- **ACL abuse**: monitor `Get-Acl`-style LDAP reads and unexpected password resets (Event 4723/4724).
- **Pass the hash**: Event 4624 type 3 with NTLM for privileged accounts.

## License

MIT — see [LICENSE](LICENSE).