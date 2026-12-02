# Cybersecurity Interview Questions and Answers

150 commonly asked cybersecurity interview questions with concise, practical answers.

**Target audience:** Entry-level to experienced cybersecurity candidates, including SOC analysts, security analysts, ethical hackers, VAPT testers, and security engineers.

**How to use this guide:** Understand the concepts, practice explaining each answer in your own words, and prepare a real example or lab scenario wherever possible.

---

### Cybersecurity Fundamentals

1. What is cybersecurity?
   * Response: Cybersecurity is the practice of protecting systems, networks, applications, and data from unauthorized access, disruption, modification, or destruction.

2. What are the three pillars of the CIA triad?
   * Response: Confidentiality prevents unauthorized disclosure, Integrity prevents unauthorized modification, and Availability ensures authorized users can access systems and data when needed.

3. What is the difference between a threat, vulnerability, and risk?
   * Response: A threat is a potential cause of harm, a vulnerability is a weakness that can be exploited, and risk is the likelihood and impact of that exploitation.

4. What is an attack surface?
   * Response: An attack surface is the total set of points where an attacker could attempt to enter, affect, or extract data from an environment, including endpoints, applications, identities, APIs, and network services.

5. What is the principle of least privilege?
   * Response: Users, applications, and services should receive only the minimum permissions required to perform their tasks, for only as long as those permissions are needed.

6. What is defense in depth?
   * Response: Defense in depth uses multiple independent security controls—such as firewalls, MFA, endpoint protection, segmentation, and monitoring—so one failed control does not expose the entire environment.

7. What is the difference between authentication and authorization?
   * Response: Authentication verifies who a user or system is. Authorization determines what that authenticated identity is allowed to access or do.

8. What is non-repudiation?
   * Response: Non-repudiation provides evidence that a party performed an action and makes it difficult for that party to credibly deny it, commonly using digital signatures and reliable audit records.

9. What is a security control?
   * Response: A security control is a safeguard that reduces risk. Controls may be preventive, detective, corrective, deterrent, or compensating, and may be administrative, technical, or physical.

10. What is the difference between vulnerability assessment and penetration testing?
   * Response: A vulnerability assessment identifies and prioritizes potential weaknesses, often at scale. A penetration test safely validates whether selected weaknesses can be exploited and what impact could result.

11. What is a zero-day vulnerability?
   * Response: A zero-day is a vulnerability for which the affected vendor or defender has had no effective opportunity to develop and deploy a fix before exploitation or disclosure.

12. What is the difference between a false positive and a false negative?
   * Response: A false positive reports a problem that is not present. A false negative fails to detect a real problem; false negatives can be especially dangerous because attacks remain unnoticed.

13. What is defense evasion?
   * Response: Defense evasion is an attack tactic in which an adversary attempts to avoid or impair security controls, logging, monitoring, or detection mechanisms.

14. What is security hardening?
   * Response: Security hardening reduces the attack surface by disabling unnecessary services, removing default accounts, applying secure configurations, patching systems, and enforcing strong access controls.

15. What is a security baseline?
   * Response: A security baseline is an approved minimum set of configuration and control requirements used to build, assess, and maintain systems consistently.

---

### Networking and Network Security

16. What is the OSI model?
   * Response: The OSI model describes networking in seven layers: Physical, Data Link, Network, Transport, Session, Presentation, and Application. It helps explain where protocols and security controls operate.

17. What is the difference between TCP and UDP?
   * Response: TCP is connection-oriented and provides ordered, reliable delivery with retransmission. UDP is connectionless and has lower overhead but does not guarantee delivery or ordering.

18. What is the difference between a private IP and a public IP?
   * Response: A public IP is globally routable on the internet. A private IP is used inside private networks and is not directly routed across the public internet; common IPv4 private ranges are defined by RFC 1918.

19. What is the purpose of DNS?
   * Response: The Domain Name System translates domain names into records such as IP addresses and supports other records used for mail routing, service discovery, and domain verification.

20. What is DHCP?
   * Response: Dynamic Host Configuration Protocol automatically provides network configuration such as IP address, subnet mask, default gateway, and DNS servers to clients.

21. What is ARP and how can it be abused?
   * Response: Address Resolution Protocol maps IPv4 addresses to MAC addresses on a local network. Attackers may abuse it through ARP spoofing or poisoning to redirect or intercept local traffic.

