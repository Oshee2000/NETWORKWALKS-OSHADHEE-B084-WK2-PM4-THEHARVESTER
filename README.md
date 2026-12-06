
# FOOTPRINTING & RECONNAISSANCE REPORT
## W2-PM4 – Information Gathering Using theHarvester

---

## 1. Project Overview

| Field | Details |
|---|---|
| Project Module | W2-PM4 |
| Project Title | Footprinting & Reconnaissance |
| Student Name | Oshadhee Thalagoda |
| Student ID | B084 |
| Operating System | Kali Linux 2026.3 |
| Tool | theHarvester 4.11.1 |
| Target Domain | microsoft.com |
| Assessment Type | Passive Reconnaissance |

---

## 2. Introduction

Footprinting and reconnaissance are important stages in cybersecurity assessments. They involve collecting publicly available information about a target organization to understand its digital presence and potential exposure.

theHarvester is an open-source reconnaissance tool used to gather information such as email addresses, hostnames, subdomains, IP addresses, and other publicly available information.

In this project, theHarvester was used in Kali Linux to perform passive information gathering against the target domain **microsoft.com**.

Two practical activities were conducted:

1. Information gathering using Baidu.
2. Information gathering using all supported sources.

---

## 3. Objectives

- Understand the fundamentals of footprinting and reconnaissance.
- Gain practical experience using theHarvester.
- Perform passive information gathering against a target domain.
- Identify publicly available email addresses, hosts, and IP addresses.
- Explore different information-gathering sources.
- Analyze and interpret reconnaissance results.
- Understand the limitations of external information sources.

---

## 4. Tools and Technologies

### 4.1 Kali Linux

Kali Linux 2026.3 was used as the operating environment.

### 4.2 theHarvester

theHarvester version 4.11.1 was used to collect publicly available information associated with the target domain.

<img width="1920" height="1080" alt="harvester" src="https://github.com/user-attachments/assets/823854a3-42e8-4eb8-b8be-c01bc4a89af7" />

### 4.3 Target Information

| Component | Details |
|---|---|
| Target Domain | microsoft.com |
| Operating System | Kali Linux 2026.3 |
| Tool Version | 4.11.1 |
| Reconnaissance Method | Passive Information Gathering |

---

## 5. Practical Implementation

### 5.1 Task 1 – Information Gathering Using Baidu

**Objective:**

To perform information gathering against microsoft.com using Baidu as the selected information source.

**Command Executed:**

`theHarvester -d microsoft.com -l 1000 -b baidu`

**Command Parameters:**

| Parameter | Description |
|---|---|
| `-d` | Specifies the target domain |
| `microsoft.com` | Target domain |
| `-l 1000` | Maximum result limit |
| `-b baidu` | Selects Baidu as the information source |

**Execution Process:**

1. Opened the Kali Linux terminal.
2. Executed the theHarvester command.
3. Specified microsoft.com as the target domain.
4. Selected Baidu as the information source.
5. Reviewed the results displayed in the terminal.

**Results Obtained:**

| Information Category | Result |
|---|---|
| IP Addresses | 0 |
| Email Addresses | 0 |
| People | 0 |
| Hosts | 0 |

**Observations:**

The tool successfully initiated the Baidu search. However, no matching IP addresses, email addresses, people, or hosts were returned during this execution.

**Screenshot Evidence:**

<img width="1920" height="1080" alt="baidu (2)" src="https://github.com/user-attachments/assets/b07ea338-6001-418b-921c-89cebe1bce97" />

*Figure 1: Execution of theHarvester using Baidu.*

---

### 5.2 Task 2 – Information Gathering Using All Supported Sources

**Objective:**

To perform a broader reconnaissance activity against microsoft.com using all supported information sources.

**Command Executed:**

`theHarvester -d microsoft.com -l 50 -b all`

**Command Parameters:**

| Parameter | Description |
|---|---|
| `-d` | Specifies the target domain |
| `microsoft.com` | Target domain |
| `-l 50` | Maximum result limit |
| `-b all` | Selects all supported information sources |

**Execution Process:**

1. Opened the Kali Linux terminal.
2. Executed the theHarvester command.
3. Specified microsoft.com as the target domain.
4. Selected all supported information sources.
5. Allowed the tool to process the available sources.
6. Reviewed the final results and errors reported during execution.

**Results Obtained:**

