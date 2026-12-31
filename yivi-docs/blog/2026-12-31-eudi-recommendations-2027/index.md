---
slug: eudi-recommendations-2027
title: "Three things EUDI Wallets need to get right in 2027"
authors: [dibranmulder]
tags: [eudi-wallet, post-quantum, crypto, security, mrtd, analysis]
---

*On 24 December 2026 every member state of the European Union should have offered its citizens a digital identity wallet. None of them had a certified one. We do not think that is a scandal. The wallet is complex to get right, its standards are still moving, and in 2026 the world shifted up two gears in AI and cybersecurity. This post is about the three things EUDI Wallets need to get right in 2027.*

<!-- truncate -->

## A deadline that everybody missed

Under eIDAS 2.0 every member state had to provide at least one European Digital Identity (EUDI) Wallet by 24 December 2026. On that day the European Commission's list of certified wallets [had no entries](https://startwithidentity.com/blog/2026-12-24-eu-digital-identity-wallet-deadline-arrives-with-no-certified-wallet-on-the-commissions-list/).

Germany launches on 2 January, at a lower assurance level than the regulation asks for. France, Denmark and Italy have national apps with real users and no certificate. The Netherlands still has to pass the law.

It is easy to read this as failure. We read it differently. There are three reasons why nobody made it.

**It is complex to get right.** A wallet at Level of Assurance high has to withstand attackers with the resources of a state. About twenty kinds of party have to work together, from issuers and verifiers to certificate authorities and certification bodies. The draft Dutch certification schemes alone count [24 documents, 1,065 pages and more than 1,100 requirements](/blog/dutch-eudi-certification-schemes).

