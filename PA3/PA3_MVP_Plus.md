# PA3 MVP+ Workflow

## MVP+ Coverage

The MVP+ uses the PA3 MVP happy path as its functional baseline. Its main goal is not to widen the functional scope. Instead, it explores where the flow breaks by testing **unhappy paths** systematically. From these tests it derives the error-handling patterns that a practical, operational cross-border KYB/KYC onboarding needs.

The MVP+ focuses on three areas:

- **Asynchronous onboarding**
  The onboarding runs across several sessions and over several days. The Relying Party (bank) must link presentations from different sessions, holders and wallets into **one consistent KYB/KYC onboarding case**. This covers session/transaction correlation, resuming an interrupted process, and handling expired requests.

- **Linking multiple wallets and stakeholders**
  Several wallets interact within one onboarding case: the European Business Wallet (EUBW) of the legal entity, the EUBW of the parent company in another Member State, and the EUDI Wallets of the natural persons involved (initiator, legal representatives, UBOs, signatories), each acting at a different point in time.

- **Unhappy paths and error handling**
  Typical failures are tested and the expected behaviour of Holder, Relying Party and Issuer is defined. Examples:
  - missing, expired, suspended or revoked attestations (e.g. EUCC, PoA, SignatoryRights)
  - failed trust verification (unknown issuer, issuer not on the trusted list, invalid signature or seal)
  - failed or refused mutual authentication between wallets
  - insufficient authorisation of the acting person (missing or out-of-scope PoA, person not part of SignatoryRights)
  - data inconsistencies found during cross-checks (PID vs. EUCC/SignatoryRights, UBO list from the company vs. the Transparency Register)
  - user-side interruptions (declined consent, aborted session, timeout)
  - fallback to offline channels (PoA plus supporting evidence, passport-based identification via VideoIdent or similar services) when no EUDI Wallet is available

  These media breaks are intended: a real onboarding will not run entirely in wallets and never strictly according to plan. The unhappy paths covered by the MVP+ are described in section 4.

The expected result is a **catalogue of unhappy paths with defined error handling**: error states, user feedback and recovery or fallback options. It will feed back into the WE BUILD specifications and rulebooks.

The MVP+ ends with the issuance of the **IBAN-OV attestation into the EUBW** of the legal entity as an **EAA** (baseline, see 3.2). Issuing it as a **QEAA** via a QTSP is a **stretch goal** (see 3.3).

### Stretch goal: QEAA issuance via QTSP
For testing purposes, the technical specification and process flow for bringing a Qualified Trust Service Provider (QTSP) into the issuance model are included (aligned with ETSI TS 119 478). This stretch goal is fully specified but not mandatory for the MVP+. Each set of participating partners decides whether to demonstrate it and which attestation type (EAA or QEAA) they issue.

## General Use Case Assumptions
- The scenario is executed across multiple steps involving multiple persons.
- The process is asynchronous and spans multiple days (critical for linking multiple, different sessions into one KYC onboarding case).
- Cross-border is part of the scenario.
- The registration in the national register for special banks (still in discussion).
- The process concludes with:
  - Signing of the digital contract from the EUDI Wallet with a QES (qualified electronic signature)
  - Issuance of the IBAN-OV EAA into the Enterprise Business Wallet (EBW) by the bank
  - SCA credentials are not part of this process

## Company Perspective (Holder)
- The initiator (person initiating the client relationship) is not registered in any registry (not in the EUCC).
- The MVP+ process involves multiple persons:
  - Minimum 2 Legal Representatives:
    - One Legal Representative registered in EUCC in Country A
    - One Legal Representative with POA only in Country B
  - Minimum 2 UBOs:
    - UBO 1: registered in both transparency register and EUCC → offline onboarding (no EUDI wallet, POA + supporting evidence)
    - UBO 2: not registered in transparency register ("fictive UBO") → offline onboarding (no EUDI wallet, VideoIdent) or online onboarding
  - Minimum 2 persons from signatory rights:
    - Signing the contracts from their EUDI wallets incl. QES
