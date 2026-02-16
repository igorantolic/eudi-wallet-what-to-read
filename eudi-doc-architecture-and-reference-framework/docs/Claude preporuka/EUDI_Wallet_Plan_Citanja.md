# EUDI Wallet - Plan čitanja za dublje tehničko razumijevanje

**Procijenjeno vrijeme:** 20-40 sati  
**Zadnje ažurirano:** 15. veljače 2026

---

## FAZA 1: Temeljni koncepti (4-6 sati)

### 1.1 Hrvatski uvodni materijali (1-2 sata)

- **eIDAS 2.0 u Hrvatskoj - TPortal**  
  https://www.tportal.hr/tehno/clanak/europa-ima-nova-pravila-o-digitalnom-identitetu-provjerili-smo-o-cemu-se-radi-svaki-gradanin-eu-a-dobit-ce-besplatan-digitalni-sef-vikend-20240522

- **Usluge povjerenja - Gov.hr**  
  https://gov.hr/hr/usluge-povjerenja/2666

### 1.2 Osnovni pregled ekosustava (2-3 sata)

- **Wikipedia - EU Digital Identity Wallet**  
  https://en.wikipedia.org/wiki/EU_Digital_Identity_Wallet

- **ISC2 - Understanding the EUDI Wallet**  
  https://www.isc2.org/Insights/2025/04/Understanding-the-European-Digital-Identity-Wallet

- **Europska Komisija - European Digital Identity**  
  https://commission.europa.eu/topics/digital-economy-and-society/european-digital-identity_en

---

## FAZA 2: Architecture and Reference Framework - Core (8-12 sati)

### 2.1 Glavni ARF dokument (6-8 sati)

**ARF 2.8.0 (najnovija verzija)**  
https://eu-digital-identity-wallet.github.io/eudi-doc-architecture-and-reference-framework/2.8.0/architecture-and-reference-framework-main/

**Fokusirajte se na ova poglavlja:**
- Chapter 2: Use Cases
- Chapter 3: EUDI Wallet Ecosystem
- Chapter 4: Wallet Architecture
- Chapter 5: Data Models
- Chapter 6: Trust Infrastructure
- Chapter 7: Security & Privacy

### 2.2 Alternativni prikaz (2-4 sata)

- **ARF na eudi.dev (pregledniji format)**  
  https://eudi.dev/latest/architecture-and-reference-framework-main/

- **GitHub repozitorij s verzijama**  
  https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework

---

## FAZA 3: High-Level Requirements i Rulebooks (4-6 sati)

### 3.1 Tehnički zahtjevi

**Annex 2: High-Level Requirements (HLR)**
- Dostupno kao CSV u ARF GitHub repozitoriju
- Zahtjevi za:
  - PID Providers
  - (Q)EAA Providers
  - Wallet Providers
  - Relying Parties

**Pristup HLR:**  
https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework

### 3.2 Rulebooks

Rulebooks dostupni u ARF dokumentaciji:
- PID Rulebook
- mDL (Mobile Driving License) Rulebook
- Pseudonym Attestation Rulebook

---

## FAZA 4: Tehničke specifikacije i standardi (4-8 sati)

### 4.1 Protokoli i formati

- **ISO 18013-5** (mDL standard)
- **OpenID for Verifiable Credentials (OpenID4VC)**
- **SD-JWT** (Selective Disclosure JWT)
- **W3C Verifiable Credentials**

### 4.2 Kriptografija i sigurnost

- WSCD/WSCA zahtjevi (Wallet Secure Cryptographic Device/Application)
- Attestation formats
- Trust anchors i Trusted Lists

**Referentna dokumentacija:**  
Detalji u ARF Chapter 7: Security & Privacy

---

## FAZA 5: Implementacijski detalji (4-8 sati)

### 5.1 Reference Implementation

**GitHub repozitoriji:**
- https://github.com/eu-digital-identity-wallet

**Integration patterns:**
- Remote Same-Device
- Remote Cross-Device
- Proximity

