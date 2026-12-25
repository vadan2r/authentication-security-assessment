# DVWA Authentication Assessment

## 1. Application Identification

| Attribute | Observed value |
|---|---|
| Target | 192.168.56.101 |
| Port | TCP/80 |
| Web server | Apache 2.2.8 |
| Application | Damn Vulnerable Web Application |
| Version | 1.0.7 |
| Login endpoint | `/dvwa/login.php` |

The application was identified through HTTP inspection and browser access.

The login page was initially accessed at:

```text
http://192.168.56.101/dvwa/
```

The application redirected the request to its login page.

## 2. Login Form Inspection

The login form was inspected using cURL.

The observed form configuration included:

| Attribute | Observed value |
|---|---|
| Method | POST |
| Action | `login.php` |
| Username field | `username` |
| Password field | `password` |
| Submit field | `Login` |

The inspected HTML snippet did not show a CSRF token.

This observation is limited to the inspected form markup and does not establish the application's overall CSRF protection status.

## 3. Authentication Tests

Controlled authentication tests were performed using HTTP POST requests.

| Test | Result | Observed behavior |
|---|---|---|
| Invalid credentials | Rejected | HTTP 302 redirect to `login.php` |
| Default lab credentials | Accepted | HTTP 302 redirect to `index.php` |

After successful authentication, the session cookie was reused to request the protected page.

The response displayed:

```text
Damn Vulnerable Web App (DVWA) v1.0.7 :: Welcome
```

The page also displayed the authenticated application's welcome message.

A request to the protected page without an authenticated session was redirected to the login page.

Sensitive session values and credentials are intentionally excluded from this report.

## 4. Security Analysis

The application accepted its default lab credentials.

Default credentials represent a security risk when deployed without modification because they may be known or easily discovered by unauthorized users.

The successful authentication test also confirmed that the application maintained an authenticated session that could access its protected landing page.

The absence of a visible CSRF token in the inspected form is not sufficient evidence to conclude that the application is vulnerable to CSRF.

## 5. Recommendations

- Change default credentials before deployment.
- Enforce strong password policies.
- Use HTTPS to protect credentials and session cookies in transit.
- Review session expiration and session invalidation behavior.
- Implement and validate CSRF protections where applicable.
- Restrict access to administrative interfaces.

## 6. Limitations

- Testing was restricted to the DVWA lab instance.
- Only one known lab account was used for successful authentication.
- No automated authentication testing was performed with Medusa.
- Session fixation, hijacking, and CSRF exploitation were not tested.
- No password policy or account lockout assessment was performed.

## 7. Assessment Conclusion

The DVWA application accepted its default lab credentials and provided access to the authenticated landing page. Invalid credentials were rejected, and unauthenticated access to the protected page was redirected to the login interface.

The primary finding was the acceptance of default credentials in the tested configuration.
