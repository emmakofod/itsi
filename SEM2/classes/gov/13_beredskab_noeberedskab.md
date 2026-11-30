# Beredskab & Nødberedskab – Test, Årshjul, review, test af beredskab – Eksamensopgave – Kick-off

## Opgave

### Person #1

- **ISO 27001:** The certifiable standard for building and running an ISMS (Information Security Management System) – the "what".
- **Risk management:** Identify, analyse, treat and monitor risks. Treatment = accept, reduce, transfer or avoid.
- **Likelihood × Impact:** How likely something is × how bad it would be = the risk score, used to prioritise.
- **Physical security:** Protecting buildings, rooms and hardware – locks, access cards, CCTV, fire protection.

### Person #2

- **Intended vs. unintended risk:** Intended = a risk you knowingly accept (e.g. launching before full testing). Unintended = a risk you didn't plan for or didn't know about.
- **Risk appetite:** How much risk the organisation is willing to accept to reach its goals. Residual risk (what is left after mitigation) must stay within the risk appetite.
- **ISO 27002:** Catalogue of security controls (93 in the 2022 version) with implementation guidance – the "how" behind ISO 27001.
- **Risk assessment template?** No. ISO 27001 requires a risk assessment but not how; ISO 27005 gives method guidance, but no template either.

### Plenum reflection

27001 says what, 27002 says how, and risk management decides which controls you actually need.

## Security contingency plans

Be prepared: have a plan ready **before** an incident happens.

**Incidents that can cause serious operational disruption**
- Hacker attacks – data destroyed or vital servers overloaded (DoS)
- Hardware failure
- Failure of vital dependent infrastructure – power, internet lines
- Thieves or terrorists physically intruding

**What we need**
- A **disaster recovery plan (DRP)** – to survive we must be able to reconstruct our vital structure
- The **level, quality and recovery time** must be defined
- The plans must be stored so they are **available despite the incident** they are meant to recover from
- For special systems: plans for **continuity during recovery** → Business Continuity Management

## BCM – Business Continuity Management

- Recognise every process in the annual wheel and **find the matching ISO 27002 controls**
- Define a **policy in the ISMS** that, based on risk assessment, decides the level at which disaster recovery must be followed by a **BCP**
- Besides risk assessment, **RPO and RTO** are the key markers for deciding where a BCP is needed

### Exercise: annual wheel processes → matching ISO 27002 controls

ISO 27002:2022 numbers. The 2013/2017 Annex A numbers (the course literature) are in brackets.

| Process in the annual wheel | ISO 27002:2022 control(s) | ISO 27001 clause |
| --- | --- | --- |
| Risk assessment / risk review | 5.9 Inventory of assets, 5.12 Classification of information | 6.1, 8.2 Risk assessment, 8.3 Risk treatment |
| Update policies and procedures | 5.1 Policies for information security, 5.37 Documented operating procedures | 5.2 Policy |
| Disaster recovery test | 5.30 ICT readiness for business continuity, 8.13 Information backup (A.12.3), 8.14 Redundancy (A.17.2) | 8.1 Operational planning |
| BCP test | 5.29 Information security during disruption (A.17.1) | 8.1 |
| Incident log review | 5.24–5.28 Incident management: planning, assessment, response, learning, evidence (A.16) | 10.2 Nonconformity & corrective action |
| Monitoring and log review | 8.15 Logging, 8.16 Monitoring activities (A.12.4) | 9.1 Monitoring & measurement |
| Internal audit | 5.35 Independent review of information security, 5.36 Compliance with policies (A.18.2) | 9.2 Internal audit |
| User access review | 5.15 Access control, 5.18 Access rights, 8.2 Privileged access rights (A.9) | – |
| Awareness campaigns | 6.3 Information security awareness, education and training (A.7.2.2) | 7.3 Awareness |
| Vulnerability scans and patching | 8.8 Management of technical vulnerabilities (A.12.6) | – |
| Supplier review (e.g. Operations4all) | 5.19–5.22 Supplier relationships (A.15) | 8.1 |
| GDPR / legal check | 5.31 Legal requirements, 5.34 Privacy and protection of PII (A.18.1) | – |
| SoA update | All Annex A controls | 6.1.3 d) Statement of Applicability |
| Annual report + management review | 5.4 Management responsibilities | 9.3 Management review, 10.1 Continual improvement |

## Recovery + business continuity – key terms

