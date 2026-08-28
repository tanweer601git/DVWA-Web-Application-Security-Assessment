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

<img width="1280" height="515" alt="apktool" src="Vulnerability SQL Injection.png" />
Vulnerability SQL Injection.png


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

### Finding 2: Blind SQL Injection

**Severity:** High

**Status:** Confirmed

**Affected Module:** `/vulnerabilities/sqli_blind/`

#### Description

The DVWA Blind SQL Injection module was found vulnerable to Boolean-based Blind SQL Injection.

The application provided different responses depending on whether a supplied Boolean condition evaluated as true or false.

#### Evidence

A baseline request using:

`1`

returned:

`User ID exists in the database.`

A true Boolean condition using:

`1' AND '1'='1`

also returned:

`User ID exists in the database.`

A false Boolean condition using:

`1' AND '1'='2`

returned:

`User ID is MISSING from the database.`

The difference between the true and false responses confirmed that user-controlled input was influencing the underlying database query.

<img width="1580" height="615" alt="apktool" src="SQL Injection (Blind).png" />
SQL Injection (Blind).png


#### Security Impact

Blind SQL Injection could potentially allow an attacker to:

- Infer information from the application's database.
- Determine whether database conditions are true or false.
- Extract information through repeated queries.
- Bypass intended application logic.
- Potentially access or manipulate database information.

#### Recommendation

- Use parameterized queries and prepared statements.
- Avoid dynamically constructing SQL queries with user input.
- Validate user-controlled input.
- Apply least-privilege permissions to database accounts.
- Implement secure error handling.
- Conduct regular application security testing.
- Perform secure code reviews of database-related functionality.

### Finding 3: Reflected Cross-Site Scripting (XSS)

**Severity:** Medium-High

**Status:** Confirmed

**Affected Module:** `/vulnerabilities/xss_r/`

#### Description

The DVWA Reflected Cross-Site Scripting module was found vulnerable to reflected XSS.

User-controlled input was reflected by the application without sufficient output encoding, allowing the supplied JavaScript to execute in the browser.

#### Evidence

A controlled proof-of-concept was submitted:

`<script>alert('XSS')</script>`

The browser successfully executed the supplied JavaScript and displayed an alert containing:

`XSS`

This confirmed that the supplied input was interpreted as executable JavaScript.

<img width="1580" height="615" alt="apktool" src="Vulnerability Reflected Cross Site Scripting (XSS).png" />
Vulnerability Reflected Cross Site Scripting (XSS).png

<img width="1580" height="615" alt="apktool" src="xss-reflected-success.png" />
xss-reflected-success.png


#### Security Impact

Reflected XSS could potentially allow an attacker to:

- Execute JavaScript in a victim's browser.
- Manipulate web page content.
- Perform unauthorized actions through a victim's browser.
- Potentially access information available to client-side scripts.
- Conduct phishing or social-engineering attacks using a trusted application domain.

The actual impact depends on the application's authentication, session management, and security controls.

#### Recommendation

- Apply context-appropriate output encoding.
- Validate user-controlled input.
- Avoid inserting untrusted input directly into HTML.
- Use frameworks with automatic output escaping.
- Implement an appropriate Content Security Policy (CSP).
- Use secure HTTP response headers.
- Review client-side JavaScript for unsafe handling of untrusted data.

### Finding 4: Stored Cross-Site Scripting (XSS)

**Severity:** High

**Status:** Confirmed

**Affected Module:** `/vulnerabilities/xss_s/`

#### Description

The DVWA Stored Cross-Site Scripting module was found vulnerable to Stored XSS.

User-controlled content submitted through the guestbook was stored by the application and subsequently rendered without sufficient output encoding.

#### Evidence

A test user named:

`Test User`

was created.

The following controlled proof-of-concept was submitted in the Message field:

`<script>alert('Stored XSS')</script>`

The browser successfully executed the stored JavaScript and displayed an alert containing:

`Stored XSS`

This confirmed that user-controlled content could be stored and later executed when rendered by the application.

<img width="1580" height="615" alt="apktool" src="xss-stored-success.png" />
xss-stored-success.png

#### Security Impact

Stored XSS can potentially affect users who view the malicious content.

Potential impacts include:

- JavaScript execution in users' browsers.
- Manipulation of application content.
- Unauthorized client-side actions.
- Phishing or social-engineering attacks.
- Potential access to information exposed to client-side scripts.

Because the content is stored, the vulnerability may affect multiple users who access the affected page.

#### Recommendation

- Validate and sanitize user input.
- Apply context-specific output encoding before displaying stored content.
- Use secure frameworks with automatic HTML escaping.
- Avoid rendering untrusted input as executable HTML or JavaScript.
- Implement an appropriate Content Security Policy.
- Use secure HTTP response headers.
- Treat all user-generated content as untrusted.

### Finding 5: DOM-Based Cross-Site Scripting (XSS)

**Severity:** Medium-High

**Status:** Confirmed

**Affected Module:** `/vulnerabilities/xss_d/`

#### Description

The DVWA DOM-Based XSS module was found vulnerable to client-side cross-site scripting.

The application processes user-controlled data from the `default` URL parameter and uses it within the client-side page without sufficient protection.

#### Evidence

The following controlled input was supplied through the `default` URL parameter:

`<script>alert('DOM-XSS')</script>`

The browser successfully executed the supplied JavaScript and displayed an alert containing:

`DOM-XSS`

The successful execution demonstrated that the client-side handling of the user-controlled parameter could result in JavaScript execution.

<img width="1580" height="615" alt="apktool" src="dom-xss-baseline.png" />
dom-xss-baseline.png

<img width="1580" height="615" alt="apktool" src="dom-xss-poc.png" />
dom-xss-poc.png

#### Security Impact

DOM-Based XSS could potentially allow an attacker to:

- Execute JavaScript in a victim's browser.
- Modify the application's DOM.
- Manipulate displayed content.
- Perform unauthorized client-side actions.
- Potentially access information available to JavaScript.

The impact depends on how the vulnerable client-side functionality is used within the application.

#### Recommendation

- Avoid inserting untrusted data into dangerous DOM sinks.
- Prefer safe DOM APIs such as `textContent` where appropriate.
- Validate and safely handle URL parameters.
- Avoid unsafe use of `innerHTML`, `document.write`, and similar APIs.
- Implement an appropriate Content Security Policy.
- Review client-side JavaScript for unsafe data flows.
- Treat URL parameters and other client-controlled data as untrusted.
  
