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

<img width="864" height="779" alt="image" src="https://github.com/user-attachments/assets/0d55b1df-b901-45a0-b70a-b532fe5f6e3e" />

_Figure 4.2 – Domain Model of the Concordia Campus Guide App_

This diagram represents the core domain entities used for campus navigation, including campuses, buildings, and points of interest (POIs). It also shows how indoor and outdoor POIs are structured and how catalog classes manage these entities using controller, factory, and information expert design patterns.

## 4.3 Component Diagram:
The component model shows how the software pieces interact.

**1. Mobile Client**

The React Native App:
* Displays maps and routes
* Handles user input
* Shows navigation results and errors
* Sends requests to backend and external services

**2. Firebase Platform**

* Firebase Authentication handles user login and permissions
* Firebase Firestore stores user data and app data

**3. External Services**

The app communicates with multiple external systems to retrieve different data
* Concordia Shuttle API - Shuttle routes
* Google Maps API - Outdoor routes and POI search
* Google Calendar - Class schedule


<img width="966" height="779" alt="image" src="https://github.com/user-attachments/assets/6576416f-3002-4d03-abdb-09628ff49922" />

_Figure 4.3 – Component Model of the Concordia Campus Guide App_

This diagram shows the high-level software components of the system and how they interact. The React Native mobile client communicates with Firebase services for authentication and data storage, as well as with external APIs such as Google Maps, Concordia Open Data, Shuttle services, and device location services to provide indoor and outdoor navigation, POI search, and real-time routing.

## 4.4 Class Diagram:


## 4.5 Design Patterns


## 4.6 External Libraries

