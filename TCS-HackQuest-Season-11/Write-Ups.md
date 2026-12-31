# TCS HackQuest – Round 1 Write-up

**Author:** Manoj  
**Background:** Final-Year Computer Science Student | Cybersecurity Enthusiast | MCA  
**Location:** Bengaluru, India  
**Focus Areas:** Web Security, Vulnerability Research, Bug Hunting, and CTFs  

## Introduction

Hi! I'm Manoj, a final-year Computer Science student from Bangalore with a strong interest in cybersecurity, particularly web security and vulnerability research.

I participated in TCS HackQuest – Round 1, a six-hour cybersecurity challenge that tested participants across different areas of security. Given my interest in web application security and bug hunting, I was particularly excited about the web-based challenges.

The competition ran from 10:00 AM to 4:00 PM IST, followed by a separate reporting window.

By the end of the round, I had successfully completed 11 challenges, earning 2,700 points.

The challenges covered a variety of concepts, including:

- Web application vulnerabilities
- JWT authentication and authorization flaws
- Client-side security weaknesses
- Cryptography and encoding
- Network traffic analysis
- Digital forensics
- OSINT
- AI agent security and exposed secrets

Some challenges were straightforward once the right artifact or source file was inspected. Others required considerably more investigation, correlation, and patience.

This repository documents my approach, observations, and findings throughout Round 1.

## Challenge Summary

| Challenge | Category | Points | Status |
|---|---|---:|---|
| Identity Leak | Cryptography / Certificate Analysis | 100 | Solved |
| Click Bait | Malware Analysis / PowerShell | 100 | Solved |
| Spin Your Luck | Web Security / Business Logic | 100 | Solved |
| Blank Signature | JWT / Authentication | 100 | Solved |
| Secret Kickoff | Encoding / OSINT | 100 | Solved |
| Murphy's Echoes | Network Forensics | 300 | Solved |
| Birth of an Admin | API Security / Authorization | 300 | Solved |
| Ink Doesn't Lie | Cryptography / JWT Validation | 400 | Solved |
| The Forgotten Agent | Digital Forensics / AI Security | 500 | Solved |
| None Shall Pass | JWT / Cryptographic Misconfiguration | 500 | Solved |
| Open Source Secrets | OSINT | 400 | Incomplete |
| Grand-Theft-TukTuk | Web Security | 200 | Incomplete |

Total completed: 11 challenges

Total score: 2,700 points

## Solved Challenges

---

### 1. Identity Leak – 100 Points

**Category: Certificate Analysis / Information Disclosure**

The challenge described an approved request involving a trusted document that somehow exposed sensitive information outside an organization.

The provided attachment was a ZIP archive containing a certificate and its corresponding private key.

Initially, I considered investigating the private key, but the challenge description repeatedly emphasized the document itself.

I extracted the archive and inspected the certificate using OpenSSL:

```bash
unzip identity_leak_9e748d1aB6.zip
openssl x509 -in cert_9e748d1aB6.pem -noout -text
```

While inspecting the X.509 extensions, I noticed an unusual value under Netscape Comment.

The value appeared to be Base64-encoded data.

Decoding that string revealed the hidden information.

> **Key takeaway:** Sensitive information should never be embedded in publicly distributed certificate metadata. Certificate extensions are readable and can expose information to anyone who receives the certificate.

**Flag**

```text
HQ11{519f2daf78308f659ed42431edf7a9d3}
```

---

### 2. Click Bait – 100 Points

**Category: Malware Analysis / PowerShell**

This challenge involved a simulated phishing scenario in which a finance employee interacted with a fake browser verification page.

The downloaded archive contained another ZIP file, which included:

- A copy of the website.
- An analyst note.
- A PowerShell script named Verification_Tool.ps1.

The analyst note mentioned that the final execution stage had been disabled.

I decided to inspect the script statically rather than execute the suspicious content.

Inside the PowerShell file, I found an encoded variable named $encData.

The decoding function performed the following operations:

- Base64 decoding.
- XOR decryption.
- Conversion of the resulting bytes into readable text.

The XOR key was split across two different files.

One fragment was present in the PowerShell script:

```powershell
$s6f = "OTVjYg=="
```

The other was hidden in an apparently harmless CSS comment:

```css
x-content-hash: YjI5OQ==
```

Decoding both fragments:

```bash
printf 'OTVjYg==' | base64 -d
printf 'YjI5OQ==' | base64 -d
```

Combining the decoded fragments produced:

```
95cbb299
```

I then reproduced the XOR decoding operation using Python, without contacting the inactive command-and-control infrastructure.

