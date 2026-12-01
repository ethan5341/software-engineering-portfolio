Week 10 — Research Lab

Tasks:
-----------------------------------------------------------------------------------------------------

---------------------------------------------------
Task 1 — Maturity self-assessment (35 min)
Q1.) Work through this task individually (your lecturer may instead ask you to pair up — follow whatever
they say on the day).

Q2.) Read the case study and identify evidence for each CMMI maturity level.
DevCore Ltd primarily demonstrates Level 1 (Initial) characteristics, such as developers relying on personal notes, delivery 
outcomes depending on which senior developer is assigned, unreviewed code causing production incidents, ad-hoc developer testing 
at project end, uncontrolled Git releases, and reactive management where plans and risks are ignored until customers complain. 
There is small, isolated evidence of Level 2 (Managed) behaviour, as two of the five teams have independently adopted a shared
requirements template and a code review checklist alongside a shared Git repository. There is no evidence of Levels 3, 4, or 5, 
as practices are not standardized company-wide (Level 3), no quantitative metrics like defect counts or schedule variance are 
collected (Level 4), and continuous data-driven optimization is impossible without those foundations (Level 5).
 
Q3.) Decide on the organisation's current maturity level and justify it with at least 3 pieces of evidence.
DevCore Ltd is currently at CMMI Level 1 (Initial). First, project success is unpredictable and relies on individual senior 
developers rather than repeatable processes. Second, basic project monitoring is reactive—kickoff plans are abandoned, risks 
are only discussed after issues happen, and progress is reviewed only when customers complain. Third, quality and configuration 
controls are absent, evidenced by unreviewed changes causing three serious production incidents and a lack of rules over which Git 
version is released to customers. Even though two teams use a template and checklist, CMMI requires practices to be consistently 
enforced by management across all projects to achieve Level 2.
  
Q4.) Identify the single biggest gap preventing them reaching the next level.
The single biggest gap preventing DevCore from reaching Level 2 is the lack of management-enforced baseline project discipline 
and quality gates across all teams. Advancing from Level 1 to Level 2 requires basic project management, configuration control, 
and quality assurance practices to be repeatable rather than optional. Because management has not mandated the requirements 
template and code review checklist already proven by two teams—or established release rules and regular progress/risk tracking—projects 
remain ad-hoc and prone to preventable failures.

---------------------------------------------------

---------------------------------------------------
Task 2 — Capability profile (25 min)
Q1.) Using Handout C, rate DevCore from 0 to 5 on each of the six process areas listed, citing the evidence
from the case study for each rating.
DevCore rates 1 (Performed/Ad-hoc) in Requirements Management, because two of the five teams have independently adopted a 
shared requirements template while the remaining teams rely on personal notes. It also rates 1 in Project Planning and Monitoring, 
as plans are written at kickoff and rarely updated, success depends on individual senior developers, and progress is only checked 
when customers complain. Configuration Management rates 1 because all code lives in a shared Git repository, yet each team uses its 
own branching strategy with no rules governing customer releases. Quality Assurance rates 1 because although two teams use a basic 
code review checklist, unreviewed changes caused three serious production incidents and developers test at project end without test plans. 
Finally, both Risk Management and Measurement and Analysis rate 0 (Incomplete/Absent), as nobody maintains a risk list (risks are only 
discussed after failures occur) and no project collects metrics like defect counts or schedule variance, relying instead on gut instinct.

Q2.) Draw the ratings as a simple bar chart, like the capability profile shown in the lecture.
Process Area               Rating (0-5)
Requirements Management    (1)
Project Planning & Mon.    (1)
Configuration Management   (1)
Quality Assurance (PPQA)   (1)
Risk Management            (0)
Measurement & Analysis     (0)

   
Q3.) Compare the profile with the single maturity level you chose in Task 1: what does the profile show that
one number hides, and which area would you improve first?
Assigning DevCore a single rating of Maturity Level 1 in Task 1 makes the organization appear uniformly chaotic and hides uneven 
strengths across specific practices. The capability profile reveals that while Risk Management and Measurement are completely absent (0), 
DevCore already has shared version control in place and grassroots momentum in Requirements Management and Quality Assurance where two 
teams use templates and checklists. I would improve Quality Assurance first—specifically by mandating the existing code review checklist 
across all teams alongside basic release controls—because unreviewed code is directly causing severe production incidents and customer 
defects, and management can scale a proven internal practice immediately without inventing a process from scratch.

---------------------------------------------------

---------------------------------------------------
Task 3 — Improvement plan (35 min)
Q1.) Draft a short process improvement plan to move the organisation up one maturity level.
   
Q2.) Include: 3 specific actions, an owner for each, a rough timeframe, and how success will be measured,
with at least one action expressed as a measurable goal (for example, 'reduce defects found after.
release by 25%').
To transition DevCore Ltd from Level 1 to Level 2, management must institutionalize basic project discipline and quality gates across 
all five teams over the next six months. Action 1 is to mandate peer code reviews and standardize the existing requirements template 
across all five teams, owned by the Engineering Manager / Technical Leads within Weeks 1–4. Success will be measured by achieving 100% 
pull-request review compliance (zero unreviewed commits merged to main) and eliminating production incidents caused by unreviewed code 
over the next two quarters.

Action 2 is to establish a single company-wide Git branching strategy and formal release sign-off rule, owned by the Lead DevOps / Senior 
Software Engineer within Weeks 3–6. Success will be measured by 100% of customer releases being tagged and traceable to an approved release 
branch in Git, alongside a measurable goal to reduce post-release customer-reported defects by 30% over the next six months.

Action 3 is to introduce lightweight bi-weekly project tracking, a shared risk register, and basic defect/schedule metrics, owned by 
the Project Managers / Team Leads starting in Weeks 5–8 and reviewed ongoing. Success will be measured by 100% of active projects 
maintaining an updated project plan and active risk log reviewed every two weeks, alongside tracking schedule variance and defect counts 
consistently across all five teams rather than relying on customer complaints.

Q3.) Swap plans with a classmate and get feedback.

---------------------------------------------------

---------------------------------------------------
Task 4 — Is it worth it? (15 min)
Q1.) Using Handout D, write a short recommendation on whether DevCore should commit to a CMMI-based
improvement programme.
DevCore should adopt a lightweight, selective CMMI-based improvement programme targeting only Level 2 (Managed), rather 
than pursuing formal certification or higher maturity levels. As a 20-person software house, DevCore is too small for heavy 
enterprise CMMI bureaucracy, which would overwhelm its developers; however, using Level 2 selectively as an internal guide 
fits their custom project work well by scaling lightweight habits two teams already use.

Q2.) Give at least two benefits and two costs or risks from the evidence, and say whether DevCore's size and
type of work make it a good fit.
The main benefits are fewer severe production incidents and customer defects through mandatory code reviews and release rules, 
and more predictable project delivery by reducing reliance on individual senior developers through shared templates and regular 
plan tracking. The primary costs and risks are short-term drops in billable productivity and developer velocity while staff spend 
time writing processes, reviewing code, and tracking metrics, alongside the risk of cultural resistance or "tick-box" compliance 
from developers accustomed to working informally from personal notes.

---------------------------------------------------

---------------------------------------------------
Task 5 — Portfolio entry (10 min)
Q1.) Commit your assessment, profile, plan and recommendation to GitHub under week10/

---------------------------------------------------

-----------------------------------------------------------------------------------------------------
