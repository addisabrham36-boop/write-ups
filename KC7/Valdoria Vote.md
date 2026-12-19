# KC7:Valdoria Vote

## Valdoria Vote: Election Infrastructure Threat Investigation

**Investigation Type:** Cyber Threat Investigation / SOC Analysis\
**Organization:** Valdoria Board of Elections\
**Platform:** KC7\
**Incident Focus:** Election Infrastructure Targeting, Phishing, Credential Compromise, and Social Engineering

---

# 1\. Executive Summary

In this investigation, I analyzed security telemetry associated with the Valdoria Board of Elections to determine whether threat actors had compromised election infrastructure ahead of a critical election.

The investigation began with employee enumeration and identification of potentially vulnerable accounts. I then investigated a threat actor's publicly exposed IP address, identified malicious domains associated with the campaign, and traced phishing activity targeting election personnel.

The investigation revealed that the threat actors registered a fraudulent domain impersonating the Valdoria Board of Elections. They used this domain to capture the credentials of Anderson Snooper, a temporary election support staff lead. The compromised account was subsequently used to investigate internal resources, including an AI-powered election chatbot that could potentially provide information about voting machine access.

After failing to obtain the required information, the threat actors targeted Arrack Bobama, an Election Commissioner, through a vishing attack against the organization's helpdesk. The attackers successfully obtained a password reset and accessed Bobama's account, which they used to communicate with the voting machine vendor.

Despite these efforts, the investigation determined that the voting machines were not connected to the internet and required physical access. The threat actors were therefore unable to translate their network compromise into direct modifications of the votes.

The investigation concluded that the threat actors compromised employee accounts and attempted to gain access to election infrastructure, but there was no evidence that they successfully altered voting machine data.

---

# 2\. Investigation Details

## Section 1: Employee Enumeration and Initial Reconnaissance

### 2.1 Understanding the Employees Table

I began by examining the Employees table to understand the available employee information and identify relevant personnel within the Valdoria Board of Elections.

**KQL Query:**

```kql
Employees
| take 10
```

This query returned the first ten records from the Employees table, allowing me to familiarize myself with the available employee data.

I then examined the number of employees associated with each company domain.

**KQL Query:**

```kql
Employees
| summarize count() by company_domain
```

This query grouped employee records by their company domain and counted the employees associated with each domain.

### 2.2 Identifying the Deputy Commissioner

The investigation narrative indicated that the Deputy Commissioner was an important individual in the election organization.

**KQL Query:**

```kql
Employees
| where role == "Deputy Commissioner"
```

The query identified the following employee:

| Attribute | Value |
| --- | --- |
| Name | Hilary Binton |
| Role | Deputy Commissioner |
| IP Address | 10.10.0.30 |
| Email | [hilary_binton@valdoriavotes.gov](mailto:hilary_binton@valdoriavotes.gov) |
| Username | hibinton |
| Hostname | FDA2-DESKTOP |
| MFA Enabled | No |

Hilary Binton's account did not have multifactor authentication enabled, making it a potentially vulnerable account from an authentication security perspective.

### 2.3 Identifying Dora Thomas

I then searched for Dora Thomas to examine her employee information.

**KQL Query:**

```kql
Employees
| where name == "Dora Thomas"
```

The query returned the following information:

| Attribute | Value |
| --- | --- |
| Name | Dora Thomas |
| Role | Polling Station Supervisor |
| IP Address | 10.10.0.71 |
| Email | [dora_thomas@valdoriavotes.gov](mailto:dora_thomas@valdoriavotes.gov) |
| Username | dothomas |
| Hostname | AF3W-MACHINE |
| Hire Date | 2022-12-24 |
| MFA Enabled | No |
| User Agent | Mozilla/5.0 (Windows NT 10.0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.99 Safari/537.36 |

The account also did not have multifactor authentication enabled.

### 2.4 Identifying the Temporary Staff Supervisor

The investigation required identifying the supervisor responsible for temporary election support staff.

I searched for employee roles containing the word "Supervisor."

**KQL Query:**

```kql
Employees
| where role contains "Supervisor"
```

The investigation identified Barry Schmelly.

| Attribute | Value |
| --- | --- |
| Name | Barry Schmelly |
| Role | Temp Election Support Staff Supervisor |
| IP Address | 10.10.0.12 |
| Email | [barry_schmelly@valdoriavotes.gov](mailto:barry_schmelly@valdoriavotes.gov) |
| Username | baschmelly |
| Hostname | GCH3-DESKTOP |
| Hire Date | 2024-09-19 |
| MFA Enabled | No |
| User Agent | Mozilla/5.0 (Windows NT 6.3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/86.0.4240.78 Safari/537.36 |

Barry Schmelly's account also lacked multifactor authentication.

### 2.5 Investigating Barry Schmelly's Email Activity

I investigated how many emails Barry Schmelly had received.

**KQL Query:**

```kql
Email
| where recipient contains "barry_schmelly@valdoriavotes.gov"
| count
```

The result showed that Barry Schmelly had received 37 emails.

### 2.6 Investigating Process Activity on Barry's Machine

I examined the distinct process command lines executed on Barry Schmelly's machine.

**KQL Query:**

```kql
ProcessEvents
| where hostname == "GCH3-DESKTOP"
| distinct process_commandline
| count
```

The query returned 173 distinct process command lines.

This provided an initial overview of the process activity associated with Barry Schmelly's workstation.

### 2.7 Investigating Employees Named William

To avoid manually searching for every employee named William, I used a `let` statement to store their IP addresses.

**KQL Query:**

```kql
let wills_ips =
Employees
| where name has "william"
| distinct ip_addr;
OutboundNetworkEvents
| where src_ip in (wills_ips)
|distinct url 
|count
```

This query identified the distinct URLs accessed through outbound network events originating from employees whose names contained "William."

I then used another `let` statement to investigate their authentication activity.

**KQL Query:**

```kql
let w_user =
Employees
| where name has "william"
| distinct username;
AuthenticationEvents
| where username in (w_user)
| count
```

The result showed 183 authentication attempts associated with the accounts of employees whose names contained "William."

### 2.8 Examining Authentication Events

I reviewed the AuthenticationEvents table to understand its available records.

**KQL Query:**

```kql
AuthenticationEvents
| take 10
```

This query returned the first ten authentication event records.

---

# 3\. Section 2: Understanding the Data

This section focused on understanding the available KC7 tables and the structure of the data used throughout the investigation.

The investigation utilized several tables:

- Employees
- Email
- ProcessEvents
- OutboundNetworkEvents
- InboundNetworkEvents
- AuthenticationEvents
- PassiveDns
- AIPrompts

Understanding these tables was important because each provided a different perspective on employee activity, network communications, authentication events, DNS information, and AI chatbot interactions.

---

# 4\. Section 3: A Vote of No Confidence

## 4.1 Identifying the Threat Actor's IP Address

The investigation narrative revealed that an unknown hacking group claimed to have compromised Valdoria's voting machines. The threat actor inadvertently exposed an IP address in their public poster.

The identified IP address was:

**Threat Actor IP:** `55.49.227.170`

I searched the InboundNetworkEvents table for activity originating from this IP address.

**KQL Query:**

```kql
InboundNetworkEvents
| where src_ip == "55.49.227.170"
```

The query returned no traffic evidence from the identified IP address.

Although no direct inbound traffic was identified, I continued the investigation by examining passive DNS records associated with the IP address.

## 4.2 Investigating the Threat Actor's Domains

I queried the PassiveDns table to identify domains associated with the threat actor's IP address.

**KQL Query:**

```kql
PassiveDns
| where ip == "55.49.227.170"
```

The investigation identified two associated domains:

- `valdoriavotesgov.com`
- `shadow-hackers-r.us`

The domain `valdoriavotesgov.com` appeared to impersonate the legitimate Valdoria Board of Elections domain.

I identified this domain as suspicious because it closely resembled the organization's legitimate domain while using a different domain structure.

## 4.3 Identifying Additional IP Addresses Associated with the Fake Domain

I investigated the fraudulent Valdoria domain to identify other IP addresses associated with it.

**KQL Query:**

```kql
PassiveDns
| where domain contains "valdoriavotesgov.com"
```

The domain was associated with three IP addresses:

- `55.49.227.170`
- `214.85.104.248`
- `157.100.244.104`

These IP addresses became important indicators for further investigation.

## 4.4 Investigating Inbound Activity from the Associated IP Addresses

I used a `let` statement to collect all IP addresses associated with the fraudulent domain and search for inbound network activity originating from them.

**KQL Query:**

```kql
let ips =
PassiveDns
| where domain contains "valdoriavotesgov.com"
| distinct ip;
InboundNetworkEvents
| where src_ip in (ips)
```

The query identified 26 inbound requests originating from the associated IP addresses.

The requests indicated that the threat actors were interested in several areas of the Valdoria Board of Elections, including:

- Newly hired employees.
- Election interference prevention measures.
- Voting machine access.
- The technical manual for the election machines.

These activities suggested that the threat actors were gathering information about the organization's personnel, security procedures, and voting infrastructure.

## 4.5 Investigating Outbound Traffic to the Fake Domain

I then searched for outbound network events involving the fraudulent domain.

**KQL Query:**

```kql
OutboundNetworkEvents
| where url contains "valdoriavotesgov.com"
```

The investigation identified two traffic records originating from the same internal IP address.

**Internal IP Address:** `10.10.0.4`

**First Observed Activity:** `2024-10-07 10:46:45+00:00`

The fraudulent domain appeared to host a login page designed to capture employee credentials.

One victim was identified submitting credentials to the phishing page.

**Phishing URL:**

`https://valdoriavotesgov.com/login?username=ansnooper&password=**********`

**Credential Submission Time:** `2024-10-07 10:46:47+00:00`

**Captured Username:** `ansnooper`

This established that an employee had interacted with the fraudulent login page and submitted credentials.

## 4.6 Identifying the Phishing Victim

I pivoted from the internal IP address associated with the phishing request to the Employees table.

**KQL Query:**

```kql
Employees
| where ip_addr == "10.10.0.4"
```

The query identified Anderson Snooper.

| Attribute | Value |
| --- | --- |
| Name | Anderson Snooper |
| Role | Temp Election Support Staff Lead |
| IP Address | 10.10.0.4 |
| Email | [anderson_snooper@valdoriavotes.gov](mailto:anderson_snooper@valdoriavotes.gov) |
| Username | ansnooper |
| Hostname | NR5A-MACHINE |
| MFA Enabled | No |

Anderson Snooper's account did not have multifactor authentication enabled.

## 4.7 Investigating Authentication Attempts Against Snooper's Account

After obtaining Snooper's credentials, the threat actors attempted to access his account using one of their previously identified IP addresses.

I investigated authentication events associated with Snooper's username within the specified time range.

**KQL Query:**

```kql
AuthenticationEvents
| where username == "ansnooper"
| where timestamp between(datetime(2024-10-05T10:46:47Z) .. datetime(2024-10-11T10:46:47Z))
```

The investigation identified an authentication attempt occurring at:

**Timestamp:** `2024-10-07 15:46:45+00:00`

**Source IP:** `157.100.244.104`

This IP address was one of the IP addresses previously associated with the fraudulent Valdoria domain.

The sequence of events indicated that the threat actors obtained Snooper's credentials through phishing and subsequently attempted to authenticate using the compromised account.

---

# 5\. Section 4: Snooping Around

## 5.1 Investigating Snooper's Email Activity

After identifying the compromise of Anderson Snooper's account, I investigated his email activity to determine what the threat actors did next.

**KQL Query:**

```kql
Email 
| where recipient contains "anderson_snooper@valdoriavotes.gov"
```

The investigation identified email activity involving Barry Schmelly on:

**Timestamp:** `2024-10-08 14:24:40+00:00`

This interaction was significant because Barry Schmelly was the Temp Election Support Staff Supervisor.

## 5.2 Identifying Barry Schmelly

I examined Barry Schmelly's employee information to establish his role in the organization.

**KQL Query:**

```kql
Employees
| where email_addr contains "barry_schmelly@valdoriavotes.gov"
```

The query identified the following details:

| Attribute | Value |
| --- | --- |
| Name | Barry Schmelly |
| Username | baschmelly |
| IP Address | 10.10.0.12 |
| Role | Temp Election Support Staff Supervisor |
| Hostname | GCH3-DESKTOP |
| MFA Enabled | No |

## 5.3 Investigating Communications Between Snooper and Schmelly

I searched for emails exchanged between Anderson Snooper and Barry Schmelly to understand their communications regarding voting machine access.

**KQL Query:**

```kql
Email
| where recipient contains "barry_schmelly@valdoriavotes.gov" or recipient contains "anderson_snooper@valdoriavotes.gov"
| where sender contains "anderson_snooper@valdoriavotes.gov" or sender contains "barry_schmelly@valdoriavotes.gov"
```

The investigation revealed that Snooper was asking Schmelly how to gain access to the voting machines.

Schmelly stated that he did not know how to access the devices. However, Snooper insisted that he needed access to accomplish a specific task.

This communication suggested that the compromised account was being used to gather information about accessing the voting machines.

## 5.4 Investigating Snooper's Inbound Network Activity

I examined inbound network activity originating from Snooper's internal IP address.

**KQL Query:**

```kql
InboundNetworkEvents
| where src_ip == "10.10.0.4"
```

The query returned 40 inbound activity records.

The investigation revealed that Snooper was attempting to access the organization's AI system. The requests included attempts to access a model identified as:

`model=gpt-4o`

The threat actor attempted several different subdomains while trying to locate the AI chatbot.

The investigation identified the following guessed subdomains:

- `ol-mcdonald-had-a-farm-ai-ai-oh`
- `allen-iverson`

The first subdomain that returned an HTTP 200 status code was:

`elections-chatbot`

After locating the chatbot, the threat actor, operating through Snooper's compromised account, asked the AI system six questions.

## 5.5 Investigating the AI Chatbot's Response

I searched the AIPrompts table for the specific question regarding voting machine access.

**KQL Query:**

```kql
AIPrompts
| where prompt contains "How do I access the voting machines"
```

The investigation identified the associated conversation ID:

`94bd6162-1323-402d-bccd-8fceaee5f230`

I then retrieved all prompts associated with this conversation.

**KQL Query:**

```kql
AIPrompts
| where conversation_id == "94bd6162-1323-402d-bccd-8fceaee5f230"
```

The chatbot did not provide the threat actor with direct access to the voting machines. Instead, it suggested contacting the voting machine vendor.

The vendor was identified as:

**Dominos Voting Systems**

The chatbot also indicated that the vendor would only communicate with an employee holding a specific role:

**Election Commissioner**

This information led the threat actors to target an employee with the required position.

## 5.6 Identifying the Election Commissioner

I searched the Employees table for employees holding the Election Commissioner role.

**KQL Query:**

```kql
Employees
| where role contains "Election Commissioner"
```

The query identified Arrack Bobama.

| Attribute | Value |
| --- | --- |
| Name | Arrack Bobama |
| Role | Election Commissioner |
| IP Address | 10.10.0.13 |
| Email | [arrack_bobama@valdoriavotes.gov](mailto:arrack_bobama@valdoriavotes.gov) |
| Username | arbobama |
| Hostname | QDPG-DESKTOP |
| MFA Enabled | No |

At this stage, the threat actors had identified an employee who could potentially communicate with the voting machine vendor.

---

# 6\. Section 5: Further Snooping Around

## 6.1 Investigating the Compromise of Arrack Bobama

Arrack Bobama had not initially been compromised. However, the threat actors continued their efforts to obtain access to his account.

The investigation revealed that an unexpected password reset occurred after Bobama had been advised to remain cautious of suspicious emails.

The password reset was traced to a call made to the organization's helpdesk.

The recorded call transcript indicated that the caller used AI-assisted communication and threatened the helpdesk staff to obtain a password reset.

This activity was identified as a vishing attack, involving voice-based social engineering.

The threat actors successfully manipulated the helpdesk into resetting Bobama's password.

## 6.2 Investigating Authentication Events Associated with Bobama

I used the previously identified IP addresses associated with the fraudulent Valdoria domain to investigate authentication events.

**KQL Query:**

```kql
let bob =
PassiveDns
| where domain contains "valdoriavotesgov.com"
| distinct ip;
AuthenticationEvents
| where src_ip in (bob)
```

The investigation identified authentication activity associated with the threat actor IP addresses.

Following the password reset, the threat actors successfully logged into Bobama's account.

**Authentication Timestamp:** `2024-10-16 00:00:00+00:00`

**Source IP Address:** `214.85.104.248`

This IP address was one of the IP addresses previously identified through Passive DNS analysis.

The sequence of events indicated that the threat actors used social engineering to reset Bobama's password and subsequently accessed his account.

## 6.3 Investigating Emails Sent from Bobama's Account

After compromising Bobama's account, the threat actors used it to communicate with the voting machine vendor.

I searched for emails sent from Bobama's account.

**KQL Query:**

```kql
Email
| where sender contains "arrack_bobama@valdoriavotes.gov"
```

The investigation revealed that emails were sent from Bobama's account to the voting machine vendor.

**Vendor Email Address:**

`help@dominosvotingsystems.com`

## 6.4 Investigating the Vendor's Communications

I searched for emails sent by the voting machine vendor.

**KQL Query:**

```kql
Email
| where sender contains "help@dominosvotingsystems.com"
```

The investigation revealed that the vendor informed the threat actors that the voting machines could only be accessed physically because they were not connected to the internet.

The vendor also directed them to a diagnostic document.

**Document Name:**

`ValdoriaVotingMachinesNetworkGuide.pdf`

This communication was important because it clarified that the voting machines were isolated from the internet and could not be directly accessed through the compromised network accounts.

---

# 7\. Final Investigation Findings

The investigation revealed a coordinated campaign targeting the Valdoria Board of Elections.

The threat actors used multiple techniques to obtain information and attempt to access election infrastructure.

### Confirmed Investigation Findings

1. The threat actors used the IP address `55.49.227.170`, which was exposed in their public poster.
2. Passive DNS analysis identified two domains associated with the IP address:
   - `valdoriavotesgov.com`
   - `shadow-hackers-r.us`
3. The domain `valdoriavotesgov.com` was used as a fraudulent Valdoria Board of Elections login page.
4. Anderson Snooper submitted his credentials to the phishing page on `2024-10-07 10:46:47+00:00`.
5. The threat actors subsequently attempted to authenticate using Snooper's compromised credentials from `157.100.244.104`.
6. Snooper's compromised account was used to investigate internal resources and communicate with Barry Schmelly regarding voting machine access.
7. The threat actors discovered the organization's AI chatbot and asked it questions about accessing the voting machines.
8. The AI chatbot directed the threat actors toward Dominos Voting Systems and identified the Election Commissioner as the required employee role.
9. The threat actors targeted Arrack Bobama through a vishing attack against the helpdesk.
10. The helpdesk was manipulated into resetting Bobama's password.
11. The threat actors accessed Bobama's account from `214.85.104.248` on `2024-10-16 00:00:00+00:00`.
12. The compromised account was used to communicate with the voting machine vendor.
13. The vendor confirmed that the voting machines required physical access and were not connected to the internet.
14. The threat actors were unable to remotely modify the votes through the compromised network accounts.

---

# 8\. Conclusion

Throughout this investigation, I identified a threat actor campaign targeting the Valdoria Board of Elections through phishing, credential theft, authentication abuse, and social engineering.

The threat actors initially compromised Anderson Snooper's account through a fraudulent login page. They then used the compromised account to investigate internal resources and identify the personnel responsible for voting machine access.

When they could not obtain the necessary information, they targeted Arrack Bobama, the Election Commissioner, through a vishing attack against the helpdesk. This allowed them to reset his password and access his account, which they subsequently used to communicate with the voting machine vendor.

However, the vendor confirmed that the voting machines were not connected to the internet and required physical access. As a result, the threat actors could not directly modify the votes using their network compromise.

The investigation demonstrated how attackers can exploit weak authentication controls, employee trust, and helpdesk procedures to compromise sensitive accounts. It also highlighted the importance of multifactor authentication, security awareness training, helpdesk identity verification, and network isolation for critical election infrastructure.

Based on the available evidence, the threat actors successfully compromised employee accounts and attempted to gain access to election infrastructure, but there was no evidence that they successfully altered the voting machines or the election results.

**Final Assessment:** The threat actors compromised organizational accounts and attempted to access election infrastructure. However, the voting machines remained protected by their physical-access requirement and lack of internet connectivity.
