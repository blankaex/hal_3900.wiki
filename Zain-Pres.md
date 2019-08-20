# Main things i worked on 

- Frontend
- Infrastructure
- Scrum mastering (not sure if i should mention this lol)
- NLP (not sure if will be in final product)

# Frontend 

## Tech stack 

The frontend was built on a variety of frameworks. 
- Vue.js for letting us build components
- Sass for styling our website
- Typescript to give us more type saftey
- Vuex for central state management

## Technical details 

The frontend works by rendering a series of pages in a front end router, the chat page will open up and display a basic loading message. When the user sends a message it is stored in the internal vuex state and also sent down a websocket to the backend.
This websocket is created lazily, as in until the user makes a message the frontend will not attempt to create a websocket. 
Once this socket has been created the backend can respond by sending a response down the socket. This again is put into the vuex store triggering the page to rerender to show the response. 
In the interm the frontend automatically detects that the user is awaiting a response and displays a loading animation. 

## Description

The frontend was build from the ground up to be easy to use, aesthetically pleasing and extendable. Building out own frontend gave us the ability to expand our bot to have UI features that other chat platforms would not, for example out frontend can ask the user for feedback on their choice and directly ping the database to adjust weights. It can also render tables, and show images if need be. 
In addition the chat bot website allows users to maintain a user state so the bot can keep track of individual students.

The admin page is another feature of the frontend to allow lecturers an easy to use and always available interface from which to analyse the cohort and input more data. In this way the chat bot aims to not replace course staff but aid them. 

# Infrastructure

## Tech stack 

The infrastructure works via a large set of technologies
- Apache2 for reverse proxy
- Docker compose to coordinate multiple containers in a internal network
- Docker to dockerize complex node enviornments
- MongoDB to provide a NoSQL database for user/ data management
- Google Domains to provide dns services

# Description

The backend, frontend and database are all dockerise and combined into a docker-compose stack, this allows each to run in it's own microenvironment and for the entire application to be deployed on a aws instance with not much effort. 

The backend docker image simply sets up the node environment and runs the application in production mode, exposing the server on localhost port 9447. 

The frontend docker image builds the frontend into HTML/CSS/JS source and then servers this build directory with a very simple node server as well, binding this time to port 8080 on localhost. 

The database image simply starts up and runs on port 27017 but is only accessed internally within the docker-compose internal network. This is run mounted to a volume so the database has persistance. 

All of these images run on a docker stack on the aws instance, this instance then runs a apache2 server which uses reverse proxys to expose each one of these docker containers as a different subdomain, i.e hal-3900 references the frontend whereas backend.hal-3900.com references the backend.

