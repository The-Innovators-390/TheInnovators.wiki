**Indoor Navigation External Libraries Research**
**Overview**

Indoor navigation is significantly more complex than outdoor navigation because GPS signals are unreliable inside buildings. After researching available technologies, it became clear that real-time indoor positioning (like Google Maps outdoors) is outside the scope of our project.

Real-time indoor positioning systems typically require specialized hardware such as:

Bluetooth beacons

WiFi fingerprinting infrastructure

Dedicated indoor positioning sensors

Since we do not have access to this hardware, our solution will use static indoor navigation instead.

This means the user will manually select their starting point and destination, and the system will compute the best path between them.

To achieve this, the building will be modeled as a graph structure:

Nodes: important navigation points such as:

* room entrances (doors)

* hallway intersections

* elevators

* staircases

Edges: walkable connections between nodes

Edge weights: distance or estimated walking time

Once the graph is built, we can use a shortest path algorithm (such as Dijkstra’s algorithm) to calculate the optimal route between two points.

Several external tools and approaches were evaluated to determine the best way to implement this.

***
**Option 1: Mapbox Indoor Mapping**
**Overview**

Mapbox provides a powerful mapping platform that supports custom indoor maps and multi-floor visualization. Indoor spaces can be modeled using GeoJSON data, where each room or space is represented as a polygon.

Mapbox can render indoor environments using fill-extrusion layers, allowing buildings and rooms to be displayed in 3D.

Pros

* Highly scalable mapping platform

* Supports multi-floor indoor maps

* Strong rendering and visualization capabilities

* Works with both Android and iOS

* Allows customization using GeoJSON

Cons

* Indoor maps must be manually structured using GeoJSON polygons, which requires significant setup

* Does not provide built-in indoor turn-by-turn navigation

* Third-party navigation tools for indoor routing are typically paid

* More complex than necessary for the scope of our project

***
**Option 2: Custom Indoor Navigation Using Floor Plans**
**Overview**

Since we already have access to Concordia floor plans, we can build a custom indoor navigation system using React Native libraries.

The floor plan would be displayed as a scalable image or SVG, and users would be able to zoom and pan around the map.

Navigation would then be implemented by creating a graph representation of the building, where nodes represent doors, hallway intersections, elevators, and stairs.

A shortest-path algorithm such as Dijkstra’s algorithm could then calculate the best route between the selected start and destination.

Technologies that could be used

react-native-svg to render floor plans

react-native-gesture-handler for the zoom and pan controls

Custom graph algorithms for pathfinding

Pros

* Full control over implementation

* Works directly with existing floor plans

* No licensing or API costs

* Flexible and customizable for our specific campus layout

Cons

* Requires implementing navigation logic ourselves

* Pathfinding system must be developed manually

* Potentially more development effort

***
**Option 3: HERE Platform**
**Overview**

HERE Technologies provides a location services platform that supports mapping, routing, navigation, and indoor mapping.

It is commonly used in enterprise environments, such as airports, shopping malls, and large campuses.

The HERE platform offers SDKs for Android and iOS and allows developers to upload indoor maps and points of interest.

Pros

* Professional navigation platform

* Supports indoor mapping

* SDK available for mobile applications

* Free tier available for development

Cons

Real-time indoor positioning still requires hardware such as:

* Bluetooth beacons

* WiFi fingerprinting

* specialized sensors

* Integration complexity may be high

* Potential future costs depending on usage

***
**Final Decision**

After evaluating the available options, implementing a fully featured indoor navigation system with real-time positioning is outside the scope of our project due to hardware limitations.

Because of this, we will most likely implement static indoor navigation, where the user manually selects their starting location and destination.

For the actual indoor map visualization, we may use a floor editor tool shared by a team member. This option is attractive because:

* It is simpler to implement

* It is free

* It allows us to quickly display indoor floor layouts

* It reduces development complexity compared to building a full custom mapping system

Therefore, our current direction is to use the floor editor solution combined with a simple graph-based navigation system to calculate paths between rooms and points of interest.