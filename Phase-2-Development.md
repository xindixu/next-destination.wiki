This page describes major changes between Phase 1 development and Phase 2 development.


## Data Source & API

We switched from having our website centered around finding cities that artists will host music events to finding many different types of events in cities and restaurants located near those events. We made this switch due to difficulty handling artist and music event API data. We could not find a free API service that can connect artists to upcoming events in specific cities with enough attributes for each model. Previously we used the API services called Songkick and MusicBrainz. However, Songkick did not have enough attributes of artists and could not connect them to cities, and MusicBrainz did not have enough upcoming events and could not sort artists by popularity so it provided obscure artists. In the initial parts of this phase, we were using additional data from the Billboard Top 100 to filter for popular artists which ended up getting a little too complicated for the nature of this project. This is one of the many pivots that we made as a team during this phase of the project that featured a lot of discussion and problem solving about how we would continue our project in the wake of losing the music/concert functionality of our website. Ultimately, we switched to relying heavily on Yelp for API data, which is why we are connecting cities, events, and restaurants because there is a lot of data available and it is easier to connect these models.

The use cases for our new models are still identical to the original use cases of our project. Our website and the models we are using will help people make detailed travel plans, but now the scope is widened from just music events to events of all types and allows users to find restaurants that are nearby or close to the events that they will be planning on attending. We have also included Airbnb listings for cities that have that data available. The data is filtered by location to provide the closest listings to a selected restaurant, event, or central city location. Our website is looking to serve users that have a travel destination in mind and would like to know more about the cuisine, activities, and lodging (via airbnb) that is available to them in the city that they are looking into.  


Photo:

**Airbnb**
 
We obtained the airbnb data from their open source [datasets](http://insideairbnb.com/get-the-data.html). From their available datasets, we compiled a subset of cities into one dataset which we then used for our database. Out of all the available attributes, we decided to display the attributes that would be the most relevant for the user in choosing a potential place to stay. Things like the airbnb name, price per night, how many people it accommodates, rating, number of reviews, zipcode and a brief description of the place. We felt as though these attributes would inform the user the most, if interested they could click on the airbnb name which would then link out to the listing on the Airbnb website with the full information. 

**Yelp**
We used [Yelp Fusion API](https://www.yelp.com/developers/documentation/v3) for our restaurants and events data. This API provides businesses search, business detail, events search, event detail endpoints. We pass in city name or coordinates to limit the location of the restaurant or events. We passed in categories to filter restaurants based on users' input. 

## Back-end Development
### Flask API Endpoints
While we kept a lot of existing functionality from phase 1. The major thing we changed was updating the cities flask endpoint to utilize data from the database. We also added a new API endpoint for Airbnb listings, which also pulled from the database.

We used SQLAlchemy `query`, `order_by`, `filter_by` to select desired data based on the parameters we get from frontend requests. We also created pagination with `limit` and `offset` to send back only 20 results at a time. 

### Postgres Database
For this phase we created a Postgres database to hold cities and airbnb data. 

We obtained the cities data from Wikipedia and put all desired cities and their attributes into a csv. We obtained the airbnb data from their open source [datasets](http://insideairbnb.com/get-the-data.html). We aggregated all the listings for the cities we desired and put it all into a large csv file. We then cleaned the data (reducing amount of features, no missing values, etc.) utilizing Jupyter Notebooks and the pandas library to randomly select about 150 listings per city. We then created a script in our `create_db.py` file that would copy the data from the csv's into the database based off the database settings defined in the `models.py` file

Our database contains two tables, cities and airbnb. The cities table contains cities with the following attributes:
* City name, state, latitude, longitude, population and description of the city

The Airbnb table contains Airbnb listings per city with the following attributes:
* id, listing url, listing name, description, neighborhood overview, transit, picture url, neighborhood, city, state, latitude, longitude, room type, how many people are accommodated, price, reviews and finally amenities.

The cities in the cities table serve a one to many relationship with the airbnb listings in the airbnb database.  

![City_Hunt](uploads/f76f819c400266d64e52b2ed32c8e7a3/City_Hunt.png)

### Unittests

We created a set of unittests to test CRUD operations in the database. We utilized python's `unittest` framework alongside `Faker` in order to generate fake data for our database test inserts and updates.

**Run unittests in About page**
We created a backend endpoint `api/unittests` and run the unitests there. We used a 3rd party library to parse the test results into `json` format and send it to the front end. We are able to display the name, time spent, description, and status for each of our test cases upon clicking the "run unittest" button.

### Hosting with Google Cloud Platform
During this phase of development we had to create an instance of our Postgres database in GCP and then update the `app.yaml` file in order to define our database connection.

### Continuous Integration (CI/CD)
The implementation of CI/CD was done using gitlab ci. In our `.gitlab-ci.yml` we defined what image of python to run on the virtual machine, our database credentials and stages. We defined a Test stage which would run our unittests for merge requests, pushes to master or our development branch. 

## Front-end Development
### React hook `use-data-store`
We created a custom react hook `use-data-store` to fetch data from the backend, with pagination, sorting, and filtering capability. This hook can be used in multiple containers and outputs an array of pages with records on the page. When a user flips to a page that has been visited, JS will recover the data without sending a new request. 
It also supports sorting and filtering. Since the records are rarely completed loaded, we choose to clear out the saved records and re-fetch the data with new sorting and/or filtering rules. 

### Tag input for filtering
We created a dictionary of category based on `yelp` API and pass it into a 3rd party library for tag input. We are able to get the selected tags from the component. We mainly use this component for filtering our models. For example, we filter the restaurants by categories. We then update the parameters in the `useDataStore` hook to send new requests and get filtered data.

### Table updates
Since we've decided to create restaurants, events, Airbnb for our data models, we updated our table with corresponding attributes.

### Reducing Dependencies on Style Libraries
During our early development, we did not dictate which bootstrap library for react to use. Our lack of clarity on this topic led to multiple styling libraries being used on different pages. While not an enormous issue, it is necessary to reduce dependencies to improve loading times. We chose the react-bootstrap over react-strap because of the robust documentation of react-bootstrap.

### Dynamic Photos from a Front-End API
During our initial story session, we wanted to have dynamic images for the cities. Keeping a collection of photos in our project was not an option as this would "weigh" our project down. A image api would help us lighten our project. 
Apis do not have the same naming conventions when trying to retrieve their data. We managed this issue to appending an additional column to our city database csv file called 'id' in `flask-backend/append_id.py`.