- UBO identification & verification supports online, offline and VideoIdent methods (as reference).
- The company operates as a branch in another country.
- Default signing method: QES and minimum of 2 signatories required: one Legal Representative and one person from SignatoryRights with POA.

## Bank Perspective (Relying Party)
- Company Cross-border Onboarding
  - Onboarding of the subsidiary supported and requesting the shareholder information from parent company (in other country)
  - Authorization of representatives and signatories supported
  - UBO Verification supported (online and offline)
  - KYC Base sanctions screening will be supported
- Contract signing
  - support according to the company registration information
  - support of person with SignatoryRights and respective POA
- IBAN-OV Issuance
  - The IBAN issuance process is executed at a different point in time than the initiator onboarding process.
  - support of triggering for a person who is not the initiator but is defined in the business rules under signatory rights and has the respective PoA
  - this person will log into the dashboard using the PID
  - the person can select IBAN to be issued as an EAA (stretch goal: issuance as QEAA via QTSP)
  - the IBAN-OV is delivered directly into the Enterprise Business Wallet (EBW)

## Person Perspective (EUDI Wallet)
- The persons acting on behalf of the legal entity hold a valid EUDI Wallet containing a PID credential.
- Multiple persons are involved in the process, each acting at different points in time:
  - The Initiator (not registered in any registry)
  - Legal Representatives (min. 2) (both registered in official national registry)
  - The Ultimate Beneficial Owners (min. 2)
    - one UBO (registered at least in the transparency register)
    - one person acting in name of UBO (not registered in any register - part of SignatoryRights list submitted to the bank)
  - Persons which will sign the contract (part only of SignatoryRights list)
  - Person which will access the bank service (part only of SignatoryRights list)

## Assumptions — Holder Business Wallet
- The process involves multiple holders (initiator, legal representatives, UBOs) acting at different points in time.
- Offline onboarding paths (no EUDI wallet) must be supported for:

- Automatic Flow:
  - Mutual authentication is enabled by default; no TLOL (4.2.4) or device-binding checks (4.2.8) are applied.
  - The company wallet is pre-authorized to both present and receive attestations; no additional configuration is supported in MVP+.
  - The Business Wallet accepts credential offers automatically when an active corporate authorisation session is already established.

- Manual Flow:
  - Mutual authentication is reduced to a visual verification step.
  - Authorization is reduced to a visual check and manual approval process.

## Assumptions — Relying Party Business Wallet
- Attestation verification for attestations will be limited to:
  - Cryptographic validation (Section 4.2.1)
  - Issuer verification (pubEAA/QEAA): against wallet internal list or WE BUILD TLOL (Sections 4.2.2–4.2.4)
  - Issuer verification (EAA): against wallet internal list or chaining approach described (Sections 4.2.2–4.2.4)
  - Attestation verification (Section 4.2.5–4.2.6)
  - Wallet related verification check (Section 4.2.7)

## Pre-requisites
In order to run the MVP+, the following attestations are required. We assume that these attestations are valid and stored in the respective wallets of the stakeholders.

**Natural persons (EUDI Wallet)**
- All natural persons involved (initiator, legal representatives, UBOs acting online, signatories, person triggering the IBAN-OV issuance) hold an EUDI Wallet containing a valid PID.

**Legal entity (EUBW)**
- EBWOID [Pub-EAA]
- EUCC [Pub-EAA]
- CompanyInfo [s-EAA]
- Signatory Rights [s-EAA]
- VAT [s-EAA]
- TAX [Pub-EAA or s-EAA]: issued by the tax administration where a Pub-EAA issuer is available, otherwise self-issued by the company
- ContactPerson [s-EAA]
- OwnerList [s-EAA]
- ControlList [s-EAA]
- UBO [s-EAA]

**Additional authorisation attestations**
- PoA – Power of Attorney [s-EAA or QEAA]: for persons acting on behalf of the legal entity without being registered as legal representative (e.g. initiator, signatories, legal representative in Country B, person triggering the IBAN-OV issuance)
- PoR – Power of Representation [s-EAA or QEAA]: for cross-border cases where registration in the national register is required

