# Student Workbook
# Module 1 - Digital Safety and Cyber Ethics

## Module mission

You are joining the fictional company MapleTech as a new security trainee. Your first mission is to help employees recognize online threats, protect accounts, document suspicious activity, and report incidents ethically.

This module is not about hacking. It is about safe judgment. A cybersecurity professional must know when to investigate, when to stop, when to ask for permission, and how to protect people.

## Module quick facts

| Item | Value |
|---|---|
| Phase | Foundation |
| Level | Beginner |
| Time | 8 to 10 hours |
| XP | 1,000 |
| Badge | Bronze Digital Defender |
| Boss challenge | Coffee Shop Incident |
| Main tools | Browser, email sample, Windows Security, VirusTotal report, worksheet |

## Learning objectives

By the end of this module, you will be able to:

1. Explain cyber crime, fraud, phishing, ransomware, dark web risk, and responsible disclosure in beginner-friendly language.
2. Recognize common warning signs in messages, URLs, account alerts, and suspicious requests.
3. Apply a simple professional workflow: pause, preserve, analyze, document, report, and improve.
4. Use safe tools and evidence-handling habits without uploading private data or testing systems without permission.
5. Map beginner practices to NIST CSF, CIS Controls, CISA guidance, and incident response concepts.
6. Explain why ethics, authorization, and scope matter in cybersecurity work.

## Module vocabulary preview

| Term | Plain meaning |
|---|---|
| Asset | Something valuable to protect |
| Threat | Something that can cause harm |
| Vulnerability | A weakness |
| Risk | Chance plus impact |
| Control | A safeguard |
| Phishing | A trick message |
| Ransomware | Malware that locks data |
| Social engineering | Manipulating people |
| Digital footprint | Data trail you leave |
| Responsible disclosure | Safe reporting process |
| Authorization | Permission |
| Scope | Approved boundary |

## Visual concept map

Text alternative: Cybersecurity begins with people and choices. Online activity creates a digital footprint. Threat actors exploit trust, weak controls, and urgency. Defenders reduce risk with awareness, MFA, updates, reporting, and ethical action.

```text
                       [Digital Safety]
                              |
        ------------------------------------------------
        |                    |                         |
   [People]              [Technology]              [Process]
        |                    |                         |
   scams, trust        accounts, devices        report, document
        |                    |                         |
        ------------------[Risk]------------------------
                              |
                 -----------------------------
                 |                           |
            [Threats]                   [Controls]
                 |                           |
     phishing, fraud, ransomware       MFA, updates,
     impersonation, dark markets       backups, reporting
                              |
                         [Ethics]
                              |
                permission, scope, safety
```

## Module architecture diagram

```text
+-------------------+      +---------------------+      +--------------------+
| Learner / User    | ---> | Apps and Accounts   | ---> | Internet Services  |
+-------------------+      +---------------------+      +--------------------+
        |                          |                            |
        | passwords                | email, browser             | stores, banks
        | devices                  | social media               | school, work
        v                          v                            v
+-------------------+      +---------------------+      +--------------------+
| Personal Data     | <--- | Threat Actors       | ---> | Money Path         |
+-------------------+      +---------------------+      +--------------------+
        |                          |                            |
        | identity                 | phishing                   | gift cards
        | photos                   | ransomware                 | crypto
        | documents                | scams                      | stolen accounts
        v                          v                            v
+-------------------+      +---------------------+      +--------------------+
| Defenses          | ---> | Evidence            | ---> | Reporting          |
+-------------------+      +---------------------+      +--------------------+
| MFA, updates      |      | headers, URLs       |      | help desk, FTC,
| backups, training |      | screenshots, logs   |      | security team
+-------------------+      +---------------------+      +--------------------+
```

## Security memory box: P.A.U.S.E.

Use this when something online feels urgent or suspicious.

```text
P - Pause before clicking.
A - Ask: Who is requesting this, and why now?
U - Understand the asset at risk.
S - Save evidence without changing it.
E - Escalate through the right channel.
```

## Module standards alignment

| Standard | Module connection |
|---|---|
| NIST CSF 2.0 | Govern, Identify, Protect, Detect, Respond, Recover |
| NIST SP 800-61 Rev. 3 | Incident response preparation and reporting |
| CIS Controls v8.1 | 3, 5, 6, 9, 10, 14, 17 |
| CISA Secure Our World | MFA, updates, phishing, passwords |
| CISA StopRansomware | Ransomware prevention and response |
| FTC Report Fraud | Consumer fraud reporting |
| Microsoft Security | Windows Security, phishing protection |

---

# Lesson 1.1 - The Digital World and You

## 1. Learning objectives

By the end of this lesson, you can:

1. Define digital footprint, asset, data, account, privacy, and risk.
2. Explain why normal online actions can create security exposure.
3. Separate public, private, and sensitive information.
4. Use a safe personal digital safety checklist.

## 2. Vocabulary preview

| Term | Meaning |
|---|---|
| Digital footprint | Your online data trail |
| Account | A digital identity |
| Privacy | Control of personal data |
| Exposure | Data visible to others |
| Asset | Something valuable |
| Metadata | Data about data |

## 3. Beginner-friendly explanation

