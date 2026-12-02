# Self-Assessment Essay — Hannah Krzywkowski

CS 5001 | Everybody Votes | Fall 2026


Throughout this semester, I gained a better understanding of how much planning goes into developing an application before writing code. In previous classes and internships, I usually had existing requirements or a fairly clear idea of what I needed to build. This project gave me more experience making those decisions myself. I enjoyed taking a general idea and figuring out what features we wanted, how they would work and how the different parts of the application would connect. My assigned areas were the web interface, voting and predictions, and results and statistics. I also wanted the documentation to be useful when we started building rather than just something we submitted for class. One of my strengths is looking at the project as a whole while still paying attention to smaller technical details. For example, a simple vote involves decisions about user identity, poll timing, database storage and what the user sees afterward.

One design decision I am particularly happy with is how we planned voting and access to results. I wanted people to be able to participate without creating an account, while still limiting duplicate votes and avoiding influencing people's answers by showing results too early. I think the design strikes a reasonable balance between usability, fairness and privacy. I also like that we separated the core voting experience from optional features so we have a realistic starting point. If I could change something about our process, I would spend more time creating detailed interface mockups earlier. Having a clearer picture of each screen would help us discuss the user experience and work through situations such as closed polls, invalid choices and failed submissions. I would also use those mockups alongside the requirements when reviewing changes.

The part of the design I am least certain about is how guest voting will behave in more complicated situations. The normal voting process is straightforward, but multiple browser tabs, simultaneous requests, deleted cookies and switching between guest and registered accounts introduce additional challenges. Our design gives us a reasonable starting point, but some decisions will be easier to evaluate once we have a working application. Next semester, I want to implement the basic voting flow early and test it with repeated and simultaneous submissions using a disposable database. I would check both what the user sees and what actually gets stored. I also want to make sure the interface is easy to understand without requiring instructions. Overall, I feel confident about the direction of the project and look forward to seeing how our planning translates into a working application.


## Supporting project references

- Peer_Review_Notes.md, PR-03 and PR-07: Hannah is named as owner of the uncertain-write and supporting-service error design changes.
- 09_Technical_Specification.md: component ownership and requirement-to-test mapping provide context for the reflection.
- Run_Sheet.md: documented rehearsal and speaking responsibilities.


