# Authentication Security Assessment

## Project Overview

This project documents a controlled authentication security assessment performed in an isolated virtual lab environment.

The assessment focused on three services commonly found in real-world environments:

- FTP authentication
- Web application authentication (DVWA)
- SMB authentication and share enumeration

The objective was to evaluate authentication behavior, identify observable security weaknesses, distinguish authentication from resource access, and document practical mitigation recommendations.

## Scenario

A small organization operates legacy services that expose authentication interfaces over a network. A security assessment is required to understand how these services respond to valid and invalid credentials and what information or resources become accessible after successful authentication.

The assessment was conducted against an intentionally vulnerable target in an isolated lab. All tests were limited to systems under the tester's control.

## Lab Environment

| Component | Description |
|---|---|
| Attacker machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Network | VirtualBox Host-only |
| Kali IP | `192.168.56.102` |
| Target IP | `192.168.56.101` |
| FTP service | vsftpd 2.3.4 |
| Web server | Apache 2.2.8 |
| Web application | DVWA 1.0.7 |
| SMB service | Samba 3.0.20 |

The lab network was isolated from external systems. Testing was restricted to the designated target.

## Assessment Methodology

The assessment followed a structured process:

1. **Service discovery:** identify the target's exposed services and determine their versions.
2. **Authentication analysis:** inspect authentication interfaces and observe responses to valid and invalid credentials.
3. **Access verification:** determine what resources become accessible after successful authentication.
4. **Security analysis:** evaluate observable weaknesses and their potential impact.
5. **Documentation:** record evidence, limitations, and mitigation recommendations.

### Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Service discovery and version detection |
| cURL | HTTP request inspection and web authentication validation |
| FTP client | Manual FTP authentication testing |
| smbclient | SMB authentication and share enumeration |
| Medusa | Controlled FTP authentication validation using a small local wordlist |

### Testing Approach

Authentication checks combined manual validation with a controlled Medusa FTP test using a known lab account and a small local wordlist.

The assessment did not involve password spraying, large-scale brute-force activity, or testing against external systems.

Successful authentication was evaluated separately from authorization to access specific resources.

## Assessment Results

### 1. FTP Authentication

**Service:** vsftpd 2.3.4
**Port:** TCP/21

- Valid lab credentials were accepted (`230 Login successful`).
- An invalid password was rejected (`530 Login incorrect`).
- The authenticated account accessed its home directory (`/home/msfadmin`).
- Nmap identified the FTP control and data connections as plaintext.
- Medusa v2.3 successfully distinguished an invalid password from the valid lab credential using its FTP module.

**Security observation:** Traditional FTP exposes authentication credentials and transferred data to network observers capable of capturing the traffic.

**Recommendation:** Replace unencrypted FTP with SFTP or properly configured FTPS.

### 2. Web Application Authentication — DVWA

**Application:** Damn Vulnerable Web Application 1.0.7
**Port:** TCP/80

- The login form used an HTTP POST request with `username` and `password` fields.
- Invalid credentials returned an HTTP redirect to the login page.
- The default lab credentials were accepted.
- After successful authentication, the application redirected to `index.php` and displayed the authenticated welcome page.
- An unauthenticated request to the protected page redirected to the login page.

**Security observation:** The application accepted default credentials in the tested configuration. Default credentials increase the risk of unauthorized access when left unchanged.

**Recommendation:** Change default credentials, enforce strong authentication policies, use HTTPS, and review session management.

### 3. SMB Authentication and Share Enumeration

**Service:** Samba 3.0.20
**Ports:** TCP/139 and TCP/445

- Valid lab credentials were accepted.
- Invalid credentials returned `NT_STATUS_LOGON_FAILURE`.
- Authenticated share enumeration identified several available shares, including `msfadmin`.
- A session to the `msfadmin` share was successfully established.

**Security observation:** The server disclosed available share names to the authenticated account. The assessment did not establish read or write permissions across all listed shares.

**Recommendation:** Review share permissions, restrict access according to least privilege, disable unnecessary shares, and evaluate whether the legacy SMB configuration should be upgraded.

## Overall Findings

| Area | Observation |
|---|---|
| FTP | Authentication worked; control and data traffic observed as plaintext |
| DVWA | Default credentials accepted in the lab |
| SMB | Authenticated share enumeration and access to the user's share succeeded |
| Invalid credentials | Rejected by all three tested services |

These findings describe the observed lab configuration. They do not establish that the target was compromised or that the same conditions exist in other environments.
