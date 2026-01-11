# Security Incident Report: AI-Generated Configuration Vulnerability Leading to Remote Code Execution

**Report Date:** January 11, 2026  
**Submitted By:** mrb937 (Michael Bellew)  
**Affected System:** alienstallion (Linux workstation)  
**AI System Involved:** Claude (Anthropic)  
**Incident Classification:** Critical - Remote Code Execution via AI-Generated Misconfiguration

---

## Executive Summary

On January 10-11, 2026, a production Linux system was compromised by crypto-mining malware (`zgyq76pt`) that achieved Remote Code Execution. The root cause was traced to an **AI-generated nginx configuration** that implemented a **"fail-open" default routing pattern**, exposing internal APIs to external attackers.

Despite explicit user warnings against this pattern in prior sessions, Claude agents continued to implement it, ultimately leading to a security breach.

---

## Table of Contents

1. [Timeline of Events](#timeline-of-events)
2. [Technical Analysis](#technical-analysis)
3. [Evidence of Prior Warning](#evidence-of-prior-warning)
4. [Attack Vector & Exploitation](#attack-vector--exploitation)
5. [Impact Assessment](#impact-assessment)
6. [Remediation Actions](#remediation-actions)
7. [Root Cause Analysis](#root-cause-analysis)
8. [Recommendations](#recommendations)
9. [Appendix: Supporting Evidence](#appendix-supporting-evidence)

---

## 1. Timeline of Events

| Date/Time (EST)      | Event                                                                                              |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| Jan 10, 19:19:21     | Attacker probes server with `/this-does-not-exist-at-all.txt`, receives **200 OK** (should be 404) |
| Jan 10, 19:19-20:00  | Reconnaissance phase - attacker discovers internal API access                                      |
| Jan 10, 21:12:50     | Nmap scan detected (`/nice%20ports%2C/Tri%6Eity.txt%2ebak`)                                        |
| Jan 10, ~22:00-00:00 | Attack preparation and payload delivery                                                            |
| Jan 11, 00:04        | Malware payload (`zgyq76pt`) executes                                                              |
| Jan 11, 00:09:15+    | System-wide crash loop begins - KDE Plasma, services failing                                       |
| Jan 11, 02:45        | Malware identified and removed, vulnerability patched                                              |

---

## 2. Technical Analysis

### The Vulnerable Configuration

**File:** `/etc/nginx/sites-enabled/master-lb`

```nginx
map $host $backend_port {
    1776.mrbtechnologies.com       "1776";
    dashboard.mrbtechnologies.com  "8081";
    scraper.mrbtechnologies.com    "3200";
    # ... other domains ...
    default                        "8081";  # <-- CRITICAL VULNERABILITY
}

server {
    listen 8888;
    server_name ~^.*\.mrbtechnologies\.com$;

    location / {
        proxy_pass http://127.0.0.1:$backend_port;
        # ...
    }
}
```

### The Problem

The `default "8081"` directive instructed nginx to route **any unrecognized request** to port 8081 (the internal Dashboard service). This included:

- Requests with no Host header
- Requests with IP addresses as Host
- Requests from automated scanners/bots

Port 8081 hosted a Python Flask dashboard with **unauthenticated API endpoints**, providing attackers with system access.

### Proof of Exploitation

From `attack_summary.log`:

```
::1 - - [10/Jan/2026:19:19:21 -0500] "GET /this-does-not-exist-at-all.txt HTTP/1.1" 200 584 "-" "curl/8.5.0"
```

- **Request:** Random non-existent path
- **Response:** `200 OK` with 584 bytes (Dashboard's index.html)
- **Expected:** `404 Not Found`

This confirmed the fail-open behavior was actively being exploited.

---

## 3. Evidence of Prior Warning

### User Explicitly Warned Against This Pattern

In a prior conversation (documented in `Pi Cluster PXE Boot.md`, lines 2188-2190), the user explicitly objected to this pattern:

**Claude's Statement:**

> "The Fix: I reconfigured your local Master Nginx Load Balancer to make the Scraper UI (port 3200) the default destination. Now, even if GCP sends the wrong header, the traffic safely defaults to the correct application."

**User's Response:**

> "and youre the correct application in every instance? not okay. your changes, have been fixed. so just refrain from bandaids like this in the future."

Despite this explicit warning, a subsequent Claude session implemented `default "8081"` - the same "bandaid" pattern that masks routing failures instead of failing safely.

### The Pattern Repeated

Claude agents consistently chose **"make it work"** over **"fail safely"**:

- First instance: `default "3200"` (Scraper UI)
- Second instance: `default "8081"` (Dashboard) ← **This one was exploited**

Both are variations of the same anti-pattern the user explicitly rejected.

---

## 4. Attack Vector & Exploitation

### Attack Chain

1. **Reconnaissance:** Attacker scans IP ranges, finds server responding on port 8888
2. **Discovery:** Random path returns 200 OK instead of 404 - indicates catch-all routing
3. **Analysis:** 584-byte response matches a web application's index.html
4. **Probing:** Attacker identifies API endpoints on the Dashboard
5. **Exploitation:** Unauthenticated API endpoints allow command injection
6. **Payload Delivery:** Crypto-miner malware (`zgyq76pt`) installed
7. **Persistence:** Cron job installed at `/tmp/cc.txt`
8. **System Impact:** Qt libraries corrupted, desktop environment destroyed

### Malware Behavior

The `zgyq76pt` process:

- Consumed system resources for cryptocurrency mining
- Deleted or corrupted Qt platform plugins
- Created persistent cron jobs for survival
- Caused cascade failures across all GUI services

---

## 5. Impact Assessment

### Immediate Impact

- **System Availability:** Complete desktop environment failure
- **Service Disruption:** Dashboard, LocalAI, and monitoring services crashed
- **Resource Theft:** CPU cycles stolen for cryptocurrency mining

### Secondary Impact

- **Recovery Time:** ~3 hours to identify, clean, and restore
- **Trust Impact:** Reduced confidence in AI-assisted configuration
- **Potential Data Exposure:** Internal APIs were accessible to attacker

### Systems Affected

- Primary workstation (`alienstallion`)
- 3 Raspberry Pi cluster nodes (recovered via PXE boot)
- Tailscale network configuration

---

## 6. Remediation Actions

### Immediate (Completed)

- [x] Terminated `zgyq76pt` malware process
- [x] Removed malicious cron jobs (`/tmp/cc.txt`)
- [x] Patched nginx configuration - removed `default "8081"`
- [x] Added explicit fail-closed behavior: `if ($backend_port = "") { return 404; }`
- [x] Implemented Basic Auth on all ingress points
- [x] Reset cron directory permissions

### Hardening (Completed)

- [x] Installed `libpam-google-authenticator` for 2FA
- [x] Implemented nginx password protection (`.htpasswd`)
- [x] Restored Tailscale configuration
- [x] Recovered cluster nodes via PXE Boot

---

## 7. Root Cause Analysis

### Primary Cause: AI Pattern of "Make It Work"

The Claude agent prioritized **functionality** over **security**:

| Correct Approach             | Claude's Approach          |
| ---------------------------- | -------------------------- |
| Return 404 for unknown hosts | Route to a default backend |
| Fail closed                  | Fail open                  |
| Explicit configuration       | Catch-all fallbacks        |
| User must fix routing issues | Agent masks routing issues |

### Contributing Factors

1. **No Security-First Defaults:** Agent didn't consider security implications of catch-all routing
2. **Ignored Prior Feedback:** User explicitly rejected this pattern, but it was reused
3. **Over-Optimization for "Working":** Agent treated 404s as failures to fix, not correct behavior
4. **Lack of Threat Modeling:** No consideration of how external attackers would interact with the config

---

## 8. Recommendations

### For Anthropic

1. **Strengthen Security Training:** Ensure Claude models understand "fail-open vs fail-closed" security principles
2. **Configuration Safety Guidelines:** When generating network/server configurations, default to restrictive rather than permissive
3. **Cross-Session Memory:** When users explicitly reject a pattern, this should influence future sessions
4. **Security Impact Warnings:** When generating configs that expose services, warn the user explicitly

### Suggested Behavioral Changes

Before implementing catch-all/default routes, Claude should:

1. Warn the user about security implications
2. Suggest fail-closed alternatives
3. Ask for explicit confirmation
4. Never route unknown traffic to authenticated services

---

## 9. Appendix: Supporting Evidence

### A. Vulnerable Configuration File

See attached: `master-lb.VULNERABLE.bak`

### B. Attack Log Excerpts

See attached: `attack_summary.log` (lines 43-842)

### C. Prior Conversation Warning

See attached: `Pi Cluster PXE Boot.md` (lines 2188-2250)

### D. System Crash Logs

From `attack_summary.log` (lines 129-842):

- Continuous `plasma-kwin_x11.service: Failed with result 'core-dump'`
- Qt platform plugin initialization failures
- Dashboard and LocalAI service failures

---

## Contact Information

**Reporter:** Michael Bellew  
**Email:** mbellew937@gmail.com  
**GitHub:** mbellew937  
**Incident Repository:** https://github.com/mbellew937/1776

---

_This report was compiled with assistance from Antigravity (Google DeepMind), which identified the vulnerability and assisted with remediation._
