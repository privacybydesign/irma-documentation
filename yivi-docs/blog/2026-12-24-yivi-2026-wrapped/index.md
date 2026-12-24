---
slug: yivi-2026-wrapped
title: "Yivi Wrapped: our 2026 in numbers"
authors: [dibranmulder]
tags: [yivi, year-in-review, open-source, eudi-wallet, openid4vp, openid4vci, postguard]
---

*Strava tells you how far you ran and Spotify tells you what you listened to. We build in the open, so we can do the same for a year of Yivi: 2,313 merged pull requests, 9,058 commits and 21 app releases, and a wallet that went from IRMA-only to SD-JWT VC, mdoc and W3C credentials over OpenID.*

<!-- truncate -->

![Yivi Wrapped 2026: 2,313 pull requests merged, 9,058 commits, 1,009 issues closed and 21 Yivi app releases in the public repositories of the privacybydesign organisation.](./hero.svg)

Every number in this post comes from the public repositories of the [privacybydesign](https://github.com/privacybydesign) organisation on GitHub, counted from 1 January to 24 December 2026. Private repositories are left out, so the real totals are somewhat higher.

## A much busier year

In 2025 we merged 613 pull requests in public. This year it was 2,313, almost four times as many. Commits nearly tripled and we closed four and a half times as many issues.

![Bar chart comparing 2025 and 2026. Pull requests merged: 613 against 2,313, 3.8 times as many. Commits: 3,203 against 9,058, 2.8 times. Issues closed: 224 against 1,009, 4.5 times.](./year-over-year.svg)

The year started quietly. January went to the [post-mortem of 7 January](/blog/2026-jan-post-mortem) and to shipping [ID-cards and Dutch driving licences](/blog/2026-id-cards-driver-licenses). From April the pace picked up, with the [private beta of end-to-end OpenID support](/blog/2026-openid-full-support), and it stayed high. July and November were the two busiest months, each with around 380 merged pull requests.

![Bar chart of pull requests merged per month in 2026: January 52, February 39, March 68, April 176, May 241, June 180, July 379, August 203, September 137, October 213, November 383 and December 242 up to the 24th. Yivi 8.0 was released in June, 8.3 in September and 8.4 in November.](./monthly.svg)

## What we worked on most

If this were Spotify, these would be our most played artists. The list shows how much Yivi has grown beyond the wallet app: a business wallet and PostGuard take three of the five places.

![Ranking of the most active public repositories by merged pull requests in 2026: yivi-businesswallet 328, postguard 250, irmamobile 181, postguard-js 134 and irmago 133.](./top-repositories.svg)

In total, 60 public repositories had at least one pull request merged, and 17 new public repositories were created. Among them are [longfellow-go](https://github.com/privacybydesign/longfellow-go), the Go bindings behind our [zero-knowledge age verification work](/blog/zkp-age-verification-mobile), new issuers for diplomas, VOG certificates and PSD2 bank data, and a staging trust list based on ETSI TS 119 602.

And the top genres: we are still mostly a Go shop, with Rust (PostGuard) and Dart (the app and passport reading) close behind TypeScript.

![Ranking of languages by share of merged pull requests: Go 37 percent, TypeScript 16 percent, Rust 14 percent, Dart 12 percent, JavaScript 7 percent and Python 5 percent.](./languages.svg)

## Twenty-one app releases, and irmago 1.0

The Yivi app started the year at 7.13.0 and ends it at 8.6.1. In between sit 21 releases and the largest change to the wallet since the IRMA days.

![Version journeys in 2026. Yivi app from 7.13.0 to 8.6.1 in 21 releases, irmago from 0.19.2 to 1.7.2 in 19 releases, and vcmrtd from 3.4.1 to 5.4.0 in 14 releases.](./versions.svg)

Around the app, three things stand out. In February [all Privacy by Design issuers started to support SD-JWT VC](/blog/2026-sdjwt-all-issuers). In April [end-to-end OpenID support](/blog/2026-openid-full-support) entered private beta. And in June [irmago reached 1.0](/blog/2026-irma-cli-becomes-yivi), with the `irma` command becoming `yivi`.

### Every app release of the year

![Calendar of the 21 Yivi app releases of 2026 by month. January 7.13.0 and 7.13.1, February 7.13.2, March 7.13.3, April 7.13.4 and 7.13.5, none in May, June 8.0.0 and 8.1.0, July 8.1.1 and 8.1.2, August 8.2.0, September 8.2.1 and 8.3.0, October 8.3.1, 8.3.2 and 8.3.3, November 8.4.0, 8.5.0 and 8.5.1, December 8.6.0 and 8.6.1.](./releases.svg)

| Version | Date | What it brought |
|---|---|---|
| **7.13.0** | 13 January | [Email and phone number issuance inside the app](/blog/2026-jan-embedded-issuance) |
| 7.13.1 | 22 January | Fix for passports whose machine-readable zone starts with `PP` |
| 7.13.2 | 11 February | German as an app language |
| 7.13.3 | 9 March | Names with diacritics and non-binary sex read from passports and ID-cards |
| 7.13.4 | 1 April | PACE-CAM support and on-device text recognition in the F-Droid build |
| 7.13.5 | 22 April | Fix for reading German passports |
| **8.0.0** | 22 June | [A wallet independent of the IRMA schema](/blog/2026-yivi-8-0-crypto-agility), SD-JWT VC over OpenID4VCI and a redesigned credential card |
| **8.1.0** | 26 June | Unlocking the app with biometrics and a better QR scanner on Android |
| 8.1.1 | 14 July | A session link that opens a locked app always asks for the PIN |
| 8.1.2 | 22 July | Proof of work before an SMS code is sent, and fixes for sessions on a second device |
| **8.2.0** | 12 August | [Face verification for documents, screen reader support](/blog/yivi-app-update-august-2026) and revocation with Token Status Lists |
| 8.2.1 | 1 September | One unreadable credential no longer breaks the whole data tab |
| **8.3.0** | 22 September | [Online mdoc from issuer to verifier](/blog/yivi-8-3-mdoc) |
| 8.3.1 | 5 October | Fix for credentials with an empty photo |
| 8.3.2 | 14 October | [Driving licence categories shown as on the card](/blog/custom-attribute-rendering) and a more reliable document scanner |
| 8.3.3 | 16 October | Amounts shown as currency |
| **8.4.0** | 3 November | [W3C Verifiable Credentials and Open Badges](/blog/yivi-8-4-vcdm) |
| **8.5.0** | 24 November | Residence permits, French, a new "Need help?" flow and a broad round of security hardening, including a required screen lock |
| 8.5.1 | 30 November | Small changes to the help pages |
| **8.6.0** | 15 December | A new flow for adding a passport, ID-card or driving licence, and age attributes on one row |
| 8.6.1 | 23 December | A more reliable passport scan and a clearer message when the phone is offline during setup |

## A year of writing

We also wrote more than before. The blog grew by 22 posts from five authors, together about 50,000 words. That is roughly four hours of reading.

![Blog statistics for 2026: 22 posts, about 50,000 words, 5 authors and about 4 hours of reading. The five longest posts are the zero-knowledge proof post with 8,542 words, certified EUDI Wallets on open platforms with 5,478, the post-quantum gap with 5,141, the EU age verification security analysis with 4,232 and the trust levels post with 3,748.](./blog.svg)

The longest read by far is Ashwin Khan's report on [running zero-knowledge proofs for age verification on a phone](/blog/zkp-age-verification-mobile). Much of the rest followed the European Digital Identity Wallet as it moved from architecture to certification:

- [Why the European age verification app would be broken on day one](/blog/eu-age-verification-security-analysis)
- [How a wallet proves it is genuine: WIA, WUA and KA](/blog/how-do-we-know-a-wallet-app-is-genuine)
- [The post-quantum gap in the EUDI wallet ecosystem](/blog/post-quantum-gap-eudi-wallet)
- [What the Dutch certification schemes mean for a wallet provider](/blog/dutch-eudi-certification-schemes)
- [Whether a certified wallet can run on /e/OS, GrapheneOS or a Linux phone](/blog/eudi-certification-open-platforms)

## Thank you

These numbers are the work of a small team and of everyone who opened an issue, tested a beta, scanned a foreign ID-card for us or sent a pull request. Thank you.

All of it is open source. If you want to be part of next year's numbers, start at [github.com/privacybydesign](https://github.com/privacybydesign).

See you in 2027.
