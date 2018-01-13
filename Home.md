## CruiseRoute PlugIn

The CruiseRoute plugin is used to manage multiple Cruise instances with different sets of plugins. CruiseRoute acts as a round-robin proxy for like instances. 

For example;
Assume we have 5 plugins A,B,C,D,E (these correspond to plugins like CruiseDatabase, CruiseS3, CruiseKafka, etc.). A Cruise Service Engine can have 0-n number of plugins associated with an instance. The CruiseRouter is used to route workloads to the appropriate CSE or CSEs. 

Assume you have CSEs with the following Plugins;

<UL>
<LI> A
<LI> Collection <UL> <li> A,B<LI> A,B</UL>
<LI> Collection <UL> <LI>A,C,E</UL>
<LI> A,C,E
<LI> B
<LI> C
<LI> A,B,C,D,E
<UL>
