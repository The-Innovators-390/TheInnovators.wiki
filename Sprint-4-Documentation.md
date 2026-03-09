## Sprint 4 Summary

Sprint 4 focused on the implementation of **Epic 3: Getting Directions to My Next Class (via Google Calendar)**. This feature was divided into four user stories, each consisting of around 4 to 6 sub-tasks that the team worked on together. In total, the epic was estimated at **107 story points** and was completed over a two-week period, from February 23rd, 2026 to March 8th, 2026.

In addition to development work, story points were also assigned to several non-development tasks that contributed to the overall progress of the project. These included tasks such as improving documentation and updating it, designing UI mockups for upcoming features, and setting up the usability testing process, etc. All issues related to this sprint can be found in the Sprint 4 project view through the link below.

https://github.com/orgs/The-Innovators-390/projects/1/views/15 

Furthermore, the team dedicated a significant portion of the sprint to refactoring and code quality improvements. These efforts included restructuring certain files to better align with our chosen design patterns, UI-bugs refactoring, and addressing code quality issues (flagged by SonarQube) through focused pull requests. According to our planned timeline, the team aimed to complete approximately 80% of the user story implementation during the first week, allowing the second week to focus on refactoring, usability testing and code quality fixes. This plan was successfully followed for the vast majority of the sprint’s tasks.

### Sprint 04 USP Table:


| Story ID | Name | Planned USP | Status |
|---------|------|-------------|--------|
| #82 | US-14: Connect to Google Calendar | 32 |  ✅ DONE |
| #88 | US-15: Calendar Selection among Multiple Calendars | 19 | ✅ DONE |
| #91 | US-16: Find Location of Classroom from Next (upcoming) Calendar Event | 24 | ✅ DONE |
| #95 | US-17: Generate Directions to Next Class (based on the current time) | 32 | ✅ DONE |


## Sprint 04 Burndown Chart

<img width="740" height="589" alt="image" src="https://github.com/user-attachments/assets/82869300-933e-4b5f-ad8b-cb29a270a9f4" />

_Note: The burndown chart for Sprint 4 does not fully reflect the actual progress of the sprint. During development, several completed tasks were not immediately closed in GitHub, which caused the chart to display a higher number of remaining points than the work that was actually completed. This issue affected the accuracy of the burndown visualization. The situation was discussed by the team and is further explained and addressed in the Retrospective section._

## Sprint 04 Retrospective

**Keep Doing:**

- Team Collaboration: Great Team Collaboration had a huge positive impact on our performance this sprint as we had a lot of PRs to review (from implementation, to refactoring, addressing Sonarqube issues, Maestro tests, etc.). All members had to pitch in of their energy and extra time and focus on delivering thorough reviews in a timely manner. This collective effort allowed us to have more time to do more refactoring than initially planned and fix more Sonarqube issues than planned. Currently all high severity issues on Sonarqube are resolved which was beyong our expectations.

**Stop Doing:**

- Un assign yourself some tasks without informing the team as it can create conflict and misunderstandings. Always shoot the team a message if you cannot complete a task or is having difficulty with one so we can all step up and solve it together. 

**Start Doing:**
1) After Sprint 03 Retrospective, we established as a team that one of our challenges was to update our GitHub Project in a timely manner. This created some issues mainly miscommunication. Also, since issues were closed way after they were actually completed, it caused us to get an inaccurate burndown chart at the end of the sprint. This not only affects our the representation of our work but also does not help us better understand our team velocity. As you saw in Sprint 03 Documentation, the burndown chart shows incomplete user points which is incorrect as tasks were started and completed in a balanced manner during the two weeks that formed the Sprint.

Following this, we setup an automation through GitHub Actions that will automatically move the linked Issues in a PR to the appropriate section in the Backlog. 

https://github.com/The-Innovators-390/TheInnovators/pull/299 

When an issue in linked to a Pull Request, it is moved to the In Review section. When the PR is closed but not merged, the issue is moved to the To Do section as it was not completed. When the PR is merged, the issue linked is moved to the Closed section. The functionality of the automation was tested and approved in a test-PR and test-Issue as shown below.

https://github.com/The-Innovators-390/TheInnovators/pull/300

<img width="1121" height="180" alt="image" src="https://github.com/user-attachments/assets/5c622f6b-7487-4f53-abe8-48792fae6bf3" />


<img width="547" height="321" alt="image" src="https://github.com/user-attachments/assets/5714701b-d2f2-4dc5-9a95-b56837edd289" />

However, there was another challenge that we faced in Sprint 04: if the author of the PR did not include "Closes #of the issue" in the PR description when first opening the PR, then the automation would not run as it was implemented to be triggered when the keywork "Closes" is in the description.

_This design choice was made to accomodate the situations were a PR would be open without being linked to any issues. We did not want the automation to fail and create delays because of this special case scenario._

Again, this challenge affected our generated burndown chart as similarly to Sprint 03, it was not accurately representing our advancements. Authors would forget to mention "Closes #" and as a result, issues were closed way after being completed.

A strategy that we decided to implement to fix this problem is setting up PR description templates in GitHib. Those templates, similar to the issue templates, would be suggested to the author opening a PR as soon as they do. They contain all necessary information that must be included to improve our communication and clarity. Most importantly, all templates contain a Related Issues section where we can add the issue number. This change should support our developers in remembering to mention the issue at hand, and trigger the automation to run on the PR with the rest of our Continuous Integration. This solution should also help us generate more accurate burndown charts for following Sprints as issues will be closed gradually. To be continued!

https://github.com/The-Innovators-390/TheInnovators/tree/main/.github/PULL_REQUEST_TEMPLATE.md

Example: Feature Implementation Template

<img width="1359" height="372" alt="image" src="https://github.com/user-attachments/assets/c68f2333-827f-444f-84cc-1a04ea35331b" />

**Do More:**
- As a team, we discussed taking the initiative to solve more conflicts merge. Up until now, we have organized our tasks completion timeline in a sequential manner. One or two team members would focus on a user story and implement it, then after merge 2 other members would work on the following user story. This strategy had its advantages: we had limited people working on the code at the same time and had very little merge conflicts to solve. This saved us time and headaches.
In the upcoming sprints, we discussed potentially changing the way we approach user stories and start implementing more than one in parallel, then invest time solving merge conflicts. This will allow us to advance earlier in user stories and possibly finish the implementation earlier. This new strategy will be revisited during the planning of Sprint 5.

**Do Less:**

- Postponing of smaller tasks: as the sprint progressed, we had to postpone the completion of smaller tasks such as recoridng of maestro test or acceptance test to focus on other ones, and push PRs to allow more time for reviews. However, a downside to this action is that closer to the deadline we end up with numerous small tasks (with fewer points) that still need to be completed and still require some time invested. It also tend to confuse the team as we found ourselves working on sub-tasks of user stories that were closed long ago. 