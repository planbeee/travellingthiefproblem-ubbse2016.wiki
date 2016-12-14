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
    * Algoritmus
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


# Sequence diagram
***