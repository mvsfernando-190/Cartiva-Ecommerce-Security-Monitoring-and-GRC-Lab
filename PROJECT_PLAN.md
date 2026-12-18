# Cartiva Digital Commerce – Project Plan

**Project:** E-Commerce Security Monitoring, Threat Investigation and GRC Assessment Lab  
**Status:** In Progress  
**Activity Numbering:** ACT-001 onwards

---

## 1. Project Execution Methodology

Each technical activity will follow this process:

1. Define the objective.
2. Establish the existing configuration or security baseline.
3. Select the appropriate tool or command.
4. Perform the assessment or test.
5. Analyse the results.
6. Identify and validate potential weaknesses.
7. Record evidence.
8. Recommend or implement remediation.
9. Verify the results.
10. Map relevant findings to security frameworks.

Activities will be recorded in `PROJECT_LOG.md`.

A task will only be marked complete when its expected outcome has been achieved and verified.

---

# 2. Detailed Project Stages

## Stage 1 – Project Establishment and Documentation

**Objective:** Establish the project repository and documentation structure.

Activities:
- Create a dedicated GitHub repository.
- Initialise the local Git repository.
- Prepare README.md.
- Prepare PROJECT_PLAN.md.
- Prepare PROJECT_LOG.md.
- Configure .gitignore.
- Establish activity numbering and documentation conventions.

Expected outcomes:
- Dedicated project repository.
- Documented scope and objectives.
- Version-controlled project history.

## Stage 2 – Ubuntu Server Security Baseline

**Objective:** Understand the current security configuration before making changes.

Activities:
- Identify listening TCP and UDP ports.
- Identify running network services.
- Review firewall rules.
- Examine network interfaces and routing.
- Review SSH configuration.
- Inspect user accounts and privileges.
- Examine file and directory permissions.
- Review installed packages and updates.
- Assess NGINX configuration.
- Review Node.js application exposure.

Expected outcomes:
- Initial server security baseline.
- Documented observations.
- Potential areas requiring further investigation.

## Stage 3 – Server Hardening and Service Management

**Objective:** Improve the security configuration of the Ubuntu server.

Activities:
- Review and harden SSH settings.
- Review firewall restrictions.
- Assess privileged account access.
- Review unnecessary services.
- Examine file permissions.
- Review system updates.
- Configure Node.js as a persistent systemd service.
- Ensure the Node.js backend is not unnecessarily exposed.
- Review NGINX security configuration.
- Verify TLS configuration.

Expected outcomes:
- Improved server configuration.
- Documented hardening actions.
- Verification evidence.

## Stage 4 – OWASP Juice Shop Deployment

**Objective:** Establish a separate intentionally vulnerable web application for controlled testing.

Activities:
- Review deployment requirements.
- Deploy OWASP Juice Shop.
- Configure network access restrictions.
- Verify application availability.
- Document the testing environment.
- Ensure the application is not exposed outside the authorised lab.

Expected outcomes:
- Functional Juice Shop testing environment.
- Documented deployment configuration.

## Stage 5 – Network Security Investigation

**Objective:** Assess network exposure and security configuration.

Activities:
- Perform network discovery.
- Identify active hosts.
- Examine exposed services.
- Investigate port accessibility.
- Review firewall behaviour.
- Examine network segmentation.
- Compare observed exposure with intended architecture.

Expected outcomes:
- Network assessment evidence.
- Identified security observations.
- Network security recommendations.

## Stage 6 – Web Application Security Assessment

**Objective:** Investigate web application security weaknesses.

Activities:
- Review HTTP and HTTPS behaviour.
- Examine security headers.
- Assess authentication mechanisms.
- Investigate access control.
- Examine input validation.
- Investigate common OWASP web vulnerability categories.
- Conduct controlled testing against Juice Shop.
- Assess relevant Cartiva application controls.

Expected outcomes:
- Web security assessment evidence.
- Documented findings.
- Relevant OWASP mapping.

## Stage 7 – Authentication and Security Control Implementation

**Objective:** Assess and improve application security controls.

Activities:
- Review authentication implementation.
- Examine password handling.
- Assess authorisation.
- Review role-based access control.
- Examine session management.
- Assess input validation.
- Review rate limiting.
- Evaluate secure error handling.
- Verify security improvements.

Expected outcomes:
- Documented control assessment.
- Improved application security where applicable.

## Stage 8 – Vulnerability Assessment

**Objective:** Identify, validate, prioritise and document technical weaknesses.

Activities:
- Identify potential vulnerabilities.
- Validate findings safely.
- Record affected assets.
- Assess likelihood and impact.
- Assign severity.
- Document evidence.
- Recommend remediation.
- Retest corrected issues.

Expected outcomes:
- Vulnerability register.
- Prioritised findings.
- Remediation recommendations.

## Stage 9 – Wazuh Monitoring and Detection Configuration

**Objective:** Develop centralised security monitoring.

Activities:
- Verify Wazuh server health.
- Verify Ubuntu agent connectivity.
- Configure File Integrity Monitoring.
- Monitor authentication events.
- Monitor NGINX logs.
- Configure application log monitoring.
- Review system security events.
- Examine vulnerability detection capabilities.
- Develop appropriate custom detection rules.
- Validate monitoring functionality.

Expected outcomes:
- Functional monitoring environment.
- Documented detection configuration.
- Security monitoring evidence.

## Stage 10 – Controlled Security and Threat Simulation

**Objective:** Generate controlled security events for detection and investigation.

Activities:
- Simulate selected authentication failures.
- Generate controlled network discovery activity.
- Introduce selected test file modifications.
- Simulate approved application security scenarios.
- Introduce carefully controlled configuration weaknesses.
- Capture relevant logs and events.
- Restore the intended secure configuration.

Expected outcomes:
- Documented test scenarios.
- Generated security events.
- Detection validation evidence.

## Stage 11 – Security Event Investigation

**Objective:** Investigate security events detected by Wazuh.

Activities:
- Examine generated alerts.
- Analyse relevant logs.
- Identify affected systems and files.
- Establish event timelines.
- Investigate the cause.
- Assess potential impact.
- Document investigation conclusions.
- Recommend containment and remediation.

Expected outcomes:
- Security investigation records.
- Alert analysis.
- Evidence-based conclusions.

## Stage 12 – MITRE ATT&CK Mapping

**Objective:** Classify relevant observed adversary behaviours.

Activities:
- Identify observed behaviours.
- Research relevant ATT&CK tactics and techniques.
- Map supported activities.
- Record detection opportunities.
- Document evidence supporting each mapping.

Expected outcomes:
- MITRE ATT&CK mapping register.
- Detection and investigation references.

Only techniques supported by actual observations will be claimed as demonstrated.

## Stage 13 – Remediation and Verification

**Objective:** Verify that identified weaknesses have been addressed.

Activities:
- Prioritise findings.
- Select remediation actions.
- Implement approved corrections.
- Retest affected configurations.
- Verify monitoring and detection.
- Update findings and risk records.

Expected outcomes:
- Remediation tracking.
- Updated findings.
- Verification evidence.

## Stage 14 – GRC Workbook Development

**Objective:** Translate technical assessment results into structured GRC documentation.

Workbook components:

1. Asset Inventory.
2. Risk Assessment Register.
3. Vulnerability Register.
4. Security Findings Register.
5. Control Assessment.
6. Evidence Register.
7. Risk Treatment Plan.
8. PCI DSS Mapping.
9. ISO/IEC 27001 Annex A Mapping.
10. MITRE ATT&CK Mapping.
11. Remediation Tracking.

Expected outcomes:
- Structured Excel GRC workbook.
- Traceable relationships between assets, risks, controls and evidence.

## Stage 15 – PCI DSS Assessment

**Objective:** Evaluate relevant security practices against PCI DSS v4.0.1.

Activities:
- Identify relevant requirements.
- Assess applicable technical controls.
- Map findings to requirements.
- Identify gaps.
- Document evidence.
- Recommend improvements.

The exercise will be limited to relevant simulated requirements. It will not constitute a formal PCI DSS assessment or QSA validation.

## Stage 16 – ISO/IEC 27001:2022 Assessment

**Objective:** Map relevant findings to the ISO/IEC 27001:2022 framework.

Activities:
- Identify relevant Annex A controls.
- Map technical findings.
- Assess control implementation evidence.
- Identify gaps.
- Document recommendations.
- Maintain traceability between findings and controls.

Expected outcomes:
- ISO 27001 control mapping.
- Documented assessment observations.

This is an educational control assessment, not an ISO certification audit.

## Stage 17 – Final Technical and GRC Report
**Objective:** Produce a comprehensive record of the project.

- Executive Summary.
- Project Scope and Objectives.
- Lab Architecture.
- Tools and Technologies.
- Server Security Assessment.
- Network Security Assessment.
- Vulnerability Assessment.
- Wazuh Monitoring and Detection.
- Security Event Investigations.
- MITRE ATT&CK Mapping.
- Risk Assessment.
- PCI DSS Assessment.
- ISO/IEC 27001:2022 Mapping.
- Limitations.
- Conclusion.
- Technical Evidence and Appendices.

Expected outcome:
- Final PDF assessment report.

## Stage 18 – GitHub Portfolio Completion

**Objective:** Present the completed project professionally.

Activities:
- Organise project documentation.
- Upload sanitised evidence.
- Update README.md.
- Maintain PROJECT_LOG.md.
- Include relevant configuration examples.
- Include assessment registers.
- Publish the final report.
- Review repository structure and commit history.
Expected outcome:
- Complete GitHub cybersecurity and GRC portfolio.

---

# 3. Activity Numbering

Activities will use the format:

`ACT-001`, `ACT-002`, `ACT-003` and so on.

Numbering will be sequential and unique within this project.

Each activity should include:
- Activity ID.
- Date.
- Objective.
- Commands or tools used.
- Results and observations.
- Evidence.
- Security implications.
- Status.
- Next activity.

---

# 4. Project Rules

1. Perform testing only within the authorised virtual lab.
2. Preserve the existing working infrastructure.
3. Take snapshots before significant security changes.
4. Do not introduce multiple weaknesses simultaneously.
5. Record baseline and post-remediation configurations.
6. Do not claim detection without supporting evidence.
7. Do not claim formal certification or audit completion.
8. Never upload credentials, private keys or sensitive information.
9. Record actual results rather than anticipated results.
10. Update project documentation throughout the work.

---

**Project execution principle:**

Assess → Investigate → Identify → Document → Remediate → Verify → Map to Frameworks.
- Remediation and Recommendations.
- Web Application Security Assessment.
Report sections:


