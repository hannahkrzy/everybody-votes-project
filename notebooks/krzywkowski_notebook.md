# Design Notebook — Hannah Krzywkowski

CS 5001 | Everybody Votes | Fall 2026

**Reconstruction note:** These weekly entries were reconstructed at the end of the semester from project documents, GitHub activity and recollection. Hours are retrospective estimates.

## Week 1 — Getting started (Reconstructed)

**Date range:** Aug 24–Aug 30, 2026

**Work completed:** I spent time thinking about what kind of project would be interesting enough to work on for two semesters. I considered the basic idea of bringing the Wii Everybody Votes Channel back as a website. I thought about what users would actually do when they opened the site: find a question, choose an answer and see how other people voted. I also considered how much work two students could realistically handle.

**Decisions made:** I would keep the main experience centered on voting rather than trying to recreate every part of the original Wii channel. A small working application would be more useful than a large unfinished one.

**Challenges and blockers:** The biggest question was how much functionality to include. At this point the idea was still broad, so I needed to narrow it down before making technical decisions.

**Hours:** Brainstorming: 1; scope review: 1. **Weekly total: 2 hours.**

**Related evidence:** Project-Description.md.

**Evidence E01:** [Project-Description.md](../Project-Description.md). Project scope and inspiration; supports the project topic, not the date or time spent.


## Week 2 — Project topic and biography (Reconstructed)

**Date range:** Aug 31–Sep 06, 2026

**Work completed:** I worked on explaining the project in a way that someone unfamiliar with the Wii channel could understand. I considered the difference between guest users, registered users and administrators. I also worked on my professional biography and how my previous software experience related to the project. I wanted the description to explain the purpose without promising features we might not have time to build.

**Decisions made:** The basic flow should be available without an account. Features that depend on a personal history can be reserved for registered users, which keeps the initial experience simple.

**Challenges and blockers:** It was difficult to decide which extras belonged in the initial scope. Predictions and statistics sounded useful, but each would add more design and testing work.

**Hours:** Project description: 1.5; biography: 1; scope review: 0.5. **Weekly total: 3 hours.**

**Related evidence:** Project-Description.md; Team/Hannah-Krzywkowski-Professional-Biography.md.

**Evidence E02:** [Hannah-Krzywkowski-Professional-Biography.md](../Team/Hannah-Krzywkowski-Professional-Biography.md). Biography is a tangible deliverable; file history would establish authorship and timing.


## Week 3 — Advisor search and scope (Reconstructed)

**Date range:** Sep 07–Sep 13, 2026

**Work completed:** I considered what kind of advisor would be a good fit for our project. Since the application involves accounts, stored votes and privacy, I wanted someone who could help with software design and security. I worked on explaining the project goals and the type of guidance we would need. I also considered how advisor availability could affect our schedule.

**Decisions made:** I wanted advisor feedback to focus on feasibility and technical decisions rather than adding features just because they sounded interesting. The team would still be responsible for making and documenting its own decisions.

**Challenges and blockers:** Finding an advisor with relevant experience and availability was a challenge.

**Hours:** Advisor research: 1; project explanation: 1; coordination: 1. **Weekly total: 3 hours.**

**Related evidence:** Team/Team_Contract.md; advisor correspondence

**Evidence E03:** [Team_Contract.md](../Team/Team_Contract.md). Team and advisor arrangements


## Week 4 — Team responsibilities (Reconstructed)

**Date range:** Sep 14–Sep 20, 2026

**Work completed:** I worked through how we could divide the project without making either person responsible for every part. My planned responsibilities included the interface, voting, results and documentation. I reviewed how the account and database work would connect with my areas. I also considered how we would communicate when a change affected both sides of the application.

**Decisions made:** I wanted us to have clear primary responsibilities while still reviewing shared decisions together. For example, voting depends on both identity and storage, so it cannot be designed entirely separately from the account and database components.

**Challenges and blockers:** Our schedules and the overlap between responsibilities could make coordination difficult. Clear ownership does not automatically mean the work is divided evenly.

**Hours:** Contract review: 1; role planning: 1; coordination: 1. **Weekly total: 3 hours.**

**Related evidence:** Team/Team_Contract.md.

**Evidence E04:** [Team_Contract.md](../Team/Team_Contract.md). Role and communication agreements


## Week 5 — Constraints and user stories (Reconstructed)

**Date range:** Sep 21–Sep 27, 2026

**Work completed:** I worked through what guests, registered users and administrators would need from the application. I considered accessibility, neutral question wording and the privacy implications of collecting demographic information. I also thought about how a user would know whether a vote was accepted. The constraints helped me see which features would create extra costs or risks.

**Decisions made:** I wanted guest voting to remain available and demographic fields to be optional. I also wanted results hidden before voting on an open poll so users could answer without seeing the popular choice first.

**Challenges and blockers:** Guest access makes it harder to prevent repeat voting across devices. Collecting more identifying information would create privacy concerns, so the design needs to acknowledge that limitation.

**Hours:** Constraints: 1.5; user stories: 1.5; privacy review: 1. **Weekly total: 4 hours.**

**Related evidence:** Other_Design_Docs/03_Constraints_Essay.md; 04_User_Stories.md.

**Evidence E05:** [04_User_Stories.md](../Other_Design_Docs/04_User_Stories.md). AC-03.3 is referenced in peer review as the demographic privacy rule.


## Week 6 — High-level design (Reconstructed)

**Date range:** Sep 28–Oct 04, 2026

**Work completed:** I reviewed how the browser, application logic and database would interact. I considered how the interface would pass a vote to the voting component and how results would be requested after a successful submission. I worked through the boundaries between the six components so their responsibilities would be clear. I also considered how a simple application could still have a useful internal structure.

**Decisions made:** Separating C1 Web Interface, C4 Vote & Prediction and C5 Results & Statistics makes it easier to change or test one part without mixing every responsibility together. The final design uses a single Flask application rather than separate network services.

**Challenges and blockers:** The main challenge was making the interfaces clear enough that both teammates could implement their parts independently. The exact timing of the stack decision is not recorded here.

**Hours:** Architecture review: 1.5; data flow: 1.5; documentation: 1. **Weekly total: 4 hours.**

**Related evidence:** Design_Diagrams/D0_High_Level_Design.md; D0_Block_Diagram.svg; D0_Data_Flow.svg.

**Evidence E06:** [D0_High_Level_Design.md](../Design_Diagrams/D0_High_Level_Design.md). Architecture and component boundaries; D0 diagrams provide visual evidence.


## Week 7 — Detailed design (Reconstructed)

**Date range:** Oct 05–Oct 11, 2026

**Work completed:** I worked through how a vote would be connected to a poll, a choice and either a guest session or an account. I considered what should happen if someone submits a choice belonging to a different poll or tries to vote after closing. I reviewed how stored votes would be used to calculate counts and percentages. I also considered how a guest who later signs in could be prevented from voting again in the same session.

**Decisions made:** Application checks alone are not enough to prevent duplicate writes. The final design also uses database uniqueness constraints and transactions so two requests cannot both create an eligible vote for the same identity and poll.

**Challenges and blockers:** Guest identity and account identity are not the same thing. Preserving the guest session helps with the same-browser case but does not solve repeat voting across browsers or devices.

**Hours:** Data model: 1; voting logic: 1.5; edge cases: 1; notes: 0.5. **Weekly total: 4 hours.**

**Related evidence:** Design_Diagrams/D1_Detailed_Design.md; D1_Data_Model.svg.

**Evidence E07:** [D1_Detailed_Design.md](../Design_Diagrams/D1_Detailed_Design.md). Data model and voting design; compare with D1_Data_Model.svg.


## Week 8 — Detailed flows and peer review (Reconstructed)

**Date range:** Oct 12–Oct 18, 2026

**Work completed:** I reviewed the paths a user might follow when voting succeeds or fails. I considered invalid choices, closed polls and duplicate submissions, as well as what the interface should show when storage is unavailable. I paid particular attention to the case where the application cannot tell whether a write finished. I reviewed how these paths could be represented in the detailed design instead of leaving them for implementation.