22. What is a firewall?
   * Response: A firewall enforces traffic rules between networks or hosts. It can filter traffic using addresses, ports, protocols, connection state, applications, or other inspection features.

23. What is the difference between a stateful and stateless firewall?
   * Response: A stateless firewall evaluates packets independently against rules. A stateful firewall tracks connection state and can make decisions based on the context of an established session.

24. What is a DMZ in network security?
   * Response: A demilitarized zone is a segmented network area for externally reachable services. It limits direct access from untrusted networks to internal systems.

25. What is network segmentation?
   * Response: Network segmentation divides a network into security zones using VLANs, routing, firewalls, or other controls to restrict lateral movement and limit the impact of compromise.

26. What is a VPN?
   * Response: A virtual private network creates an encrypted tunnel over an untrusted network, allowing protected communication between remote users, devices, or sites.

27. What is the difference between IDS and IPS?
   * Response: An IDS detects suspicious activity and generates alerts. An IPS is typically placed inline and can block or drop traffic that matches detection rules.

28. What is a port scan?
   * Response: A port scan probes hosts to identify reachable TCP or UDP ports and infer which services may be listening. It is used in authorized security testing and network inventory.

29. What is the difference between HTTP and HTTPS?
   * Response: HTTP transfers web content without built-in transport encryption. HTTPS is HTTP protected by TLS, which provides encryption, integrity, and server authentication when correctly configured.

30. What happens during a TLS handshake?
   * Response: The client and server negotiate protocol parameters, authenticate the server using its certificate, establish shared key material, and derive session keys for encrypted communication.

---

### Operating Systems, Linux and Windows Security

31. What is the difference between a process and a thread?
   * Response: A process is an executing program with its own virtual address space and resources. Threads are execution paths within a process and share many process resources.

32. What is the Linux root account?
   * Response: Root is the superuser account with broad administrative privileges. Routine work should use a standard account and controlled privilege elevation such as sudo.

33. What do Linux file permissions mean?
   * Response: Linux permissions define read, write, and execute access for the owner, group, and others. They are commonly represented symbolically or with octal values such as 755.

34. What is the purpose of the sudo command?
   * Response: sudo allows an authorized user to execute a command with elevated privileges according to policy, while supporting accountability through logging.

35. Where are Linux authentication logs commonly stored?
   * Response: On many Linux distributions, authentication events are recorded in files such as /var/log/auth.log or /var/log/secure, or collected by journald. The exact location depends on the distribution and logging configuration.

36. What is SSH and how should it be secured?
   * Response: SSH provides encrypted remote administration. Secure it with key-based authentication, strong access controls, patched software, restricted exposure, and careful management of privileged accounts.

37. What is the Windows Registry?
   * Response: The Windows Registry is a hierarchical database that stores configuration for Windows, applications, users, and hardware. Changes should be controlled because incorrect edits can affect system stability and security.

38. What is Windows Event Viewer?
   * Response: Event Viewer is a Windows utility for reviewing event logs, including Security, System, and Application logs, which help investigate authentication, system, and application activity.

39. What is the purpose of Windows Defender Firewall?
   * Response: Windows Defender Firewall controls inbound and outbound network traffic based on configured rules and network profiles, helping reduce unauthorized network access.

40. What is User Account Control (UAC)?
   * Response: UAC helps prevent unauthorized administrative changes by prompting for consent or credentials when an operation requires elevated privileges.

41. What is a service in Windows?
   * Response: A Windows service is a background process that provides functionality without requiring an interactive user session. Unnecessary or misconfigured services can increase attack surface.

42. What is Sysmon?
   * Response: Sysmon is a Windows system service and driver from Microsoft Sysinternals that records detailed system activity—such as process creation, network connections, and file events—for security monitoring.

43. What is the difference between NTFS permissions and share permissions?
   * Response: NTFS permissions apply to files and folders on an NTFS volume. Share permissions apply when accessing a folder over the network; effective remote access is constrained by both.

44. What is PowerShell used for in security operations?
   * Response: PowerShell automates Windows administration and investigation, including process, service, event-log, and configuration checks. Its use should be monitored because attackers may also abuse it.

45. What is patch management?
   * Response: Patch management is the process of identifying, testing, prioritizing, deploying, and verifying software updates to remediate vulnerabilities and maintain supported systems.