Cybersecurity starts with everyday choices. Every message you send, file you upload, account you create, and device you use can leave a data trail. Some parts of the trail are obvious, such as a profile name. Other parts are less obvious, such as login time, location, browser type, device model, and recovery email.

A cyber defender asks three simple questions:

1. What am I protecting?
2. Who might want it?
3. What simple safeguard would reduce risk?

For a beginner, the most important mindset is not fear. It is awareness. You do not need to memorize every attack. You need to notice when something asks for trust, money, credentials, private data, or immediate action.

## 4. Visual concept map

```text
[You]
  |
  +-- [Accounts]
  |       +-- email
  |       +-- banking
  |       +-- school/work
  |
  +-- [Devices]
  |       +-- phone
  |       +-- laptop
  |       +-- tablet
  |
  +-- [Data]
          +-- public
          +-- private
          +-- sensitive
```

## 5. ASCII diagram: digital footprint trail

```text
You click "sign up"
        |
        v
+----------------+
| Service stores |
| your account   |
+----------------+
        |
        v
+----------------+      +----------------+
| Logs created   | ---> | Analytics data |
+----------------+      +----------------+
        |
        v
+----------------+
| Recovery email |
| phone number   |
+----------------+
```

## 6. Process flowchart

```text
Online action
   |
   v
Data created
   |
   v
Who can see it?
   |
   +--> Only me? -------> Lower exposure
   |
   +--> Friends/team? --> Medium exposure
   |
   +--> Public? --------> Higher exposure
   |
   v
Choose control: delete, limit, protect, or report
```

## 7. Architecture diagram

```text
+---------+       +--------------+       +----------------+
| Browser | ----> | Website/App  | ----> | Account System |
+---------+       +--------------+       +----------------+
     |                   |                        |
     | cookies           | profile data           | password hash
     | cache             | settings               | MFA status
     v                   v                        v
+---------+       +--------------+       +----------------+
| Device  |       | Public Page  |       | Audit Logs     |
+---------+       +--------------+       +----------------+
```

## 8. Daily-life analogy

Your digital footprint is like footprints in wet sand. You may not notice them while walking, but someone behind you can see where you went. Privacy settings are like choosing a path with fewer observers.

## 9. Real-world examples

- A public birthday post can help an attacker guess security questions.
- A photo of a work badge can reveal company name, access levels, or employee ID format.
- Reusing a password means one leaked account can endanger many accounts.
- A public vacation post can reveal that a home is empty.

## 10. Common mistakes

| Mistake | Better habit |
|---|---|
| Oversharing | Share less by default |
| Password reuse | Use unique passwords |
| Ignoring updates | Update promptly |
| Public recovery data | Keep recovery data private |
| No screen lock | Use auto-lock |

## 11. Threat scenario

You receive a message from someone claiming to be a classmate. They say they found an embarrassing photo of you and send a link. The message creates urgency and fear. The safe response is to avoid clicking, preserve the message, verify through another channel, and report if needed.

## 12. Interactive exercises

### Drag-and-drop activity: classify the data

Place each item in one category: Public, Private, or Sensitive.

Items: first name, home address, bank login, vacation photo, student ID, public portfolio, recovery code, pet name, work badge photo.

Answer guide:

| Public | Private | Sensitive |
|---|---|---|
| first name | vacation photo | bank login |
| public portfolio | pet name | recovery code |
|  | work badge photo | home address |
|  |  | student ID |

### Matching activity

Match each item to a risk.

| Item | Risk |
|---|---|
| Password reuse | Credential stuffing |
| Public phone number | Smishing |
| Work badge photo | Impersonation |
| Old software | Exploitation |

### Fill in the blank

1. A digital ________ is the trail of data you leave online.
2. An ________ is something valuable that should be protected.
3. ________ means permission to do something.

Answers: footprint, asset, authorization.

### Multiple choice

Which item is most sensitive?

A. Favorite color  
B. Public blog post  
C. Recovery code  
D. Weather app icon  

Correct answer: C.

## 13. Mini lab: personal digital safety inventory

Estimated time: 25 minutes.

Safety rule: Do not share your real passwords, recovery codes, or private data in class.

Steps:

1. List five account types you use, without writing usernames or passwords.
2. Mark each account as low, medium, or high impact.
3. Identify whether each account has MFA enabled.
4. Identify whether the account uses a unique password.
5. Choose one improvement action.

Template:

| Account type | Impact | MFA | Unique password | Improvement |
|---|---|---|---|---|
| Email | High | Yes/No | Yes/No | Enable MFA |
| Banking | High | Yes/No | Yes/No | Review alerts |
| Social media | Medium | Yes/No | Yes/No | Tighten privacy |

## 14. Knowledge check

1. What is an asset?
2. Why is a recovery code sensitive?
3. Name two types of metadata.
4. What should you do before clicking an urgent link?
5. What is one way to reduce exposure?

Answer guide:

1. Something valuable to protect.
2. It can unlock or recover an account.
3. Examples: time, location, device type, sender, file size.
4. Pause, verify, inspect, report if suspicious.
5. Use privacy settings, MFA, unique passwords, or remove overshared data.

## 15. Reflection activity

Write three sentences:

1. One online habit I already do well is...
2. One online habit I will improve is...
3. One account I should protect first is...

## 16. Professional workflow