| Information Category | Result |
|---|---|
| IP Addresses | 0 |
| Email Addresses | 0 |
| People | 0 |
| Hosts | 0 |
| LinkedIn Users | 0 |
| LinkedIn Links | 0 |

**Information Sources Attempted:**

- Baidu
- Certspotter
- DuckDuckGo
- Common Crawl
- GitLab
- Hackertarget
- Hudson Rock
- Mojeek
- OTX
- RapidDNS
- Subdomain Center
- Yahoo
- Wayback Archive
- Shodan InternetDB

**Observations and Challenges:**

**1. Missing API Keys**

Multiple information sources required API keys that were not configured in the local API configuration file.

Examples included Censys, Shodan, Hunter, VirusTotal, BuiltWith, GitHub, DNSDumpster, and SecurityScorecard.

**2. Network Connectivity Issues**

Some services experienced connection timeouts while attempting to retrieve information.

**3. API Response Errors**

Some sources returned unexpected or invalid responses, preventing successful information retrieval.

**4. Final Results**

The tool completed its execution and displayed:

- No IPs found.
- No emails found.
- No people found.
- No hosts found.
- No LinkedIn users found.
- LinkedIn links found: 0.

These results represent this particular execution and do not establish that the target domain has no publicly available information.

**Screenshot Evidence:**

![Uploading all.png…]()

*Figure 2: Execution of theHarvester using all supported sources.*

---

## 6. Comparison of Results

| Information Category | Baidu | All Sources |
|---|---:|---:|
| IP Addresses | 0 | 0 |
| Email Addresses | 0 | 0 |
| People | 0 | 0 |
| Hosts | 0 | 0 |
| LinkedIn Users | Not reported | 0 |
| LinkedIn Links | Not reported | 0 |

**Analysis:**

Both reconnaissance activities returned zero findings for the main information categories.

The Baidu search did not return matching information. The all-sources search attempted to gather information from a wider range of sources, but several services could not be accessed successfully due to missing API keys, network connectivity issues, and API response errors.

---

## 7. Security Implications

Footprinting and reconnaissance help organizations understand the information they expose publicly.

### 7.1 Email Address Exposure

Publicly available email addresses may be used in phishing campaigns and social engineering activities.

### 7.2 Subdomain Exposure

Publicly discoverable subdomains can reveal additional services and systems associated with an organization.

### 7.3 Organizational Information Exposure

Public information may reveal details about an organization's digital presence and infrastructure.

### 7.4 External Attack Surface Awareness

Passive reconnaissance helps organizations understand what information is visible to external parties and identify areas requiring further security assessment.

---

## 8. Recommendations

1. Regularly monitor publicly available organizational information.
2. Maintain an updated inventory of organizational domains and subdomains.
3. Minimize unnecessary exposure of employee contact information.
4. Review publicly accessible services and systems.
5. Educate employees about phishing and social engineering risks.
6. Conduct periodic external attack surface assessments.
7. Monitor publicly exposed information using appropriate security tools.

---

## 9. Challenges Encountered

The following challenges were encountered:

- Some information sources required API keys that were not configured.
- Certain services experienced network connection timeouts.
- Some APIs returned unexpected or invalid responses.
- Neither activity returned matching email addresses, IP addresses, people, or hosts.

These challenges demonstrated that reconnaissance results depend on the availability, accessibility, and configuration of external information sources.

---

## 10. Conclusion

This project provided practical experience in performing footprinting and passive reconnaissance using theHarvester in Kali Linux.

Two reconnaissance activities were conducted against microsoft.com using Baidu and all supported information sources.

Both activities returned zero findings for the main information categories. During the all-sources activity, several external services could not be accessed successfully due to missing API keys, connectivity issues, and unexpected API responses.

Although no matching information was retrieved, the practical activities improved my understanding of how to use theHarvester, select different information sources, interpret reconnaissance results, and identify limitations during information gathering.

Overall, this project strengthened my practical knowledge of passive reconnaissance and its importance in cybersecurity assessments.

---

## 11. References

1. [theHarvester – Official GitHub Repository](https://github.com/laramies/theHarvester)
2. [Kali Linux – Official Website](https://www.kali.org/)
3. [theHarvester Documentation](https://theHarvester.readthedocs.io/)

---

**End of Report**

*Networkwalks | Cybersecurity & Ethical Hacking*