- **DRP (Disaster Recovery Plan):** How we restore systems and data after a disaster.
- **BCP (Business Continuity Planning):** How the business keeps running *during* the recovery – recovery alone is often not enough.
- **BIA (Business Impact Analysis):** Where the business defines its requirements (RPO, RTO, MAO).
- **RPO – Recovery Point Objective:** The maximum amount of data (time span) we accept to lose – measured back to the latest valid backup.
- **RTO – Recovery Time Objective:** The time it takes to restore operations.
- **MAO – Maximum Acceptable Outage:** The longest total outage the business can survive. RTO must fit inside MAO.

**Timeline**
![timeline](image-38.png)

## If you're doing the contingency planning…

Imagine the disaster – everything is gone!

- **Print the procedures** – you may have to act during a major power failure
- Start **both** the BCP team and the disaster recovery team (DR is part of BCM)
- **Backup agents** for all vital data – backup windows are tricky; agents are needed for big data and 24x7x365 systems
- Stopping services for a clean backup may be necessary – make a **time schedule** so one unavailable service doesn't block another process
- **Infrastructure matters too:** what good is your backup without infrastructure? AD, user containers, firewall rules, network design, IP segments are vital information
- **Back up all settings and installations** – make installations repeatable (e.g. Jenkins / automation)
- **A backup is a true copy** – it needs exactly the same security level as the original

## When do we have a disaster – and what do we do?

- **Triggers:** the plan defines when it is activated
- **Authority:** who is in charge? Inform that person immediately for instructions
- **Damage control:** understand the impact and whether the incident is ongoing (e.g. intrusion → cutting the internet connection seems smart, but is it?)
- **Communication strategy:** who is alerted first, which teams are called, is anything vital or life-threatening? Inform authorities, activate emergency plans
- **Start BCP procedures** and make sure operations has started disaster recovery

## Recovery test – ISO 27001 compliance

**All assets must have disaster recovery plans – and they must be tested**
- Best: all systems tested once a year
- Alternative: all systems in a cycle over several years (tests are comprehensive and cost money and manpower)

**Test measures**
- Verify that the plans work
- Verify that data and systems are restored – **and that data is available**
- Verify BCM (if a BCP exists for the system)
- **Clock the exercise** and check that the estimates (RTO) are correct

**Note – partial disasters:** define the impact level that activates disaster recovery. Some incidents (e.g. an intrusion) never escalate to a catastrophe and are handled as normal incident response.

## Example: Call center system

- In a security assessment we look for **threats, vulnerabilities and impact on data loss** – investigate all assets thoroughly
- The call center had a relatively small amount of data: logs of phone calls and website chats, used for documentation and follow-up
- Going systematically through all systems and **interviewing managers about business processes** revealed how vulnerable it was
- The call center was used by the **police** (special gates for immediate contact)
- Result: **RPO = 0** – a call from the police must never be lost

**Exercise (4 in a group):** The call center fails. You and the call center manager pull out the emergency plans.
- What is the mitigation strategy?
- What is in the plans?
- Which actions do you take?

#### Answers

**1. What is the mitigation strategy?**

Because RPO = 0, restoring from backup is not enough: a backup is always older than the last call. The strategy must make sure no call is lost while the system is down.
- **Redundancy and failover:** a second site or cloud instance with synchronous replication of call logs and chats, and duplicated telephone lines from two providers.
- **Priority routing for the police:** if the main system fails, the special police line is automatically forwarded to a backup number, another call center or on-call mobiles.
- **Manual fallback (BCP):** staff log calls on paper or in a simple offline form, and enter them into the system afterwards.
- **Recovery (DRP):** restore the system and configuration (telephony setup, routing rules, user accounts) from backup within the RTO.
- **Prevention:** monitoring and alerts, so failures are detected immediately, plus regular tests of the failover.

**2. What is in the plans?**

- **Scope and objectives:** which systems, RPO = 0, RTO and MAO from the BIA
- **Triggers:** when an incident becomes a disaster and the plan is activated (e.g. no calls received for X minutes, the main site is down)
- **Roles and chain of command:** who is in charge, deputies, the DR team and the BCP team
- **Contact lists:** the police liaison, telephone provider, operations supplier, management and the DPO – also on paper
- **Step-by-step procedures:** failover, rerouting of the police line, manual logging, restore
- **Communication plan:** who is told what and when – internal, the police, customers, and authorities if personal data is affected (GDPR: 72 hours)
- **Resources:** backup site, spare equipment, access to configurations and passwords (stored securely)
- **Return to normal:** how to fail back, and how manual logs are entered and verified
- **Test and maintenance:** when the plan is tested (annual wheel) and who updates it
- **Location:** printed copies, and a digital copy outside the affected system

