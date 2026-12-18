# Cartiva Digital Commerce – Project Activity Log

This document records practical activities performed throughout the Cartiva cybersecurity and GRC assessment project.

Only activities that have actually been performed will be recorded as completed.

---

## ACT-001 – Initial Project Establishment

**Date:** 18 December 2026

**Category:** Project Management and Documentation

**Objective:**

Establish a dedicated GitHub repository and documentation structure for the Cartiva cybersecurity and GRC assessment project.

**Activities:**
- Created a separate GitHub repository.
- Created the local project directory.
- Initialised the local Git repository.
- Created the initial documentation files.

**Files established:**
- README.md
- PROJECT_PLAN.md
- PROJECT_LOG.md
- .gitignore

**Status:** In Progress – Documentation preparation and initial commit pending.

---

## ACT-002 – Initial Ubuntu Network Service Enumeration

**Date:** 18 December 2026

**Category:** Server Security Assessment

**Objective:**

Identify network services listening on the Cartiva Ubuntu server.

**Command executed:**

```bash
sudo ss -tulpen
```

**Observations:**

- SSH was listening on TCP port 22 on all IPv4 and IPv6 interfaces.
- NGINX was listening on TCP ports 80 and 443.
- Node.js port 3000 was not listening because the application had been manually stopped.
- systemd-resolved was listening on localhost port 53.
- systemd-networkd was using UDP port 68 on the NAT interface.

**Initial security considerations:**

- Review SSH network exposure.
- Examine firewall restrictions.
- Confirm that NGINX exposure matches the intended network architecture.
- Ensure the Node.js application remains restricted to localhost when running.

**Assessment limitation:**
Listening services alone do not establish whether a service is externally accessible or vulnerable. Firewall and network connectivity assessments are required.

**Status:** Initial enumeration completed.
---

# Upcoming Activities


- Firewall security assessment.
- SSH configuration review.
- Node.js service configuration.
- Ubuntu server hardening.

Further entries will be added as the project progresses.- OWASP Juice Shop deployment.
- NGINX security assessment.
The following activities are planned but have not yet been completed:


