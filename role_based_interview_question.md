# Role-Specific Cybersecurity Interview Questions (50 Questions with Answers)

> Format follows `Role_Specific_Depth.md`: organized by track (SOC/Blue Team, Red Team/Pentest, Cloud Security, GRC), with **Question + Answer** structure. Each track includes scenario-based questions commonly asked in 3–10 years experience interviews.

---

## Track A: SOC Analyst / Blue Team

### A1. Walk me through the incident response lifecycle.

**Answer:** Preparation (plans, tooling, training), Detection and Analysis (identify and scope), Containment, Eradication and Recovery (isolate, remove the threat, restore, verify), and Post-Incident Activity (lessons learned and improvements). These phases overlap in practice; for example, analysis continues during containment as new indicators appear.

### A2. You get an alert for a successful login from another country. What do you do?

**Answer:** First verify rather than assume. Check the user, source IP and geolocation, whether MFA was used, device and user-agent, and whether the user travels or uses a VPN.

Then look for post-login activity: mailbox rule creation, forwarding rules, unusual downloads, new MFA devices, access to sensitive apps. Compare with the user's normal baseline and check for other logins from the same IP.

If suspicious: contact the user through a separate channel, revoke sessions and tokens, reset the password and MFA, and escalate as an incident. If benign, document it and tune the rule if appropriate.

### A3. A user's laptop is beaconing to a known malicious IP. What are your next steps?

**Answer:** Confirm the alert in proxy, firewall and EDR data; identify the process making the connection. Contain: isolate the host with EDR network containment (keep it powered on to preserve memory). Scope: search the environment for the same IP, domain, hash and process; check for lateral movement and credential use. Investigate: how it arrived (email, download, exploit), persistence mechanisms, data accessed. Eradicate and recover: reimage the host, reset credentials, block IOCs, restore service. Document and improve detections.

### A4. How do you prioritise 50 alerts arriving at once?

**Answer:** Prioritise by severity, asset criticality and confidence: alerts on domain controllers, privileged accounts or internet-facing systems come first, along with alerts that correlate with others. Known noisy rules are handled last or batched. Escalate anything showing active compromise immediately and keep a record of what was deferred and why. Over time, raise recurring noise for tuning.

### A5. What is the difference between a false positive and a false negative? Which is worse?

**Answer:** A false positive is a benign event flagged as malicious; a false negative is a real attack missed. False negatives are generally more dangerous because the threat goes unnoticed, but too many false positives cause alert fatigue and lead analysts to miss real threats, so both must be managed.

### A6. What is EDR and how does it differ from antivirus?

**Answer:** Traditional antivirus mainly uses signatures to block known malware. EDR continuously records endpoint telemetry (process creation, network connections, file and registry changes), detects behavioral patterns, and gives responders tools to investigate and contain (isolate host, kill process, collect files). EDR is oriented to detection and response, not just prevention.

### A7. What are IOCs and IOAs?

**Answer:** Indicators of Compromise are artefacts showing a compromise has occurred (hashes, IPs, domains, registry keys). Indicators of Attack focus on attacker behavior and intent (for example, a Word process spawning PowerShell). IOAs are more durable because attackers change IOCs easily.

### A8. How would you investigate a suspected brute force attack?

**Answer:** Query authentication logs for many failures (4625 on Windows, auth.log on Linux) grouped by source IP and target account. Check whether a success (4624) followed the failures, the logon type and source. If successful, treat the account as compromised: reset credentials, review activity after login, and look for lateral movement. Block the source and consider rate limiting, lockout policy and MFA.

### A9. What would you look for to detect data exfiltration?

**Answer:** Large or unusual outbound transfers, uploads to personal cloud storage, connections to rare external hosts, DNS tunnelling (long or high-volume queries), use of archive tools before transfer, off-hours activity, and DLP alerts. Baselining per user and host makes anomalies easier to spot.

### A10. A user reports that their files have strange new extensions and will not open. What do you do?

**Answer:** This is a classic ransomware indicator. Isolate the machine from the network immediately, without powering it off, so memory evidence survives. Escalate immediately as a potential incident. Check which shares and other machines are affected, and identify the ransomware variant if possible to understand its propagation behavior. Leave decisions about attacker demands to incident leads.

### A11. A user's mailbox has a new rule forwarding all mail to an external address. What do you do?

**Answer:** This is a classic sign of business email compromise (BEC). Check when the rule was created and from where, review sign-ins and MFA events, remove the rule, revoke sessions, reset credentials, and determine what was forwarded. Check for other persistence mechanisms such as OAuth application grants.

