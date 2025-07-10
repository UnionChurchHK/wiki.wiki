<!-- omit in toc -->
# Union Church<br><small>Information Security Framework</small>

<!-- omit in toc -->
**Description:**
This Information Security Framework contains policies on all topics relevant to protecting Information and IT assets of Union Church

**Version:**
1.0

**Audience:**
All users of Union Church Information and IT assets

**Owner:**
Patrick Raths

**Approved by:**
Committee of Management

<!-- omit in toc -->
## Document History
| Valid<br>from: | Version | Change, comment |
| :---- | :---- | :---- |
| 01 Aug 2012 |1.0|Initial Version|

---

<!-- omit in toc -->
## Table of Contents
- [General policies for all users](#general-policies-for-all-users)
  - [System Access Control: Authentication](#system-access-control-authentication)
  - [System Access Control: Authorization](#system-access-control-authorization)
  - [Application Ownership All applications must have a defined application Owner.](#application-ownership-all-applications-must-have-a-defined-application-owner)
  - [Information Classification](#information-classification)
  - [Data Privacy](#data-privacy)
  - [E-Mail and Internet Access](#e-mail-and-internet-access)
  - [Outsourcing and 3rd party service provision](#outsourcing-and-3rd-party-service-provision)
  - [Data exchange with 3rd parties](#data-exchange-with-3rd-parties)
  - [End User Computing](#end-user-computing)
  - [Information Security Incident Management](#information-security-incident-management)
  - [Exception Handling](#exception-handling)
  - [Non-Compliance](#non-compliance)
- [Policies specific to system development, procurement, maintenance and operations](#policies-specific-to-system-development-procurement-maintenance-and-operations)
  - [Information Security Risk Assessment and Management](#information-security-risk-assessment-and-management)
  - [Development, Procurement and Maintenance of IT Systems](#development-procurement-and-maintenance-of-it-systems)
  - [Change Management {#change-management}](#change-management-change-management)
  - [System Administration](#system-administration)
  - [Protection against Viruses and other malicious software {#protection-against-viruses-and-other-malicious-software}](#protection-against-viruses-and-other-malicious-software-protection-against-viruses-and-other-malicious-software)
  - [Corporate Network Security {#corporate-network-security}](#corporate-network-security-corporate-network-security)
  - [Remote Access](#remote-access)
  - [Physical Security of Information and IT Systems](#physical-security-of-information-and-it-systems)
  - [Disaster Recovery](#disaster-recovery)
  - [Logging and Monitoring](#logging-and-monitoring)

### Overview
This Information Security framework contains policies on all topics relevant to protecting IT and information assets for Union Church. Each chapter deals with one key topic and is divided into 4 parts:

1. A statement that describes the basic protection concept.
2. A paragraph that explains the purpose of the policy.
3. The assets, users and areas of Union Church that the policy is applicable to (scope).
4. Actions required to be in compliance with the policy.

### Objectives
The required actions stated in each policy represents the minimum mandatory protection requirement. The purpose of the framework is to describe the compliance requirements in terms of “what” and not the “how”. Further protection requirements may be added to address new exposures, new or changed business or legal requirements. Additionally, an analysis of exceptions raised may give rise to further additions or amendments.

### Audience and Scope {#audience-and-scope}
Each chapter of this framework is applicable to specific target group as outlined in the scope paragraph. It is the responsibility of each person granted access to IT and information assets to understand and comply with the applicable policy compliance requirements in this document and the related standards. Compliance with this policy framework is mandatory for the audience in scope. Non-compliance will be dealt according to the requirements outline in Chapter 1.12

## General policies for all users
### System Access Control: Authentication
Access to any computer system that stores or processes information classified as anything other than public must be authenticated.

**Purpose**<br>
Access to information on computer systems is a critical service provided to employees, contractors, suppliers, customers and consultants (hereinafter referred to as “users”). Such access must be controlled in such a way as to ensure that each user is properly identified, that all user activities can be traced if necessary, and that the appropriate authorisation for access to information has been granted.

**Scope**<br>
All users of IT systems must comply with this policy when accessing or setting up Union Church’s computer systems, as they may have access to information classified as Internal, Confidential, or Restricted. For further information see Information Classification.

**Compliance with policy**<br>
- Any IT system that stores or provides access to non-Public information (i.e. information classified as Internal, Confidential or Restricted) must require authentication before it can be accessed.
- Authentication methods must be appropriate to the classification of the information to be accessed. Remote access to systems requires strong (e.g. two factor) authentication.
- Users of computer systems must always authenticate themselves using a unique identifier before accessing the system to ensure individual accountability and traceability.
- Authentication credentials (e.g. passwords, tokens, etc.) must never be shared with or divulged to anyone else. Accessing systems or data with somebody else’s identification and authentication credentials is forbidden.
- Each user account must be created only if approved and the respective credentials distributed securely. User accounts must be terminated when no longer required. Approved requests for creation or termination must be retained as evidence.
- The use of credentials (sign on) must be logged.
- Authentication credentials (e.g. passwords) must be changed regularly (at least every 90 days).
- Inactive applications and systems must be configured to invoke a password protected screen saver, an automated logoff or a similar mechanism if left unattended for a period longer than 15 minutes, requiring re-authentication to access the system or application again.
- Active user accounts must be re-certified at regular intervals (at least every 12 months).

### System Access Control: Authorization
Access to application systems and information is governed by policies with regards to information classification, application ownership and data privacy. Explicit authorisation is required before users may access systems or information.

**Purpose**<br>
Authorisation granted to use applications or system functions must be controlled to protect data privacy, establish different levels of trust within the internal network and comply with legal and contractual requirements as well as with the respective information classification.

**Scope**<br>
All staff involved in approving or granting access rights to users of Union Church applications and information stored on these.

**Compliance with policy**<br>
* User access rights are granted subject to approval by the application owner. Approved requests must be kept on file as evidence.
* Access rights and privileges must be set to the minimum needed for any particular job function to fulfil the principle of ”need-to-know/need-to-have”.
* Access rights must be re-certified at regular intervals (at least every 12 months).
* Line managers are responsible for ensuring that a change in a user’s job function leads to an immediate review and adjustment of the user’s access rights and privileges.

### Application Ownership All applications must have a defined application Owner.

**Purpose**<br>
Applications and IT systems may handle sensitive and indispensable information. Security measures need to be in place to protect such information. Application ownership is a means of achieving the required management focus, support and sign-off for information security purposes.

**Scope**<br>
* All applications.

**Compliance with policy**<br>
* Each application must be assigned an application owner which must always be kept up to date.

### Information Classification
All information that is collected, stored, and managed must be classified and handled by the application owner in accordance with its level of confidentiality.

**Purpose**<br>
Disclosure of information must be carefully controlled. Business and legal requirements often dictate that certain information such as employee records, private client information, and financial data be protected from unauthorized access, disclosure, or modification. It may also be necessary to segregate certain information so that it is only accessible by specific groups of individuals. To facilitate the handling of different categories of information, a classification scheme establishes specific handling procedures for each class of information.

**Scope**<br>
Handling of Union Church information in electronic (stored or printed) form by users in the office, during travel or home use.

_Classification_
To ensure that all information is protected by adequate controls, it must be classified according to the below categories:

**Restricted** is used for information of the most sensitive nature that can only be accessed by named individuals or that must be specially protected due to privacy laws, regulatory requirements, business purposes or legal restrictions. The most stringent controls must always be placed on all information in this classification.
**Confidential** is to be used for information that requires special protection from unauthorised disclosure. This includes all information whose disclosure would cause material harm to PresigeHealth. Access to information classified as Confidential is limited to a specific list of individuals denoted by name or job function.
**Internal** is used for information that is used only within PrestigeHealthto support business processes and that should not be disclosed outside PrestigeHealth. Such information is accessible by all PrestigeHealth users on a needto-know basis.
**Public** is used for information that does not require any special handling requirements and can be accessed by anyone. Authorisation by Corporate Communications is necessary to release any such information to the public at large.

**Compliance with policy**<br>
* The information owner, i.e., the internal author/recipient of external information, is responsible for the classification.
* Information must be handled (stored, transmitted, etc.) in a manner consistent with its classification.

### Data Privacy
Union Church must protect the personal information it manages, stores, and processes in a way that is consistent with local law and meets the expectations and business requirements of its clients and users.

**Purpose**<br>
The concept of privacy concerns the expectations of individuals about the handling of personal information by others and is often governed by local privacy regulations. If there are conflicting laws for the same subject matter, then relevant legal guidance should be sought. In such circumstances, often the most stringent legal requirements apply.

**Scope**<br>
Covers personal data about clients and users; All users who have access to such information.

**Compliance with policy**<br>
* Personal data must be kept accurate, up to date, and only as much and as long as required for the originally intended purpose or by law.
* Personal data must be protected from accidental or deliberate misuse, improper disclosure, loss or unauthorised access.
* Users who process data within the scope of this regulation must adhere to privacy legislation in each individual country where such data may be accessed and processed.

### E-Mail and Internet Access
Electronic mail (e-mail) and access to the Internet have become essential tools for doing business. It is the personal responsibility of each user to use these tools professionally, effectively, lawfully and for legitimate business purposes only.

**Purpose**<br>
Electronic mail and access to the Internet have become an indispensable ingredient of today’s business environment. This policy has been written to forestall intentional or accidental abuse of these technologies.

**Scope**<br>
Any user who has been provided e-mail or access to internet through Union Church IT systems and applications.

**Compliance with policy**<br>
* Any information that can be used to gain access to Union Church systems, networks and services, e.g. log-in passwords and other parameters /credentials, must not be sent via e-mail or Internet in readable, i.e. non-encrypted form.
* The downloading of executable files from the Internet and their subsequent installation on IT systems is forbidden.
* All messages sent and received via Union Church’s corporate e-mail systems are considered business records and may be retained, archived, accessed and disclosed.
* Information transmitted via e-mail messages must be handled in accordance with its classification. Some messages may need to be encrypted and some information cannot be transmitted to addresses outside Union Church.
* Automatic forwarding of Union Church e-mails to external or private e-mail accounts is not permitted.

### Outsourcing and 3rd party service provision
Services provided by third-party organisations must be based on documented requirements, and the service providers subjected to rigorous selection using defined evaluation criteria and contractual agreements that cover aspects such as service levels, quality of service and the security requirements of the defined services.

**Purpose**<br>
To adhere to information security rules defined by Union Church, third-party service providers and contractors must commit under contractual agreement to meet Union Church’s information security requirements. Their compliance with the defined requirements must be supervised and enforced by those responsible for managing such relationships.

**Scope**<br>
IT services provided by third parties;
Respective IT staff involved in evaluating, formulating and managing such third-party contractual relationships.

**Compliance with policy**<br>
The following aspects must be taken into account when evaluating a third-party provider:
* Risks related to outsourcing the required service;
* Risks related to the connection of the third-party provider to Union Church’s corporate IT network
* Additional controls to eliminate/reduce the identified risks;
* Ability to provide appropriate availability of service (reliable and tested backup, service continuity, disaster recovery capabilities);
* Internal security processes of third party provider.

Formal contracts with outsourcing partners, third-party service providers and contractors must include the following information security requirements:

* Definition and documentation of technical and organisational interfaces, including the contacts responsible for management and coordination of information security issues;
* Assignment of responsibilities;
* Definition of the level, quality and availability of services, measurement of key indicators as well as activities relevant to information security such as patching and anti-virus updates, in a service level agreement (SLA);
* Processing, storing and handling of Union Church information assets, especially regarding integrity and confidentiality of information and in accordance with local privacy legislation;
* Right to perform an audit on the provider’s site.

### Data exchange with 3rd parties
Regular electronic exchange of data with third parties must comply with defined procedures and written agreements that ensure integrity, confidentiality and traceability of data as well as, in some cases, the non-repudiation of transactions.

**Purpose**<br>
Risks related to data exchange with third parties must to be assessed and steps taken to minimise them.

**Scope**<br>
Any form of regular exchange of non-public data between Union Church and third parties
**Compliance with policy**<br>

* Risks related to data exchange with third parties must be systematically assessed and measures implemented to minimise them.
* For regular transfers written data exchange agreements addressing these key information security topics must be put in place:
  * Availability of systems and data;
  * Authorisation of users;
  * Authentication of users;
  * Confidentiality/Non-disclosure;
  * Integrity of data;
  * Non-repudiation of transactions.
* The integrity of data and identity of the sender must be ensured by means of appropriate measures, e.g. by means of digital signatures.
* Information classified as confidential must be encrypted for transmission via public networks.
* The receipt of Confidential information and their completeness must always be confirmed.

### End User Computing
Development and use of end user computing solutions (e.g. written using Excel, Visual Basic, Access Database, SQL or other self developed applications) has become essential in support of key business processes. Often these solution lack the protection controls that would be expected of such major components that support key business processes. This chapter outlines the minimum requirement these solutions must consider to ensure key business processes using such solutions do not become an operational risk.

**Purpose**<br>
An increasing number of users are using tools such as Excel, Access, Visual
Basic, report generators, SQL or other self developed applications to support their business processes in their daily work. Often these components become key pieces in critical business processes. Business functions start to depend on such end user solutions and often sensitive as well as indispensable information may be handled by these solutions. Minimum key controls need to implemented for such solutions. The purpose of this policy is to protect PrestigeHealth and users involved in development and implementation of such solutions by taking personal responsibility for implementing measures that address loss of service availability, loss of information, breaches of legal regulations and unauthorised access to confidential/restricted information.

**Scope**<br>
All end user computing solutions
-	that are not part of the regular software development process (with IT Business Partners);
-	that are relevant for PrestigeHealth business processes, especially for financial statements;
-	processing or storing information on a regular (recurring) basis; •  having no Application Owner Business/IT;

Any user developing and implementing end user solutions. Business Process owners whose processes include such end user solutions.

**Compliance with policy**<br>
-	Information must be handled (stored, transmitted etc) in a manner consistent with its classification as defined in the Information Classification Guideline.
-	The developer and/or implementer of end user computing solution(s) have responsibility to consider and build measures or controls to guarantee:
  -	confidentiality: only authorised users to access the end user solution and information it stores;
  - integrity: build controls to detect accuracy of data input and data output, error free processing; version control for the source of the end user solution;
  - availability: regular backup of solution and information it stores, ability to recover in case of  incident;
  - documentation: maintaining an up to date description of the solution for others to maintain if  necessary and for business process owners to approve especially if part of a critical process.
-	Business process owners (with support from IT) whose processes may include such end user  solutions need to monitor and periodically review compliance with this policy.

**Compliance with policy**<br>
- Information must be handled, stored, transmitted, etc., in a manner consistent with its classification.

### Information Security Incident Management
Information security incidents need to be consistently reported to enable the instigation of appropriate incident management processes.

**Purpose**<br>
Information security incidents must be reported to enable the organisation to handle such cases in a consistent manner to prevent their reoccurrence and to learn from the experience. An information security incident is any event that adversely affects Union Church information or IT asset and could involve a violation of Union Church’s information security policies.

**Scope**<br>
Any user of Union Church information and IT assets who notices or suspects an incident including but not limited to the following:

* **Intrusions**: deliberate attempts to penetrate or circumvent security mechanisms for any purpose;
* **Loss or Theft**: A Union Church owned device or a device or media containing Union Church data has gone missing;
* **Inadvertent access**: unauthorised access by users due to the failure of a security mechanism rather than a deliberate attempt to penetrate or circumvent a security mechanism;
* **Improper use or disclosure of information**: use or disclosure of information by a user that violates laws, Union Church policies, standards or procedures;
* **Connection of unauthorised devices:** devices attached to the network managed by Union Church without prior authorisation;
* **Installation of unauthorised software:** unauthorised software includes any software that has not been approved and licensed by Union Church as well as malicious software such as viruses, Trojan horses, and the like;
* **Failure to follow a specified information security process or regulation:** deliberate deviation by users from the processes or regulations that must be followed;
* **Incidents at third parties:** incidents at third party providers that impact Union Church information and IT assets.

**Compliance with policy**<br>
* Information security incidents must be reported immediately by the person detecting or suspecting that one has occurred.
* Incidents must immediately be reported by e-mail to unionadmin@unionchurchhk.org.

### Exception Handling
An exception request must be submitted for approval in cases where regulations cannot be complied with.

**Purpose**<br>
Certain situations may arise that require exceptions to policies or standards. The use of a standard process for exception handling is necessary to ensure that decisions about exceptions are made consistently and according to criteria that consider the risk factors and business benefits associated with each request.

**Scope**<br>
Any work that, if performed, will result in a violation of Information Security policies and standards.

**Compliance with policy**<br>
* If the planned activity will be clearly in breach of policy an exception request (including a risk assessment and a description of the risk mitigating compensating controls) must be submitted in the exception tool.
* Exception request(s) must be approved by the application owner and Information Security/IT, who by granting approval assumes responsibility for the ensuing operational risk.
* Exception requests will be assessed and granted or rejected by Information Security. Where decisions made by Information Security are not accepted by the requestor, such decisions can be escalated to the Committee of Management who will be the final arbiter in any decision made.
* All requests, with their respective assessment decisions must be filed.
* Exception requests are valid for a maximum of 12 months as of the date granted, or until the exception target date, whichever is sooner. Where an exception continues to be necessary beyond the end of the validity period, the requestor can resubmit the request after having evaluated the activity in question and its associated risks and controls.

### Non-Compliance
Circumstances may arise where compliance of these Information Security regulations is breached. Such actions or situations once reported or discovered need to be dealt with based on the nature and impact of the breach.

**Purpose**<br>
Necessary actions to handle breaches of policy compliance need to be taken. The extent of such action will depend on the individual case as well as on country-specific legislation and working conditions.

**Scope**<br>
All users required to comply with this Information Security Framework; All management expected to handle instances of non-compliance.

**Compliance with policy**<br>
* Any breach is subject to incident management
* Compliance with the required standards must be restored
* Appropriate sanctions are to be taken.
* All breaches and action taken must be documented

## Policies specific to system development, procurement, maintenance and operations

### Information Security Risk Assessment and Management

* Guidance on identifying and managing information security risks at Union Church
* Guidance on addressing individual information security risks on an ongoing basis.

**Purpose**<br>
Due to the continuously changing business and technology environment, a formalised risk assessment and risk management framework must be in place to keep under control any new information security threats and vulnerabilities, that may affect Union Church either on an ongoing basis or in future.

**Scope**<br>
* the entire Union Church IT environment, which includes business applications and data
* all outsourced services
* all partners and suppliers using or providing IT services to Union Church

**Compliance with policy**<br>
* Information Security must conduct an annual risk assessment focussing on ISO/IEC 27002 areas. Based on the resulting risk ratings they must select the risks to be mitigated or kept under control in the coming year.
* Information Security must perform and sign off risk assessments, as and when required, for the individual IT infrastructure and business applications and keep track of identified risk mitigation actions.
* Application owners are “risk owners” and must identify and keep under control the information security risks as required by Union Church information security regulations. Information Security as part of their compliance review program, will assess risk assessment and management procedures as implemented by the application owners.
* Where risk assessments reveal significant risks that cannot be mitigated or where the “risk owners” do not agree to the results of the assessments, Information Security will escalate these matters to the Committee of Management.

### Development, Procurement and Maintenance of IT Systems
Union Church requires that all system design, development, procurement and maintenance activities comply with existing information security policies and processes.

**Purpose**<br>
Information security must be an integral and mandatory part of any system or infrastructure designed to provide access to information as it is very difficult to add information security measures after a system has been designed, and the resulting system may not comply with internal or legal regulations.
All new system design, development and maintenance activities must comply with Union Church information security regulations. Where a purchase of an application (software, infrastructure etc.) is involved this must be evaluated for compliance prior to purchase.

**Scope**<br>
Covers all users at Union Church who undertake any of the following activities:

* All new application systems or infrastructure under design or development;
* All modifications to software and equipment;
* Testing of software or equipment;
* All network design or installation projects;
* All purchases of software and equipment;
* All upgrades to new release levels of software;
* Configuration and installation of all software and equipment.

**Compliance with policy**<br>
* It is mandatory for projects and initiatives (application or infrastructure) to conduct a formal risk assessment during the earliest possible stages of their design or procurement.
* All development and/or testing must be undertaken in environments completely separated from production.
* All information used in development and system testing environments must be protected in accordance with Union Church policies on information classification.
* Development personnel must not have access to production systems, data or environments unless explicitly approved by the application owner Business. Such access if granted, must be for a defined purpose and be of limited duration unless access is for read only purposes to internal, i.e. not confidential, data.
* Operational, “live” data must not be used for development or testing purposes. Where circumstances arise that make this goal impossible to reach, the following conditions must be met:
  * Written approval must be obtained from the application owner Business before any copies of operational live data are made or made accessible outside of the production environment, irrespective of classification of this data.
  * Where such data is classified “public” or “internal” no further conditions must be met.
  * Where such data is confidential but can be “scrambled / obfuscated” to a state, where it is not confidential any more, and such scrambling has been approved by the application owner Business, then no further conditions have to be met.
  * In all other cases ensure that:
    * all environments where operational live data are to be copied to or made accessible from are protected according to the classification (confidential or restricted) requirements of the data and that only users who have been approved for this, have access;
    * all copies, including intermediary copies, must be made only for a defined duration and purpose. All such copies must be removed/destroyed at the end of the defined duration and records proving such removal or destruction must be kept.
  * In all of the above, the approval request must document compliance with all relevant requirements specified in this section;
* Any software not developed in house that is installed or used on Union Church equipment, must be approved and licensed by IT.
* Developed source code remains a critical asset of the company. It must be managed securely and be accessible only by authorised staff.
* Modifications to source code must be managed via an auditable process.
* Deployment of application source code / application components into production, must be managed via an auditable process, and be undertaken by parties independent of the developers of the application code or component. Any such deployment into production must be approved by the Application Owner Business.
* Any implementation of new hardware and/or software may impact IT Disaster Recovery or even Business Continuity requirements. Inform the respective owners and ensure that these plans are updated.
* Project documentation containing the latest description of the security measures for the application or infrastructure must be available as evidence at any time

### Change Management {#change-management}
Union Church requires that formal change management processes be applied to any change to a system, application or infrastructure. Where such change requirements add, impact or have an influence on security controls that are in place, due process must be followed in the analysis, verification and sign-off of these requirements and constituent controls.

**Purpose**<br>

Business and/or technology requirements dictate that changes to productive applications or infrastructure are necessary. Such changes must be effected in a controlled manner and subject to sufficient analysis and verification, so that existing security controls are not compromised and new controls are formally signed off by Information Security after being subject to a risk assessment.

**Scope**<br>
All users who make changes to any IT applications and/or infrastructure in any way, that impacts its security.

**Compliance with policy**<br>
* Changes to any application to be deployed into production must be approved by the application owner.
* Any changes of hardware and/or software may impact IT Disaster Recovery or even Business Continuity requirements. Inform the respective owners and ensure that these plans are updated.
* Project documentation must be updated to ensure the latest description of security of the application or infrastructure is available as evidence at any time and should include:

### System Administration

All infrastructure and application systems must be administered in a controlled manner and be capable of being independently verified.

**Purpose**<br>
Information must be handled in a manner commensurate with its classification. The infrastructure and application systems that store and provide access to information must be administered in a manner consistent with the corresponding regulations .

**Scope**<br>
* All application systems, networking devices and other configurable infrastructure components managed by Union Church or third parties;
* All persons performing system administration functions on these systems.

**Compliance with policy**<br>
* Only authorised persons are allowed to undertake system administration functions.
* System administration is a significant responsibility and grants the authorised person more extensive rights than a normal user. These rights must be carefully governed and used securely. All such persons performing system administration functions are classed “privileged users”.

### Protection against Viruses and other malicious software {#protection-against-viruses-and-other-malicious-software}

All systems and platforms must be protected against infiltration by and the propagation of viruses and other malicious software.

**Purpose**<br>
The availability of systems and the integrity and confidentiality of information may be compromised by viruses and other malicious software. Consequently, all potential manners of infection, such as:
* using contaminated media
* connecting contaminated devices to Union Church systems (PDAs, cameras, hard-disks, USB storage devices, etc.);
* exchanging infected files by e-mail;
* downloading infected files; and
* visiting Internet sites which exploit vulnerabilities in standard software must be considered. Tools and processes must be implemented to detect, disarm or remove viruses and other malicious software before they can become active and spread across Union Church’s internal network

**Scope**<br>
* All Union Church systems and platforms, including workstations, servers, e-mail gateways, corporate e- mail servers, Internet proxy servers and any other data entry points and respective IT personnel responsible for managing these components;
* All users of such systems.

**Compliance with policy**<br>
* All IT infrastructure and entry points to Union Church must be protected.
* All IT infrastructure must be patched on a timely basis as per the requirements of the related standard.
* Protection software and antivirus patterns must always be kept up to date.
* Deactivating or attempting to circumvent anti-virus measures is prohibited.
* Training and information must be provided to improve users’ awareness of the threats posed by viruses and other malicious software.
* Periodic reviews of protection processes and new entry points are mandatory in ensuring and improving effectiveness.

### Corporate Network Security {#corporate-network-security}
Appropriate and consistent security measures must be utilised when connecting components or
providing access to the Union Church network.

**Purpose**<br>
The Union Church network must be controlled in a way that ensures access by only authorised persons and devices.

**Scope**<br>
* The connection of all devices to the Union Church network;
* Respective IT personnel engaged in the operation, maintenance and monitoring of the network;
* All users of the corporate network.

**Compliance with policy**<br>
* No device must be connected to the network without proper authorisation.
* Standards and documentation of the design, development, implementation, operation and maintenance of the network must be in place.
* Any traffic emanating from outside the Union Church network (outside perimeter) must pass through perimeter security mechanisms.
* Any interconnection between the Union Church network and other networks requires the explicit approval of IT and Information Security.
* All security relevant network problems must be reported and recorded.
* Wireless clients (laptops) must be equipped with personal firewall software and use cable based (wired) network access whenever possible.

### Remote Access
Union Church requires that consistent security measures be utilised for “remote” access to systems and internal network from any location outside the internal network (Intranet).

**Purpose**<br>
Remote access to Union Church systems or data may be required for business reasons to permit users to work from home, while travelling, or from any other location outside of Union Church premises. All remote access connections must be subject to stringent controls to ensure that they do not compromise the security of Union Church’s network and information.

**Scope**<br>
* Any access by any user to Union Church services or information from locations other than those directly served by the internal network (Intranet);
* All vendor support connections.

**Compliance with policy**<br>
* The attachment of external connections and modems to devices on the network or the use of internet based remote access solutions with devices attached to the Intranet is prohibited.
* Remote access connections must be encrypted and should use strong (two-factor) authentication.
* Remote access infrastructure must be set up to capture and maintain logs in sufficient granularity to permit tracing per user and per accessed system.
* All active remote access accounts must be re-certified at regular intervals (at least every 12 months).
* Remote access connections must be terminated when no longer required.

### Physical Security of Information and IT Systems
All Information and IT systems must be physically secured against damage or compromise in a manner consistent with their classification.

**Purpose**<br>
The physical locations where information is stored or processed must be secured in a manner consistent with its classification. Computers must only be physically accessible by authorised persons. Information in another form such as paper or microfilm must be protected from unauthorised access and damage arising from perils such as fire, water, environmental degradation or building collapse. Locations where confidential or restricted information is accessible by users must also be secured.

**Scope**<br>
All locations and all users handling equipment or media where information classified as Restricted, Confidential or Internal is stored or processed;
Respective IT and logistics staff responsible for securing access.

**Compliance with policy**<br>
The following are minimum requirements for physical security:
* All computer systems, servers and network devices with the exception of client workstations must be kept in locked rooms or communication closets protected by access control systems that restrict access to authorised or accompanied individuals only.
* Any removal of IT assets from Union Church premises must be authorised except for personally assigned equipment such as laptops, mobile phones, etc.
* Backup media must be stored in a separate, secure location and meet recovery and retention requirements.
* Laptop hard disks should be encrypted where the operating system supports this functionality.
* Devices capable of storing data, such as hard drives, tapes, CDs, DVDs, USB-devices, etc., must be reliably wiped/deleted before handing them out to external parties. If such devices are to be discarded or if reliable deletion is not possible, the units must be physically destroyed.

### Disaster Recovery
Union Church must develop and maintain IT Disaster Recovery plans that define processes for the maintenance of operations and recovering in the aftermath of significant events.

**Purpose**<br>
Important business processes must continue with minimal interruption even following occurrence of a significant event. To ensure the continued operation of business following such an event a managed process must be in place across the organisation for the development and maintenance of IT disaster recovery plans that support the relevant business processes and conform with a consistent framework. An IT disaster recovery plan must cover all events that may result in the loss of information or IT assets that support critical business processes, e.g. computers, networking equipment, data communications connections, and all the associated cabling and electrical wiring). Such events include:
* Environmental catastrophes such as flood, storm, earthquake or exceptional climatic events;
* Fire, building collapse, extended power outage, extended loss of network connectivity or utilities, denial of access to a building or any other similar events;
* Intentional damage due to sabotage, terrorism, malicious destruction or criminal acts;
* Unintentional damage due to negligence, error or accidents;
* Incapacitation of key personnel required for the operation of IT systems.

**Scope**<br>
All persons responsible for developing and maintaining IT disaster recovery plans; All business process owners.

**Compliance with policy**<br>
* IT disaster recovery plans must be developed and maintained
* These plans must meet the following minimum characteristics:
  * Must be based on a documented and current business impact analysis and on the corresponding requirements with regard to maximum down time.
  * Must assign clear responsibility to specific individuals for all defined actions and tasks as well as a time frame within which these specific activities must be completed.
  * Must be tested at least once a year against an agreed business plan of success criteria so as to ensure that recovery is possible within defined time requirements.
* Owners of business processes are responsible for ensuring that alternative business contingency and continuity processes function until these IT services are restored.

### Logging and Monitoring
Union Church systems are required to maintain sufficient logs and usage records to allow for timely detection as well as the subsequent analysis of malfunctions, abuse and unauthorised access to sensitive data.

**Purpose**<br>
Logging and monitoring are necessary to provide evidence of compliance with laws, regulations and standards and to detect security violations, fraud and other information security problems.
Comprehensive security event monitoring allows a quick response to violations and helps to prevent further damage.

**Scope**<br>
All applications, servers, network devices and other computers in the production environment; Sensitive files and data records as defined by the respective application owner; Respective IT staff responsible for enabling logging and usage recording;

**Compliance with policy**<br>
* Production systems and applications are required to maintain logs and usage records to the extent necessary to allow for timely detection as well as the subsequent analysis of malfunctions, abuse and unauthorised access to sensitive data. These records must include:
  * a date/time stamp synchronised with a known accurate time source;
  * a network/system address from where the connection or access attempt was initiated;
  * the user identification (UserID) under which the access was attempted or performed;
  * details on the attempted access or incurred violation or malfunction.
* Logs and usage records are “confidential” records and must be protected from alteration and unauthorized access. Such records must be retained for six months, unless retention standards dictate longer retention periods.