---

### Ethical Hacking and VAPT

46. What is ethical hacking?
   * Response: Ethical hacking is authorized security testing performed within an agreed scope to identify weaknesses, validate impact safely, and recommend remediation.

47. What are the main phases of a penetration test?
   * Response: Typical phases are scoping and authorization, reconnaissance, discovery and enumeration, vulnerability analysis, controlled validation, evidence collection, reporting, and retesting.

48. What is the difference between black-box, grey-box, and white-box testing?
   * Response: Black-box testing provides little internal knowledge, grey-box testing provides partial knowledge or access, and white-box testing provides substantial internal information such as architecture or source code.

49. What is reconnaissance?
   * Response: Reconnaissance gathers information about an authorized target, such as domains, IP ranges, technologies, exposed services, and public information, to guide later testing.

50. What is the difference between passive and active reconnaissance?
   * Response: Passive reconnaissance uses information sources without directly interacting with target infrastructure. Active reconnaissance directly queries or probes target systems and may be detectable.

51. What is enumeration?
   * Response: Enumeration is the process of extracting detailed information from discovered services, such as usernames, shares, service versions, DNS records, or domain information.

52. What is Nmap used for?
   * Response: Nmap discovers hosts, scans ports, identifies services and versions, and can run scripts for additional checks. Scans must be limited to systems for which testing is authorized.

53. What is the purpose of the Nmap -sV option?
   * Response: The -sV option performs service/version detection to identify the application and version associated with open ports, helping assess exposure and potential vulnerabilities.

54. What is the difference between an open, closed, and filtered port?
   * Response: An open port has an application accepting connections. A closed port is reachable but has no listener. A filtered port cannot be reliably classified because a firewall or other control blocks probes.

55. What is Burp Suite used for?
   * Response: Burp Suite is a web application security testing platform used to intercept and inspect HTTP/S traffic, map application behavior, and test issues such as access control and input validation.

56. What is Metasploit?
   * Response: Metasploit is a penetration-testing framework that supports exploit research, payload handling, auxiliary scanning, and controlled validation in authorized environments.

57. What is a proof of concept (PoC)?
   * Response: A PoC is a minimal demonstration that a vulnerability exists or can produce a specific effect. It should be designed to minimize risk and avoid unnecessary data access or disruption.

58. What should a VAPT report contain?
   * Response: A report should include scope, methodology, executive summary, findings, severity and rationale, evidence, business impact, reproduction details, remediation guidance, limitations, and retest status.

59. How do you prioritize vulnerabilities?
   * Response: Prioritize using severity, exploitability, exposure, asset criticality, business impact, threat intelligence, and compensating controls. CVSS is useful but should not be the only factor.

60. What is the difference between exploitation and post-exploitation?
   * Response: Exploitation validates whether a weakness can be used to gain an unintended capability. Post-exploitation assesses the authorized impact, such as access level or reachable systems, while minimizing changes and data exposure.

---

### Web Application Security and OWASP

61. What is the OWASP Top 10?
   * Response: The OWASP Top 10 is an awareness document highlighting major web application security risk categories. It helps teams understand and prioritize common classes of application weaknesses.

62. What is SQL injection?
   * Response: SQL injection occurs when untrusted input changes the structure of a database query. Parameterized queries and safe query construction are primary defenses.

63. How can SQL injection be prevented?
   * Response: Use parameterized queries or prepared statements, avoid dynamic query concatenation, apply least-privilege database accounts, validate input, and handle errors safely.

64. What is cross-site scripting (XSS)?
   * Response: XSS occurs when attacker-controlled content is executed as script in another user's browser. Common categories include stored, reflected, and DOM-based XSS.

65. How can XSS be prevented?
   * Response: Use context-aware output encoding, safe templating, trusted sanitization where HTML is required, and avoid unsafe DOM sinks. Content Security Policy is an additional defense, not a substitute.

66. What is cross-site request forgery (CSRF)?
   * Response: CSRF tricks a user's authenticated browser into sending an unwanted request to an application. Defenses include anti-CSRF tokens, SameSite cookies, and origin or referer validation where appropriate.

67. What is server-side request forgery (SSRF)?
   * Response: SSRF occurs when an application can be induced to make requests to unintended destinations, potentially exposing internal services or metadata endpoints. Defenses include strict destination allowlists and network egress controls.

