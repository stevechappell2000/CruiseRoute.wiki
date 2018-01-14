## CruiseRoute PlugIn

The CruiseRoute plugin is used to manage multiple Cruise instances with different sets of plugins. CruiseRoute acts as a round-robin proxy for like instances. The CruiseRoute service provides complete service lifecycle management, service registry, and load balancing for Cruise Service Engine instances.

For example;
Assume we have 5 plugins A,B,C,D,E (these correspond to plugins like CruiseDatabase, CruiseS3, CruiseKafka, etc.). A Cruise Service Engine can have 0-n number of plugins associated with an instance. The CruiseRouter is used to route workloads to the appropriate CSE or CSEs. 

Assume you have CSEs with the following Plugins;

<UL>
<LI> A
<LI> Collection <UL> <li> A,B<LI> A,B</UL>
<LI> Collection <UL> <LI>A,C,E <LI> A,C,E </UL>
<LI> B
<LI> C
<LI> A,B,C,D,E
</UL>

Above we have 8 CSEs running, each with some subset of Plugins. The first server is only running Plugin A, the next two are both running the same plugins so they are put into a collection (which will be round-robined). No special actions are required to create a collection they are created automatically if more than one CSE use the same plugin set.

If you issue a request with 3 service actions all for plugin A, then the first CSE instance will be invoked and the results returned. 

If you then issued a request with following 3 services call A,A,E the following occurs;
<UL>
<LI> is there CSE that supports A & E? If so use it. (in this case there is NOT)
<LI> Find the first CSE that supports at least A & E.
<LI> If the qualifying CSE is a collection, select the next round-robin instance and use it. (in this case it is a collection)
</UL>

### Setting up CSEs in the CruiseRouter
Below is some sample code of a service that sets up 3 instances all on the same localhost, but with different port numbers. You can assume that each of these CSEs support some group of plugins.
````
{
  "parameters": {
    "name": "CruiseDirector",
    "id": "Generated"
  },
  "services": [
    {
      "parameters": {
        "pluginName": "CruiseRouter",
        "action": "addServer",
        "serverName": "KitchenSink",
        "serverURL": "http://localhost",
        "serverPort": "8079",
        "applicationName": "AllApplications"
      }
    },
    {
      "parameters": {
        "pluginName": "CruiseRouter",
        "action": "addServer",
        "serverName": "DatabaseJSServer",
        "serverURL": "http://localhost",
        "serverPort": "8078",
        "applicationName": "AllApplications"
      }
    },
    {
      "parameters": {
        "pluginName": "CruiseRouter",
        "action": "addServer",
        "serverName": "DatabaseServer",
        "serverURL": "http://localhost",
        "serverPort": "8077",
        "applicationName": "AllApplications"
      }
    }
  ],
  "credentials": {
    "parameters": {
      "username": "admin",
      "password": "admin"
    }
  }
}
````
### Using the CruiseRouter
By default using a traditional request will just execute on the target CSV. To use the routing of the CruiseRouter, you have to add parameter to the Application Section of your request.
````
{
  "parameters": {
    "name": "CruiseDirector",
    "id": "Generated",
    "route" : "CruiseRouter"
  },
  "services": [
    {
      "parameters": {
        "pluginName": "CruiseS3",
        "action": "echo",
        "service": "test"
      }...
````
Notice in the above we have added <b>route</b> with a value of the plugin name we want to use. You can use the fully functional CruiseRouter, or you can write your own Registry/Router.

### Failed Service Managment
The CruiseRoute service will mark services as disable if they stop responding. Requests are then rerouted until they find a functioning CSE. The CruiseRoute service will check dead services every few minutes to determine if they have been recovered. Once a CSE is recovered it will begin receiving traffic again.

### CruiseRouter Groups
CruiseRoute pools can be organized by "application". A single CruiseRoute instance can handle any number of CruiseRoute pools (with different application names) and each CruiseRout pool can contain any number of CSE instances. 