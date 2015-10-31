Here are the classes that compose the entire existence of IC Drilldown.

* Drilldown_Detail
* Drilldown_Page
* Drilldown_Trend_Graph
* Summary_Page
* Summary_Tile
* (planned) Data_Management
* (planned) Scorecard

Each class is a virtual blueprint of a high-level object in the dashboard. These blueprints contain the operational behavior (methods) and properties. It's the DNA.

You can create independent instances of each class as many times as you want. Class is to Type as Object is to Variable. Variant and String are actually built-in class types because they have special behavior compared to a normal type like Byte or Integer.

Multiple instances of a class within the same scope can be store in a collection. This is how we differentiate between them using a key or index. If I have multiple instances of Drilldown_Page I either need to give them different names when declaring, or add them to the collection with a key.

Why do we need classes? Many reasons. 
* Once you learn it, it's very nice
* Teamwork and version control, and code management
* Separation of ideas and organization
* Deterministic program behavior
* Single responsibility principle
* Each instance gets its own scope for the large amount of needed variables
* Encapsulation
* Easier to debug and test

Let's discuss encapsulation, which is parent/child scope structure of classes. As the designer, we can choose to have an instance of a class belong to another instance and control its behavior. For example, I can choose to make a Summary_Tile behave differently if attached to a Summary_Page than if it were attached to a Drilldown_Page, as long as I have included both behaviors within the Summary_Tile class. A specific example is I have disabled the click-through overlay which generates a Drilldown_Page, if it had been created for a Drilldown_Page.

| Parent | Children
--------------------
| Summary_Page | Summary_Tiles Collection of Summary_Tile
| Drilldown_Page | Summary_Tile, Drilldown_Trend_Graph, Drilldown_Detail
| (planned) Scorecard | ?
| (planned) Data_Manager | Data_Connections Collection of Data_Connection






