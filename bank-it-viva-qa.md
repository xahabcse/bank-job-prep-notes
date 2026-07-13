# 💻 Officer (IT) Viva Q&A — Bank Book থেকে Analysis

> **উৎস:** *Comprehensive Banking and Financial Knowledge Book* (BCS & Bank Job Roadmap) — Md. Khaled Masud, Assistant Director, Bangladesh Bank (৬৪ পৃষ্ঠা, ৫৩০+ terminology)
> **ফিল্টার:** পুরো বই পড়ে **Officer (IT)** পদের জন্য যেগুলো সবচেয়ে বেশি জিজ্ঞেস করার সম্ভাবনা — সেগুলো বেছে নেওয়া হয়েছে।
> সাধারণ ব্যাংকিং ভাইভার জন্য দেখো → [[bank-viva]] | Technical (C/SQL/Linux/OOP/Network) → [[note]]

---

## ⚠️ সবার আগে একটা কথা (বইয়ের নিজের সতর্কবার্তা)

বইটা **ইচ্ছাকৃতভাবে CRR/SLR/Repo-এর সংখ্যা দেয়নি**। বইয়ের ভাষায়:
> *"Verify Bangladesh Bank rates and circular values from official sources before publication."*

তাই **সংখ্যা মুখস্থ করার চেয়ে কাজ (function) বোঝা বেশি জরুরি**। তবু ভাইভার আগে বাংলাদেশ ব্যাংকের সর্বশেষ **MPS (Monetary Policy Statement — অর্ধবার্ষিক)** থেকে চলতি হার দেখে যেও।

---

## 📖 Index

