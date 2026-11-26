# CyberDefenders: XXE Infiltration — CTF Write-up

In this challenge, we'll investigate a network intrusion involving an XML External Entity (XXE) injection vulnerability in a PHP-based web application.

The investigation takes us through several stages of an attack, starting with port scanning and moving towards malicious XML uploads, sensitive file disclosure, database credential exposure, MySQL authentication, and finally web shell identification.

I'll walk through how I approached each question, the Wireshark filters I used, and the evidence I found in the network traffic.

Let's get started!

## Scenario Introduction

The challenge is based on an online bookstore whose automated security monitoring system detects unusual XML data being processed by its web server.

The suspicious activity raises concerns about a possible XXE injection attack.

As security analysts, our task is to investigate the captured network traffic and understand what the attacker did.

The challenge provides a PCAP file containing the network activity. We'll primarily use **Wireshark** to inspect packets, follow HTTP streams, and identify the attacker's actions.

Let's break down the investigation question by question.

## The Questions

### 1. Identifying the highest-numbered open TCP port

The first question asks us to identify the highest-numbered open TCP port on the victim's web server.

My first step was to investigate the TCP traffic and look for evidence of port scanning.

During a TCP SYN scan, an attacker sends SYN packets to different ports. If a port is open, the target typically responds with a SYN-ACK packet.

Instead of manually inspecting every connection, I used the following Wireshark filter:

`tcp.flags.syn == 1 && tcp.flags.ack == 1`

This filter displays TCP packets where both SYN and ACK flags are set.

After applying it, I inspected the source ports of the responses to identify the open services.

**Finding:** `3306` was identified during the initial inspection. The complete filtered packet list must be checked to confirm that it is the highest-numbered open port.

### 2. Identifying the vulnerable PHP script

Next, we need to identify the complete URI of the PHP script vulnerable to XXE injection.

Since the attack involves uploading malicious XML data, HTTP POST requests are a good starting point.

I used this Wireshark filter:

`http.request.method == "POST"`

By examining the POST requests and their associated URIs, I investigated the application endpoint involved in processing the XML data.

Following the relevant HTTP stream helps reveal the request details and identify the vulnerable PHP script.

**Finding:** The vulnerable PHP script was identified by inspecting the relevant HTTP POST request.

### 3. Investigating the malicious XML payload

Next, I examined the XML data transmitted to the web application.

XXE vulnerabilities occur when an application processes XML input containing external entity references without properly restricting their resolution.

By following the relevant HTTP stream in Wireshark, I inspected the XML request data and investigated the payload associated with the exploitation attempt.

**Finding:** A malicious XML payload was used to exploit the XXE vulnerability.

### 4. Investigating sensitive file disclosure

The next step was to investigate whether the XXE exploitation attempt resulted in the disclosure of sensitive information.

I examined the HTTP responses associated with the malicious XML requests and looked for evidence of data originating from server-side resources.

By correlating the request payloads with their responses, I investigated the information exposed through the vulnerable XML processing mechanism.

**Finding:** Evidence of attempted sensitive file disclosure was identified in the network traffic.

### 5. Identifying exposed database credentials

Next, I investigated the captured traffic for evidence of database credential exposure.

By examining the relevant HTTP streams and the data returned by the application, I looked for information associated with database authentication.

The exposed information helped establish how sensitive application data could be compromised through the vulnerability.

**Finding:** Database credentials were identified during the investigation.

### 6. Investigating MySQL authentication

After identifying the database-related information, I examined the network traffic associated with MySQL communication.

I investigated the relevant connections and authentication activity to understand how the database was accessed during the attack.

**Finding:** MySQL authentication activity was identified in the captured traffic.

### 7. Identifying the web shell

Finally, I investigated the traffic for evidence of web shell activity.

By correlating the HTTP requests, responses, and related network events, I examined how the attacker attempted to interact with the compromised web application.

**Finding:** Evidence associated with web shell activity was identified during the investigation.

## Reconstructing the Attack

By correlating the evidence from the PCAP, we can reconstruct the attack sequence:

1. **Reconnaissance:** The attacker scanned the target server to identify accessible services.
2. **Service Discovery:** The exposed services were investigated as potential attack surfaces.
3. **XXE Exploitation:** Malicious XML data was submitted to the vulnerable PHP application.
4. **Information Disclosure:** The attacker attempted to retrieve sensitive server-side information.
5. **Credential Exposure:** Database-related credentials were exposed during the investigation.
6. **Database Access:** MySQL authentication activity was identified.
7. **Web Shell Activity:** Evidence of web shell interaction was investigated.

## Security Takeaways

This challenge highlights several important security weaknesses and defensive considerations:

- XML external entities should be disabled wherever they are not required.
- XML input should be securely parsed and validated.
- Sensitive files should never be exposed through application processing.
- Database credentials should be protected and rotated if compromised.
- Database services should not be unnecessarily exposed to untrusted networks.
- Web applications should be monitored for suspicious XML requests and unexpected server-side behavior.

## Conclusion

The XXE Infiltration lab demonstrated how insecure XML processing can expose sensitive information and potentially contribute to a broader web application compromise.

By analyzing HTTP requests, following TCP and HTTP streams, and correlating network activity in Wireshark, I investigated the attack and traced the suspicious interactions between the attacker and the application.

The biggest takeaway was how a seemingly simple XML processing vulnerability can become a serious security risk when combined with inadequate access controls and sensitive information exposure.

Thanks for reading! Happy hunting, and keep learning something new with every CTF.