```text
Identify asset -> Classify data -> Select control -> Verify control -> Document improvement
```

## 17. Interview questions

1. How would you explain a digital footprint to a non-technical user?
2. Why is password reuse risky?
3. What is the difference between private and sensitive data?

## 18. Cheat sheet

- Sensitive data includes passwords, recovery codes, bank data, government IDs, and work credentials.
- Treat public posts as permanent.
- Use MFA on email first.
- Your email account is often the master key to other accounts.
- Do not put private data into public scanning tools.

## 19. Flashcards

| Front | Back |
|---|---|
| Digital footprint | Online data trail |
| Asset | Something valuable |
| Exposure | Data visible to others |
| MFA | More than one proof of identity |

## 20. Five-minute review

1. Recite P.A.U.S.E.
2. Name three sensitive data types.
3. Explain why email is a high-value account.
4. Choose one account to protect today.
5. Write one question for your instructor.

---

# Lesson 1.2 - Cyber Crime and Online Fraud

## 1. Learning objectives

By the end of this lesson, you can:

1. Describe common types of cyber crime and fraud.
2. Identify persuasion tactics used in scams.
3. Analyze a suspicious message without clicking links.
4. Document and report suspected fraud safely.

## 2. Vocabulary preview

| Term | Meaning |
|---|---|
| Fraud | Deception for gain |
| Phishing | Trick message |
| Smishing | SMS phishing |
| Vishing | Voice phishing |
| Impersonation | Pretending to be trusted |
| Gift-card scam | Payment scam |
| BEC | Business email compromise |

## 3. Beginner-friendly explanation

Cyber crime often succeeds because attackers target human attention. They create a message that feels urgent, emotional, familiar, or profitable. They may pretend to be a bank, delivery company, boss, family member, school, government office, or technical support agent.

Most scams ask for at least one of these things:

- Money
- Credentials
- Personal data
- Remote access
- A file download
- A quick decision

A safe defender slows the situation down.

## 4. Visual concept map

```text
[Scam]
  |
  +-- Emotion: fear, greed, curiosity, love
  +-- Identity: bank, boss, friend, support
  +-- Action: click, pay, reply, install
  +-- Asset: money, account, data, device
  +-- Control: verify, report, block, educate
```

## 5. ASCII diagram: phishing path

```text
Attacker
   |
   v
Fake message ---> Fake link ---> Fake login page ---> Stolen password
   |                |                |                   |
   v                v                v                   v
Urgency        Lookalike URL      Trust signals        Account takeover
```

## 6. Process flowchart: suspicious message triage

```text
Receive message
   |
   v
Does it request money, credentials, data, or action?
   |
   +-- No --> Continue with caution
   |
   +-- Yes
       |
       v
Is sender verified through a separate channel?
       |
       +-- Yes --> Follow normal process
       |
       +-- No
           |
           v
Do not click -> Preserve evidence -> Report -> Delete/block after guidance
```

## 7. Architecture diagram

```text
+----------+      +-------------+      +--------------+      +-------------+
| Attacker | ---> | Email/SMS   | ---> | Victim inbox | ---> | Action      |
+----------+      +-------------+      +--------------+      +-------------+
      |                  |                    |                    |
      v                  v                    v                    v
 fake domain       spoofed brand        user decision       credential loss
```

## 8. Daily-life analogy

A phishing message is like a stranger wearing a delivery uniform at your door. The uniform may look familiar, but you still check the package, the sender, and whether you were expecting the delivery.

## 9. Real-world examples

- A fake package delivery text asks for a small redelivery fee.
- A fake help-desk email asks users to reset a password through a lookalike page.
- A fake executive asks accounting to buy gift cards.
- A fake bank alert says an account will be closed unless the user acts now.

## 10. Common mistakes

| Mistake | Safer choice |
|---|---|
| Clicking first | Verify first |
| Replying to attacker | Use official channel |
| Trusting logos | Inspect sender and URL |
| Sending gift cards | Follow payment policy |
| Deleting evidence | Preserve before deleting |

## 11. Threat scenario

Sample email:

```text
From: IT Support <support@mapletech-login.example>
Subject: Urgent: Your mailbox will be disabled today

Your mailbox has exceeded its storage limit. Confirm your password now:
http://mapletech-login.example/secure-verify

Failure to verify within 20 minutes will disable your account.
```

Warning signs:

- Urgency: 20 minutes.
- Password request.
- Unusual domain.
- Threat of account loss.
- Generic greeting.

## 12. Interactive exercises

### Drag-and-drop activity: scam signals

Sort into Message clue, URL clue, Behavior clue, and Payment clue.

Items: misspelled domain, threat of account closure, gift card request, shortened link, odd sender, request to keep secret, urgent deadline, unknown attachment.

### Matching activity

| Scam type | Example |
|---|---|
| Phishing | Fake email login request |
| Smishing | Fake delivery text |
| Vishing | Fake bank phone call |
| BEC | Fake executive payment request |

### Fill in the blank

1. ________ is phishing through text messages.
2. A payment request that must remain secret is a ________ sign.
3. To verify a message, use a separate ________.

Answers: Smishing, warning, channel.

### Multiple choice

The safest first action after receiving an urgent password email is:

A. Click the link quickly.  
B. Reply with your password.  
C. Verify through an official channel.  
D. Forward it to friends.  

Correct answer: C.

### Phishing analysis

Analyze the sample email above. Circle three warning signs. Write one safe response.

## 13. Mini lab: phishing message analysis

Estimated time: 35 minutes.

Tools: sample email, worksheet, browser address bar example.

Steps:

1. Read the sample message.
2. Highlight the sender, subject, call to action, link, attachment, and deadline.
3. Identify at least five indicators.
4. Decide: safe, suspicious, or malicious.
5. Write a short ticket to the security team.

Ticket template:

```text
Title:
Reporter:
Date/time:
Message channel:
Indicators observed:
Action taken:
Recommended next step:
```

## 14. Knowledge check

1. What is phishing?
2. What is one difference between phishing and smishing?
3. Name two persuasion tactics.
4. Why should evidence be preserved?
5. What is the safest way to verify a request?

## 15. Reflection activity

Think of a scam you have seen. What emotion did it try to trigger? What action did it want you to take?

## 16. Professional workflow

```text
Collect message -> Identify indicators -> Avoid interaction -> Preserve evidence -> Report -> Educate user
```

## 17. Interview questions

1. How would you teach a non-technical user to spot phishing?
2. What fields in an email are useful for investigation?
3. What would you do if an executive asked for gift cards by email?

## 18. Cheat sheet

- Urgency is a clue, not proof.
- Logos can be copied.
- Verify payment requests out-of-band.
- Never enter a password from an email link.
- Report suspicious messages before deleting them.

## 19. Flashcards

| Front | Back |
|---|---|
| Phishing | Fraudulent message to steal data or access |
| Smishing | Text-message phishing |
| Vishing | Voice-call phishing |
| BEC | Business email compromise |

## 20. Five-minute review

1. Name three phishing warning signs.
2. Explain out-of-band verification.
3. Write a one-sentence phishing report.
4. Describe one common scam payment method.
5. Recite P.A.U.S.E.

---

# Lesson 1.3 - Money-Making Threats

## 1. Learning objectives

By the end of this lesson, you can:

1. Explain why attackers monetize cyber crime.
2. Describe ransomware, credential theft, BEC, extortion, cryptojacking, and fraud markets.
3. Identify preventive controls that reduce financial impact.
4. Build a simple ransomware readiness checklist.

## 2. Vocabulary preview

| Term | Meaning |
|---|---|
| Ransomware | Data-locking malware |
| Extortion | Threat for payment |
| Cryptojacking | Stolen computing power |
| Credential theft | Stolen login data |
| Money mule | Person moving stolen money |
| Backup | Recoverable data copy |

## 3. Beginner-friendly explanation

Many cyber attacks are businesses for criminals. Attackers may steal accounts, sell data, lock files, demand payment, mine cryptocurrency, or trick employees into transferring money. They often prefer easy targets: weak passwords, missing MFA, unpatched software, poor backups, and users under pressure.

Defenders reduce the attacker's profit by making attacks harder, detection faster, and recovery easier.

## 4. Visual concept map

```text
[Money-Making Threats]
        |
        +-- Ransomware -> ransom demand
        +-- Credential theft -> account resale
        +-- BEC -> wire transfer fraud
        +-- Cryptojacking -> stolen compute
        +-- Data theft -> extortion or resale
        +-- Fake support -> remote access fraud
```

## 5. ASCII diagram: ransomware chain

```text
Phishing link
   |
   v
Malware runs
   |
   v
Files encrypted
   |
   v
Ransom note appears
   |
   v
Victim decision point
   |
   +--> Report and recover from backups
   +--> Pay attacker and still may not recover
```

## 6. Process flowchart: reduce ransomware impact

```text
Before incident
  |
  +--> MFA on key accounts
  +--> Patch systems
  +--> Back up important files
  +--> Test restore process
  +--> Train users
  +--> Report suspicious activity early
```

## 7. Architecture diagram

```text
+------------+      +-----------+      +----------+
| Email/User | ---> | Endpoint  | ---> | Files    |
+------------+      +-----------+      +----------+
       |                  |                 |
       v                  v                 v
 phishing            malware           encryption
       |                  |                 |
       v                  v                 v
+------------+      +-----------+      +----------+
| Gateway    |      | EDR/AV    |      | Backup   |
+------------+      +-----------+      +----------+
```

## 8. Daily-life analogy

Ransomware is like a criminal putting a lock on every room in your house and demanding money for the keys. A tested backup is like having copies of your important documents stored safely elsewhere.

## 9. Real-world examples

- Ransomware can encrypt business files and interrupt operations.
- BEC can trick finance teams into sending money to the wrong account.
- Credential theft can let attackers read email and reset other passwords.
- Cryptojacking can slow cloud systems and increase costs.

## 10. Common mistakes

| Mistake | Better habit |
|---|---|
| Backups never tested | Test restores |
| MFA only for admins | MFA for key users |
| Ignoring patches | Patch high-risk systems |
| Paying quickly | Follow incident plan |
| Keeping secrets | Report early |

## 11. Threat scenario

A staff member opens a fake invoice attachment. Their laptop slows down. File names change. A ransom note appears. The wrong action is to keep clicking, search for random fixes, or pay immediately. The safer action is to disconnect from the network if instructed by policy, report, preserve evidence, and follow the incident response plan.

