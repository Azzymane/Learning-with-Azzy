# Business case: Desk + Luvs You

Desk + Luvs You is a study companion that helps university students organize
schoolwork and practise what they are learning. Its pink-and-heart identity
is meant to make the workspace feel approachable. This business case explains
the idea and the assumptions that would need to be tested before launch.

## 1. The idea

- **Customer:** My primary customers are first- and second-year university
  students managing several courses, materials, assignments, and deadlines.
  They are a good fit for a product that helps move from an overloaded
  syllabus to an actual study plan. Upper-year students, study groups, and
  schools could be later customer groups.
- **Problem:** Syllabi, due dates, notes, and practice questions are often
  stored in different places. Existing calendars track dates, while general
  AI tools answer many types of questions, but neither necessarily combines
  planning, reminders, and recall practice around a student's own course
  material.
- **Solution:** Desk + Luvs You would combine:
  - A blank, typeable and drawable whiteboard and movable thought board.
  - A playlist page with a student's top three songs and fictional classmates.
  - A four-panel comic study page for captions and hand-drawn explanations.
  - "Defend your case," which turns three claim patterns into prompts and
    places to write a defence.
  - Flashcards and fill-in-the-blank quizzes based on simple definition
    sentences such as "X is..." or "X refers to..."
  - A calendar, checklist, cumulative timer, and six-month heart rank.

  **Prototype status:** The website is a front-end demonstration, not a full
  study service. It stores work in browser localStorage and uses fictional
  assignments and classmates. The uploaded-text parser and quizzes use
  browser rules, not real AI. Heart ranks, invitations, playlists, and
  timer totals are demonstrations. There are no accounts, real uploads,
  databases, payments, notifications, music services, or AI providers.
- **Revenue:** I would first offer basic planning tools for free and test paid
  study features later. A monthly plan or bundled AI requests could be
  considered instead of $0.50 for every request. Before choosing any price,
  I would compare API, storage, payment, support, and security costs and test
  what students understand and accept.

## 2. Where IT creates value

IT could make a student's activities less fragmented. It could collect course
materials through pasted text or file upload, organize assignments in a
dated checklist, and plan study time around upcoming deadlines. The
prototype shows this with a local whiteboard, a 2026–2027 sample calendar,
checklist, and timer.

The product could also practise what a student supplies. A parser could
turn repeated definition patterns into flashcards and short quizzes, while
the comic and defence tools encourage explanation instead of copying a final
answer. The current parser is rule-based, and students should review or
correct every result. A real AI feature would recognize more varied wording,
but course documents or notes should only be sent outside the browser with
the student's control and consent.

In a real service, a calendar parser could draft events from a syllabus or
`.ics` file. The student would confirm dates, set time zones, edit
reminders, and check official course updates. Tracking what was collected,
what is due, how much was studied, and what still needs practice could
create one continuous workflow. It would only be valuable if extraction was
accurate and easy to correct.

Cloud access could let a student continue across devices and could scale
as use grows. It could protect or delete course files and export notes and
calendar data. A real system would need to explain when an outside provider
processes an upload and avoid being a data lock-in.

## 3. Network effects

Desk + Luvs You is mainly a one-sided product at launch. One student gets
value from the whiteboard, timer, calendar, and practice tools without
anyone else joining. The heart ranking, playlist form, and comic or defence
tools do not create network effects by themselves. They can motivate or
personalize a single student's study, but they work without a community.

The prototype's fictional classmates and invite button also do not create
real network value. The friends and song titles are sample data, while the
button copies a pretend link and message. A real network effect would require
students to share useful course resources and receive better, approved
material as classmates contribute, rate, or correct it. The original student
and receiving students would benefit, while contributors might gain useful
feedback or recognition. This sharing would require course permission,
private-file controls, and moderation.

I would launch at one university, preferably in one program or course with
similar deadlines. I would work with a small group of student volunteers and
a course representative. The first test would focus on standalone calendar,
card, quiz, and defence use. If students requested sharing, I would test
playlist and resource invites as optional features. A heart rank could reward
individual study time, and only a validated shared milestone would be social.
The launch would grow through useful course resources, not the ranking or
invitation buttons alone.

## 4. Can it be copied? (VRIN)

