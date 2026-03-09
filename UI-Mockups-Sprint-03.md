UI Prototypes for Sprint 04 (done during Sprint 03)

The following annotated UI prototypes define how the Campus Guide App should behave for all Sprint 04 user stories. Each screen is linked to a specific user story, supported by personas, and includes design notes and accessibility considerations. These prototypes serve as the reference for implementation during Sprint 04.

**Those UI mockups are in preparation of Epic 03 implementation: Getting Directions to my Next Class**

_Note: We still have not met with our Product Owner at this moment, mockups will be updated according to feedback after our PO meeting._

For direct access to our mockups and a clearer view, here is our figma project template used for all mockups:

https://www.figma.com/design/R8qJQJ1it8g4d3NID8vi5f/Mockups-390?node-id=0-1&t=K4FAaSMcnLVcyqjD-1
***

### **User Story 14:** Calendar Connection & Error States

**Screen 10:**

**Personas:**
Uzair Baloch (First-Year Computer Science student), Rehman Dakait (First-Year International student), Eric Miller (Student with visual impairment), Yaline Jamali (Wheelchair user), Ashley Cornwall (Visitor), Ajay Sanyal (Lecturer), Hamza Ali Mazari (Color-blind), all have access to this screen by simply zooming in on the map view of the building

<img width="958" height="503" alt="image" src="https://github.com/user-attachments/assets/18431863-827d-4b34-8c46-afaf830b5278" />

### User Story 15: Calendar connected and calendar selection UI

**Screen 11:**

**Personas:**
 Uzair Baloch (First-Year Computer Science student), Rehman Dakait (First-Year International student), Eric Miller (Student with visual impairment), Yaline Jamali (Wheelchair user), Ashley Cornwall (Visitor), Ajay Sanyal (Lecturer), Hamza Ali Mazari (Color-blind), all have access to this screen by simply zooming in on the map view of the building

<img width="409" height="612" alt="image" src="https://github.com/user-attachments/assets/bf1240a8-f4a6-4dfa-97e0-458b27479f36" />


### User Story 16: Find Location of Classroom from Next (upcoming) Calendar Event

**Screen 12:**

**Personas:**
 Uzair Baloch (First-Year Computer Science student), Rehman Dakait (First-Year International student), Eric Miller (Student with visual impairment), Yaline Jamali (Wheelchair user), Ashley Cornwall (Visitor), Ajay Sanyal (Lecturer), Hamza Ali Mazari (Color-blind), all have access to this screen by simply zooming in on the map view of the building

<img width="529" height="470" alt="image" src="https://github.com/user-attachments/assets/82174e08-6a99-40a8-b1b8-48f36baeb917" />


### User Story 17: Generate Directions to Next Class

**Screen 13:**

**Personas:**
 Uzair Baloch (First-Year Computer Science student), Rehman Dakait (First-Year International student), Eric Miller (Student with visual impairment), Yaline Jamali (Wheelchair user), Ashley Cornwall (Visitor), Ajay Sanyal (Lecturer), Hamza Ali Mazari (Color-blind), all have access to this screen by simply zooming in on the map view of the building

<img width="419" height="443" alt="image" src="https://github.com/user-attachments/assets/94ded750-d713-4112-b6f4-6d171db7f70a" />

**Complex Design Choice**

One way we exceeded our expectations was during Sprint 3. We designed 2 different mockups for the Calendar UI and we were initially supposed to opt for the second option (as shown on the right below) but we went ahead with the first option on the right. Even though it was more technically challenging, it brought complexity and uniqueness to our product. 

<img width="507" height="496" alt="image" src="https://github.com/user-attachments/assets/fcb140b3-4b19-4110-b9d0-daef2fb7bf6a" />

**Product Owner Feedback**

The Product Owner (PO) was involved in the process of designing an application that meets stakeholder needs, and we have incorporated his feedback since the first sprint. His feedback focused mainly on accessibility needs and navigation clarity. To address both in this release, we decided to incorporate an accessibility activation mode that changes the colour of the directions box to blue. This clearly indicates to the user that they are now using the app in accessibility mode and that the application will render responses according to their accessibility needs. This feature can be viewed on Screen 16 below.
To ensure that navigation is seamless and easy to understand, we were strategic with our design choices. For example, for indoor navigation between campuses, we included a green UI button that allows the user to confirm that they have exited the building before the application renders the outdoor directions to the other campus. This supports seamless navigation since the user does not need to reload the application or search for the outdoor directions themselves. This design choice can be viewed on Screen 19.
To ensure clarity, we refined the colour palettes of the calendar page, indoor maps, and indoor UI buttons. We opted for blue and green to differentiate between going to the next class and selecting a calendar, as shown on Screen 11. We also added a burgundy “Indoor Maps” UI button on the building pop-up page on the campus map to support different ways of accessing indoor directions. For indoor maps, we chose a neutral colour palette to contrast well with the building banners and ensure visual comfort, as shown on Screen 17. To maintain clear and intuitive navigation, we also included green UI buttons such as the “Go” button and the “Confirm you have exited the building” button.
With every iteration, we improve our mockups by incorporating feedback from the PO and the team. We collaborate and seek approval within the team before moving on to the next design iteration to ensure that every member agrees with the design direction. Below is an example of the iterative improvements made to the accessibility feature

<img width="1285" height="520" alt="image" src="https://github.com/user-attachments/assets/f9a17c16-274c-4f87-9c67-2b931e4f80cd" />


