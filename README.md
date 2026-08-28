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



## 1. SQL Injection


SQL Injection is a web application vulnerability that occurs when user-supplied input is directly incorporated into SQL queries without proper validation or parameterization.

In this assessment, the DVWA SQL Injection module was tested at the **Low** security level.

### Testing

The SQL Injection functionality was accessed through:

`/vulnerabilities/sqli/`

A normal User ID such as:

```text
1

 Result :

The application returned multiple database records instead of only the expected record.

The response demonstrated that the supplied input was interpreted as part of the SQL statement.

The test successfully confirmed SQL Injection in the DVWA laboratory environment.

 Evidence :

Baseline request using User ID 1
SQL Injection test using 1' OR '1'='1
Multiple database records returned by the application



Security Impact

If present in a real-world application, SQL Injection may allow an attacker to:

Bypass application logic
Access unauthorized database records
Modify or delete database information
Extract sensitive application data
Potentially compromise other application functionality

Severity :: High

Remediation

Recommended defensive measures include:

Use parameterized queries and prepared statements.
Never concatenate untrusted input directly into SQL queries.
Validate input according to expected data types.
Apply least-privilege permissions to database accounts.
Use secure database access libraries.
Implement appropriate error handling without exposing SQL details.
Perform regular security testing and code reviews.

### 2. Blind SQL Injection

Status: Tested

The Blind SQL Injection module was tested by observing differences in application responses based on the supplied input.

Evidence and analysis will be documented with screenshots.

### 3. Reflected Cross-Site Scripting (XSS)

Status: Tested

The Reflected XSS module was tested to determine whether user-controlled input could be reflected and interpreted as executable client-side content.

Evidence and analysis will be documented with screenshots.

### 4. Stored Cross-Site Scripting (XSS)

Status: Tested

The Stored XSS module was tested to demonstrate how malicious client-side content can persist within the application and execute when the affected content is displayed.

Evidence and analysis will be documented with screenshots.

### 5. DOM-Based Cross-Site Scripting (XSS)

Status: Confirmed

The DOM-Based XSS module was tested through the `default` URL parameter.

A controlled proof-of-concept demonstrated successful JavaScript execution in the browser within the isolated DVWA laboratory.

Evidence:

- Baseline DVWA page
- Controlled input reflection
- Successful JavaScript execution

## Risk Analysis

The identified vulnerabilities demonstrate common weaknesses that can affect real-world web applications when input validation, output encoding, query handling, and secure development practices are insufficient.

The severity and potential impact of each vulnerability depend on the affected application, available privileges, exposed functionality, and the type of data that could be accessed or manipulated.

## Recommendations

Recommended defensive measures include:

- Validate and sanitize user-controlled input.
- Use parameterized queries and prepared statements for database operations.
- Apply context-appropriate output encoding.
- Avoid unsafe DOM manipulation with untrusted data.
- Implement secure authentication and session management.
- Apply the principle of least privilege.
- Keep application components and dependencies updated.
- Implement security headers such as an appropriate Content Security Policy.
- Perform regular vulnerability assessments and security testing.
- Follow secure software development practices.

## Lessons Learned

This project helped me understand that web application security testing is not only about identifying vulnerabilities.

It is also about understanding:

- Where the input enters the application.
- How the application processes the input.
- Why the behavior is vulnerable.
- What impact the vulnerability could have.
- How the vulnerability can be prioritized.
- How the issue can be properly remediated.

Working with DVWA provided practical experience with common web application vulnerabilities in a controlled environment.

## Evidence

Screenshots and supporting evidence are included throughout this repository to document the testing process and results.

## Disclaimer

This project was performed exclusively against an intentionally vulnerable application in an isolated local laboratory environment for educational and cybersecurity training purposes.

No unauthorized systems, applications, or third-party infrastructure were targeted.

