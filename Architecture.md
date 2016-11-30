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

1. **Backend** - The Java server calculating the best route.
2. **Google Maps API** - The Google Maps route calculation.
3. **Web-based frontend** - a web client displaying information from the server.


# Communication between processes
***
The processes communicate using the following protocols:

* The database is directly managed by Java's mysqlconnector library.
* The web-client communicate with java server using HTTP protocol.


# Components
***
The following diagram presents the main components per process:

![](https://github.com/planbeee/travellingthiefproblem-ubbse2016/blob/master/doc/TTP_Components.png)

The components' descriptions:

1. Database

    * We store the citys,items and the best route.

2. Server
    * Java service - The java service receives the parameters from client or reads from database and sends the best route to client in JSON format using HTTP protocol.

3. Web-client
    * View - the static HTML/CSS webpage using Google Maps API served by the Java Service;
    * ViewModel - observable JavaScript representation of the model classes in the server;
    * Controller - performs calls to Java Service to manage ViewModel and View.

# Significant decisions
***
1. Use Java for the backend.
2. Use Google Maps API.
3. Use MySQL as database.
4. Use Git as version control system.
5. Host code open-source on gitHub.
6. Use waffle.io to organize team.