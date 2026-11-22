# DanaBot Lab – CyberDefenders Write-up

**Category:** Network Forensics  
**Difficulty:** Easy  
**Tools:** Wireshark, VirusTotal, ANY.RUN, NetworkMiner  
**Focus:** DNS Analysis, Initial Access, JavaScript Deobfuscation, Malware Execution, IOC Extraction

## 1. Scenario

The objective of this investigation was to analyze network traffic captured in a PCAP file and identify the initial access activity associated with DanaBot.

The investigation focused on identifying the attacker's IP address, locating the malicious JavaScript file used during initial access, calculating file hashes, determining the process responsible for executing the script, and identifying the second-stage malicious file downloaded by the attacker.

The analysis involved examining DNS requests, exporting HTTP objects, inspecting suspicious files, and reviewing the deobfuscated JavaScript code to understand the malware's execution process.

## 2. Investigation and Analysis

### Q1. Which IP address was used by the attacker during the initial access?

**Answer:** `62.173.142.148`

**Analysis:**

The investigation began by examining DNS traffic in the PCAP file. DNS requests can reveal suspicious domains contacted during the initial stages of an attack.

A suspicious DNS query for `portfolio.serveirc.com` was identified. By inspecting the DNS response associated with this domain, the returned IP address was found.

The IP address `62.173.142.148` was identified as the attacker's IP address used during initial access.

### Q2. What is the name of the malicious file used for initial access?

**Answer:** `allegato_708.js`

**Analysis:**

To identify the initial access file, HTTP objects were exported from Wireshark using:

**File → Export Objects → HTTP**

During the examination, a suspicious file named `login.php` was identified with the content type `application/octet-stream`. This indicated that the file might not contain normal PHP content.

Further inspection revealed that the file actually contained obfuscated JavaScript code. The HTTP response header also revealed the file's actual name as `allegato_708.js`.

This identified the malicious JavaScript file used during initial access.

### Q3. What is the SHA-256 hash of the malicious file used for initial access?

**Answer:**

`847b4ad90b1daba2d9117a8e05776f3f902dda593fb1252289538acf476c4268`

**Analysis:**

After identifying and extracting the suspicious file, its SHA-256 hash was calculated to obtain a unique file identifier.

The following command was used in Linux:

```bash
sha256sum login.php
```

The resulting SHA-256 hash was:

```text
847b4ad90b1daba2d9117a8e05776f3f902dda593fb1252289538acf476c4268
```

This hash can be used as an indicator of compromise when searching for the same file in other security investigations.

### Q4. Which process was used to execute the malicious file?

**Answer:** `wscript.exe`

**Analysis:**

The malicious initial access file was identified as a JavaScript file. On Windows systems, JavaScript files can be executed using Windows Script Host.

During the deobfuscation and examination of the malicious JavaScript code, references to objects such as `WScript.CreateObject` were identified.

These references indicated that the script used Windows Script Host functionality. The executable responsible for running the script was identified as:

```text
wscript.exe
```

### Q5. What is the file extension of the second malicious file utilized by the attacker?

**Answer:** `.dll`

**Analysis:**

Further examination of the deobfuscated JavaScript revealed that the script downloaded an additional file from a malicious domain.

The downloaded file was named `resources` and used the `.dll` extension.

A DLL (Dynamic Link Library) is a Windows file format that contains code and resources that can be loaded by applications or system processes.

The deobfuscated script also contained a reference to `rundll32.exe`, which is commonly used to execute functions exported by DLL files.

This confirmed that the second malicious file used the `.dll` extension.

### Q6. What is the MD5 hash of the second malicious file?

**Answer:**

`e758e07113016aca55d9eda2b0ffeebe`

**Analysis:**

The second malicious file was extracted from the HTTP traffic using Wireshark's HTTP object export functionality.

After extracting the DLL file, its MD5 hash was calculated using:

```bash
md5sum resources.dll
```

The resulting MD5 hash was:

```text
e758e07113016aca55d9eda2b0ffeebe
```

This hash provides another indicator that can be used to identify the second-stage malicious file.

## 3. Indicators of Compromise (IOCs)

The following indicators were identified during the investigation:

| Indicator | Value |
|---|---|
| Attacker IP Address | `62.173.142.148` |
| Suspicious Domain | `portfolio.serveirc.com` |
| Initial Access File | `allegato_708.js` |
| Initial Access File SHA-256 | `847b4ad90b1daba2d9117a8e05776f3f902dda593fb1252289538acf476c4268` |
| Execution Process | `wscript.exe` |
| Second-Stage File | `resources.dll` |
| Second-Stage File Extension | `.dll` |
| Second-Stage File MD5 | `e758e07113016aca55d9eda2b0ffeebe` |

## 4. MITRE ATT&CK Mapping

The CyberDefenders challenge identifies the following tactics:

| Tactic | Related Activity |
|---|---|
| Execution | Execution of the malicious JavaScript file through Windows Script Host (`wscript.exe`) |
| Command and Control | Network communication and retrieval of the additional malicious component from a malicious domain |

*Note: The challenge information provides tactic names but does not specify individual MITRE ATT&CK technique IDs. Therefore, no technique IDs have been assigned here.*

## 5. Conclusion

The DanaBot Lab investigation demonstrated how network traffic analysis can reveal malicious activity during an attack.

By examining DNS requests, the suspicious domain `portfolio.serveirc.com` and attacker IP address `62.173.142.148` were identified. HTTP object analysis revealed the initial access JavaScript file, `allegato_708.js`, which was disguised as `login.php` during transfer.

Further analysis identified `wscript.exe` as the process used to execute the malicious script. The deobfuscated JavaScript also revealed the download of a second-stage DLL file named `resources.dll`.

Finally, SHA-256 and MD5 hashes were calculated for the two malicious files, providing useful indicators of compromise.

This lab strengthened practical skills in Wireshark traffic analysis, DNS investigation, HTTP object extraction, JavaScript malware analysis, and IOC identification.
Thanks for reading! Happy hunting, and keep learning something new with every CTF.
