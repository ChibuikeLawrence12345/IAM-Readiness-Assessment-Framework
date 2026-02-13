# IAM Readiness Assessment Framework – TechCorp Enterprises

## 7-Dimension Maturity Model & Gap Analysis Template

### Overview
This framework was developed to assess TechCorp Enterprises' IAM maturity across seven critical dimensions. It provides a structured methodology for evaluating current-state capabilities, identifying gaps, and prioritizing remediation efforts.

---

### The 7-Dimension Framework

| Dimension | Assessment Questions | Maturity Scale (1–5) |
|-----------|---------------------|---------------------|
| **1. User Lifecycle Management** | Is joiner/mover/leaver automated? Is HR the authoritative source? Are there orphaned accounts? | 1 = Manual, 5 = Fully automated with AI |
| **2. Access Control Mechanisms** | Is RBAC defined? Is SoD enforced? Is PAM deployed? Is MFA universal? | 1 = Static, 5 = Adaptive/risk-based |
| **3. Compliance & Governance** | Are certifications regular? Are audit logs readily available? | 1 = Reactive, 5 = Continuous/real-time |
| **4. System Integration** | Is there an app inventory? Are legacy systems managed? Is SSO adopted? | 1 = Silos, 5 = Unified fabric |
| **5. Cloud Services Integration** | Is cloud IAM consistent? Are SaaS apps governed? | 1 = Shadow IT, 5 = Centralized CIEM |
| **6. Enhanced User Experience** | What is SSO coverage? What are friction points? | 1 = High friction, 5 = Passwordless |
| **7. Strategy & Readiness** | Is there IAM governance? Funded roadmap? KPIs? | 1 = Ad hoc, 5 = Business-aligned |

---

### Gap Analysis Template

| Dimension | Current Score | Target Score | Gap | Priority | Remediation Steps |
|-----------|--------------|--------------|-----|----------|-------------------|
| User Lifecycle | 2 | 4 | 2 | High | Implement HR-driven automation |
| Access Control | 2 | 5 | 3 | Critical | Deploy PAM + adaptive MFA |
| Compliance | 3 | 4 | 1 | Medium | Automate certifications |
| System Integration | 2 | 4 | 2 | High | SCIM-enable top 50 apps |
| Cloud Integration | 1 | 4 | 3 | Critical | Deploy CIEM + cloud governance |
| User Experience | 2 | 4 | 2 | High | Roll out SSO + passwordless |
| Strategy | 2 | 5 | 3 | Critical | Establish steering committee |

---

### Usage
1. Score each dimension through stakeholder interviews
2. Document evidence and pain points
3. Calculate gaps and prioritize by risk/business impact
4. Develop remediation roadmap

**Deliverable:** TechCorp IAM Maturity Scorecard + Gap Analysis Report