68. What is broken access control?
   * Response: Broken access control occurs when users can perform actions or access data beyond their permissions, such as accessing another user's records by changing an object identifier.

69. What is IDOR?
   * Response: Insecure Direct Object Reference is an access-control flaw where changing a user-controlled identifier exposes another object. Enforce authorization on every server-side object request.

70. What is security misconfiguration?
   * Response: Security misconfiguration includes unsafe defaults, unnecessary features, verbose errors, exposed admin interfaces, weak headers, and improperly configured cloud or application services.

71. What is file inclusion vulnerability?
   * Response: A file inclusion flaw occurs when an application loads files based on unsafe input, potentially exposing local files or executing remote content depending on the platform and configuration.

72. What is directory traversal?
   * Response: Directory traversal occurs when input manipulates file paths to access files outside an intended directory. Use canonical path validation, allowlists, and safe file APIs.

73. What is insecure deserialization?
   * Response: Insecure deserialization occurs when untrusted serialized data is processed unsafely, potentially causing object manipulation, authorization bypass, or code execution. Avoid unsafe formats and validate data integrity and types.

74. What is a Content Security Policy (CSP)?
   * Response: CSP is a browser security policy that restricts permitted content sources and execution behavior, helping reduce the impact of injection attacks such as XSS.

75. What are secure cookies?
   * Response: Secure cookie attributes include Secure (HTTPS-only), HttpOnly (not accessible to client-side scripts), and SameSite (controls cross-site sending). Appropriate Path, Domain, and expiry settings also matter.

---

### SOC, SIEM and Threat Detection

76. What is a Security Operations Center (SOC)?
   * Response: A SOC is a function or team that monitors, detects, investigates, and coordinates response to security events across an organization's environment.

77. What is the difference between a security event and a security incident?
   * Response: An event is an observable activity in a system. An incident is an event or series of events that has been assessed as compromising—or threatening to compromise—security and requires response.

78. What is SIEM?
   * Response: Security Information and Event Management platforms collect and normalize logs, correlate activity, generate alerts, and support investigation, reporting, and compliance.

79. What is log correlation?
   * Response: Log correlation connects related events from multiple sources using fields such as user, host, IP address, timestamp, and process to identify patterns that may indicate an attack.

80. What is a use case in SIEM?
   * Response: A SIEM use case is a defined detection scenario that specifies relevant data sources, logic, thresholds, severity, and analyst response—for example, repeated failed logins followed by a successful login.

81. What is a false-positive alert in a SOC?
   * Response: A false-positive alert indicates suspicious activity when the underlying behavior is benign. Analysts validate context and tune detection logic without creating blind spots.

82. What is alert triage?
   * Response: Alert triage is the initial assessment of an alert's credibility, scope, severity, affected assets, and required next steps, including escalation or closure with documented evidence.

83. What is an IOC?
   * Response: An Indicator of Compromise is an observable artifact associated with potentially malicious activity, such as a hash, domain, IP address, URL, or file path. IOCs require context and can become stale.

84. What is the difference between an IOC and an IOA?
   * Response: An IOC is an artifact associated with compromise. An Indicator of Attack (IOA) describes behavior or a pattern suggesting an attack is occurring, often providing more behavioral context.

85. What is threat hunting?
   * Response: Threat hunting is a proactive, hypothesis-driven search for malicious activity that may not have generated existing alerts, using telemetry, threat intelligence, and behavioral analysis.

86. What is MITRE ATT&CK?
   * Response: MITRE ATT&CK is a knowledge base of adversary tactics, techniques, and procedures based on observed behavior. Defenders use it to map detections, assess coverage, and structure investigations.

87. What is the difference between a tactic, technique, and procedure?
   * Response: A tactic describes an adversary's objective, a technique describes how the objective is achieved, and a procedure is a specific implementation used by an adversary.

88. What is an escalation matrix in a SOC?
   * Response: An escalation matrix defines who should be notified, when, and through which channel based on incident severity, business impact, service ownership, and response responsibilities.

89. What is a SIEM dashboard?
   * Response: A SIEM dashboard visualizes security telemetry and operational metrics such as alert volume, severity, authentication trends, endpoint activity, and incident status.

