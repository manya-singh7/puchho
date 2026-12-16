# Experiment 1: Analysis and Identification of a Suitable Process Model

| Item | Details |
|---|---|
| Course | BCSE301P Software Engineering Lab |
| Faculty | Prof Anil Kumar K, SCOPE, VIT Vellore |
| Experiment | 1 of 10 |
| Name | Manya Singh |
| Registration no. | 24BCE2401 |
| Date | 16 December 2026 |
| Project | Puchho: AI-assisted Course Doubt Forum (Project 12) |
| Repository | https://github.com/manya-singh7/puchho |
| Tag | `exp1-final` |

## 1. Aim

To study my project and choose the process model that fits it best. The choice is backed by a written justification and a weighted decision matrix.

## 2. Tools used

| Tool | Version | Used for |
|---|---|---|
| Microsoft Word (Office Home and Student 2019) | Version 2611 (Build 20625.20174) | Writing the report |
| Microsoft Excel (Office Home and Student 2019) | Version 2611 (Build 20625.20174) | Decision matrix and sensitivity check |
| GitHub | Web | Repository, pull requests, releases and tags |
| GitHub Projects | Web | Scrum board and product backlog |
| draw.io | Web | Sprint plan diagram |

## 3. Brief theory

A process model is the plan a team follows to build software. It decides the steps, their order, and what each step produces. No single model suits every project. The right one depends on how clear the requirements are, how much they will change, how risky the project is, and how often users can give feedback.

There are three main families.

**Classical models** go through each phase once, in order. **Waterfall** is the simplest: requirements, design, code, test, deploy. The **V-Model** adds a matching test level for each phase. Both give good documentation. But change is expensive, and users see nothing until the end.

**Evolutionary models** build the system bit by bit. **Incremental** delivers planned parts, so users get something early. **Prototyping** builds a rough version first, to find out what users really want. **Spiral** repeats cycles of planning, risk analysis, building and review. It suits risky projects. The **Unified Process (RUP)** is iterative too, but heavy on documents.

**Agile models** work in short cycles and expect change. **Scrum** uses fixed sprints, a product backlog, a review and a retrospective. **XP** adds practices like pair programming and test-first coding. **Kanban** has no sprints. Work flows across a board, with a limit on tasks in progress.

A weighted decision matrix helps pick between them. Each criterion gets a weight. Each model gets a score. The best total wins. This turns a gut feeling into something that can be checked.

## 4. Procedure followed

1. I described the project in one paragraph and fixed the scope.
2. I rated the project on six factors, from 1 (low) to 5 (high).
3. I shortlisted six models: Waterfall, Incremental, Prototyping, Spiral, Scrum and XP.
4. I chose six criteria and gave them weights. The weights add up to 100.
5. I scored each model from 1 to 5 on each criterion, for this project only.
6. I worked out weighted scores in a spreadsheet: weighted score = Σ (weight × score) ÷ 100.
7. I picked the top model. I added one idea from the runner-up.
8. I tailored the model: sprint length, meetings, and artefacts for Experiments 2 to 10.
9. **Extra step:** I ran a sensitivity check. I changed the weights in three other ways to see if the answer changed.
10. I set up the repository and the board. I wrote the first product backlog.

**Deviations from the manual:**
- Teams are not assigned yet, so I did this alone. The manual says the weights should be agreed as a team. I chose them myself. I will review them with my teammates once the team is formed.
- Step 9 is not in the manual. I added it because weights are a judgement call. I wanted to know if a small change would flip the result.

---

## Report

### 1. Project title, team members and roles

**Project:** AI-assisted Course Doubt Forum

| Name | Registration no. | Role |
|---|---|---|
| Manya Singh | 24BCE2401 | All four roles until the team is formed: product owner, architect, quality lead, and scrum master and repository owner |

When teammates join, the roles will be split. They will rotate every three experiments, as the manual says.

### 2. Project description

Students often get stuck after class. Faculty can't answer everyone, and the same doubts come up again and again. This project is a doubt forum for each course. A student posts a doubt. An AI service writes a draft answer right away. **But the student doesn't see it yet.** A TA or faculty member checks it first. They can approve it, edit it, or reject it and write their own. Students can also search old doubts, upvote useful ones and mark a doubt as resolved. Everyone gets notified when something changes.

**Feature that adds design depth:** answer moderation before an AI reply is shown. Every AI answer goes through a review step. This gives the project a clear life cycle for each answer, and a real failure case to handle when the AI service is down.

**Actors**

| Actor | What they do |
|---|---|
| Student | Posts doubts, searches old doubts, upvotes, marks a doubt as resolved |
| Teaching assistant (TA) | Reviews AI drafts. Approves, edits or rejects them. Answers doubts directly. |
| Faculty | Can do everything a TA can. Also sets the moderation rules for the course and handles escalated doubts. |
| Administrator | Creates courses, assigns TAs and faculty, manages user roles |
| AI answer service (external system) | Writes a draft answer for each new doubt |
| Notification service (external system) | Sends email and in-app notifications |

**In scope this semester:** posting and searching doubts by course, AI draft answers, moderation before an answer is shown, direct human answers, upvotes, marking as resolved, escalation after 24 hours with no review, and notifications.

**Out of scope:** grading, live chat or video calls, plagiarism checks, and training my own AI model.

### 3. Project characteristics

| Factor | Rating (1 to 5) | Reason |
|---|---|---|
| Requirement clarity | 3 | Posting and answering doubts is clear. How AI answers get reviewed, and by whom, is not. |
| Expected requirement change | 4 | The moderation rules will change once TAs start using it. |
| Technical risk | 4 | The AI can be slow, wrong or down. I haven't connected to one before. |
| Need for early delivery | 3 | A basic forum without AI is already useful. So early releases help. |
| Availability of users for feedback | 5 | The users are my own classmates, TAs and faculty. I can ask them every week. |
| Need for documentation or compliance | 3 | No regulator. But there is student data, and a record is needed of who approved each AI answer. |

**What this tells me:** the requirements will move. The AI part is risky. Feedback is easy to get. So I need a model that works in short cycles and handles risk early.

### 4. Models considered

| Model | What it is | First thoughts for this project |
|---|---|---|
| Waterfall | Each phase happens once, in order. | Poor fit. The moderation rules will change, and Waterfall handles change badly. |
| Incremental | The system is built in planned parts. Each part adds features. | Okay. The forum could come first and AI later. But it assumes the requirements are known up front. |
| Prototyping | A rough version is built to learn what users want. | Good for the moderation screen. But it is not a full plan for the whole project. |
| Spiral | Repeated cycles. Each one starts with risk analysis. | Strong on AI risk. But too heavy for a small student team with no risk-analysis experience. |
| Scrum | Short fixed sprints, a product backlog, a review and a retrospective. | Strong. It handles change and weekly feedback well. |
| XP | Agile with pair programming, test-first coding and continuous integration. | Good ideas. But pair programming doesn't work alone, and student timetables rarely match. |

**Left out:**
- **V-Model:** made for safety-critical systems. It handles change even worse than Waterfall.
- **Kanban:** made for a steady flow of random tasks. My work comes as fixed experiments with deadlines.
- **Unified Process (RUP):** iterative, but too heavy on documents for a student team.

### 5. Weighted decision matrix

Scores are for this project, not for the models in general. "Fits a 4-person student team" is about the final team, since they will carry the project for the semester.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum | XP |
|---|---|---|---|---|---|---|---|
| Handles changing requirements | 20 | 1 | 3 | 4 | 4 | 5 | 5 |
| Controls technical risk (AI service) | 20 | 2 | 3 | 3 | 5 | 3 | 3 |
| Frequent user feedback | 20 | 1 | 3 | 5 | 3 | 5 | 4 |
| Early working release | 15 | 1 | 4 | 2 | 2 | 5 | 4 |
| Fits a 4-person student team | 15 | 4 | 4 | 3 | 2 | 4 | 2 |
| Documentation and traceability | 10 | 5 | 3 | 2 | 4 | 2 | 1 |
| **Weighted score (out of 5)** | **100** | **2.05** | **3.30** | **3.35** | **3.40** | **4.15** | **3.40** |
| **Rank** | | 6 | 5 | 4 | 2 (tie) | **1** | 2 (tie) |

**Why these weights:**
- Change, AI risk and user feedback get 20 each. These three are what make this project different from a normal forum.
- Early release and team fit get 15 each. They matter, but less.
- Documentation gets 10. There's no regulator, but some record is still needed.

**Calculation for Scrum:**

(20 × 5) + (20 × 3) + (20 × 5) + (15 × 5) + (15 × 4) + (10 × 2)
= 100 + 60 + 100 + 75 + 60 + 20
= 415

415 ÷ 100 = **4.15**

**Calculation for Spiral (joint second):**

(20 × 4) + (20 × 5) + (20 × 3) + (15 × 2) + (15 × 2) + (10 × 4)
= 80 + 100 + 60 + 30 + 30 + 40
= 340