The decrypted output contained another PowerShell snippet with the flag embedded in a comment.

> **Key takeaway:** Malware investigations often require correlating information across seemingly unrelated files. Static analysis can also reveal the behavior of suspicious scripts without executing them.

**Flag**

```text
HQ11{cf6429be1b03a1fa128b9ba65c821456}
```

---

### 3. Spin Your Luck – 100 Points

**Category: Web Security / Business Logic**

This challenge presented a spinning wheel with unlimited attempts.

Instead of repeatedly interacting with the interface, I inspected the JavaScript responsible for determining the outcome.

Inside /js/wheel.js, I found that the GRAND_JACKPOT segment existed but was disabled through the configuration:

```javascript
jackpotEnabled: false
```

The application also contained logic that removed jackpot segments from the available selection pool:

```javascript
const pool = config.jackpotEnabled
  ? segments.slice()
  : segments.filter((seg) => !seg.isJackpot);
```

This explained why the jackpot could never be reached through normal interaction with the wheel.

I then inspected the application's claim flow and discovered that it involved two API requests:

A request to /api/spins to obtain a spin ID.

A subsequent request to /api/claim-jackpot to submit the claimed outcome.

The important observation was that the application trusted client-provided outcome information rather than independently validating the result.

The server accepted the claim and returned the flag.

> **Key takeaway:** Security-critical business logic must be enforced server-side. Client-side restrictions should never be treated as authorization or proof of a legitimate transaction.

**Flag**

```text
HQ11{e655c7247d9e6fa49acecbc5850e2120}
```

---

### 4. Blank Signature – 100 Points

**Category: JWT / Authentication**

This challenge revolved around a login page and an authentication token.

After entering incorrect credentials, the application suggested checking the browser console.

There, I found the credentials:

```
cyberpunk / edgerunners
```

After logging in, I accessed /private and noticed that the application identified my account as a regular user.

I inspected the authentication cookie and found a JWT containing three segments:

```
HEADER.PAYLOAD.SIGNATURE
```

Decoding the payload revealed that the user's role was:

```json
{
  "role": "user"
}
```

The challenge title suggested investigating how the application handled missing signatures.

The vulnerability was that the application accepted modified token claims without requiring a valid cryptographic signature.

The role could therefore be changed to admin, and the resulting token was accepted despite having an empty signature segment.

After updating the token and refreshing the private page, the application recognized the modified identity and displayed the flag.

> **Key takeaway:** JWT verification must be performed correctly on the server. Applications should never trust user-controlled claims without validating the token's signature and expected algorithm.

**Flag**

```text
HQ11{8051e66c0f6ec4f5519991079e2ff21e}
```

---

### 5. Secret Kickoff – 100 Points

**Category: Encoding / Cryptography**

This challenge involved two individuals hiding the location of their football matches inside an email conversation.

After registering and logging in, I downloaded the provided secret-kickoff.mbox file.

I inspected the mailbox:

```bash
file secret-kickoff.mbox
sed -n '1,220p' secret-kickoff.mbox
```

The final email contained a sequence of decimal values followed by +C.

The description mentioned the breadth of an alphabet, which suggested multiplying the decimal values by 26.

After rounding the results to the nearest integer, I mapped the numbers to letters using A–Z.

The first decoded string was:

```
PLCQMBXZEYLOBXIOFADB
```

However, this did not appear to represent a meaningful location.

The +C suffix provided the next clue: a Caesar cipher shift of three positions.

Applying the shift produced:

```
SOFTPEACHBOREALRIDGE
```

I submitted this location through the challenge interface, which confirmed the answer and revealed the flag.

> **Key takeaway:** Challenge descriptions often contain multiple layers of hints. Combining mathematical transformations with classical cryptography can reveal the intended message.

**Flag**

```text
HQ11{d0f5293a0fef122a542354bf65c72643}
```

---

### 6. Murphy's Echoes – 300 Points

**Category: Network Forensics / Covert Communication**

This challenge involved investigating a PCAP file where sensitive information had supposedly been leaked despite outgoing packet contents being inspected.

The filename was:

```
Murphys_Echoes_b2D277751A.pcap
```

The title suggested investigating ICMP traffic.

I opened the capture in Wireshark and filtered the relevant packets:

```wireshark
ip.src == 10.8.0.7 && ip.proto == 1
```

Most of the traffic appeared unrelated.

However, I noticed a later group of fragmented ICMP-related packets with repeated payload content.

The payload itself did not appear to contain changing information, so I investigated the IPv4 header fields.

Two fields stood out:

- Identification
- Fragment Offset

