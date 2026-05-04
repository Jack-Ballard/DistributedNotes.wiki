# Section 7: Security

## 7.1 Attack Surfaces

Every component of a distributed system is an attack vector. A system is only as strong as its weakest link.
* **Connection (Man-in-the-Middle):** attacker sits between client and server; intercepts or modifies messages. Traffic passes through many devices so MITM is harder to detect.
* **Server:** compromised OS, third-party libraries, exposed services, data storage, other software on the server machine
* **Client:** OS-level attacks, malicious software, physical access. Always assume the client has the **lowest trust**
* **Physical/Social:** keyloggers, USB devices, phishing, social engineering, blackmail
**Key principle:** never allow clients to perform actions the server should control. Do not trust data from clients without validation.
_Lecture 13_

## 7.2 STRIDE Threat Model
Use STRIDE to systematically identify threats. For each component in the architecture, consider each of the six threat types.

Letter | Threat | Example | Defence
-- | -- | -- | --
S | Spoofing | Fake identity to access system | Authentication (passwords, tokens, certs)
T | Tampering | Modifying data in transit or at rest | Integrity checks, digital signatures, HTTPS
R | Repudiation | Denying having performed an action | Logging, audit trails, digital signatures
I | Information Disclosure | Exposing private data; eavesdropping | Encryption (TLS), access control, minimal data exposure
D | Denial of Service | Overloading server to deny access | Rate limiting, firewalls, DDoS mitigation, load balancing
E | Elevation of Privilege | Low-privilege user gains admin access | RBAC, principle of least privilege, authorisation checks

_Lecture 13_
## 7.3 DREAD Risk Model
Use DREAD to rate the severity of each identified threat (1 = low, 2 = medium, 3 = high). Total ≥12 = high risk, ≥8 = medium risk.
* **D — Damage potential:** how severe if exploited? (1 = trivial, 3 = run code as admin)
* **R — Reproducibility:** how easy to reproduce? (1 = difficult, 3 = works every time)
* **E — Exploitability:** skill needed? (1 = expert, 3 = novice programmer)
* **A — Affected users:** how many are impacted? (1 = few, 3 = all users)
* **D — Discoverability:** how easy to find? (1 = obscure, 3 = commonly used functionality)
_Lecture 13_

## 7.4 Threat Trees
A threat tree is a diagram with a high-level threat as the root and sub-threats as branches. Leaf nodes are specific attacks. Used to visualise all paths to a threat and prioritise countermeasures.

## 7.5 Architectural Security Best Practices
* Layered architecture: each layer provides a trust boundary; data is validated as it crosses boundaries
* Principle of least privilege: server should not do more than it needs; users should have only the permissions they need
* Server isolation: keep database server off the public internet; allow only trusted application tier connections
* Input validation: never trust client-supplied data; validate everything server-side
* Logging and monitoring: AI/human monitoring to spot unusual activity
* Penetration testing: white-hat hackers test the full system; bug bounties encourage disclosure
* Separate concerns: key management separate from application logic (Key Management Service)
_Lecture 13_
