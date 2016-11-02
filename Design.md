#Pillars#

##Parks##
Parks are the backbone of Sweet Outdoors. Each park has 6 attributes: name, address, phone number, rating, website, and zipcode, as well as a foreign key to the state, and relationships to events. These turn into the attributes shown in the Parks table: **a name, an entry price, hours, a website, events coming up nearby, and the nearest campgrounds.** Each park instance also contains these details, and the page highlights the state the park is located in, with a description.  
Data Source: [Google Places](https://developers.google.com/places/)

To use Google Places, we scraped a list of national parks from Wikipedia, and a list of state parks from stateparks.com. We then used these lists to query Google Places for national and state parks in the US. 
****expand ****

##Campgrounds##
Campgrounds give people a chance to travel away from home and to stay in lodgings so they can find escape in nature. Each campground has the following attributes: name, cost, accessibility, reservation site, email, and zipcode, as well as foreign keys to the park and state the campground is located in. These turn into the attributes shown in the Campgrounds table: **a name, electricity access value (Yes/No), sewer hookup (Yes/No), Water availability (Yes/No), Pet friendly (Yes/No), park, and state**. Each campgrounds instance also has these details, and the page links to what **park** and state the campground belongs to.  
Data Source: [Recreation Information Database](https://ridb.recreation.gov/)

****How did we scrape the data from RIDB? ****

##States##
States are important for categorization, because users of the website are likely to want to view parks, campgrounds, and events near them. Each state has 6 attributes: name, highest elevation point, population, description, and total area, as well as relationships to parks and events. These turn into the attributes shown in the States table: a name, highest point, population, total area, **recommended park, and next upcoming event**. Each state instance also has these details, and the page highlights the recommended park in the state with a description, along with an upcoming event if there is one.  
Data Source: [Wikipedia's MediaWiki API](https://www.mediawiki.org/wiki/API:Main_page)

****How did we scrape the data from Wikipedia? ****

##Events##
Events show user's activities such as charity runs and festivals coming up in or near state and federal parks. Each event has 6 attributes: name, category, date, event URL, organization, organization URL, and city, as well as a foreign key to the park and state the event is located in. These turn into the attributes shown in the Events table: a **name, category, start date, email, state, and park.** Each state instance also has these details, and the page links to the state the event is in and the closest park to the event.
Data Source: [Active Access's Activity Search API V2](http://developer.active.com/docs/read/v2_Activity_API_Search)

****How did we scrape the data for the activities? ****
