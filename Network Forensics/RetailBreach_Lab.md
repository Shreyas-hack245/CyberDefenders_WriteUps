# CyberDefenders: RetailBreach — CTF Write-up

In this challenge, we'll investigate a web application attack involving XSS, session hijacking, and path traversal.

The investigation takes us through several stages of an attack, starting with directory brute-forcing, followed by Cross-Site Scripting (XSS) exploitation, administrator session theft, unauthorized access, and finally path traversal attempts against sensitive system files.

I'll walk through how I approached each question, the evidence I found in the network traffic, and how I used Wireshark to piece together the attack.

Let's get started!

## Scenario Introduction

The challenge revolves around a retail web application that was targeted by an attacker attempting to gain unauthorized access.

The suspicious activity involved directory enumeration, malicious JavaScript injection, administrator session theft, and attempts to access sensitive files through a vulnerable application component.

As security analysts, our task is to investigate the captured network traffic and reconstruct the attacker's activities.

The challenge provides a PCAP file containing the network activity. We'll primarily use **Wireshark**, **NetworkMiner**, and **Brim** to inspect packets, analyze HTTP requests, and identify the evidence associated with the attack.

Let's break down the investigation question by question.

## The Questions

### 1. Identifying the attacker's IP address

The first question asks us to identify the IP address responsible for the suspicious activity.

I began by examining the captured network traffic in Wireshark and reviewing the source and destination IP addresses associated with suspicious HTTP requests.

By correlating the requests and identifying the source responsible for the attack-related activity, I determined the attacker's IP address.

**Finding:** `111.224.180.128`

### 2. Identifying the directory brute-forcing tool

Next, I investigated the requests generated during the reconnaissance phase to determine which tool was used to enumerate directories and files.

By inspecting the HTTP request patterns and the User-Agent header, I identified the tool used for directory brute-forcing.

**Finding:** `Gobuster`

Gobuster is commonly used to enumerate directories, files, and other resources on web servers during reconnaissance.

### 3. Identifying the XSS payload

The next step was to investigate the Cross-Site Scripting (XSS) attack.

I examined the HTTP requests and identified a JavaScript payload designed to extract browser cookies and send them to the attacker's server.

The injected script used the JavaScript Fetch API to transmit cookie information.

**Finding:** A cookie-exfiltration XSS payload.

This indicated that the attacker was attempting to steal session information from a victim's browser.

### 4. Identifying the administrator's first visit

To understand when the XSS payload was triggered, I examined the HTTP traffic associated with the administrator's interaction with the malicious page.

By correlating the relevant HTTP requests and timestamps, I identified the administrator's first recorded visit to the compromised page.

**Finding:** `2024-03-29 12:09 UTC`

This interaction was significant because the injected JavaScript could execute when the administrator accessed the malicious page.

### 5. Identifying the stolen session token

After investigating the administrator's interaction with the page, I examined the HTTP requests sent to the attacker's server.

The traffic revealed the session cookie transmitted as part of the attack.

**Finding:** A stolen administrator session token.

Session tokens allow web applications to maintain authenticated sessions. If an attacker obtains a valid session token, they may be able to impersonate the authenticated user without knowing their password.

### 6. Identifying the exploited PHP script

Next, I investigated the HTTP requests to determine which application component was targeted during the attack.

By examining the request URIs and associated parameters, I identified the PHP script involved in the exploitation.

**Finding:** `log_viewer.php`

The script was targeted as part of the attack against the retail web application.

### 7. Identifying the path traversal payload

The final question focuses on the path traversal attack.

I examined the HTTP requests and identified a payload containing multiple directory traversal sequences, indicating an attempt to access files outside the application's intended directory.

**Finding:** `../../../../../etc/passwd`

The attacker attempted to access `/etc/passwd`, a Linux system file containing local account information.

This demonstrated the potential impact of insufficient file path validation within the application.

## Reconstructing the Attack

By correlating the evidence from the PCAP, we can reconstruct the attack sequence:

1. **Reconnaissance:** The attacker targeted the retail web application.
2. **Directory Enumeration:** Gobuster was used to discover application directories and resources.
3. **XSS Exploitation:** Malicious JavaScript was injected into the web application.
4. **Session Theft:** The injected script attempted to extract the administrator's browser cookie.
5. **Session Hijacking:** The stolen session token was used to facilitate unauthorized access.
6. **Application Exploitation:** The attacker targeted `log_viewer.php`.
7. **Path Traversal:** The attacker attempted to access `/etc/passwd` through directory traversal.

## Security Takeaways

This challenge highlights how multiple web application security weaknesses can contribute to a compromise.

- Improper input handling can introduce Cross-Site Scripting vulnerabilities.
- Insecure session management can expose authenticated users to session hijacking.
- Directory enumeration can reveal application resources and potential attack surfaces.
- Insufficient file path validation can expose sensitive system files.
- Proper access controls, secure cookie configurations, and output encoding are essential for protecting web applications.

## Conclusion

The RetailBreach lab demonstrated how an attacker could chain multiple web application vulnerabilities to gain unauthorized access and attempt to retrieve sensitive system information.

Through HTTP traffic analysis, request inspection, and timestamp correlation, I was able to reconstruct the attack and identify the key indicators associated with directory enumeration, XSS, session theft, and path traversal.

The biggest takeaway was how seemingly separate vulnerabilities can work together to create a much larger security risk.

Thanks for reading! Happy hunting, and keep learning something new with every CTF.