90. What is the role of a Tier 1 SOC analyst?
   * Response: A Tier 1 analyst monitors alerts, performs initial triage, validates basic indicators, documents evidence, follows playbooks, and escalates suspicious or complex cases.

---

### Incident Response, Malware and Forensics

91. What are the common phases of incident response?
   * Response: A common lifecycle includes preparation; detection and analysis; containment; eradication; recovery; and post-incident lessons learned. Organizations should tailor it to their response plan.

92. What is incident containment?
   * Response: Containment limits an incident's spread and impact, for example by isolating an endpoint, disabling a compromised account, or blocking malicious traffic while preserving evidence where possible.

93. What is the difference between containment, eradication, and recovery?
   * Response: Containment limits ongoing damage, eradication removes the threat and its persistence, and recovery restores systems and services safely while monitoring for recurrence.

94. What is a playbook in incident response?
   * Response: A playbook is a documented, repeatable set of actions for a specific incident type, including validation steps, decision points, containment actions, communications, and escalation.

95. What is digital forensics?
   * Response: Digital forensics is the disciplined identification, preservation, acquisition, examination, and reporting of digital evidence while maintaining its integrity and traceability.

96. What is chain of custody?
   * Response: Chain of custody is the documented record of who collected, handled, transferred, stored, and examined evidence, including timestamps and integrity checks.

97. Why is hashing important in digital forensics?
   * Response: Cryptographic hashes such as SHA-256 help verify that acquired evidence has not changed. Investigators record hashes during acquisition and subsequent verification.

98. What is volatile data?
   * Response: Volatile data is information that can disappear when a system loses power or changes state, such as RAM contents, active network connections, running processes, and logged-in sessions.

99. What is malware?
   * Response: Malware is software designed to perform unauthorized or harmful actions, including stealing information, disrupting systems, spying, or providing unauthorized access.

100. What is the difference between a virus, worm, and Trojan?
   * Response: A virus attaches to a host file and spreads when that host is executed, a worm self-propagates across systems, and a Trojan disguises malicious functionality as legitimate software.

101. What is ransomware?
   * Response: Ransomware is malware or an attack operation that denies access to data or systems, commonly through encryption and sometimes through data theft and extortion.

102. What is a rootkit?
   * Response: A rootkit is a set of tools or techniques designed to maintain privileged access and conceal malicious activity, potentially at user, kernel, or firmware level.

103. What is fileless malware?
   * Response: Fileless malware relies heavily on legitimate system tools, memory, scripts, or registry mechanisms rather than traditional executable files on disk, making behavioral monitoring important.

104. What is sandboxing?
   * Response: Sandboxing executes suspicious files or code in an isolated environment to observe behavior while reducing the risk to production systems. Evasion and environment limitations must be considered.

105. What is the difference between quarantine and deletion in antivirus?
   * Response: Quarantine isolates a suspicious file to prevent execution while retaining it for review or restoration. Deletion removes it, which may destroy evidence or make recovery impossible.

---

### Identity, Active Directory and Access Management

106. What is Active Directory?
   * Response: Active Directory Domain Services is Microsoft's directory service for centrally managing identities, computers, authentication, and policy within a Windows domain environment.

107. What is a domain controller?
   * Response: A domain controller hosts Active Directory services and handles domain authentication, directory queries, and policy-related functions.

108. What is LDAP?
   * Response: Lightweight Directory Access Protocol is used to access and manage directory information, including users, groups, and organizational objects.

109. What is Kerberos authentication?
   * Response: Kerberos is a ticket-based network authentication protocol. In Active Directory, clients obtain tickets from the Key Distribution Center to authenticate to domain services.

110. What is the difference between NTLM and Kerberos?
   * Response: Kerberos uses tickets and mutual-authentication capabilities, while NTLM is a challenge-response authentication protocol. Modern Windows domain environments generally prefer Kerberos where supported.

111. What is Group Policy?
   * Response: Group Policy centrally manages configuration and security settings for users and computers in an Active Directory environment.

112. What is Multi-Factor Authentication (MFA)?
   * Response: MFA requires two or more independent factor types, such as something you know, have, or are, to reduce the risk of account compromise.

113. What is Single Sign-On (SSO)?
   * Response: SSO allows users to authenticate once with an identity provider and access multiple trusted applications without repeatedly entering credentials, subject to session and token controls.