I evaluated resources separately using the VRIN framework:

- **Website and source code:** Valuable, but neither rare nor hard to
  imitate. A competitor could copy the board, timer, checklist, playlist,
  and four-panel comic fairly quickly. The code is part of the product,
  not a lasting moat.
- **Brand and visual style:** Valuable and somewhat distinguishable, but
  not rare enough on its own. A competitor could change its name or
  redesign the style. Consistent trust and recognition could make the brand
  stronger over time.
- **Tested study workflow:** Valuable and potentially moderately difficult
  to imitate if repeated student testing produces a reliable workflow.
  Competitors could copy the general flow, but they would need separate
  research and repeated usability fixes to match it.
- **Privacy and academic-integrity controls:** Valuable and potentially
  rare if consistently applied. Policies can be copied, but trust is
  difficult to copy because it depends on secure operations, honest limits,
  and course acceptance over time.
- **Permissioned feedback and course knowledge:** Valuable and potentially
  strengthening if feedback improves date extraction or prompts. It would
  not be rare or inimitable automatically. A competitor would need willing
  users, consent, and enough safe feedback to improve repeated tasks.
- **Local course relationships:** Valuable and may be moderately difficult
  to imitate quickly. Trust with one program could create recognition and
  switching resistance, but a competitor would need to repeat its own
  relationships and research at the same school.

The website is easy to replicate, so a durable advantage would need to come
from a combination of tested workflows, reliable operations, trust, course
relationships, and user feedback. These resources could strengthen over
time, but the prototype does not yet prove that they are strong.

## 5. Cloud and operations

A real launch could use SaaS, PaaS, and IaaS:

- **SaaS:** Students would use the app in a browser. Calendar, notification,
  or AI providers could supply optional features, but AI would process only
  material a student chose to submit.
- **PaaS:** A managed host could run the app, a database could store accounts
  and preferences, and object storage could hold files with access controls.
  Managed services would reduce infrastructure work but would not remove
  security, maintenance, or provider costs.
- **IaaS:** Virtual machines or containers could support unusual workloads
  later. I would avoid self-managed infrastructure at the start if PaaS
  meets the needs.

A real product would require accounts, secure sign-in, database backups,
role-based access, encrypted connections and storage, export and deletion,
and moderation tools for shared content. It would need payment and refund
handling if it charged users. Cloud reliability would require monitoring,
incident response, provider backups, usage limits, and a plan for outages or
security events.

The prototype has none of these services. It has no login, payment form,
real database, upload server, music provider, AI provider, or notification
system. It stores sample and entered data only in browser localStorage.
Accounts and uploads would need a real backend and explicit consent.

## 6. Risks and ethics

- **Academic integrity:** The app should support recall and explanation,
  not complete assignments. It should state this limit and let course rules
  restrict processing.
- **Incorrect information:** A parser or AI can misread a syllabus or invent
  an answer. Students should confirm extracted dates and edit practice
  material.
- **Privacy:** Course documents can identify a student or contain personal
  details. A real service would need consent, limited access, deletion,
  export, and a clear privacy notice. Uploaded material should not be used
  for model training by default.
- **Sharing and moderation:** Shared sets or playlists could contain private
  or inappropriate material. A real service would need reporting, removal,
  permissions, and course rules. The prototype's sharing is simulated.
- **Reliability and cost:** Providers can fail or increase prices. The app
  should show failures clearly, keep core tools usable where possible, and
  display charges before payment. The $0.50 idea needs real cost data and
  student testing.
- **Accessibility:** The prototype should work on phones and laptops. A
  real version needs keyboard access, readable contrast, screen-reader
  labels, clear focus states, and useful notifications.

## 7. Next steps

I would test the calendar, cards, timer, and defence workflow with first-
and second-year students in one course. I would ask whether they enter
materials, complete practice, understand data storage, and find the
organization useful.

Before a real launch, I would add accounts and a database, set up consent and
deletion controls, test uploads and notifications, and choose a cost
structure. AI and sharing would come only after the core workflow, security,
and moderation are in place.

AI-use statement: I used AI to review and rewrite this business case for
clarity, structure, rubric coverage, and prototype accuracy. I provided the
original ideas, made the final editing decisions, and checked that the
document did not add statistics or claims of proven success.