**Decisions made:** If the outcome of a vote is uncertain, the application should check the stored vote status before encouraging another submission. This is safer than assuming every error means nothing was saved.

**Challenges and blockers:** It is hard to explain a technical failure to users without confusing them or exposing internal details. The design needs a clear recovery path and safe messages, which still need to be tested in spring.

**Hours:** Flow review: 2; error scenarios: 1.5; peer feedback review: 1; notes: 0.5. **Weekly total: 5 hours.**

**Related evidence:** Design_Diagrams/D2_Detailed_Design.md; D2_Vote_Error_Flow.svg; Peer_Review_Notes.md.

**Evidence E08:** [Peer_Review_Notes.md](../Design_Diagrams/Peer_Review_Notes.md). PR-03 names Hannah as owner of uncertain-write recovery; PR-07 names Hannah for supporting-service error coverage. Both are documented in revised D2, not implemented.


## Week 9 — Project planning (Reconstructed)

**Date range:** Oct 19–Oct 25, 2026

**Work completed:** I worked through the order in which the application could be built next semester. I reviewed the tasks for the interface, voting, results and optional personal features. I considered dependencies on the database and account work so that my tasks would not assume services that were not ready yet. I also reviewed the milestone schedule and how we could leave time for integration.

**Decisions made:** I wanted to reserve time for testing and fixing problems rather than filling the schedule entirely with new features. The plan includes a 20% buffer within task windows and a final stabilization period.

**Challenges and blockers:** Development estimates are uncertain before implementation starts. Optional features may need to be postponed if the core voting flow takes longer than expected.

**Hours:** Task planning: 1.5; timeline: 1.5; dependencies and review: 1. **Weekly total: 4 hours.**

**Related evidence:** Planning/08_Assignment8_Plan.md; 08_Tasklist.md.

**Evidence E09:** [08_Assignment8_Plan.md](../Planning/08_Assignment8_Plan.md). Task ownership and planned effort


## Week 10 — Requirements and specification (Reconstructed)

**Date range:** Oct 26–Nov 01, 2026

**Work completed:** I reviewed how the user stories could become requirements with clear acceptance criteria. I considered the difference between required voting features and optional predictions, history and demographic comparisons. I reviewed the component names and how the interface would communicate with the services. I also worked through how requirement IDs could connect to design elements and planned tests.

**Decisions made:** I wanted the Must features to define a realistic first release. Should features should only be added after the core workflow is stable, rather than being treated as guaranteed functionality.

**Challenges and blockers:** Changes to one requirement can affect several documents. Keeping the requirements, diagrams and specification consistent was a challenge, especially when earlier descriptions used broader feature lists.

**Hours:** Requirements review: 1.5; specification: 1.5; traceability: 1. **Weekly total: 4 hours.**

**Related evidence:** Other_Design_Docs/09_Requirements_Document.md; 09_Technical_Specification.md.

**Evidence E10:** [09_Technical_Specification.md](../Other_Design_Docs/09_Technical_Specification.md). Traceability table maps requirements to components and planned tests.


## Week 11 — Testing and ethics (Reconstructed)

**Date range:** Nov 02–Nov 08, 2026

**Work completed:** I worked through planned tests for valid votes, duplicate requests, permissions and storage failures. I considered how to test demographic privacy using groups of four and five votes. I considered how a Git-history audit and a gitignore file could help prevent accidental exposure of sensitive information. I also reviewed what information should never appear in logs or source control.

**Decisions made:** I wanted tests to check actual database records as well as what the browser displays. For demographic comparisons, the final design hides the entire breakdown if any nonempty group has fewer than five votes.

**Challenges and blockers:** The application has not been implemented, so these are planned tests rather than passed tests. The main goal was to keep sensitive information out of the repository and make the planned checks repeatable.

**Hours:** Test planning: 2; ethics review: 1.5; Git audit and documentation: 1.5. **Weekly total: 5 hours.**

