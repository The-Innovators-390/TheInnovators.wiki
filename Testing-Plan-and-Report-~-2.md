# 6. Testing Plan and Report

## 6.1 Unit Testing

To implement Unit Testing on our React-Native application, we used Jest. This unit testing tool is used throughout the project to test, more importantly, components of the application. As React-Native is a component-based framework, when we create components such as the campus map or the building’s pop-up window, we create Jest tests to cover the correctness of the rendering and the behavior of those components. 

For example, when creating the welcome page, we created a unit test to ensure that the rendering of the sub-components of the Welcome.tsx component was done correctly, but behaved that way as well. For instance, in that test, we made sure that the “Continue without signing in” button correctly allowed the user to continue without signing in. 

Moreover, error handling is also covered in testing, such as the building’s information not loading in the pop-up window. In this case, we made sure that the error is safely handled by our system, allowing the user to understand the problem and proceed accordingly (i.e., retry or move to another page). 

Additionally, some other reused components, such as the purely aesthetic bar at the bottom of the UI is also tested since it doesn’t depend on animation or gesture-based interactions.

While our testing coverage is objectively high (XX%), the unit testing coverage is not fully exhaustive because some components in the system rely on animations and gestures, which are harder to cover through Jest. For example, the toggle button that allows movement between the campuses does not have its associated Jest file, unlike other components like the “Continue without signing in” button. In this case, because the button relies heavily on the animation of the button moving from SGW to Loyola, the testing would be much harder to implement than simply testing out its logic as we did for the “Continue without signing in” button. Therefore, we prefer creating as much coverage as possible through Jest on components that are independent of movement (i.e., screen components and static UI). The remaining coverage gap will be filled with End-to-End (E2E) tests with Maestro, which tests not only gesture-based interactions, such as zooming the map with 2 fingers, but also the user flow of implemented features. This way, the combination of testing methods will provide a balanced and stable testing environment for the project and its development.

## 6.2 Test code coverage

### Test Code Coverage for Sprint 3

<img width="668" height="829" alt="image" src="https://github.com/user-attachments/assets/1bb2022d-7d4e-45b0-844a-250f19777ca2" />

<img width="823" height="569" alt="image" src="https://github.com/user-attachments/assets/c50e2c72-2c0f-4913-a74d-cef132cf099d" />

### Test Code Coverage for Sprint 4

<img width="1060" height="605" alt="image" src="https://github.com/user-attachments/assets/9229256f-99b2-40ae-aaea-c5abc343202e" />

<img width="1063" height="674" alt="image" src="https://github.com/user-attachments/assets/78eea03f-be22-42c9-a011-ed1792ce2bcc" />

<img width="1051" height="660" alt="image" src="https://github.com/user-attachments/assets/c648c430-2420-4c73-8df0-45f6e6212c9f" />

<img width="1059" height="664" alt="image" src="https://github.com/user-attachments/assets/f3814418-bfbe-4faf-a363-54dbe691b07a" />

<img width="1146" height="810" alt="image" src="https://github.com/user-attachments/assets/003a1143-14f0-4802-bb1f-e5932482e02c" />


## 6.3 Acceptance Testing
### Sprint 03 Acceptance Tests:

| User Story | Link|
|------------------|------------------------|
| AT-07 | https://github.com/The-Innovators-390/TheInnovators/issues/235  |
| AT-08 |https://github.com/The-Innovators-390/TheInnovators/issues/236  |
| AT-09 | https://github.com/The-Innovators-390/TheInnovators/issues/249 |
| AT-10 | https://github.com/The-Innovators-390/TheInnovators/issues/238 |
| AT-11 | https://github.com/The-Innovators-390/TheInnovators/issues/244 |
| AT-12 | https://github.com/The-Innovators-390/TheInnovators/issues/247 |
| AT-13 | https://github.com/The-Innovators-390/TheInnovators/issues/248 |


### Sprint 04 Acceptance Tests:

| User Story | Link|
|------------------|------------------------|
| AT-14  | https://github.com/The-Innovators-390/TheInnovators/issues/273 |
| AT-15 | https://github.com/The-Innovators-390/TheInnovators/issues/272 |
| AT-16 | https://github.com/The-Innovators-390/TheInnovators/issues/271 |
| AT-17 | https://github.com/The-Innovators-390/TheInnovators/issues/269  |


## 6.4 System/End-2-End Tests


End-to-end testing uses Maestro as its main tool for automation; it simulates or uses a real device with the app to issue UI commands (tap, input, scroll, assertion). These commands allow us to verify any full user flow through the app.

We also perform unit and component tests with Jest and the React Native Testing Library while using Maestro for our E2E testing coverage. There are E2E test flows that are created in yaml format under maestro/ and executed by using the Maestro CLI (for example, maestro test maestro/.yaml) or via the project's maestro:test script. Having the E2E tests in a separate location from the codebase allows us to easily read them as well as to quickly scale the tests for any future functionality.

**Testing individual features by interacting with the system**

E2E tests are designed to validate one feature per flow by driving the app like a real user: launch, sign-in (guest or Google when needed), navigate to the target screen, perform actions, and assert outcomes. We use stable UI identifiers (e.g. testID) so selectors stay reliable across runs. Each flow targets a single feature (e.g. campus toggle, next class from calendar, route planning) so failures are easy to trace and reports stay clear.

**Set of steps to test the full functionality of a feature**
For each feature we define a linear sequence of steps that covers the happy path and important variants:

Launch and reach the feature - Start the app, handle welcome/sign-in if required, and navigate to the screen or mode where the feature lives (e.g. map, Next Class, route mode).

Set up preconditions - Put the app in the right state (e.g. campus, calendar connected, or route panel open) using taps and optional inputs.

Execute the feature -  Perform the user actions that use the feature (e.g. tap “Find Next Class”, set start/destination, switch campus, open calendar picker).

Wait for system response - Use Maestro’s wait/visibility timeouts so async work (API calls, navigation, loading) completes before assertions.

Assert outcomes - Check that the correct UI appears (e.g. next-class card, route popup, calendar picker, or error/message) and that key elements are visible or not visible as expected.

Optional follow-up - For richer flows, add steps that change inputs or repeat actions (e.g. change destination, sign in from calendar) and assert that the feature behaves correctly (e.g. route recalculates, calendar connects).

