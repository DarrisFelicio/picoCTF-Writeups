# Old Sessions

- **Category:** Web Exploitation
- **Point:** 100
- **Platform:** picoCTF

## 1. Challenge Description
Proper session timeout controls are critical for securing user accounts. If a user logs in on a public or shared computer but doesn’t explicitly log out (instead simply closing the browser tab), and session expiration dates are misconfigured, the session may remain active indefinitely.

This then allows an attacker using the same browser later to access the user’s account without needing credentials, exploiting the fact that sessions never expire and remain authenticated.

Your friend tells you to check out a new social media platform he built a few years ago. Although its still under development, he said the site is almost complete. He also mentioned that he hates constantly logging into sites, and so has made his page that 'once you login, you never have to log-out again'!

## 2. Reconnaissance
Upon accessing the web application, I created a dummy account to access the homepage. While inspecting the page source and navigating the site, I discovered a hint pointing to a hidden `/sessions` directory.

## 3. Vulnerability Analysis
By visiting the `/sessions` endpoint, the application carelessly exposed active session identifiers (cookies) for all users, including the administrator. This is a severe Information Disclosure vulnerability that directly leads to Session Hijacking, as session tokens are the only mechanism used by the server to verify a user's identity.

## 4. Exploitation
I copied the administrator's exposed session token from the `/sessions` page and injected it into my own browser to impersonate them.

Steps:
1. Registered a test account and logged in.
2. Navigated to the `/sessions` directory and found the active token belonging to the `admin` user.
3. Copied the admin's session token value.
4. Inspect the Web Page -> Storage tab -> Cookies.
5. Replaced my current `session` cookie value with the admin's token.
6. Refreshed the homepage. The server recognized the new cookie, authenticated me as the administrator, and revealed the flag.

## Flag:
picoCTF{s3t_s3ss10n_3xp1rat10n5_7139c037}

## Lesson Learned:
Session tokens must be kept strictly confidential and never exposed in the UI or easily predictable directories. Furthermore, sessions should have strict expiration policies (Absolute Timeout and Idle Timeout) implemented on the server-side to prevent old session tokens from remaining valid indefinitely.