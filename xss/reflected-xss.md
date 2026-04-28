# Lab: Reflected XSS in Search Parameter

## 🎯 Objective
Exploit a reflected cross-site scripting (XSS) vulnerability in the search functionality.

## 🔍 Analysis
While testing the search feature, I noticed that user input is reflected directly in the response without proper sanitization or encoding.

This indicates a potential reflected XSS vulnerability.

## 💥 Exploitation
I intercepted the request using Burp Suite and modified the `search` parameter with the following payload:

<script>alert(1)</script>

After forwarding the request, the payload was executed in the browser, confirming the presence of a reflected XSS vulnerability.

## 🛠 Tools Used
- Burp Suite (Proxy & Interceptor)
- Web Browser

## 🧩 Key Takeaway
The application failed to sanitize or encode user input before reflecting it in the response.

## 🔐 Remediation
- Implement proper output encoding
- Validate and sanitize user input
- Use security libraries/frameworks that automatically handle encoding