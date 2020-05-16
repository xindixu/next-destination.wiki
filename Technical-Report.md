## Phase 1
## City Hunt: Finding your next vacation
This report features the work of Xindi Xu, Yulissa Montes, Nathan Craig, Quinton Pham, and Marshall Munsch-Hayhurst

## Main Purpose / Introduction
While this project is meant to be a learning experience, it results in the creation of a functional service to users. We seek to deliver a web application that allows users to design and build travel plans to maximize the utility of their vacation. By allowing users to focus on particular attributes and likenesses of a destination, they can personalize a trip to their desires.

As a team, we realized that there is no centralized location to access information about vacation destinations, places to stay in those cities, and things that can be done in those cities. Currently if a user wants to plan out a trip, they'd have to visit several websites and refer between them in order to build a travel plan. Through our application users would be able to easily visualize and plan out their dream trip with ease. In the initial stages of this project we are looking to provide a service that will be able to serve this information in a clear and concise manner starting with opportunities to attend live music events.

As our project progresses, we will add features that will give users the ability to plan out more and more activities in various cities, and ultimately we will have a one stop shop for all of their traveling needs. 

The ideal use case for this initial stage is to provide a service for individuals that are interested in listening to live music and concerts on their vacations. Users will be able to plan a simple vacation that entails live music events in the available cities of interest. 

## Tools used to develop:

**Front End:**
* React.js
* Yarn 
* Bootstrap 4

**Back End:**
* Flask
* Reference for folder structure [here](https://www.youtube.com/watch?v=YW8VG_U-m48)

**Design:**
* Figma


Read about our development process [here](Phase 1 Development)

## Hosting
We have successfully set up a deployment branch on our project GitLab to ensure that there is a version of our project that will always be accessible to be hosted on GCP. To set up hosting through GCP, one needs to first configure an `app.yaml` file in the application, which contains information about the performance of the virtual machine the application will be running on. Once that's done, then create a new project on the GCP app engine and clone the desired git directory into the project via the cloud console. Once this is complete, the app must be deployed with the command `gcloud app deploy` which will make the website accessible to anyone on the internet.


## Phase 2
## Additional Tools used to develop
**Backend**
* SQLAlchemy
* unittests

Learn more about our development process during this phase of the project [here](Phase 2 Development)

## Phase 3
Implementation of search capability in our app. Learn more about our development process during this phase of the project [here](Phase 3 Development).

We also created user stories that captured certain requirements and features in our app, read more about them [here](User Stories).