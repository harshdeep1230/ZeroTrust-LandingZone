# CloudMed Solutions: Zero Trust Azure Landing Zone Design

## 1. Company Overview
**CloudMed Solutions Inc.** is a healthcare technology firm providing the **MedConnect** platform for telemedicine, EMR management, and AI health analytics, the company handles highly sensitive Patient Health Information (PHI)

### Drivers for Zero Trust
* **Compliance:** Mandatory adherence to **HIPAA** for US, **GDPR** for EU, and **PIPEDA** for Canada
* **Security:** Traditional perimeter security is insufficient for global telehealth traffic


## 2. Governance and Identity
CloudMed utilizes a structured hierarchy to ensure policy inheritance 

### Management Group Hierarchy
* **Root Group**
    * **MG-CloudMed-Global**
        * **MG-Platform:** (Connectivity, Identity, and Log Management)
        * **MG-Production:** (MedConnect App, API, and Data tiers)
       

### Governance Model
* **Azure Entra ID:** All users must authenticate via Entra ID with **MFA** 
* **RBAC Strategy:** * *Healthcare Admins:* "Reader" roles only for clinical data

---

## 3. Network Architecture
CloudMed implements a **Hub-and-Spoke** topology to enforce micro-segmentation.

* **The Hub (Security Core):** Contains **Azure Firewall Premium** for traffic inspection, **Azure Bastion** for secure management, and **Private DNS**.
* **The Spokes (Workload Isolation):**
    * **App Spoke:** Web front-end.
    * **API Spoke:** Secure backend microservices.
    
* **Traffic Control:** All "East-West" (Spoke-to-Spoke) and "North-South" (Internet-to-Spoke) traffic is routed through the Firewall.

---

## 4. Zero Trust Controls
| Principle | Technical Implementation |
| :--- | :--- |
| **Verify Explicitly** | Identity-based authentication for every service-to-service call using Managed Identities. |

 

### Design Examples:
1. **Azure Private Link:** Ensures the SQL database has no public IP and is only accessible via a private endpoint in the Data Spoke.
2. **Azure Bastion:** Remove brute-force attacks.


---

## 5. Monitoring, Compliance, and Cost
* **Monitoring:** All resources stream logs to a centralized **Log Analytics Workspace**. 
* **Compliance Enforcement:** Azure Policy "Deny" effects prevent the creation of non-encrypted storage accounts or public IP addresses.
* **Cost Management:** **Azure Budgets** alerts triggered at 75% of the allocated monthly spend.

---

## 6. Conceptual Diagram

<img width="8192" height="1882" alt="Azure Tier Flow-2026-03-27-145702" src="https://github.com/user-attachments/assets/c3004140-6bfe-4a92-a131-24d5d7a41c9c" />


---

## 7. Summary and Recommendations
The design ensures that **MedConnect** is secure by default. A breach is always possible, we have layered security so that a compromise in the App tier cannot move laterally to the sensitive Data tier.

### Recommendations:
1. **Infrastructure as Code (IaC):** Use Terraform to deploy 
2. **Advanced Threat Protection:** Implement (SIEM) to automate incident response for telehealth session anomalies.