340 ÷ 100 = **3.40**

The full matrix with formulas is in `docs/exp1-decision-matrix.xlsx`. A PDF export is in `docs/exp1-decision-matrix.pdf`.

![Figure 1](exp1-screenshots/fig1-matrix.png)

*Figure 1: Weighted decision matrix in the spreadsheet. Each weighted score uses a SUMPRODUCT formula.*

#### Sensitivity check (extra)

My weights are a judgement call. So I tested three other sets of weights. Each set adds up to 100.

| Scenario | Weights (change, risk, feedback, early, team, docs) | Waterfall | Incremental | Prototyping | Spiral | Scrum | XP | Winner |
|---|---|---|---|---|---|---|---|---|
| A. My weights | 20, 20, 20, 15, 15, 10 | 2.05 | 3.30 | 3.35 | 3.40 | **4.15** | 3.40 | Scrum |
| B. Risk matters most | 20, 30, 15, 10, 15, 10 | 2.15 | 3.25 | 3.30 | 3.65 | **3.95** | 3.30 | Scrum |
| C. Documentation matters most | 15, 20, 15, 15, 15, 20 | 2.45 | 3.30 | 3.10 | 3.45 | **3.85** | 3.05 | Scrum |
| D. Team fit matters most | 15, 15, 20, 15, 25, 10 | 2.30 | 3.40 | 3.30 | 3.15 | **4.15** | 3.20 | Scrum |

Scrum wins every time. So the choice doesn't hang on one exact set of weights. If my teammates later want different weights, the answer will most likely stay the same.

One thing stood out. When risk gets more weight (scenario B), Spiral comes close: 3.65 against 3.95. That's why I borrowed Spiral's risk-first idea for the first sprint.

![Figure 2](exp1-screenshots/fig2-sensitivity.png)

*Figure 2: Sensitivity check across four weight scenarios*

### 6. Selected model and justification

**Decision: Scrum with one-week sprints. It starts with a Sprint 0 that borrows from Spiral (deal with risk first) and Prototyping (a paper sketch of the moderation screen).**

Spiral and XP tied second at 3.40. That's far behind Scrum, so they don't replace it. But Spiral is strong exactly where Scrum is weak, which is AI risk. So I take that one idea from it.

Why Scrum fits this project:

1. **The moderation rules will change.** I don't know yet if TAs want to check every AI answer or only some. I don't know how fast they can review. Scrum lets me reorder the backlog each week as I learn. Waterfall would lock in a guess.
2. **Feedback is free.** My users sit in my own classes. Every week I can show something to a few classmates and a TA, and fix problems early.
3. **Something useful comes early.** The basic forum (post, answer, search) is useful even before the AI works.
4. **The AI risk is handled first, not last.** Scrum only scored 3 on risk. Sprint 0 fixes that. It tests an AI on real doubts before anything is designed around it. If the answers are poor, I find out in week one, not week eight.
5. **It matches how the lab already runs.** The manual already treats each experiment as a sprint on a GitHub Projects board.
6. **It works for one person now and four later.** The backlog, sprints and Definition of Done stay the same when teammates join. Nothing gets thrown away.

### 7. Tailoring

**Iteration length:** one week, to match the weekly lab. Each experiment is one sprint. A sprint ends when the experiment is tagged.

**Sprint 0 (week 1, alongside Exp 1):**
- Run 20 real doubts from past courses through a free AI assistant.
- Rate each answer like a TA would: approve, edit, or reject.
- Sketch the TA's moderation screen on paper.
- Record the results in `docs/sprint0-findings.md`.

Sprint 0 runs during this first week. Its results feed into Exp 2 and later, so they are not part of this report.

**Ceremonies:**

| Ceremony | While working alone | Once the team is formed |
|---|---|---|
| Sprint planning | Last 15 minutes of each lab. Pick next week's cards. | Same. Each card also gets an owner. |
| Stand-up | A short weekly entry in `docs/log.md`: done, next, blocked. | Async on WhatsApp, Monday and Thursday. |
| Sprint review | Start of each lab. Show the tagged work to the faculty. | Same, plus one or two student users when possible. |
| Retrospective | 10 minutes after tagging. Notes go in `docs/retro.md`. | Same, done together. |

**Artefacts:**
- **Product backlog and sprint board** on GitHub Projects, with columns Backlog, Sprint, In progress, Review and Done.
- **Every deliverable in the manual is a card with an owner.** For this sprint that's three cards: the report, the decision matrix spreadsheet, and the board with the first backlog.
- **Definition of Done** in the README. Updating the UML models from Experiments 3 to 8 is part of it.
- **Outputs, one sprint per experiment:**

