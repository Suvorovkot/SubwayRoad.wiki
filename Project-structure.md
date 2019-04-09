## Model of project structure:
![](https://pp.userapi.com/c847122/v847122242/1c6a9a/mw7ntfQuJHA.jpg)
## The following software was used:
* SBT (Simple Build Tool) - Build tool for Scala and Java projects.
* Akka - Asynchronous event-driven middleware framework implemented in Scala, for building high performance and reliable distributed applications. 
* Slick - Database query and access library for Scala.
* PostgreSQL - Open Source Relational Database.
## Components interaction:
![](https://pp.userapi.com/c849024/v849024303/16a600/00E7TeaHD8U.jpg)
![](https://vk.com/im?sel=77128914&z=photo29840976_456246697%2Fmail523858)
* _Input:_ Srings fromStation, toStation, city.
* _Service_ take _Input_ and make _edgeList_ - subway map for chosen city (using _Database_), then sends it to _RouteFinder._
* _RouteFinder_ calculates shortest ways, using _Dijkstra algorithm_ starts with _fromStation_ and then chooses path to _toStation_. Finally, it sends _resultRoute_ back to _Service_
* _Service_ divides _edgeList_ on  _list[edgeList]_ according to _Transitions_. The _result_ is send to the _Model_.  