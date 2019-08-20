# Week 6 Tuesday Scrum Meeting

## Last weeks tasks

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

## Progress

- Yi
    - created intents and entities in dialog flow 
    - some docs / tag information push
- Hayden
    - sat down with zain, discussed socket io
    - ?
- Ellen 
    - data input is now working
    - query functions worked :D 
        - searching for specific unique tags takes too long
        - not a huge issue
        - can write more queries if need be
- Zain 
    - infrastructure is done

## Plans till Friday

- Ellen
    - Writing up general questions
    - Intents to query code
        - Perhaps use the paper
- Zain
    - Once Yi sets up dialog flow, hook it into backend
    - work on some of the frontend tickets
- Hayden
    - Format the response
    - add user state stuff
- Yi
    - get the dialog flow config ready for receiving text
    - upload notes form the paper

## Milestone goals

```
[40%] Milestone 1: Have a live bot which can give basic answers in relation to admin
     --> send raw text to dialog flow, get intents back
     --> convert intents to search 
     --> do search
     --> format response
[0%] Milestone 2: Bot can answer questions about course content and more advanced admin question
[0%] Milestone 3: Bot can quiz students and be used interactively
[0%] Milestone 4: Bot has admin panel and can be launched for new courses. 
```
