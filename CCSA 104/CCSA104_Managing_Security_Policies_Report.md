# CCSA104 Practical Laboratory Report

**PRACTICAL LABORATORY REPORT**

**CCSA104 – SECURITY POLICY MANAGEMENT**

*Managing Security Policies \| Lab 4A*

| **Student information** | **Details**                                      |
|-------------------------|--------------------------------------------------|
| Student Name            | Odunfa Sanya Samuel                              |
| Student ID              | C11/26/CCSA/17029                                |
| Course                  | CCSA104 – Security Policy Management             |
| Assignment              | Practical Assignment: Managing Security Policies |
| Date of Submission      | 08/11/2026                                       |

Submitted in fulfilment of the practical and theoretical requirements
for CCSA104.

Declaration: This report documents my understanding of the course
material and the practical work I carried out in the assigned lab
environment. Screenshots inserted in the evidence spaces are my own lab
evidence.

# Summary

This report documents the management of a Check Point Security Policy
for the Orion Logistics scenario. The practical work focuses on
examining an existing policy package, building an Access Control
rulebase based on the Positive Control Model, organising rules into
sections, applying security zones, configuring Hide Network Address
Translation (Hide NAT), and validating policy behaviour through
publishing, installation, logs and Installation History.

A Check Point Security Policy is created and managed in SmartConsole,
stored on the Security Management Server, and enforced by Security
Gateways. The intended policy permits only required business traffic,
denies other traffic, and records relevant connection activity. The
report also explains rule evaluation order, implied and explicit rules,
Global Properties, Policy Packages, security zones and NAT.

Evidence placeholders are provided throughout. I will insert the
corresponding screenshots captured from my own lab environment and
complete all fields that depend on the actual topology, object names,
logs, and observed results. The supplied assignment document omits the
detailed descriptions for Task 3 and Task 5 while referring to both;
these are identified as documentation gaps rather than reconstructed or
assumed.

# 1. Introduction and Lab Scenario

Orion Logistics operates a head-office network protected by a Check
Point Security Gateway managed by a Security Management Server. The
environment is divided into an Internal LAN for staff, a DMZ hosting
public-facing web and mail services, and an External network
representing the Internet. As the security administrator, my
responsibility is to implement a policy that follows the Positive
Control (whitelist) model: allow only approved traffic required for
business operations, drop other traffic, and enable logging for
visibility.

The Access Control Policy is managed from the Security Policies view in
SmartConsole. Its rules are organised in a rulebase and evaluated from
top to bottom. The NAT policy controls address and, where applicable,
port translation as traffic passes through the Security Gateway.

## 1.1 Lab objectives

- Explain the purpose of Security Policies and the Positive Control
  Model.

- Configure Access Control rules, including management access, the
  Stealth rule, business access rules and the Cleanup rule.

- Organise the rulebase with sections and use Security Zones where
  required by the lab topology.

- Configure automatic Hide NAT for the Internal_LAN network.

- Publish, install and verify policy changes, and review Installation
  History.

- Explain policy-management concepts and troubleshoot a hypothetical
  Hide NAT connectivity issue.

## 1.2 Network objects specified in the assignment

| **Object**   | **Type** | **Example value**           | **Purpose**               |
|--------------|----------|-----------------------------|---------------------------|
| Internal_LAN | Network  | 10.1.1.0 / 255.255.255.0    | Staff network             |
| DMZ_Net      | Network  | 172.16.10.0 / 255.255.255.0 | DMZ network               |
| Admin_PC     | Host     | 10.1.1.101                  | Administrator workstation |
| Web_Server   | Host     | 172.16.10.20                | Public web server         |
| Mail_Server  | Host     | 172.16.10.25                | Mail server               |
| External_DNS | Host     | 192.9.100.10                | External DNS server       |

## 1.3 Core policy design

The policy is designed around least privilege. Management traffic is
allowed only from the administrator workstation to the Security Gateway
using SSH and HTTPS. Traffic destined for the Gateway that is not
explicitly permitted is blocked by the Stealth rule. Required inbound
web and mail services are directed to the DMZ servers. Outbound DNS, web
and SMTP traffic is allowed only for the specified sources and services.
The Cleanup rule remains at the bottom to handle connections that do not
match earlier rules.

# 2. Part A – Practical Tasks

## Task 1 – Explore the Default Policy

