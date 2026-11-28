# 💉 SQL Injection (Login Bypass) - OWASP Juice Shop

This repository contains a Proof of Concept (PoC) for a Critical SQL Injection vulnerability found in OWASP Juice Shop, allowing complete authentication bypass.

## 🎯 Vulnerability Details

*   **Target Application:** OWASP Juice Shop
*   **Vulnerable Endpoint:** `POST /rest/user/login`
*   **Vulnerability Type:** SQL Injection (Login Bypass)
*   **Severity:** 🔴 Critical
*   **CWE:** [CWE-89]
*   **OWASP Top 10:** A05:2025

## 📝 Description

The `email` parameter on the login form is not properly sanitized and is passed directly into a SQL query. By injecting a payload like `' OR 1=1 --`, the attacker forces the `WHERE` clause to always evaluate to `TRUE`, and the `--` comments out the password check. As a result, the server authenticates the user as the first record in the database (the administrator) without knowing the real password.

## 🚀 Proof of Concept (PoC)

The full PoC with step-by-step instructions and screenshots is available in the [SQLi_Login_Bypass_PoC.pdf] or [SQLi_Login_Bypass_PoC.doc] file in this repository.

**Payload used:**
```sql
' OR TRUE --