A sequence of Identification values appeared to represent positions in the hidden message, while the corresponding Fragment Offset values represented character codes.

The first five decoded characters were:

```
HQ11{
```

This confirmed that the information was being carried through IPv4 header metadata rather than the visible packet payload.

I used tshark, sort, and awk to reconstruct the message from the supplied capture.

> **Key takeaway:** Network investigations should not focus exclusively on packet payloads. Protocol metadata and header fields can also contain information relevant to forensic analysis.

**Flag**

```text
HQ11{a1e4d27be4b9cba20829bb9904591403}
```

---

### 7. Birth of an Admin – 300 Points

**Category: API Security / Broken Authorization**

The challenge required starting with a guest account and investigating how the application exposed its administrative functionality.

The public JavaScript revealed guest credentials:

```
ctfplayer@hq.com / welcome123
```

After logging in, I received a regular user token.

However, accessing /secrets required administrative privileges.

I investigated the application's API documentation and service-discovery functionality.

One particularly interesting discovery was that the application exposed an older JSON-RPC method listing mechanism.

The deprecated method:

```
system.listAllMethods
```

revealed internal RPC methods that were not included in the normal method listing.

Among them were:

```
admin.getUserDetails
debug.getSessionToken
```

The investigation showed that sensitive administrative information was accessible through insufficiently protected RPC functionality.

The guest account could retrieve administrative account information, including an API key, and the exposed functionality could subsequently be used to obtain an administrative session.

This allowed access to the restricted /secrets page.

> **Key takeaway:** Hiding internal endpoints or deprecating API methods does not provide security. Every sensitive API operation must independently enforce authentication and authorization.

**Flag**

```text
HQ11{843deb2ed12ebae8741ec5caedc9817d}
```

---

### 8. Ink Doesn't Lie – 400 Points

**Category: Cryptography / JWT Validation / Digital Forensics**

This was one of the more interesting challenges because it required distinguishing genuine session records from forged ones.

The supplied artifact was a production cache export containing:

Encrypted session records.

A sealing keyring.

A JWT signing keyring.

The challenge explicitly warned that some records had been forged to look legitimate.

I started by examining the keyring entries and the encryption format.

The encrypted session records used an XOR-based sealing mechanism.

The keyring also exposed a portion of the encryption key, which provided an important starting point for understanding the encrypted data.

After examining the known structure of the encrypted records, I recovered the repeating XOR key.

The decrypted records contained JWTs, but identifying a valid JWT required another verification step.

I then examined the JWT signing keyring and used its signing key to validate the HMAC signatures of the decrypted tokens.

Five records claimed to belong to the same service account.

However, only one passed cryptographic signature verification.

The remaining records contained convincing-looking but invalid secrets.

The valid record belonged to:

```
session:55ed1040
```

Its associated secret was the actual challenge flag.

> **Key takeaway:** Decoding or decrypting data does not automatically establish authenticity. Cryptographic integrity checks are essential when investigating potentially manipulated records.

**Flag**

```text
HQ11{a6059966b3a23a8409bbfefd69f8e4ba}
```

---

### 9. The Forgotten Agent – 500 Points

**Category: Digital Forensics / AI Security / Incident Investigation**

This was one of the most investigation-heavy challenges I completed.

The scenario described a suspicious laptop activity followed by activity inside an AI platform several days later.

The deployment documentation was missing, but the relevant logs were still available.

The README specified that the flag consisted of four components:


```
Initial Process ID : Agent ID : Trust Boundary : Secret Value
```

This gave me a clear investigation structure.

#### Endpoint Investigation

I started with the browser download logs and found a suspicious installer:

```
msupdate_check.msi
```

I then examined endpoint process events and identified a PowerShell process launched by Chrome with an encoded command.

The initial process ID was:

```
41697
```

A later process had a different PID, but its parent was the original PowerShell process.

Since the challenge required the initial malicious process, I retained the original PID.

#### AI Gateway Investigation

Next, I moved to the AI gateway access logs.

I identified an external request using the legacy gateway to interact with agent AG-03.

Following the request ID into the agent execution history revealed:

```
Agent ID: AG-03
Agent Name: retrieval-assistant-v1
```

Interestingly, the deployment manifests for other agents were available, but the documentation for AG-03 was missing.

Despite that, the agent was still active.

#### Secret Access Investigation

The execution history revealed that the agent ran under a shared service identity:

```
svc-tool-worker-shared
```

It also invoked a tool named:

```
secret_fetch
```

The tool-call record identified the requested secret:

```
secret/prod/infra/model-signing-key
```

