## CruiseRoute PlugIn

The CruiseRoute plugin is used to manage multiple Cruise instances with different sets of plugins. CruiseRoute acts as a round-robin proxy for like instances. 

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

Above we have 6 CSEs running, each with some subset of Plugins. The first server is only running Plugin A, the next two are both running the same plugins so they are put into a collection (which will be round-robined). No special actions are required to create a collection they are created automatically if more than one CSE use the same plugin set.

If you issue a request with 3 service actions all for plugin A, then the first CSE instance will be invoked and the results returned. 

If you then issued a request with following 3 services call A,A,E the following occurs;
<UL>
<LI> is there CSE that supports A & E? If so use it. (in this case there is NOT)
<LI> Find the first CSE that supports at least A & E.
<LI> If the qualifying CSE is a collection, select the next round-robin instance and use it. (in this case it is a collection)
</UL>