## 12. Interactive exercises

### Drag-and-drop activity: attacker profit model

Match threat to profit path.

| Threat | Profit path |
|---|---|
| Ransomware | Payment demand |
| Credential theft | Account resale |
| BEC | Fraud transfer |
| Cryptojacking | Stolen compute |
| Data theft | Extortion |

### Matching activity: control to threat

| Control | Reduces |
|---|---|
| MFA | Stolen password impact |
| Backups | Ransomware impact |
| Patching | Known exploit risk |
| Awareness training | Phishing clicks |
| Payment verification | BEC loss |

### Fill in the blank

1. Ransomware often tries to ________ files.
2. A tested ________ helps recovery.
3. BEC often targets business ________ processes.

Answers: encrypt, backup, payment.

### Multiple choice

Which control most directly helps recover from encrypted files?

A. Public Wi-Fi  
B. Tested backup  
C. Same password everywhere  
D. Ignoring alerts  

Correct answer: B.

## 13. Mini lab: ransomware readiness checklist

Estimated time: 30 minutes.

Safety rule: You will not run malware. This is a planning lab.

Task: Build a readiness checklist for a small organization.

Checklist:

| Control | Status | Owner | Next step |
|---|---|---|---|
| MFA for email | Unknown | IT | Verify settings |
| Backups | Unknown | IT | Confirm restore test |
| Software updates | Unknown | IT | Check patch policy |
| User reporting | Unknown | Security | Publish process |
| Payment verification | Unknown | Finance | Add callback rule |

Deliverable: A one-paragraph summary of the top two gaps.

## 14. Knowledge check

1. What is ransomware?
2. Why do tested backups matter?
3. What is BEC?
4. What is one early warning sign of ransomware?
5. Why should an incident be reported quickly?

## 15. Reflection activity

What would you tell a friend who says, "I do not need backups because I use cloud storage"?

## 16. Professional workflow

```text
Prepare -> Detect -> Report -> Contain -> Recover -> Learn
```

## 17. Interview questions

1. What are three ways to reduce ransomware risk?
2. Why is MFA important even when passwords are strong?
3. What is the role of a tested restore in recovery?

## 18. Cheat sheet

- Ransomware is a business model for attackers.
- Backups must be tested.
- MFA reduces stolen password impact.
- Payment requests need verification.
- Report early, even if you are unsure.

## 19. Flashcards

| Front | Back |
|---|---|
| Ransomware | Malware that locks or encrypts data |
| Backup | Copy used for recovery |
| BEC | Fraudulent business payment request |
| Cryptojacking | Unauthorized use of computing power |

## 20. Five-minute review

1. Draw the ransomware chain from memory.
2. Name three ransomware defenses.
3. Explain why attackers want credentials.
4. Write one ransomware report sentence.
5. Add one control to your personal plan.

---

# Lesson 1.4 - Dark Web, Anonymity, and Risk

## 1. Learning objectives

By the end of this lesson, you can:

1. Explain surface web, deep web, and dark web without sensationalism.
2. Identify legitimate and harmful uses of anonymity tools.
3. Explain why beginners should not browse risky marketplaces.
4. Recognize how stolen data can appear in criminal ecosystems.

## 2. Vocabulary preview

| Term | Meaning |
|---|---|
| Surface web | Public indexed web |
| Deep web | Non-indexed content |
| Dark web | Hidden services |
| Anonymity | Reduced identity exposure |
| Marketplace | Online trading place |
| Data breach | Unauthorized data exposure |

## 3. Beginner-friendly explanation

The internet has many layers. The surface web is what search engines usually index. The deep web includes normal private areas such as email inboxes, bank portals, school systems, and medical portals. The dark web uses special software and hidden services. It can support privacy and free expression, but it also includes high-risk spaces where stolen data, malware, fraud services, and illegal goods may be traded.

For this beginner course, the goal is not to visit dangerous places. The goal is to understand risk, protect data, and report concerns safely.

## 4. Visual concept map

```text
[Internet]
   |
   +-- Surface Web: public pages
   |
   +-- Deep Web: private portals
   |
   +-- Dark Web: hidden services
           |
           +-- legitimate privacy uses
           +-- risky or illegal markets
           +-- stolen data ecosystems
```

## 5. ASCII diagram: web layers

```text
+-----------------------------+
| Surface Web                 |
| public websites             |
+-----------------------------+
| Deep Web                    |
| email, banking, records     |
+-----------------------------+
| Dark Web                    |
| hidden services             |
+-----------------------------+
```

## 6. Process flowchart: stolen data lifecycle

```text
Breach occurs
   |
   v
Data collected
   |
   v
Data packaged
   |
   v
Data sold, traded, or leaked
   |
   v
Accounts targeted
   |
   v
Defender response: reset, MFA, monitor, report
```

## 7. Architecture diagram

```text
+-------------+      +--------------+      +----------------+
| User data   | ---> | Breach event | ---> | Data broker or |
+-------------+      +--------------+      | criminal market|
       |                    |              +----------------+
       v                    v                       |
+-------------+      +--------------+                v
| Passwords   |      | Logs         |         +--------------+
| Emails      |      | Dumps        |         | Account abuse|
+-------------+      +--------------+         +--------------+
```

