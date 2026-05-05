# Security & Cybersecurity


## Security Fundamentals

### Assets
Assets are the "things" we are trying to protect, consisting of people, property, and information.

### Threats
Threats are anything that represents potential harm to the company or its people. They can be intentional, unintentional, or bad business practices and cannot always be controlled.

### Vulnerability
A vulnerability is a weakness or gap in an organisation's protection efforts. Vulnerabilities can be exploited by threats to gain unauthorized access to an asset.

### Risk
Risk is the intersection of assets, threats, and vulnerabilities — the potential for loss, damage, or destruction of an asset because of a threat exploiting a vulnerability.


## Network Security Controls

### Firewall
A system that monitors and controls incoming and outgoing network traffic based on predetermined security rules.

### Web Proxy
An intermediary between the user's computer and the internet, providing anonymity and determining access to sites.

### Network Access Control (NAC)
Provides network visibility and access management through policy enforcement on devices and users of corporate networks.

### VPN (Virtual Private Network)
Extends a private network across a public network, enabling users to securely send and receive data across a shared public network.

### Email Filtering
A security solution that detects and blocks malware, phishing, and other threats delivered via email.

### Host Security Threat Detection and Prevention
Technology used to monitor and analyze a computer and the network packets on the computer's network interface.

### Intrusion Detection and Prevention Systems (IDS/IPS)
Network security threat detection and prevention technologies that examine network traffic flows to detect and prevent vulnerability exploits.

### Honeypots
A network-attached system set up as a decoy to lure cyber-attackers and to detect, deflect, or study hacking attempts used to gain unauthorized access to information systems.

### Defense-in-Depth
A strategy that defends a network against attacks using several independent methods in a layered approach. Multiple layers provide redundancy in the event a security control fails or a vulnerability is exploited. (Originally a military strategy meant to slow down an enemy's advance, buying time for defenders to detect, reposition, and repel the attack.)


## Attack Vectors

### Social Engineering
The psychological manipulation of people, with the end goal of tricking them into doing something they shouldn't — such as giving away confidential information.

### Malware
Malicious software that can take many forms; designed to disrupt, damage, and gain unauthorized access.

### Phishing
The act of sending emails that contain fraudulent information from a bad actor masquerading as a reputable entity, attempting to get the recipient to do something they shouldn't.

### Vishing
Similar to phishing, except it happens over the phone. Bad actors call and pose as a coworker or trusted institution — like a bank, supplier, or government agency — and obtain personal information by requesting the recipient "verify" information on file.

### Smishing
Using fake mobile text messages to trick people into downloading malware, sharing sensitive information, or sending money to cybercriminals.

### Botnet
A network of computers infected by malware that are under the control of a single bad actor, effectively forming an army of zombie computers.

### Distributed Denial of Service (DDoS)
Occurs when cybercriminals overload the resources of a website or system with data, making it unavailable to legitimate users.

### Advanced Persistent Threat (APT)
An ongoing set of stealthy and hidden attack processes and threats designed to infiltrate a system or network over an extended period.

### Ransomware
A type of malware that blocks access to computers or mobile devices, or encrypts electronic files, demanding a ransom payment to regain control of the data. Can be delivered through fake application updates, email attachments via phishing, or compromised websites.


## Identity & Access Management

### Authentication
Confirms your identity using something you have — a password, token, or biometrics.

| Factor | Description |
|--------|-------------|
| **Something you know** | A password — kept secret and known only to you |
| **Something you have** | A token — physical (e.g., YubiKey) or soft (e.g., Google Authenticator), unique to the user |

### Authorization
Grants access to data based upon the access required for the authenticated identity. It is recommended to follow the principle of **least privilege** — access to what is needed to accomplish the function of a job role and nothing more.

### Multifactor Authentication (MFA)
When a user must provide two or more pieces of evidence to verify their identity.


## Cryptography

### Cryptography
A method of writing data using a secret code to mask it so that only intended recipients can view it.

### Encoding (Obfuscation)
An alternative representation of data that does not transform the data and provides no confidentiality or access restriction.

### Encryption
A reversible way of making data secret so it can only be converted back to an understandable form with a known secret value.


## Data Governance Roles

Three distinct roles govern the handling and protection of data:

| Role | Responsibility |
|------|----------------|
| **Data Owner** | Determines the sensitivity of data and classifies it |
| **Data Steward** | Protects business data in accordance with the data owner's classification |
| **Data Custodian** | Manages the actual data and has direct information security responsibilities |

### Data Custodian Responsibilities
1. Identify requirements for the confidentiality, integrity, and availability of data
2. Establish the nature and extent of authorized access and use of data
3. Authorize specific individuals for access to data on a need-to-know basis
4. Authorize role-based access to data
5. Ensure accurate records are kept on authorizations
6. Check the validity and proper operation of protective measures and authorizations
7. Assist with internal and external audits
8. Ensure access is removed when it is no longer needed