**Persons without EUDI Wallet (unhappy path, see section 4)**
- Persons who do not hold an EUDI Wallet or PID (e.g. UBO 2) hold a valid passport or national ID card, which is used for identification via an external identity verification service (e.g. Verimi or VideoIdent).

**Further assumptions**
- The signatories already hold a QES certificate before the contract signing in Scenario 2.

These are the pre-requisites for the company and bank in order to run the MVP+.

```mermaid
sequenceDiagram
    participant Auth.Source
    participant TransparencyRegister
    participant TAX_Administration 
    participant Company
    participant Bank 
    Auth.Source ->> Company : issue EBWOID  
    Auth.Source ->> Company : issue EUCC
    alt PubEAA Issuer available
        TAX_Administration ->> Company : issue TAX
    else EAA attestation issuing
        Company ->> Company: issue TAX
    end
    Company ->> Company: issue VAT, CompanyInfo, ContactPerson, SignatoryRights
    Company ->> Company: issue OwnerList, CntrolList, UBO
    Company ->> TransparencyRegister: submit the UBO 
    Auth.Source ->> Bank : issue EBWOID
    Auth.Source ->> Company : issue TFS 
```

### 1. Scenario 1

### 1.1. Legal Entity Selection
```mermaid
sequenceDiagram
    actor Initiator
    activate Initiator
    Person->>+Bank_Portal: Select "open business account" Service
    alt Wallet_Support_EndPoint (ex. Resolvable eAddress or public endpoint URI)
        Bank_Portal->>+Bank_Portal : Provide an input field
        Initiator->>+Bank_Portal: fill the address or end-point of the business wallet
        Bank_Portal->>+Bank_Portal: resolve eAddress
    else Support directly into EUBW  
        Note over Company_Wallet: the company wallet already integrate the business process of specific banks
        Initiator->>+Company_Wallet: Select bank in the EUBW (configured in wallet)
    else Other: manual process (EUBW or EUDI Wallet)
        Note over Company_Wallet: manuall proces by the Initiator
    end
    Person->>+Bank_Portal: trigger process
```

### 1.2. Initiator Identification
```mermaid
sequenceDiagram
    actor Initiator
    participant EUDIWallet
    alt PID - Identification
        Bank_Portal<<->>Bank_Wallet: generate request to identity Initiator (PID) and embed into QRCode
        Initiator->>+EUDIWallet : scans QR Code with personal wallet
        EUDIWallet->>+EUDIWallet : mutual authentification ( auth. certificate )
        Initiator->>+EUDIWallet : check the authorization for presentation (visual check)
        EUDIWallet->Bank_Portal : send the pid information
        Bank_Portal<<->>Bank_Wallet: verification of PID  (rulebook)
    else Other identification means
        Note over EUDIWallet: identification of the person with other identfication means (ex. eID)
    end
```

### 1.3. LegalEntity Identification

```mermaid
sequenceDiagram
    actor Initiator
    Bank_Portal<<->>Bank_Wallet: generate proof-request
    Bank_Portal<<->>Bank_Wallet: for EBWOID, EUCC,TAX, VAT,CompanyInfo, ContactPerson
    alt Automatically (EUBW support end-points)
        Bank_Portal->>+Company_Wallet: request presentations 
    else Manually ( EUBW or EUDI Wallet)
        Bank_Portal->>Bank_Portal: embed request into QRCode and provide an openid4vp-URI for the request
        Initiator->>+Company_Wallet: copy/paste openid4vp-URI into the company wallet or scan the QRCode
    end
    Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
    Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own business configuration)
    Company_Wallet->>Bank_Portal: present the attestations
    Bank_Portal<<->>Bank_Wallet: verification of attestations rulebooks
```

### 1.4. Initiator Authorization

```mermaid
sequenceDiagram
    actor Person
    alt initiator is not legal representative and national case
        Bank_Portal<<->>Bank_Wallet: generate proof-request EU PoA
    else cross-boarder cases and registration in the national register is required
        Bank_Portal<<->>Bank_Wallet: generate proof-request PoR
    end   
    
    alt  Automatically (EUBW support end-points)
        Bank_Portal->>+Company_Wallet: request presentations
    else  Manually ( EUBW or EUDI Wallet)
        Bank_Portal->>Bank_Portal: embed request into QRCode and provide an openid4vp-URI for the request
        Initiator->>+Company_Wallet: copy/paste openid4vp-URI into the company wallet or scan the QRCode
    end
    Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
    Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own business configuration)
    Company_Wallet->>Bank_Portal: present the attestations
    Bank_Portal<<->>Bank_Wallet: verification of attestations rulebooks
    
```

