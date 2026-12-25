# Authentication Security Assessment — Final Report

## 1. Executive Summary

A controlled authentication security assessment was conducted against an intentionally vulnerable virtual machine running FTP, a web application (DVWA), and SMB services.

The assessment evaluated authentication behavior, service exposure, and access to resources following successful authentication.

Three main observations were identified:

1. FTP control and data connections were reported as plaintext.
2. DVWA accepted its default lab credentials.
3. SMB authenticated enumeration disclosed multiple available shares.

Invalid credentials were rejected by all three tested services.

The assessment was limited to an isolated lab environment. No evidence of compromise or malicious activity was established.

## 2. Scope and Environment

| Component | Description |
|---|---|
| Assessment machine | Kali Linux |
| Target | Metasploitable 2 |
| Target IP | 192.168.56.101 |
| Network | VirtualBox Host-only |
| Services | FTP, HTTP/DVWA, SMB |

The assessment was restricted to the designated virtual target.

## 3. Summary of Findings

| Service | Finding | Evidence |
|---|---|---|
| FTP | Control and data connections reported as plaintext | `230 Login successful`; `530 Login incorrect`; Nmap FTP script output |
| DVWA | Default lab credentials accepted | Redirect to `index.php` and authenticated landing page |
| SMB | Authenticated share enumeration and session to `msfadmin` share | Share listing and successful SMB session |

### Finding 1 — FTP Plaintext Communication

The FTP service accepted valid lab credentials and rejected an invalid password.

Nmap's FTP system information script reported that control and data connections were plaintext.

**Risk:** Credentials and transferred data may be exposed to network observers capable of capturing traffic.

**Recommendation:** Replace traditional FTP with SFTP or properly configured FTPS.

### Finding 2 — Default Web Application Credentials

DVWA accepted its default lab credentials and provided access to its authenticated landing page.

**Risk:** Default credentials can enable unauthorized access when unchanged in deployed environments.

**Recommendation:** Replace default credentials and enforce appropriate authentication and session security controls.

### Finding 3 — SMB Share Exposure

Authenticated enumeration disclosed multiple SMB shares. A session to the `msfadmin` share was successfully established.

**Risk:** Excessive share exposure or weak permissions can increase the risk of unauthorized resource access.

**Recommendation:** Review share permissions individually, enforce least privilege, and disable unnecessary shares.

## 4. Assessment Limitations

- Testing was limited to one intentionally vulnerable target.
- Authentication checks were manual.
- Medusa was installed and its available modules were inspected, but it was not used to execute authentication tests.
- No password spraying or large-scale brute-force testing was performed.
- SMB file read/write permissions were not assessed.
- No packet capture or exploitation was performed.
- The assessment does not establish that any real-world system was compromised.

## 5. Conclusion

The assessment demonstrated practical methods for identifying services, examining authentication behavior, validating successful and unsuccessful logins, and distinguishing authentication from resource authorization.

The most significant observations were plaintext FTP communication, acceptance of default DVWA credentials, and authenticated SMB share enumeration.

The results support recommendations focused on encrypted transport, credential hygiene, least privilege, and service hardening.

## 6. Evidence References

- [FTP Authentication Findings](../evidence/ftp/findings.md)
- [DVWA Authentication Findings](../evidence/dvwa/findings.md)
- [SMB Authentication Findings](../evidence/smb/findings.md)
