### Telnet vs. SSH: Network Traffic Analysis

**Course:** Cisco CCNA Security 2026AU-CYBR-2102-C535  
**Semester:** Autumn 2026 Knowledge
**Knowledge Area:** Network Security  
**Crosscutting Concepts:** Confidentiality, Adversarial Thinking  
**Skills Demonstrated:** Wireshark packet capture and filtering; identifying protocol traffic; comparing plaintext and encrypted communications; interpreting packet-capture evidence; documenting a security investigation.

#### Overview
This artifact investigates how network traffic analysis reveals the confidentiality differences between Telnet and SSH. It demonstrates that Telnet exposes transmitted information in readable plaintext, while SSH encrypts its traffic and protects the contents of the communication from being read directly in a packet capture.

#### What I Did
I conducted the investigation in the Cisco NetAcad-provided VirtualBox environment. The network traffic was isolated to the virtual machine, and I used Wireshark while connecting to the same machine on which the capture was running.

The documented workflow was:
1. Start a Wireshark packet capture.
2. Connect to the device using the protocol being tested.
3. Capture the protocol traffic.
4. Apply display filters to the packet capture.
5. Examine and document the results.

I compared the two protocols:
- **Telnet:** The source document identifies TCP port 23 as its default port and describes its traffic as unencrypted plaintext. In the capture, Telnet packets were visible and their contents could be inspected.
- **SSH:** The source document identifies TCP port 22 as its default port and describes SSH as encrypted. In the observed capture, the communication contents were not readable. The report also notes that the observed SSH traffic did not use the default ports, so identifying it from the port alone was not possible in this test.

#### Evidence
The screenshots below are extracted from page 2 of the original PDF.

**Telnet traffic:** The Wireshark capture shows Telnet packets and readable protocol data, illustrating the exposure of unencrypted traffic.

![Wireshark capture of Telnet traffic](https://github.com/Astronomical-2112/SOC-Analyst-Casebook/blob/main/telnet-traffic.png)

**SSH traffic:** The Wireshark capture shows encrypted traffic whose contents are not readable in the same way as the Telnet traffic.

![Wireshark capture of SSH traffic](https://github.com/Astronomical-2112/SOC-Analyst-Casebook/blob/main/ssh-traffic.png)

#### AI Use & Verification
AI was used to help formulate the investigation question and convert the original PDF artifact into Markdown. The observations in this write-up were checked against the descriptions and Wireshark screenshots included in the original artifact. The source PDF does not identify a separate external reference used for verification.

#### What I Learned
The main lesson from this investigation was to avoid using Telnet when a secure alternative such as SSH is available. SSH provides the remote-access functionality discussed in the artifact while encrypting the communication. The packet captures made the confidentiality difference visible: Telnet data could be read, while SSH's transmitted contents could not be read directly from the capture.

I also learned that encryption creates a monitoring challenge. Although encryption protects legitimate communications, it can also make it harder for defenders to inspect traffic contents and recognize malicious remote access.

#### Cybersecurity Connection
Telnet's plaintext transmission can expose sensitive information to anyone able to observe the network traffic. SSH's encryption helps protect the confidentiality of transmitted information. At the same time, defenders cannot rely only on reading packet contents to identify activity carried over encrypted connections. They may need to use other available network and host context to investigate potentially malicious remote access. The artifact also illustrates why port numbers alone are not always sufficient to identify a protocol, as the observed SSH traffic did not use the default port in this test.

#### Professional Connection
Network and security professionals use packet-analysis tools such as Wireshark to investigate communications, validate secure configurations, and identify potentially exposed information. This work is relevant to roles such as security analyst, network administrator, network engineer, and incident responder. The investigation highlights two practical responsibilities: prefer encrypted management protocols and account for encrypted traffic when monitoring networks.
