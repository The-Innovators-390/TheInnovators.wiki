# **Architecture Model**

***
## **4.1 Overview of the Architecture**

The Concordia Campus Guide App follows a Layered Client–Server Architecture combined with a Service-Oriented and MVC-inspired design.

The system is composed of three main layers:
1. Presentation Layer (Mobile Client)
2. Application & Service Layer
3. Data & External Services Layer

The React Native mobile app acts as the client, handling all user interaction, map display, and route visualization. It communicates with backend services and external APIs to retrieve navigation data, campus information, and user location. The backend logic is distributed across Firebase services (for authentication and database) and some external APIs (Google Maps, Concordia Shuttle, Concordia Open Data, Device Location).

This architecture was chosen because:
- It separates concerns between UI, business logic, and data sources
- It supports real-time data access (Firebase & live location)
- It is ideal for mobile applications that depend on several APIs

## **4.2 Domain Model**

The domain model represents the real-world objects that exist in the Concordia campus and are required for navigation.

At the core of the domain:

### Main Entities

**1. Campus** – Represents SGW or Loyola

**2. Building** – Belongs to a campus and contains rooms and POIs

**3. PointOfInterest (POI)** – Represents any navigable or important place
      
        POIs are divided into:
      - Indoor POIs (rooms, washrooms, elevators, stairs, water fountains)
      - Outdoor POIs (restaurants, cafés, etc.)

This separation supports both indoor and outdoor navigation.

### Design Patterns Used
**1. Controller Pattern**

The Terminal class acts as the system controller. It receives user requests (e.g., find POI, select campus, get route) and delegates work to catalogs.

**2. Creator & Information Expert**

- CampusCatalog
- BuildingCatalog
- PointOfInterestCatalog

These classes create objects, store them, and provide search & retrieval functions. They are responsible for managing their respective domain objects, keeping logic well-organized.

<img width="2230" height="1911" alt="image" src="https://github.com/user-attachments/assets/48f5ea85-13c2-46c3-89df-508931bb8ce0" />

For better view of the domain model, click of the following link:
https://drive.google.com/file/d/1kCZoioClLw4XaW3d9Z9xuIDeYDVkVHu-/view?usp=sharing

_Figure 4.2 – Domain Model of the Concordia Campus Guide App_

This diagram represents the core domain entities used for campus navigation, including campuses, buildings, and points of interest (POIs). It also shows how indoor and outdoor POIs are structured and how catalog classes manage these entities using controller, factory, and information expert design patterns.

## 4.3 Component Diagram:
The component model shows how the software pieces interact.

**1. Mobile Client (React Native App)**

The Mobile Client is the main application students use.

It:
* Displays maps, routes, and POIs
* Handles user input
* Shows navigation results and errors
* Coordinates which services to call

Inside the app:
* App Logic manages workflows
* API Client communicates with external APIs
* Device Integration accesses location and sensors

**2. Firebase Platform**

* Firebase Authentication handles user login and permissions
* Firebase Firestore stores user data and app data

**3. External Services**

The app communicates with multiple external systems to retrieve different data
* Google Maps API - Outdoor routes and POI search
* Google Calendar - Class schedule

**4. Internal Dataset**

The system also uses internal campus data:
* Concordia Shuttle Schedule – Shuttle routes and ETA
* Indoor Floor Plans – Indoor maps and paths

<img width="870" height="557" alt="SOEN390-ComponentDiagramV4 " src="https://github.com/user-attachments/assets/baab232b-a464-4136-abad-9c8f08663172" />


_Figure 4.3 – Component Model of the Concordia Campus Guide App_

This diagram shows the high-level software components of the system and how they interact. It shows how the mobile app connects to Firebase, external APIs, internal datasets, and device services to provide indoor/outdoor navigation, shuttle integration, and class-based routing.

## 4.4 Class Diagram:

This class diagram describes the internal structure of the Concordia Campus Guide App and shows how core domain objects, catalogs, and navigation logic interact. The design follows strong object-oriented principles, especially abstraction, low coupling, and high cohesion.

**4.4.1 Structure**

The system is organized into three main layers:

Controller Layer
- Terminal
- Navigation

These classes act as entry points for user actions (loading campuses, starting navigation, etc.). They do not directly manipulate domain objects — instead, they delegate requests to catalog services.

