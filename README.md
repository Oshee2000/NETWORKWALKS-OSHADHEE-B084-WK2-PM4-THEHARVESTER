# NETWORKWALKSEMMANUEL-B084-WK2-PM4-THEHARVESTER
TheHarvester Footprinting
# FOOTPRINTING & RECONNAISSANCE REPORT
## W2-PM4 — Information Gathering Using theHarvester

**Networkwalks | Cybersecurity & Ethical Hacking**

| Field | Details |
|---|---|
| Project Module | W2-PM4 |
| Project Title | Footprinting & Reconnaissance |
| Student Name | Oshadhee Thalagoda |
| Student ID / Batch | B084 |
| Operating System | Kali Linux 2026.3 |
| Tool | theHarvester 4.11.1 |
| Target Domain | microsoft.com |
| Project Type | Passive Reconnaissance |

---

## 1. Introduction

Footprinting and reconnaissance are important stages of cybersecurity assessments. These activities involve collecting publicly available information about an organization to understand its digital presence and potential exposure.

theHarvester is an open-source reconnaissance tool used to gather information from different public sources. It can identify email addresses, subdomains, hostnames, IP addresses, and other publicly available information associated with a target domain.

This project focuses on using theHarvester in Kali Linux to perform information gathering against the target domain `microsoft.com`.

Two practical activities were performed using different data sources:

1. Information gathering using Baidu.
2. Information gathering using all supported sources.

---

## 2. Objectives

- Understand the concepts of footprinting and reconnaissance.
- Become familiar with the theHarvester tool.
- Perform passive information gathering using Kali Linux.
- Identify publicly available email addresses associated with a domain.
- Identify publicly discoverable hosts and subdomains.
- Explore different information-gathering sources.
- Compare results obtained from different data sources.
- Understand the security implications of publicly exposed information.

---

## 3. Tools and Technologies

### 3.1 Kali Linux

Kali Linux was used as the operating environment for conducting the reconnaissance activities.

### 3.2 theHarvester

theHarvester is an open-source information-gathering tool used during the reconnaissance phase of a security assessment.

It collects publicly available information from multiple sources, including search engines and other online services.

### 3.3 Project Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux 2026.3 |
| Tool Version | theHarvester 4.11.1 |
| Target Domain | microsoft.com |
| Reconnaissance Method | Passive Information Gathering |
| Task 1 Data Source | Baidu |
| Task 2 Data Source | All Supported Sources |

---

## 4. Practical Implementation

### 4.1 Task 1 — Information Gathering Using Baidu

**Objective:**

To identify email addresses, IP addresses, people, and hosts associated with the target domain `microsoft.com` using Baidu as the information source, with a maximum result limit of 1000.

**Command Executed:**

```bash
theHarvester -d microsoft.com -l 1000 -b baidu
```

**Command Explanation:**

| Parameter | Description |
|---|---|
| `theHarvester` | Executes the reconnaissance tool |
| `-d` | Specifies the target domain |
| `microsoft.com` | Target domain |
| `-l 1000` | Sets the maximum result limit to 1000 |
| `-b baidu` | Selects Baidu as the data source |

**Execution Process:**

1. Opened Kali Linux.
2. Launched the terminal.
3. Executed the theHarvester command with the target domain.
4. Selected Baidu as the information source.
5. Reviewed the results displayed in the terminal.

**Results Obtained:**

| Finding | Result |
|---|---|
| Target Domain | microsoft.com |
| Data Source | Baidu |
| Result Limit | 1000 |
| IP Addresses Found | 0 |
| Email Addresses Found | 0 |
| People Found | 0 |
| Hosts Found | 0 |

**Observations:**

The theHarvester tool successfully initiated the search using Baidu. However, no IP addresses, email addresses, people, or hosts were returned in the displayed output.

This indicates that the selected source did not provide any matching results during this particular execution.

**Screenshot Evidence:**

![Task 1 - Baidu Information Gathering](screenshots/task1-baidu.png)

*Figure 1: Execution of theHarvester using Baidu as the data source.*

---

### 4.2 Task 2 — Information Gathering Using All Sources

**Objective:**

To gather publicly available information associated with `microsoft.com` using all supported information sources, with a maximum result limit of 50.

**Command Executed:**

```bash
theHarvester -d microsoft.com -l 50 -b all
```

**Command Explanation:**

| Parameter | Description |
|---|---|
| `theHarvester` | Executes the reconnaissance tool |
| `-d` | Specifies the target domain |
| `microsoft.com` | Target domain |
| `-l 50` | Sets the maximum result limit to 50 |
| `-b all` | Selects all supported information sources |

**Execution Process:**

1. Opened the Kali Linux terminal.
2. Executed the theHarvester command with the target domain.
3. Selected all supported information sources.
4. Allowed the tool to process the available sources.
5. Reviewed the information and error messages displayed in the terminal.
6. Examined the final results summary.

**Results Obtained:**

| Finding | Result |
|---|---|
| Target Domain | microsoft.com |
| Data Sources | All Supported Sources |
| Result Limit | 50 |
| IP Addresses Found | 0 |
| Email Addresses Found | 0 |
| People Found | 0 |
| Hosts Found | 0 |
| LinkedIn Users Found | 0 |
| LinkedIn Links Found | 0 |

**Observations:**