### A12. How do you use MITRE ATT&CK when triaging an alert?

**Answer:** Map the alert to a technique in MITRE ATT&CK, then use that to ask what would normally come before and after it, and check for those too. This provides context and helps scope the investigation beyond the single alert.

### A13. What Windows event IDs do you look at most, and why?

**Answer:** 4624 and 4625 (successful and failed logons, including logon type such as 3 for network and 10 for RDP), 4648 (explicit credentials), 4672 (special privileges assigned), 4688 (process creation), 4769 (Kerberos service tickets), and 1102 (audit log cleared). These cover authentication, privilege use, process execution, and anti-forensics.

---

## Track B: Red Team / Penetration Tester

### B1. Walk me through how you would approach a penetration test of a web application.

**Answer:** Start by confirming scope and rules of engagement. Then map the application (pages, parameters, APIs, roles) with a proxy such as Burp Suite, enumerate technologies and hidden content, and test systematically against the OWASP Top 10: authentication and session handling, access control (IDOR, privilege escalation across roles), injection, XSS, CSRF, file upload, business logic and misconfigurations. Validate each finding with a safe proof of concept, record evidence and impact, and write a report with prioritised remediation.

### B2. What is the difference between a vulnerability assessment and a penetration test?

**Answer:** A vulnerability assessment identifies and ranks weaknesses, typically with automated scanners, and is broad. A penetration test goes further by attempting to exploit them to show real impact and attack paths, and is more manual and targeted.

### B3. Explain black box, grey box and white box testing.

**Answer:** Black box: no prior knowledge of the target. Grey box: partial knowledge, such as a normal user account. White box: full knowledge, including source code and architecture. Grey and white box usually find more issues in less time.

### B4. What does an Nmap -sS scan do, and how is it different from -sT?

**Answer:** -sS is a SYN (half-open) scan: it sends SYN, and on SYN-ACK it sends RST without completing the handshake. It is faster and was historically stealthier, but needs raw-socket (root) privileges. -sT completes the full TCP connect and works without privileges but is more easily logged.

### B5. You have a low-privilege shell on a Linux box. How do you escalate?

**Answer:** Enumerate: id, sudo -l, kernel and OS versions, SUID/SGID files, cron jobs and writable scripts, running services and local ports, environment variables, and readable config or history files for credentials. Check GTFOBins for any usable sudo/SUID binaries and run LinPEAS for coverage. Choose the safest technique first, avoiding kernel exploits on production-like systems unless explicitly permitted.

### B6. How do you write a good penetration test report?

**Answer:** An executive summary in business terms, scope and methodology, findings ordered by risk (each with description, evidence/screenshots, impact, likelihood, CVSS or similar rating, and clear remediation), and a conclusion with retest recommendations. Findings must be reproducible and written so both technical staff and management can act on them.

### B7. What is the difference between red team, blue team and purple team?

**Answer:** Red team simulates real adversaries to test detection and response. Blue team defends and responds. Purple team is a collaborative exercise where red and blue share techniques and results in real time to improve detections quickly.

### B8. What is IDOR? Give a real example.

**Answer:** Insecure Direct Object Reference — changing `account_id=123` to `124` to access another user's data. Fix: enforce server-side authorization on every object request; never trust client-supplied identifiers alone.

### B9. Explain DCSync and what it gives an attacker.

**Answer:** DCSync uses the Directory Replication Service (DRS) protocol to request password hashes from a domain controller, as if the attacker were another DC. With Mimikatz (`lsadump::dcsync /user:krbtgt`), an attacker with Replication privileges dumps the krbtgt hash, enabling Golden Ticket creation and full domain compromise.

### B10. What is the difference between Pass-the-Hash and Pass-the-Ticket?

**Answer:** Pass-the-Hash uses an NTLM hash directly in authentication (NTLM protocol). Pass-the-Ticket injects a Kerberos TGT or service ticket into memory (Kerberos protocol). Different protocols mean different mitigations: PTH defenses focus on NTLM restriction and credential protection; PTT defenses focus on Kerberos hardening and ticket lifetime controls.

### B11. How do you test for SSRF and what is the cloud impact?

**Answer:** Test endpoints that accept URLs or file paths. Use Burp Collaborator or similar to confirm outbound requests. In cloud environments, attempt to access the instance metadata service (`169.254.169.254`) to retrieve temporary IAM credentials. Impact: attackers can pivot into the cloud control plane using the instance role's permissions.

### B12. What is JWT and how do you attack it?

**Answer:** JWT is a token format with three Base64URL parts: header, payload, signature. Common attacks: changing the algorithm to "none," algorithm confusion (RS256 to HS256), `kid` header injection (path traversal, SQLi, command injection), brute-forcing weak secret keys, and exploiting claims if the signature is not verified.

### B13. What is CSP and how does it prevent XSS?

**Answer:** Content Security Policy is a response header that restricts which sources the browser may load scripts, styles, and other resources from. It mitigates XSS by blocking inline scripts (unless 'unsafe-inline' is set), blocking inline event handlers, and restricting script sources to trusted domains. Deploy in report-only mode first to identify breakage.

---

## Track C: Cloud Security

### C1. Explain the shared responsibility model.

**Answer:** The cloud provider is responsible for security of the cloud: physical data centres, hardware and the virtualisation layer. The customer is responsible for security in the cloud: IAM, data classification and encryption, network configuration, OS and application patching on IaaS, and logging. With SaaS the customer retains responsibility mainly for identities, data and access settings.

### C2. An S3 bucket was found publicly accessible. What do you do?

**Answer:** Immediately block public access at bucket and account level, then review the bucket policy and ACLs. Use CloudTrail and S3 access logs to determine whether data was accessed and by whom. Assess what data was exposed, follow breach notification obligations if needed, rotate any exposed credentials, and prevent recurrence with Block Public Access enforced by service control policies, AWS Config rules and IaC scanning.

### C3. How do you secure IAM in AWS?

**Answer:** Enforce MFA, remove root usage, apply least privilege with scoped policies (no wildcard actions or resources), use roles with temporary credentials rather than long-lived access keys, use permission boundaries and SCPs in AWS Organizations, review access with IAM Access Analyzer, and rotate or remove unused credentials.

### C4. What is the difference between a security group and a network ACL?

**Answer:** Security groups are stateful, attached to instances or network interfaces, and allow-only. Network ACLs are stateless, applied at the subnet level, and support both allow and deny rules, so return traffic must be explicitly permitted.

### C5. How can an SSRF vulnerability lead to a cloud compromise?

**Answer:** The attacker makes the application request the instance metadata service (169.254.169.254) and retrieves temporary IAM role credentials, then uses them to access cloud resources. Mitigations: enforce IMDSv2, restrict the instance role's permissions, validate outbound requests, and monitor for use of credentials from unexpected IPs.

### C6. You receive an alert that an AWS access key is being used from an unusual region. What do you do?

**Answer:** Immediately disable the compromised access key (do not delete — preserve for investigation). Review CloudTrail for all API calls made with that key: what resources were accessed, what was created or modified. Check for new IAM users or roles created by the attacker. Revoke any sessions, rotate related credentials, and restore any modified resources from backup. Implement secret scanning to prevent future exposure.

### C7. How do you detect and respond to a misconfigured cloud storage bucket?

**Answer:** Use CSPM tools or AWS Config rules to detect public buckets. On alert: block public access immediately, review access logs (CloudTrail data events, S3 server access logs) to determine if unauthorized access occurred. Assess data sensitivity and follow breach notification procedures if required. Prevent recurrence with SCPs, account-level Block Public Access, and IaC scanning (Checkov, tfsec).

### C8. What are common cloud misconfigurations?

**Answer:** Public storage buckets, security groups allowing 0.0.0.0/0 on sensitive ports (SSH, RDP, databases), IAM users with long-lived access keys and excessive permissions, unencrypted data at rest, disabled logging (CloudTrail, VPC Flow Logs), default credentials, missing MFA on privileged accounts, and overly permissive IAM policies using wildcards.

### C9. How do you apply least privilege in a cloud environment with many services?

**Answer:** Start with deny-by-default, grant permissions based on actual usage (use IAM Access Analyzer or cloud provider's access advisor), scope policies to specific resources and conditions, use permission boundaries to cap maximum permissions, implement just-in-time access for elevated operations, and regularly review and remove unused permissions.

### C10. What is IMDSv2 and why does it matter?

**Answer:** AWS Instance Metadata Service v2 requires a PUT request to obtain a session token before accessing metadata. This defends against SSRF attacks that could otherwise read `169.254.169.254` and steal IAM role credentials. Enforce IMDSv2 at the account or instance level, and set hop limit to 1.

### C11. How do you secure a Kubernetes cluster?

**Answer:** Enable RBAC with least privilege, use NetworkPolicies to restrict pod-to-pod traffic (default deny), enforce Pod Security Standards (restricted profile), run containers as non-root with read-only root filesystem, scan images for vulnerabilities, use admission controllers (OPA/Gatekeeper, Kyverno) for policy enforcement, enable audit logging, and restrict access to the API server.

---

## Track D: GRC (Governance, Risk and Compliance)

### D1. How would you perform a risk assessment?

**Answer:** Define scope and identify critical assets, then identify threats and vulnerabilities for each. Estimate likelihood and impact using an agreed scale, calculate risk ratings, and record them in a risk register with owners. Recommend treatments (mitigate, transfer, accept, avoid), get management decisions, track remediation, and reassess periodically or when the environment changes.

### D2. What is the difference between a policy, a standard and a procedure?

**Answer:** A policy is a high-level management statement of intent and rules. A standard defines specific mandatory requirements that support the policy (for example, minimum password length). A procedure gives step-by-step instructions for performing a task. Guidelines are optional recommendations.

### D3. What is the difference between RTO and RPO?

**Answer:** RTO is the maximum acceptable time to restore a service after a disruption. RPO is the maximum acceptable amount of data loss measured in time, which determines how often backups or replication must run.

### D4. What is the difference between SOC 2 and ISO 27001?

**Answer:** ISO 27001 certifies that an organisation operates an ISMS meeting the standard and is recognised globally. SOC 2 is an attestation report by a CPA firm on controls relevant to the Trust Services Criteria (security, availability, processing integrity, confidentiality, privacy) and is common for US SaaS vendors. Type 1 covers design of controls at a point in time; Type 2 covers operating effectiveness over a period.

### D5. What would you do if a business owner refuses to remediate a high risk?

**Answer:** Make sure they understand the business impact in plain terms, discuss feasible alternatives or compensating controls, and escalate to the risk committee or senior management if needed. If the owner still accepts the risk, it should be formally documented with approval, an expiry or review date, and monitoring. Risk acceptance must be a conscious decision by someone with authority.

### D6. What is GDPR and what are its key principles?

**Answer:** The EU General Data Protection Regulation governs processing of personal data of people in the EU. Key principles: lawfulness, fairness and transparency; purpose limitation; data minimisation; accuracy; storage limitation; integrity and confidentiality; and accountability. Notable obligations include breach notification to the regulator within 72 hours and respecting data subject rights (access, erasure, portability).

### D7. What is a risk register and what does it contain?

**Answer:** A centralized document recording identified risks, their owners, likelihood, impact, treatment plans, due dates, current status, and residual risk after controls are implemented. It is the primary tool for tracking risk decisions and remediation progress.

### D8. What is the difference between qualitative and quantitative risk assessment?

**Answer:** Qualitative uses ratings such as High/Medium/Low based on judgment and agreed scales. Quantitative uses monetary values: SLE = asset value × exposure factor; ALE = SLE × annual rate of occurrence (ARO). Qualitative is faster and suits most operational decisions; quantitative provides financial justification for treatment investments.

### D9. What are risk treatment options?

**Answer:** Mitigate (implement controls to reduce risk), transfer (insurance, contractual shift), accept (acknowledge and monitor, with formal approval), and avoid (stop the activity that creates the risk). Each option should be documented with rationale and approval.

### D10. How do you measure the effectiveness of a security program?

**Answer:** Key Risk Indicators (KRIs), Key Performance Indicators (KPIs), audit results, compliance metrics, incident trends, vulnerability remediation timelines, control effectiveness assessments, and management reporting. Metrics should be actionable and tied to business objectives.

### D11. What is third-party risk management?

**Answer:** Assessing and monitoring security risks from vendors and service providers. Includes: vendor questionnaires, review of certifications (SOC 2, ISO 27001), contractual security clauses, ongoing monitoring, and offboarding procedures. Critical vendors require deeper assessment and more frequent review.

### D12. What is a BIA and why is it important?

**Answer:** Business Impact Analysis identifies critical business functions and the impact of their disruption over time. It determines RTO and RPO for each function, prioritizes recovery efforts, and provides the foundation for business continuity and disaster recovery planning.

### D13. A business unit wants to adopt a new SaaS tool. What is your GRC assessment process?

**Answer:** Review the vendor's security posture: certifications (SOC 2 Type II, ISO 27001), data handling practices (encryption, data residency, retention), access controls (SSO, MFA), incident response commitments, sub-processors, and breach notification terms. Assess data sensitivity and regulatory implications. Require contractual security clauses. Document the assessment and approval decision, and set a review date.

---

