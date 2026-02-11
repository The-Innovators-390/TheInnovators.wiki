The following UI mockups were created in preparation for Sprint 3, during which we will focus on implementing the outdoor directions feature. These mockups help visualize the user flow, define key interactions, and align the team on the design before moving into development.

Full Annotated UI Mockups are available through this link: https://docs.google.com/document/d/1UTlfb8wUdsmbIGqfrPqSYxH1eC-Z03SAmmQkx8ZFs3g/edit?usp=sharing 

**US-7: Choosing a Starting and Destination Point**

This UI mockup illustrates the outdoor directions interface, where users can select their starting point and destination using search fields or by choosing buildings directly from the map. A swap button allows users to quickly reverse the start and destination locations. The interface also includes an account icon for authentication access and maintains a map-centered layout to keep navigation as the primary focus.

<img width="982" height="648" alt="image" src="https://github.com/user-attachments/assets/e7aa3aef-da7c-4d24-b545-3eff69b18926" />

_Figure 01 – Interface showing start and destination selection, quick swap functionality, and map-based interaction designed for implementing outdoor directions in Sprint 3._

**US-8: Using Current Location as Starting Point**

This mockup demonstrates the location permission flow for outdoor directions. When location access has not been previously granted, the application prompts the user for permission. Once permission is approved, the user’s current location is automatically populated as the starting point, simplifying the route selection process.

<img width="639" height="606" alt="image" src="https://github.com/user-attachments/assets/52f56f8d-92ce-41fb-a52c-012789005a6a" />

_Figure 2 – User prompt for location access and automatic assignment of the user’s current location as the starting point after permission is granted._

**US-11: Display Directions**

**US-13: Support Multiple Transportation Ways**

This mockup shows the route generation and transportation selection flow. After the user selects a starting point and destination, the system retrieves the optimal route using the routing API and displays it on the map as a visual path. The application defaults to walking as the transportation mode, while allowing users to switch to alternative transportation options. A route summary is also displayed, providing estimated travel time, distance, and key street information.

<img width="634" height="455" alt="image" src="https://github.com/user-attachments/assets/638dc438-2d59-410a-a887-de65f5663024" />

_Figure 3 – Visualization of the optimal route, transportation mode selection, and route summary including estimated time and distance._

**US-9: Integrate Concordia Shuttle Schedule**

**US-12: Support Directions from Loyola to SGW and vice versa**

This mockup illustrates the shuttle bus integration within the outdoor directions feature. When a route between the SGW and Loyola campuses is selected, the application displays available shuttle options, including estimated travel time, departure windows, and bus frequency. Shuttle routes are shown only when they are relevant to the selected path and when both the origin and destination belong to Concordia campuses. If shuttle data is unavailable or not applicable, the option is hidden or marked as unavailable to avoid user confusion. Once a shuttle route is selected, users can proceed to active navigation.

<img width="641" height="405" alt="image" src="https://github.com/user-attachments/assets/6178f09a-b733-4098-b831-218959355d0c" />

Figure 4 – Display of shuttle-based routes between campuses, including schedule details, availability handling, and transition to active navigation.

**US-10: Display Shortest Route on the Map using Google API**

This mockup represents the active navigation experience. The selected route is displayed using a high-contrast path, with the user’s current location clearly indicated on the map. The interface automatically adjusts the zoom level to ensure upcoming turns remain visible, while the next navigation step is shown at the top of the screen without obstructing the map. A trip summary displaying estimated arrival time, total duration, and distance is presented at the bottom, along with an option to exit navigation at any time.

<img width="629" height="469" alt="image" src="https://github.com/user-attachments/assets/a3dac8dc-6603-4577-adf6-b34fc6c22c36" />

Figure 5 – Real-time navigation view showing the highlighted route, upcoming turn instructions, trip summary, and exit navigation option.
