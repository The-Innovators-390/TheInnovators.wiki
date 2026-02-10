## Sprint 02 Summary

Sprint 2 brought a new set of challenges and valuable lessons for the team. During this sprint, our primary focus was on implementing Epic 01: Explore the Campus, which represents the first core functionality of our application. This epic was broken down into six user stories and multiple subtasks to ensure clear responsibilities, better coordination, and effective progress tracking. All related issues can be found on our GitHub under the label “Epic 1.” Additional subtasks were also created to handle Firebase setup and integration.

Since most of our testing and code quality pipelines (SonarQube, CodeCov, and JTest) were already established during Sprint 1, the team was able to begin feature development immediately and work efficiently throughout the sprint. On the design side, the UI/UX team prepared mockups for Sprint 3, laying the foundation for the next feature set. In parallel, the architecture team updated the component and domain models to reflect real-time design and implementation decisions.

All planned user stories for Sprint 2 were successfully completed. This achievement was made possible by strong team communication, clear task ownership, and adherence to our tentative deadlines. The early code freeze also allowed us to dedicate sufficient time to testing, debugging, and minor refactoring before submission. Finally, key lessons learned and process improvements were discussed during the Sprint 2 retrospective, helping the team continuously improve for future sprints.

| Story ID | Name | Planned USP | Status |
|---------|------|-------------|--------|
| #22 | US-1: Support SGW Campus Map | 5 | ✅ DONE |
| #138 | US-2: Support Loyola Campus Map | 5 | ✅ DONE |
| #26 | US-3: Make Shapes for Campus Buildings | 8 | ✅ DONE |
| #29 | US-4: Toggle Button for Switching Between Maps | 5 | ✅ DONE |
| #32 | US-5: Viewing Current Location | 8 | ✅ DONE |
| #36 | US-6: Additional Info about Buildings | 13 | ✅ DONE |
|  | US-DES: UI Mockups for Sprint 3 |  | ✅ DONE |
|  | US-ARCH: Update of Architectural Models |  | ✅ DONE |

## Sprint 02 Restrospective

During Sprint 02, the team demonstrated strong collaboration and reliability, which played a key role in the successful delivery of planned tasks. Team members were consistently available to support one another by hopping on calls to resolve technical issues, answering questions promptly, and remaining open to feedback. Tentative deadlines were mostly respected, allowing sub-teams to work efficiently and deliver features according to the sprint plan, while still maintaining enough flexibility to accommodate adjustments. However, the sprint also highlighted areas for improvement. Pull request reviews occasionally took longer than expected, slowing down merges and feature integration. Inconsistent updates in GitHub Projects reduced visibility on task progress, and test merge conflicts caused unnecessary delays. Additionally, last-minute bugs increased pressure close to the deadline, emphasizing the need for earlier stabilization and stricter planning discipline.

**Keep Doing**:
- Maintaining strong team support and availability for technical help
- Encouraging open communication and feedback within the team
- Respecting tentative deadlines to allow buffer time for adjustments
- Collaborating effectively across sub-teams and environments

**Stop Doing**:
- Delaying pull request reviews, which slows down merges and integration
- Forgetting to update GitHub Projects when tasks are started or completed
- Extending existing test files instead of creating smaller, modular tests
- Leaving bug fixes and conflict resolution to the last minute
- Merging large changes too close to sprint deadlines

**Start Doing**:
- GitHub App on our personal phones for notifications of pull request reviews
- Better use of Github Projects
- Keep most comments and reviews on Git for traceability