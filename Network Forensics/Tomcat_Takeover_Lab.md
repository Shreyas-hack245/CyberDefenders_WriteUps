# CyberDefenders: Tomcat Takeover — CTF Write-up

In this challenge, we'll investigate a web server compromise involving an Apache Tomcat administration interface.

The investigation takes us through several stages of an attack, starting with port scanning and service discovery, followed by directory enumeration, credential compromise, malicious WAR file deployment, and finally reverse shell activity.

I'll walk through how I approached each question, the Wireshark filters I used, and the evidence I found in the network traffic.

Let's get started!

## Scenario Introduction

A suspicious activity alert was raised against a web server, indicating potential unauthorized access and malicious activity.

As security analysts, our task is to investigate the captured network traffic, identify the attacker, and understand how the Tomcat server was compromised.

The challenge provides a PCAP file containing the network activity. We'll primarily use **Wireshark** and **NetworkMiner** to inspect packets, analyze HTTP streams, and reconstruct the attack.

Let's break down the investigation question by question.

## The Questions

### 1. Identifying the attacker's IP address

The first question asks us to identify the IP address responsible for the suspicious activity.

My first step was to examine TCP conversations in Wireshark.

I navigated to:

`Statistics → Conversations → TCP`

By reviewing the connections and observing the unusual pattern of requests targeting multiple destination ports on the server, I identified the source IP responsible for the reconnaissance activity.

**Finding:** `14.0.0.120`

### 2. Identifying the attacker's country

Next, I needed to determine the geographical location associated with the attacker's IP address.

Using an IP geolocation lookup, I investigated the source IP identified in the previous step.

**Finding:** China

### 3. Identifying the Tomcat administration port

The next step was to identify the port hosting the Tomcat administration interface.

I filtered HTTP traffic originating from the attacker using:

`ip.src == 14.0.0.120 && http`

By examining the HTTP requests and their destination ports, I identified the port associated with the Tomcat administration service.

**Finding:** `8080`

### 4. Identifying the directory enumeration tool

Now that the web service was identified, I investigated how the attacker explored the web server for accessible directories and endpoints.

I examined HTTP requests and responses, particularly requests resulting in `404 Not Found` responses.

By following the HTTP streams and inspecting the User-Agent header, I identified the directory enumeration tool used during reconnaissance.

**Finding:** Gobuster

### 5. Identifying the discovered administration directory

The next question asks us to identify the Tomcat administration directory discovered during enumeration.

I filtered successful HTTP responses using:

`http && http.response.code == 200`

After correlating the responses with the corresponding request URIs, I identified the administration endpoint.

**Finding:** `/manager`

### 6. Identifying the compromised credentials

Next, I investigated the authentication traffic to determine which credentials were used to access the Tomcat administration interface.

By inspecting the HTTP authentication headers and the corresponding traffic, I uncovered the credentials used during the attack.

**Finding:** `admin:tomcat`

### 7. Identifying the malicious uploaded file

The investigation then moved towards identifying the file uploaded to the server.

I filtered HTTP POST requests originating from the attacker using:

`ip.src == 14.0.0.120 && http.request.method == "POST"`

By following the HTTP stream and inspecting the upload request, I identified the malicious WAR file.

**Finding:** `JXQOZY.war`

The upload indicated an attempt to deploy a malicious application on the Tomcat server.

### 8. Identifying the reverse shell callback

Finally, I investigated the traffic associated with the reverse shell attempt.

By examining the relevant TCP stream and inspecting the payload, I identified a shell redirection pattern involving `/dev/tcp/`.

This revealed the destination used for the reverse shell callback.

**Finding:** `14.0.0.120:443`

## Attack Timeline

By correlating the findings from the investigation, we can reconstruct the attack sequence:

1. **Reconnaissance:** The attacker scanned the server for accessible ports.
2. **Service Discovery:** The Tomcat administration service was identified on port 8080.
3. **Directory Enumeration:** Gobuster was used to discover the `/manager` endpoint.
4. **Credential Compromise:** The attacker authenticated using `admin:tomcat`.
5. **Malicious Deployment:** A WAR file named `JXQOZY.war` was uploaded.
6. **Reverse Shell:** The compromised server attempted to establish an outbound connection to the attacker.

## Conclusion

This challenge demonstrated how network traffic analysis can help reconstruct a web server compromise, from initial reconnaissance to malicious application deployment and reverse shell activity.

By using Wireshark's display filters, TCP conversations, and HTTP stream analysis, I was able to identify the attacker, uncover the enumeration tool, determine the compromised credentials, and trace the reverse shell attempt.

The biggest takeaway was how correlating different network events can help uncover the bigger picture of an attack.

Thanks for reading! Happy hunting, and keep learning something new with every CTF.