### 1.5. Ownership & Control Structure Information

```mermaid
sequenceDiagram
    actor Initiator
    actor Corporate_Responsible
    Bank_Portal<<->>Bank_Wallet: generate proof-request
    Bank_Portal<<->>Bank_Wallet: OwnershipList,Controllist,UBOList,SignatoryRights
    alt Automatically (EUBW support end-points)
        Bank_Portal->>+Company_Wallet: request presentations
    else Manually ( EUBW or EUDI Wallet)
        Bank_Portal->>Bank_Portal: embed request into QRCode and provide an openid4vp-URI for the request
        Initiator->>+Company_Wallet: copy/paste openid4vp-URI into the company wallet or scan the QRCode
    end
    Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
    Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own bussiness configuration)
    Company_Wallet->>Bank_Portal: present the attestations
    Bank_Portal<<->>Bank_Wallet: verification of attestations (rulebook)
    
    Initiator->>+Corporate_Responsible : information in regard to EUBW EUID 
    
    Bank_Portal->>Bank_Portal: provide input field to specify the endpoint of the corporate wallet
    Initiator->>+Bank_Portal: specify the corporate wallet
    alt Automatically (EUBW support end-points)
        Bank_Portal->>+Company_Wallet: request presentations
    else Manually ( EUBW or EUDI Wallet)
        Bank_Portal->>Bank_Portal: embed request into QRCode and provide an openid4vp-URI link for the request
        Corporate_Responsible->>+Company_Wallet: copy/paste openid4vp-URI link into the company wallet or scan the QRCode
    end
    Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
    Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own bussiness configuration)
    Company_Wallet->>Bank_Portal: present the attestations
    Bank_Portal<<->>Bank_Wallet: verification of attestations (rulebook)
    
    Note right of Bank_Portal: UBO Calculation is not part of the MVP. This is an internal process
    Bank_Portal->>Bank_Portal: UBO List will be automatically accepted.
```

### 1.6. UBOList from Transparency Register

```mermaid
sequenceDiagram
    alt From Transparency Register
        Bank_Portal<<->>Bank_Wallet: generate request for UBOList (TR)
        Bank_Portal->>+Trans.Register: request presentations
        Trans.Register<<->>Trans.Register: mutual authentification ( x509 certificate or eubwoid rulebook)
        Trans.Register<<->>Trans.Register: check the authorization of requester to present requested attestations (own business configuration or visual check)
        Trans.Register->>Bank_Portal: present the attestations
        Bank_Portal<<->>Bank_Wallet: verification of attestations (rulebook)
        Bank_Portal->>Bank_Portal: cross-check the identification data of the UBOs from both UBO Lists
    else From Company Wallet - Automatically
        Bank_Portal->>+Company_Wallet: request presentations
        Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
        Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own business configuration or visual check)
        Company_Wallet->>Bank_Portal: present the attestations
    end 
    Bank_Portal<<->>Bank_Wallet: verification of attestations (rulebook)
    Bank_Portal->>Bank_Portal: cross-check the identification data of the UBOs from both UBO Lists
    Note right of Bank_Portal: Reporting is not part of the MVP. This is an internal process
```

