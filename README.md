# Nmap-on-Windows

## 1. Install Nmap (Ncat comes with it)

**Option A: winget (quickest).** Open PowerShell as Administrator and run:

```powershell
winget install --id Insecure.Nmap -e
```

**Option B: the manual installer.** Download the latest `nmap-<version>-setup.exe` from https://nmap.org/download.html and run it.

During setup:
- Leave **Ncat** ticked. It's on by default.
- Let it install **Npcap** when it asks. Nmap needs Npcap for raw scans like `-sS` and `-sU`. Ncat doesn't need it.
- The free Npcap installer won't run silently, so even the winget install may open a setup window. Click through it.

## 2. Open a new terminal

The installer adds `C:\Program Files (x86)\Nmap` to your PATH, but windows that were already open won't see it. Close PowerShell, open a new one, and check:

```powershell
ncat --version
nmap --version
```

If you still get "not recognized", use the full path:

```powershell
& "C:\Program Files (x86)\Nmap\ncat.exe" --version
```

## 3. Use Ncat

**Check whether a port is open (what you were trying to do):**
```powershell
ncat -vz 172.35.132.65 8388
```
- `Connected to 172.35.132.65:8388` means the port is open.
- `Connection refused` means the host is up but nothing is listening on that port.
- `TIMEOUT` means a firewall is probably dropping the traffic.

**Give up sooner:**
```powershell
ncat -vz -w 3 172.35.132.65 8388
```

**UDP check:**
```powershell
ncat -vzu 172.35.132.65 8388
```
UDP checks can be misleading: no reply doesn't prove the port is open.

**Grab a banner or talk to a service by hand:**
```powershell
ncat -v 172.35.132.65 8388
```

**Listen locally, for testing in the other direction:**
```powershell
ncat -lvnp 8388
```

## 4. Confirm with Nmap

Ncat can tell you if a port is open. Nmap can also tell you what's running on it:

```powershell
nmap -Pn -p 8388 172.35.132.65          # TCP state
nmap -Pn -sV -p 8388 172.35.132.65      # try to identify the service
nmap -Pn -sU -p 8388 172.35.132.65      # UDP (run as Administrator)
```

`-Pn` skips the ping check. Use it when the host blocks ICMP; otherwise Nmap may wrongly report the host as down.

Windows Defender sometimes flags `ncat.exe` as a hacking tool and quarantines it. If `ncat` disappears after you install it, add an exclusion for the Nmap folder.
