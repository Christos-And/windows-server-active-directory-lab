# Exercise 31 – PowerShell Quick Reference

Run these commands from the management server with the necessary administrative permissions. Replace the example hostname and session ID with the actual values for your lab.

| Task | Command |
|---|---|
| Check DNS resolution | `nslookup PC-02.lab.test 10.10.10.10` |
| Check RPC endpoint mapper | `Test-NetConnection PC-02.lab.test -Port 135` |
| Check SMB connectivity | `Test-NetConnection PC-02.lab.test -Port 445` |
| Check WinRM port | `Test-NetConnection PC-02.lab.test -Port 5985` |
| Check WinRM response | `Test-WSMan -ComputerName PC-02.lab.test -Authentication Kerberos` |
| Query signed-in users | `Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { quser }` |
| End session ID 2 | `Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { logoff 2 }` |
| Refresh workstation policy | `Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { gpupdate /target:computer /force }` |
| Check domain controller discovery | `Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { nltest /dsgetdc:lab.test /force }` |
| Check domain secure channel | `Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { Test-ComputerSecureChannel -Verbose }` |

## Check the account status

Replace the placeholder with the actual test account's AD logon name.

```powershell
Get-ADUser -Identity '<employee-samaccountname>' | Select-Object Name, Enabled
```

## Check cached logons

```powershell
Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock {
    Get-ItemPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' -Name CachedLogonsCount
}
```

- **10** – observed original value in the lab.
- **0** – cached domain logons disabled after applying the policy.

## Remember the concepts, not every command

Run PowerShell cmdlets in PowerShell, not Command Prompt. A successful test of one TCP port does not prove that other services are reachable.

- **Test-NetConnection**: Is the TCP port reachable?
- **Test-WSMan**: Does WinRM respond?
- **Invoke-Command**: Execute a command on a remote computer.
- **quser**: Who is signed in, and what is their session ID?
- **logoff**: End the selected session. Verify the ID first; unsaved work can be lost.
- **gpupdate**: Refresh Group Policy.
- **Get-ADUser**: Read an Active Directory user object.

## Useful event IDs

| Event ID | Meaning |
|---|---|
| 4771 | Kerberos pre-authentication failure; code 0x18 indicates invalid pre-authentication information |
| 4624 | Successful logon; logon type 11 indicates CachedInteractive |
