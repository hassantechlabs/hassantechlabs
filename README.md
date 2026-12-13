<p align="center">
  <img src="./assets/HTL-Avatar.jpg" width="144" alt="HTL hexagonal monogram">
</p>

<h1 align="center">Hassan Tech Labs</h1>
<p align="center"><strong>Real Technology. Practical Solutions.</strong></p>

I'm Hassan, an IT leader in Chicago. I use my home lab to troubleshoot Windows and Linux systems, automate routine checks, and turn what I learn into practical tutorials.

![PowerShell](https://img.shields.io/badge/PowerShell-2457A6?style=flat-square) ![Windows](https://img.shields.io/badge/Windows-006B80?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-25344A?style=flat-square) ![Networking](https://img.shields.io/badge/Networking-11675E?style=flat-square) ![Cybersecurity](https://img.shields.io/badge/Cybersecurity-574286?style=flat-square)

## Inside the lab

| Question I work on | How I investigate |
| --- | --- |
| What happened before a Windows restart? | I use PowerShell to build a timeline from the System log and compare it with crash reports. |
| Is a connection problem related to DNS? | I compare name lookups with connectivity tests and review the queries in AdGuard Home. |
| How do I track changes across the network? | I use LibreNMS to follow device availability and interface traffic across VLANs. |
| Which backups are available for recovery? | I review Restic snapshots against my daily, weekly, and monthly retention plan. |

## Try it in PowerShell

**When did Windows last start?** Open PowerShell on a Windows PC and run this read-only check.

```powershell
$os = Get-CimInstance -ClassName Win32_OperatingSystem
$os | Select-Object Caption, LastBootUpTime
```

`Caption` shows the Windows edition. `LastBootUpTime` gives you a starting point for reviewing the System log in Event Viewer. If you're investigating an unexpected restart, look at the events just before that time.

## Background

I hold an M.S. in Cybersecurity Management and am pursuing an MBA at the University of Illinois Springfield. Hassan Tech Labs is my independent portfolio and teaching space.

[Watch Hassan Tech Labs on TikTok](https://www.tiktok.com/@hassantechlabs) · Have a troubleshooting question? Suggest a tutorial in the comments.
