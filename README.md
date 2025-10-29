# DVWA Brute-Force Vulnerability Analysis (Low Security)

## ⚠️ ETHICAL STATEMENT & DISCLAIMER

This project documents a simulated brute-force attack conducted solely on the **Damn Vulnerable Web Application (DVWA)**, a controlled and intentionally vulnerable platform. The purpose is purely educational, demonstrating vulnerability identification and offering professional mitigation advice.

---

## 1. Project Objective

The goal of this exercise was to successfully bypass the authentication mechanism on the DVWA Login page (Low Security setting) by performing a dictionary-based brute-force attack using **Burp Suite's Intruder** module.

## 2. Methodology & Tools

* **Target:** DVWA Login Page (`/vulnerabilities/brute/`)
* **Tool:** Burp Suite Community/Professional
* **Attack Type:** Brute-Forcing the `password` parameter.

* **Attack Flow**
    1. Proxied a failed login attempt through Burp Suite.
    2. Sent the request to **Intruder**.
    3. Set the payload position to the `password` parameter.
    4. Used a custom wordlist of common passwords as the payload set.
    5. Identified success by analyzing the **Length** column in the Intruder results (the successful login response was a different size).

## 3. Key Findings

 1. **Vulnerability:** The application lacks basic security controls like **rate limiting** or **account lockout** mechanisms.
 2. **Credentials Found:** `password`
 3. **Time Taken:** `1 minute`
 4. **Proof:** See the files in the `Evidence` folder for the successful request and login screenshot.

## 4. Mitigation Recommendations (How to Fix the Vulnerability)

To fix the vulnerability demonstrated in this attack, the web application developer should implement:

1. **Rate Limiting:** Restrict the number of login attempts from a single IP address per time period (e.g., 2 attempts per 1 minutes).
2. **Account Lockout:** Temporarily lock accounts after a small number of failed attempts (e.g., 3-5).
3. **Strong Password Policy:** Enforce complex passwords and use a strong, salted hashing algorithm (like Argon2 or bcrypt) for storing credentials.
4. **Two-Factor Authentication (2FA):** Implement a secondary verification step to prevent brute-force attacks entirely.

## Notes & Ethics

- **Scope:** This test was performed only against a DVWA instance in a lab environment. Results reflect DVWA’s intentionally insecure configuration (Low).  
- **Limitations:** DVWA Low is intentionally vulnerable; production systems should and do implement stricter controls.  
- **Ethics:** Always obtain explicit authorization before performing security testing on any system you do not own. Use these techniques and findings only for defensive, educational, or authorized penetration testing.


**End of README**