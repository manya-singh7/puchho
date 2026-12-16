# First Product Backlog

Each story below is also a card in the Backlog column of our GitHub Projects board. Priority: H = high, M = medium, L = low.

| ID | User story | Acceptance criteria | Priority |
|---|---|---|---|
| US-01 | As a student, I want to post a doubt under a specific course, so that the right TAs and faculty see it. | Doubt has a title, description and course. It can't be posted with an empty title. | H |
| US-02 | As a student, I want to search older doubts before posting, so that I don't ask something already answered. | Search by keyword within a course. Matching doubts are shown as I type the title. | H |
| US-03 | As the system, I want to send each new doubt to the AI service, so that a draft answer is ready for review. | A draft is created within 30 seconds. If the AI service fails, the doubt goes straight to the TA queue. | H |
| US-04 | As a TA, I want to see all AI drafts waiting for review, so that I can clear them quickly. | Queue shows the doubt and the draft side by side, oldest first. | H |
| US-05 | As a TA, I want to approve, edit or reject an AI draft, so that students only see answers a human has checked. | Approved or edited answers become visible. Rejected ones are hidden and I'm asked to write my own answer. | H |
| US-06 | As a student, I want to know whether an answer was AI-drafted and who approved it, so that I know how much to trust it. | Each answer shows "AI draft, approved by [name]" or "Answered by [name]". | M |
| US-07 | As a faculty member, I want doubts that nobody reviews within 24 hours to be escalated to me, so that no student is left waiting. | After 24 hours in the queue, the doubt is flagged and I get a notification. | H |
| US-08 | As a student, I want to be notified when my doubt is answered, so that I don't have to keep checking. | Email and in-app notification sent when an answer is published. | M |
| US-09 | As a student, I want to upvote useful doubts, so that common problems rise to the top. | One upvote per student per doubt. List can be sorted by upvotes. | M |
| US-10 | As a student, I want to mark my doubt as resolved, so that others know it has a working answer. | Only the person who posted the doubt can mark it. Resolved doubts show a label. | M |
| US-11 | As a faculty member, I want to choose whether AI drafts are allowed in my course, so that I control how AI is used. | A course setting to turn AI drafts on or off. When off, doubts go only to TAs. | M |
| US-12 | As an administrator, I want to create courses and assign TAs and faculty to them, so that the right people moderate each course. | Admin can add a course and assign users. Only assigned TAs see that course's queue. | H |

## Deliverable cards for Sprint 1 (Exp 1)

The manual says every deliverable checkbox becomes a card with an owner. These go in the Sprint column.

| Card | Owner | Done when |
|---|---|---|
| Process model report committed | Manya Singh | `docs/exp1-process-model.md` merged into main |
| Decision matrix spreadsheet committed | Manya Singh | `.xlsx` and `.pdf` merged into main |
| Team board with at least 10 user stories | Manya Singh | All 12 stories above are on the board |
