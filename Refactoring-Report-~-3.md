# 9. Refactoring Report

| Refactoring Type | Commit |
|------------------|------------------------|
| Replace Magic Number with Symbolic Constant |  https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/e4127d1f2a1c1fe0dacd603cee26d15e631a4257  |    
| Extract method | https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/7e54aff33cf8fb82e65480fb71f4d1731702c2c5 |
| Reuse existing data type | https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/c8c80b42a69755f7f4dd5cc0248ff0b9c65cc1a1 |
| Consolidate Conditional Expression | https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/09910aed47218362999caf924dadfeb971200552 |
| Consolidate Conditional Expression | https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/6f103b261d5c25e0fdf990617658bbe4a703f6cc |
| Extract variable | https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/175ff8b46d0c9bf678a9e71b3409dfdc16b153b7 |
| Extract method | https://github.com/The-Innovators-390/TheInnovators/pull/338/changes/8fe759b9d105bce3a536a82ceb89b1c478668863 |
| Replace Magic Literal | https://github.com/The-Innovators-390/TheInnovators/pull/340/changes/966d4ba6bbf2410af35617ae47ee472d77de0073 |
| Extract Method | https://github.com/The-Innovators-390/TheInnovators/pull/340/changes/966d4ba6bbf2410af35617ae47ee472d77de0073 |
| Extract Method | https://github.com/The-Innovators-390/TheInnovators/pull/340/changes/966d4ba6bbf2410af35617ae47ee472d77de0073 |
| Extract Method | https://github.com/The-Innovators-390/TheInnovators/pull/348/changes/4d4d901efc650b5d49577db1a85884552150142d |


## 9.5 SonarQube Fixes

Throughout the project, we used SonarQube to monitor code smells, code quality issues, and other maintainability concerns. It played an important role in helping us catch problems that could easily have gone unnoticed during development. 

To resolve these issues, we took different approaches depending on the context: when an issue was introduced by newly implemented code and time allowed, it was addressed directly in the corresponding PR, as reflected in several commits in the table below. However, because of time constraints and delivery deadlines, not every issue could be fixed immediately. For that reason, we also created dedicated PRs and open issues to track and resolve the remaining SonarQube findings, some examples of which can be seen through the following links. 

https://github.com/The-Innovators-390/TheInnovators/pull/378 

https://github.com/The-Innovators-390/TheInnovators/pull/344

https://github.com/The-Innovators-390/TheInnovators/pull/313

https://github.com/The-Innovators-390/TheInnovators/pull/307

https://github.com/The-Innovators-390/TheInnovators/pull/305


In other words, it was about finding a good balance as a team. Now that we have reached the final delivery of our application, we are proud to say that there are no remaining SonarQube issues and that all flagged code smells have been addressed. 

| Sonar Fix | Link | Level | 
|------------------|------------------------|------------------------|
| Removing unused imports | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/d58e7e8849dba0d59472c22a5697cbb22a0ee138 | Low | 
| Mark the props of the component as read-only (12) | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/8339fbbf58cb715e1a10a479325216f021d294f7 |  Low |
| Unexpected negated condition (2) | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/737b9b543fef1f62cff21b13f536dbbd305b7fdb |Low |
| Prefer `String#codePointAt()` over `String#charCodeAt()` (2) | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/a0e5edd47dab8edf8972123bbb5e422c9547b27f | Low |
|  'any' overrides all other types in this union type (2) | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/7ee5471b5bbb74319026de14dcd206dfb2cfd729 | Low |
| Prefer `String#replaceAll()` over `String#replace()` + regex (3) | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/a80e92330c34ff07035d159f24fcbd7608025f20 | Low |
| Remove unused import (1) | https://github.com/The-Innovators-390/TheInnovators/pull/344/changes/d335e1c3d33553f22387f912ed4e6cdb57d252d9 | Low |
| Fix 3 medium SonarQube issues in BuildingPopup.tsx (Extract nested components (2) and replace array index key in BuildingPopup.tsx (1)) | https://github.com/The-Innovators-390/TheInnovators/pull/348/changes/3b3cc561261a8ae8fdbb1282ec405ec5eadd9dae | Medium |
| Removing unused import of 'Platform' | https://github.com/The-Innovators-390/TheInnovators/pull/348/changes/e3c6555c1d81e81f818097ec5346bc278cf232d7 | Low |
| Reduce Complexity from 19 to 15 | https://github.com/The-Innovators-390/TheInnovators/pull/370/changes/d4951d64b45ddf13dc83dffa7ab85cc5a504766e | High |
| Remaining Low Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/378/changes/3d41401895959753278bd76dbf4b26d39bb39231 | Low |
| Remaining Medium Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/378/changes/77bb23796c1ef175314f59e8b5fee535463ac6c0 | Medium |
| Remaining High Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/378/changes/3ab77ff473082c089e8fb3af57e957f554cfda17 | High |
| Remaining Medium Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/378/changes/4df334c6c6591f5b8c23980871cb7abcdcdd8fa3 | Medium |
| Remaining Medium Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/378/changes/fd6b79a74fbc74b057114964be1ac30bf76958f6 | Medium |
| Remaining Medium Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/378/changes/e529203e24e8c748b1b076281e4a0e6f64dbb229 | Medium |
| Remaining High Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/370/changes/d4951d64b45ddf13dc83dffa7ab85cc5a504766e | High |
| Remaining Medium Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/392/changes/81e5979e4e3138c02ea10882ef078886ce8770b3 | Medium |
| Remaining Medium Code Smell | https://github.com/The-Innovators-390/TheInnovators/pull/392/changes/bb47639ef641f10d21882d5db98cee9bb4fc36bd | Medium |


### Final SonarQube Overview

<img width="1365" height="280" alt="image" src="https://github.com/user-attachments/assets/a8bd0d99-a1e4-4bfb-9ac3-9ba25acec658" />

**Issue Tracker:**

<img width="448" height="452" alt="image" src="https://github.com/user-attachments/assets/13e6fb22-8a8d-405e-8880-d469a131f7f6" />

<img width="449" height="442" alt="image" src="https://github.com/user-attachments/assets/4f527426-ccdd-474b-b13a-cd3328a41523" />

<img width="447" height="242" alt="image" src="https://github.com/user-attachments/assets/ad6bbdab-8174-4b80-838a-4cac70e639e5" />
