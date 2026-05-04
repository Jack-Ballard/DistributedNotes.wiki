# Section 8: Authentication, Authorisation & Cryptography

## 8.1 Authentication
**Authentication** answers: _Who are you?_ And _is it really you?_
* **Username + password:** most common. Password hashed server-side (never stored plaintext)
* **Two-factor authentication (2FA):** something you know + something you have (SMS code, authenticator app)
* **Certificates:** public/private key certificate issued by a trusted Certificate Authority
* **Biometrics:** fingerprint, face recognition
* **OAuth2:** delegate authentication to a trusted third party (Google, Microsoft, etc.). See below.

**Password Security**
**Hashing:** store a hash of the password, not the plaintext. The same input always produces the same output.
**Salt:** random data appended to password before hashing. Stored in DB alongside hash. Prevents rainbow table attacks by making each hash unique even for identical passwords.
**Pepper:** a server-wide secret appended to passwords before hashing. NOT stored in DB. Even if DB is stolen, the attacker must also find the pepper to crack passwords.

_Lectures 14–16_

## 8.2 0Auth2
**OAuth2** allows a user to authenticate with a third-party provider (e.g. Microsoft, Google) without giving your application their password. Your app gets a token representing the authorised user.

**OAuth2 Flow**
1. User clicks Login → your app sends user to the provider's authorisation endpoint
2. User logs in at provider → provider sends an authorisation code to your callback URL
3. Your app exchanges the code for an access token at the token endpoint
4. Your app uses the token to request user info from the provider's API
5. Token stored as a cookie (e.g. JWT Bearer token); used to keep user logged in statelessly

**Key benefit:** your app never handles or stores the user’s password. Reduces security liability significantly.
_Lab: Cryptography & OAuth2_

## 8.3 Authorisation
**Authorisation** answers: _Are you allowed to do this?_

Mechanism | How it works | Example
-- | -- | --
Access Control Lists (ACL) | User’s identity must appear in a list | List of allowed usernames per resource
Role-Based Access Control (RBAC) | User has a role; role grants permissions | Admin, Editor, Viewer roles in CMS
Capability-based | Access granted by possession of a token/capability | API key grants specific API access
Attribute-Based (ABAC) | Decision based on user attributes | Age >= 18 grants access; department = HR
Mandatory Access Control | System-enforced; e.g. security clearance levels | Military/government classifications

**In ASP.NET Core:** Identity is built from Claims. A Role is a special type of Claim. The [Authorize] attribute on a controller/action checks identity. Middleware can populate identity from a JWT token before the request reaches the controller.

**Impersonation:** server temporarily adopts the security context of the client to run a protected operation on the client’s behalf. Avoids having to check all client access rights manually.

_Lecture 14_

## 8.4 Cryptographic Hashing
One-way function. Same input always gives same output. Cannot be reversed. Used for: password storage, data integrity checksums.

**Required Properties**
* **One-way (preimage resistance):** cannot backtrack to plaintext from hash
* **Deterministic:** same input always produces same hash
* **Avalanche effect:** tiny change to input causes completely different hash
* **Collision resistant:** infeasible to find two different inputs with same hash
* **Fixed output size:** output always same length regardless of input length (e.g. SHA-256 = 32 bytes = 64 hex chars)

**Common Algorithms**
* **MD5:** broken — do NOT use for security; OK for checksums against unintentional corruption
* **SHA-1:** weak — avoid for new systems
* **SHA-256 / SHA-3:** current standard; use for passwords and data integrity

_Lectures 15–16_
## 8.5 Symmetric Encryption (AES)
Both parties use the same secret key. Fast and efficient but requires the key to be shared securely in advance.
* **AES (Advanced Encryption Standard):** block cipher; 128/192/256-bit keys. Current gold standard for symmetric encryption. Used in TLS after key exchange.
* **Cipher Block Chaining (CBC):** each block is XORed with the previous ciphertext block before encryption. Prevents patterns in plaintext from appearing in ciphertext.
* **Initialisation Vector (IV):** random value used for the first block in CBC. Change IV each time you use the same key.

**Advantages:** very fast. **Disadvantages:** key must be pre-shared; if the key is compromised, all messages are compromised; no support for key exchange between strangers.
## 8.6 Asymmetric Encryption (RSA)
Two different keys: a public key (encrypt only, can be shared freely) and a private key (decrypt only, kept secret). Allows strangers to communicate securely.

**How It Works (Bob and Alice)**
* Bob generates a public/private key pair
* Bob sends his public key to Alice (unencrypted)
* Alice encrypts her message with Bob’s public key and sends it
* Only Bob can decrypt it with his private key
* Eve intercepts the encrypted message but without the private key it is useless

**Digital Signatures**
Data signed with a private key; verified using the corresponding public key. Proves the message came from the holder of the private key and has not been tampered with.

**Advantage:** key exchange between strangers. Used in TLS handshake. **Disadvantage:** much slower than symmetric encryption. Solution: use asymmetric to exchange a symmetric session key, then use symmetric for the rest of the session.

_Lectures 14–16_

### 8.7 Certificates & TLS
An attacker can intercept the public key exchange and substitute their own key. To prevent this, public keys are signed by a trusted Certificate Authority (CA).

_Lectures 14–16_
