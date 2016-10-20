![](http://yuml.me/c2ce0894)

#UML Diagram#

The diagram above is a UML Diagram of our database system. We developed this diagram using [yUML](http://yuml.me/). The UML code is as follows:

`[Park|id:int;name: string;cost: int;opentime: int;closetime: int;website: string; zipcode: int; state: State;|]
[State]++<1-1..*>[Event]
[State]++<1-1..*>[Park]
[State|idnum: int;numparks: int;name: string;highestPoint: String;population: int;capital: string|]
[Event|idnum: int;name: string;category: string;start_date: string;email: string;url: string;city: string;zipcode: int|]
[Event]++<1..*-1>[Park]
[Campground|id: int;sewer: bool;electric: bool;water: bool;pets: bool;name: string;long: float;lat: float;parkid: Park;stateid: State|]
[State]++<1-1..*>[Campground]
[Park]++<1- 1..*>>*> [Campground]`