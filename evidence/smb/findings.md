# SMB Authentication Assessment

## 1. Service Identification

| Attribute | Observed value |
|---|---|
| Target | 192.168.56.101 |
| Ports | TCP/139 and TCP/445 |
| Service | SMB |
| Server | Samba 3.0.20 |
| Workgroup | WORKGROUP |

Nmap service detection identified SMB services on ports 139 and 445.

The server identification was also observed during SMB share enumeration.

## 2. Authentication Tests

Controlled authentication tests were performed using the lab account.

| Test | Result | Server response |
|---|---|---|
| Valid credentials | Accepted | Share enumeration succeeded |
| Invalid password | Rejected | `NT_STATUS_LOGON_FAILURE` |

The invalid authentication attempt was rejected during session setup.

## 3. Share Enumeration

Authenticated enumeration was performed using `smbclient`.

The following shares were listed:

| Share | Type | Comment |
|---|---|---|
| `print$` | Disk | Printer drivers |
| `tmp` | Disk | oh noes! |
| `opt` | Disk | |
| `IPC$` | IPC | |
| `ADMIN$` | IPC | |
| `msfadmin` | Disk | Home Directories |

The server identified itself as:

```text id="x5sgcj"
metasploitable server (Samba 3.0.20-Debian)
```

## 4. Share Access Verification

A session to the `msfadmin` share was successfully established using valid lab credentials.

The SMB client reported the share path as:

```text id="i6of0a"
\\192.168.56.101\msfadmin\
```

No file upload, download, modification, or deletion was performed.

**Interpretation:** The test confirms that the authenticated account could establish a session to its named share. It does not establish read or write permissions across all listed shares.

## 5. Security Analysis

The server disclosed multiple share names to the authenticated account.

Excessive share exposure can increase the amount of information available to an authenticated user and may create opportunities for unauthorized access if permissions are misconfigured.

The successful connection to the `msfadmin` share confirms access to that share at the session level, but not unrestricted access to its contents.

## 6. Recommendations

- Apply least-privilege access controls to SMB shares.
- Review permissions for each share individually.
- Disable unnecessary shares and services.
- Restrict SMB access to trusted network segments.
- Review legacy Samba versions and plan an upgrade to a supported release.
- Monitor authentication failures and unusual share access.

## 7. Limitations

- Only one known lab account was tested.
- Authentication attempts were manual.
- No automated authentication testing was performed with Medusa.
- File read and write permissions were not tested.
- No file operations were performed.
- No exploitation of Samba vulnerabilities was attempted.

## 8. Assessment Conclusion

The SMB service accepted valid lab credentials and rejected the invalid password. Authenticated enumeration disclosed several shares, and a session to the `msfadmin` share was established.

The assessment did not determine the effective read or write permissions of all listed shares.
