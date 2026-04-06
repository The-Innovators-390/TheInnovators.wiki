## Sprint 06 Summary

This was the final sprint of our project, during which we implemented all remaining features, tidied the code through refactoring, and addressed all code smells.

As shown in the table below, we began the sprint by completing the delayed user stories from Sprint 5. These included US 19, US 22, US 21, and US 23. Most of them were already under review when Sprint 6 began, but they still required fixes and refactoring before they could be merged. As part of our commitment to delivering clean and structured code, we preferred taking more time on reviews rather than rushing to merge. During the first 48 hours, we thoroughly reviewed and completed two of them. We then focused on implementing US 20 and US 23 in the same PR, working collaboratively as a team. During the second week, we implemented **Epic 05: Outdoor POIs**. 
By April 3, 2026, all of our remaining user stories had been approved by our product owner.

Furthermore, we took time during this sprint to prepare for our final delivery. We continued providing thorough reviews on every PR and explored additional refactoring patterns, as presented on the following website. 

https://refactoring.com/catalog/

We also refactored parts of the application to introduce more design patterns in order to improve maintainability, ensure loose coupling, and create a single point of interaction for certain components. We implemented the Facade design pattern for the Google Sign-In Home Page and the Calendar Authentication Page, as well as the Factory pattern and the Strategy pattern for our routing algorithm. These creational and structural design patterns were chosen for several reasons, which are discussed in detail on the following page:

https://github.com/The-Innovators-390/TheInnovators/wiki/Design-Patterns-Discussion


Additionally, we took the opportunity to further tidy the codebase by addressing all remaining SonarQube issues. These issues affected different components of the application and were resolved across several PRs and commits, which can be viewed through the following link:

https://github.com/The-Innovators-390/TheInnovators/wiki/Refactoring-Report-~-3


This sprint was a great way for us to bring the project to a close. We persevered until the end to deliver a worthy application that satisfies not only our product owner, but also us as a team that values excellence and good work.


### Sprint 06 USP Table:

| Story ID | Name | Planned USP | Status |
|---------|------|-------------|--------|
| #48 | US-19: Show Shortest Path Directions | 23 | DONE |
| #50 | US-21: Highlight indoor points of interest | 9 | DONE |
| #51 | US-22: Be able to show directions between rooms in different floors | 17 | DONE |
| #52 | US-23: Show Indoor Directions from SGW to Loyola and vice versa | 17 | DONE |
| #49 | US-20: Show directions for students with disabilities | 12 | DONE |
| #112 | US-24: Show the nearest X (or based on a range) outdoor points of interest |19| DONE |
| #113 | US-25: Show directions to a selected outdoor point of interest | 24 | DONE |

**Total: 121 USP**

## Sprint 06 Burndown Chart

For this final Sprint, we had a total of 121 USP to complete in 2 weeks. This number was higher than our original plan as we had some delayed user stories that we had to complete, but it is still close to how we usually perform in terms of velocity and manageable. 

<img width="1274" height="744" alt="image" src="https://github.com/user-attachments/assets/51c9b68c-32ad-41e3-8bc3-f4bfb917e5e4" />


## Sprint 06 Restrospective

This sprint retrospective was definitely special, as it concluded the hard work we have done over the past three months. We reflected on our growth as a team and on the software practices that developed and evolved since Sprint 1. For many of us, this project was our first of this size, and it brought a lot of learning with it. We are grateful for all the lessons we learned and are excited to carry them with us into Capstone.

**Keep Doing**:

There are a lot of practices that we developed and that we will keep doing in Capstone and in other projects. The first one is team organization and communication. One of our strengths starting in Sprint 1 was the way our team organized its time and dedicated specific slots during the week to attend meetings and discuss our project and everything that was up to date. This allowed us to brainstorm together, help resolve blockers, realign our priorities, and build a great team connection. We continued this practice until the end of the project, as it was a strong point for us.

The second point we want to keep doing is maintaining the quality of our PR reviews. Instead of focusing only on functionality, we shifted during Release 02 toward a different approach where we not only covered functionality but also included deeper analysis of the UI and potential bugs, and most importantly, a focus on code quality. This approach did require more work, but it improved the quality of our work and allowed us to dive deeper into refactoring strategies.

The third point we would like to keep doing is the approach we used to develop our UI mockups. We would brainstorm as a team the main points we wanted to incorporate, then the UI team would come up with low-fidelity mockups to get feedback. The feedback was then incorporated to create high-fidelity prototypes and get another round of feedback. This allowed us to take everyone’s opinions into account and integrate everyone’s vision. It also allowed us to discuss feasibility and plan features in advance.

**Stop Doing**:

One thing we want to stop doing, and that is a lesson we learned during this project, is the late implementation of design patterns. Even though we refactored some parts of our code to implement them, the real purpose of design patterns is to structure the code early on and support maintainability. Had we implemented them earlier, we would have saved time, effort, and cost. When extending some features, we also would have been able to do it in a more scalable and smarter way, since the skeleton would already have been in place. Our goal moving forward is to think more carefully about design patterns and implement them earlier on. Well-designed code is good code.

**Start Doing**:

Going back to the stop-doing point, one thing we want to start doing is implementing design patterns early on. This means discussing them, designing them, and studying the code structure during the design stage, while still leaving room for flexibility, refinement, and requirement changes. That way, when someone starts coding a feature, they can follow an already established pattern and have a clearer strategy to build with.

This would help us avoid long refactoring-focused code reviews where we end up suggesting an overwhelming amount of structural changes, and it would also prevent late design pattern implementation. On the other hand, it would make the code more maintainable and more ready for extension, which is something we struggled with during the later stages of the project.

For example, the Campus Map component was becoming too large and handling too many responsibilities. We had to refactor several parts of it through commits across different PRs as well as dedicated PRs. If we had implemented design patterns from the beginning, we would have saved time and effort on those tasks.


**Do More**:

We also discussed implementing more automation earlier on in future projects to better support our planning and project management. Doing so would help us reduce the time spent on repetitive administrative tasks, such as closing issues, updating the backlog, and keeping project tracking artifacts in sync, which would allow team members to invest more of their time and energy into development, testing, and code quality.

This project gave us the opportunity to explore different types of automation through GitHub, and it showed us how valuable these tools can be when they are integrated properly into the workflow. For example, GitHub Actions can help automate tasks such as running tests on every pull request, enforcing quality checks before merges, updating issue statuses, or supporting CI pipelines that give the team faster feedback on the health of the codebase. These are all things that can improve consistency, reduce manual effort, and lower the risk of small tasks being forgotten during busy sprints.

Moving forward into Capstone, we want to explore these automation tools more deeply and use GitHub Actions to its full potential. Our goal is not only to automate simple management tasks, but also to create a more efficient and reliable workflow overall. By setting up useful automation earlier, we believe we can improve team productivity, strengthen project organization, and leave more room for the work that requires deeper thinking and collaboration.

**Do Less**:

As part of the retrospective, we also discussed how we sometimes tended to work alone on certain parts and did not always share when we were having issues. Overall, this ended up delaying us at several points, which is something we want to avoid in an even bigger project like Capstone.

Moving forward, we want to be more intentional about communicating blockers early and asking for support sooner. In a larger project, waiting too long to raise an issue can have a bigger impact on timelines, coordination, and dependency management. By being more transparent about challenges as they come up, we can help each other faster, reduce delays, and collaborate more effectively as a team.

