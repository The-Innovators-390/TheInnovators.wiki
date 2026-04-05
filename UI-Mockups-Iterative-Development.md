# Iterative Development

### 
Over the past four months, we developed a mobile application that supports both indoor and outdoor navigation on Android and iOS devices. We began by creating user personas that reflect real campus users and consistently used them to guide our design decisions, ensuring the interface meets their needs.

Throughout development, our goal was to deliver a platform that is simple, intuitive, and innovative. Key achievements include a seamless integration of indoor and outdoor navigation, along with a clean and user-friendly layout. We also introduced a distinctive accessibility mode, where the navigation bar and steps turn blue to clearly differentiate it from standard navigation.

To enhance engagement, we incorporated gamified icons for indoor points of interest and used distinct color palettes for each campus while staying aligned with Concordia University’s branding (burgundy and gold). Collaboration was central to our process, every UI decision was made collectively, ensuring team alignment before implementation. Most importantly, we continuously integrated PO feedback throughout each sprint, allowing us to iteratively refine the application and ensure it met expectations.


## Home Screen
### 
We progressively improved the home screen across the 6 sprints based on PO feedback.

In Sprint 1, the UI was simple: building pins, a blue dot for the user’s location, and a basic search bar. After feedback, we replaced cluttered pins with clean circular building labels that blend with the map, showing a pin only when a building is selected.

In Sprint 2–3, we enhanced usability by adding a larger campus switch panel, a clearer navigation bar, and a blue highlight around the user icon to make it easier to locate. We also introduced a “center on user” button for quick repositioning on the map.

To address accessibility, we added a user icon that opens accessibility options. In later sprints (4–5), we introduced key features like the calendar button and a clear directions button after entering locations. We also improved accessibility further by adding a dedicated icon and a visual indicator (blue navigation bar) when accessibility mode is enabled.

Overall, each sprint made the interface cleaner, more intuitive, and more accessible.

<img width="1000" height="400" alt="itd1" src="https://github.com/user-attachments/assets/81ff7fc0-2959-4195-b1d3-05f327924bc6" />

## Calendar Class Schedule

One of the most challenging UI components we implemented was the calendar, which displays the class schedule, highlights the next class, and integrates a directions button to guide users to it. This was particularly difficult due to time constraints and the need to balance usability with functionality.

We initially designed two prototypes: a simpler version that was easier to implement, and a more complex one that better matched the sophistication of our application. While the simple design was functional, it lacked the level of innovation and depth we were aiming for. As a result, we chose to implement the more advanced version.

The final design mirrors familiar calendar interfaces used in other applications, making it intuitive for users while still supporting our advanced features. This decision ultimately improved the overall user experience by making navigation to the next class seamless and more engaging.


<img width="400" height="400" alt="itd2" src="https://github.com/user-attachments/assets/03b227e8-2c4e-4fe8-8b8b-38ebe4ef8a66" />


## Indoor Directions
### 
The indoor directions UI received the most feedback, especially for navigating from one room to another across buildings. In the initial design, the flow was not intuitive or detailed enough. For example, we simply instructed the user to “exit the building” without explaining how, and then asked them to confirm they were outside before showing outdoor navigation. This lack of guidance made the experience unclear and difficult to follow.

Based on the PO’s feedback, we significantly improved this in Sprint 6 by introducing a step-by-step, “live directions” experience. Each action is now clearly guided: users are first directed to the nearest elevator, then shown the destination floor, followed by explicit steps to exit the building. A “Next” button allows users to progress through each step in a structured way.

We also applied the same improvements when reaching the destination building. Users are prompted to confirm arrival before indoor navigation begins, ensuring a smooth transition. Each step is now displayed on its own screen with a clear route highlighted by a blue line, making directions much easier to follow. Overall, these changes made the navigation flow more intuitive, detailed, and user-friendly.

### Initial design Sprint 5
<img width="1000" height="400" alt="itd3" src="https://github.com/user-attachments/assets/983a71a1-d15a-456f-b47a-8c8452a8c1e4" />

### Final design after feedback 
<img width="1000" height="400" alt="itd4" src="https://github.com/user-attachments/assets/4bc70937-6c5e-4563-914d-52121aa69c34" />
<img width="900" height="400" alt="itd5" src="https://github.com/user-attachments/assets/de1a5412-9ac9-41ac-8bb6-b9a983f9d46a" />


## How we catered to our personas
The design of the user interface was largely informed by the various categories of users identified during the personas' creation process. One primary emphasis was placed on helping first-year students and users unfamiliar with the campuses of Concordia. Such users required assistance in locating classroom spaces, understanding building abbreviations, and moving from one building to another without getting lost. For their assistance, the UI incorporated searchability of building names, labeled icons, detailed information about buildings, locating their position, and routes to classrooms.

In addition, the interface had to cater to visitors and people that might not know any technical terms used in campus navigation. To ease this burden, the UI had building names instead of building codes, building images, addresses, and descriptions. Navigation was done through the use of visual cues, labels, and directions rather than lengthy texts.

The last group comprised users who should travel between the campuses and get to classes within certain time limits. This is why calendar integration, reminder before classes, shuttle information, as well as fast route generation from SGW campus to Loyola campus and vice versa were added.

Accessibility played an important role while designing the UI of the application. It was ensured that the application did not depend only on colors to convey information. Elements, labels, icons, and high contrast text were used so that the visually impaired users can navigate through the application easily. Furthermore, access information such as elevators, ramps, and other information regarding wheelchair-friendly locations was also incorporated.

## How we catered to our users after usability testing

The usability test helped improve the interface as well. It turned out that users usually got confused while trying to receive directions to the next class due to the fact that they would click on the back button instead of clicking on the small blue directions icon. Therefore, the interface was improved by providing a clearer action called "Get Directions".

The other problem occurred when the user had been working with the directions feature and then tried to perform the search. The majority of participants became confused since the directions feature occupied space and it did not provide any ways of hiding it so that the search could be performed easily. Even though users managed to find the building, the amount of time spent on moving from one action to another became significantly higher. As a result, the recommendation was made in order to introduce an option of dismissing the directions feature.

Overall, the UI evolved based on both the personas and the usability testing results. The main goal was to make the application easier to understand, faster to use, and more accessible for a wide range of users.