## 8. Daily-life analogy

The dark web is like a city with hidden alleyways. Some people use privacy for safety. Others use hidden places to sell stolen goods. A beginner does not need to walk through dangerous alleys to understand why locks, lights, and reporting matter.

## 9. Real-world examples

- Stolen usernames and passwords may be reused in credential stuffing attacks.
- Personal records from breaches can support identity theft.
- Criminal forums may advertise malware or fraud services.
- Legitimate users may use anonymity tools to protect privacy in risky environments.

## 10. Common mistakes

| Mistake | Better habit |
|---|---|
| Curiosity browsing | Use safe summaries |
| Downloading unknown files | Do not download |
| Sharing onion links | Follow policy |
| Assuming all anonymity is bad | Evaluate use case |
| Panic after breach | Follow recovery steps |

## 11. Threat scenario

A coworker says they found a website claiming to sell company passwords. They want to open it and download a sample. That is unsafe. The proper response is to stop, preserve what is already known, notify the security team, and avoid interacting with illegal or dangerous material.

## 12. Interactive exercises

### Drag-and-drop activity: web layer sorting

Sort each item: Surface, Deep, or Dark.

Items: public news site, personal email inbox, online banking portal, hidden forum, search result page, medical portal, private school gradebook, hidden marketplace.

### Matching activity

| Term | Example |
|---|---|
| Surface web | Public article |
| Deep web | Email inbox |
| Dark web | Hidden service |
| Breach data | Stolen account list |

### Fill in the blank

1. The ________ web includes private portals not indexed by search engines.
2. A ________ breach exposes data without authorization.
3. A beginner should not download files from unknown ________.

Answers: deep, data, sites.

### Multiple choice

A safe response to suspected stolen company data is:

A. Download a sample.  
B. Share the link publicly.  
C. Notify the security team.  
D. Try logging into accounts.  

Correct answer: C.

## 13. Mini lab: breach response planning

Estimated time: 30 minutes.

Safety rule: Do not search for stolen data or visit hidden services.

Task: You are told that a public breach may include employee emails. Build a safe first-response plan.

Plan template:

```text
What was reported:
Who needs to know:
Evidence to preserve:
Actions to avoid:
Immediate protections:
Longer-term improvements:
```

## 14. Knowledge check

1. What is the difference between surface web and deep web?
2. Name one legitimate use of anonymity.
3. Name one dark web risk.
4. Why should you avoid downloading unknown files?
5. What should you do if you suspect company data is exposed?

## 15. Reflection activity

Why is curiosity not enough reason to enter risky online spaces? Write a four-sentence answer.

## 16. Professional workflow

```text
Receive tip -> Do not interact -> Preserve tip -> Report internally -> Follow legal process
```

## 17. Interview questions

1. Explain the dark web to a non-technical executive.
2. What should a SOC analyst do with a tip about leaked credentials?
3. Why are authorization and legal review important?

## 18. Cheat sheet

- Deep web is not the same as dark web.
- Do not browse criminal markets for curiosity.
- Do not download unknown files.
- Suspected stolen data requires reporting and legal care.
- Use breach events to improve MFA, passwords, and monitoring.

## 19. Flashcards

| Front | Back |
|---|---|
| Surface web | Public indexed web |
| Deep web | Private non-indexed web content |
| Dark web | Hidden services requiring special access |
| Data breach | Unauthorized exposure of data |

## 20. Five-minute review

1. Draw the three web layers.
2. Name two safe actions after a breach alert.
3. Name one unsafe action.
4. Explain why deep web is normal.
5. Recite P.A.U.S.E.

---

# Lesson 1.5 - Ethics, Authorization, and Responsible Disclosure

## 1. Learning objectives

By the end of this lesson, you can:

1. Explain authorization, scope, consent, and responsible disclosure.
2. Distinguish helpful security work from harmful unauthorized testing.
3. Write a clear, safe vulnerability report using fictional evidence.
4. Describe professional ethics for beginner cybersecurity roles.

## 2. Vocabulary preview

| Term | Meaning |
|---|---|
| Authorization | Permission |
| Scope | Approved boundary |
| Consent | Agreement |
| Rules of engagement | Test rules |
| Disclosure | Reporting a flaw |
| Evidence | Information supporting a finding |

## 3. Beginner-friendly explanation

Cybersecurity skill comes with responsibility. Finding a weakness does not give you permission to exploit it. A professional works within written authorization, follows scope, minimizes harm, protects privacy, and reports findings through the proper channel.

Ethical security work is based on four questions:

1. Do I have permission?
2. Is this inside scope?
3. Could this harm people or systems?
4. How should I report it safely?

## 4. Visual concept map

```text
[Ethical Security Work]
        |
        +-- Permission
        +-- Scope
        +-- Safety
        +-- Evidence
        +-- Disclosure
        +-- Improvement
```

## 5. ASCII diagram: authorization boundary

```text
Approved test scope
+----------------------------------+
| demo.mapletech.example           |
| test accounts only               |
| no production data               |
+----------------------------------+
          |
          v
Outside scope: everything else
```

## 6. Process flowchart: responsible disclosure

```text
Find possible issue
   |
   v
Stop and avoid harm
   |
   v
Check authorization and scope
   |
   +-- Not authorized -> Do not test further -> Report safely if appropriate
   |
   +-- Authorized
       |
       v
Collect minimal evidence -> Write report -> Submit to owner -> Follow up
```

## 7. Architecture diagram

```text
+-----------+      +-------------+      +--------------+
| Researcher| ---> | Report      | ---> | Asset owner  |
+-----------+      +-------------+      +--------------+
      |                  |                    |
      v                  v                    v
permission          evidence             remediation
scope               impact               communication
safety              steps                closure
```

## 8. Daily-life analogy

Seeing a neighbor's open window does not give you permission to climb inside to prove the window is open. A responsible person tells the owner or an appropriate authority without entering.

## 9. Real-world examples

- A student finds a login page error on a school site and reports it instead of testing random passwords.
- A help-desk technician notices a user sharing passwords and documents the risk for the security team.
- A bug bounty participant follows the written rules and avoids production data.
- A SOC analyst preserves evidence and does not access private files unrelated to the incident.

## 10. Common mistakes

| Mistake | Better habit |
|---|---|
| Testing without permission | Get written scope |
| Proving too much | Minimize evidence |
| Sharing publicly first | Report privately |
| Accessing private data | Stop immediately |
| Ignoring policy | Follow rules |

## 11. Threat scenario

You discover that a company website shows a detailed error message. You wonder if it can be exploited. You do not have permission to test the site. Safe action: take a screenshot of the error page if appropriate, do not probe further, and report to the owner through an official security contact or your instructor.

## 12. Interactive exercises

### Drag-and-drop activity: allowed or not allowed

Sort actions into Allowed with scope, Not allowed, or Ask first.

Items: run scan on approved lab VM, test random public website, write report from screenshot, access another user's account, ask instructor for scope, change production data, analyze provided sample email, publish exploit before notice.

### Matching activity

| Concept | Plain example |
|---|---|
| Authorization | Written permission |
| Scope | Approved target list |
| Evidence | Screenshot and timestamp |
| Responsible disclosure | Private report to owner |

### Fill in the blank

1. ________ means permission.
2. ________ defines the boundary of approved work.
3. Responsible disclosure starts with reducing ________.

Answers: Authorization, Scope, harm.

### Multiple choice

You find a real website bug without permission. What should you do?

A. Keep testing until you prove impact.  
B. Access customer data.  
C. Stop and report safely.  
D. Post the bug publicly.  

Correct answer: C.

## 13. Mini lab: write a responsible disclosure report

Estimated time: 45 minutes.

Fictional finding:

```text
Site: training.mapletech.example
Issue: Password reset page reveals whether an email exists.
Observed behavior: "No account found" appears for unknown emails.
Potential risk: Attackers may enumerate valid accounts.
Evidence: Screenshot ID M1-L5-01, time 10:14 AM.
```

Write a report using this structure:

```text
Title:
Summary:
Scope:
Steps to reproduce:
Expected result:
Observed result:
Potential impact:
Evidence:
Safety notes:
Recommendation:
```

## 14. Knowledge check

1. What is authorization?
2. What is scope?
3. Why should evidence be minimal?
4. What is responsible disclosure?
5. Name one action that is never allowed without permission.

## 15. Reflection activity

Write a personal ethics statement beginning with: "When I find a security issue, I will..."

## 16. Professional workflow

```text
Get permission -> Stay in scope -> Minimize harm -> Document clearly -> Report privately -> Support remediation
```

## 17. Interview questions

1. What would you do if you found a vulnerability outside your assignment?
2. Why is written scope important?
3. How do you balance curiosity with ethics?

## 18. Cheat sheet

- Permission first.
- Scope always matters.
- Minimize evidence.
- Do not access private data.
- Report through approved channels.

## 19. Flashcards

| Front | Back |
|---|---|
| Authorization | Permission to act |
| Scope | Approved boundary |
| Evidence | Support for a finding |
| Responsible disclosure | Safe private reporting process |

## 20. Five-minute review

1. Recite the four ethics questions.
2. Define scope.
3. Write one safe report sentence.
4. Name one out-of-scope action.
5. Add your ethics statement to your notes.

---

# Lesson 1.6 - Boss Challenge: The Coffee Shop Incident

## Story

You are working from a coffee shop with a small team from MapleTech. A staff member receives a suspicious message. Another staff member says their files have strange names. A third person found a public post showing a company badge. Your job is to triage safely.

## Boss challenge objectives

1. Analyze multiple clues without clicking unsafe links.
2. Identify risks to accounts, data, devices, and people.
3. Apply P.A.U.S.E. and the professional workflow.
4. Write an incident note for a manager.
5. Recommend three practical improvements.

## Evidence packet

### Evidence A: Suspicious email

```text
From: Payroll Team <payroll@mapletech-benefits.example>
Subject: Action required today - payroll hold

Your payroll deposit is on hold. Sign in now to confirm direct deposit details.
http://mapletech-payroll.example/verify

Do not contact HR. This is an automated security process.
```

### Evidence B: User report

```text
My documents now end in .locked and there is a file called READ_ME_PAY.txt.
The note says I have 24 hours to pay.
```

### Evidence C: Public exposure

