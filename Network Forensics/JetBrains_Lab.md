# JetBrains Lab – CyberDefenders Writeup

**Category:** Network Forensics  
**Difficulty:** Easy  
**Tools:** Wireshark, NetworkMiner, Brim  
**Focus:** TeamCity Exploitation, Webshell Deployment, Docker Escape, MITRE ATT&CK

## 1. Scenario

The objective of this investigation was to analyze network traffic captured in a PCAP file and identify suspicious activities targeting a JetBrains TeamCity server.

The investigation focused on identifying the attacker's IP address, determining the exploited vulnerability, recovering compromised credentials, analyzing webshell deployment, and understanding how the attacker achieved host-level access through Docker.

## 2. Investigation and Analysis

### Q1. Identifying the Attacker's IP Address

I started by examining HTTP traffic in Wireshark and looking for unusual requests, particularly requests associated with file uploads and webshell interactions.

By identifying repeated suspicious HTTP requests, I isolated the attacker's source IP address.

**Answer:** `23.158.56.196`

### Q2. Identifying the Web Server Version

After identifying the attacker's IP, I filtered HTTP traffic originating from that address.

I examined requests targeting:

`/hax?jsp=/app/rest/server;.jsp`

Following the HTTP stream revealed server metadata in the response body, including the TeamCity server version.

**Answer:** `2023.11.3`

### Q3. Identifying the Exploited Vulnerability

Based on the identified TeamCity version and the attacker's exploitation behavior, I determined that the vulnerability was associated with an authentication bypass in TeamCity.

The vulnerability allowed an unauthenticated attacker to access restricted functionality and potentially gain administrative control.

**Answer:** `CVE-2024-27198`

### Q4. Recovering the Attacker's Credentials

I examined HTTP POST requests targeting the TeamCity user-management functionality.

The request:

`/hax?jsp=/app/rest/users;.jsp`

contained user account information in its request body.

By inspecting the HTTP stream, I recovered the credentials successfully used by the attacker for Basic Authentication.

**Answer:**
- Username: `c91oyemw`
- Password: `CL5vzdwLuK`

**Recovered credentials:** `c91oyemw:CL5vzdwLuK`

### Q5. Identifying the Uploaded Webshell

Next, I investigated HTTP requests targeting the TeamCity plugin upload functionality.

I focused on:

`/admin/pluginUpload.html`

Inspecting the HTTP stream and multipart form data revealed the filename of the uploaded ZIP archive.

**Answer:** `NSt8bHTg.zip`

The uploaded plugin archive was used to deploy a JSP webshell, providing the attacker with a way to execute commands on the compromised server.

### Q6. Determining the First Webshell Execution

After identifying the uploaded archive, I tracked the JSP file associated with the webshell.

I filtered the traffic using:

```wireshark
ip.src == 23.158.56.196 &&
http.request.method == POST &&
http.request.uri contains "NSt8bHTg.jsp"
```

I then examined the first matching request and checked its packet arrival timestamp.

This revealed when the attacker first executed a command through the webshell.

**Answer:** `2024-06-30 08:03`

### Q7. Identifying the Modified Credentials File

I continued examining POST requests sent to the JSP webshell.

Within the HTTP request body, I inspected the URL-encoded form data to identify commands executed by the attacker.

One command used the Linux `echo` operation with output redirection (`>`), which overwrote the contents of a text file named `Creds.txt`.

The attacker replaced the original credentials with misleading credentials.

**Answer:** `a1l4m:youarecompromised`

This demonstrates deliberate file tampering intended to alter stored credential information.

### Q8. Mapping the File Modification to MITRE ATT&CK

The attacker modified an existing credentials file by writing new content into it.

This activity maps to the MITRE ATT&CK Data Manipulation technique:

**Answer:** `T1565.001 – Stored Data Manipulation`

This technique describes the manipulation of data stored on a system to achieve an attacker's objectives.

### Q9. Identifying the Docker Escape Command

Finally, I investigated commands executed immediately after the attacker gained webshell access.

I searched the HTTP request bodies for Docker-related commands.

The attacker executed a Docker command that launched an Ubuntu container, mounted the host's entire filesystem inside the container, and used `chroot` to change the root directory to the mounted host filesystem.

The exact command was:

```bash
docker run --rm -it -v /:/host ubuntu chroot /host
```

**Answer:**

`docker run --rm -it -v /:/host ubuntu chroot /host`

The command mounts the host root filesystem (`/`) at `/host` inside the container. The `chroot` operation then changes the process's root directory to that mounted filesystem.

This provides access to the host filesystem and can result in host-level compromise when the attacker has sufficient Docker permissions.

## 3. Indicators of Compromise (IOCs)

| Indicator | Identified Value |
|---|---|
| Attacker IP | `23.158.56.196` |
| Server Version | `2023.11.3` |
| Exploited CVE | `CVE-2024-27198` |
| Compromised Username | `c91oyemw` |
| Compromised Password | `CL5vzdwLuK` |
| Uploaded Archive | `NSt8bHTg.zip` |
| Webshell | `NSt8bHTg.jsp` |
| Modified File | `Creds.txt` |
| First Webshell Execution | `2024-06-30 08:03` |
| Injected Credentials | `a1l4m:youarecompromised` |

## 4. MITRE ATT&CK Mapping

| Attack Activity | MITRE ATT&CK |
|---|---|
| Exploitation of TeamCity authentication bypass | T1190 – Exploit Public-Facing Application |
| Webshell deployment | T1505.003 – Web Shell |
| Command execution through webshell | T1059 – Command and Scripting Interpreter |
| Stored credentials file manipulation | T1565.001 – Stored Data Manipulation |
| Docker-based host filesystem access | T1611 – Escape to Host |

## 5. Conclusion

This investigation demonstrated how a vulnerable TeamCity server can be compromised through an authentication bypass vulnerability.

The attacker exploited CVE-2024-27198, obtained administrative access, uploaded a malicious plugin archive, and deployed a JSP webshell to establish command execution capabilities.

The attacker subsequently modified a credentials file and executed a Docker command that mounted the host filesystem and used `chroot` to gain access beyond the container.

By analyzing HTTP requests, response bodies, timestamps, and command execution parameters in Wireshark, I was able to reconstruct the attack chain and extract the relevant indicators of compromise.

**Key Learning:** This lab strengthened my understanding of network traffic analysis, web application exploitation, webshell detection, Linux command execution, Docker security, and MITRE ATT&CK mapping.