### 1.7. UBOs Verification
```mermaid
sequenceDiagram
    participant UBOs@{ "type" : "collections" }
    UBOs->>Bank_Portal: open the link
    critical
        option UBO online (PID or PASS
            Bank_Portal<<->>EUDIWallet: generate request for PID/PASS and embed into QRCode
            UBOs->>EUDIWallet: scans QR Code with personal wallet to authenticate for Verification process
            EUDIWallet->>+EUDIWallet : mutual authentification ( auth. certificate )
            Initiator->>+EUDIWallet : check the authorization to present requested attestations (visual check)
            EUDIWallet->>Bank_Wallet: present the attestations
            Bank_Portal<<->>Bank_Wallet: verification of attestations (PID rulebook)
            Bank_Portal<<->>Bank_Portal: cross_check attestation data against UBO submitted data (or part of request: Temporal Validity)
        option UBO Offline 
            Bank_Portal<<->>Bank_Wallet: generate request for EU POA 
            critical 
                option Automatically (EUBW support end-points)
                    Bank_Portal->>+Company_Wallet: request presentations
                option Manually ( EUBW or EUDI Wallet)
                    Bank_Portal->>Bank_Portal: embed request into QRCode and provide a DeepLink for the request
                    Person->>+Company_Wallet: copy/paste deep-link presentation into the company wallet or scan the QRCode
                option other
                    Note right of Bank_Portal: Use the video ident
            end 
            Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
            Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own bussiness configuration)
            Company_Wallet->>Bank_Portal: present the attestations
            Bank_Portal<<->>Bank_Wallet: verification of attestations (rulebook)
        option Other 
             Bank_Portal<<->>Bank_Wallet: usew the video ident
    end
```

### 1.8. Sanction check 

```mermaid
sequenceDiagram
    actor Person
    Bank_Portal<<->>Bank_Wallet: generate proof-request TFS 
    critical
    option Automatically (EUBW support end-points)
        Bank_Portal->>+Company_Wallet: request presentations
    option Manually ( EUBW or EUDI Wallet)
        Bank_Portal->>Bank_Portal: embed request into QRCode and provide a DeepLink for the request
        Person->>+Company_Wallet: copy/paste deep-link presentation into the company wallet or scan the QRCode
    end
    Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
    Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own business configuration)
    Company_Wallet->>Bank_Portal: present the attestations
    Bank_Portal<<->>Bank_Wallet: verification of attestations rulebooks
```

### 1.9. Use Case specific data
```mermaid
sequenceDiagram
    actor Initiator
    activate Initiator
    Initiator->>+Bank_Portal: fill specific data service specific 
    Initiator->>+Bank_Portal: fill the "Expected turnover/Purpose business relationship"  
```

### 1.10. Cross-Check
```mermaid
sequenceDiagram
    actor ContactPerson 
    Bank_Portal<<->>Bank_Portal: cross check over all attestations 
    Bank_Portal->>+Bank_InternalSystem: transfer data to internal system

    Bank_Portal->>ConstactPerson: Send notification to the contact person that onboarding was successful.
    Bank_Portal<<->>RP_Portal: Display success notification for initiator
```

### 2. Scenario 2

### 2.1. Contract signing

```mermaid
sequenceDiagram
    actor Person
    participant EUDIWallet

    Bank_Portal->>+Bank_InternalSystem: Create the contract
    Bank_Portal->>+Bank_Portal: presents document to be signed and QR Code to authenticate for Signature
    Person ->>+EUDIWallet: scans QR Code with personal wallet to authenticate for Signature
    EUDIWallet->>+EUDIWallet:  mutual authentification ( over auth. certificate)
    Person->>+EUDIWallet : check the authorization to present requested attestations (visual check)
    EUDIWallet->Bank_Portal : send the pid information
    Bank_Portal<<->>Bank_Wallet: verification of PID  (rulebook)

    critical 
        option Person is Initiator
            Bank_Portal<<->>Bank_Portal: Cross check against the EUCC
        option other
            Bank_Portal<<->>Bank_Portal: Cross check against the EUCC and SR 
            critical 
                option person is not a legal representative 
                    critical 
                    Bank_Portal<<->>Bank_Wallet: generate proof-request EU POA  
                    option Automatically (EUBW support end-points)
                        Bank_Portal->>+Company_Wallet: request presentation POA 
                    option Manually ( EUBW or EUDI Wallet)
                        Bank_Portal->>Bank_Portal: embed request into QRCode and provide a DeepLink for the request
                        Person->>+Company_Wallet: copy/paste deep-link presentation into the company wallet or scan the QRCode
                    end
                    Company_Wallet<<->>Company_Wallet: mutual authentification ( x509 certificate or eubwoid rulebook)
                    Company_Wallet<<->>Company_Wallet: check the authorization of requester to present requested attestations (own business configuration)
                    Company_Wallet->>Bank_Portal: present the attestations
                    Bank_Portal<<->>Bank_Wallet: verification of attestations rulebooks                    
                option rest     
            end
    end

    Person ->>+EUDIWallet: Register for QES Certificate
    Person ->>+EUDIWallet: activates Signature with personal wallet
    Person ->>+EUDIWallet: sign the contract

    Bank_Wallet->>+Bank_Wallet: verifies collected attestations
    Bank_Wallet->>+Bank_Wallet: verifies QES
    Bank_Portal<<->>+Bank_InternalSystem : create the account
    Bank_Portal<<->>Bank_Portal: Display success notification ( account created)
    Note right of Bank_Portal: in case that SignatoryPerson is not the initiator or legal represantative this will be handled in MVP+
```

