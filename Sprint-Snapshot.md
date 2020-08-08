## Sprint 1: 6<sup>th</sup> July

**Scrum master: Pratik Thanki**

What have I done this week?

* Team sprint board is organised
* Project re-structured to Maven
* Unit-testing set-up
* Github PR's and Polly set-up on Teams channel for week two
* master set to protected branch and rules set-up to ensure poor code does not get merged

What problems have I encountered?

* Re-structuring project to support unit-testing took more work than expected
* Setting up code coverage via [codecov](https://codecov.io/) was a little tricky
* Issue getting PR and branch rules set-up (thanks @Ruta!)

Have I solved them and how?

* Issues have now been resolved. 
* Team has worked great together to create foundation for app and tackle requirements 
* Good team communication/ discussion in PRs to improve code quality

**Product Owner: Svetoslav Anastasov**

What have I done this week?

* Helped prioritese work and organise sprint board
* Started designing the command line interface and app workflow. 
* Worked on https://github.com/pratikthanki/NewBank/issues/12
  * Implemented a menu of options that would allow user to interact with their account, improve UX and handle user input.
  * Menu options support existing fucntionality (i.e MOVE, NEWACCOUNT)

What problems have I encountered?

* Had some trouble getting the project loaded in InteliJ.
* Had an issue with the code where the closing statement for the bufferreader was causing the server to crash. 

Have I solved them and how?

* Most issues have now been resolved. 
* Team collaboration and discussion in PRs to improve code quality.

## Sprint 2: 13<sup>th</sup> July
Scrum Master: Svet Anastasov

What have I done this week?

* Team sprint board is organised
* Task have been allocated accordingly
* Worked on implementing a solution for https://github.com/pratikthanki/NewBank/issues/3
* PR reviews and discussions

What problems have I encountered?

* Re-structuring the project to improve class structure
* Restructuring unit test so developers would be able to inject and reset static data per test.
* External time pressures for differet members of the team, as all of us are busy with work and we didn't manage to completed all of the planned tasks

Have I solved them and how?

* Problems 1 and 2 required research, analysis and a lot of testing.
* Communication has been good, as we get a lot of productive disccuions through PR reviews.
* Trying to use various tools (i.e Microsoft Teams Bot) in order to ask people to check in and stay up to date.

## Sprint 3: 20<sup>th</sup> July
Scrum Master: Ruta Puodziunaite

What have I done this week?

* Implemented logic for credit cards and savings accounts, that pay out interest and can be used to set up standing orders
* Most of the fundamental goals of the project have been completed, finishing touches added to these
* Prioritised the tickets to ensure that we can deliver what is required, and assigned tickets to balance the workload.

What problems have I encountered?

* Different versions of Java were used by team members, causing issues downstream. This has now been rectified, and the whole team is using Java 8.
* Due to work closely related between a few team members, and the ongoing refactoring and restructuring to improve the flow of the application, there have been some git conflicts that needed to be resolved.

Have I solved them and how?

* We have decided to use Java 8 as this is the version that Maven was already set up to use. Confirmed with the team that this is the version everyone will use going forward.
* Everyone resolved conflicts in a timely manner to deliver on the sprint goals.

## Sprint 4: 27<sup>th</sup> July
Scrum Master: Peter Orisadipe

What have I done this week?

* Facilitated sprint planning to create the sprint backlog.
* Created New Customer Registration feature for NewBank and reviewed PRs created by team members.
* Encouraged continuous team communication. 

What problems have I encountered?

* Code conflict resulting from delayed code merger with/pull from the master repository.
* Simultaneous update to common code (i.e. code affecting application features being implemented by other developers).
* Timezone and individual schedules impacting team communication (i.e. delayed responses).

Have I solved them and how?

* Additional meetings / focused discussion with more experienced development team members on resolution to code conflict. 
* More frequent code pulls from master repository to keep abreast of current codebase state.
* Improved communication through use of messaging platforms (including WhatsApp occasionally). 
* Avoidance of update to common code areas  without prior discussion with team.


## Sprint 5: 3<sup>rd</sup> August
Scrum Master: Ovuokerie Okelezo

What have I done this week?

* Implement a persistent database with H2
* Mutation testing was implemented
* Performed code review for teammates

What problems have I encountered?

* Merge conflict problems
* Mutation score reduction due to low number of unit testing
* Tests interfering with other tests. Running a test on its own passes but as part of a build it fails

Have I solved them and how?

* Resolved merge conflicts by comparing local changes with remote change.
* Increase mutation score by adding unit tests that were missed.
* Resolved this by analyzing all the tests, for example in the savingsTest.java, it had an unused newBank variable. Removing the variables resolved the problem.
