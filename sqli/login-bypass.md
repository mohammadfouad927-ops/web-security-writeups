# Lab: SQL Injection Login Bypass

## 🎯 Objective
Bypass authentication using SQL injection.

## 🔍 Analysis
The login form sends user-controlled input directly to the backend query without proper sanitization.

This suggests a possible SQL injection vulnerability.

## 💥 Exploitation
I intercepted the login request using Burp Suite and modified the credentials as follows:

Username:
' OR 1=1--

Password:
anything

This payload manipulates the SQL query logic, making the condition always true.

The application logged me in successfully without valid credentials.

## 🛠 Tools Used
- Burp Suite (Interceptor)
- Web Browser

## 🧩 Key Takeaway
Improper handling of user input in SQL queries can allow attackers to bypass authentication.

## 🔐 Remediation
- Use parameterized queries (prepared statements)
- Avoid dynamic SQL queries
- Implement proper input validation