**Related evidence:** Planning/10_Test_Plan.md; Ethics_Statement.md (related artifact).

**Evidence E11:** [Ethics_Statement.md](../Ethics_Statement.md). November 12 audit names Hannah and records commit 5e73f97, Add gitignore for secrets and local files.


## Week 12 — Presentation preparation (Reconstructed)

**Date range:** Nov 09–Nov 15, 2026

**Work completed:** I worked on explaining the project in a way that would make sense to someone outside our team. I considered how to summarize the architecture without reading every component or requirement aloud. I planned the speaking order and considered which slides needed more explanation during rehearsal. I reviewed the timing and the need to explain optional features clearly.

**Decisions made:** I wanted the main presentation to focus on the user experience, the voting flow and the major design decisions. Detailed diagrams and technical questions could be handled using backup slides.

**Challenges and blockers:** The time limit made it difficult to explain every detail. The rehearsal notes also identify speaking pace and offline playback as areas needing attention.

**Hours:** Slides and script: 2; speaking preparation: 0.5; revisions and review: 1.5. **Weekly total: 4 hours.**

**Related evidence:** Presentation slides; Run_Sheet.md (related planning record).

**Evidence E12:** [Run_Sheet.md](../Presentation/Run_Sheet.md). November 17 rehearsal: 8:33 recorded practice and 4:52 live practice including Q&A. This is rehearsal evidence, not final recording duration.


## Week 13 — Presentation revisions and recording (Reconstructed)

**Date range:** Nov 16–Nov 22, 2026

**Work completed:** I reviewed the presentation material and considered how to make the explanations more natural. I worked through the distinction between the core demo and features we hope to add later. I considered how to explain the privacy rule and the limitations of guest voting without making the project sound more complete than it is. I also reviewed the speaking handoff and recording materials. The November 17 run sheet records a joint rehearsal, including live and recorded practice.

**Decisions made:** I wanted the presentation to describe design work as completed planning, not as a working application. The spring demonstration should prioritize a reliable core voting flow.

**Challenges and blockers:** Timing and coordinating the recording were challenges. I wanted the recording to flow naturally between speakers without repeating the same explanation.

**Hours:** Script revisions: 1.5; slides and review: 1.5; recording preparation: 1. **Weekly total: 4 hours.**

**Related evidence:** Presentation/Everybody_Votes_Presentation.pptx; Run_Sheet.md; recorded MP4.

**Evidence E13:** [Everybody_Votes_Presentation.pdf](../Presentation/Everybody_Votes_Presentation.pdf). Final presentation artifact; recording and run sheet support preparation, not individual hours.


## Week 14 — Final report and readiness (Reconstructed)

**Date range:** Nov 23–Dec 02, 2026 (extended final reporting period)

**Work completed:** I worked on bringing the existing project documents together into a final report. I reviewed the required ten sections and considered where the requirements, diagrams, test plan and presentation should be linked. I worked through how the traceability matrix could help us find the right tests when implementation begins. I also started organizing my individual reflection and effort evidence.

**Decisions made:** I wanted the README to be the main report rather than copying every supporting document into it. The final version should distinguish completed design work from planned implementation and identify unresolved decisions.

**Challenges and blockers:** There were no major technical blockers. The main focus was making the report easy to navigate and leaving a clear starting point for spring.

**Hours:** Report organization: 1.5; consistency review: 1.5; notebook and reflection: 1. **Weekly total: 4 hours.**

**Related evidence:** README draft; Assignment 14 instructions; final commit once created.

**Evidence E14:** [README.md](../README.md). Final report draft; final commit and tag remain to be verified.


**Total hours: 53.**

**Summary:** This semester helped me understand how much work goes into designing an application before writing code. I learned to think beyond the normal voting flow and consider what happens when a request fails, a user tries to vote twice or a feature creates a privacy concern. I also learned that keeping documents consistent is important because we will rely on them when we start building. In spring, I want to get the basic interface, voting and results working first, test the difficult cases early and keep the documentation updated as we make changes. I feel confident about the design and want to carry the same attention to detail into implementation.