**3. What do you do – what actions do you take?**

1. **Check the trigger.** Is this a disaster or a normal incident? Assess quickly how bad it is.
2. **Inform the person in charge** and follow the chain of command. Declare the disaster if the trigger is met.
3. **Activate the BCP first.** Reroute the police line, start manual logging, and tell staff what to do.
4. **Start the DR team.** Operations starts the restore and failover.
5. **Damage control.** Find out whether it's a technical fault or an attack. If it's an attack, preserve evidence and don't wipe anything.
6. **Communicate.** Tell the police the backup route is in use, inform management, and contact the authorities if needed.
7. **Restore and verify.** Check that the system works and that no calls or data are missing.
8. **Return to normal.** Fail back, enter the manual logs, and close the BCP.
9. **Lessons learned.** Write an incident report, then update the risk assessment, plans and annual wheel. The incident goes into the annual report.

## Strategic, tactical, operational

| Level | Horizon | Detail | ISO link | Example |
| --- | --- | --- | --- | --- |
| **Strategisk** | Long term | Few details | ISO 27001 – ISMS: framework and overall policies | Requirements for implementations and policy writing |
| **Taktisk** | Medium term | More details | Policies and guidelines | Hiring/termination, procedures for activating emergency plans, requirements for monitoring/logs, updates and purchases |
| **Operationelt** | Short term | High detail | ISO 27002 controls adapted to fit the ISMS framework | Technical implementations: access, firewalls, backups |

## ISO 27001 – a never-ending story: the annual report

#### Questions answered

- **What is an annual report?** A yearly summary of the ISMS status: what was planned in the annual wheel, what was done, incidents, test and audit results, the risk picture, and the plan for next year.
- **Why do we need it?**
  - ISO 27001 requires management to review the ISMS (clause 9.3) and to evaluate performance (9.1).
  - It is documented evidence of compliance for auditors and certification.
  - It gives top management a basis for decisions on budget and priorities, and shows they are accountable (also under NIS2).
  - It drives continual improvement (clause 10): this year's findings become next year's action plan.
- **Who makes it?** The ISMS owner / CISO / information security manager. They get input from IT operations, suppliers, internal audit, the DPO (GDPR) and the risk owners.
- **Who approves it?** Top management – the C-suite or the board. They own the risk and decide the focus.
- **What should it contain?** See the list below. Management decides the content, but anything the law requires must be included.

**Example of content (no right or wrong – management decides)**
1. General status for the year
2. Annual wheel
3. Incidents – status (incl. GDPR)
4. Audit – status
5. Monitoring – status
6. Disaster recovery test – status
7. Business continuity test – status
8. Risk analysis – status
9. Awareness campaigns – status
10. Action plans

Note: implementing ISO 27001 is a challenge for everyone – Digitaliseringsstyrelsen (2018) showed a low maturity level among Danish authorities.

## Asset status – simple overview

One row per central system, with Y/N/NA columns:

| ID | System | User access list updated | Audits done per annual wheel | Backup exists | Disaster test per annual wheel | GDPR incident |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Operations | Y | Y | Y | Y | N |
| 2 | HR | Y | Y | Y | Y | N |
| 3 | Main SQL server | Y | Y | Y | Y | N |
| 6 | Call center | Y | Y | Y | Y | N |
| … | … | … | … | … | … | … |

## SoA and annual wheel

- **SoA (Statement of Applicability):** your guide during implementation – lists every ISO 27002 control, whether it applies, why/why not, and its status. Improvements to SoA elements go into next year's action plan.
- **Annual wheel (årshjul):** a visual reminder of the ISMS processes over the year (audits, tests, awareness, risk review, annual report). Easy to communicate, understand and follow.
![annual wheel](image-39.png)

## Annual report sections in detail

### Logs – incident logs, monitoring logs, audit logs
- Attach all logs as appendices (some may be restricted for GDPR or security reasons)
- Present them graphically if possible – statistics, comparison with similar companies and with last year
- Explain in text every real threat where you were (almost) compromised:
  - How was the attack mitigated, how did you recover, what did you do afterwards?
  - Was it prosecuted or reported to authorities (police, national security)?
  - Did it change the risk assessment or procedures? What was done to prevent it happening again?

### Disaster recovery test
- DR tests must be in the annual wheel
- Overall status for the systems tested this year
- Did it go well? (state if the test was not physical)
- Did the plan work – time schedules, data restored and verified?
- Observations that call for changes or optimisation