**The standards are still moving.** The European rules for remote onboarding date from [April 2026](https://eur-lex.europa.eu/eli/reg_impl/2026/798/oj), eight months before the deadline. The Dutch certification schemes came out as drafts in November, and version 1 is planned for early 2027. A new version of the European list of agreed cryptography was in public review last summer. Nobody can certify a product against a target that moves.

**The world shifted up two gears.** In the last week of 2026 the American standards body NIST moved the end date of P-256, the elliptic curve under every EUDI credential, to 31 December 2027. That is eight years earlier than planned. German and French security agencies had already advised to move away from 256-bit curves, as a precaution, after AI-assisted research claimed faster attacks. According to [the PQC Handbook](https://pqchandbook.com/news/2026/elliptic-curve-advice/), the AI companies Anthropic and OpenAI each said in December that they had found weaknesses in some of the cryptography that protects the internet. No curve in use has been publicly broken. But the cryptography that the wallet was designed on is no longer the cryptography it can launch on.

So the late start is also a chance. A wallet that had launched on time would have launched on the assumptions of two years ago. We think 2027 is the year to get three things right:

1. [Make the wallet ecosystem post-quantum ready](#post-quantum-ready)
2. [Make onboarding secure and user-friendly](#onboarding)
3. [Learn from the rollouts around us](#rollouts)

## 1. Make the wallet ecosystem post-quantum ready {#post-quantum-ready}

**In short:** everything in the EUDI Wallet is signed with an algorithm that now has an end date. The ecosystem needs a calendar, a signature format that combines old and new, and an order in which to move.

### The clock moved in the last week of 2026

In August we wrote about [the post-quantum gap in the EUDI wallet ecosystem](/blog/post-quantum-gap-eudi-wallet). The argument was about two clocks that did not line up: the wallet was being built on classical cryptography while the rest of the internet was leaving it. One of those clocks has now jumped forward.

On 30 December 2026 NIST updated its page on [cryptographic algorithm transitions](https://csrc.nist.gov/projects/crypto-transitions). It gives this reason:

> Continued progress toward a cryptanalytically relevant quantum computer, along with cryptanalytic advances recently disclosed by U.S. frontier SI labs that affect traditional public-key algorithms, has made the migration to post-quantum cryptography (PQC) more urgent.
>
> *NIST, Cryptographic Algorithm Transitions, 30 December 2026*

The earlier NIST plan, which we cited in August, was to disallow elliptic curves and RSA after 2035. These are the new dates:

| When | What changes |
|---|---|
| Now | Elliptic curves smaller than 384 bits, including P-256 and Ed25519, are deprecated |
| After 31 December 2027 | Those curves are disallowed for new signatures and new keys. Verifying existing signatures stays allowed |
| After 31 December 2028 | RSA and elliptic curves of 384 bits and larger are deprecated |
| After 31 December 2032 | Quantum-vulnerable public-key algorithms are planned to be generally disallowed |

The post-quantum signature algorithms ML-DSA and SLH-DSA are acceptable in every period. NIST recommends ML-DSA-65 as the default.

![Timeline from 2026 to 2037. Under the NIST dates of 30 December 2026, ECDSA P-256 and Ed25519 are deprecated now and disallowed for new signatures after 31 December 2027. RSA and ECDSA P-384 are acceptable through 2028, deprecated from 2029 and planned to be disallowed from 2033. ML-DSA and SLH-DSA are acceptable throughout. A passport issued in January 2027 and signed with RSA or ECDSA is valid until January 2037. Other dates: ICAO expects issuers to be able to start signing with post-quantum algorithms from 2028, the EU roadmap asks for critical infrastructure on post-quantum cryptography by the end of 2030, and US Executive Order 14412 asks for post-quantum signatures on high-value federal systems by the end of 2031.](./timeline.svg)

NIST does not regulate the European Union. Its dates still matter here, for three reasons:

- **The EUDI baseline is P-256.** [HAIP 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html), the profile that wallets, issuers and verifiers implement, requires `ES256`. That is a signature over P-256. On the NIST calendar it has twelve months left.
- **The products follow NIST.** HSMs, secure elements and cryptographic libraries are built and validated against the NIST standards. Once an algorithm is disallowed there, a validated module can no longer offer it for new signatures.
- **Europe is moving in the same direction.** The member states agreed in their [roadmap](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) to move critical infrastructure "as soon as possible, no later than by the end of 2030". The draft of version 3 of the European [Agreed Cryptographic Mechanisms](https://certification.enisa.europa.eu/news/participate-public-review-new-draft-agreed-cryptographic-mechanisms-2026-06-02_en) gives vulnerable mechanisms an end date, such as 31 December 2033, according to [PQShield's summary](https://pqshield.com/enisa-publishes-draft-of-agreed-cryptographic-mechanisms-version-3/).

None of these dates appears in the design documents of the EUDI Wallet. That is the first thing to fix.

### Put post-quantum deadlines in the Architecture and Reference Framework

The [Architecture and Reference Framework](https://eudi.dev/latest/main/) (ARF) is the document that the whole ecosystem builds against. The implementing acts, HAIP and the national certification schemes all follow its design. It says which algorithms to use today. It does not say when those algorithms end, and neither do the documents that follow it.

The draft Dutch scheme does better than most. Requirement [6.5-CR-06](/edi-stelsel-certification/requirements/nl-p-03#6-5-cr-06) says that a product for level high "should be designed for cryptographic agility", so that algorithms can be replaced, "including migration to post-quantum or hybrid mechanisms", without a redesign. That is the right instinct. It still has no date in it.

A date is what makes a migration happen. An issuer cannot switch its signature algorithm before every verifier can check the new one. A verifier has no reason to build that check before an issuer uses it. Without a shared calendar everyone waits for everyone else.

We propose three dates, in this order:

1. **By the end of 2027, every wallet and every verifier can verify the new signatures.** Verification comes first, because it is software only and it unblocks everyone else.
2. **From 2028, new long-lived keys use the new signatures.** These are the keys of issuers, the access and registration certificates, and the keys that sign trust lists. Everything else chains up to them.
3. **By the end of 2029, no credential is issued with only a classical signature.** That leaves a year of margin before the European date for critical infrastructure.

The exact years are open for discussion. What we ask of the European Commission, the European Digital Identity Cooperation Group and, in the Netherlands, the EDI-stelsel is that there is a calendar at all, and that it is written into the ARF. From there the implementing acts, HAIP and the national schemes can take it over.

The certification schemes need one more thing: a rule for adding an algorithm to a certified product. If every new algorithm means a full re-evaluation, no calendar will be met.

### Adopt composite signatures now

The "new signatures" in that calendar need a format. Europe's own guidance says that ML-DSA should not be used on its own. It should be combined with a classical algorithm, so that an attacker has to break both.

A composite signature does exactly that. It is two signatures in one: a post-quantum one and a classical one, under a single algorithm name, with a single key. A verifier accepts it only if both halves are correct.

The IETF is standardising this for the formats that EUDI credentials use. [PQ/T Hybrid Composite Signatures for JOSE and COSE](https://datatracker.ietf.org/doc/draft-ietf-jose-pq-composite-sigs/) is a working group draft. Version 07 is dated 23 November 2026, and it defines five algorithms:

| `alg` | Post-quantum half | Classical half | ML-DSA size agreed in Europe |
|---|---|---|---|
| `ML-DSA-44-ES256` | ML-DSA-44 | ECDSA P-256 | No |
| `ML-DSA-65-ES256` | ML-DSA-65 | ECDSA P-256 | Yes |
| `ML-DSA-65-ES384` | ML-DSA-65 | ECDSA P-384 | Yes |
| `ML-DSA-87-ES384` | ML-DSA-87 | ECDSA P-384 | Yes |
| `ML-DSA-44-Ed25519` | ML-DSA-44 | Ed25519 | No |

The last column follows version 2 of the Agreed Cryptographic Mechanisms, which agrees on ML-DSA-65 and ML-DSA-87.

This is the right shape for the EUDI Wallet:

- **It fits the credentials we have.** An SD-JWT VC and an mdoc each have room for one algorithm and one signature. A composite keeps both formats as they are.
- **Verification is all or nothing.** A verifier supports the composite or rejects the credential. It cannot check the classical half and quietly skip the other.
- **It survives the NIST dates.** NIST writes that after signing with ECDSA is disallowed, "the algorithm can still be one component of a dual signature, as long as at least one other component algorithm is approved for signature generation".

It is also real work:

- **New keys.** The draft says that existing keys "MUST NOT be reused as a component of a composite key". Every issuer needs a new key pair, a new certificate and a new entry on the trust list.
- **Larger credentials.** An ML-DSA-65 signature is 3,309 bytes. An `ES256` signature is 64 bytes. That matters for QR codes, for flows over NFC and Bluetooth, and for batches of single-use credentials.
- **Agreement.** HAIP has to name at least one composite algorithm that every verifier must accept.

Our suggestion for that profile:

- `ML-DSA-65-ES384` as the baseline.
- `ML-DSA-65-ES256` where the hardware only supports P-256.
- `ML-DSA-87-ES384` for trust anchors and other keys that live for many years.

ML-DSA-65 is the size that NIST recommends as default. We prefer P-384 for the classical half because the BSI and ANSSI advised on 18 December to move from 256-bit curves to curves of at least 384 bits.

The draft is not a standard yet, and it expires on 27 May 2027 if no new version follows. That is a reason to start now. Implementations and interoperability tests are what move a draft forward. We built [Yivi 8.0 on a crypto-agile foundation](/blog/2026-yivi-8-0-crypto-agility) for this kind of change, and composite signatures are the first thing we want to use it for in 2027.

Two things stay open after this step. Encryption of the response to a verifier needs its own hybrid, with ML-KEM. And there is still no standard post-quantum replacement for zero-knowledge proofs and unlinkable credentials.

### The order: issuance and verification first, device binding second

When you show a credential, two signatures are involved. The issuer has signed the credential. Your wallet signs the presentation, with a key that the credential is bound to. That second signature is called device binding. The two do not have to move at the same time, and they should not.

**Start with issuance and verification.** The issuer signature lives as long as the credential, and the issuer key lives longer. Whoever can forge it can make a credential for anyone. It is also the easiest part to change: issuers sign in their own HSMs, verifiers check in software, and no phone hardware is involved. The same holds for everything else that is signed once and trusted for a long time: trust lists, access certificates, registration certificates, and the attestations that a wallet provider signs. The three dates above are about this step.

**Device binding comes after that.** A device binding signature is made over a fresh challenge and checked within seconds. A recording of it has no value later, so the risk only starts on the day a quantum computer exists. It is also the signature that depends on hardware, because the key has to sit in a secure component that supports the new algorithm.

**Apple and Android are making progress here.** Both platforms now offer ML-DSA for keys in the secure hardware of the phone:

| Platform | What is available | Since |
|---|---|---|
| Apple | CryptoKit supports ML-DSA-65 and ML-DSA-87, with private keys created in the Secure Enclave | iOS 26 |
| Android | Android Keystore supports ML-DSA-65 and ML-DSA-87 through the standard key API | Android 17 |

Apple writes in its [platform security guide](https://support.apple.com/guide/security/secc7c82e533/web) that "for quantum-secure authentication, developers can use ML-DSA-65 and ML-DSA-87". Google [writes about Android 17](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/) that applications can "leverage quantum-safe signatures entirely within the device's secure hardware". Both chose the two sizes that Europe agrees on.

That is good news, and it changes the picture we gave in August. It does not finish the job:

- **It only reaches new phones.** People keep a phone for years, so a wallet has to serve phones without ML-DSA for a long time.
- **A platform signature is not yet a composite.** Apple's [sample code for hybrid signatures](https://developer.apple.com/documentation/cryptokit/enhancing-your-app-s-privacy-and-security-with-quantum-secure-workflows) puts an ML-DSA signature and a classical signature after each other. That is not the format of the IETF draft. Wallet builders have to test whether keys in the phone can produce the composite that verifiers will expect.
- **Certification does not change.** Whether the hardware of a phone is good enough to hold the keys of a wallet at level high was an open question with P-256. A new algorithm does not answer it.

**Wallet providers have to make their remote HSM quantum-safe.** This is why the remote HSM matters. In the architecture that the Dutch scheme describes, the keys for device binding are not in the phone. They are in an HSM at the wallet provider. In EUDI terms that HSM is the WSCD, the secure cryptographic device of the wallet, and the software that controls it is the WSCA. An upgrade there reaches every user at once, whatever phone they have. It has four parts:

- **The HSM.** It has to create, hold and use ML-DSA or composite keys, in a certified configuration. Certifying HSM firmware takes time, so wallet providers have to ask their vendors for dates now.
- **The signing protocol.** The protocol with which a user authorises a signature in the HSM is built for ECDSA today. The post-quantum half needs its own design, with the same guarantee that only the user controls the key.
- **The attestations.** The wallet provider signs attestations about the wallet and its keys. Those are issuer signatures, so they belong to the first step.
- **The link between the phone and the HSM.** The user authenticates to the wallet provider with a key in the phone and a PIN. On phones with iOS 26 or Android 17 that key could move to ML-DSA once the protocol allows it. On older phones it stays classical.

"After that" should still have a date. Under the NIST dates a P-256 signature on its own is disallowed after 2027, while P-256 as one half of a composite stays allowed. Every wallet provider should have a dated plan for its HSM in 2027.

### What cannot wait: the ecosystem

The order above is about implementation. The decisions that make it possible are needed now, and no single issuer, verifier or wallet provider can take them alone:

- **The profile.** HAIP has to name the composite algorithms that every verifier must accept.
- **The trust infrastructure.** The profiles for trust lists, access certificates and registration certificates have to allow composite keys.
- **The transition.** Old and new credentials will exist side by side for years. The specifications have to say how a wallet, an issuer and a verifier announce what they support, and what happens when a verifier cannot check the new signature yet.
- **Certification.** The schemes have to say which version of the Agreed Cryptographic Mechanisms applies, and how a certified product adds an algorithm without a full re-evaluation.
- **The calendar.** See above.

These questions take the longest to settle, because many parties in many member states have to agree. Device binding can come second. The ecosystem questions have to be on the table in the first months of 2027.

## 2. Secure and user-friendly onboarding {#onboarding}

**In short:** the wallet is only as trustworthy as the way people get into it. The identity documents need quantum-safe signatures, every document needs a PIN, and until then there has to be a counter.

Onboarding is the moment at which a person gets their identity into the wallet. In EUDI terms that identity is the PID, the person identification data that the government issues. Onboarding has to be secure, because every credential and every login afterwards rests on it. It has to be user-friendly, because a wallet that people cannot get into does not get off the ground.

The onboarding factor proposed for the Dutch PID is the identity document together with its PIN. We agree with that choice. It needs three things to work for everyone.

### Quantum-safe identity documents

In most remote onboarding flows the source of the identity is the chip in a passport, an ID-card or a driving licence. If the signature on that chip can be forged, the wallet on top of it cannot be at level high, whatever the wallet itself does.

#### Ten-year documents signed with RSA and ECDSA

The data on the chip is signed by the issuing state. A verifier checks that signature in a step called Passive Authentication. The signatures are RSA or ECDSA today.

ICAO, the organisation behind the passport standard, knows this is a problem. One of its experts [put it like this](https://id4africa.com/2026/files/PS3-S2-1-ICAO-FINAL.pdf) in May 2026:

> The threat to ICAO PKI is urgent, especially considering 10-year validity of eMRTDs being issued / signed now.

The same presentation says that breaking Passive Authentication "would affect a State's entire issuing system". The convener of the responsible ISO working group gave the roadmap at the [ICAO TRIP symposium of 2026](https://www.icao.int/sites/default/files/Meetings/TRIP2026/Presentations/R-Rajeshkumar_Preparing-for-Quantum-safe-Travel-Document-Ecosystems.pdf): the specifications should be ready in 2027, so that issuers can start to sign with both classical and post-quantum algorithms from 2028.

Put that next to the NIST dates. A passport issued in January 2027 is valid until January 2037. If the first quantum-safe documents appear in 2028, classical-only documents stay in circulation until 2038. That is five years after the date on which NIST plans to disallow the algorithms that sign them.

#### What we recommend

**Start the design in 2027 and issue as soon as the specification allows.** In the Netherlands this is work for RvIG, for passports and ID-cards, and for the RDW, for driving licences. Every month of delay adds a month of documents that stay valid for ten years.

**Sign with more than one post-quantum algorithm.** The ISO presentation tells the story of SIKE, a post-quantum candidate that was broken in about an hour on an ordinary computer in 2022. It uses that story to explain why issuers want a fallback. Under the new dates the classical signature is the first one to go, so the fallback has to be a second post-quantum algorithm from a different family. We recommend ML-DSA, which is based on lattices, together with SLH-DSA, which is based on hash functions. If one of them fails, the documents in the field can still be verified with the other, and nobody has to recall ten years of passports.

**This is possible without a new chip.** The signatures are made when the document is produced. The chip only stores them, so it needs no new computing power. The structure on the chip can hold several signatures, and that is one of the options ICAO is studying. The cost is memory and reading time: an ML-DSA-65 signature is 3,309 bytes, and an SLH-DSA signature at the lowest level that Europe agrees on is 16,224 bytes. With the certificates this adds tens of kilobytes to the chip.

**Solve the downgrade problem in the open.** If a document can carry three signatures, an attacker who breaks the classical one will make a document that carries only that one. A verifier has to know which documents must have post-quantum signatures. The ISO presentation calls this "still a work in progress". Until it is solved, a PID provider can apply its own rule: every signature that is present must verify, and a document issued after the national cut-over date must carry the post-quantum ones.

**Do not wait for ICAO where the Netherlands decides for itself.** The login function on the Dutch ID-card and driving licence, the part that the PIN protects, belongs to the Dutch eID scheme. Its cryptography can be renewed on a national timetable.

The protection against cloning and the secure channel to the chip are harder. There the chip itself has to compute with post-quantum algorithms, and that takes new chips. It is one more reason to start the design in 2027.

### A PIN on every document, with the same processes for all three

The draft Dutch scheme is explicit about the PIN. Requirement [ISS-5.3-09](/edi-stelsel-certification/requirements/nl-p-04p-part-1#iss-5-3-09) says that the PID provider completes the identity check "only after the chip of the identity document has confirmed successful verification of the document PIN". The reason is in the guidance: without the PIN, "mere possession of the document" would be enough to get a PID.

The problem is that the three Dutch documents do not offer a PIN in the same way. This is the situation [according to DigiD](https://www.digid.nl/inlogmethodes/identiteitsbewijs) and [the RDW](https://www.rdw.nl/het-rijbewijs/over-het-rijbewijs/identificeren-met-het-rijbewijs):

| Document | Login function with PIN | How the holder gets the PIN |
|---|---|---|
| ID-card | Cards issued from 13 March 2021 | A letter from DigiD within five working days after collecting the card |
| Driving licence | Licences issued from 26 May 2018 | Since 1 July 2023 a letter after collecting the licence. For older licences the holder requests a PIN and pays 3.50 euro |
| Passport | None | Not applicable |

DigiD lists the ID-card and the driving licence as the documents to log in with. The passport is not among them.

There are more differences. Someone who lives abroad [can only activate an ID-card](https://www.nederlandwereldwijd.nl/digid-buiten-nederland/inloggen-id-kaart). A lost PIN letter can be requested again within six weeks after the document was issued, through the DigiD helpdesk.

For a wallet that every resident should be able to get, this is too uneven. Anyone whose only document is a passport has no PIN. Anyone with an older ID-card or driving licence has no PIN. And whoever has a PIN received it years ago in a letter and may not have it any more.

We are not asking for one PIN that covers all three documents. Each document keeps its own PIN, on its own chip. What should be the same is that every document has one, and that the processes around it work alike:

1. **A PIN on every document, including the passport.** A holder should not have to know which of their documents happens to work.
2. **The same process to activate it.** The steps are alike for an ID-card, a passport and a driving licence, and they do not depend on the issue date of the document.
3. **The same process to recover it, at the same assurance as the PIN itself.** Recovery is the weakest point of any PIN. If a reset is easier to get than the PIN, the reset becomes the real onboarding factor. A reset should happen at a counter, or remotely with a means that is already at level high, and the holder should be told about it through another channel.

The scheme already asks PID providers to record failed PIN attempts and to flag sessions with too many of them ([ISS-5.3-11](/edi-stelsel-certification/requirements/nl-p-04p-part-1#iss-5-3-11) and [ISS-5.3-12](/edi-stelsel-certification/requirements/nl-p-04p-part-1#iss-5-3-12)). That protects the PIN while it is used. The recovery process needs the same attention.

All of this has to be right before the wallet goes to a large public. It also belongs together with the quantum-safe documents above. A PIN proves that the holder knows a secret, but only if the chip that checks it is genuine, and that again rests on the signatures on the chip.

### A physical counter to go from substantial to high

Quantum-safe documents and a PIN on every document take time. New documents reach people over ten years, and a PIN on the passport needs a new passport. In the meantime there has to be a route to level high that works for everyone today. That route is a counter.

The European rules for onboarding are written for remote processes. [Implementing Regulation (EU) 2026/798](https://eur-lex.europa.eu/eli/reg_impl/2026/798/oj) describes how a login means at level substantial, combined with extra remote checks, can together reach level high. The draft Dutch scheme works out one route in detail: the identity document with its PIN.

Every one of these routes rests on a chip, on its signature, on a PIN, or on a camera image that software has to judge. A counter rests on none of them. A trained official looks at the person and at the document. It is the oldest form of identity checking at level high, and municipalities do it every day when they issue passports and ID-cards.

What we ask for is a simple process:

1. A person has an identity at level substantial. For example in the DigiD app after the one-time check of an identity document, or in a wallet after reading a document over NFC.
2. The person goes to a counter with the phone and the identity document.
3. The official checks the document and the person, and confirms the upgrade.
4. The PID provider issues the PID at level high.

This counter helps four groups of people:

- People without a document PIN: passport holders, and holders of older ID-cards and driving licences.
- People who lost their PIN or blocked it.
- People whose phone cannot read the chip.
- Everyone whose document is not quantum-safe yet, from the moment the classical signatures on documents are no longer trusted. Following the dates above, that group will exist until 2038.

The last group is the reason for the urgency. If Passive Authentication fails before quantum-safe documents have replaced the old ones, remote onboarding with a document stops being level high for most of the population at the same moment. A counter is the only fallback that does not depend on cryptography. It cannot be set up in a week, so it has to exist before it is needed.

We really need this one. It is the only part of this post that can be carried out in 2027 with what the Netherlands already has: counters, officials and a process for checking identity documents face to face.

## 3. What we can learn from the rollouts around us {#rollouts}

**In short:** nobody has a certified wallet at level high, but several countries did start. Their choices are public, and they show what to copy and what to avoid.

Much of what follows comes from news reports, trackers and vendor blogs. They sometimes disagree, so we link them and say where something is not confirmed.

### Three ways to start

| | Germany | France | Denmark | Italy | Netherlands |
|---|---|---|---|---|---|
| Public app | d-you, from 2 January 2027 | France Identité, since February 2024 | AltID, since 3 June 2026 | IT-Wallet in the IO app, since late 2026 | Not yet |
| Presented as | EUDI Wallet | National eID app, wallet announced for 2027 | A national wallet first | IT-Wallet | Not launched |
| Assurance level | Substantial | High, for the national eID | Not confirmed | Not published | Not applicable |
| Certified as EUDI Wallet | No | No | No | No | No |
| Onboarding | ID-card with online function and a six-digit PIN | ID-card | MitID | Electronic ID-card and a phone with NFC | Proposed: document with PIN |
| Dated plan for cryptography | Replace 256-bit curves in the first half of 2027 | None found | None found | None found | None |

Three patterns come out of this:

1. **Launch on time, below the required level, under conditions.** This is Germany.
2. **Run a national app that already speaks the EUDI protocols, and call it a wallet later.** This is France, Denmark and Italy.
3. **Launch after the deadline.** This is the Netherlands and most other member states. The Dutch implementing law has to come first, and the state secretary wants to put the bill out for consultation [before the summer of 2027](https://aiwereld.nl/nieuws/nederlandse-edi-wallet-kamerbrief-consultatie-zomer-2027).

### Six lessons

**1. A staged start is possible, if it is done in the open.** Germany launches d-you at level substantial. The security agency BSI [raised no objection](https://www.bsi.bund.de/DE/Service-Navi/Presse/Alle-Meldungen-News/Meldungen/2026/d-you-wallet_261230.html) and attached conditions. According to [netzpolitik](https://netzpolitik.org/2026/bsi-warnt-vor-risiken-bei-dyou-digitalministerium-muss-bei-digitaler-brieftasche-nachsitzen/) the assessment only holds if all conditions are met in time and in full, and if the ministry formally accepts the risks that remain. [Handelsblatt](https://www.handelsblatt.com/politik/deutschland/d-you-app-cyberattacken-auf-digitale-brieftasche-des-bundes-erwartet/100279769.html) reports that the number of conditions is in the low double digits. This is the clearest example so far of separating "launch" from "level high", with a regulator's opinion and an owner for the remaining risk. If the Netherlands starts in stages, it should do it the same way: with the conditions and their dates on paper.

**2. A start at substantial needs a way up.** Security researcher Bianca Kastl said at the Chaos Communication Congress that d-you is unsuitable at launch for 20 of the 63 planned use cases, because those need level high ([netzpolitik](https://netzpolitik.org/2026/digitale-brieftasche-dyou-von-gebrochenen-versprechen-und-faktischem-nutzungszwang/)). A wallet that starts at substantial and has no route to high stays a wallet for the easy use cases. That route has to exist on the first day. It is the counter from chapter 2.

**3. Real users on open standards come before the certificate.** France has a test version of its app that handles the EUDI protocols and credential formats, and a playground with 32 online verifiers and eleven issuers, [according to Code Confiance](https://www.codeconfiance.com/2026/09/22/eudi-wallet-la-france-multiplie-les-tests-mais-le-marche-nest-pas-encore-ouvert/). Denmark counted 281,390 wallets two months after its launch, [according to one tracker](https://myid.ie/business/eu-digital-wallet-tracker/denmark/). Neither is a certified EUDI Wallet. Issuers and verifiers in the Netherlands do not have to wait for the public wallet either. The protocols are there, and they can be built and tested against today.

**4. Every rollout leans on a document or a login means with a PIN.** Germany asks for an ID-card with an activated online function and its PIN. Italy asks for the electronic ID-card and a phone with NFC. Denmark asks for MitID. The activation process is one of the areas in which the BSI reportedly wants improvements. Onboarding is where a rollout meets the whole population, and where it gets stuck first. The Dutch situation, with three documents that differ and a passport without a PIN, has to be solved before the launch and not after it.

**5. Put a date on cryptography, and choose the destination.** Germany is the only rollout we found with a dated plan. Its developer wants to replace 256-bit elliptic curves during the first half of 2027 (netzpolitik), and secondary reports mention keys of 384 or 521 bits. That is in line with the advice of the BSI and ANSSI to move to larger curves where a move to post-quantum cryptography is not possible soon. Both call it a precaution. A larger curve is a stopgap: on the NIST calendar P-384 is deprecated from 2029. A country that replaces its keys in 2027 should replace them once, with a composite, and not a second time two years later.

**6. The date that matters now is December 2027.** From about 24 December 2027, private parties that have to use strong authentication, such as banks and telecom providers, must accept the wallet, [according to a research note of the Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-eudi-wallet-deadline-credential-bribery-20/). Without certified wallets that obligation has nothing to attach to. The Netherlands should have its register of relying parties and its route to certification, for public and private wallets, open well before that date.

## Summary

| # | Recommendation | Who has to act | When |
|---|---|---|---|
| 1a | Post-quantum ready: put deadlines in the Architecture and Reference Framework, and from there in the implementing acts, HAIP and the national schemes | European Commission, European Digital Identity Cooperation Group, OpenID Foundation, EDI-stelsel | Decide in 2027 |
| 1b | Post-quantum ready: adopt composite signatures, with issuance and verification first and device binding in the remote HSM after that | Issuers, verifiers, wallet providers, HSM vendors, standards bodies | Ecosystem decisions in early 2027, implement and test in 2027 |
| 2a | Onboarding: quantum-safe identity documents, signed with more than one post-quantum algorithm | ICAO and ISO, RvIG, RDW | Design in 2027, issue from 2028 |
| 2b | Onboarding: a PIN on every ID-card, passport and driving licence, with the same processes for activation and recovery | RvIG, RDW, Logius | Before the wallet reaches a large public |
| 2c | Onboarding: a physical counter to go from substantial to high | Ministry, municipalities, PID provider | As soon as possible |
| 3 | Learn from the rollouts around us: start in stages and in the open, with a way up to level high and a dated plan for cryptography | Ministry, EDI-stelsel, wallet providers | Before the Dutch launch |

Everybody missed the deadline of 2026. That gives Europe a year it did not plan for, in a world that looks different from the one the wallet was designed in. The Netherlands starts later than most. That is a chance to start with deadlines for cryptography, with an onboarding that works for everyone, and with conditions that are public.

If you work on any of this and want to compare notes or test composite signatures with us, you can reach us through [yivi.app](https://yivi.app) or on [GitHub](https://github.com/privacybydesign).

## Sources

**Deadlines**

- [NIST: Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions) and the [transition timelines](https://csrc.nist.gov/projects/crypto-transitions/timelines), updated 30 December 2026
- [Executive Order 14412, Securing the Nation Against Advanced Cryptographic Attacks](https://www.govinfo.gov/content/pkg/DCPD-202600417/html/DCPD-202600417.htm), 22 June 2026
- [A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography), 23 June 2025, and the [press release](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography)
- [ENISA: public review of the draft Agreed Cryptographic Mechanisms version 3](https://certification.enisa.europa.eu/news/participate-public-review-new-draft-agreed-cryptographic-mechanisms-2026-06-02_en)
- [PQShield: ENISA publishes draft of Agreed Cryptographic Mechanisms version 3](https://pqshield.com/enisa-publishes-draft-of-agreed-cryptographic-mechanisms-version-3/)

**Composite signatures**

- [PQ/T Hybrid Composite Signatures for JOSE and COSE, draft-ietf-jose-pq-composite-sigs](https://datatracker.ietf.org/doc/draft-ietf-jose-pq-composite-sigs/)
- [OpenID4VC High Assurance Interoperability Profile (HAIP) 1.0](https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html)
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)

**Device binding**

- [Apple Platform Security: Quantum-secure cryptography in Apple operating systems](https://support.apple.com/guide/security/secc7c82e533/web)
- [Apple Developer Documentation: Enhancing your app's privacy and security with quantum-secure workflows](https://developer.apple.com/documentation/cryptokit/enhancing-your-app-s-privacy-and-security-with-quantum-secure-workflows)
- [Google: Security for the Quantum Era, implementing post-quantum cryptography in Android](https://blog.google/security/security-for-the-quantum-era-implementing-post-quantum-cryptography-in-android/), 25 March 2026

**Identity documents**

- [ICAO Doc 9303 and Post Quantum Cryptography, Christopher Hornek, ID4Africa, 12 May 2026](https://id4africa.com/2026/files/PS3-S2-1-ICAO-FINAL.pdf)
- [Preparing for the Quantum Era, R. Rajeshkumar, convener of ISO/IEC JTC1 SC17 WG3, ICAO TRIP 2026](https://www.icao.int/sites/default/files/Meetings/TRIP2026/Presentations/R-Rajeshkumar_Preparing-for-Quantum-safe-Travel-Document-Ecosystems.pdf)
- [DigiD: logging in with an identity document](https://www.digid.nl/inlogmethodes/identiteitsbewijs)
- [RDW: identifying yourself with the driving licence](https://www.rdw.nl/het-rijbewijs/over-het-rijbewijs/identificeren-met-het-rijbewijs)
- [Nederland Wereldwijd: logging in with the ID-card](https://www.nederlandwereldwijd.nl/digid-buiten-nederland/inloggen-id-kaart)

**Rollouts in other member states**

- [Start with Identity: the deadline arrives with no certified wallet on the Commission's list](https://startwithidentity.com/blog/2026-12-24-eu-digital-identity-wallet-deadline-arrives-with-no-certified-wallet-on-the-commissions-list/), 24 December 2026
- [BSI: statement on the d-you wallet](https://www.bsi.bund.de/DE/Service-Navi/Presse/Alle-Meldungen-News/Meldungen/2026/d-you-wallet_261230.html), 30 December 2026
- [netzpolitik: BSI warns about risks of d-you](https://netzpolitik.org/2026/bsi-warnt-vor-risiken-bei-dyou-digitalministerium-muss-bei-digitaler-brieftasche-nachsitzen/), 23 December 2026
- [netzpolitik: Bianca Kastl on d-you at the Chaos Communication Congress](https://netzpolitik.org/2026/digitale-brieftasche-dyou-von-gebrochenen-versprechen-und-faktischem-nutzungszwang/), 27 December 2026
- [Handelsblatt: cyberattacks on the federal wallet are expected](https://www.handelsblatt.com/politik/deutschland/d-you-app-cyberattacken-auf-digitale-brieftasche-des-bundes-erwartet/100279769.html), 22 December 2026
- [France Identité: security of the application](https://france-identite.gouv.fr/securite-application/)
- [Code Confiance: France multiplies its tests](https://www.codeconfiance.com/2026/09/22/eudi-wallet-la-france-multiplie-les-tests-mais-le-marche-nest-pas-encore-ouvert/), 22 September 2026
- [Danish Agency for Digital Government: background on AltID](https://digst.dk/media/yoemb00q/baggrund-om-altid.pdf)
- [myID.ie tracker: Denmark](https://myid.ie/business/eu-digital-wallet-tracker/denmark/) and [Italy](https://myid.ie/business/eu-digital-wallet-tracker/italy/)
- [iGrant tracker: Italy](https://eudi-wallet-tracker.igrant.io/tracker/italy/)
- [AI Wereld: consultation on the Dutch wallet law before the summer of 2027](https://aiwereld.nl/nieuws/nederlandse-edi-wallet-kamerbrief-consultatie-zomer-2027), 18 December 2026
- [Cloud Security Alliance: research note on the EUDI Wallet deadline](https://labs.cloudsecurityalliance.org/research/csa-research-note-eudi-wallet-deadline-credential-bribery-20/)
- [PQC Handbook: new elliptic curve attacks, and what to do](https://pqchandbook.com/news/2026/elliptic-curve-advice/), 18 December 2026

**Onboarding and certification**

- [Commission Implementing Regulation (EU) 2026/798 on remote onboarding to EUDI Wallets](https://eur-lex.europa.eu/eli/reg_impl/2026/798/oj)
- [Dutch certification scheme, NL-P-04P part 1: PID issuance](/edi-stelsel-certification/requirements/nl-p-04p-part-1)
- [Dutch certification scheme, NL-P-03](/edi-stelsel-certification/requirements/nl-p-03)

**Earlier posts**

- [The post-quantum gap in the EUDI wallet ecosystem](/blog/post-quantum-gap-eudi-wallet)
- [Yivi 8.0: a foundation built for crypto agility](/blog/2026-yivi-8-0-crypto-agility)
- [The Dutch certification schemes for EUDI Wallets are out](/blog/dutch-eudi-certification-schemes)