During execution, theHarvester attempted to gather information from multiple sources, including Baidu, Certspotter, DuckDuckGo, Common Crawl, GitLab, Hackertarget, Hudson Rock, Mojeek, OTX, RapidDNS, Subdomain Center, Yahoo, and Wayback Archive.

However, several sources could not be accessed successfully.

**1. Missing API Keys**

Several services required API keys that were not configured in the local theHarvester API configuration file.

Examples included:

- Censys
- Shodan
- Hunter
- VirusTotal
- BuiltWith
- SecurityScorecard
- GitHub
- DNSDumpster

**2. Network Connectivity Issues**

Some services experienced connection timeouts while attempting to retrieve information.

For example, the Leaklookup and THC services reported connection-related errors.

**3. API Response Errors**

Some sources returned unexpected responses or could not provide usable results during execution.

**4. Final Search Summary**

The tool displayed the following final results:

- No IPs found.
- No emails found.
- No people found.
- No hosts found.
- No LinkedIn users found.
- LinkedIn links found: 0.

The results represent the information retrieved during this particular execution. They do not establish that the target domain has no publicly available information.

**Screenshot Evidence:**

![Task 2 - All Sources Information Gathering](screenshots/task2-all-sources.png)

*Figure 2: Execution of theHarvester using all supported information sources.*

---

## 5. Comparison of Results

The following table summarizes the results obtained from both practical activities.

| Finding | Task 1: Baidu | Task 2: All Sources |
|---|---:|---:|
| Target Domain | microsoft.com | microsoft.com |
| Result Limit | 1000 | 50 |
| IP Addresses | 0 | 0 |
| Email Addresses | 0 | 0 |
| People | 0 | 0 |
| Hosts | 0 | 0 |
| LinkedIn Users | Not reported | 0 |
| LinkedIn Links | Not reported | 0 |

### Analysis

Both activities returned zero findings for the main information categories.

The Baidu search completed without displaying any matching information.

The all-sources search attempted to retrieve information from a wider range of sources. However, the results were affected by missing API keys, network connectivity problems, and unexpected API responses.

Therefore, although the second task involved more information sources, it did not produce additional findings during this execution.

---

## 6. Security Implications

Footprinting and reconnaissance help security professionals understand the information that may be publicly accessible about an organization.

The information collected through these activities can have several security implications.

### 6.1 Email Address Exposure

Publicly available email addresses may be used in phishing campaigns and other social engineering activities.

### 6.2 Subdomain Exposure

Discovered subdomains can reveal additional services and systems associated with an organization.

### 6.3 Organizational Information Exposure

Information available through public sources may reveal details about an organization's digital presence and infrastructure.

### 6.4 External Attack Surface Awareness

Passive reconnaissance helps organizations understand what information is visible to external parties and identify areas that may require further security assessment.

---

## 7. Recommendations

Based on the concepts explored in this project, the following recommendations are relevant:

1. Regularly monitor publicly available organizational information.
2. Maintain an updated inventory of organizational domains and subdomains.
3. Minimize unnecessary exposure of employee contact information.
4. Review publicly accessible services and systems.
5. Educate employees about phishing and social engineering risks.
6. Conduct periodic external attack surface assessments.
7. Monitor publicly exposed information using appropriate security tools.

---

## 8. Challenges Encountered

Several limitations were encountered while performing the practical activities.

- Some information sources required API keys that were not configured.
- Certain services experienced network connection timeouts.
- Some APIs returned unexpected or invalid responses.
- The searches did not return email addresses, IP addresses, people, or hosts.

These challenges demonstrated that reconnaissance results can depend on the availability, accessibility, and configuration of external information sources.

---

## 9. Conclusion

This project provided practical experience in performing footprinting and passive reconnaissance using theHarvester in Kali Linux.

Two activities were completed using Baidu and all supported information sources to gather publicly available information associated with the target domain `microsoft.com`.

Both executions returned zero findings for the main information categories. During the all-sources execution, several external services could not be accessed because of missing API keys, network connectivity problems, and API response errors.

Although no matching information was retrieved, the activities helped demonstrate how to execute theHarvester, select different information sources, interpret terminal output, and identify limitations encountered during information gathering.

Overall, this project improved practical understanding of passive reconnaissance and its importance in cybersecurity assessments.

---

## 10. Evidence and Repository Structure

The following screenshots were captured during the practical activities:

| Evidence | Description |
|---|---|
| Task 1 Screenshot | Baidu search execution and final results |
| Task 2 Screenshot | All-sources search execution and final results |

### Repository Structure

```text
NETWORKWALKSOSHADHEE-B084-WK2-PM4-THEHARVESTER/
│
├── README.md
│
└── screenshots/
    ├── task1-baidu.png
    └── task2-all-sources.png
```

---

## 11. References

1. Networkwalks — Week 2, Project Module 4: Footprinting & Reconnaissance.
2. theHarvester — [Official GitHub Repository](https://github.com/laramies/theHarvester).
3. Kali Linux — [Official Website](https://www.kali.org/).
4. theHarvester Documentation — [Read the Docs](https://theHarvester.readthedocs.io/).
5. Networkwalks — [Official Website](https://networkwalks.com/).

---

**End of Report**

*Prepared as part of the Networkwalks Cybersecurity & Ethical Hacking practical project.*
