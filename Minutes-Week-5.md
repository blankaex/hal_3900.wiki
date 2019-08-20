# Week 5 Tuesday Scrum Meeting

## Last weeks tasks

```
@Yi      Dialog flow
@Zain    Frontend, deployment + setting up dev env.
@Hayden  Backend/db
@Ellen   Processing data, finishing web scraping
```

## Progress

- Yi
    - database
        - data is being pushed to JSON
        - wants a table of tags
        - ellen can do that
    - no code but read docs and set up config
        - will push notes into github wiki
- Hayden
    - built the wiki
    - is very neat
    - everyone should transfer diaries over
    - monodb framework
    - hayden to work with ellen on transferring from json
    - node_modules needs to be killed @zain
- Ellen 
    - data is working in terms of classification
    - currently working out how to tackle html table data
    - JSON is being processes
    - modularised web scraper
        - ditched recursive scraper
    - now scrapes a list of links rather then doing a search
    - will auto tag data
    - will add salience
    - question: how to deal with table data, we want to maintain groups
    - will keep it in the group.
- Zain 
    - Frontend
    - will add hayden colour scheme
    - fiddled DNS moved off freenom

## Issues

- Ellen
    - Run in to quota which has blocked processing
    - Will be fine, just gotta wait
    - May require for a future iteration to throttle requests
- Yi
    - needs data set

## Plans till Friday

- Ellen
     - finish classifying data
     - import data into db by friday
     - fix up PR
- Zain
     - Look into tech debt on async code, perhaps tweak to improve data extraction
     - Finish infra
     - Finish frontend loading stuff
     - Form interface for generating response
         - NLP sort of response
     - Return some hardcoded responses for now
- Hayden
    - Help Ellen transfer data over
    - Have a look at socket.io and it's uses
    - Work with Zain on setting up backend / frontend response API
- Yi
    - Finish up the design for dialog flow stuff
    - Write up a document for dialog flow api

## Milestone goals

```
Tue Week 6 - [40%] Milestone 1: Have a live bot which can give basic answers in relation to admin
Fri Week 7 - [0%] Milestone 2: Bot can answer questions about course content and more advanced admin question
Tue Week 9  - [0%] Milestone 3: Bot can quiz students and be used interactively
Tue Week 10 - [0%] Milestone 4: Bot has admin panel and can be launched for new courses. 
```
# Week 5 Friday Scrum Meeting

## Last weeks tasks
- Ellen
     - finish classifying data
     - import data into db by friday
     - fix up PR
- Zain
     - Look into tech debt on async code, perhaps tweak to improve data extraction
     - Finish infra
     - Finish frontend loading stuff
     - Form interface for generating response
         - NLP sort of response
     - Return some hardcoded responses for now
- Hayden
    - Help Ellen transfer data over
    - Have a look at socket.io and it's uses
    - Work with Zain on setting up backend / frontend response API
- Yi
    - Finish up the design for dialog flow stuff
    - Write up a document for dialog flow api

## Progress

- Ellen
    - will get data into Db by next meeting
    - forum data is collected with basic tags
    - code ready to be used as a api to set up new courses
    - data is all in master under 2 data folders
- Hayden
    - set up api framework for serving database objects to the frontend
    - fiddled with middleware
    - added 404 page 
- Zain
    - frontend colors almost done 
    - cleaned up frontend code 
    - set up mongodb docker container
    - reformatted mongodb interaction code 
- Yi
    - setting up api and webhook to interact with dialogflow
    - research about search algorithm for the interaction

## Next meeting tasks

- Ellen
    - Finish moving data into mongo
    - write some functions to search by tags
- Hayden
    - work with zain to get IR search working
    - set up login or user persistance api end points
- Zain
    - get site back up infra wise
    - help ellen import data into the db
    - work with hayden to work on IR search engine
- Yi
    - look into dialogflow knowledge base 
    - get dialog flow ready for receiving input
    - [stretch] set up some code to take raw text to return intents

## Tutor comments

- dialog flow has it's own chat window
- we can hook dialog flow into messenger etc.
