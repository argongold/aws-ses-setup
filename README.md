# AWS SES Configuration Steps

## 1. Choose a Region

SES is available in select regions. Pick one close to your users (e.g., `us-east-1`, `eu-west-1`).

## 2. Verify a Sending Identity

You need to verify either a domain or an email address.

**Option A — Verify a domain (recommended for production):**
```bash
aws ses verify-domain-identity --domain example.com --region us-east-1
```
This returns a TXT record token. Add it to your domain's DNS:
```
_amazonses.example.com  TXT  "returned-verification-token"
```

**Option B — Verify a single email address (quick testing):**
```bash
aws ses verify-email-identity --email-address sender@example.com --region us-east-1
```
Click the confirmation link sent to that address.

## 3. Configure DKIM (Domain Authentication)

```bash
aws ses verify-domain-dkim --domain example.com --region us-east-1
```
Add the 3 returned CNAME records to your DNS:
```
token1._domainkey.example.com  CNAME  token1.dkim.amazonses.com
token2._domainkey.example.com  CNAME  token2.dkim.amazonses.com
token3._domainkey.example.com  CNAME  token3.dkim.amazonses.com
```

## 4. Set Up SPF / Custom MAIL FROM (Optional but Recommended)

```bash
aws ses set-identity-mail-from-domain \
  --identity example.com \
  --mail-from-domain mail.example.com \
  --region us-east-1
```

Add DNS records:
```
mail.example.com  MX   10 feedback-smtp.us-east-1.amazonses.com
mail.example.com  TXT  "v=spf1 include:amazonses.com ~all"
```

## 5. Request Production Access (Move Out of Sandbox)

By default, SES is in **sandbox mode** — you can only send to verified addresses. To send to anyone:

```bash
aws sesv2 put-account-details \
  --production-access-enabled \
  --mail-type TRANSACTIONAL \
  --website-url "https://example.com" \
  --use-case-description "Sending transactional emails (order confirmations, password resets)" \
  --contact-language EN \
  --region us-east-1
```

This submits a review request to AWS (typically approved within 24h).

## 6. Create SMTP Credentials (If Sending via SMTP)

```bash
aws iam create-user --user-name ses-smtp-user
aws iam put-user-policy --user-name ses-smtp-user --policy-name ses-send --policy-document '{
  "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "ses:SendRawEmail", "Resource": "*" }]
}'
aws iam create-access-key --user-name ses-smtp-user
```

Convert the secret access key to SMTP password using the [AWS signing algorithm](https://docs.aws.amazon.com/ses/latest/dg/smtp-credentials.html), or generate credentials directly in the SES console.

SMTP endpoint: `email-smtp.us-east-1.amazonaws.com` (port 587/TLS).

## 7. Send a Test Email

**Via CLI (API method):**
```bash
aws ses send-email \
  --from sender@example.com \
  --destination '{"ToAddresses":["recipient@example.com"]}' \
  --message '{"Subject":{"Data":"Test"},"Body":{"Text":{"Data":"Hello from SES"}}}' \
  --region us-east-1
```

## 8. Set Up Notifications (Bounces & Complaints)

Create an SNS topic and subscribe to it, then configure SES:
```bash
aws ses set-identity-notification-topic \
  --identity example.com \
  --notification-type Bounce \
  --sns-topic arn:aws:sns:us-east-1:ACCOUNT_ID:ses-bounces \
  --region us-east-1
```

Repeat for `Complaint` and optionally `Delivery`.

---

**Summary of sequence**: Choose region → Verify domain/email → Configure DKIM → (Optional) Custom MAIL FROM with SPF → Request production access → Set up SMTP credentials or use API → Test send → Configure bounce/complaint notifications.
