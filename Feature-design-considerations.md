Subsection of https://github.com/OpenNMS/horizon-stream/wiki/Design-Principles

Feature files which are developed as part of project need to follow a clear separation of concerns. This separation allows to keep isolation of issues and also dependency tree. Main point for having such strict separation is reliability and stability of features and their validation. The more things are being installed, the harder it is to keep stability of deployment.

# Feature separation

Common feature layers:
1. Horizon base distro used to host other builds (ie. configure maven repositories, logging, directory structure).
2. Libraries - standalone set of ICMP, SNMP and other low level peripheries which can be installed alone.
3. Core - definitions of system APIs and services.
 * api - just interfaces, model and other interaction related contracts.
 * core - implementation of core service or services.
4. Subsystems - a subsystem is a complete feature which covers given functionality, for example a provisioning based on source X or Y.
 * api - definition of subsystem specific APIs which allow further extension development, this could be for example a `SNMPTrapListener`.
 * model - type definitions used to interact with API, could be seen as a 'dto' structures depending on the invocation context.
 * core - implementation of subsystem apis.
 * rest - service/interaction layer 
   * api - definition of specific extensions (ie. JAR-RS service interfaces)
   * core - mapping of model structures and apis to/from json and other formats, also implementation of web->subsystem api invocations.
 * grpc - service/interaction layer .. (follows above schematics)

With above design the dependency path should be straight
```
core api <----------------- core services ------------------> infrastructure services (ie. metrics)
    ^                                    
    | (model + api)
    |
 subsystem ----> library
  ^      ^
  |      |
ext.A   ext.B
```

