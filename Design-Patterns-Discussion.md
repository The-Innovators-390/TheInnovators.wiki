# Facade
## Definition
The Facade design pattern is a structural design pattern that encapsulates the logic of certain low-level functions from other components of the code. This implementation allows a lower coupling and more readability.

## Implementation
### GoogleAuthFacade
Before implementing the facade, the UI was calling the low-level functions from the hook file useGoogleAuth.ts which had a high coupling problem. Such as:
* configureGoogleSignIn()
* signInWithGoogle()
* signOutGoogle()
* isGoogleSignedIn()

Now, with the facade, the UI simply calls over the Facade through general calls like configure() or signin(). With this method, the code is more maintainable and more reusable with its lower coupling and clear separation of concerns.

### GoogleCalendarFacade
The calendar component had a lot of responsabilities such as :
* check if the user is signed in
* check if Google Calendar was connected
* request calendar access
* load the calendars with its events

These calls were moved and delegated to the facade that dealt with the appropriate logic instead of the UI layer. Methods such as the following allow the UI layer to focus on renders while the facade focuses on workflow:
* getConnectionState()
* connectCalendar()
* getCalendars()
* getEvents()
* loadScreenData()
* reloadEventsForCalendar()

# Factory
## Definition
The factory design pattern is a creational pattern that is used to abstract the creation of certain objects. This design pattern allows for better reusability, better maintainability and higher cohesion by separating the concerns of creation and usage of an object with the code.

## Implementation
In the last release, we presented the implementation of a Strategy for fetching the routes. In that implementation, we allowed the context, to create the instance of the strategy from the following types:
* DrivingStrategy
* WalkingStrategy
* BicyclingStrategy
* TransitStrategy

To handle which instance was to be used, we used a switch statement. However, after implementing the factory, we delegated the responsability of object creation to the factory through the following commands:
* RouteStrategyFactory.create("driving")
* RouteStrategyFactory.create("walking")
* RouteStrategyFactory.create("transit")
* RouteStrategyFactory.create("bicycling")

Now, the context, googleDirection.ts, doesn't need to concern itself with object instanciation and simply calls the RouteStrategyFactory which handles it, while the routeStrategy handles the behavior.
