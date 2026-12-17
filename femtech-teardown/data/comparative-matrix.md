# Comparative Matrix — Full Detail

Expanded version of the table in `REPORT.md` Section 3. Sourced from `sources.md`.

| App | Parent / HQ | Founded | Scale | Business model | HIPAA? | Other regulatory exposure | Headline incident | Date | Outcome |
|---|---|---|---|---|---|---|---|---|---|
| **Flo** | Flo Health Inc., UK | 2015 | ~80M MAU (Aug 2026); 380M+ downloads (Nov 2024) | Freemium/subscription; $1B valuation (2024) | No | None specific found | Shared pregnancy/health event data with Facebook, Google, analytics/marketing firms despite "never share" promise | Complaint Jan 2021, finalized June 2021 | FTC consent order — no fine; required affirmative consent, independent privacy review, third-party data destruction. "Anonymous Mode" shipped Sept 14, 2022 |
| **Clue** | BioWink GmbH, Berlin | 2013 | 15M+ users, 180 countries | Freemium/subscription; ~$10M total funding | N/A (EU) | GDPR — health data as special category | None found in this research | — | Public stance: would not comply with US subpoenas for health data |
| **Ovia Health** | Labcorp (acquired 2021) | ~2012 | ~10M employer-covered lives | B2B2C — employer/insurer-licensed benefit | No (as consumer app) | None specific found | Employers could view aggregated employee reproductive-health data (high-risk pregnancies, preterm births, return-to-work timing) | Reported April 2019 | No enforcement action found; disclosed via journalism (Washington Post) |
| **Natural Cycles** | Natural Cycles Nordic AB, Sweden | 2013 | Not disclosed numerically | Subscription + hardware integration | No | FDA De Novo Class II clearance (first contraceptive app); CE marked | None found | — | Passed Mozilla's 2022 privacy/security review (1 of 2 apps) |
| **Spot On** | Planned Parenthood Federation of America | ~2016 | Not disclosed | Free, nonprofit | No | None specific found | In-app browser leaked tracking data to Planned Parenthood's site via AB Tasty analytics | Flagged 2022 | Mozilla hands-on test score: 5/10; no regulatory action |
| **Glow / Eve** | Glow Inc. | 2013 | Not disclosed | Freemium | No | None specific found | Account-linking flaw exposed other users' health logs; password-reset flaw enabled account takeover | Identified 2016; settled Sept 2020 | California AG settlement over privacy/security design failures |
| **Premom** | Easy Healthcare Corp. | ~2015 | Not disclosed | Free, ad-supported | No | None specific found | Shared fertility/pregnancy data with Google and China-based analytics/marketing firms (AppsFlyer, Umeng) without adequate consent | Settlement announced May 17, 2023 | FTC + CT/OR/DC settlement — $200K total; barred from ad-sharing health data (2nd-ever HBNR case) |
| **Apple Health — Cycle Tracking** | Apple Inc. | Feature launched 2019 (iOS 13) | Platform feature, no separate user count | Bundled, no separate monetization | No (Apple not a covered entity here) | None specific found | None found | — | On-device storage; end-to-end encrypted iCloud sync |
| **Samsung Health** | Samsung Electronics | Platform feature | Platform feature, no separate user count | Bundled | No | None specific found | Privacy statement explicitly names reproductive/sexual health data; reported 2026 AI-training consent prompt | 2026 (unverified beyond initial reporting) | No incident; disclosure practice noted, AI-training claim unverified independently |
| **Oura Ring** | Oura Health, Finland/US | 2013 | Not disclosed | Hardware + subscription | No | None specific found | None found | — | One-way, consent-gated data export into Natural Cycles only (2022 integration) |

## Sidebar: the precedent-setting case outside this category

| App | Parent | Business model | Incident | Date | Outcome |
|---|---|---|---|---|---|
| **GoodRx** | GoodRx Holdings | Prescription discount service, ad-supported | Shared prescription/health-condition data with Facebook, Google, Criteo since 2017 despite "never share" promise | Settlement Feb 1, 2023 | FTC's first-ever Health Breach Notification Rule case — $1.5M penalty, permanent ad-sharing ban, separate $32M class-action settlement |

## Regulatory timeline referenced throughout the report

| Date | Event |
|---|---|
| 1996 | HIPAA enacted — covers "covered entities" (providers, insurers, clearinghouses) and business associates only |
| 2009 | FTC Health Breach Notification Rule finalized — covers personal-health-record vendors outside HIPAA |
| Aug 2018 | Natural Cycles receives FDA De Novo Class II clearance |
| Jan 2021 (complaint) / Jun 2021 (final) | FTC v. Flo Health |
| Sept 2020 | California AG settlement with Glow |
| Jun 2022 | *Dobbs v. Jackson Women's Health Organization* overturns *Roe v. Wade* |
| Aug 2022 | Mozilla Foundation publishes *Privacy Not Included* reproductive-health special report |
| Sept 2022 | Flo launches "Anonymous Mode" |
| Jan 2023 | Washington My Health My Data Act signed into law (effective March 31, 2024) |
| Feb 2023 | FTC v. GoodRx — first-ever HBNR enforcement |
| May 2023 | FTC v. Premom/Easy Healthcare — second-ever HBNR enforcement |
| Jun 2023 | Connecticut Data Privacy Act amendment passed (effective Oct 1, 2023) |
| Jul 2024 | FTC's amended Health Breach Notification Rule takes effect |
