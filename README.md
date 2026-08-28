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

### Overall Finding

The assessment confirmed five common web application vulnerabilities within the intentionally vulnerable DVWA laboratory environment.

The findings demonstrate security weaknesses involving:

- Improper handling of user input.
- Unsafe SQL query construction.
- Insufficient output encoding.
- Unsafe storage and rendering of user-generated content.
- Insecure client-side DOM processing.

These findings highlight the importance of secure input validation, parameterized database queries, context-aware output encoding, secure DOM manipulation, and defense-in-depth security controls.


  ## Risk Analysis

The assessment identified multiple web application vulnerabilities within the intentionally vulnerable DVWA laboratory environment.

The overall risk is influenced by the combination of SQL Injection and Cross-Site Scripting vulnerabilities identified during testing.

### SQL Injection Risk

The SQL Injection and Blind SQL Injection findings demonstrate that insufficient input handling can allow user-controlled data to influence database queries.

Potential risks include:

- Unauthorized access to database information.
- Disclosure of sensitive application data.
- Manipulation of database records.
- Bypass of intended application logic.
- Further compromise depending on database privileges.

### Cross-Site Scripting Risk

The Reflected XSS, Stored XSS, and DOM-Based XSS findings demonstrate that insufficient input validation and output encoding can allow client-side JavaScript execution.

Potential risks include:

- Execution of JavaScript in a victim's browser.
- Manipulation of web page content.
- Unauthorized client-side actions.
- Phishing and social-engineering attacks.
- Potential exposure of information accessible to client-side scripts.

### Risk Prioritization

Based on the testing performed, the findings were prioritized as follows:

| Priority | Vulnerability | Severity | Reason |
|---|---|---|---|
| 1 | SQL Injection | High | Potential database access and manipulation |
| 2 | Blind SQL Injection | High | Potential inference and extraction of database information |
| 3 | Stored XSS | High | Persistent client-side script execution |
| 4 | Reflected XSS | Medium-High | Client-side script execution through reflected input |
| 5 | DOM-Based XSS | Medium-High | Client-side JavaScript execution through unsafe DOM processing |

### Overall Risk Assessment

The assessment demonstrates that improper handling of user-controlled input can create significant security risks in web applications.

The most important security controls for addressing these findings include:

- Parameterized queries and prepared statements.
- Strong input validation.
- Context-aware output encoding.
- Secure DOM manipulation.
- Least-privilege database permissions.
- Secure authentication and session management.
- Content Security Policy and other defense-in-depth controls.
- Regular vulnerability assessments and secure code reviews.

The severity ratings in this laboratory assessment are intended to demonstrate the relative risk of the identified vulnerabilities. In a real-world environment, final severity should be determined using the application's architecture, affected assets, privileges required, exploitability, business impact, and relevant organizational risk criteria.

All findings were identified exclusively within the intentionally vulnerable DVWA application running in an isolated local laboratory environment.

## Recommendations

Based on the vulnerabilities identified during the assessment, the following security recommendations are proposed.

### 1. Prevent SQL Injection

- Use parameterized queries and prepared statements for all database operations.
- Never concatenate user-controlled input directly into SQL queries.
- Validate input according to the expected data type, length, and format.
- Apply the principle of least privilege to application database accounts.
- Avoid exposing detailed database or SQL error messages to users.

### 2. Prevent Cross-Site Scripting (XSS)

- Apply context-aware output encoding before displaying user-controlled data.
- Validate and sanitize user input where appropriate.
- Treat all user-generated content as untrusted.
- Use secure templating frameworks with automatic output escaping.
- Implement an appropriate Content Security Policy (CSP).

### 3. Secure Client-Side JavaScript

- Avoid inserting untrusted data into dangerous DOM sinks.
- Prefer safe DOM APIs such as `textContent` where appropriate.
- Avoid unsafe use of functions and properties such as `innerHTML` and `document.write` when processing untrusted data.
- Review client-side JavaScript for unsafe data flows.
- Treat URL parameters and other client-controlled data as untrusted.

### 4. Strengthen Application Security