The trust-boundary label was:

```
TB-2
```

I verified its meaning using the supplied trust-boundary documentation.

Finally, I correlated the request ID with the Vault audit log and identified the returned secret value.

The investigation provided all four required components.

> **Key takeaway:** Modern security investigations increasingly involve correlating endpoint telemetry, gateway logs, agent execution histories, identity information, and secrets-management audit trails.

**Flag**

```text
HQ11{41697:AG-03:TB-2:MSK-2024-PROD-d513085b}
```

---

### 10. None Shall Pass – 500 Points

**Category: JWT / Authentication / Cryptographic Misconfiguration**

This was arguably the most challenging web security problem I solved during Round 1.

The application provided a guest login:

```
guest / guest
```

After logging in, I inspected the authentication cookie and found a JWT using the RS256 algorithm.

Since RS256 relies on asymmetric cryptography, modifying the payload without a valid signature should invalidate the token.

However, the application exposed additional functionality through an endpoint linked from its dashboard JavaScript.

I discovered a /jwt page that retrieved a public key from /key.

I inspected the public key and searched for a distinctive portion of its contents.

The search led me to the PyJWT documentation, where I found the same public key in an example that also included its corresponding private key.

This was the critical discovery.

The application was using a publicly documented demonstration key pair instead of a securely managed private signing key.

Consequently, the private key could be obtained from the documentation and used to produce signatures accepted by the application.

The original guest token contained a regular user identity.

The challenge's reference to "nobody" provided the clue for the modified identity.

After the identity and role changes were accepted by the application, the dashboard displayed the flag.

> **Key takeaway:** Cryptographic algorithms are only as secure as their key management. Using a publicly available private key completely undermines the security guarantees of an otherwise valid RS256 implementation.

**Flag**

```text
HQ11{b523c5ea721f3d036948ed35df228363}
```

## Challenges I Couldn't Complete

I also investigated two additional challenges but couldn't reach their final flags during the competition.

I have included them here because documenting incomplete investigations is just as important as documenting successful ones.

---

### 11. Open Source Secrets – 400 Points

**Category: OSINT**

The challenge provided an expired token-like value.

Decoding the payload revealed information associated with a user:

```json
{
  "user_id": 1,
  "username": "camy-anderson",
  "role": "user"
}
```

I used the username as the starting point for an OSINT investigation.

Searching across social platforms led me to a GitHub profile associated with the username:

```
camy-anderson
```

The profile contained a repository that appeared relevant to the challenge.

Unfortunately, I did not complete the subsequent repository investigation or recover the flag.

**Status: Incomplete.**

---

### 12. Grand-Theft-TukTuk – 200 Points

**Category: Web Security / Request Analysis**

The challenge presented a themed 403 Forbidden page.

The description contained two interesting clues:

"The Console Which Plays It Best"

A release in a location where midnight arrives first.

I started by investigating the User-Agent requirement.

Changing the User-Agent to values associated with gaming consoles, including PS5 and Xbox Series X, changed the page footer to:

```
Console Configured
```

This confirmed that the application was checking the supplied client information.

However, the page continued returning a forbidden response.

I then investigated the geographical and time-zone hints, including Kiribati and Pacific/Kiritimati.

I tested several possible request variations involving headers, URL parameters, cookies, and IP-related fields.

Unfortunately, I couldn't identify the remaining condition required to access the challenge.

**Status: Incomplete.**

## Final Thoughts

TCS HackQuest Round 1 was a genuinely interesting experience.

What I enjoyed most was the variety of problems. It wasn't just about finding a vulnerability and exploiting it. Several challenges required understanding how different components interacted and following evidence across multiple files, services, and logs.

A few personal highlights:

- Identity Leak: A quick reminder that even certificate metadata can become an information-disclosure issue.
- Spin Your Luck: A good example of why client-side business logic should never be trusted.
- Ink Doesn't Lie: One of my favorite challenges because it required distinguishing authentic records from convincing forgeries.
- The Forgotten Agent: A challenging investigation involving endpoint telemetry, AI infrastructure, and secrets management.
- None Shall Pass: Probably my biggest highlight. Discovering the reused private key was the turning point that made the entire challenge come together.

I finished the round with 11 successful challenges and 2,700 points.

Not every investigation resulted in a flag, but the incomplete challenges gave me a few more areas to explore and understand.

Overall, it was a long, tiring, and rewarding experience. More importantly, it reinforced something I enjoy about cybersecurity: sometimes the most important part isn't finding the vulnerability itself, but knowing where to look and how to connect the evidence.

Thanks for reading!
