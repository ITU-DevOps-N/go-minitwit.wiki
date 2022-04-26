# Risk Identification
## Identify assets (e.g. web application)
1. Go-Minitwit web application
2. Go-Minitwit API
3. Prometheus
4. Grafana
5. Logging

## Identify threat sources (e.g. SQL injection)
1. Hacker
2. Whistle-blower
3. Other DevOps groups
4. Exploitation of company secrets

## Construct risk scenarios (e.g. Attacker performs SQL injection on web application to download sensitive user data)

We have decided to construct our risk scenarios based on the OWASP top 10 awareness document https://owasp.org/www-project-top-ten/: 

1. Broken Access Control
- a. An attacker posts messages through the API impersonating another user.
- b. An attacker accesses our grafana dashboard.
2. Cryptographic Failures
- a. An attacker eavesdrops on the network where a user is using or logging in to the web application.
3. Injection
- a. An attacker performs SQL injections into the web-app forms (e.g. the login form).
4. Insecure Design
- a. An attacker exploits a design flaw in the web applications design to perform an attack.
5. Security Misconfiguration
- a. An attacker has access to the logs and uses it to gain information about the system.
- b. An attacker discovers the standard admin account and logs in with default password and takes over.
6. Vulnerable and Outdated Components
- a. An attacker takes advantage of a newly discovered security flaw in a library and attacks our services.
- b. An attacker takes advantage of a common system component vulnerability.
7. Identification and Authentication Failures
- a. An attacker tries to guess a user’s password and gets lucky and gains access.
- b. An attacker uses default admin credentials to get access to some system components.
8. Software and Data Integrity Failures
- a. An attacker takes advantage of the insecure CI/CD pipeline and installs malicious code to be distributed through the build and deploy process.
9. Security Logging and Monitoring Failures
- a. An attacker pollutes the logs and hides audit information from the system administrators, which may cause a lot of damage to the application.
- b. An attacker makes an undetected attack on the system.
10. Server-Side Request Forgery
- a. An attacker makes a XSPA attack providing information about open ports on the server.

# Risk Analysis

![Screenshot_1](https://user-images.githubusercontent.com/27631929/165302210-3cb11407-5081-46bb-92b3-ebed69c7fb0a.png)



# Pen-Test System 
We used Arachi (https://www.arachni-scanner.com/) to test our system for vulnerabilities. 
- High priority: our system is vulnerable to XSS (cross-site-scripting) 
- Medium priority: unecrypted password form and common directories
- Low priority: Password field with auto-complete, missing x-frame-options header

We will priotize to fix XSS. To do this we will sanitize the input. "Your application code should never output data received as input directly to the browser without checking it for malicious code." form https://www.acunetix.com/websitesecurity/cross-site-scripting/

The full report can be seen here: https://github.com/ITU-DevOps-N/go-minitwit/tree/develop/pen_report.html