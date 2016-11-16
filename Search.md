Our website has a search capability. It performs both an OR search and an AND search on the user input.

#Back End

For the OR results we query each of our tables column's for every term in the user's search using an or_ function. Then add the results to a set. 
For the AND results we search the columns of the tables now using the and_ function and use a generator to add those results to a list which is then unpacked. We then query the the corresponding table for all instances of that.  

For example 

_campname = and_(*[Campground.name.like('%'+s+'%') for s in descriptivename])_

_camp1 = Campground.query.filter(campname).all()_

Then we loop through those results and add them to a set set like below 

_for stuff in camp1:_

        _campsand.add(stuff)_