- Implement secure authentication and session-management mechanisms.
- Use appropriate security-related HTTP response headers.
- Apply the principle of least privilege throughout the application.
- Keep application frameworks, libraries, and dependencies updated.
- Remove unnecessary services and functionality from production environments.

### 5. Implement Secure Development Practices

- Perform security-focused code reviews.
- Include SAST and DAST testing in the software development lifecycle.
- Conduct regular vulnerability assessments and penetration testing.
- Establish a process for tracking and remediating identified vulnerabilities.
- Retest vulnerabilities after remediation to confirm that security issues have been properly resolved.

### 6. Continuous Security Monitoring

- Monitor application and database logs for suspicious activity.
- Establish alerting for unusual authentication and application behavior.
- Regularly review security configurations.
- Maintain an up-to-date vulnerability management process.
- Periodically reassess the application's attack surface as functionality changes.

### Priority Recommendations

The highest-priority actions based on this assessment are:

1. Replace unsafe SQL queries with parameterized queries.
2. Implement proper output encoding to prevent XSS.
3. Secure client-side DOM manipulation.
4. Apply least-privilege database permissions.
5. Implement appropriate security headers, including CSP.
6. Establish regular vulnerability assessment and remediation processes.
7. Retest identified vulnerabilities after fixes are implemented.

These recommendations are intended to provide practical defensive measures for addressing the vulnerabilities demonstrated in the DVWA laboratory environment.

## Lessons Learned

This project provided valuable hands-on experience in understanding and assessing common web application vulnerabilities within a controlled laboratory environment.

### Key Technical Learnings

- Learned how to deploy and manage DVWA using Docker and Docker Compose.
- Gained practical experience working with Kali Linux as a security testing environment.
- Learned how web applications process and handle user-controlled input.
- Improved my understanding of SQL Injection and Boolean-based Blind SQL Injection.
- Learned how different types of Cross-Site Scripting, including Reflected, Stored, and DOM-Based XSS, can occur.
- Practiced validating vulnerabilities using controlled proof-of-concept testing.
- Learned the importance of capturing clear and reproducible evidence during security assessments.
- Improved my ability to analyze vulnerability impact and prioritize security findings.
- Developed a better understanding of defensive measures such as parameterized queries, output encoding, input validation, and secure DOM manipulation.

### Assessment and Documentation Learnings

This project also helped me understand that a vulnerability assessment is not simply about finding security issues.

A professional assessment should explain:

**What is vulnerable? → How was it identified? → What evidence supports the finding? → What is the potential impact? → How can it be remediated?**

I learned the importance of documenting each finding clearly so that technical teams can understand the issue and take appropriate corrective action.

### Practical Takeaways

One of the most important lessons from this project was the relationship between insecure input handling and application security.

The SQL Injection findings demonstrated the importance of secure database query handling, while the XSS findings demonstrated the importance of input validation, output encoding, and secure client-side processing.

The project also reinforced the importance of performing security testing only within authorized and controlled environments.

### Future Learning

This project has motivated me to continue developing practical cybersecurity skills through additional hands-on projects.

My next areas of focus include:

- Web application security
- Network security
- Vulnerability management
- SOC operations
- Incident response
- Security monitoring
- Threat detection
- Penetration testing methodologies
- Secure coding practices

Overall, this project strengthened my practical understanding of web application security and complemented my ongoing preparation for the **CEH v13** certification.

## Tools Used

The following tools and technologies were used during this web application security assessment:

### Operating System

**Kali Linux**

Used as the primary security testing and assessment environment.

### Vulnerable Web Application

**Damn Vulnerable Web Application (DVWA)**

Used as the intentionally vulnerable target application for practicing and validating common web application security vulnerabilities.

### Containerization

**Docker**

Used to deploy and run the DVWA application in an isolated local environment.

### Container Management

**Docker Compose**

Used to configure, deploy, and manage the DVWA Docker container.

### Web Browser

**Firefox**

Used to access the DVWA web interface, interact with application functionality, and observe vulnerability behavior.

### Command-Line Tools

**Linux Terminal**

