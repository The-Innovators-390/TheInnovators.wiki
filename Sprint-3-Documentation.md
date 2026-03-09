
## Sprint 03 Summary
During this sprint, the team completed all of the implementation of Epic 2: Outdoor Directions.

This epic focused on implementing all the necessary user flow and user interface that now allows users to select starting and end destinations (including their own real-time location) and get a summary of possibles routes. Users also have the functionality of selecting a preferred transport mode. This choice updates the routes displayed accordingly. After choosing the route and transportation mode, the user have supported live directions to assist him in getting to the chosen end-point. All identified edges cases were handled to ensure smooth user experience.

At the start of the sprint, we had an unexpected delay that affected our initial time estimates. This shift of approximately 56 hours resulted with the decision of postponing the review of some of the Maestro tests and Usability Test to the beginning of the following sprint. Fortunately, thanks to the team's efforts, all of the implementation work for these tasks was completed during Sprint 3, leaving only the pull request review and final functional verification for completion.

Over the course of two weeks, we completed a total of 187 user story points. The workload was manageable and distributed logically among team members according to strengths and responsibilities. End-to-End tests using Maestro were also implemented for 3 out of the 4 completed user stories, which was a better outcome than what we expected due to our unanticipated challenge. The remaining are planned to be implemented early Sprint 4 with a better planning regarding implementation.


### Sprint 03 USP Table:


| Story ID | Name | Planned USP | Status |
|---------|------|-------------|--------|
| #128 | US-7: Selecting the Starting and Destination Points | 34 |  ✅ DONE |
| #129 | US-8: Use Current Location as Starting Point | 31 | ✅ DONE |
| #130 | US-9: Integrating Concordia Shuttle Bus Schedule | 41 | ✅ DONE |
| #131 | US-10: Display Shortest Route on the Map using Google API | 47 | ✅ DONE |
| #187 | US-11: Display Directions using Google API | 21 | ✅ DONE |
| #180 | US-12: Support Directions from Loyola to SGW and Vice-Versa | 13 | ✅ DONE |


## Sprint 03 Burndown Chart


<img width="1279" height="683" alt="image" src="https://github.com/user-attachments/assets/9cb088cf-9ef7-49fa-bddb-d8f7dcf14958" />

_Edit: Here is the burndown chart generated with the provided tools. As you can see, it is not representative of our efforts and workflow. This issue was addressed in the retrospective to attempt at solving it as well as during Sprint 4_

<img width="732" height="582" alt="image" src="https://github.com/user-attachments/assets/58615d47-fae5-482b-8141-e40a70e076a8" />


## Sprint 03 Restrospective


**Keep Doing**:

1) Our team shifted the way we approach PR reviews during this sprint to make sure we cover all of our bases and merge truly good quality code. This goal of ours was translating in deeper, more detailed pull requests reviews that covered some if not all of the following guiding points:

**- Functionality:** Does the app continue to behave as before after those new changes? Is the implemented task behaving correctly and as defined by the team?

**Example:**  https://github.com/The-Innovators-390/TheInnovators/pull/239

<img width="1044" height="365" alt="image" src="https://github.com/user-attachments/assets/2b1587d3-0fae-4892-b0b6-5b314e3cc1ac" />

**- Acceptance Tests:** Does the implemented task answer **all** of the set acceptance criterias or no?

**- User Interface:** Does the implemented feature looks like our UI mockups (interface that we agreed upon)? Now that it is implemented, is there any changes that we suggest to make the user experience better? Is the interface considerate of our diverse pool of personas?

**Example:** https://github.com/The-Innovators-390/TheInnovators/pull/252

<img width="1034" height="490" alt="image" src="https://github.com/user-attachments/assets/fbbc9b47-c34a-4d8f-89e2-8a30d4e3b5c0" />


**- Performance:** Is there a way to make our code more performant with a better time complexity? Is there an unecessary block of code that slows down our overall performance?

**Example:** https://github.com/The-Innovators-390/TheInnovators/pull/241

<img width="973" height="558" alt="image" src="https://github.com/user-attachments/assets/36044774-856d-4393-b0db-44666e8aef5c" />


**- Code quality:** Is the new code of quality? Meaning: can we maintain it? Does it make sense? Is every declared method or variable used? Can we extend it? Is there hidden runtime traps that can be avoided with some refactoring?

**Example:** https://github.com/The-Innovators-390/TheInnovators/pull/251

<img width="960" height="583" alt="image" src="https://github.com/user-attachments/assets/f526ae87-5c8e-4594-a0f6-11b4587862ef" />


**- Refactoring:** How can we make this code better? Is the structure and placement following the best option possible? Can we extract a class or method to encourage code reuse and avoid unnecessary duplication?

**Example:** https://github.com/The-Innovators-390/TheInnovators/pull/241

<img width="983" height="395" alt="image" src="https://github.com/user-attachments/assets/6ca5b7c9-81f8-4ed6-9486-0a67d82348fc" />


**- Testing:** Are the tests for the added tasks covering at least 80% of new code (minimum)? Do they all pass? 

**Example:** https://github.com/The-Innovators-390/TheInnovators/pull/242

<img width="1030" height="250" alt="image" src="https://github.com/user-attachments/assets/3ee28aa5-818d-4ed2-91b8-06fc4244bdc3" />


**Stop Doing**:

- Stop waiting that everything is perfect to push the pr for review. One habit change that we would like to work on as a team is taking the habit of pushing pull requests earlier even if some components are missing (like tests). This will give time to other teammates to still review the code and other parts while you work on the remaining details such as adding tests or fixing some minor UI bugs. Additionally, it will help us stay on track with our tentative timeline and remove avoidable pressure from the team.


**Start Doing**:

- To help us with GitHub Projects management, we have decided to implement an automated feature through GitHub Actions that will automatically move issues in github according to the status of the pull request linked to it.

The workflow is as follow: When a pull request is pushed and linked to issue A, issue A is automatically moved from the In Progress column to In Review Column. When the PR is approved, issue A is then moved to Closed column. This helps us with maintability and reduces back and forth with other team members as we know now Github projects is 100% up to date.

- To better even more our pull-request reviews, we have decided to implement a new structure regarding reviews where the goal is to focus on at least 3 different components of PR reviewing every time and nominate team members to accomplish them with a delay of 5-8 hours. The goal of this method is to ensure we dive even deeper in the quality of our code and rotate  between team members to make sure everyone is on track and can take over at any moment.

**Do More**:

- Refer to our design patterns when coding a feature. It helps the reviewers better understand your code and avoid repetitive comments such as "This does not follow our design pattern, please adjust" and unnecessary delays. 

- Quick 1- way messages on our communication channel (Discord) updating the team of any advancement. This keeps a sense of harmony as we all know what is actively being worked on and allows for quick and smoother time adjustements if we are anticipating a challenge.

**Do Less**:

- Private Communications and more group updates to make sure we preserve group synergy

- Not seek help: the sooner you see help with the issue you are facing the sooner the team can help! This was definitely a big lesson for us during this sprint
