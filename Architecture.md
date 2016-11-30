Welcome to the travellingthiefproblem-ubbse2016 wiki! This project is an example for getting away with as much as possible with as little effort as possible.


# Scope of the document
***
This document contains the overview of the architecture of the [TravellingThiefProblem-ubbse2016](https://github.com/planbeee/travellingthiefproblem-ubbse2016) project. It is intended for developers and stakeholders seeking to understand the functionality of the project. It should provide sufficient information for an overview.


# Process topology
***
The following diagram lays out the process topology of the project:

![](https://github.com/planbeee/travellingthiefproblem-ubbse2016/blob/master/doc/TTP_processtopology.png?raw=true)


# Processes
***
The project consists of the following processes:

1. **Backend** - The Java code calculating the best route
2. **Google Maps API** - The Google Maps route calculation
3. **Web-based frontend** - A webpage where all the data is presented to a user


# Communication between processes
***
The processes communicate using the following protocols:

* The backend sends many data via java server
* The webpage is much smart at showing google maps


# Components
***
The following diagram presents the main components per process:

<img src="http://i.stack.imgur.com/LRFrf.png" width="500">


# Significant decisions
***
1. Use Java for the backend.
2. Use Google Maps API.
3. Use MySQL as database.
4. Use Git as version control system.
5. Host code open-source on gitHub.
6. Use waffle.io to organize team.