This section includes the testing report for Release 01

# 6.1 Unit Testing

To implement Unit Testing on our React-Native application, we used Jest. This unit testing tool is used throughout the project to test, more importantly, components of the application. As React-Native is a component-based framework, when we create components such as the campus map or the building’s pop-up window, we create Jest tests to cover the correctness of the rendering and the behavior of those components. 

For example, when creating the welcome page, we created a unit test to ensure that the rendering of the sub-components of the Welcome.tsx component was done correctly, but behaved that way as well. For instance, in that test, we made sure that the “Continue without signing in” button correctly allowed the user to continue without signing in. 

Moreover, error handling is also covered in testing, such as the building’s information not loading in the pop-up window. In this case, we made sure that the error is safely handled by our system, allowing the user to understand the problem and proceed accordingly (i.e., retry or move to another page). 

Additionally, some other reused components, such as the purely aesthetic bar at the bottom of the UI is also tested since it doesn’t depend on animation or gesture-based interactions.

While our testing coverage is objectively high (XX%), the unit testing coverage is not fully exhaustive because some components in the system rely on animations and gestures, which are harder to cover through Jest. For example, the toggle button that allows movement between the campuses does not have its associated Jest file, unlike other components like the “Continue without signing in” button. In this case, because the button relies heavily on the animation of the button moving from SGW to Loyola, the testing would be much harder to implement than simply testing out its logic as we did for the “Continue without signing in” button. Therefore, we prefer creating as much coverage as possible through Jest on components that are independent of movement (i.e., screen components and static UI). The remaining coverage gap will be filled with End-to-End (E2E) tests with Maestro, which tests not only gesture-based interactions, such as zooming the map with 2 fingers, but also the user flow of implemented features. This way, the combination of testing methods will provide a balanced and stable testing environment for the project and its development.

# 6.2 Test Code Coverage

<img width="719" height="426" alt="image" src="https://github.com/user-attachments/assets/01a400c8-e506-4c57-824d-4780036a0a5c" />

_Figure 1: Test coverage report showing 100% coverage across statements, branches, functions, and lines for all tested files, with 78 tests passing (2 test suites failed out of 16 total)._

# 6.3 Acceptance Testing

All of our acceptance testing were done through screenrecordings showing the functionality of the feature. Furthermore, a live demo of our application was demonstrated to our Product Owner.

Acceptance tests can be viewed on GitHub through the following link:

https://github.com/The-Innovators-390/TheInnovators/issues?q=is%3Aissue%20state%3Aclosed%20label%3Aacceptance-test

# 6.4 System Testing

# 6.5 Usability Testing
## 6.5.1
In order to measure usability of the Concordia campus guide map, the following metrics will be used:

**Task success rate**

Task success rate would measure whether users successfully complete desired tasks without assistance, such as finding a specific building on the map, getting directions to a class or directions to a building in another campus than the one where the user is located. 

**Time on task**

Time on task would measure how long it takes a user to complete tasks that are supported by the core functionalities of the app. For example it can measure how long it takes to get the directions to the next class or the time it takes to select and adapt the app to their profile preference. 

**User satisfaction score**

User satisfaction score would measure the perceived usability and user experience. Users can be asked about how easy it was to navigate the map or how easy it was to get the directions to their destination. 

**Learnability**

Learnability to evaluate how quickly first-time users understand how to use the app without instructions. This metric is important for new students and guest users unfamiliar with the campus.

**Recoverability**

Recoverability to measure how easily users can recognize an error and return to a correct state after making a mistake. Ensuring good recoverability prevents the users from being blocked or confused when errors occur and allows them to continue navigating smoothly. For example if they search the wrong destination, the back eraser button allows them to remove the destination from the search field and enter the correct one. 

## 6.5.2 Tools

The research made on the tools first started with a research on the metrics we wanted to evaluate. This first research was influenced by a software engineering course (soen 357) which heavily focuses on user experience and user interface design. We looked into the international usability standard ISO 9241-11 which relates to task success rate, time on task and user satisfaction score metrics. We then looked into the Nielsen usability principles which encompass learnability and recoverability. Once we gathered the metrics to test we chose the following tools based on familiarity, accessibility and complexity: 

**Figma prototype testing **
Testing the interactive prototypes based on user stories before the full implementation allows us to verify if the requirements are fully captured by the design prior to code implementation.

**Screen recording **
Recording the mobile screen of the user gives us a real-time evaluation method to check whether or not the app is performing as expected.

**Google forms**
Collecting feedback from users gives us an insight on the user experience and on identifying ways to improve the application.

## 6.5.3 User Group Characteristics 

The characteristics of the test user group are based on the personas that we defined for our mobile application. These personas reflect different types of individuals that would interact with the Concordia campus guide map, such as undergraduate and graduate students, staff members, visitors and international students. The user group age falls between 18 and 40 years old. This range reflects the age of the main population of staff and students at Concordia University. The group includes more than one gender to diversify the test results, as each individual offers a unique perspective. Technical expertise varies from beginner to intermediate level, which reflects the level of expertise needed to use a simple navigation app that resembles ones the user group uses on a daily basis. 
In order to have a user group similar to the intended end-users we consider accessibility characteristics. Members of the user groups may have motor limitations that can affect their touch interaction with the screen, mobility limitations that need to be taken into account when designing an inclusive platform.

## 6.5.4 Test Results

Since in Release 1 no formal usability testing was conducted, therefore, no quantitative usability data is available. In the future, usability testing will be performed using the tests described in the previous sections, such as user interaction with the Figma prototype and the mobile application, screen recordings of task execution, and feedback collected through google forms. 

In future releases, the results to be collected will be the following:

Task completion success rates
Time required to complete key tasks
User satisfaction feedback
Observed user errors or difficulties

In Release 3, these results will be analyzed and compared with the first iterations to identify usability issues and to guide UI improvements.

## 6.5.5 Analysis and Actions

As previously stated, formal usability testing has not been conducted for Release 1. However, we have a structured plan to analyze usability data and correct them in later releases. 

The results collected from the tests will be analyzed to identify issues relating with task completion, navigation efficiency, user errors, and overall user satisfaction. Most of our attention will be on criterias we deem important such as failure in completing a task, frequent user mistakes or confusion points, and negative feedback related to the interface.

After having identified these issues, we will work on improvements such as:

- Simplifying navigation flows
- Improving feedback messages and error handling
- Adjusting layout elements

Furthermore, these improvements will be implemented through pull requests. Afterwards, in Release 3, usability tests will be conducted to see how effective the changes are and will then be compared with earlier observations.