114. What is Privileged Access Management (PAM)?
   * Response: PAM controls and monitors high-risk accounts and sessions through measures such as credential vaulting, just-in-time access, approval workflows, and session recording.

115. What is account lockout policy?
   * Response: An account lockout policy temporarily locks an account after a configured number of failed authentication attempts, helping reduce password guessing while requiring careful tuning to prevent denial-of-service abuse.

---

### Cryptography and Data Protection

116. What is encryption?
   * Response: Encryption transforms readable plaintext into ciphertext using an algorithm and key so that only parties with the appropriate decryption capability can recover the original data.

117. What is the difference between symmetric and asymmetric encryption?
   * Response: Symmetric encryption uses the same secret key for encryption and decryption. Asymmetric cryptography uses a public/private key pair and supports functions such as key exchange and digital signatures.

118. What is hashing?
   * Response: Hashing maps input data to a fixed-length digest. Cryptographic hash functions are designed to make it computationally infeasible to recover the input or find collisions.

119. What is the difference between hashing and encryption?
   * Response: Encryption is reversible with the correct key and protects confidentiality. Hashing is designed to be one-way and is used for integrity checks, fingerprints, and password verification schemes.

120. What is salting in password storage?
   * Response: A salt is a unique random value added to each password before deriving its stored verifier. It prevents identical passwords from producing identical stored hashes and defeats precomputed rainbow tables.

121. Why should passwords not be stored using plain SHA-256?
   * Response: Fast general-purpose hashes allow attackers to test guesses rapidly. Passwords should be stored using a dedicated password-hashing scheme such as Argon2id, scrypt, bcrypt, or PBKDF2 with appropriate parameters and unique salts.

122. What is a digital signature?
   * Response: A digital signature is created using a private key and verified with the corresponding public key. It provides integrity and signer authentication, and can support non-repudiation under appropriate key and process controls.

123. What is a digital certificate?
   * Response: A digital certificate binds an identity to a public key and is signed by a certificate authority or other trusted issuer. It supports trust decisions in systems such as TLS.

124. What is PKI?
   * Response: Public Key Infrastructure is the framework of policies, roles, certificates, certificate authorities, and processes used to create, distribute, validate, and revoke public-key certificates.

125. What is key rotation?
   * Response: Key rotation replaces cryptographic keys according to a defined schedule or event, limiting exposure from compromised or aging keys and requiring secure migration and revocation processes.

---

### Cloud, Email and Modern Security

126. What is the shared responsibility model in cloud security?
   * Response: The cloud provider secures the underlying cloud infrastructure, while the customer secures responsibilities such as identities, data, configurations, and workloads according to the service model.

127. What is an IAM role in cloud platforms?
   * Response: An IAM role is an identity with a defined set of permissions that can be assumed by users or services, often using temporary credentials instead of long-lived access keys.

128. What is a misconfigured cloud storage bucket?
   * Response: It is a storage resource whose access policy or settings expose data or permit unintended actions. Prevent this with least-privilege policies, public-access controls, monitoring, and periodic reviews.

129. What is cloud security posture management (CSPM)?
   * Response: CSPM tools continuously assess cloud configurations against security policies and standards, identifying risks such as public exposure, excessive permissions, and missing encryption.

130. What is a container security risk?
   * Response: Risks include vulnerable images, excessive container privileges, exposed secrets, insecure registries, weak isolation, and unpatched hosts or orchestration platforms.

131. What is DevSecOps?
   * Response: DevSecOps integrates security into the software delivery lifecycle through practices such as threat modeling, secure coding, dependency scanning, secret detection, infrastructure checks, and continuous monitoring.

132. What is phishing?
   * Response: Phishing is social engineering that uses deceptive messages or websites to trick people into revealing information, transferring money, or executing malicious actions.

133. What is Business Email Compromise (BEC)?
   * Response: BEC is an email-enabled fraud in which attackers impersonate or compromise trusted accounts to manipulate payments, obtain sensitive information, or redirect business processes.

134. What is SPF, DKIM, and DMARC?
   * Response: SPF identifies permitted sending hosts, DKIM adds a cryptographic signature to messages, and DMARC lets domain owners publish alignment and handling policies and receive reports.

135. What is Data Loss Prevention (DLP)?
   * Response: DLP technologies and processes detect and help prevent sensitive information from being exposed, transferred, or stored in unauthorized locations.

