# Back-end Development
## Python and Flask

The back-end development for this application was done using Python and Flask. For the first phase of the project, we created routes for the different API endpoints to represent pages in our application. We also used CORS package to allow us processing requests from different origins. We also created "dummy" data in the form of python dictionaries to fetch and display dynamically on the front-end. We then passed the appropriate data for each page through API endpoints created in Flask. The reason we decided to utilize this instead of hard coding the data in the front-end, was because we wanted to establish a basis for the following phases for the project. We also integrated GitLab API into our project so that we could keep track of the commits and issues.

## Hosting with Google Cloud Platform

We are using GCP to host our website for *free* with google coupons codes provided to us through Google. Upon deployment, we built the React app and moved the build files into specified destinations for Flask to serve. Additionally for the front-end we had to specify the server location in order to deploy our application properly. When developing we would specify this url change in the `api-fetch.js` file.

# Front-end Development
## React.js, Bootstrap 4, yarn

The front-end uses React.js to create a single page application, yarn as the package/dependency manager, and Bootstrap 4 for CSS/styling. We created a helper function `apiFetch` to obtain data from the Flask backend where we defined API routes. We then displayed this data dynamically by creating different react components and pages. The reason we did this is to get a base set up for the next phases of the project. We first designed the layout for our website and referenced that when we developed the pages and components. We used Figma as a design visualization tool to get a basis for what we were developing, look at our initial design [here](https://www.figma.com/file/xqxSblF2NlCZDZPR8rN9NW/Untitled?node-id=5%3A0). As we progressed, we tried to match the Figma design as much as possible but deviated from it as it was a rough draft for the project end goal.

# Environment Setup
When developing, we had to defined two different ports to run our application. One port served the Flask back-end and the other port served the react-frontend. 

## How to
We made a make file to activate our environment automatically at the root of the folder. The contents of the make file did two things: `cd react-frontend` folder and ran the following command `yarn start`. This command started react development environment in a specified port. While at the same time, it did `cd flask-backend` folder and ran the following command `flask run` which activated the flask environment in a different specified port. By running both instances at the same time, our applications were able to communicate with one another.

Anything changed in the back-end is visible in the flask port and anything changed in the front-end is reflected in the react port, where the react hot reloader would display the changes. When we deploy, we will first build the react app and bundle everything into an `index.html` with `static` folder, then move these into specified destinations for Flask to serve 

## Visualization of Events
![File](uploads/0acdc27c77b3bada6d006cf603598d71/File.jpg)

The end user would reach our site through a url provided through GCP. As seen on the diagram, GCP hosts our entire application by running it on a virtual machine. Google AppEngine is designed to be flexible in order to facilitate applications of various sizes and gives developers the ability to just worry about deploying. Rather than having to worry about the microservices structure of the application. Our data and routing are defined in Flask-python. React then makes api calls to the defined endpoints to obtain and display data dynamically to the end user.