### 5.2 Large Scale Pilots

**EWC - EU Digital Wallet Consortium**  
https://eudiwalletconsortium.org/

*Napomena: Hrvatska je dio ovog konzorcija!*

### 5.3 Implementing Regulations

Provedbene uredbe usvojene 2024/2025:
- Commission Implementing Regulation (EU) 2025/1569
- Commission Implementing Regulation (EU) 2025/1570

**Pristup regulativama:**  
https://eur-lex.europa.eu/

---

## DODATNI RESURSI

### Službeni izvori

- **EUDI Wallet Hub**  
  https://www.eudi-wallet.eu/

- **EC Digital Building Blocks**  
  https://ec.europa.eu/digital-building-blocks/

### Praćenje razvoja

- **ARF GitHub Issues**  
  https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/issues

- **ARF Roadmap**  
  Dostupan u ARF dokumentaciji

---

## SAVJETI ZA UČINKOVITO ČITANJE

### 1. Ne čitajte linearno
ARF ima 300+ stranica - fokusirajte se na relevantne sekcije prema vašim potrebama.

### 2. Koristite GitHub verzije
Lakše za pretraživanje i praćenje promjena između verzija.

### 3. Pratite roadmap
ARF se stalno ažurira - provjerite koje su najnovije izmjene.

### 4. Kombinirajte s praktičnim primjerima
Gledajte use case blueprints u Annex 4 ARF dokumentacije.

### 5. Zapišite nejasnoće
Neki dijelovi su još u razvoju - označeni su kao "discussion topics".

### 6. Pridružite se zajednici
Pratite diskusije na GitHubu i u EWC konzorciju.

---

## PREPORUČENI REDOSLIJED ČITANJA

### Za arhitekte i tehničke voditelje:
1. FAZA 1 → FAZA 2 → FAZA 3 → FAZA 5.3 → FAZA 4 → FAZA 5.1-5.2

### Za developere:
1. FAZA 1 → FAZA 2 (fokus na Chapter 4) → FAZA 4 → FAZA 5.1 → FAZA 3 → FAZA 5.2

### Za produkt menadžere:
1. FAZA 1 → FAZA 2 (fokus na Chapter 2-3) → FAZA 3 → FAZA 5.2 → FAZA 5.3

### Za sigurnosne stručnjake:
1. FAZA 1 → FAZA 2 (fokus na Chapter 7) → FAZA 4.2 → FAZA 3 → FAZA 4.1 → FAZA 5

---

## KONTROLNA LISTA NAPRETKA

- [ ] FAZA 1: Temeljni koncepti (4-6h)
  - [ ] Hrvatski materijali
  - [ ] Osnovni pregled ekosustava
  
- [ ] FAZA 2: ARF Core (8-12h)
  - [ ] ARF 2.8.0 glavna dokumentacija
  - [ ] Alternativni prikazi
  
- [ ] FAZA 3: Requirements (4-6h)
  - [ ] High-Level Requirements
  - [ ] Rulebooks
  
- [ ] FAZA 4: Standardi (4-8h)
  - [ ] Protokoli i formati
  - [ ] Kriptografija i sigurnost
  
- [ ] FAZA 5: Implementacija (4-8h)
  - [ ] Reference Implementation
  - [ ] Large Scale Pilots
  - [ ] Implementing Regulations

---

## BILJEŠKE I PITANJA

*Koristite ovaj prostor za bilježenje pitanja i nejasnoća tijekom čitanja:*

1. 

2. 

3. 

---

**Napomena:** Ovaj dokument je vodič za samostalno učenje. Vremena su približna i ovise o vašem prethodnom iskustvu s digitalnim identitetom i povezanim tehnologijama.

**Kontakt za pitanja:**  
Za pitanja vezana uz EUDI Wallet implementaciju u Hrvatskoj, možete kontaktirati nadležne institucije navedene na gov.hr.

---

*Dokument kreiran: 15. veljače 2026*  
*Preporučeno redovito provjeravati ARF GitHub za nove verzije dokumentacije.*