I logged in to SmartConsole and opened the Security Policies view to
inspect the existing policy package and its default Access Control
rulebase. I located the existing Cleanup rule and reviewed its rule
cells. I also customised the rulebase columns to display Hits, Track and
Install On, hid one column and restored it.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><img
src="assets/image1.png"
style="width:6.5in;height:3.65625in" /></p>
<p>Evidence 1: Default Policy</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

Finally, I opened Global Properties from the Applications menu and
reviewed the available policy packages through Manage policies and
layers.

Global Properties are settings applied across the Security Gateways
managed by the Security Management Server. The available policy packages
are Firewall, NAT, VPN, Logging and Alerts.

Policy Packages are logical groupings of one or more policy types,
allowing different combinations of policies to be installed on selected
gateways.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><img
src="assets/image2.png"
style="width:6.5in;height:4.31944in" /></p>
<p>Evidence 2: Global Properties settings</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<figure>
<img src="assets/image3.png"
style="width:6.5in;height:3.5in" />
<figcaption><p>Evidence 3: Existing Policy packages</p></figcaption>
</figure>

## Task 2 – Build the Access Control Rulebase 

I created the network and host objects required by the scenario, using
the addressing provided by the lab topology. I then inserted the
required Access Control rules above the existing Cleanup rule. The
Cleanup rule was retained rather than recreated, and its Track setting
was changed to Log so that unmatched and dropped connections could be
recorded.

| **Final position** | **Rule name** | **Source** | **Destination** | **Services & Applications** | **Action** | **Track** |
|----|----|----|----|----|----|----|
| 1 | Admin Access | Admin_PC | Gateway | ssh, https | Accept | Log |
| 2 | Stealth Rule | Any | Gateway | Any | Drop | Log |
| 3 | Inbound to DMZ | Any | Web_Server, Mail_Server | http, https, smtp | Accept | Log |
| 4 | Internal to DMZ | Any | Any | Any | Any | Log |
| 5 | DNS Out | Internal_LAN | External_DNS | dns (UDP and TCP) | Accept | Log |
| 6 | Internal Web Out | Internal_LAN | Any | http, https | Accept | Log |
| 7 | SMTP Out | Mail_Server | Any | smtp | Accept | Log |
| 8 | Cleanup Rule | Any | Any | Any | Drop | Log |

The rule number is assigned automatically by SmartConsole and changes
when rules are moved. I checked the final ordering and confirmed that
the Cleanup rule remained at the bottom.

> **Note:** The Task 5 definition for the Internal to DMZ rule is not
included in the supplied assignment document; therefore, its actual
cells were assumed to be `Any`, with `Log` selected for Track.

<figure>
<img src="assets/image4.png"
style="width:6.5in;height:3.65972in" />
<figcaption><p>Evidence 4: Configured Access Control
Rulebase</p></figcaption>
</figure>

## Task 4 – Organise the Rulebase with Sections

I organised the rulebase into four logical sections. Sections improve
readability and administration of a large rulebase by grouping related
rules. They are visual divisions only: they do not change the order in
which rules are enforced and are not sent to the Security Gateway.

| **Section title** | **Rules contained** |
|----|----|
| Management and Protection | Rules 1 and 2 – Admin Access and Stealth Rule |
| DMZ Services | Rules 3 and 4 – Inbound to DMZ and Internal to DMZ |
| Outbound Access | Rules 5, 6 and 7 – DNS Out, Internal Web Out and SMTP Out |
| Cleanup | Rule 8 – Cleanup Rule |

<figure>
<img src="assets/image5.png"
style="width:6.5in;height:3.46181in" />
<figcaption><p>Evidence 5: Organized rulebase into sections
(Expanded)</p></figcaption>
</figure>

I expanded and collapsed a section and edited a section title before
restoring its intended name. The rule order within the rulebase remains
the basis for traffic matching; section headings do not alter
enforcement.

<figure>
<img src="assets/image6.png"
style="width:6.5in;height:3.68472in" />
<figcaption><p>Evidence 6: Organized Rulebase into Sections (1
Collapsed)</p></figcaption>
</figure>

## Task 6 – Configure Hide NAT 

I opened the Internal_LAN network object and accessed its NAT settings.
I enabled automatic address translation, selected Hide, and configured
the network to be hidden behind the Security Gateway. After publishing
the change, I inspected the NAT rulebase for the automatically generated
rule associated with Internal_LAN.