---

### Practical Scenarios and Interview Troubleshooting

136. A user reports repeated account lockouts. How would you investigate?
   * Response: Review identity-provider and domain authentication logs, identify source hosts and timestamps, check scheduled tasks, services, mapped drives, mobile clients, and stale credentials, then determine whether the pattern is user error or malicious guessing.

137. A SIEM alert reports multiple failed logins followed by a success. What would you do?
   * Response: Correlate the events by account, source IP, device, and time; check geolocation and sign-in risk where available; review MFA and subsequent activity; validate with the user or owner; contain and escalate if compromise is likely.

138. An endpoint is suspected to be infected with ransomware. What are your first actions?
   * Response: Follow the incident plan, isolate the endpoint from networks without powering it off unless policy directs otherwise, alert the response team, preserve volatile and forensic evidence, identify affected assets, and protect backups.

139. A public-facing server has an unexpected open port. How would you respond?
   * Response: Confirm the port and owning process, compare it with the approved baseline and business requirement, identify exposure and service version, restrict access if unauthorized, and document remediation and validation.

140. How would you investigate a suspicious PowerShell execution?
   * Response: Review process creation telemetry, command line, parent process, user, host, script-block logs, network connections, file and registry activity, and related alerts; correlate behavior with known administrative activity.

141. How would you investigate a possible data exfiltration event?
   * Response: Identify the data, account, endpoint, destination, transfer volume, and timeline; correlate proxy, DNS, firewall, cloud audit, and endpoint logs; preserve evidence and follow privacy and incident escalation procedures.

142. A website is vulnerable to SQL injection. What remediation would you recommend?
   * Response: Replace dynamic query concatenation with parameterized queries, review all query paths, reduce database privileges, add regression tests, review logs for exploitation, and retest the fix.

143. A vulnerability scanner reports a critical finding. What steps do you take?
   * Response: Validate the affected asset and version, confirm exposure and finding accuracy safely, assess exploitability and business criticality, identify mitigations, assign an owner and deadline, and verify remediation through rescanning or retesting.

144. How would you explain a critical vulnerability to a non-technical manager?
   * Response: Explain what asset is affected, what an attacker could achieve, the business consequences, how exposed the system is, the recommended action, the urgency, and any temporary mitigation in plain language.

145. What information should you collect when escalating a SOC alert?
   * Response: Include alert ID and time, affected user and assets, source and destination details, relevant log evidence, observed behavior, severity rationale, actions already taken, business impact, and the specific decision or support required.

146. A user clicked a suspicious email link. What should you do?
   * Response: Record the message and timeline, determine whether credentials or files were submitted or executed, inspect endpoint and identity telemetry, reset or revoke affected credentials when warranted, block indicators, and follow the phishing response playbook.

147. How would you verify whether a host is communicating with a command-and-control server?
   * Response: Correlate DNS, proxy, firewall, endpoint, and network telemetry; inspect destination reputation, timing, beaconing patterns, process ownership, and related hosts; then validate findings before containment.

148. What is lateral movement and how can defenders detect it?
   * Response: Lateral movement is an adversary's movement from one system or account to another inside an environment. Detect it through unusual remote logons, administrative shares, remote service creation, credential use, and abnormal east-west traffic.

149. How do you handle a vulnerability that cannot be patched immediately?
   * Response: Document the risk and business owner, apply compensating controls such as isolation, access restrictions, WAF rules, or disabling the vulnerable feature, monitor for exploitation, and set a tracked remediation deadline.

150. What makes a good security incident report?
   * Response: A good report is accurate, time-ordered, evidence-based, audience-appropriate, and actionable. It explains scope, impact, root cause where known, response actions, remaining risk, and prevention measures.

---

## Interview Preparation Notes

- Be prepared to explain the **why** behind each security control, not only its definition.
- For practical questions, explain your investigation in a clear sequence: validate, scope, collect evidence, assess impact, contain or remediate, document, and verify.
- Use only authorized labs and systems when demonstrating scanning, exploitation, or other offensive security techniques.
- Adapt answers to the job description and the tools actually used by the organization.

## Disclaimer

This document is an educational interview-preparation resource. It is not a substitute for vendor documentation, organizational policies, or hands-on experience.