```text
A public social media post shows an employee badge, laptop asset tag,
and a whiteboard with a project codename.
```

### Evidence D: Unclear instruction

```text
A team member asks: Should we visit the suspicious website to see what it does?
```

## Required learner deliverables

1. Indicator list for each evidence item.
2. Risk rating: low, medium, or high.
3. Safe next action.
4. Incident note to manager.
5. Three recommendations.
6. Ethics statement explaining what not to do.

## Boss challenge answer guide

| Evidence | Key issue | Risk | Safe action |
|---|---|---|---|
| A | Phishing | High | Report, do not click |
| B | Possible ransomware | High | Report, preserve, follow IR plan |
| C | Oversharing | Medium | Remove post, educate, review exposure |
| D | Unsafe curiosity | High | Do not visit, escalate |

## Sample incident note

```text
Title: Multiple suspicious security events reported by MapleTech staff
Summary: We observed a payroll-themed phishing email, a possible ransomware symptom, and public exposure of company identifiers. No unsafe links were clicked during triage. Recommended immediate actions are to report the phishing email, isolate the affected endpoint according to policy, preserve evidence, remove exposed public content, and notify the security team.
Impact: Potential credential theft, malware infection, and information exposure.
Next steps: Security team triage, endpoint review, password/MFA verification, user awareness message, and backup status check.
```

## Scoring rubric

| Category | Bronze | Silver | Gold | Master |
|---|---|---|---|---|
| Indicator analysis | 3 indicators | 5 indicators | 8 indicators | 10+ indicators |
| Safety | Avoids clicking | Preserves evidence | Uses workflow | Explains why |
| Reporting | Basic note | Clear note | Actionable note | Executive-ready |
| Standards | None | Names one | Maps two | Maps three+ |
| Reflection | Basic | Specific | Behavior change | Career link |

## Module completion checklist

- I can define cyber crime and fraud.
- I can spot phishing warning signs.
- I can explain ransomware at a beginner level.
- I can explain surface, deep, and dark web safely.
- I can describe authorization and scope.
- I can write a safe incident note.
- I can explain what not to do.

## Module final reflection

Answer these prompts:

1. What was the most important safety habit you learned?
2. Which scam tactic would most likely affect you or your workplace?
3. What is one account you will protect first?
4. What cybersecurity career role connects most to this module?
5. What question do you still have?

---

# Module 1 career mapping

## Help desk

Help-desk staff are often the first people to hear about suspicious emails, locked files, login problems, or accidental clicks. This module trains clear questions, calm triage, and escalation.

## Desktop support

Desktop support technicians help users review device security, report malware symptoms, and preserve evidence without making the situation worse.

## Systems administrator

Administrators reduce risk through MFA, account protection, patching, logging, backup verification, and user access controls.

## Network administrator

Network administrators help identify unusual traffic, block malicious domains, and support safe incident containment.

## SOC analyst

SOC analysts use the same beginner workflow at greater scale: collect indicators, triage alerts, document evidence, and escalate.

## Incident responder

Incident responders rely on early reports. This module teaches learners to preserve evidence and avoid unsafe actions.

## Threat hunter

Threat hunters ask structured questions about suspicious behavior. This module introduces the mindset of looking for clues.

## Penetration tester

Ethical hackers must understand permission, scope, and responsible disclosure before learning testing techniques.

## Cloud engineer

Cloud engineers protect identities, logs, backups, and admin accounts. Module 1 habits apply directly to cloud security.

## Security engineer

Security engineers design safeguards such as MFA, filtering, endpoint protection, and reporting pipelines.

## Security architect

Architects use risk thinking to design safer systems, policies, and controls.

## CISO

CISOs need a culture where employees report early, understand risk, and act ethically.

---

# Module 1 printable memory page

```text
P.A.U.S.E.
P - Pause before clicking.
A - Ask who is requesting this and why now.
U - Understand the asset at risk.
S - Save evidence without changing it.
E - Escalate through the right channel.

Never do these without permission:
- Scan systems.
- Test logins.
- Download suspicious files.
- Open suspected criminal sites.
- Share private data.
- Publish vulnerabilities before reporting.
```

## Source and reference notes

This module uses the original W3Schools cybersecurity syllabus only as a topic outline. The instructional content is original and expands the syllabus into a visual-first, standards-aligned academy module.

Primary references used while designing the module:

- W3Schools Cyber Security Syllabus: https://www.w3schools.com/cybersecurity/cybersecurity_syllabus.php
- NIST Cybersecurity Framework 2.0: https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20
- NIST SP 800-61 Rev. 3: https://csrc.nist.gov/pubs/sp/800/61/r3/final
- CIS Critical Security Controls v8.1: https://www.cisecurity.org/controls/cis-controls-list
- CISA Secure Our World: https://www.cisa.gov/secure-our-world
- CISA Phishing Guidance: https://www.cisa.gov/resources-tools/resources/phishing-guidance-stopping-attack-cycle-phase-one
- CISA StopRansomware: https://www.cisa.gov/stopransomware
- FTC Report Fraud: https://reportfraud.ftc.gov/
- VirusTotal documentation: https://docs.virustotal.com/docs/how-it-works
- Microsoft Windows Security documentation: https://support.microsoft.com/en-US/Windows/Security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app
