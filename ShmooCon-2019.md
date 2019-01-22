# BECs and Beyond: Investigating & Defending Office 365
Doug Bienstock - Mandiant @dougSec (Principal Consultant - 4 yrs at Mandiant)
(Not here: Josh Madeley - @madeleyjosh)

Key takeaways:
* Turn on O365 logging (off by default) and aggregate with SIEMs to avoid 90 rolling storage
* Turn off legacy Auth
* Get as savvy with O365 as the attackers are

Some highlights for analysts:
* Mhackers (malicious hackers) breach network long enough to get credentials, then move to cloud
* * In UserLoggedInEvents, UserLoggedIn “ResultStatus=Succeeded” but look down a couple of lines for “LogonError” =>failure on MFA
* Mhackers will create 2 inbox rules to keep fraud attempt hidden
* * Rule #1 hide any signs of compromise detection
* * * Match messages w/ “phish” “hack” “undeliverable” “spam” and move them to trash
* * Rule #2 hide any legitimate comms from the vendor they’re spoofing
* * * The real vendor is going to wonder why the aren’t getting paid
* These are hard to find with native search, analyst has to do so manually

***

# Automated Code Architecture Recovery
@evm_Sec, eve.ftw@gmail.com
John Hopkins

https://github.com/JHUAPL/CodeCut

Beta reverse engineering tool to take binaries and chunk them up for reverse engineering
* Tool needs more testing, datasets to refine
* Needs sources/binaries/artifacts to test against

(Much of the talk is about how binaries are made - worth watching if the talk gets uploaded)

***

Ground Truth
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

***

## 24/7 CTI: Operationalizing Cyber Threat Intel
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