### 3. Scenario 3

### 3.1. Onboarding process

```mermaid
sequenceDiagram
    
    actor Employee_A
    participant EUDI_Employee_A
    note over Employee_A: Employee_A is not the initiator of Scenario 1<br/>but is listed on PoA and SR attestations
    participant EBW_Company_A
    participant EBW_Issuer_B
    note over EBW_Issuer_B: EBW Issuer B acts as both<br/>Attestation Issuer and<br/>Authentic/Primary Source<br/>(per ETSI 119 478 / EBW Art. 5)
    participant EBW_QTSP

    rect rgb(240, 240, 240)
        note over Employee_A, EBW_QTSP: Phase 0: Employee Login via EUDI Wallet
    end 
        Employee_A -->> EBW_Issuer_B: Navigates to Issuer B portal,<br/>initiates login
        EBW_Issuer_B -->> EUDI_Employee_A: Displays Login QR-Code<br/>(OID4VP Request: PID or SCA attestation)
        Employee_A -->> EUDI_Employee_A: Scans QR-Code
        EUDI_Employee_A -->> Employee_A: User Consent Screen<br/>(PID or SCA displayed)

        alt SCA Token available due to prior successful onboarding
            Employee_A -->> EUDI_Employee_A: Confirms consent for SCA
            EUDI_Employee_A -->> EBW_Issuer_B: Presents SCA
            EBW_Issuer_B -->> Employee_A: Session established:<br/>Employee A as authorized representative of Company A
        else Onboarding based on PID
            Employee_A -->> EUDI_Employee_A: Confirms consent for e.g. PID
            EUDI_Employee_A -->> EBW_Issuer_B: Presents VP Token (PID)
            EBW_Issuer_B -->> EBW_Issuer_B: Resolve registered EBW URIs<br/>based on PID (+ PoA) data
            EBW_Issuer_B <<-->> EBW_Company_A: Mutual authentication via<br/>EBWOID & EUCC (OID4VP)

            opt Non-legal representative in EUCC
                EBW_Issuer_B -->> EBW_Company_A: Requests suitable PoA
                EBW_Company_A -->> EBW_Issuer_B: Presents PoA
            end

            EBW_Issuer_B -->> EBW_Issuer_B: Cross-check EBWOID + SR attestation against<br/>internal KYC & contractual data<br/>Account confirmed
            EBW_Issuer_B -->> EUDI_Employee_A: SCA Attestation Issuance
            EBW_Issuer_B -->> Employee_A: Session established:<br/>Employee A as authorized representative of Company A
        end
     
```

### 3.2. Service Selection and IBAN Issuing as EAA

> **Draft – to be reviewed.** Baseline issuance of the IBAN-OV as EAA directly by the bank (no QTSP involved).