### Emergency strategies / business continuity test
Every asset with a BCP must have it tested. The report summarises:
- Chain of command checked
- Triggers that invoke the BCP checked
- All elements evaluated – real-life situation tested if possible
- Communication between operations and the situation room tested
- Re-entry to normal operation tested
- Improvements and changes from lessons learned

### Risk analysis
- One **risk matrix** with all major assets (**Impact × Likelihood = risk factor**)
- Short overall evaluation: are we safe and sound?
- Highlight **changes since the previous analysis**
- Detailed evaluation of all central systems and important assets (appendix)
- Final recommendations for the coming year (repeated in the action plans)

![MATH](image-40.png)

**IMPACT x LIKELIHOOD(THREAT x VULNERABILITY) = RISK FACTOR**

### Awareness campaigns
- **Purpose:** background – why, and what do we want to achieve?
- **S.M.A.R.T.:** SPECIFIC, MEASURABLE, ACHIEVABLE, RELEVANT, TIME-BOUND – measure before and after the campaign and document the effect (e.g. count unlocked computers before and after)
    EX : Bad goal: "Make employees lock their computers."
SMART goal: "Reduce the number of unlocked, unattended computers (S) from 40 to under 10 per spot-check (M), with a campaign plus a reminder email (A), because unlocked PCs are a risk to GDPR data (R), by the end of Q2 (T)."
- **Plan B** if no effect (e.g. mandatory profiles that activate the screensaver after 3 minutes)

### Action plans – goals for the coming year
- Improvements of SoA elements
- Coming awareness campaigns (period and number; topics decided later)
- Systems selected for disaster tests and any BCP tests
- Two ISO controls selected (randomly) for a special audit
- New elements – new defence systems, cameras, firewalls etc.

## Exam project – kick-off (M14)

**Format**
- Groups of 3–5 (working alone is allowed, but groups usually get more out of it)
- Report of 5–8 standard pages
- Both assignments build on your understanding of IT security governance through the ISO 27001/27002 framework
- Assessed on your understanding of IT governance: how risk assessment and security work are implemented and communicated through ISO 27001/27002
- Supervision by appointment until hand-in; dates on the slide: hand-in 28 May, exam 10–12 June – **check WiseFlow**

### Assignment 1 – Annual wheel and test
- Use ISO 27001/27002 as the framework
- Create a framework for a **disaster recovery test of the company's databases**, including the annual wheel and your recommendations
- Explain how you will present documentation to top management, as a basis for deciding whether a **BCP** is also needed
- Describe how you will run a test: how often, and which elements are included
- NB: **governance level** – the overall principles, not technical details

### Assignment 2 – Attack surfaces
- Use ISO 27001/27002 as the framework
- As a consultant, map the **attack surfaces** that are central to a risk analysis
- Then list the **most central attack vectors** currently threatening companies online
- Security guards and the operations centre are already covered – focus only on threats to the **web environment and the databases behind it**
- Give a professional assessment and recommend how to **implement and maintain policies, procedures and guidelines** under ISO 27001
- Assess the risks you find relevant and recommend how to prevent, test and maintain a high security level

### The case company: Consult4u A/S
- ~1,000 employees in Denmark, customers worldwide
- Consultants create customers in the system and give them user IDs so they can follow their interactions with Consult4u
- 50,000–200,000 daily website visits, ~10,000 customer logins per day
- Databases hold **sensitive personal data and trade secrets** – vital data, protected by law
- Sales department: ~400 sellers; legal department: 100 lawyers
- IT department: 50 employees for operations and development, with external suppliers:
  - **Operations4all** – runs servers and connections
  - **Develop4all** – develops and maintains all business software, 50 developers permanently in-house
- Mainly Microsoft solutions; the IT manager sets the requirements for the partners
- Web environment uses **Power BI**, with data pulled from **MS SQL servers** into dynamic web views
- Access to production and development environments is ordered from Operations4all by the IT department
- **Backups only on order – by default no backup is delivered.** Location and number of copies can be ordered
- Two physical locations with **mirrored databases** (uptime if one site fails physically)
- Missing information → ask during supervision, or state your own assumptions clearly
- Goal: one overall security picture, **ISO 27001 compliance** and control of **GDPR**

**Points worth noticing for the exam (my notes):**
- Default = no backup → a fail-safe-defaults problem and a big DR risk
- Mirroring is not backup: corruption, ransomware or deletion is mirrored too
- 50 external developers in-house + external operations → supplier management, access control and segregation of dev/test/prod (ISO 27002 5.19–5.22, 8.31)
- Customer logins on the web + sensitive data → high-value target; links to GDPR and RPO/RTO requirements
