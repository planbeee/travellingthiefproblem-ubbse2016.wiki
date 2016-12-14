Welcome to the architecture page of the [Travelling Thief Problem] (https://github.com/planbeee/travellingthiefproblem-ubbse2016) project. This project  is a combination of two well-known optimization problems ([TSP] (https://en.wikipedia.org/wiki/Travelling_salesman_problem) and [KP] (https://en.wikipedia.org/wiki/Knapsack_problem)).


# Scope of the document
***
This document contains the overview of the architecture of the [Travelling Thief Problem](https://github.com/planbeee/travellingthiefproblem-ubbse2016) project. It is intended for developers and stakeholders seeking to understand the functionality of the project. It should provide sufficient information for an overview.


# Design patterns
***
1. **DAO** - Used for the Java server
2. **Strategy** - Used for the Web-based frontend
3. **Singleton** - Used for the code calculating the route


# Class-level structure
***
1. **Java service**
    * Algorithm
    * GreedyKnapsack
    * ReadProblem
    * TravelingSalesman

2. **Controller**
    * InternalFeatureController
    * IFeatureService
    * FeatureService
    * IFeatureDao
    * FeatureDaoJdbc
    * InternalDataTransfer
    * IAlgorithmService
    * AlgorithService
    * IAlgorithmDao
    * AlgorithmJdbc

3. **View**
    * Map
    * Marker

# Sequence diagram
***
**Route Selection** - _user story nr. 12_
* The user puts markers on the map by clicking. The markers contain information about "items" that can be stolen from these locations. The Google Maps API calculates the shortest distance between every marker. This information is sent to the controller which formats the information and sends it to the Java service. Here the best route is calculated in order to gather the most expensive "items" and walk the shortest distance. The route is sent back to the controller, which once again formats the data and sends it to the web-based frontend where the optimal route is displayed.