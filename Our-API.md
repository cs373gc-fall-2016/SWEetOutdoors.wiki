We have four models: **states**, **parks**, **campgrounds** and **events**. These models connect to one another, for example, states have a number campgrounds and those campgrounds belong to the same state.

# Requesting Data

### Specific Park
Our RESTful API allows users to request data models from our database by specifying attributes. For example if you wanted to get a specific park in Texas (say Zilker Park), then you would submit a get request with the parks park_id (Zilker Park's park_id = 0). A sample request would be as follows:

`http://sweetoutdoors.me/parks/0`

**Note:** The number appended at the end of the URL is the park_id for the Park the user is requesting information on. 

Once a get request has been made, a response will be returned to the user in a JSON format in the form of a dictionary object. This dictionary will store the requested information of our park. An example JSON response is as follows:

`[
    {
        "idnum": "0",
        "name": "Zilker Metropolitan Park",
        "price": "0",
        "opentime": "5",
        "closetime": "0",
        "website": "http://austintexas.gov/department/zilker-metropolitan-park",
        "zipcode": "78705",
        "state_id_fk": "0"
    }
]`

The results of the queries will be stored in JSON format as dictionaries, with attribute names serving as keys. 

###All Parks

Users may also request a list of all parks, states, campgrounds, or events. An sample request is as follows:

`http://sweetoutdoors.me/parks`

An example JSON response for this request is as follows:

`[
    {
        "id": "0",
        "name": "Zilker Metropolitan Park"
    },
    {
        "id": "1",
        "name": "Death Valley National Park"
    },
    {
        "id": "2",
        "name": "Big Bend National Park"
    }
]`

### Apiary
To find more details about our API, please visit our [Apiary page](http://docs.sweetoutdoors.apiary.io/#)

