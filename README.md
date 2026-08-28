# DVWA-Web-Application-Security-Assessment

## Project Overview

This project documents a hands-on web application security assessment performed in an isolated laboratory environment using Damn Vulnerable Web Application (DVWA).

The lab was built using Kali Linux as the security testing machine and DVWA as the intentionally vulnerable web application. The objective was to understand and demonstrate common web application vulnerabilities through controlled security testing.

The assessment focused on identifying vulnerabilities, validating their impact, documenting evidence, and understanding appropriate remediation techniques.

## Lab Environment

- Attacker / Testing Machine: Kali Linux
- Vulnerable Application: Damn Vulnerable Web Application (DVWA)
- Deployment: Docker
- Web Application URL: Localhost / 127.0.0.1
- DVWA Security Level: Low
- Testing Environment: Isolated local laboratory

## Objectives

- Understand common web application vulnerabilities.
- Perform controlled vulnerability testing against DVWA.
- Validate vulnerabilities using safe proof-of-concept techniques.
- Capture screenshots and document security evidence.
- Understand the potential impact of identified vulnerabilities.
- Develop appropriate remediation recommendations.
- Improve practical web application security assessment skills.

## Methodology

The assessment followed a structured approach:

1. Set up DVWA in a Docker-based isolated laboratory.
2. Verify that the vulnerable web application was accessible.
3. Review the available DVWA security modules.
4. Test selected vulnerabilities using controlled inputs.
5. Validate successful vulnerability behavior.
6. Capture screenshots as evidence.
7. Analyze the potential security impact.
8. Document remediation recommendations.

## Vulnerabilities Assessed

The assessment includes testing and documentation of vulnerabilities such as:

- SQL Injection
- Blind SQL Injection
- Reflected Cross-Site Scripting (XSS)
- Stored Cross-Site Scripting (XSS)
- DOM-Based Cross-Site Scripting (XSS)

## Findings


### Finding 1: SQL Injection

**Severity:** High

**Status:** Confirmed

**Affected Module:** `/vulnerabilities/sqli/`

#### Description

The DVWA SQL Injection module was found vulnerable to SQL Injection due to insufficient handling of user-controlled input.

The application appears to incorporate the supplied User ID directly into a database query without adequate parameterization.

#### Evidence

A baseline request using:

`1`

returned a single user record.

A controlled SQL Injection test using:

`1' OR '1'='1`

caused the application to return multiple database records.

This demonstrated that the supplied input could influence the underlying SQL query.

<img width="1280" height="515" alt="apktool" src="SQL Injection (Blind).png" />
SQL Injection (Blind).png

<img width="1280" height="515" alt="apktool" src="Vulnerability SQL Injection.png" />
Vulnerability SQL Injection.png

<img width="1280" height="515" alt="apktool" src="Vulnerability SQL Injection.png" />

#### Security Impact

In a real-world application, SQL Injection could potentially allow an attacker to:

- Access unauthorized database records.
- Extract sensitive application information.
- Bypass application logic.
- Modify or delete database information.
- Potentially affect additional database functionality depending on database privileges.

#### Recommendation

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL queries.
- Validate input according to the expected data type and format.
- Apply least-privilege permissions to the database account.
- Implement secure database access practices.
- Avoid exposing SQL/database errors to users.
- Conduct regular secure code reviews and vulnerability assessments.

