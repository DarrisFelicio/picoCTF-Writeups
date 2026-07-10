# Crack The Gate 1

- **Category:** Web Exploitation
- **Point:** 100
- **Platform:** picoCTF

## 1. Challenge Description
We’re in the middle of an investigation. One of our persons of interest, ctf player, is believed to be hiding sensitive data inside a restricted web portal. We’ve uncovered the email address he uses to log in: ctf-player@picoctf.org. Unfortunately, we don’t know the password, and the usual guessing techniques haven’t worked. But something feels off... it’s almost like the developer left a secret way in. Can you figure it out?

## 2. Reconnaissance
Upon inspecting the page's HTML source code, I discovered an obfuscated comment left behind by the developer. By decoding the string using ROT13, the hidden message revealed a temporary backdoor mechanism: `NOTE: Jack - temporary bypass: use header "X-Dev-Access: yes"`.

## 3. Vulnerability Analysis
This challenge demonstrates a critical combination of two vulnerabilities: **Sensitive Information Disclosure** (leaving debug comments in the production environment) and **Authentication Bypass**. The web server blindly trusts the client-provided HTTP headers to grant administrative or developmental access without proper authentication validation.

## 4. Exploitation
I utilized Burp Suite to intercept the login authentication request and manually injected the hidden custom header to bypass the login gate.

Steps:
1. Opened the target website and inspected the page source (Ctrl+U) to find the obfuscated developer note.
2. Decrypted the note using CyberChef (ROT13) to reveal the custom HTTP header required for the bypass.
3. Configured the browser to route traffic through Burp Suite Proxy.
4. Attempted a dummy login and intercepted the HTTP POST request in Burp Suite.
5. Injected the custom header `X-Dev-Access: yes` into the HTTP request headers.
6. Forwarded the modified request to the server, which successfully bypassed the authentication phase and returned the flag.

## Flag
`picoCTF{brut4_f0rc4_7e5db33b}`

## Lesson Learned
Debug comments and developer notes must be aggressively stripped from the HTML source code before deploying an application to production. Furthermore, implementation of "backdoors" or header-based authentication bypasses for testing purposes should never exist in the production codebase, as they completely undermine the authentication architecture.