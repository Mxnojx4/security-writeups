# JWT Authentication Bypass | TCS HackQuest Season 11

**Event:** TCS HackQuest Season 11  
**Category:** Web Security  
**Date:** 05 December 2026  
**Status:** Solved during Round 1

## TL;DR

The challenge demonstrated an authentication weakness involving JWT signature verification. By modifying the token's algorithm and claims, it was possible to create an unsigned token with an elevated role that the vulnerable application accepted.

## Vulnerability Analysis

- **Vulnerability:** Improper JWT signature validation
- **Root Cause:** The application accepted an unsigned JWT instead of enforcing cryptographic signature verification.
- **Security Impact:** Authentication bypass and unauthorized access to a protected resource.
- **OWASP Mapping:** OWASP Top 10, A07: Identification and Authentication Failures.
- **Affected Component:** JWT-based authentication and authorization.

## Initial Investigation

The login process returned a JWT, which was stored in the browser's cookies. Decoding it revealed a username and role claim. The next step was to check whether the server actually verified the token's signature.
The token contained three components:

1. Header
2. Payload
3. Signature

I inspected the token to understand how the application represented the user's identity and authorization role.

The payload contained user-related claims, including the username and role.

## Exploitation Approach

### Step 1: Inspect the JWT

I decoded the JWT header and payload to understand the token structure and identify the authorization claims.

### Step 2: Examine the Algorithm

The challenge involved the `alg` field in the JWT header.

I investigated whether the application correctly enforced signature verification or trusted the algorithm specified by the token itself.

### Step 3: Test Signature Validation

I modified the token in the authorized CTF environment, changing the algorithm to `none` and modifying the role claim.

The resulting token did not contain a valid cryptographic signature.

### Step 4: Verify Authorization

I replaced the original authentication token with the modified token and accessed the protected `/private` resource.

The modified token was accepted. Access to /private was successful even though the token had no valid signature. This confirmed the authentication bypass.
## Root Cause

The application failed to enforce proper JWT signature verification.

A secure implementation must not blindly trust the algorithm specified in an incoming JWT header. The server should enforce an explicitly configured signing algorithm and verify the signature before trusting any claims.

## Security Impact

If this weakness existed in a real application, an attacker could potentially manipulate JWT claims and gain unauthorized access to resources or functionality.

The actual impact would depend on the application's authorization checks and the privileges associated with the affected roles.

## Remediation

- Reject unsigned JWTs.
- Explicitly allow only approved signing algorithms on the server.
- Verify the JWT signature before trusting its payload.
- Validate issuer, audience, expiration and other required claims.
- Enforce authorization checks on the server for every protected resource.
- Add negative tests for malformed, unsigned and tampered JWTs.

## Lessons Learned

- Decoding a JWT does not prove that it is authentic.
- The server must verify the signature before trusting token claims.
- Authentication and authorization should be tested separately.
- JWT algorithm handling is an important part of API security testing.

## References

- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [PortSwigger: JWT Attacks](https://portswigger.net/web-security/jwt)
