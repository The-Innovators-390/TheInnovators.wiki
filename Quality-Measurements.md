# 10. Quality Measurements

Quality measurement was conducted at the end of each sprint to objectively evaluate the evolution of the system’s internal quality. Automated static analysis tools and coverage reports were used to track multiple quality metrics including size, duplication, documentation, complexity, technical debt, security vulnerabilities, and code convention violations.
The collected metrics allowed the team to identify quality risks early, prioritize refactoring tasks, and continuously improve maintainability, security, and readability across sprints.

| Category        | Commit/PR | Description |
|----------------|----------|------------|
| Technical Debt | 9fbd38e | Extract Method |
| Technical Debt | 8f5939e | simplify building details and centralize campus popup logic |
| Technical Debt | b15378e | added ToggleButton.tsx to refactor code |
| Technical Debt | e456ab8 | refactored the code |
| Technical Debt | 118d5b3 | fixing types.ts file attributes |
| Technical Debt | 88da09c | fix layout test import path and stabilize CI |
| Security | dc72424 | fix on api key leak |
| Security | 7786b43 | adding env line to gitignore |
| Security | 228523d | remove Google service files from repo|
| Code Conventions | 12ff674 | fix Prettier formatting for campus tests |
| Code Conventions | ea6fac2 | format jest setup mocks |
| Code Conventions | 6f8b612 | fix Prettier formatting for building popup components |
| Code Conventions | 05dc68e | Fixing an issue by installing Prettier in /main |
| Code Quality | f385669 | Fixed SonarQube issue and added more tests |
| Code Quality | 2c7f8b7 | Added Node 20, full git history and fixed SonarCloud scan |
| Pull request | PR#221 | Insufficient zoom level for medium and small campus buildings on selection |
| Pull request | PR#148 | setting-target-coverage-on-80-codecov |
| Pull request | PR#21 | Set-up-SonarCloud-code-quality-analysis-in-CI |

### Refactoring Actions

| Category | Actions Taken | Commit | Effect on metrics |
|----------|---------------|--------|-------------------|
| Duplication | Merge campus brand bars into shared implementation | ae6ddf7 | Reduced duplicated lines & addressed SonarQube duplication |
| Complexity | Extract Class / Extract Component (campus UI) | e378e8f, 4f3f83c, b15378e | Lower cyclomatic complexity per file, clearer responsibilities |
| Complexity | Pull Up Method (shared behavior) | 43c3c04 | Less duplication, single place for logic |
| Readability / design | Extract ToggleButton component | d74352a, e456ab8 | Clearer UI logic & improved readability in map/campus code |
| Structure | Move SGW data to JSON, refactor app structure | a8a090a | Better separation of data and logic & maintainability |
| SonarQube / quality | Fix SonarQube issues and add tests | f385669 | Reduced technical debt and code smells |

| Metric | Sprint 1 | Sprint 2 |
|--------|----------|----------|
| Size (LoC) | 1016 | 3746 |
| Duplication | 0% | 0% |
| Documentation | 2.4% | 1.6% |
| Complexity | 57 | 162 |
| Technical debt | 40 mins | 35 mins |
| Security vulnerabilities | 0 | 0 |
| Code convention violations | 8 | 7 |

<img width="508" height="373" alt="image" src="https://github.com/user-attachments/assets/a507703c-51d9-4e37-8b03-e85015d7e8a3" />

