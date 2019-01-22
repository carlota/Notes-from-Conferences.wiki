**Business Email Compromises and Beyond: Investigating & Defending Office 365**

Doug Bienstock - Mandiant @dougSec (Principal Consultant - 4 yrs at Mandiant)
(Not here: Josh Madeley - @madeleyjosh)

Key takeaways:
* Turn on O365 logging (off by default) and aggregate with SIEMs to avoid 90 rolling storage
* Turn off legacy Auth
* Get as savvy with O365 as the attackers are

Some highlights for analysts:
* malicious hackers initially breach network long enough to get credentials, then abandon network to move to cloud
** In UserLoggedInEvents, UserLoggedIn “ResultStatus=Succeeded” but look down a couple of lines for “LogonError” =>failure on MFA
+ Mhackers will create 2 inbox rules to keep fraud attempt hidden
1.  Rule #1 hide any signs of compromise detection
+ Match messages w/ “phish” “hack” “undeliverable” “spam” and move them to trash
2.  Rule #2 hide any legitimate comms from the vendor they’re spoofing
+ The real vendor is going to wonder why the aren’t getting paid
* These are hard to find with native search, analyst has to do so manually

***

**Ground Truth**

18 vendors, 6k firmware images, 2.7M binaries & a flaw in the Linux/MIPS stack

Presenters:
Tim Carstens (algebraic dude, now cybers)
Parker Thompson
Mudge

CITL: Cyber Independent Testing Lab
https://cyber-itl.org/
501(c) focused on consumer protection
Standardize reporting on consumer reporting
Vendor-neutral - not funded by vendors
Partnered w/ Consumer Reports, Digital Standard
R&D funding from DARPA

CITL is consumer-focused NGO looking to gather and explore large datasets of security data on multiple vendors in a non-partisan, consumer-focused way.

For this example, looked at routers.

Findings included:
* Perception: Linux MIPS is dying, irrelevant vs 
* Reality: Linux MIPS = BY FAR the most common architecture in devices in our home, racks, wifi devices
* ARM64 is a newer architecture, highest scoring hardening, but has a tiny fraction of the market; MIPS is the least hardened, but has biggest market share
* Can tell there are upstream relationships in multiple vendor sources = Single Point of Failure = Potential Single Point of Fixing
* Can tell that vendors do not have unified build system/process within their own companies

Calls to Action:
* GET THE DATA, SHARE THE TRENDS!
* Bring data to the discussions and treat this field as a discipline
* Bring data to blow up the holy wars, undo the group think and really understand the difference between what we THINK/FEEL is secure vs what actually is secure

***

**Automated Code Architecture Recovery**

@evm_Sec, eve.ftw@gmail.com
John Hopkins

https://github.com/JHUAPL/CodeCut

Beta reverse engineering tool to take binaries and chunk them up for reverse engineering
* Tool needs more testing, datasets to refine
* Needs sources/binaries/artifacts to test against

(Much of the talk is about how binaries are made - worth watching if the talk gets uploaded)

***

**High Confidence Malware Attribution using the Rich Header**
Kevin Bilzer, RJ Joyce, and Seamus Burke

Analysts testing the use of Microsoft’s obfuscated/undocumented Rich Header from the PE File to compare/group malware samples. 

RichHeader:
* Included in PE files built with the MS compilation toolchain
* Located between the MSDOS Stub and the PE header
* Contents are obfuscated, undocumented
* Started in ’96 or so, people started digging into its in 2004, people worried MS was storing PII in there
* 2008 article by Daniel Pistelli showed how to de-obsfucate
* There’s no good way to strip out this header - pretty resistant to malicious tampering
* Downside: only ~70% of PEfiles had RichHeader

RichPE Hash:
* Takes things from the Rich Header, IMAGE_FILE_HEADER, IMAGE_OPTIONAL_Header
* Avoids the Section_Header, that’s often changed by bad guys
* False Positive Rates = Nice medium between the two industry standards:
* ImportHash  5% FP > RichPEHash 2.7% FP > PEHash 1.7% FP