Used for Docker management, environment verification, configuration, and application deployment.

### Key Technologies

- Kali Linux
- Docker
- Docker Compose
- DVWA
- Apache/PHP
- MySQL
- HTML
- JavaScript
- SQL

### Security Testing Areas

The tools and environment were used to assess:

- SQL Injection
- Blind SQL Injection
- Reflected Cross-Site Scripting (XSS)
- Stored Cross-Site Scripting (XSS)
- DOM-Based Cross-Site Scripting (XSS)

All tools were used exclusively within the authorized and isolated DVWA laboratory environment.

## Scope

The scope of this security assessment was limited exclusively to the intentionally vulnerable **Damn Vulnerable Web Application (DVWA)** deployed within an isolated local laboratory environment.

### In-Scope Target

**Application:** Damn Vulnerable Web Application (DVWA)

**Target URL:**

`http://127.0.0.1:8080`

**Deployment:** Docker

**Container:** `dvwa-lab`

**Security Level:** Low

### Assessment Scope

The assessment focused on identifying and validating common web application vulnerabilities, including:

- SQL Injection
- Blind SQL Injection
- Reflected Cross-Site Scripting (XSS)
- Stored Cross-Site Scripting (XSS)
- DOM-Based Cross-Site Scripting (XSS)

### Testing Activities

The following activities were performed within the defined scope:

- Web application functionality review.
- Controlled input testing.
- Vulnerability validation using proof-of-concept techniques.
- Analysis of application responses.
- Evidence collection through screenshots.
- Security impact assessment.
- Remediation analysis and recommendations.

### Out of Scope

The following were explicitly outside the scope of this project:

- Public or production websites.
- Third-party systems and infrastructure.
- Systems belonging to other individuals or organizations.
- Unauthorized network scanning.
- Real-world user accounts or credentials.
- External databases or applications.
- Any system not intentionally configured as part of the laboratory environment.

### Authorization

All security testing was performed against the intentionally vulnerable DVWA application running locally under the project owner's control.

No unauthorized systems or third-party infrastructure were targeted.

> **Note:** This project was created for educational purposes and to develop practical web application security assessment skills in a controlled environment.

## Disclaimer

This project was conducted exclusively for educational and cybersecurity training purposes within an isolated and authorized laboratory environment.

The assessment targeted only the intentionally vulnerable **Damn Vulnerable Web Application (DVWA)** instance deployed locally using Docker.

No public websites, production systems, third-party infrastructure, or unauthorized networks were targeted during this assessment.

The techniques and security testing methods demonstrated in this project are intended only for systems where explicit authorization has been obtained.

The author does not encourage or support unauthorized access, exploitation, or testing of systems without proper permission.

The vulnerabilities documented in this repository are demonstrated using an intentionally vulnerable application designed specifically for security education and training.

All testing activities were performed within the defined project scope and under controlled laboratory conditions.

## Conclusion

This project provided hands-on experience in performing a structured web application security assessment against the intentionally vulnerable Damn Vulnerable Web Application (DVWA).

The assessment successfully identified and validated five common web application vulnerabilities:

1. SQL Injection
2. Blind SQL Injection
3. Reflected Cross-Site Scripting (XSS)
4. Stored Cross-Site Scripting (XSS)
5. DOM-Based Cross-Site Scripting (XSS)

Through this project, I gained practical experience in vulnerability identification, controlled proof-of-concept testing, evidence collection, risk analysis, and remediation planning.

The project also reinforced the importance of secure input validation, parameterized database queries, proper output encoding, secure DOM manipulation, least-privilege access, and defense-in-depth security controls.

Beyond identifying vulnerabilities, this assessment helped me understand how security findings should be documented in a clear and structured manner so that they can be understood, prioritized, and remediated.

This project is part of my ongoing hands-on cybersecurity learning journey and supports my preparation for the **CEH v13** certification.

I plan to continue developing practical cybersecurity projects covering web application security, network security, vulnerability management, SOC operations, incident response, and threat detection.

All testing was performed exclusively within an authorized and isolated laboratory environment using an intentionally vulnerable application.

