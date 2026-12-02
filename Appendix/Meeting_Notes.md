# Team Communication and Reconstructed Design Discussion Notes

CS 5001 | Everybody Votes | Fall 2026

We communicated approximately weekly through text and Zoom and met outside class. The weekly summaries below were reconstructed from project documents and recollection rather than recorded as formal meeting minutes. They summarize design work and decisions and do not establish that a meeting occurred every week. Our advisor was available as needed; no formal advisor meetings occurred. The November 17 rehearsal is documented separately in the [run sheet](../Presentation/Run_Sheet.md).

## Reconstructed weekly design summaries

### Week 1 — Getting started

**Discussion context:** I spent time thinking about what kind of project would be interesting enough to work on for two semesters. I considered the basic idea of bringing the Wii Everybody Votes Channel back as a website. I thought about what users would actually do when they opened the site: find a question, choose an answer and see how other people voted. I also considered how much work two students could realistically handle.

**Design outcome:** I would keep the main experience centered on voting rather than trying to recreate every part of the original Wii channel. A small working application would be more useful than a large unfinished one.

**Open issue:** The biggest question was how much functionality to include. At this point the idea was still broad, so I needed to narrow it down before making technical decisions.

### Week 2 — Project topic and biography

**Discussion context:** I worked on explaining the project in a way that someone unfamiliar with the Wii channel could understand. I considered the difference between guest users, registered users and administrators. I also worked on my professional biography and how my previous software experience related to the project. I wanted the description to explain the purpose without promising features we might not have time to build.

**Design outcome:** The basic flow should be available without an account. Features that depend on a personal history can be reserved for registered users, which keeps the initial experience simple.

**Open issue:** It was difficult to decide which extras belonged in the initial scope. Predictions and statistics sounded useful, but each would add more design and testing work.

### Week 3 — Advisor search and scope

**Discussion context:** I considered what kind of advisor would be a good fit for our project. Since the application involves accounts, stored votes and privacy, I wanted someone who could help with software design and security. I worked on explaining the project goals and the type of guidance we would need. I also considered how advisor availability could affect our schedule.

**Design outcome:** I wanted advisor feedback to focus on feasibility and technical decisions rather than adding features just because they sounded interesting. The team would still be responsible for making and documenting its own decisions.

**Open issue:** Finding an advisor with relevant experience and availability was a challenge.

### Week 4 — Team responsibilities

**Discussion context:** I worked through how we could divide the project without making either person responsible for every part. My planned responsibilities included the interface, voting, results and documentation. I reviewed how the account and database work would connect with my areas. I also considered how we would communicate when a change affected both sides of the application.

**Design outcome:** I wanted us to have clear primary responsibilities while still reviewing shared decisions together. For example, voting depends on both identity and storage, so it cannot be designed entirely separately from the account and database components.

**Open issue:** Our schedules and the overlap between responsibilities could make coordination difficult. Clear ownership does not automatically mean the work is divided evenly.

### Week 5 — Constraints and user stories

**Discussion context:** I worked through what guests, registered users and administrators would need from the application. I considered accessibility, neutral question wording and the privacy implications of collecting demographic information. I also thought about how a user would know whether a vote was accepted. The constraints helped me see which features would create extra costs or risks.

**Design outcome:** I wanted guest voting to remain available and demographic fields to be optional. I also wanted results hidden before voting on an open poll so users could answer without seeing the popular choice first.

**Open issue:** Guest access makes it harder to prevent repeat voting across devices. Collecting more identifying information would create privacy concerns, so the design needs to acknowledge that limitation.


### Week 6 — High-level design

**Discussion context:** I reviewed how the browser, application logic and database would interact. I considered how the interface would pass a vote to the voting component and how results would be requested after a successful submission. I worked through the boundaries between the six components so their responsibilities would be clear. I also considered how a simple application could still have a useful internal structure.

**Design outcome:** Separating C1 Web Interface, C4 Vote & Prediction and C5 Results & Statistics makes it easier to change or test one part without mixing every responsibility together. The final design uses a single Flask application rather than separate network services.

**Open issue:** The main challenge was making the interfaces clear enough that both teammates could implement their parts independently. The exact timing of the stack decision is not recorded here.

### Week 7 — Detailed design

**Discussion context:** I worked through how a vote would be connected to a poll, a choice and either a guest session or an account. I considered what should happen if someone submits a choice belonging to a different poll or tries to vote after closing. I reviewed how stored votes would be used to calculate counts and percentages. I also considered how a guest who later signs in could be prevented from voting again in the same session.

**Design outcome:** Application checks alone are not enough to prevent duplicate writes. The final design also uses database uniqueness constraints and transactions so two requests cannot both create an eligible vote for the same identity and poll.

**Open issue:** Guest identity and account identity are not the same thing. Preserving the guest session helps with the same-browser case but does not solve repeat voting across browsers or devices.


### Week 8 — Detailed flows and peer review

**Discussion context:** I reviewed the paths a user might follow when voting succeeds or fails. I considered invalid choices, closed polls and duplicate submissions, as well as what the interface should show when storage is unavailable. I paid particular attention to the case where the application cannot tell whether a write finished. I reviewed how these paths could be represented in the detailed design instead of leaving them for implementation.

**Design outcome:** If the outcome of a vote is uncertain, the application should check the stored vote status before encouraging another submission. This is safer than assuming every error means nothing was saved.

**Open issue:** It is hard to explain a technical failure to users without confusing them or exposing internal details. The design needs a clear recovery path and safe messages, which still need to be tested in spring.

### Week 9 — Project planning

**Discussion context:** I worked through the order in which the application could be built next semester. I reviewed the tasks for the interface, voting, results and optional personal features. I considered dependencies on the database and account work so that my tasks would not assume services that were not ready yet. I also reviewed the milestone schedule and how we could leave time for integration.

**Design outcome:** I wanted to reserve time for testing and fixing problems rather than filling the schedule entirely with new features. The plan includes a 20% buffer within task windows and a final stabilization period.

**Open issue:** Development estimates are uncertain before implementation starts. Optional features may need to be postponed if the core voting flow takes longer than expected.

### Week 10 — Requirements and specification

**Discussion context:** I reviewed how the user stories could become requirements with clear acceptance criteria. I considered the difference between required voting features and optional predictions, history and demographic comparisons. I reviewed the component names and how the interface would communicate with the services. I also worked through how requirement IDs could connect to design elements and planned tests.

**Design outcome:** I wanted the Must features to define a realistic first release. Should features should only be added after the core workflow is stable, rather than being treated as guaranteed functionality.

**Open issue:** Changes to one requirement can affect several documents. Keeping the requirements, diagrams and specification consistent was a challenge, especially when earlier descriptions used broader feature lists.

### Week 11 — Testing and ethics

**Discussion context:** I worked through planned tests for valid votes, duplicate requests, permissions and storage failures. I considered how to test demographic privacy using groups of four and five votes. I considered how a Git-history audit and a gitignore file could help prevent accidental exposure of sensitive information. I also reviewed what information should never appear in logs or source control.

**Design outcome:** I wanted tests to check actual database records as well as what the browser displays. For demographic comparisons, the final design hides the entire breakdown if any nonempty group has fewer than five votes.

**Open issue:** The application has not been implemented, so these are planned tests rather than passed tests. The main goal was to keep sensitive information out of the repository and make the planned checks repeatable.

### Week 12 — Presentation preparation

**Discussion context:** I worked on explaining the project in a way that would make sense to someone outside our team. I considered how to summarize the architecture without reading every component or requirement aloud. I planned the speaking order and considered which slides needed more explanation during rehearsal. I reviewed the timing and the need to explain optional features clearly.

**Design outcome:** I wanted the main presentation to focus on the user experience, the voting flow and the major design decisions. Detailed diagrams and technical questions could be handled using backup slides.

**Open issue:** The time limit made it difficult to explain every detail. The rehearsal notes also identify speaking pace and offline playback as areas needing attention.

### Week 13 — Presentation revisions and recording

**Discussion context:** I reviewed the presentation material and considered how to make the explanations more natural. I worked through the distinction between the core demo and features we hope to add later. I considered how to explain the privacy rule and the limitations of guest voting without making the project sound more complete than it is. I also reviewed the speaking handoff and recording materials. The November 17 run sheet records a joint rehearsal, including live and recorded practice.

**Design outcome:** I wanted the presentation to describe design work as completed planning, not as a working application. The spring demonstration should prioritize a reliable core voting flow.

**Open issue:** Timing and coordinating the recording were challenges. I wanted the recording to flow naturally between speakers without repeating the same explanation.

### Week 14 — Final report and readiness

**Discussion context:** I worked on bringing the existing project documents together into a final report. I reviewed the required ten sections and considered where the requirements, diagrams, test plan and presentation should be linked. I worked through how the traceability matrix could help us find the right tests when implementation begins. I also started organizing my individual reflection and effort evidence.

**Design outcome:** I wanted the README to be the main report rather than copying every supporting document into it. The final version should distinguish completed design work from planned implementation and identify unresolved decisions.

**Open issue:** There were no major technical blockers. The main focus was making the report easy to navigate and leaving a clear starting point for spring.

## Documented rehearsal — November 17

The [run sheet](../Presentation/Run_Sheet.md) records a joint rehearsal of 8:33 and live practice of 4:52 including questions. We identified speaking pace, audio consistency, transitions and optional-feature explanations as improvement areas. Planned follow-up was to retest audio, practice the handoff and check offline playback.

## Follow-up for spring

Use weekly check-ins to review component interfaces, open issues, test evidence and task ownership. Hannah coordinates C1/C4/C5; Aryan owns C2/C3/C6. This is a proposed working routine, not a claim of completed meetings.
