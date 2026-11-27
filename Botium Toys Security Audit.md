# google-cybersecurity-certificate
Hands-on projects and security analysis completed as part of the Google Cybersecurity Certificate.


# Botium Toys — Internal Security Audit

> **Portfolio project | Google Cybersecurity Certificate**  
> Scenario: fictional U.S. toy retailer, Botium Toys  
> Assessment type: scenario-based internal controls and compliance review

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Audit Scope and Objectives](#2-audit-scope-and-objectives)
- [3. Control Categories and Types](#3-control-categories-and-types)
  - [3.1 Control Categories](#31-control-categories)
  - [3.2 Control Types](#32-control-types)
  - [3.3 Applying the Categories in This Audit](#33-applying-the-categories-in-this-audit)
- [4. Controls Assessment Checklist](#4-controls-assessment-checklist)
- [5. Compliance Checklist](#5-compliance-checklist)
  - [5.1 PCI DSS](#51-payment-card-industry-data-security-standard-pci-dss)
  - [5.2 GDPR](#52-general-data-protection-regulation-gdpr)
  - [5.3 SOC-related Best Practices](#soc-related-best-practices)
- [6. Security Audit Recommendations](#6-security-audit-recommendations)
  - [6.1 Role-Based Access Control](#61-implement-role-based-access-control-rbac)
  - [6.2 Data Encryption](#62-encrypt-sensitive-data-and-reduce-payment-data-exposure)
  - [6.3 Password Security and MFA](#63-strengthen-password-security-and-introduce-mfa)
  - [6.4 Backups and Disaster Recovery](#64-establish-backup-and-disaster-recovery-procedures)
  - [6.5 Separation of Duties](#65-enforce-separation-of-duties)
  - [6.6 Intrusion Detection](#66-implement-intrusion-detection-and-alert-review-procedures)
  - [6.7 Legacy-System Maintenance](#67-formalize-legacy-system-maintenance)
  - [6.8 Data Classification and Asset Inventory](#68-classify-data-and-maintain-the-asset-inventory)
  - [6.9 Incident Response and Breach Notification](#69-establish-an-incident-response-and-breach-notification-plan)
  - [6.10 Privacy and Security Policies](#610-maintain-and-enforce-privacy-and-security-policies)
  - [6.11 Existing Security Controls](#611-maintain-existing-security-controls)
- [7. Additional Compliance Recommendation: PCI DSS](#7-additional-compliance-recommendation-pci-dss)
- [8. Recommended Implementation Priorities](#8-recommended-implementation-priorities)
- [9. Conclusion](#9-conclusion)
- [10. References and Attribution](#10-references-and-attribution)

## 1. Executive Summary

This project reviews Botium Toys' security posture using the fictional company scenario and its scope, goals, and risk assessment report. The review covers administrative, technical, and physical controls, together with selected PCI DSS, GDPR, and SOC-related best practices.

The source risk assessment assigns Botium Toys an overall risk score of **8/10 (high)**. It rates the potential impact of losing an asset as medium because asset dependencies are not yet well understood, while the risk of regulatory fines is rated high. The most significant gaps relate to unrestricted access to sensitive information, unencrypted customer and payment data, weak password security, missing backups and disaster recovery planning, and limited security monitoring.

| Assessment area | Yes | No | Total |
|---|---:|---:|---:|
| Security controls | 5 | 9 | 14 |
| PCI DSS best practices | 0 | 4 | 4 |
| GDPR best practices | 2 | 2 | 4 |
| SOC-related best practices | 1 | 3 | 4 |
| **Overall** | **8** | **18** | **26** |

The results are based on the information stated in the scenario. They are not evidence of a real-world audit, technical test, or formal compliance assessment.

## 2. Audit Scope and Objectives

### Scope

The scope covers the security program and assets managed by Botium Toys' IT department, including related internal processes and procedures.

### Assets in scope

- On-premises equipment used for business operations.
- Employee endpoints and peripherals, including desktops, laptops, smartphones, and remote-work equipment.
- Retail products held in the storefront and adjoining warehouse, including inventory sold online.
- Business and IT systems, including accounting, telecommunications, databases, security, e-commerce, and inventory management systems.
- Internet access and the internal network.
- Data retention and storage.
- Legacy and end-of-life systems requiring manual oversight.

### Objectives

1. Review the assets and risks described in the scenario.
2. Assess whether the listed security controls are currently in place.
3. Evaluate the selected PCI DSS, GDPR, and SOC-related best practices.
4. Identify control gaps and recommend prioritized improvements.

### Approach and limitations

The assessment is a document-based review of the fictional scenario and its risk assessment. The case is framed around the NIST Cybersecurity Framework, with particular emphasis on identifying, classifying, and understanding the business impact of assets. Each checklist item is marked **Yes** when the scenario indicates that the control or practice is in place, and **No** when it is absent or materially ineffective. A control that is only partially implemented is marked **No** where the missing elements prevent it from operating as intended.

No systems, configurations, policies, logs, or other operational evidence were independently inspected or tested. The results should therefore be treated as a learning exercise and an initial assessment, not as proof of compliance or control effectiveness.

## 3. Control Categories and Types

This file is an original, concise summary of the control concepts used in the Botium Toys audit project. It is based on the concepts introduced in the Google Cybersecurity Certificate course materials; it does not reproduce the course handout.

### 3.1 Control Categories

| Category | What it covers | Examples relevant to this project |
|---|---|---|
| **Administrative / Managerial** | Policies, assigned responsibilities, approval processes, and procedures that govern how people handle information and systems. | Least privilege, password policies, separation of duties, disaster recovery planning, data classification. |
| **Technical** | Technology-based safeguards that protect systems, networks, accounts, and information. | Firewalls, intrusion detection systems (IDS), antivirus software, encryption, password managers, backups. |
| **Physical / Operational** | Measures that protect facilities, equipment, and other physical assets or support their safe operation. | Door and facility locks, CCTV, fire alarms, sprinkler systems. |

A single security objective often depends on more than one category. For example, an access-control policy is administrative, while the permissions configured in an application are technical.

### 3.2 Control Types

| Type | Purpose | Example |
|---|---|---|
| **Preventive** | Reduce the likelihood that an unwanted event will occur. | Least-privilege access, firewall rules, physical access restrictions. |
| **Detective** | Identify suspicious activity or indicate that an incident may have occurred. | IDS alerts, CCTV footage, fire detection systems. |
| **Corrective** | Help restore systems, services, or data after an incident. | Backups and disaster recovery procedures. |
| **Deterrent** | Discourage unwanted actions by making an attack or violation less attractive. | Visible cameras, physical security measures, warning signage. |

Controls can serve more than one purpose. Their classification depends on how they are implemented and used.

### 3.3 Applying the Categories in This Audit

- **Administrative / Managerial:** address the weak access model, inadequate password requirements, lack of separation of duties, missing recovery planning, and unclassified data.
- **Technical:** address missing encryption, IDS, and centralized password management, while maintaining the firewall and antivirus controls already reported as present.
- **Physical / Operational:** maintain the reported locks, CCTV, and fire detection/prevention systems.

The [Controls Assessment Checklist](#4-controls-assessment-checklist) records whether each control is reported as present. The categories below provide context for interpreting those results; they are not a separate assessment of control effectiveness.


## 4. Controls Assessment Checklist

**Question:** Does Botium Toys currently have this control in place?

| Yes | No | Control | Explanation |
|:---:|:---:|---|---|
|  | X | Least Privilege | All employees can access internally stored customer data, regardless of their job responsibilities. Access should be limited to the information and systems each role requires to reduce unauthorized access and accidental or intentional data exposure. |
|  | X | Disaster recovery plans | No disaster recovery plan is currently in place. A documented plan is needed to restore critical systems and data after a disruptive event and to support business continuity. |
|  | X | Password policies | A password policy exists, but its requirements are weak and do not meet the minimum security expectations described in the risk assessment. The policy should be strengthened to reduce the risk of brute-force attacks and account compromise. |
|  | X | Separation of duties | The CEO manages day-to-day operations and payroll activities. Critical responsibilities should be distributed and independently reviewed to reduce the risk of fraud, misuse, and unauthorized financial changes. |
| X |  | Firewall | The company has a firewall configured to block traffic based on defined security rules. The rules should continue to be reviewed and maintained as the network changes. |
|  | X | Intrusion detection system (IDS) | No IDS is currently installed. Deploying one would help identify suspicious network activity and support timely investigation of potential intrusions. |
|  | X | Backups | The company does not maintain backups of critical data. A secure, regularly tested backup process is needed to support recovery from data loss, system failure, or a cyberattack. |
| X |  | Antivirus software | Antivirus software is installed on company devices and regularly monitored by the IT department. Continued monitoring and updates are necessary to maintain its effectiveness. |
|  | X | Manual monitoring, maintenance, and intervention for legacy systems | Legacy systems are monitored and maintained, but there is no regular maintenance schedule and intervention procedures are unclear. Because the control is only partially formalized, consistent oversight and response cannot be assumed. |
|  | X | Encryption | The scenario states that sensitive customer and payment information is not encrypted. Encryption should protect sensitive data at rest and in transit to reduce the risk of disclosure if systems or communications are compromised. |
|  | X | Password management system | No centralized password management system is in place. A managed password solution would support the use of unique, strong passwords and reduce password reuse and insecure storage. |
| X |  | Locks (offices, storefront, warehouse) | The offices, storefront, and warehouse have adequate locking mechanisms to help prevent unauthorized physical access to premises, equipment, and inventory. |
| X |  | Closed-circuit television (CCTV) surveillance | CCTV cameras are installed and operational at the company location. They can deter unauthorized activity and provide footage to support incident investigations. |
| X |  | Fire detection/prevention (fire alarm, sprinkler system, etc.) | The premises have functioning fire detection and prevention systems, including fire alarms and sprinklers, to help protect people, facilities, equipment, and inventory. |

## 5. Compliance Checklist

**Question:** Does Botium Toys currently adhere to this compliance best practice, based on the scenario?

### 5.1 Payment Card Industry Data Security Standard (PCI DSS)

| Yes | No | Best practice | Explanation |
|:---:|:---:|---|---|
|  | X | Only authorized users have access to customers' credit card information. | All employees can access internally stored data and may therefore be able to access cardholder information. Access is not restricted according to business need. |
|  | X | Credit card information is accepted, processed, transmitted, and stored internally in a secure environment. | Card information is processed and stored internally, but the scenario states that it is not encrypted and access is not appropriately restricted. The environment therefore cannot be considered adequately secured on the evidence provided. |
|  | X | Implement data encryption procedures to better secure credit card transaction touchpoints and data. | The company does not currently use encryption to protect customer credit card information, increasing the risk of exposure if data is accessed or intercepted. |
|  | X | Adopt secure password management policies. | Password requirements are weak, and no centralized password management system is in place. This increases the risk of compromised credentials and unauthorized access. |

### 5.2 General Data Protection Regulation (GDPR)

| Yes | No | Best practice | Explanation |
|:---:|:---:|---|---|
|  | X | E.U. customers' data is kept private and secure. | Broad employee access to internal data and the absence of encryption indicate that customer information is not adequately protected in the scenario. Encryption is one safeguard; it does not replace appropriate access controls and other risk-based security measures. |
| X |  | A plan is in place to notify E.U. customers in the event of a personal data breach. | The scenario states that a breach-notification plan exists. **Legal clarification:** the GDPR's 72-hour deadline applies, where required, to notifying the competent supervisory authority (Article 33). Affected individuals must be informed without undue delay when the breach is likely to result in a high risk to their rights and freedoms (Article 34). The plan should explicitly address both obligations. |
|  | X | Ensure data is properly classified and inventoried. | The company has an asset inventory, but the data held by those assets has not been classified according to sensitivity or confidentiality. |
| X |  | Enforce privacy policies, procedures, and processes to properly document and maintain data. | The risk assessment states that privacy policies, procedures, and data-management processes have been established and are enforced among IT staff and other relevant employees. Their consistent operation should be reviewed periodically. |

<a id="soc-related-best-practices"></a>

### 5.3 System and Organization Controls (SOC 1 / SOC 2) — Related Best Practices

| Yes | No | Best practice | Explanation |
|:---:|:---:|---|---|
|  | X | User access policies are established. | Appropriate access controls have not been implemented. Employees can access internal data regardless of their responsibilities, indicating that least privilege and separation of duties are not effective. |
|  | X | Sensitive data (PII/SPII) is confidential and private. | The scenario reports that sensitive personal information is not encrypted and that access is too broad. These weaknesses increase the risk of unauthorized disclosure. |
| X |  | Data integrity ensures that data is consistent, complete, accurate, and validated. | The risk assessment states that controls have been implemented to support data integrity. The specific validation methods are not described and should be verified during a more detailed review. |
|  | X | Data is available to individuals authorized to access it. | Data is accessible to all employees regardless of job responsibilities. Availability is therefore not sufficiently restricted to people with a legitimate business need. |

## 6. Security Audit Recommendations

The following actions address the main gaps identified in the checklist. Priorities are indicative and should be confirmed by management based on business impact, available resources, and implementation dependencies.

### 6.1 Implement Role-Based Access Control (RBAC)
**Priority: High**

Use role-based access control and least privilege to restrict access to systems and sensitive information. Require approval for access changes and review permissions regularly, especially for customer, payment, and administrative data.

**Rationale:** All employees currently have access to internally stored data, increasing the risk of unauthorized exposure and misuse.

### 6.2 Encrypt Sensitive Data and Reduce Payment-Data Exposure
**Priority: High**

Protect sensitive personal and financial information at rest and in transit. Review whether storing full payment card details is necessary; minimize retention and consider a suitable payment service provider or tokenization approach where feasible.

**Rationale:** The scenario states that sensitive customer and payment data is not encrypted. Reducing the amount of stored cardholder data can also limit exposure.

### 6.3 Strengthen Password Security and Introduce MFA
**Priority: High**

Update password requirements, encourage unique passwords, deploy a centrally managed password manager, and require multi-factor authentication for privileged accounts and access to sensitive systems.

**Rationale:** Existing password requirements are weak, and employees do not have a centralized password management solution. MFA provides an additional layer of protection against account compromise.

### 6.4 Establish Backup and Disaster Recovery Procedures
**Priority: High**

Create a documented disaster recovery plan and a regular backup strategy for critical systems and data. Protect backups from unauthorized access and ransomware, keep offline or immutable copies where feasible, and test restoration procedures. Define recovery time objectives (RTOs) and recovery point objectives (RPOs).

**Rationale:** The company has neither a disaster recovery plan nor backups of critical data, creating a significant business-continuity risk.

### 6.5 Enforce Separation of Duties
**Priority: High**

Separate the initiation, execution, and approval of critical financial activities. Payroll preparation and approval should involve different people, with independent review and appropriate access restrictions.

**Rationale:** The CEO currently oversees both day-to-day operations and payroll, concentrating control over a sensitive business process.

### 6.6 Implement Intrusion Detection and Alert-Review Procedures
**Priority: Medium**

Deploy an IDS to monitor network activity for suspicious patterns. Assign responsibility for reviewing alerts, documenting investigations, and escalating suspected incidents.

**Rationale:** Without an IDS, the IT department has fewer opportunities to detect potential network intrusions promptly.

### 6.7 Formalize Legacy-System Maintenance
**Priority: Medium**

Create a maintenance and review schedule for legacy systems. Document ownership, vulnerability review, patching or mitigation decisions, and intervention procedures. Track systems that have reached end of life and plan their replacement where possible.

**Rationale:** Legacy systems are monitored, but maintenance is not scheduled consistently and response procedures are unclear.

### 6.8 Classify Data and Maintain the Asset Inventory
**Priority: Medium**

Classify information by sensitivity (for example: public, internal, confidential, and restricted) and map classifications to the systems and assets that store or process it. Identify data owners and review the inventory periodically.

**Rationale:** The asset inventory exists, but the sensitivity of the data within those assets has not been established.

### 6.9 Establish an Incident Response and Breach-Notification Plan
**Priority: High**

Document how incidents are identified, reported, investigated, contained, and resolved. Include roles, escalation paths, evidence handling, communications, and recovery steps. Ensure that breach procedures distinguish between the GDPR obligations to notify the supervisory authority under Article 33 and to communicate with affected individuals under Article 34.

**Rationale:** A documented process supports a timely and consistent response. The company processes data relating to E.U. customers, so the plan must reflect the applicable notification requirements.

### 6.10 Maintain and Enforce Privacy and Security Policies
**Priority: Medium**

Assign owners to privacy and security policies, review them regularly, and make sure employees understand their responsibilities for data protection, access management, password security, and incident reporting. Provide periodic security awareness training.

**Rationale:** The risk assessment reports that policies and procedures exist. Regular review and awareness activities help ensure they remain relevant and are followed consistently.

### 6.11 Maintain Existing Security Controls
**Priority: Ongoing**

Continue to review and test the firewall, antivirus software, physical locks, CCTV, and fire detection and prevention systems. Document review dates, identified issues, and corrective actions.

**Rationale:** These safeguards are reported as implemented. Regular maintenance helps ensure that they continue to support the security of facilities, equipment, and business operations.

## 7. Additional Compliance Recommendation: PCI DSS

Because Botium Toys accepts, processes, transmits, and stores payment card information, it should determine the applicable PCI DSS scope and validation obligations for its payment environment.

Key areas for review include:

- Restricting access to cardholder data based on business need.
- Protecting stored payment card data and minimizing retention.
- Using strong cryptography to protect cardholder data transmitted over open, public networks.
- Maintaining secure systems and addressing vulnerabilities.
- Monitoring and testing relevant security controls.
- Applying strong authentication and access-management practices.

Management should confirm the applicable validation approach with its acquiring bank and payment partners and seek specialist guidance where appropriate. Encryption is important, but it does not by itself remove systems from PCI DSS scope or establish compliance. See the [PCI SSC FAQ on encrypted cardholder data and PCI DSS scope](https://www.pcisecuritystandards.org/faqs/1086/).

Reference: [PCI Security Standards Council — PCI DSS](https://www.pcisecuritystandards.org/standards/pci-dss/)

## 8. Recommended Implementation Priorities

### High priority

- Implement RBAC and least privilege.
- Encrypt sensitive personal and payment data; reduce unnecessary cardholder-data retention.
- Strengthen password security and introduce MFA for sensitive and privileged access.
- Establish backups and disaster recovery procedures.
- Enforce separation of duties for critical financial processes.
- Document incident response and GDPR breach-notification procedures.

### Medium priority

- Implement an IDS and define alert-review procedures.
- Formalize legacy-system maintenance and intervention procedures.
- Classify data and maintain the asset inventory.
- Review and enforce privacy and security policies.

### Ongoing

- Maintain, review, and test existing technical and physical safeguards.

## 9. Conclusion

The review identifies significant weaknesses in access management, data protection, authentication, and business continuity. Although Botium Toys has several useful technical and physical safeguards in place, the number and severity of gaps support the high risk rating in the source assessment.

The most urgent actions are to restrict access to sensitive information, protect customer and payment data, strengthen authentication, and establish reliable backup and recovery capabilities. These improvements would reduce the likelihood and impact of security incidents and provide a stronger foundation for GDPR and PCI DSS-related obligations.

## 10. References and Attribution

- **Course source material:** Google Cybersecurity Certificate, internal security audit activity — Botium Toys fictional scenario, scope/goals/risk assessment report, and control-categories reference. The course material is acknowledged but not reproduced verbatim in this repository.
- **GDPR:** [Regulation (EU) 2016/679, Articles 33–34](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng).
- **PCI DSS:** [PCI Security Standards Council](https://www.pcisecuritystandards.org/standards/pci-dss/).
- **NIST Cybersecurity Framework:** [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework).

---

*This is an independent student portfolio exercise based on a fictional training scenario. It is not an official Google assessment, a legal opinion, a PCI DSS assessment, or a certification of compliance.*
