# Part A: Understanding the CIA Triad

The CIA Triad — Confidentiality, Integrity, and Availability — is the foundational model used to evaluate and design security for any system. Every control, policy, or attack can be understood in terms of which of these three properties it protects or violates.

## Confidentiality
**Definition:** Ensuring that information is accessible only to those authorized to view it, and protected from unauthorized disclosure.

**Why it's important:** Without confidentiality, sensitive data (personal records, financial details, trade secrets) can be exposed to attackers, competitors, or the public, leading to identity theft, financial loss, or reputational damage.

**Real-world example:** The Equifax breach (2017) violated confidentiality when attackers accessed the personal and financial data of about 147 million people through an unpatched web application vulnerability.

## Integrity
**Definition:** Ensuring that data is accurate, complete, and has not been altered by unauthorized parties — and that any modification is detectable.

**Why it's important:** If integrity is compromised, decisions get made on falsified data — financial records can be manipulated, medical records altered, or software tampered with, all without obvious signs of intrusion.

**Real-world example:** The SolarWinds supply-chain attack (2020) violated integrity when attackers inserted malicious code into legitimate Orion software updates, which were then trusted and installed by thousands of organizations, including U.S. government agencies.

## Availability
**Definition:** Ensuring that systems, services, and data are accessible to authorized users whenever needed.

**Why it's important:** If systems go down — whether from attack, failure, or overload — organizations cannot function: hospitals can't access patient records, businesses can't process transactions, and critical infrastructure can stall.

**Real-world example:** The Colonial Pipeline ransomware attack (2021) violated availability when the company proactively shut down pipeline operations to contain a ransomware infection, causing fuel shortages across the U.S. East Coast.

## Comparison Table

| Aspect | Confidentiality | Integrity | Availability |
|---|---|---|---|
| Goal | Prevent unauthorized access/disclosure | Prevent unauthorized modification | Ensure continuous, authorized access |
| Common Controls | Encryption, access control, MFA | Hashing, digital signatures, version control, audit logs | Redundancy, backups, DDoS protection, failover systems |
| Attack Example | Data breach, eavesdropping | Data tampering, supply-chain attack | Ransomware, DDoS attack |
| Real-World Case | Equifax breach | SolarWinds attack | Colonial Pipeline attack |
| Impact if Violated | Privacy loss, identity theft, regulatory penalties | Loss of trust in data, faulty decisions, fraud | Operational downtime, financial loss, safety risk |
