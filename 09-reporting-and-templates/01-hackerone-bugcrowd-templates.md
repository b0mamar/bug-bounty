> 🧭 **Obsidian Navigation**: [[README|🏠 الرئيسية]] / [[09-reporting-and-templates/README|📝 التوثيق والتقارير]]

---

# 📋 نماذج تقارير احترافية جاهزة (HackerOne & Bugcrowd Report Templates)

> **الهدف**: نسخ وتعبئة التقرير باللغة الإنجليزية الرسمية لضمان سرعة الفحص (Triage) من فريق الأمان.

---

## 1. نموذج تقرير ثغرة BOLA / IDOR (Broken Object Level Authorization)

```markdown
**Title**: [BOLA/IDOR] Unauthorized access to sensitive customer data on `/api/v1/orders/{order_id}`

**Vulnerability Type**: Insecure Direct Object References (IDOR)
**Severity**: High (CVSS 7.5 - `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`)
**Endpoint**: `https://api.target.com/api/v1/orders/{order_id}`

### Summary
The endpoint `/api/v1/orders/{order_id}` fails to validate whether the requesting authenticated user owns the requested order resource. An authenticated attacker can access sensitive personal details, addresses, and payment receipts of any customer by changing the `order_id` parameter.

### Steps to Reproduce
1. Log in with Account A (Attacker) and note the session token.
2. Log in with Account B (Victim) and create an order (e.g., Order ID: `54321`).
3. Using Burp Suite or cURL, send the following request using Account A's token:

```http
GET /api/v1/orders/54321 HTTP/1.1
Host: api.target.com
Authorization: Bearer <ACCOUNT_A_TOKEN>
```

4. Observe the response: The server returns `200 OK` with Account B's full personal data.

### Proof of Concept (Response)
```json
{
  "order_id": 54321,
  "user_email": "victim@example.com",
  "shipping_address": "123 Main St, New York",
  "total_amount": "$450.00"
}
```

### Impact
Any registered user can enumerate all customer orders across the platform, violating customer privacy and GDPR/CCPA compliance.

### Remediation
Implement strict authorization checks at the database query level to ensure `WHERE order_id = :id AND user_id = :current_authenticated_user_id`.
```

---

## 2. نموذج تقرير ثغرة تجاوز التحقق بخطوتين (2FA Bypass)

```markdown
**Title**: [2FA Bypass] Complete authentication bypass via response manipulation on `/api/verify-otp`

**Severity**: Critical (CVSS 9.1 - `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`)
**Endpoint**: `https://target.com/api/verify-otp`

### Summary
The 2FA verification mechanism relies on client-side status handling without enforcing backend session constraints. By modifying the HTTP response from `{"success": false}` to `{"success": true}`, an attacker with valid credentials can bypass 2FA and access the user dashboard.

### Steps to Reproduce
1. Access the login page and enter victim credentials.
2. The application prompts for a 6-digit OTP code.
3. Enter an invalid OTP (e.g. `000000`) and intercept the response in Burp Suite.
4. Modify the response:
   - Change `400 Bad Request` to `200 OK`
   - Change `{"success": false}` to `{"success": true}`
5. Forward the response. Observe that the user is immediately redirected to `/dashboard` with full access.
```
