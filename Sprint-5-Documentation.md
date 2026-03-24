## Sprint 05 Summary

This sprint was focused on the partial implementation of **Epic 04: Indoor Navigation**. 

Originally, we have planned on implementing four out of the five user stories that complete this Epic. We have also discussed resolving some bugs that were flagged by some team members to improve our user interface before conducting our usability test. However, due to some and engagements overlays with school work, midterms and snow storm, some parts had to be delayed to the following sprint.

We have started Sprint 5 with a total of 110 story points, and finished the sprint with 66 story points remaining. We completed 1 user story, have 2 currently in review and 1 in progress. Therefore, technically speaking, only 1 user story was completely delayed. The other ones were either completed or worked on and soon ready to-be merged. Despite wanting to merge all of our user stories, we decided as a team to not rush and take the time to properly review every feature and continue to deliver thorough PR reviews. One of our highlighted strengths in the previous release was the PR review improvement and we did not want to go back on our progress. Delaying a user story but merging clean and refactored code was still considered a win for us.

Furthermore, we did advance in the resolution of declared bugs. During this sprint, we resolved three UI bugs that were flagged previously. They were all addressed in the same PR, under different commits (that can be viewed in our Defect Tracking Page). We also refactored several parts of the code through this PR by providing insightful comments and guidelines through team work. 

Additonally, we completed our usability test using Smartlook by recording 30 sessions with different users asking them to complete pre-defined tasks using our application. Through this data, we were able to conclude some pain points that users were facing and came with a plan to solve them and better our overall user experience. More can be viewed in the Usability Testing page.

All issues related to this sprint can be found in the Sprint 5 project view through the link below.

https://github.com/orgs/The-Innovators-390/projects/1/views/17

### Sprint 05 USP Table:


| Story ID | Name | Planned USP | Status |
|---------|------|-------------|--------|
| #46 | US-18: Locate rooms (start or destination points) in Indoor Maps for Specific Floor. | 39 | ✅ DONE |
| #48 | US-19: Show Shortest Path Directions | 23 |🟣In Review |
| #50 | US-21: Highlight indoor points of interest | 9 | 🟡In Progress |
| #51 | US-22: Be able to show directions between rooms in different floors | 17 | 🟡In Progress |
| #52 | US-23: Show Indoor Directions from SGW to Loyola and vice versa | 17| 🔴Delayed |

## Sprint 05 Burndown Chart

This is the burndown chart of Sprint 5. We had a total of 110 sotry points and finished the sprint with 44 of them completed.

<img width="1295" height="733" alt="image" src="https://github.com/user-attachments/assets/86ca209c-60b4-45e8-a2d1-301aea30dbe6" />


## Sprint 05 Restrospective


**Keep Doing**:

- Team Collaboration:

Once again, one of our biggest strengths during this Sprint was the team collaboration. We faced some issues at the beginning of the sprint regarding some conflicting schedules and midterm season. We also had some challenges during the implementation of US-18 where very heavy files were integrated to the project, adding some technical challenges (crashes, emulator problems, etc). 

Fortunately, we were expecting those technical troubles and collectively worked together on trying different solutions to make it work. We also saw some teammates proposing to take over some tasks to help aleviate the charge on other teammates and support the process. This showed team synergy and balance, a big highlight for us


**Stop Doing**:

- Never merge a PR without 2 approvals, even if it is a simple Sonarqube fix. Two reviews is always better than one and have a better chance of catching a potential bug that could cost us too much. This was not a major issue though, more of a gentle reminder.

**Start Doing**:

- Our biggest start doing this sprint was the way we approached commits when working on a feature/general implementation. As explained below, we changed our methodology regarding commits to better reflect the changes we bring to the code (whether it is refactoring or fixing a bug or fixing a Sonarqube issue). 

**Do More**:

- Better Documentation: 

After our feedback received during Release 02 where it was recommended we explore more refactoring methods and work on more Sonarqube fixes, we had a discussion meeting where those recommendations were addressed. We realised that diversity in refactoring was something we already did as a team but lacked documentation for it. The same goes for addressing Sonarqube issues. Team members have an extension on their coding platform made for Sonarqube that runs it before pushing a PR and displays a list of issues with their level of complexity. We would then fix them internally before our PR being visible on Github. 

The truth was the work was being done, but lacked proper documentation. It is why as a team we decided to shift our work method a bit and decided to document more our work. This was done through more numerous meaningful commits that reflect better the work being done instead of fewer ones that don't put emphasis on all the efforts. 

Below is a screenshot of commits in a PR addressing some bugs. As you can see, commits now are more numerous and are more descriptive in the work that was done. Previously, we would have simply made one or two with all the changes. However, this was not reflective of the amount of work and refactoring we were doing. This method highlights better our commitment to better code and dedication.

You can view the commits in detail here: https://github.com/The-Innovators-390/TheInnovators/pull/338 

<img width="949" height="741" alt="image" src="https://github.com/user-attachments/assets/5e0cef79-20a3-45fc-9b64-f036ab852438" />


**Do Less**:

- Solo "Worryiness":

One challenge we had this sprint is that we had several conflicting time/schedule issues due to other exams that were unexpectedly postponed. This ended up causing some delays in the implementation of the first user stories and delays in the overall sprint. This situation encouraged us as a team to have more open and honest conversations with each other where each one of us was a bit vulnerable about their time management struggles. 

Fortunately, we have a great team that is supportive and caring. We re-stratergized for the rest of the sprint to change our priorities and balance each others work. As a result, instead of staying stuck and negative, we simply moved our plan around and came up with a course of action that still advanced us overall and supported everyone with their midterms. 
