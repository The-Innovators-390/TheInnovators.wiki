# Strategy Pattern - Different Routes for directions

When fetching the routes for the directions we use 4 modes: driving, walking, transit and bycicling. In this case where the behavior is similar but slightly different in terms of behavior, the design pattern of Strategy can be applied where the Strategy, based on the type of object it is, will modify the behavior accordingly.

## Definition

The strategy design pattern is a behavioral pattern used when we have a family of algorithm (similar but not exactly the same). In this pattern, 3 components are necessary to implement it:

1. The Context : 
> This component is the one that discriminates and dictates/switches between the strategies. This component can be implemented as an interface then implemented as a Concrete Context.

2. The Strategy : 
> This component is an interface allowing the polymorphism of multiple types of strategies to increase the flexibility, scalability, and reusability of the code. This interface forces the concrete classes that implements it to overload the abstract algorithm that all strategies share but implement at their own desire.

3. The concrete strategies : 
> these concrete classes implement and execute their own version of the algorithm implemented from the strategy interface when called by the context.

## Implementation

In the case of our project, we have the routes that categorized by 4 modes: driving, walking, transit, and bycicling. These 4 modes have different ways of implementing certain methods (i.e. fetching the routes, UI rendering, etc).

By creating a RouteStrategy interface, we can abstract the calling of those methods ; instead of having hardcoded difference in the algorithms depending on the code, we can simply abstract the call and encapsulate the logic behind every algorithm through the Strategy which will appropriately implement the correct algorithm through polymorphism.

First, we delegate the context responsability to the main component that renders the routes which is the NavigationComponent. The new context will now have a private attribute RouteStrategy and will instantiate it to each mode throughout the process of display the routes.

Second, we create a RouteStrategy interface that will have 2 methods : fetchRoutes, and getBadges.

Finally, we create our concrete Strategies (DrivingStrategy, WalkingStrategy, TransitStrategy, ByciclingStrategy) with their own implementation of those 2 methods.

### Domain Model

<img width="1570" height="694" alt="image" src="https://github.com/user-attachments/assets/ccae9fce-8971-46bf-8806-4d6c435ff38e" />

**REF :**
https://drive.google.com/file/d/13ldVh15klQ0o2qXfzrBj708b_lj1_eOZ/view?usp=drive_link

**Full diagram :**
https://drive.google.com/file/d/1qVpeSsU01K26NzXFA9kYJj-Aatrgph_c/view?usp=drive_link

### Class Diagram

<img width="2202" height="765" alt="image" src="https://github.com/user-attachments/assets/52686844-1a4d-4eb3-91e1-d00ba2268a03" />

**REF :**
https://drive.google.com/file/d/1uJkKJBtS1IEZFL_3Ncf7AGrEp4FolLNf/view?usp=drive_link

**Full diagram :**
https://drive.google.com/file/d/1dH3j3xZ_7VLOZ9WQkC6A9KAPblXRiGPD/view?usp=drive_link

### Additionnal Notes

This pattern could also be implemented when coding the indoor navigation feature. Indoor and Outdoor navigations are very similar where they both have the same methods (fetchRoutes, render UI) but, because they are not exactly identical where indoor might not use the same API as Outdoors, then the same Design Pattern can also be implemented as well.