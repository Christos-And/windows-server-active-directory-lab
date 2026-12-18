# Exercise 31 – Employee Offboarding and Remote Session Management

## Objective

Simulate an employee leaving the company by disabling their Active Directory account, ending their active workstation session, and verifying that they cannot sign in again. Troubleshoot remote management, authentication and cached domain logons, then restore the test account.

## Lab environment

| Component | Configuration |
|---|---|
| Domain | `lab.test` |
| Domain controller / management server | SERVER-01 – Windows Server 2025 – 10.10.10.10 |
| Target workstation | PC-02 – Windows 11 Enterprise – 10.10.10.30 |
| Test employee | Sarah Wilson – IT department |
| Workstation OU | Workstations |
| Virtualization | Hyper-V, isolated lab network |

All changes were made in a personal test environment.

## 1. Disable the employee account

In Active Directory Users and Computers (ADUC), navigate to **lab.test > Departments > IT**, right-click the employee and select **Disable Account**.

The initial sign-in attempt was blocked by Windows.

![Initial disabled account sign-in](images/initial-disabled-sign-in.png)

**Important:** Disabling an account does not immediately terminate an existing interactive session. To simulate a more complete workstation offboarding, I also needed to identify and terminate the user's active session remotely.

## 2. Troubleshoot remote management

The initial remote session query (`quser /server:PC-02`) failed with RPC error 1722. DNS resolved PC-02 correctly to 10.10.10.30 using SERVER-01 as the DNS server.

![Initial RPC error and DNS lookup](images/initial-rpc-error-dns-check.png)

The initial attempt to run `Test-NetConnection` in Command Prompt failed because it is a PowerShell command. I opened PowerShell and tested the following ports from SERVER-01:

| Port | Service | Initial result |
|---|---|---|
| TCP 135 | RPC endpoint mapper | Reachable |
| TCP 445 | SMB | Not reachable |
| TCP 5985 | WinRM HTTP | Not reachable |

![Initial TCP port connectivity tests](images/initial-port-connectivity-tests.png)

Ping also timed out in the failed tests. However, DNS resolution and successful TCP 135 connectivity showed that the workstation was not necessarily offline. TCP 135 alone did not establish that the full RPC connection was available.

The remote management policy was created to manage the workstation centrally rather than manually configuring each client.

### Create and link the workstation GPO

1. Create a **Workstations** organizational unit and move PC-02 into it.
2. Open Group Policy Management.
3. Create and link a GPO named `GPO-Workstations-RemoteManagement` to the Workstations OU.

![PC-02 in the Workstations OU](images/workstation-ou-pc02.png)

![Remote management GPO linked](images/remote-management-gpo-linked.png)

### Enable WinRM

**Policy path:**

Computer Configuration > Policies > Administrative Templates > Windows Components > Windows Remote Management (WinRM) > WinRM Service

Enable **Allow remote server management through WinRM**.

![WinRM policy enabled](images/winrm-policy-enabled.png)

### Configure the WinRM service

**Policy path:**

Computer Configuration > Policies > Windows Settings > Security Settings > System Services

Set **Windows Remote Management (WS-Management)** to **Automatic**.

![WinRM service set to Automatic](images/winrm-service-automatic.png)

### Configure the inbound firewall rule

**Policy path:**

Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Windows Defender Firewall with Advanced Security > Inbound Rules

The final custom inbound rule used these settings:

| Setting | Value |
|---|---|
| Action | Allow |
| Protocol | TCP |
| Local port | 5985 |
| Remote port | Any |
| Local address | Any |
| Remote address | 10.10.10.10 (SERVER-01) |
| Profile | Domain |
| Enabled | Yes |

![Firewall scope restricted to the management server](images/winrm-firewall-source-scope.png)

![Final WinRM inbound rule](images/winrm-firewall-rule.png)

The remote address identifies the source of the connection, not the workstation receiving it. Restricting this rule to SERVER-01 reduces exposure. The configuration did not require disabling the firewall or enabling unencrypted WinRM traffic.

### Verify connectivity

A remote Group Policy refresh using `Invoke-GPUpdate` initially failed because the remote scheduled-task management connection was unavailable. A remote RPC-based policy query also failed.

After waiting for workstation policy processing, I tested the connection again from SERVER-01:

```powershell
Test-NetConnection PC-02.lab.test -Port 5985
Test-WSMan -ComputerName PC-02.lab.test -Authentication Kerberos
```

Observed results:

```text
ComputerName     : PC-02.lab.test
RemoteAddress    : 10.10.10.30
RemotePort       : 5985
SourceAddress    : 10.10.10.10
TcpTestSucceeded : True
```

WinRM returned a valid WS-Management response with Microsoft as the product vendor and Stack version 3.0 using explicit Kerberos authentication.

![Successful TCP 5985 test and authenticated WinRM response](images/winrm-connectivity-verified.png)

The subsequent remote PowerShell session query confirmed that PowerShell remoting was working.

## 3. Re-enable the test employee and establish a session

Re-enable the account in ADUC to simulate a signed-in employee.

![Test account enabled](images/ad-account-enabled.png)

The previously recorded password was rejected. I checked the domain controller Security log and found Kerberos authentication failure events (Event ID 4771).

