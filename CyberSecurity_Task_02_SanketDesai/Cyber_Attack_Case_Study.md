# Part B: Real-World Case Study — Colonial Pipeline Attack (2021)

## What happened?
In May 2021, Colonial Pipeline — operator of the largest fuel pipeline system in the United States — was hit by a ransomware attack carried out by the DarkSide ransomware group. Attackers gained initial access through a compromised VPN account that used a single-factor password (no MFA), which had been exposed in an earlier, unrelated data breach. Once inside, the attackers encrypted the company's IT systems and demanded a ransom. Although the ransomware only affected business/IT systems and not the operational control systems directly, Colonial Pipeline proactively shut down the entire pipeline as a precaution, fearing the infection could spread into operational technology.

## Which part of the CIA Triad was affected?
Primarily **Availability** — the pipeline, responsible for nearly half the fuel supply to the U.S. East Coast, was taken offline for several days, causing widespread fuel shortages, panic buying, and price spikes. Confidentiality was also affected secondarily, since the compromised VPN credentials stemmed from leaked password data.

## What was the impact?
- Pipeline operations halted for approximately six days.
- Fuel shortages and panic buying across multiple U.S. states.
- Colonial Pipeline paid a ransom of roughly 75 Bitcoin (about $4.4 million at the time) to obtain the decryption key, later partially recovered by the FBI.
- Triggered a U.S. federal emergency declaration and renewed national attention on critical infrastructure cybersecurity.

## How could it have been prevented?
- **Enforcing MFA** on the VPN account would likely have stopped attackers from using the leaked password alone.
- **Credential hygiene**: rotating/retiring old or unused VPN accounts and monitoring for credentials appearing in breach databases.
- **Network segmentation** between IT and operational technology (OT) systems, reducing the need for a full precautionary shutdown.
- **Regular patching and access reviews** to close off unused entry points.
- **Incident response planning** specific to ransomware, enabling a faster, more targeted containment response instead of a full operational shutdown.
