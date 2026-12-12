# Incident Triage Playbook

**Course:** Cisco CCNA Security 2026AU-CYBR-2102-C535  
**Semester:** Autumn 2026 
**Knowledge Area:** Incident Response — Incident Triage  
**Crosscutting Concepts:** Risk, Adversarial Thinking, Systems Thinking, Confidentiality, Availability  
**Skills Demonstrated:** Incident intake and validation; evidence review; risk assessment; response decision-making; escalation; incident documentation and handoff; workflow design.

#### Overview

This artifact is an incident triage playbook that outlines how to receive and validate a potential security incident, assess its risk, determine an appropriate response, and hand off the findings. It matters because a consistent triage process helps analysts make informed decisions about potential threats and route incidents to the appropriate response personnel.

#### What I Did

I developed a five-step incident triage process:

1. **Receive:** The analyst receives an incident report and reviews its details.
2. **Validate:** The analyst reviews the reported activity and available evidence, recording the findings.
3. **Assess Risk:** The analyst evaluates the reviewed findings and determines the likelihood of risk.
4. **Determine Response:** The Incident Response Lead decides whether to investigate, escalate, or close the incident.
5. **Handoff:** The Incident Response Lead documents the findings and completes the handoff.

I also created a decision table defining the conditions and approval requirements for each outcome:

| Decision | Conditions | Approval requirements |
|---|---|---|
| Investigate | Evidence suggests a threat may be present, but there is not enough evidence to escalate. | No external approval is required; the analyst can proceed. |
| Escalate | Evidence supports significant compromise of systems or sensitive data, or an ongoing active threat. | Approval from an Incident Response Lead. |
| Close | Evidence does not support the presence of a threat. | Approval from the analyst’s supervisor. |

To support consistent documentation, I included a handoff template with fields for the incident ID, date and time, source, incident description, affected systems, steps taken, evidence, and recommended next step.

The playbook also includes an invented training example involving an account reported by Microsoft Active Directory Domain Services as logging in from another country. In the example, the account is locked down first, then the user is contacted to determine whether there is another explanation, such as VPN use. Further investigation is recommended if compromise is confirmed.

#### Evidence

**Incident triage workflow diagram:** The diagram shows the five-step process, branches from the response decision into Investigate, Escalate, or Close, and then leads to the handoff stage.

![Incident triage workflow diagram](https://github.com/Astronomical-2112/SOC-Analyst-Casebook/blob/main/incident-triage-workflow.png)

**Example handoff record:**

| Field | Example value |
|---|---|
| Incident ID | INC-022001 |
| Date and Time | January 1st 2027 |
| Source | Microsoft Active Directory Domain Services |
| Incident Description | A user account was logged into from another country. |
| Affected Systems | A user account and potentially their device. |
| Steps Taken | The account was locked down. |
| Evidence | The report from Microsoft Active Directory Domain Services. |
| Recommended Next Step | Ask the account owner about the incident to check whether there is another explanation. |

#### AI Use & Verification

AI was used to help understand the assignment, convert the document from PDF to Markdown, and generate the workflow diagram based on the work in the assignment. For this conversion, the extracted content and the workflow diagram were checked against the original PDF.

#### What I Learned

I learned how incident triage works and why it is important in an organizational security context. Creating the playbook helped fill gaps in my understanding of organizational security and reinforced the importance of human judgment when evaluating incidents and choosing a response.

#### Cybersecurity Connection

Incident triage supports the early identification and handling of potential attacks. Reviewing evidence, assessing risk, and deciding whether to investigate or escalate help an organization respond to possible account compromise, system compromise, exposure of sensitive data, and continuing threats. The example demonstrates a containment-oriented first action—locking down a potentially compromised account—followed by validation with the account owner and further investigation when needed.

The playbook also recognizes that organizational policies take precedence: it is intended to supplement existing security policies, not replace them. If the playbook conflicts with an organization's policies, the organization's policies should be followed.

#### Professional Connection

Incident triage is relevant to security analysts and incident response personnel. Analysts receive reports, validate activity, review evidence, and assess risk. Incident Response Leads determine the response path and document the handoff, while an analyst’s supervisor provides approval when an incident is closed. These activities reflect practical responsibilities in security operations and incident response roles.
