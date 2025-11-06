# AWS Advanced Offensive Techniques  
**Deep-Dive Training for Red Teams, Incident Responders, and Cloud Security Engineers**

This training is focused on understanding how real attackers operate inside AWS environments, and how to detect, disrupt, and respond to them effectively. We move beyond the basics of IAM enumeration and public S3 buckets, diving into persistence, privilege escalation, lateral movement, stealth, and anti-forensics in modern cloud infrastructures.

The objective is to arm you with the knowledge required to operate confidently across offensive and defensive disciplines in AWS.

---

## Who This Training Is For

- Red Teamers and Offensive Security Engineers  
- Cloud Security Analysts and Detection Engineers  
- Incident Responders and DFIR Teams  
- Security Architects responsible for AWS environments  
- Anyone who wants to understand AWS threats **beyond theory**

---

## Learning Outcomes

By the end of the training, participants will be able to:

1. **Assess AWS environments from an adversarial mindset.**  
2. **Identify and exploit misconfigurations** in IAM, STS, Lambda, ECS, CloudFormation, and other core services.  
3. **Establish advanced persistence** inside AWS accounts in ways that are resilient to key rotation and incident response.  
4. **Perform stealthy credential harvesting and privilege escalation** with minimal logs and telemetry.  
5. **Detect attacker behavior in logs** and generate **detection use cases** that map to MITRE ATT&CK for Cloud.  
6. **Develop automated response playbooks** to contain and evict adversaries in real environments.

---

## Topics Covered

### 1. Cloud Threat Model  
Understanding the AWS shared responsibility model, trust boundaries, identity layers, and the modern attack surface.

### 2. IAM Abuse & Privilege Escalation  
Token hijacking, `sts:AssumeRole` manipulation, cross-account pivoting, IAM policy backdoors, adversarial use of IAM Identity Center, and policy misconfigurations.

### 3. Persistence in AWS  
Subtle and durable persistence mechanisms across:
- IAM
- Lambda layers
- CloudTrail behavior
- ECR / ECS task role persistence
- EventBridge backdoors
- Access Analyzer blind spots

### 4. Lateral Movement in Cloud  
Enumerating effective attack paths, service-role chaining, shadow organizations, and multi-region exploitation.

### 5. Cloud Anti-Forensics  
Log evasion, S3 control plane stealth, GuardDuty suppression, and avoiding common IR workflows.

### 6. Detection & Response  
Turning raw telemetry (CloudTrail, VPC Flow, RDS/Mongo audit, GuardDuty, custom app logs) into:
- Detection rules
- Incident playbooks
- Automated investigative workflows

---

## Format

- **Hands-On** — real AWS environment (no simulations or screenshots).  
- Focus on **repeatable attack chains**, not one-off tricks.  
- Each technique is paired with:
  - How to exploit it
  - How to detect it
  - How to respond to it

---

## Prerequisites

- Basic familiarity with AWS console and CLI  
- Foundation in security operations or offensive methodologies  
- Recommended: Active access to a personal AWS account or lab environment

---

## Deliverables

- Training slides and reference diagrams  
- Attack & detection code examples  
- AWS lab environment instructions  
- Detection use case templates  
- Response playbook templates

---

## Contact & Booking

For private training, consulting engagements, or conference workshops:


