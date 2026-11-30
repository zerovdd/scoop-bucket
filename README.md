# ZeroVDD Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for [ZeroVDD](https://zerovdd.dev) (zerovdd), a Windows 11 UMDF 2 / IddCx 1.10 Virtual Display Driver, Session-0 service, CLI, and native Win32 tray companion written in Rust.

## Install

```powershell
scoop bucket add zerovdd https://github.com/zerovdd/scoop-bucket
scoop install zerovdd/zerovdd
```

Because Scoop runs without elevation, register the UMDF virtual display driver afterwards from an **elevated Administrator** PowerShell prompt:

```powershell
zerovdd setup install --inf "$(scoop prefix zerovdd)\driver\zerovdd.inf"
```

For unattended installation including the Session-0 `zerovdd-svc` Windows service, use the signed MSI from [GitHub Releases](https://github.com/zerovdd/zerovdd/releases) or `winget install ZeroVDD.ZeroVDD`.