Needs more data/testing to confirm

***

**24/7 CTI: Operationalizing Cyber Threat Intel**
Xena Olsen

Leverage your SOC to do the tier 1 CTI triage. Benefits:
* 24/7 coverage for CTI
* Level up your SOC peeps and give the ones with interest/aptitude a path to Intel

High Value CTI Activities
* Determine emerging threats & the impact to the company
* Review Intel with respect to environment
* Inter-Team collaboration & escalation: PoC, exploits in the wild, vendor/3rd Party vulnerability or compromise
* Report Writing

Tier 1 Task Management
* SOC as Tier 1 CTI Analyst
* CTI Duties performed on every SOC shift by every analyst
* Shared threat mailbox
* Assign CTI duties through democratic process
* Escalate sandbox/phishing campaign issues to CTI analyst
* Report Generation: daily threat report, emerging threats, technical summary
* Perform initial analysis on hits to intel & escalate to DFIR
* CTI Analyst Tier 1 Shift Turnover

***

Mentoring The Intelligent Deviant
Nina Kollars: Teachy Mentor-Type (Political Scientist, Professor)
Paul Brister - Breaks Things Mentor-Type (Retired Special Ops)

The opinions expressed today do not rep the US Defense, DoD, Navy College, etc.

You say Deviant like it’s a bad thing
Someone or something that deviates from the norm
Especially: a person who differs markedly from what is considered normal or acceptable
Synonyms: aberrant, anomalous, atypical, irregular, untypical

**Goodness comes from deviance, but deviance requires guidance**

How do you keep the community healthy, doing more good than harm?

Paul: Special Ops Community Profile can easily apply to InfoSec…
> Risk-seeking; harbors a disdain for authority; exhibits mischievous cleverness; relationship with alcohol,; maintains a nearly-defiant adherence to core principles; solves problems in unanticipated ways; reputation established via demonstration of deep skills; capacity to operate unchecked and to do great damage; preference for anonymity

Special Ops has a bifurcated role:  Precision strikes to recover/rescue vs. Long-term war engagements

Nina worries about Increasing Pressure on the Community:

**Balanced Professionalization**
* Old School doesn’t like the growth of the classroom security cultures
* New School isn’t aware of the discussions you’ve had, battles you’ve been fighting

**Mission or Money**
* What part of your heart is going to stay true to the mission vs. what part of you needs to pay bills at the end of the day?
* Who’s playing on the dark side?  Do you know who’s playing on the dark side?  The dark side pays better...

**Prestige vs Reputation**
* Both systems prevalent in the community
* Reputation: Good solid work, known by others, credible 
* Prestige:  Rockstar-ism, wizardry - makes it competitive, ugly for newcomers

**Coping with Cleverness**
InfoSec needs to adopt Special Ops Role Specialization
* Up and Out = Greybeards = officers, educated, usually only sees 3-4 years on a battlefield, give room for the young’ns to move
* Down and In = Silverbacks = senior enlisted, 8-20 yrs battlefield experience, has reputation/power to shape the community
* Straight Ahead = Sled dogs = young junior enlisted, deviants, only responsibility is to pull the sled; focus on yourself, increase your skills, experience and keep us heading in the right direction

**SOF Truth #1: Humans are More Important Than Hardware**
Selection, education, training, professional development, leadership roles
“Quiet Professionals”

**How Special Ops model above maps to Nina’s areas:**
* Balanced Professionalism: Team rooms | “sanctuary of trust” | where the junior and senior enlisted can sit and critique each other ruthlessly and keep the discussion open
* Mission or Money: Constantly losing young talent to defense contractors - have to instill a sense of integrity that they take with them
* Prestige vs Reputation:  Ruthlessly dismiss prestige behavior early to keep the community reputable 

Silverback: When you can get a sled dog who’s proven himself on the battlefield to shift his mentality and think bigger, can be a hard transition