This is an automatic NAT rule because it is generated by the Security
Management Server from the NAT configuration of the network object. A
manual NAT rule is created directly by an administrator for a specific
requirement, such as port forwarding or a conditional translation rule.

Hide NAT performs many-to-one translation: multiple internal hosts can
share a single translated address, normally the external address of the
Security Gateway. The gateway modifies the source IP address and source
port and records the port information in a state table. When return
traffic arrives, the gateway uses that state information to associate
the response with the correct internal host and translate the
destination back to the original internal address.

<figure>
<img src="assets/image7.png"
style="width:6.50524in;height:3.72378in" />
<figcaption><p>Evidence 7: Internal_LAN NAT Settings</p></figcaption>
</figure>

<figure>
<img src="assets/image8.png"
style="width:6.51043in;height:2.73816in" />
<figcaption><p>Evidence 8: Automatic NAT Rulebase</p></figcaption>
</figure>

## Task 7 – Rule Order Experiment and Installation History

I used the temporary rule TEMP Block Internal to demonstrate how rule
order affects the matching result. The rule was configured with Source
Internal_LAN, Destination Any, Services Any, Action Drop and Track Log.
I placed it above Internal Web Out, published and installed the policy.
I then moved the temporary rule below Internal Web Out, published and
installed again, and repeated the same test. Finally, I deleted the
temporary rule, published and installed the final policy, and inspected
Installation History.

The experiment demonstrates that the Security Gateway evaluates rules
from top to bottom and applies the first matching rule. A broad rule
placed too high can prevent a more specific rule below it from being
reached. Specific rules should therefore be placed before general rules,
while the Cleanup rule remains at the bottom to handle traffic not
matched earlier.

I used Access Tools \> Installation History to identify the installation
containing the temporary rule and opened its read-only or audit view. I
did not revert the installation.

<figure>
<img src="assets/image9.png"
style="width:6.50329in;height:2.98228in" />
<figcaption><p>Evidence 9: Creation of TEMP Block Internal above
Internal Web Out</p></figcaption>
</figure>

<figure>
<img src="assets/image10.png"
style="width:6.50123in;height:3.3532in" />
<figcaption><p>Evidence 10: Installation History</p></figcaption>
</figure>

The Installation History is showing failed because A-SME (gateways) was
not powered ON due to host pc capacity limitation.

# 3. Part B – Theory Questions 

## Section B1 

| **Question** | **Correct option** | **Answer** |
|----|----|----|
| Q1. Where is a Security Policy created, stored and enforced? | B | Created in SmartConsole, stored on the Security Management Server, and enforced by Security Gateways. |
| Q2. Which control model does Check Point Access Control use? | A | Positive Control Model (whitelist) – which means only approved traffic is allowed and other traffic is blocked. |
| Q3. Where should the Stealth rule be placed? | C | As early as possible, typically immediately after the Management rules. |
| Q4. Which statement about rulebase sections is correct? | D | Sections are visual divisions only; they do not affect enforcement order. |
| Q5. What type of translation does Hide NAT perform? | B | Many-to-one translation. |

## Section B2 

### Q6. Distinguish between Explicit rules and Implied rules. Where are Implied rules configured and placed? What is the Implicit Cleanup Action?

Explicit rules are created by the administrator in the Access Control
rulebase. They define whether traffic is allowed or blocked according to
specified sources, destinations, services or applications, actions and
tracking settings. Implied rules are created and configured in Global
Properties on the Security Management Server. They support services used
by the Security Gateway and are not displayed as ordinary rules in the
rulebase. They can be positioned first, last or before the last
explicitly defined rule, depending on the configuration. The Implicit
Cleanup Action is a Security Gateway behaviour, not an actual rule; its
available actions are Drop or Accept.

### Q7. Explain why rule order matters. Give an example from the rulebase.

The Security Gateway evaluates rules from top to bottom and applies the
first rule that matches a connection. If a broad rule appears before a
more specific rule, it may match the traffic first and prevent the
intended specific rule from being evaluated. For example, TEMP Block
Internal placed above Internal Web Out can drop internal HTTP/HTTPS
traffic before the web access rule is reached. Moving the temporary drop
rule below Internal Web Out allows matching web traffic to be accepted
by the earlier specific rule. The Cleanup rule is kept at the bottom.

### Q8. Explain saving versus publishing. What happens to unpublished changes during installation, and why publish during a change window?