| # | Section | Priority |
|---|---------|----------|
| A | [[#🅰️ Section A : Payment Systems (সবচেয়ে বেশি আসবে)]] | ⭐⭐⭐⭐⭐ |
| B | [[#🅱️ Section B : Core Banking & Digital Channel]] | ⭐⭐⭐⭐⭐ |
| C | [[#🔐 Section C : Cyber Security]] | ⭐⭐⭐⭐⭐ |
| D | [[#⚙️ Section D : Operational Risk & Internal Control]] | ⭐⭐⭐⭐ |
| E | [[#🔄 Section E : BCP, DR ও Resilience]] | ⭐⭐⭐⭐ |
| F | [[#🚀 Section F : FinTech, RegTech, Blockchain, CBDC]] | ⭐⭐⭐⭐ |
| G | [[#📊 Section G : Data, MIS, Analytics, AI]] | ⭐⭐⭐ |
| H | [[#🕵️ Section H : AML/CFT — IT দৃষ্টিকোণ]] | ⭐⭐⭐⭐ |
| I | [[#🏦 Section I : General Banking (IT-কেও জানতে হবে)]] | ⭐⭐⭐⭐ |
| J | [[#🎯 Section J : Scenario / Case প্রশ্ন]] | ⭐⭐⭐⭐⭐ |
| K | [[#⚠️ Section K : Exam Trap (বইয়ে চিহ্নিত ফাঁদ)]] | ⭐⭐⭐⭐⭐ |

---
---

# 🅰️ Section A : Payment Systems (সবচেয়ে বেশি আসবে)

> বইয়ের ভাষায়: *"Payment system risk is systemic"* — অর্থাৎ পেমেন্ট সিস্টেম ভেঙে পড়লে পুরো আর্থিক ব্যবস্থা ঝুঁকিতে পড়ে। **Officer (IT)-এর মূল দায়িত্বই এই জায়গায়।**

### Q1: SWIFT কী? ⭐⭐⭐⭐⭐
**Ans:** **Society for Worldwide Interbank Financial Telecommunication** — আন্তর্জাতিক ব্যাংকগুলোর মধ্যে **নিরাপদ আর্থিক বার্তা (message)** আদান-প্রদানের নেটওয়ার্ক।

### Q2: SWIFT কি একটা fund transfer system? 🔥 (বইয়ে চিহ্নিত সবচেয়ে বড় ফাঁদ)
**Ans:** **না।** SWIFT মূলত একটি **messaging system** — এটি **টাকা পাঠায় না, টাকা পাঠানোর নির্দেশ/বার্তা পাঠায়**। প্রকৃত নিষ্পত্তি (settlement) হয় correspondent bank ও Nostro/Vostro হিসাবের মাধ্যমে।
> 💡 এই প্রশ্নটা বইয়ে **বারবার** trap হিসেবে চিহ্নিত। ভুল করলে বড় নম্বর কাটা যাবে।

### Q3: RTGS কী? ⭐⭐⭐⭐⭐
**Ans:** **Real Time Gross Settlement** — **বড় অঙ্কের (high-value)** টাকা **তাৎক্ষণিকভাবে** স্থানান্তরের ব্যবস্থা। "Gross" মানে লেনদেনগুলো **একটি একটি করে চূড়ান্তভাবে** নিষ্পত্তি হয় (batch নয়)।

### Q4: BEFTN কী? RTGS-এর সাথে পার্থক্য? ⭐⭐⭐⭐⭐
**Ans:** **BEFTN = Bangladesh Electronic Fund Transfer Network** — **ব্যাচভিত্তিক (batch)** খুচরা ইলেকট্রনিক লেনদেন (যেমন বেতন প্রদান)।

| | **RTGS** | **BEFTN** |
|--|----------|-----------|
| গতি | **তাৎক্ষণিক (real-time)** | **ব্যাচে** — তাৎক্ষণিক নয় |
| পরিমাণ | বড় অঙ্ক / সময়-সংবেদনশীল | ছোট-মাঝারি, খুচরা |
| নিষ্পত্তি | একটি একটি করে (**gross**) | গুচ্ছ আকারে (batch) |
| উদাহরণ | বড় কর্পোরেট পেমেন্ট | মাসিক বেতন transfer |

### Q5: NPSB কী?
**Ans:** **National Payment Switch Bangladesh** — **আন্তঃব্যাংক** কার্ড ও ডিজিটাল লেনদেন সংযুক্ত করে। এর মাধ্যমেই এক ব্যাংকের কার্ড অন্য ব্যাংকের **ATM/POS**-এ কাজ করে (interoperability)।

### Q6: Clearing আর Settlement-এর পার্থক্য? ⭐⭐⭐⭐
**Ans:**
- **Clearing:** পেমেন্ট নির্দেশ **বিনিময় ও দেনা-পাওনা হিসাব** করার প্রক্রিয়া।
- **Settlement:** তহবিলের **চূড়ান্ত হস্তান্তর**।
> 🧠 মনে রাখো: **Clearing আগে, Settlement পরে।**

### Q7: MFS কী?
**Ans:** **Mobile Financial Services** — মোবাইল অ্যাকাউন্ট/ওয়ালেটের মাধ্যমে আর্থিক সেবা (ক্যাশ-ইন, ক্যাশ-আউট, P2P transfer)। উদাহরণ: **বিকাশ, নগদ**।
> ⚠️ **ফাঁদ:** MFS অ্যাকাউন্ট **পূর্ণাঙ্গ ব্যাংক অ্যাকাউন্টের সমান নয়**; আর MFS provider সবসময় ব্যাংক নাও হতে পারে (তবে নিয়ন্ত্রিত)।

### Q8: Agent Banking কী?
**Ans:** অনুমোদিত **এজেন্টের** মাধ্যমে শাখার বাইরে ব্যাংকিং সেবা — গ্রামীণ এলাকায় আর্থিক অন্তর্ভুক্তির (financial inclusion) প্রধান হাতিয়ার।
> ⚠️ এজেন্ট কাজ করলেও **ঝুঁকির দায় ব্যাংকেরই** থাকে।

### Q9: POS, QR, Chargeback কী?
**Ans:**
- **POS (Point of Sale):** দোকানে কার্ড/ডিজিটাল পেমেন্ট নেওয়ার টার্মিনাল।
- **QR Payment:** QR কোড স্ক্যান করে পেমেন্ট — ক্যাশলেস অর্থনীতিকে সহায়তা করে।
- **Chargeback:** বিরোধ বা প্রতারণার কারণে কার্ড লেনদেন **বাতিল/ফেরত** দেওয়া। → operational ও fraud risk।

### Q10: Nostro আর Vostro অ্যাকাউন্ট? ⭐⭐⭐⭐
**Ans:**
- **Nostro = "Our account with them"** — বিদেশি ব্যাংকে **আমাদের** হিসাব (যেমন নিউইয়র্কের ব্যাংকে BD ব্যাংকের USD হিসাব)।
- **Vostro = "Their account with us"** — আমাদের ব্যাংকে **বিদেশি ব্যাংকের** হিসাব (টাকায়)।

### Q11: BIC, IBAN, Routing Number?
**Ans:**
- **BIC:** Bank Identifier Code — SWIFT নেটওয়ার্কে ব্যাংক চেনার কোড।
- **IBAN:** International Bank Account Number — ⚠️ **বাংলাদেশে সাধারণত IBAN ব্যবহার হয় না**, ব্যবহার হয় **Routing Number + Account Number**।
- **Routing Number:** ক্লিয়ারিং/পেমেন্টে শাখা শনাক্ত করার কোড।

### Q12: Standing Instruction / Direct Debit?
**Ans:** **Standing Instruction** = গ্রাহকের দেওয়া নিয়মিত পেমেন্টের নির্দেশ (যেমন মাসিক কিস্তি) — পেমেন্টের **অটোমেশন**। **Direct Debit** = পূর্ব-অনুমোদিত ভিত্তিতে হিসাব থেকে টাকা কাটা (mandate লাগে)।

[[#📖 Index|⬆️ Index]]

---
---

# 🅱️ Section B : Core Banking & Digital Channel

### Q13: Core Banking System (CBS) কী? ⭐⭐⭐⭐⭐
**Ans:** গ্রাহকের হিসাব ও লেনদেন প্রক্রিয়াকরণের **কেন্দ্রীয়, real-time সফটওয়্যার সিস্টেম** — ব্যাংকের সব শাখা ও ATM একই কেন্দ্রীয় ডেটাবেজে যুক্ত থাকে।
**মূল সুবিধা:** **"Anywhere Banking"** — গ্রাহক যেকোনো শাখা থেকে লেনদেন করতে পারেন।
> বইয়ের ভাষায় CBS হলো **"backbone of banking operations"**।

### Q14: CBS বন্ধ (outage) হলে কী হয়?
**Ans:** এটি **System Risk / Operational Risk** — বইয়ে "Core banking outage" সরাসরি operational risk-এর উদাহরণ। প্রতিকার: **Backup, Disaster Recovery, Cybersecurity, BCP**।

### Q15: STP (Straight Through Processing) কী?
**Ans:** **কোনো ম্যানুয়াল হস্তক্ষেপ ছাড়াই** শুরু থেকে শেষ পর্যন্ত **স্বয়ংক্রিয়** প্রক্রিয়াকরণ। এতে **দক্ষতা বাড়ে ও ভুল কমে**।

### Q16: API Banking / Open Banking কী? ⭐⭐⭐⭐
**Ans:**
- **API:** Application Programming Interface — এক সিস্টেম আরেক সিস্টেমের সাথে যোগাযোগ করার মাধ্যম। এটাই **Open Banking-এর ভিত্তি**।
- **Open Banking:** গ্রাহকের **সম্মতি নিয়ে (consent)** API-এর মাধ্যমে তৃতীয় পক্ষের সাথে ব্যাংক ডেটা নিরাপদে শেয়ার করা।
- **সুবিধা:** উদ্ভাবন ও প্রতিযোগিতা। **ঝুঁকি:** **ডেটা গোপনীয়তা ও তৃতীয় পক্ষের (third-party) ঝুঁকি**।

### Q17: Digital Bank আর Neo Bank-এর পার্থক্য?
**Ans:** **Digital Bank** — মূলত ডিজিটাল চ্যানেলে সেবা দেয়, কিন্তু **লাইসেন্স ও prudential নিয়ম প্রযোজ্য**। **Neo Bank** — ডিজিটাল-only সেবাদাতা, যা **সবসময় লাইসেন্সপ্রাপ্ত ব্যাংক নাও হতে পারে** (নিয়ন্ত্রক মর্যাদা যাচাই করতে হয়)।

### Q18: Branch Banking vs Digital Banking?
**Ans:** Branch = **ভৌত সেবা নেটওয়ার্ক**, সম্পর্কভিত্তিক কিন্তু ব্যয়বহুল। Digital = **প্ল্যাটফর্মভিত্তিক** সেবা, কম খরচে ব্যাপক পরিসর — তবে **cyber ঝুঁকি** বেশি।

### Q19: ডিজিটাল ব্যাংকিং বাংলাদেশের জন্য কেন গুরুত্বপূর্ণ? (বইয়ের model answer) ⭐⭐⭐⭐⭐
**Ans:** *"লেনদেন খরচ কমায়, শাখার বাইরেও সেবা পৌঁছে দেয়, আর্থিক অন্তর্ভুক্তি বাড়ায়, পেমেন্ট দক্ষতা উন্নত করে এবং ভালো সেবার জন্য ডেটা তৈরি করে। বাংলাদেশে **MFS, এজেন্ট ব্যাংকিং ও ইলেকট্রনিক ফান্ড ট্রান্সফার** অনেক মানুষকে আনুষ্ঠানিক অর্থব্যবস্থায় এনেছে। তবে এই সম্প্রসারণের সাথে **সাইবার নিরাপত্তা, ভোক্তা সুরক্ষা, AML মনিটরিং ও আর্থিক সাক্ষরতা** নিশ্চিত করতে হবে।"*
> 💡 বইয়ের নিয়ম: **ডিজিটাল ব্যাংকিংয়ের উত্তরে সবসময় দুই দিক বলবে** — একদিকে inclusion ও efficiency, অন্যদিকে cyber, AML, consumer protection ও operational resilience।

[[#📖 Index|⬆️ Index]]

---
---

# 🔐 Section C : Cyber Security

> Officer (IT)-এর জন্য **সবচেয়ে সম্ভাব্য প্রশ্নক্ষেত্র**। বইয়ের ভাষায়: *"A single weak password, compromised device, phishing email, system outage or insider fraud may cause financial loss and reputational damage."*

### Q20: Cyber Risk কী? ⭐⭐⭐⭐⭐
**Ans:** **সাইবার আক্রমণ, ডেটা ফাঁস বা প্রযুক্তিগত বিকলতার** কারণে আর্থিক বা সুনামগত ক্ষতির ঝুঁকি। ডিজিটাল ব্যাংকিং বাড়ার সাথে এটি বেড়েই চলেছে।

### Q21: Cyber Risk কোন ঝুঁকির অন্তর্ভুক্ত? 🔥 (গুরুত্বপূর্ণ ফাঁদ)
**Ans:** **Operational Risk**-এর অন্তর্ভুক্ত। কারণ operational risk = *failed processes, people, systems or external events* — আর **প্রতারণা ও সাইবার ঘটনা এর মধ্যেই পড়ে**।

### Q22: ব্যাংক কীভাবে Cyber Risk সামলাবে? ⭐⭐⭐⭐⭐
**Ans (৭টা মনে রাখো):**
1. **MFA / Multi-Factor Authentication**
2. **Encryption** (ডেটা এনক্রিপশন)
3. **Access Control** (least privilege)
4. **Fraud Monitoring** ও **Transaction Monitoring**
5. **Incident Response** পরিকল্পনা
6. **Backup ও Disaster Recovery**
7. **Awareness/Training** (কর্মী ও গ্রাহক)

### Q23: প্রধান সাইবার আক্রমণগুলো কী কী? (বইয়ের তালিকা)
| Attack | কী করে | প্রতিকার |
|--------|--------|----------|
| **Phishing** | ভুয়া লগইন পেজ/SMS দিয়ে পাসওয়ার্ড চুরি | সচেতনতা, **MFA**, domain monitoring |
| **Malware** | ক্ষতিকর সফটওয়্যার, ডেটা চুরি (যেমন keylogger) | Endpoint security, patch |
| **Ransomware** | ফাইল এনক্রিপ্ট করে মুক্তিপণ দাবি | **Backup**, endpoint security → BCP ইস্যু |
| **Social Engineering** | মানুষকে ঠকিয়ে তথ্য বের করা (ব্যাংক অফিসার সেজে ফোন) | সচেতনতা প্রশিক্ষণ |
| **Identity Theft** | অন্যের পরিচয়ে ভুয়া হিসাব খোলা | **KYC** নিয়ন্ত্রণ |
| **Insider Threat** | কর্মী নিজের access-এর অপব্যবহার | **Segregation of duties, Audit trail** |
| **API Risk** | দুর্বল তৃতীয় পক্ষের সংযোগ | **API gateway**, security testing |
| **Data Breach** | গ্রাহকের ডেটা ফাঁস | **Encryption, least privilege** |

### Q24: OTP ও MFA?
**Ans:** **OTP** = One Time Password, একবার ব্যবহারযোগ্য কোড (SMS-এ আসে)। ⚠️ **OTP কখনো কারও সাথে শেয়ার করা যাবে না।**
**MFA** = Multi-Factor Authentication — একাধিক উপায়ে যাচাই (পাসওয়ার্ড + OTP/বায়োমেট্রিক)। শুধু পাসওয়ার্ডের চেয়ে **অনেক বেশি নিরাপদ**।

### Q25: Encryption ও Key Management?
**Ans:** **Encryption** = ডেটাকে এমনভাবে এনকোড করা যাতে অনুমোদিত ব্যক্তি ছাড়া কেউ পড়তে না পারে — **তথ্য নিরাপত্তার মূল নিয়ন্ত্রণ**। **Decryption** = সঠিক key দিয়ে আবার পাঠযোগ্য করা।
**Key Management** = ক্রিপ্টোগ্রাফিক key-এর ব্যবস্থাপনা (যেমন **HSM** দিয়ে)। ⚠️ **key management দুর্বল হলে encryption অর্থহীন।**

### Q26: Tokenization কী?
**Ans:** সংবেদনশীল ডেটাকে (যেমন কার্ড নম্বর) একটি **অ-সংবেদনশীল token** দিয়ে প্রতিস্থাপন করা — ফলে ডেটা ফাঁস হলেও **ক্ষতি অনেক কম** হয়।

### Q27: Penetration Testing আর Vulnerability Assessment-এর পার্থক্য? ⭐⭐⭐⭐
**Ans:**
- **Vulnerability Assessment:** সিস্টেম **স্ক্যান করে দুর্বলতা খুঁজে বের করা** (তালিকা তৈরি)।
- **Penetration Testing:** অনুমতি নিয়ে **আসলেই আক্রমণ করে দেখা** যে দুর্বলতা কাজে লাগানো যায় কিনা (ethical hacking)।
> 🧠 VA = **খুঁজে বের করা**; PT = **কাজে লাগিয়ে প্রমাণ করা** (বেশি গভীর)।

### Q28: Patch Management কেন জরুরি?
**Ans:** সফটওয়্যারের নিরাপত্তা-ত্রুটি সারাতে **আপডেট (patch) প্রয়োগ** করা — যেমন core banking-এর security patch। ⚠️ **দেরি করলেই সাইবার ঝুঁকি বেড়ে যায়।**

### Q29: Incident Response কী?
**Ans:** নিরাপত্তা/পরিচালন ঘটনা ঘটলে তা **সামলানোর সুসংগঠিত প্রক্রিয়া**। ⚠️ এখানে **সময়ই মূল বিষয় (time matters)** — দ্রুত শনাক্ত, নিয়ন্ত্রণ ও পুনরুদ্ধার।
এরপর **Root Cause Analysis** করে বের করতে হয় ঘটনাটি কেন ঘটল, যাতে পুনরাবৃত্তি না হয়।

### Q30: Audit Trail কী? ⭐⭐⭐⭐
**Ans:** সিস্টেমে **কে, কখন, কী করেছে** তার রেকর্ড (login/approval log)। ⚠️ তদন্তের জন্য **অত্যাবশ্যক** — insider fraud ধরতে এটাই প্রধান হাতিয়ার।

[[#📖 Index|⬆️ Index]]

---
---

# ⚙️ Section D : Operational Risk & Internal Control

### Q31: Operational Risk কী? ⭐⭐⭐⭐⭐
**Ans:** **ব্যর্থ প্রক্রিয়া (process), মানুষ (people), সিস্টেম (systems) বা বাহ্যিক ঘটনা (external events)** থেকে সৃষ্ট ক্ষতির ঝুঁকি।
> 💡 **IT-এর জন্য মূল কথা:** **প্রতারণা (fraud), সাইবার আক্রমণ ও সিস্টেম বিকল** — সবই এই ঝুঁকির মধ্যে পড়ে।

| ধরন | উদাহরণ | নিয়ন্ত্রণ |
|-----|--------|-----------|
| Process risk | ভুল হিসাবে টাকা জমা | **Maker-checker, Reconciliation** |
| People risk | কর্মীর প্রতারণা/অবহেলা | **Segregation of duties, Audit trail** |
| **System risk** | **Core banking outage** | **Backup, DR, Cybersecurity** |
| External risk | প্রাকৃতিক দুর্যোগ, **সাইবার আক্রমণ** | **BCP**, বীমা, incident response |

### Q32: Maker-Checker কী? ⭐⭐⭐⭐
**Ans:** একজন লেনদেন **তৈরি (maker)** করবে, আরেকজন তা **যাচাই ও অনুমোদন (checker)** করবে। এটি **operational error ও প্রতারণা কমানোর ক্লাসিক internal control**।

### Q33: Segregation of Duties কী?
**Ans:** একই ব্যক্তির হাতে সব ক্ষমতা না রেখে **কাজ ভাগ করে দেওয়া** — যাতে একজন একাই প্রতারণা করতে না পারে।

### Q34: Three Lines of Defense কী? ⭐⭐⭐⭐
**Ans:**
1. **প্রথম স্তর:** ব্যবসায়িক ইউনিট/শাখা — দৈনন্দিন কাজে **ঝুঁকির মালিক**।
2. **দ্বিতীয় স্তর:** ঝুঁকি ব্যবস্থাপনা ও **কমপ্লায়েন্স** — নীতি নির্ধারণ ও নজরদারি।
3. **তৃতীয় স্তর:** **Internal Audit** — স্বাধীন নিশ্চয়তা (assurance)।

### Q35: KRI আর KPI-এর পার্থক্য? 🔥 (বইয়ে চিহ্নিত ফাঁদ)
**Ans:**
- **KRI (Key Risk Indicator):** **ঝুঁকি বাড়ছে** এমন সংকেত (যেমন failed login সংখ্যা, NPL trend)।
- **KPI (Key Performance Indicator):** **কর্মক্ষমতা** পরিমাপ (যেমন deposit growth, ROA)।
> 🧠 KRI = ঝুঁকির সতর্কবার্তা; KPI = পারফরম্যান্সের মাপকাঠি। **দুটো এক নয়।**

[[#📖 Index|⬆️ Index]]

---
---

# 🔄 Section E : BCP, DR ও Resilience

### Q36: BCP আর DR-এর পার্থক্য? ⭐⭐⭐⭐⭐
**Ans:**
- **BCP (Business Continuity Plan):** বিপর্যয়ের সময়ও **পুরো ব্যাংকের গুরুত্বপূর্ণ কার্যক্রম** চালু রাখার পরিকল্পনা (ব্যাপক)।
- **DR (Disaster Recovery):** বড় সিস্টেম বিকলের পর **IT সিস্টেম পুনরুদ্ধার** (যেমন backup থেকে core banking ফিরিয়ে আনা)।
> 🧠 **DR হলো BCP-এর অংশ, কিন্তু শুধু IT-কেন্দ্রিক।**

### Q37: RTO আর RPO কী? ⭐⭐⭐⭐
**Ans:**
- **RTO (Recovery Time Objective):** সেবা পুনরুদ্ধারে **সর্বোচ্চ কত সময়** নেওয়া যাবে। (যেমন: RTGS নির্দিষ্ট ঘণ্টার মধ্যে ফিরিয়ে আনতে হবে)
- **RPO (Recovery Point Objective):** সর্বোচ্চ **কতটুকু ডেটা হারানো** গ্রহণযোগ্য। (যেমন: সর্বোচ্চ ১৫ মিনিটের ডেটা)
> 🧠 **RTO = সময়ের সীমা; RPO = ডেটা হারানোর সীমা** (backup কত ঘনঘন নিতে হবে তা ঠিক করে)।

### Q38: Operational Resilience কী?
**Ans:** প্রযুক্তিগত বিকলতা, সাইবার আক্রমণ বা প্রাকৃতিক দুর্যোগের মধ্যেও ব্যাংক যেন **গুরুত্বপূর্ণ সেবা চালু রাখতে পারে** — সেই সক্ষমতা।

### Q39: Data Center আর DR Site?
**Ans:** **DC** = মূল সার্ভার ও ডেটা যেখানে। **DR Site** = দূরবর্তী **বিকল্প কেন্দ্র**, মূল DC অচল হলে সেখান থেকে সেবা চালু থাকে। ব্যাংকের জন্য এটি **বাধ্যতামূলক**।

[[#📖 Index|⬆️ Index]]

---
---

# 🚀 Section F : FinTech, RegTech, Blockchain, CBDC

### Q40: FinTech, RegTech, SupTech — তিনটার পার্থক্য? ⭐⭐⭐⭐
| Term | কী | উদাহরণ |
|------|-----|--------|
| **FinTech** | প্রযুক্তিনির্ভর **আর্থিক উদ্ভাবন** | ডিজিটাল ওয়ালেট, robo-advice |
| **RegTech** | **নিয়ন্ত্রক কমপ্লায়েন্স** সহজ করার প্রযুক্তি | **স্বয়ংক্রিয় AML মনিটরিং** |
| **SupTech** | **তত্ত্বাবধায়ক/নিয়ন্ত্রক সংস্থার** ব্যবহৃত প্রযুক্তি | কেন্দ্রীয় ব্যাংকের ডেটা analytics |

> 💡 FinTech ব্যাংকের **প্রতিযোগীও হতে পারে, অংশীদারও হতে পারে**।

### Q41: Blockchain কী? এটা কি Cryptocurrency? 🔥 (ফাঁদ)
**Ans:** **Blockchain** = **Distributed Ledger Technology** — নেটওয়ার্কজুড়ে লেনদেনের রেকর্ড রাখার প্রযুক্তি।
⚠️ **Blockchain ≠ Cryptocurrency।** Blockchain একটি **প্রযুক্তি**; cryptocurrency সেই প্রযুক্তির একটি **প্রয়োগ** মাত্র।

### Q42: CBDC আর Cryptocurrency-র পার্থক্য? ⭐⭐⭐⭐⭐
**Ans:**
- **CBDC (Central Bank Digital Currency):** কেন্দ্রীয় ব্যাংক ইস্যু করে — এটি **কেন্দ্রীয় ব্যাংকের দায় (liability)**। যেমন "ডিজিটাল টাকা" ধারণা।
- **Cryptocurrency:** ব্যক্তিগত ডিজিটাল সম্পদ (যেমন Bitcoin) — **কোনো কেন্দ্রীয় ব্যাংকের দায় নয়**।
> 🧠 মূল পার্থক্য: **CBDC = কেন্দ্রীয় ব্যাংকের দায়; Crypto = নয়।**

### Q43: CBDC নিয়ে বাংলাদেশের জন্য কী বলবে?
**Ans:** সুযোগ — **পেমেন্ট দক্ষতা, আর্থিক অন্তর্ভুক্তি, নিষ্পত্তির গতি ও monetary sovereignty**। ঝুঁকি/বিবেচ্য — **সাইবার নিরাপত্তা, গোপনীয়তা, মুদ্রানীতিতে প্রভাব ও অবকাঠামোর প্রস্তুতি**। উভয় দিক বললে ভালো উত্তর হবে।

[[#📖 Index|⬆️ Index]]

---
---

# 📊 Section G : Data, MIS, Analytics, AI

### Q44: MIS কী?
**Ans:** **Management Information System** — ব্যবস্থাপনার সিদ্ধান্ত নেওয়ার জন্য তথ্য সরবরাহকারী সিস্টেম (যেমন দৈনিক তারল্য প্রতিবেদন)। **MIS-এর মান ভালো না হলে governance দুর্বল হয়।**

### Q45: Data Governance ও Data Quality?
**Ans:**
- **Data Governance:** ডেটার **মান, মালিকানা ও নিরাপত্তা** নিশ্চিত করার কাঠামো।
- **Data Quality:** ডেটার **নির্ভুলতা, পূর্ণতা, সময়োপযোগিতা ও সামঞ্জস্য**।
> ⚠️ **খারাপ ডেটা → ভুল সিদ্ধান্ত** (যেমন ভুল NPL রিপোর্টিং)।

### Q46: ব্যাংকে Data Analytics-এর ব্যবহার?
**Ans:** **Credit Scoring** (ঋণ ঝুঁকি নির্ণয়), **Fraud Detection** (প্রতারণা শনাক্ত), **Customer Segmentation**।

### Q47: Digital Lending কী? এর ঝুঁকি?
**Ans:** **ইলেকট্রনিক অনবোর্ডিং, বিকল্প ডেটা (alternative data), স্কোরিং মডেল ও স্বয়ংক্রিয় সিদ্ধান্ত ইঞ্জিন** ব্যবহার করে ঋণ দেওয়া। সময় বাঁচে, বেশি মানুষ ঋণ পায়।
**ঝুঁকি:** দুর্বল মডেল **অন্যায্য সিদ্ধান্ত বা লুকানো ঋণঝুঁকি** তৈরি করতে পারে।
**নিয়ন্ত্রণ:** **Model validation, fair lending, data quality, privacy protection, এবং ব্যতিক্রম ক্ষেত্রে মানুষের তদারকি (human oversight)**।

### Q48: Model Risk কী? ⭐⭐⭐
**Ans:** **ভুল ডিজাইন বা ভুল ব্যবহারের কারণে** আর্থিক মডেল থেকে সৃষ্ট ক্ষতির ঝুঁকি (যেমন ত্রুটিপূর্ণ credit scoring model)।

### Q49: ব্যাংকিং risk management-এ AI?
**Ans:** সুবিধা — **অটোমেশন, স্কোরিং, মনিটরিং**। ঝুঁকি — **model risk ও পক্ষপাত (bias)**। তাই মানুষের তদারকি ও মডেল যাচাই অপরিহার্য।

[[#📖 Index|⬆️ Index]]

---
---

# 🕵️ Section H : AML/CFT — IT দৃষ্টিকোণ

> IT অফিসারকে জিজ্ঞেস করা হতে পারে: **"AML system কীভাবে কাজ করে?"** — কারণ transaction monitoring মূলত একটি **সফটওয়্যার সিস্টেম**।

### Q50: KYC, AML, CFT?
**Ans:** **KYC** = গ্রাহকের পরিচয় ও ঝুঁকি যাচাই (AML-এর প্রথম প্রতিরক্ষা)। **AML** = ব্যাংকিং চ্যানেলে অবৈধ অর্থ ঠেকানো। **CFT** = সন্ত্রাসে অর্থায়ন প্রতিরোধ।

### Q51: STR আর CTR-এর পার্থক্য? 🔥 (খুব কমন ফাঁদ)
**Ans:**
- **STR (Suspicious Transaction Report):** **সন্দেহের ভিত্তিতে** — টাকার অঙ্ক যাই হোক। ⚠️ **গ্রাহককে জানানো যাবে না।**
- **CTR (Cash Transaction Report):** **নির্দিষ্ট সীমার (threshold) উপরে** নগদ লেনদেনের রিপোর্ট।
> 🧠 **STR = সন্দেহভিত্তিক; CTR = সীমাভিত্তিক।**

### Q52: Money Laundering-এর ৩টি ধাপ? ⭐⭐⭐⭐⭐
**Ans:** **Placement → Layering → Integration**
1. **Placement:** অবৈধ নগদ টাকা ব্যবস্থায় ঢোকানো।
2. **Layering:** জটিল লেনদেনের স্তর তৈরি করে উৎস আড়াল করা।
3. **Integration:** টাকাকে বৈধ দেখিয়ে ব্যবহার (যেমন জমি কেনা)।

### Q53: Transaction Monitoring System কী?
**Ans:** লেনদেন পর্যবেক্ষণ করে **অস্বাভাবিক/সন্দেহজনক** কার্যকলাপ শনাক্ত করার সিস্টেম (যেমন গ্রাহকের প্রোফাইলের সাথে অসঙ্গতিপূর্ণ বড় নগদ জমা) → প্রয়োজনে **STR** দাখিল।
> 💡 এখানেই **RegTech** কাজে লাগে — **স্বয়ংক্রিয় AML মনিটরিং**।

### Q54: Beneficial Owner ও PEP?
**Ans:** **Beneficial Owner** = যে **প্রকৃত ব্যক্তি** শেষ পর্যন্ত হিসাব/প্রতিষ্ঠানের মালিক বা নিয়ন্ত্রক। **PEP (Politically Exposed Person)** = গুরুত্বপূর্ণ সরকারি পদে থাকা ব্যক্তি — **উচ্চ AML ঝুঁকি**, তাই **EDD (Enhanced Due Diligence)** লাগে।

[[#📖 Index|⬆️ Index]]

---
---

# 🏦 Section I : General Banking (IT-কেও জানতে হবে)

> IT পদ হলেও বোর্ড **মৌলিক ব্যাংকিং** জিজ্ঞেস করবেই। এই ১০টা minimum জানতেই হবে।

### Q55: CAR কী? 🔥 (সবচেয়ে কমন MCQ trap)
**Ans:** **Capital Adequacy Ratio = Eligible Capital ÷ Risk-Weighted Assets (RWA) × 100**
⚠️ **CAR = Capital ÷ Total Assets নয়!** — এটাই বইয়ে চিহ্নিত প্রধান ফাঁদ।
*উদাহরণ: Capital 150, RWA 1000 → CAR = 15%*

### Q56: CAMELS কী?
**Ans:** ব্যাংক তদারকির রেটিং কাঠামো — **C**apital, **A**sset quality, **M**anagement, **E**arnings, **L**iquidity, **S**ensitivity to market risk.
> 💡 বাংলাদেশে **Asset Quality ও Management** সবচেয়ে গুরুত্বপূর্ণ (NPL ও governance দুর্বলতার কারণে)।

### Q57: CRR আর SLR-এর পার্থক্য? ⭐⭐⭐⭐⭐
**Ans:**
- **CRR (Cash Reserve Ratio):** আমানতের একটি অংশ **নগদে বাংলাদেশ ব্যাংকে** রাখতে হয়।
- **SLR (Statutory Liquidity Ratio):** আমানতের একটি অংশ **তরল সম্পদে** (নগদ, সরকারি সিকিউরিটি) **ব্যাংকের নিজের কাছে** রাখতে হয়।
> 🧠 **CRR → BB-তে জমা; SLR → নিজের কাছে তরল সম্পদ।**
> ⚠️ শতকরা হার বই দেয়নি — **সর্বশেষ MPS দেখে যাও**।

### Q58: Repo আর Reverse Repo?
**Ans:** **Repo** = বাংলাদেশ ব্যাংক ব্যাংকগুলোকে **স্বল্পমেয়াদে টাকা ধার দেয়** (প্রধান policy signal)। **Reverse Repo** = BB ব্যাংক থেকে **অতিরিক্ত তারল্য শুষে নেয়**।
> ⚠️ **Reverse repo সাধারণত repo-র চেয়ে কম।**
**Interest Rate Corridor:** **SLF = উপরের সীমা (ceiling), SDF = নিচের সীমা (floor)**, আর **Repo/Policy rate** নীতির অবস্থান নির্দেশ করে।

### Q59: NPL কী? কেন ক্ষতিকর?
**Ans:** **Non-Performing Loan** — যে ঋণ শর্ত অনুযায়ী পরিশোধ হচ্ছে না (সাধারণত **৯০ দিনের বেশি** overdue)।
**ক্ষতিকর কেন:** provisioning বাড়ে → **মুনাফা কমে** → **মূলধন ক্ষয় হয় (capital erosion)** → নতুন ঋণ দেওয়ার সক্ষমতা কমে → **আস্থা নষ্ট হয়**।
**Loan Classification:** **Standard → SMA → Substandard → Doubtful → Bad/Loss** (Bad/Loss-এ সাধারণত **১০০% provision**)।

### Q60: Basel III কী?
**Ans:** ২০০৮ সংকটের পর প্রণীত বৈশ্বিক কাঠামো — **মূলধনের গুণগত মান (CET1), তারল্য (LCR, NSFR) ও leverage** শক্তিশালী করে।
- **LCR ≥ 100%** (৩০ দিনের চাপ সামলানোর তরল সম্পদ)
- **NSFR ≥ 100%** (দীর্ঘমেয়াদি স্থিতিশীল তহবিল)
- **Leverage Ratio** — ঝুঁকি-ভারহীন backstop (Basel-এ ৩% ধারণা)

### Q61: Expected Loss-এর সূত্র? ⭐⭐⭐⭐
**Ans:** **EL = PD × LGD × EAD**
(**PD** = Probability of Default, **LGD** = Loss Given Default, **EAD** = Exposure at Default)

### Q62: 5 Cs of Credit? (বইয়ে "very common viva question")
**Ans:** **Character, Capacity, Capital, Collateral, Conditions**
> 💡 **Collateral নয়, Cash flow-ই প্রাথমিক পরিশোধের উৎস** — collateral গৌণ নিরাপত্তা মাত্র।

### Q63: LC কি পণ্যের মান নিশ্চিত করে? 🔥 (ফাঁদ)
**Ans:** **না।** LC **কাগজপত্রের (documents) ভিত্তিতে** কাজ করে, **পণ্য সরেজমিনে যাচাই করে না**।

### Q64: Bangladesh Bank-এর প্রধান কাজ?
**Ans:** মুদ্রানীতি, ব্যাংক নিয়ন্ত্রণ ও তদারকি, নোট ইস্যু, সরকারের ব্যাংকার, **ব্যাংকের ব্যাংক ও Lender of Last Resort**, বৈদেশিক মুদ্রার রিজার্ভ ব্যবস্থাপনা এবং ⭐ **Payment System তদারকি**।
> 💡 IT পদপ্রার্থী হিসেবে **Payment System oversight**-টা জোর দিয়ে বলবে — এটাই তোমার কাজের সাথে সবচেয়ে সম্পর্কিত।

[[#📖 Index|⬆️ Index]]

---
---

# 🎯 Section J : Scenario / Case প্রশ্ন

> বোর্ড দেখতে চায় তুমি **আতঙ্কিত না হয়ে ধাপে ধাপে (procedurally)** ভাবতে পারো কিনা।

### 🔥 Q65: "একজন গ্রাহক অভিযোগ করলেন তাঁর হিসাব থেকে অননুমোদিত ডিজিটাল লেনদেন হয়েছে — আপনি কী করবেন?" ⭐⭐⭐⭐⭐
**(বইয়ের ধাপ — এটাই Officer (IT)-এর সবচেয়ে সম্ভাব্য case প্রশ্ন)**

1. **প্রয়োজনে চ্যানেল ব্লক করুন** (আরও ক্ষতি ঠেকাতে কার্ড/অ্যাকাউন্ট/অ্যাপ access বন্ধ)
2. **প্রমাণ সংরক্ষণ করুন** (log, audit trail — নষ্ট হতে দেওয়া যাবে না)
3. **লেনদেনের trail যাচাই করুন** (কখন, কোথা থেকে, কোন device/IP)
4. **অভিযোগ নীতি (complaint policy) অনুসরণ করুন** — নির্ধারিত সময়সীমা মেনে
5. **IT ও Compliance টিমের সাথে সমন্বয় করুন**
6. **গ্রাহককে সচেতন করুন** (OTP/PIN কখনো শেয়ার না করা)

> 💡 **কখনোই বলবে না** "আমি নিজে ঠিক করে ফেলব" বা "গ্রাহকের দোষ"। **ধাপ + escalation + documentation** — এটাই সঠিক উত্তর।

### Q66: "Core Banking System হঠাৎ বন্ধ হয়ে গেল — কী করবেন?"
**Ans:** ১) ঘটনা **শনাক্ত ও শ্রেণিবদ্ধ** করুন (incident response চালু)। ২) **সংশ্লিষ্ট কর্তৃপক্ষকে জানান** (escalation)। ৩) **DR site**-এ switch করার সিদ্ধান্ত (RTO-এর মধ্যে সেবা ফেরানো)। ৪) গ্রাহক ও শাখাকে **যোগাযোগের মাধ্যমে অবহিত** রাখুন। ৫) পুনরুদ্ধারের পর **Root Cause Analysis** ও প্রতিবেদন।

### Q67: "ব্যাংকের সার্ভারে Ransomware আক্রমণ হলো — কী করবেন?"
**Ans:** ১) আক্রান্ত সিস্টেম **নেটওয়ার্ক থেকে বিচ্ছিন্ন (isolate)** করুন। ২) **Incident Response** টিম সক্রিয় করুন। ৩) **মুক্তিপণ দেওয়া সমাধান নয়** — **পরিষ্কার backup থেকে পুনরুদ্ধার** করুন (এজন্যই নিয়মিত backup ও DR দরকার)। ৪) নিয়ন্ত্রক সংস্থাকে জানান। ৫) **Patch ও Root Cause Analysis** করে দুর্বলতা বন্ধ করুন।

[[#📖 Index|⬆️ Index]]

---
---

# ⚠️ Section K : Exam Trap (বইয়ে চিহ্নিত ফাঁদ)

> এগুলো ভুল করলে বোর্ড সাথে সাথে ধরে ফেলবে। **মুখস্থ করে ফেলো।**

| # | ফাঁদ | ✅ সঠিক উত্তর |
|---|------|---------------|
| 1 | SWIFT কি টাকা পাঠায়? | ❌ না — এটি **messaging**, settlement নয় |
| 2 | CAR = Capital ÷ Total Assets? | ❌ না — **Capital ÷ RWA** |
| 3 | RTGS আর BEFTN কি একই? | ❌ না — RTGS **real-time gross**, BEFTN **batch** |
| 4 | Blockchain = Cryptocurrency? | ❌ না — blockchain একটি **প্রযুক্তি** |
| 5 | CBDC = Cryptocurrency? | ❌ না — **CBDC কেন্দ্রীয় ব্যাংকের দায়**, crypto নয় |
| 6 | STR কি অঙ্কের ভিত্তিতে? | ❌ না — **সন্দেহভিত্তিক**; CTR **সীমাভিত্তিক** |
| 7 | Cyber risk কি আলাদা ঝুঁকি? | এটি **Operational Risk**-এর অন্তর্ভুক্ত |
| 8 | KRI = KPI? | ❌ না — KRI **ঝুঁকির সংকেত**, KPI **পারফরম্যান্স** |
| 9 | Penetration Test = Vulnerability Assessment? | ❌ না — PT **কাজে লাগিয়ে দেখে**, VA শুধু **খুঁজে বের করে** |
| 10 | RTO = RPO? | ❌ না — RTO **সময়**, RPO **ডেটা হারানোর সীমা** |
| 11 | DR = BCP? | ❌ না — **DR হলো BCP-এর IT অংশ** |
| 12 | LC কি পণ্যের মান নিশ্চিত করে? | ❌ না — **কাগজপত্রভিত্তিক** |
| 13 | Deposit কি ব্যাংকের asset? | ❌ না — **Deposit ব্যাংকের liability**, Loan হলো asset |
| 14 | Nostro/Vostro গুলিয়ে ফেলা | **Nostro = our account with them**; **Vostro = their account with us** |
| 15 | বাংলাদেশে কি IBAN ব্যবহার হয়? | সাধারণত **না** — **Routing Number** ব্যবহার হয় |
| 16 | Clearing আর Settlement একই? | ❌ না — **Clearing আগে, Settlement পরে (চূড়ান্ত)** |

[[#📖 Index|⬆️ Index]]

---
---

# 🗣️ উত্তর দেওয়ার কৌশল (বইয়ের নিজস্ব পরামর্শ)

### ⭐ Viva-র ৪ ধাপের উত্তর ফর্মুলা
> **Definition → Example → Bangladesh Relevance → Policy/Risk Implication**

**উদাহরণ (RTGS):**
> *"RTGS হলো Real Time Gross Settlement — বড় অঙ্কের টাকা তাৎক্ষণিকভাবে একটি একটি করে নিষ্পত্তি হয় **(definition)**। যেমন বড় কর্পোরেট পেমেন্ট **(example)**। বাংলাদেশ ব্যাংক এটি পরিচালনা করে এবং উচ্চমূল্যের লেনদেন এর মাধ্যমেই হয় **(BD relevance)**। তবে এটি সবসময় চালু (uptime) থাকা জরুরি — কারণ downtime হলে systemic payment risk তৈরি হয়, তাই DR ও BCP অপরিহার্য **(risk implication)**।"*

### 📏 অন্যান্য নিয়ম
- **উত্তরের দৈর্ঘ্য: ২০-৪০ সেকেন্ড।** বেশি বললে নতুন প্রশ্নের ফাঁদে পড়বে।
- **PREP method:** **P**oint → **R**eason → **E**xample → **P**oint।
- Technical উত্তরকে **ব্যাংকিংয়ের সাথে জুড়ে দাও** — এটাই তোমাকে আলাদা করবে।

---

> ✅ **শেষ কথা:** Officer (IT) ভাইভায় তোমার সবচেয়ে বড় সুবিধা — **Payment System + Cyber Security + Core Banking**। এই তিনটায় তুমি অন্যদের চেয়ে ভালো বলতে পারবে। সাথে মৌলিক ব্যাংকিং (CAR, CAMELS, NPL, CRR/SLR) জানা থাকলেই যথেষ্ট। শুভকামনা! 🚀

[[#📖 Index|⬆️ Index]]
