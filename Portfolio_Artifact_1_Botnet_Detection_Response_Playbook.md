# Botnet Detection and Response Procedure

**Course:** [Course ID — Course Name]  
**Semester:** [Semester]  
**Knowledge Area:** Incident Response and Network Security  
**Crosscutting Concepts:** Availability, Risk, Adversarial Thinking, Systems Thinking  
**Skills Demonstrated:** Network traffic monitoring, firewall configuration, security log analysis, packet capture analysis, identifying suspicious devices, malware investigation, incident containment, malware removal, recovery, and incident documentation.

#### Overview

This artifact presents an ordered procedure for locating and responding to devices compromised by a botnet. It explains how network security preparation, traffic monitoring, device investigation, malware removal, and follow-up monitoring can help an organization respond to a botnet infection.

#### What I Did

I read documentation from IBM and Microsoft about handling botnets and ways to limit their spread. I combined that information with what I had learned in class to create an ordered procedure and an invented example scenario.

The procedure is organized into four stages:

1. **Preparation:** Properly configure the network firewall and network-management software. Use web-content filtering to limit the websites that endpoint devices can access.
2. **Detection & Containment:** Monitor network traffic for suspicious behavior, including unusual website and IP-address communications. Examine devices that repeatedly make suspicious connections and remove them from the network so they can be investigated for malware.
3. **Eradication & Recovery:** Remove malware from known infected devices and record which devices were infected.
4. **Review:** Document findings and continue monitoring the network for signs of the botnet returning within the next 24 hours.

The invented scenario describes multiple devices repeatedly attempting to contact `cisco.com`, communicating with other IP addresses, and exchanging encrypted TCP packets. It describes recording the devices' MAC and IPv4 addresses to identify and remove them from the network. The devices are then examined for malware; taking a hash of one program reveals that it is a known botnet. The malware is removed, and the devices are gradually returned to the network while monitoring continues for 24 hours.

#### Evidence

The source comparison in the original artifact identifies three information sources and their limitations:

| Source type | Useful information | Limitation |
|---|---|---|
| Windows Security logs (endpoint) | Provides information about the local device. | Only provides information about the device being examined; more work is needed to see the bigger picture. |
| Microsoft Active Directory Domain Services (Authentication) | Provides a system for managing authentication for Microsoft devices and managing user privileges. | The user-management systems only really work for users on Windows devices. |
| Packet captures (network) | Provide a record of incoming and outgoing network traffic, including packet copies and associated metadata. | Encrypted packets cannot be meaningfully examined; the record shows that packets were exchanged and which protocol was used. |

The diagram on page 3 presents a seven-step workflow:

1. **Configure Network Security** — Configure firewalls and network-management software, and enable web-content filtering to restrict access to suspicious websites.
2. **Monitor Network Traffic** — Look for unusual network behavior, unfamiliar IP addresses, suspicious websites, and unexpected external connections.
3. **Identify Suspicious Devices** — Investigate devices that repeatedly communicate with suspicious destinations, using security tools and threat intelligence to examine indicators of compromise.
4. **Isolate and Examine Devices** — Temporarily isolate suspected devices and investigate them for malware. The diagram notes that AI-assisted security tools may help analyze indicators and reports.
5. **Remove Confirmed Infections** — Remove detected malware, address vulnerabilities, and record which devices were confirmed infected.
6. **Document Findings** — Record affected devices, suspicious activity, investigation results, and remediation actions.
7. **Continue Network Monitoring** — Monitor the network for at least 24 hours for recurring suspicious activity or signs of reinfection.

(https://github.com/Astronomical-2112/SOC-Analyst-Casebook/blob/main/botnet-response-diagram.png)

#### AI Use & Verification

I used AI to point me toward documentation about botnet response and to help generate the diagram. I read the IBM and Microsoft pages to review and verify the information before using it in the artifact.

The original PDF does not identify specific corrections made to AI output or provide the exact titles and URLs of the referenced IBM and Microsoft pages, so those details are not added here.

#### What I Learned

I learned more about how to deal with a botnet and some of the tools used to detect and respond to botnet activity. The artifact helped me consider how Windows Security logs, Active Directory, and packet captures can contribute to an investigation, as well as the limitations of each source.

I also learned the importance of recording which devices were infected and continuing to monitor the network after malware has been removed.

#### Cybersecurity Connection

The artifact connects to defensive cybersecurity because attackers frequently take advantage of botnets, including for DDoS attacks and scams. Botnets can threaten an organization, people on its network, and people outside of it.

The procedure focuses on defensive practices: configuring network protections, monitoring traffic, identifying suspicious communications, isolating potentially infected devices, removing malware, documenting the incident, and checking for signs that the botnet has returned.

#### Professional Connection

This work can be used to help identify and remove botnets from a network. The tasks described are relevant to security analysts, network security administrators, and incident response personnel, who may monitor network activity, investigate suspicious devices, respond to malware infections, and document their findings.
