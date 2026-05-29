# TorqueIQ — Privacy Policy

**Effective date:** 29 May 2026
**Last updated:** 29 May 2026

This Privacy Policy explains how TorqueIQ ("we", "us", "the app") collects, uses, and protects your personal data when you use the TorqueIQ mobile application. TorqueIQ is operated by Tommaso Li Vigni, an individual developer based in the United Arab Emirates.

We have written this policy in plain English. If anything is unclear, contact us at tommyop02@gmail.com.

## 1. What we collect

We collect only what we need to run the app.

**Account data**
- Email address — used to create your account and sign you in.
- Password — stored as a hashed, encrypted value by our authentication provider (Supabase). We never see or store your plaintext password.

**Vehicle and usage data you provide**
- Vehicles in your garage (year, make, model, engine, optional photo).
- Modifications you log (brand, name, cost, install date, power gains, notes).
- Service / maintenance entries you log (item, date, mileage, cost, notes).
- Fuel log entries (date, fuel type, amount paid, litres, mileage, notes).
- Per-vehicle settings (odometer unit, tire diameters).

**Photos**
- Photos you take or pick from your library to attach to a vehicle.
- Stored in our cloud storage provider (Supabase Storage) and visible only to you.

**Lookup history**
- Vehicle specs and modifications you look up via the in-app lookup features. These look-ups are processed through Anthropic's Claude API and the result is cached on our servers — keyed by the vehicle (not by your account) — so that other users who look up the same vehicle don't trigger an extra paid API call. The cache contains the response only, not any personal identifier.

**Diagnostic data (only if you opt in via the operating system)**
- If crash reporting is enabled, anonymised crash reports (device model, OS version, app state at crash) are sent to Sentry. These do not contain your email, password, photos, or fuel/service data.

**Purchase data**
- When you buy a subscription or a credit pack, Apple processes the payment. We do not see your payment card details. Apple shares a transaction identifier and the purchased product with our subscription provider (RevenueCat), which tells our backend what entitlements you have.

**What we do NOT collect**
- We do not collect your real name, postal address, phone number, location, contacts, browsing history outside the app, biometric data, or any data from your other apps.
- We do not use third-party advertising trackers.
- We do not sell your data to anyone, ever.

## 2. How we use your data

We use the data above only to:
- Provide the app's features (display your garage, run lookups, log fuel/service/mods).
- Authenticate you when you sign in.
- Process subscription and credit purchases.
- Diagnose crashes and improve stability (only via opt-in crash reports).
- Send essential service notices (e.g. account-related security messages). We do not send marketing emails.

## 3. Who we share data with

We use the following third-party processors. Each is bound by their own privacy policy and data-protection terms.

| Processor | Purpose | Where they process |
|-----------|---------|--------------------|
| Supabase (Supabase Inc.) | Authentication, database, file storage | US / EU (AWS regions) |
| Anthropic | Vehicle lookups via Claude API | US |
| RevenueCat | Subscription / IAP entitlement management | US |
| Apple | App Store payments | Per Apple's policy |
| Sentry (optional) | Crash diagnostics | US / EU |
| NHTSA (US government) | VIN decoding and recall checks (anonymous queries) | US |
| Wikipedia / Wikimedia Foundation | Public vehicle imagery (anonymous queries) | US |

We do **not** sell, rent, or trade your personal data to advertisers or data brokers.

## 4. International data transfers

Some of our processors are located outside the UAE (primarily the US and EU). When your data is transferred outside the UAE we rely on each processor's standard contractual safeguards and their own compliance with applicable data-protection laws (including UAE PDPL, EU GDPR, and UK GDPR where relevant).

## 5. How long we keep your data

- **Account and content data:** while your account exists.
- **On account deletion:** when you delete your account from within the app (Profile → Delete account), we permanently remove your profile, garage, fuel log, service log, mod log, vehicle photos, and any other content associated with your account. Backup copies are deleted on our provider's standard rolling backup cycle (typically within 30 days).
- **Lookup cache (non-personal):** kept indefinitely because it does not identify you. It contains only vehicle-specs results keyed by year/make/model.
- **Crash diagnostics:** Sentry's default retention (typically 90 days).

## 6. Your rights

Under UAE PDPL and applicable laws you have the right to:
- Access the personal data we hold about you.
- Correct inaccurate data (you can edit most data directly in the app).
- Delete your account and all associated data (via Profile → Delete account, or by emailing us).
- Export your data in a portable format.
- Withdraw consent at any time (note: this may prevent us from providing the app).
- Lodge a complaint with the UAE Data Office or your local supervisory authority.

To exercise any of these rights, contact tommyop02@gmail.com. We will respond within 30 days.

## 7. Children

TorqueIQ is not intended for children under the age of 13. We do not knowingly collect data from children under 13. If you believe we have inadvertently done so, contact us and we will delete it.

## 8. Security

We protect your data using industry-standard security practices, including:
- TLS encryption for all data in transit.
- Encryption at rest in our database and storage provider.
- Row-level security policies that restrict access to data so each user can only read their own.
- No exposure of payment card details to our systems.

No system is perfectly secure, but we work to keep the risk as low as practicable.

## 9. Changes to this policy

If we make material changes to this Privacy Policy we will notify you in-app and update the "Last updated" date above. Continued use of the app after a change means you accept the revised policy.

## 10. Contact

If you have any questions, complaints, or requests, contact us at:

**tommyop02@gmail.com**

Tommaso Li Vigni
United Arab Emirates
