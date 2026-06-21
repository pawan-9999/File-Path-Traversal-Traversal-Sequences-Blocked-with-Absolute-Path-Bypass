# File-Path-Traversal-Traversal-Sequences-Blocked-with-Absolute-Path-Bypass
The objective of the lab was to retrieve the contents of the /etc/passwd file by bypassing the implemented input filtering mechanism
#Vulnerability Description

Path Traversal vulnerabilities occur when user-supplied input is used to construct file system paths without adequate validation. This can allow attackers to access files and directories outside the intended application directory.

In this scenario, traditional traversal payloads were blocked by the application. However, the server still accepted absolute file paths, making it possible to access sensitive files directly.


Methodology
Identified a parameter responsible for loading product images.
Tested common directory traversal payloads and observed that traversal sequences were filtered.
Analyzed application behavior to understand the implemented restrictions.
Tested the use of an absolute file path instead of traversal sequences.
Successfully accessed the target file and retrieved the contents of /etc/passwd.
Impact

If exploited in a real-world environment, this vulnerability could allow an attacker to:

Access sensitive system files
Obtain configuration files containing credentials
Gather information about the underlying operating system
Facilitate further attacks through information disclosure

Depending on the exposed files, this issue could contribute to privilege escalation or serve as a stepping stone toward Remote Code Execution (RCE).

Key Learning Outcomes
Understanding File Path Traversal vulnerabilities
Identifying weak input validation mechanisms
Recognizing absolute path bypass techniques
Assessing the security impact of arbitrary file access
Strengthening web application penetration testing methodology
Skills Practiced
Web Application Security Testing
Burp Suite
HTTP Request Analysis
Path Traversal Exploitation
Vulnerability Assessment
Information Disclosure Analysis

Platform: PortSwigger Web Security Academy
Category: Path Traversal
Difficulty: Apprentice
Status: Successfully Completed