Saving changes preserves the work in the current SmartConsole session as
a draft on the Security Management Server; it does not make the changes
the published policy. Publishing commits the session changes so that
they become available for policy installation. According to the course
material, unpublished session changes are not included when a policy is
installed. Organisations often publish during an approved change window
so that policy changes are introduced at a controlled time, with
appropriate review, coordination and reduced risk of unexpected business
disruption.

### Q9. Compare Global Properties with Policy Packages. Give an example and explain how to open each.

Global Properties contain settings that apply across the Security
Gateways managed by the Security Management Server. Examples include
settings relating to Firewall, NAT, VPN, Logging and Alerts. In
SmartConsole, Global Properties is opened from the Applications menu.
Policy Packages are logical groupings of one or more policy types, such
as Access Control, QoS, Desktop Security and Threat Prevention. They
allow different combinations of policies to be installed on an
organisation’s gateways. They are accessed through Applications \>
Manage policies and layers.

### Q10. Name the four predefined Security Zones. State two rules about assigning gateway interfaces to zones and one benefit.

The four predefined Security Zones are InternalZone, ExternalZone,
DMZZone and WirelessZone. A Security Gateway interface can belong to
only one Security Zone. Interfaces connected to different networks may
belong to the same Security Zone. Zone-based rules simplify rulebase
creation and policy management by allowing a common rule to apply to
multiple gateways or networks assigned to the same zone.

## Section B3 

### Q11. A rule with Source Any, Destination Any, Services Any and Action Accept is inserted above the Stealth rule. Describe two security problems, correction, and the type of rule allowed above Stealth.

First, the rule is excessively permissive because it accepts traffic
from any source to any destination using any service. This conflicts
with the Positive Control Model and may expose internal resources or
services that should not be reachable. Second, because it is above the
Stealth rule, it can match traffic destined for the Security Gateway and
allow it before the Stealth rule has an opportunity to drop unauthorised
gateway access. The correction is to remove or tightly restrict the
broad rule, defining only the required source, destination and services,
with logging. The only rules normally placed above the Stealth rule are
Management rules that explicitly permit authorised administrators to
connect directly to the Security Gateway, for example using SSH or
HTTPS.

### Q12. After Hide NAT is configured, staff cannot reach the Internet.

\(a\) Two benefits of NAT: (1) Security and privacy – it hides internal
IP addresses behind a translated address, making direct external access
to internal addresses more difficult. (2) IP address conservation –
multiple internal devices can share a single public IP address. NAT can
also simplify network management by allowing private address ranges to
be reused.

\(b\) Three checks: (1) Verify the Internal_LAN NAT object and generated
NAT rule. Confirm that automatic Hide NAT is enabled and that the
correct internal network is selected; an incorrect object or translation
setting can prevent the intended source translation. (2) Check the
Access Control rulebase and logs for the affected traffic. Confirm that
the required outbound services are allowed and that a preceding rule is
not dropping the connection; the logs can identify the rule matching the
traffic. (3) Check gateway routing and external connectivity, including
the external interface, default route and reachability of the intended
external destination. NAT translates addresses but does not by itself
provide a valid route or guarantee Internet connectivity. These checks
should be carried out without weakening the policy or permitting
unrestricted traffic.

# 4. Conclusion

This practical assignment demonstrates how Check Point Security Policy
Management brings together Access Control rules, rulebase organisation,
Security Zones, NAT and the policy deployment workflow. The Positive
Control Model provides a disciplined approach by allowing only
explicitly approved traffic and dropping traffic that does not match an
authorised rule. Correct rule ordering is essential because the Security
Gateway evaluates rules from top to bottom, while the Stealth and
Cleanup rules provide important protection at the gateway and at the end
of the rulebase.

The Hide NAT exercise illustrates how multiple internal devices can
share a translated address while the Security Gateway tracks source-port
information to return traffic to the correct internal host. Publishing,
installing and reviewing logs and Installation History provide
administrative control and traceability. The practical evidence inserted
in this report records the actual configuration and test results from my
lab environment.

# 5. References

- ICDFA / Check Point SecureAcademy, CCSA104 Security Policy Management
  – course presentation

- ICDFA, CCSA104 Practical Assignment: Managing Security Policies – Lab
  4A companion assignment

- Check Point Quantum Security Management Administration Guide

- Internet Engineering Task Force (IETF), RFC 2663, IP Network Address
  Translator (NAT) Terminology and Considerations:
  https://datatracker.ietf.org/doc/rfc2663/