![Kerberos authentication failures](images/kerberos-event-4771.png)

The observed failure code was `0x18`, indicating invalid pre-authentication information, commonly caused by an incorrect password. I reset the test account password and successfully signed in on PC-02. No password is included in this documentation.

## 4. Identify and terminate the active session

From SERVER-01, remotely query PC-02:

```powershell
Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { quser }
```

The employee was signed in to the console with session ID **2**, in the Active state.

I disabled the account again and confirmed that the existing session remained active. I then used the actual session ID to end the session:

```powershell
Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock { logoff 2 }
```

![PC-02 returned to the sign-in screen](images/remote-logoff-sign-in-screen.png)

Running the session query again returned:

```text
No User exists for *
```

This indicated that no user sessions were reported. It was not a WinRM connectivity failure.

## 5. Investigate cached domain logons

Unexpectedly, the disabled employee was able to sign in again after the remote logoff.

I verified the account was disabled in Active Directory:

```text
Name          Enabled
----          -------
Sarah Wilson    False
```

![Disabled account in Active Directory](images/ad-account-disabled.png)

The workstation Security log contained a successful sign-in event (Event ID 4624) with **Logon Type 11 – CachedInteractive**. This showed that Windows authenticated the interactive sign-in with cached domain credentials rather than contacting the domain controller for that sign-in.

The following checks were performed on PC-02 through PowerShell remoting:

```powershell
Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock {
    nltest /dsgetdc:lab.test /force
    Test-ComputerSecureChannel -Verbose
}
```

Domain controller discovery succeeded and the secure channel test returned `True` when checked. These results did not establish why Windows had used cached credentials at the earlier sign-in.

I checked the cached logon setting:

```powershell
Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock {
    Get-ItemPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' -Name CachedLogonsCount
}
```

Observed value: **10**.

## 6. Configure a workstation logon security policy

I created a separate GPO named `GPO-Workstations-LogonSecurity` for the Workstations OU.

**Policy path:**

Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options

Open **Interactive logon: Number of previous logons to cache (in case domain controller is not available)**, define the policy and set the value to **0**.

![Cached logon policy set to zero](images/cached-logons-policy-zero.png)

This disables cached domain sign-ins on the targeted workstation. It is a deliberate lab security choice, not a universal recommendation for laptops or other devices that need offline sign-in.

I applied the policy remotely:

```powershell
Invoke-Command -ComputerName PC-02.lab.test -ScriptBlock {
    gpupdate /target:computer /force
}
```

Observed result:

```text
Computer Policy update has completed successfully.
```

The registry setting was checked again and returned **0**.

## 7. Final verification

1. Confirmed the employee's remaining console session (ID 3).
2. Remotely logged off the session using its current ID.
3. Repeated the session query and confirmed no sessions were reported.
4. Attempted to sign in with the disabled domain account.
5. Windows displayed the disabled-account message and rejected the sign-in.

![Final blocked sign-in after the new policy was applied](images/final-disabled-sign-in.png)

Finally, I re-enabled the test account and confirmed that the employee could sign in again.

## Results

| Test | Result |
|---|---|
| Workstation-targeted GPO | Configured |
| WinRM TCP 5985 connectivity | Passed |
| Remote PowerShell commands | Passed |
| Account disable verification | Passed |
| Remote session termination | Passed |
| Cached logon investigation | Completed |
| Cached logon setting changed from 10 to 0 | Verified |
| Disabled account sign-in after policy | Blocked |
| Re-enabled account sign-in | Successful |

## Lessons learned

- Disabling an AD account and terminating an active Windows session are separate operations.
- A workstation can use cached credentials for an interactive domain sign-in under certain conditions.
- Group Policy may take time to reach a workstation; a failed ping alone does not establish that it is offline.
- WinRM requires an appropriate listener, running service, firewall access and authorization.
- Event Viewer helps distinguish a password failure from a cached sign-in.
- Scope policies and firewall rules narrowly rather than applying unnecessary changes to the whole domain.
- Session IDs change; always query them before logging a user off.

## Production considerations

Before using these settings in a real organization, confirm the approved offboarding procedure and ensure unsaved user work is handled appropriately. Other services, existing tokens, VPN sessions and cloud accounts may need separate revocation. This exercise tested Windows workstation sign-ins, not all access to organizational resources.

Disabling cached logons can prevent domain users from signing in when no domain controller is reachable. Ensure a suitable local recovery administrator is available before deploying this policy. For a lab rollback, explicitly restore the previous policy value if needed and verify the applied setting; simply unlinking a security policy should not be assumed to undo every setting.

## References

- [Microsoft Learn – Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- [Microsoft Learn – Test-WSMan](https://learn.microsoft.com/powershell/module/microsoft.wsman.management/test-wsman)
- [Microsoft Learn – Invoke-Command](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/invoke-command)
- [Microsoft Learn – logoff](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/logoff)
- [Microsoft Learn – Event 4771](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4771)
- [Microsoft Learn – Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Microsoft Learn – Cached domain logon information](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/cached-domain-logon-information)
- [Microsoft Learn – Interactive logon: Number of previous logons to cache](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/interactive-logon-number-of-previous-logons-to-cache-in-case-domain-controller-is-not-available)
