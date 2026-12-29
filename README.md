DVWA Security Lab Notes
Overview
This repository documents security assessments performed on the Damn Vulnerable Web Application (DVWA), covering vulnerability exploitation and mitigation strategies for key security risks.
SQL Injection
 * Description: Exploiting un-sanitized input fields to execute arbitrary SQL queries against the database.
 * Mitigation: Implement prepared statements with parameterized queries and enforce strict input validation.
Cross-Site Scripting (XSS)
 * Description: Injecting malicious scripts into web pages viewed by other users.
 * Mitigation: Apply strict output encoding and implement a Content Security Policy (CSP).
Cross-Site Request Forgery (CSRF)
 * Description: Tricking an authenticated user into executing unwanted actions on a web application.
 * Mitigation: Require anti-CSRF tokens for state-changing requests and use SameSite cookie attributes.
