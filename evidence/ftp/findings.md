# FTP Authentication Assessment

## 1. Service Identification

| Attribute | Observed value |
|---|---|
| Target | 192.168.56.101 |
| Port | TCP/21 |
| Service | FTP |
| Version | vsftpd 2.3.4 |

Service identification was performed with Nmap:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

The FTP service was identified as vsftpd 2.3.4.

## 2. Authentication Tests

Two controlled manual authentication tests were performed using the lab account.

| Test | Result | Server response |
|---|---|---|
| Valid credentials | Accepted | `230 Login successful` |
| Invalid password | Rejected | `530 Login incorrect` |

After successful authentication, the FTP client reported the working directory as:

```text
/home/msfadmin
```

This confirms successful authentication and access to the account's home directory through FTP.

No file upload or download was performed.

## 3. Transport Security

The following Nmap script check was executed:

```bash
nmap -sV -p 21 --script ftp-syst,ssl-enum-ciphers 192.168.56.101
```

The `ftp-syst` output explicitly reported:

```text
Control connection is plain text
Data connections will be plain text
```

The `ssl-enum-ciphers` script produced no output.

**Interpretation:** The observed FTP control and data connections were reported as plaintext. The absence of output from `ssl-enum-ciphers` does not, by itself, establish that TLS is unsupported.

## 4. Security Analysis

Traditional FTP does not protect credentials or transferred data when operating over plaintext connections.

An attacker with the ability to capture traffic on the relevant network path could potentially obtain sensitive information.

The successful login also confirms that the tested account was accepted by the service. It does not establish unauthorized access or compromise.

## 5. Recommendations

- Replace traditional FTP with SFTP or properly configured FTPS.
- Disable plaintext FTP where it is not required.
- Restrict access to the service using network controls.
- Review account credentials and access privileges.
- Monitor authentication failures and unusual FTP activity.

## 6. Limitations

- Only one known lab account was tested.
- Authentication attempts were manual.
- No automated authentication testing was performed with Medusa.
- No packet capture was conducted to independently inspect credentials or transferred data.
- No file upload or download permissions were tested.

## 7. Assessment Conclusion

The FTP service accepted the valid lab credentials and rejected the invalid password. The service's own diagnostic output reported plaintext control and data connections.

The primary security concern observed was the lack of transport encryption in the tested FTP connections.

## Automated Authentication Validation — Medusa

Medusa v2.3 was used to perform a controlled FTP authentication
validation against the Metasploitable2 host (192.168.56.101).

- Module: ftp.mod (version 2.1)
- Target service: vsftpd 2.3.4 on TCP/21
- Username tested: msfadmin
- Password list: local two-entry test wordlist (not included in the repository)
- Concurrency: one thread
- Execution option: stop after a valid account is found

### Observed Result

Medusa rejected the invalid credential and subsequently reported
the valid account with an `ACCOUNT FOUND` / `SUCCESS` result.

The result was consistent with the previous manual FTP authentication
tests, which had independently confirmed successful and failed logins.

### Analysis

This test demonstrates the use of Medusa's FTP module to validate
authentication against a known lab account using a small, controlled
wordlist.

The result confirms credential acceptance by the FTP service. It does
not demonstrate host compromise, exploitation, or access to resources
beyond the authenticated FTP session.

### Limitations

- Testing was restricted to the isolated Metasploitable2 lab.
- Only one username and two password candidates were tested.
- The wordlist and credential values are intentionally excluded from
  the public repository.
- No broader brute-force, password-spraying, or lockout-resilience
  testing was performed.