```mermaid
sequenceDiagram
    title IBAN-OV Attestation (EAA) Flow | MVP+ Scenario

    actor Employee_A
    note over Employee_A: Employee_A is not the initiator of Scenario 1<br/>but is listed on PoA and SR attestations
    participant EBW_Company_A
    participant EBW_Issuer_B
    note over EBW_Issuer_B: EBW Issuer B acts as both<br/>Attestation Issuer and<br/>Authentic/Primary Source

    rect rgb(220, 235, 255)
        note over Employee_A, EBW_Issuer_B: Phase 1: Corporate Dashboard and Service Selection
        Employee_A -->> EBW_Issuer_B: Selects "IBAN-OV Attestation" service
        Employee_A -->> EBW_Issuer_B: Selects the specific IBAN account
    end

    rect rgb(220, 255, 220)
        note over Employee_A, EBW_Issuer_B: Phase 2: IBAN-OV Credential Issuance by the Bank
        EBW_Issuer_B -->> EBW_Issuer_B: Retrieves IBAN-OV data<br/>from core banking system<br/>(IBAN, BIC, account holder, currency, status)
        EBW_Issuer_B -->> EBW_Issuer_B: Creates EAA (SD-JWT-VC)<br/>Applies Seal of the bank<br/>Logs issuance event (credential ID, hash, timestamp)
        EBW_Issuer_B -->> EBW_Company_A: Delivers IBAN-OV EAA<br/>via Credential Endpoint (OID4VCI)
        EBW_Company_A -->> EBW_Company_A: Validates & stores EAA<br/>in Enterprise Wallet
        EBW_Issuer_B -->> Employee_A: Displays success notification
    end
```

### 3.3. Stretch Goal: Service Selection and IBAN Issuing as QEAA

The interface between the bank acting as Authentic Source and the QTSP follows the WE BUILD conformance specification **Authentic Source–QTSP Attribute Data Interface** (based on ETSI TS 119 478):

➡️ [CS – Authentic Source API (WE BUILD WP4)](https://github.com/Bundesdruckerei-GmbH/lsp/blob/main/WeBuild/WP4/cs-%23%23-authentic-source-api.md)

> **Note:** This specification is still a **draft** and is being finalised. The flow below will be aligned with the final version.

Mapping of the flow steps to the operations in the specification:

| Flow step | Operation | ETSI TS 119 478 | WE BUILD baseline |
|---|---|---|---|
| 8–9 Authentication request / PID | User authorization | I4 `Authorize` (HTTP/OAuth binding) | required for the HTTP/OAuth binding |
| 12–13 verify (PID, IBAN, transactionID) | `Verify` | I2 (mandatory for TS 119 478) | optional |
| 14–15 retrieve add. details (PID, IBAN) | `Retrieve` | I3 (optional for TS 119 478) | **mandatory** |

```mermaid
sequenceDiagram
    title IBAN-OV issuance as QEAA (TS 119 478 compliant)
    autonumber

    box rgb(230, 230, 230) Company
        participant BW as Business Wallet
        participant AO as Account owner
    end
    box rgb(200, 245, 255) ASPSP aka Bank
        participant MD as Master data «Authentic Source»
        participant BP as Banking portal
    end
    participant QTSP as Evidence issuer «QTSP»

    Note over BW, BP: IBAN-OV issuance with authorization code flow

    rect rgb(245, 245, 245)
        Note over BW, QTSP: Pre-phase
        Note over BW, BP: Company's account, representatives, IPID and EBW URL<br/>have already been registered with the bank
    end

    rect rgb(220, 235, 255)
        Note over BW, QTSP: Initialization
        AO ->> BP: login (owner credentials)
        activate BP
        BP -->> AO: session
        AO ->> BP: select IBAN-OV issuance process via URI
        BP ->> MD: query EBW-URL, issuer URL, transactionID
        MD -->> BP: (EBW-URL, issuer URL, transactionID)
        BP ->> BW: initialize IBAN-OV issuance (issuer-URL, transactionID)
        deactivate BP
        activate BW
        BW ->> QTSP: request IBAN-OV evidence (transactionID)
        activate QTSP
    end

    rect rgb(255, 245, 220)
        Note over BW, QTSP: Authentication phase
        QTSP ->> AO: authentication request
        AO ->> QTSP: (PID)
        QTSP ->> QTSP: validate (PID)
        QTSP -->> QTSP: validation result
        QTSP ->> MD: verify (PID, IBAN, transactionID)
        MD -->> QTSP: verification result
    end

    rect rgb(220, 255, 220)
        Note over BW,