| Sprint | Experiment | Main artefact | Tool |
|---|---|---|---|
| 0 and 1 | Exp 1 | Process model report, decision matrix, backlog | Calc, GitHub Projects |
| 2 | Exp 2 | Work breakdown structure and Gantt chart | ProjectLibre |
| 3 | Exp 3 | ER diagram and `schema.sql` | MySQL Workbench |
| 4 | Exp 4 | Data flow diagrams and data dictionary | draw.io |
| 5 | Exp 5 | State diagram for an answer (Generated, Pending review, Approved, Edited, Rejected, Published) and activity diagrams | Modelio |
| 6 | Exp 6 | Use case and class diagrams | Modelio |
| 7 | Exp 7 | Sequence and communication diagrams, including what happens when the AI service fails | Modelio |
| 8 | Exp 8 | Component and deployment diagrams | Modelio / draw.io |
| 9 | Exp 9 | Test cases and test runs | JUnit, Selenium, JMeter |
| 10 | Exp 10 | User interface design | As given in Exp 10 |

![Figure 3](exp1-sprint-plan.png)

*Figure 3: Tailored sprint plan. Source file: docs/exp1-sprint-plan.drawio*

**Tools:** GitHub for the repository and pull requests, GitHub Projects for the board, and the modelling tool named for each experiment.

### 8. Risks of the chosen model and how I will reduce them

| Risk | Why it matters | What I will do |
|---|---|---|
| Scrum produces little documentation | This course is graded on diagrams that must stay consistent | Updating diagrams is part of the Definition of Done. Each new diagram is checked against the earlier ones before merging. |
| The AI gives poor or unsafe answers | The whole project depends on it | Sprint 0 tests it first. No AI answer is shown without a human approving it. If the AI is down, the doubt just goes to a TA. |
| Working alone means no second reviewer | Scrum and the lab rules expect someone else to check the work | I use the Definition of Done as a checklist. I ask for feedback during the sprint review in lab. |
| Teammates join partway through | They won't know why earlier choices were made | The report, backlog and `docs/log.md` record every decision. The weights will be reviewed together. |
| Scope creep from extra AI features | It's easy to keep adding AI ideas | New ideas go to the backlog first. They don't enter the current sprint. |
| Exam weeks | Sprints could slip | Lighter sprints are planned around exams. |

### Industry connection

Real companies rarely use a textbook model as it is. Most product teams run a tailored Scrum or Kanban. That's what I've done here: Scrum, changed to fit a weekly lab and a risky AI feature.

---

## Outputs

![Figure 4](exp1-screenshots/fig4-repo.png)

*Figure 4: Repository structure*

![Figure 5](exp1-screenshots/fig5-branch-protection.png)

*Figure 5: Main branch protected. Changes only come in through pull requests.*

![Figure 6](exp1-screenshots/fig6-pull-request.png)

*Figure 6: Exp 1 merged into main through a pull request*

![Figure 7](exp1-screenshots/fig7-board.png)

*Figure 7: Scrum board with the first product backlog*


Other files for this experiment:
- `docs/exp1-decision-matrix.xlsx` and `docs/exp1-decision-matrix.pdf`: the decision matrix
- `docs/exp1-user-stories.md`: the first product backlog
- `docs/exp1-sprint-plan.png` and `docs/exp1-sprint-plan.drawio`: the sprint plan

## Consistency check against earlier experiments

This is the first experiment, so there's nothing earlier to check. Instead, it sets the baseline for the rest:

- **Actors:** Student, Teaching assistant, Faculty, Administrator, AI answer service, Notification service
- **Scope:** as listed in Section 2, including what's out of scope
- **Answer life cycle:** Generated → Pending review → Approved / Edited / Rejected → Published. This becomes the state diagram in Exp 5.

If any of these change later, I'll update this report and say so in the commit message.

## Result

I studied the AI-assisted Course Doubt Forum on six factors. I compared six process models with a weighted decision matrix. Scrum scored highest at 4.15 out of 5, ahead of Spiral and XP at 3.40 each. It stayed on top when I changed the weights three other ways. I chose Scrum with one-week sprints that match the lab. It starts with a Sprint 0 that tests the AI on real doubts and sketches the moderation screen. I also set up the repository, protected the main branch, created the Scrum board and wrote a first backlog of 12 user stories.

## Repository and tag

- Repository: https://github.com/manya-singh7/puchho
- Tag: `exp1-final`