These classes act as information experts. They store, create, and retrieve domain objects and provide search and filtering functionality. This layer isolates the controllers from the internal structure of the data model.

**Domain Layer**

The domain layer represents real-world campus elements:
- Building
- Room
- PointOfInterest

  PointOfInterest is an abstract concept that represents any navigable or relevant location. It is specialized into:
    - Indoor POIs (Washroom, Elevator, Stairs, WaterFountain)
    - Outdoor POIs (CoffeeShop, Restaurant)

**4.4.2 Use of Abstraction**

A key design principle in this system is that controllers and services depend on abstractions rather than concrete classes.

**Abstract Base Class**
PointOfInterest is the abstract superclass for all navigable locations.

This allows:
- Indoor and outdoor POIs to be treated uniformly
- Navigation, filtering, and display logic to work with any POI type
- New POI types (e.g., StudyRoom, Printer, Clinic) to be added without changing existing code

All navigation, filtering, and catalog logic uses PointOfInterest instead of concrete subclasses, reducing coupling.

**4.4.3 Factory and Low Coupling**

The PointOfInterestCatalog acts as a factory, creating POI objects without exposing their concrete types to the rest of the system.

All controllers interact with data through catalogs rather than directly with domain objects. 
This:
- Reduces coupling
- Improves testability
- Makes the system easier to extend

**4.4.4 Sub-Diagrams by Package**

The class diagram can be logically divided into:
- Navigation & Control: Terminal, Navigation
- Campus Structure: Campus, Building, Room
- Points of Interest: PointOfInterest, Indoor, Outdoor and their subclasses

<img width="4096" height="2159" alt="image" src="https://github.com/user-attachments/assets/312da1c3-43bb-4c1a-8374-72a010fb46ee" />

For better view, click the following URL:
https://drive.google.com/file/d/1ykHOXyg2Br5RWRnuoruoklaou_fiTYiG/view?usp=drive_link

_Figure 4.4 – Class Diagram of the Concordia Campus Guide App_

This diagram shows the internal class structure of the system, including controllers, catalog services, and domain objects such as campuses, buildings, rooms, and points of interest. It highlights the use of abstraction, factories, and catalogs to support indoor and outdoor navigation while keeping the system modular and easy to extend.

## 4.6 External Libraries

**1. React & React Native**

Purpose:
Used for developing the user interface of both the web and mobile versions of the application.

Advantages:
- Large and active developer community, providing extensive documentation and third-party support.
- Component-based architecture that promotes modular, reusable, and maintainable UI code.
- React Native enables code sharing between web and mobile platforms, reducing development time and ensuring consistency across platforms.

Limitations:
- Requires familiarity with JavaScript and JSX, which may introduce a learning curve for some team members.
- Performance may be lower than fully native solutions for highly complex animations or graphics-intensive features.

Decision:
React and React Native were selected for flexibility and ability to support a unified codebase across both web and mobile platforms, making them ideal for a cross-platform campus guide application.

**2. Google Maps API**

Purpose:
Provides outdoor navigation, mapping, and location-based services within the application.

Advantages:
- Access to a large and accurate database of Points of Interest (POIs).
- Real-time traffic information and optimized route calculations.
- Seamless integration with other Google services, such as Google Calendar and Places.

Limitations:
- Limited support for detailed indoor navigation.
- Requires careful management of API usage to control operational costs.

Decision:
The Google Maps API was chosen for outdoor navigation for reliability, comprehensive feature set, and industry-standard mapping and routing capabilities.

**3. Firebase**

Purpose:
Used as the backend platform to manage user authentication, real-time data storage, and cloud-based services for the application.

Advantages:
- Provides built-in authentication services (email, password, and third-party providers), making user management secure and easy to implement.
- Real-time and cloud-hosted databases (Firestore / Realtime Database) allow data to be synchronized instantly across all users and devices.
- Scalable cloud infrastructure that grows with the application without requiring server maintenance.
- Seamless integration with React and React Native environments.

Limitations:
- Complex data structures and large-scale usage can lead to increased costs if not carefully managed.
- Limited support for advanced relational data models compared to traditional SQL databases.

Decision:
Firebase was selected because it provides a fast, secure, and scalable backend solution that simplifies authentication, real-time data handling, and cloud hosting, allowing the team to focus more on application features rather than server infrastructure.


