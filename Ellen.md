## Week 1

We formed a group and decided on our project. We are working on option 1 and decided to make a student-tutor chatbot. A few people in our group have tutored before in CSE at UNSW and we were all interested in what we could do with this. We set up the GitHub repo and I helped to make our project board and add some cards.

This week we set a goal to do research for our proposal, come up with ideas for what we want the chatbot to be able to do and get a better idea of the key problems it should solve. I started looking at examples of different bots used in education already such as in DuoLingo and other online/app education and came up with some ideas of what our chatbot might be able to help with / do. I also thought of a lot of questions to help in the planning process. We will bring our ideas and information together in the week 2 lab.

## Week 2

We brought our ideas and research together at the lab on Friday and discussed epics. During our meeting, I updated the project board with tasks to be completed this week to get our proposal done. I will complete the background and aims section of the proposal and flesh out one of the epics. I will also aim to create user stories this week. On top of epics, we discussed milestones to work towards. We need these to keep track of our progress.

Over the week I completed some sections of the proposal: the background and aim of the project, and Epic 5. I proofread the proposal and fixed some grammar and spelling mistakes as well as helping to reword some things. I started looking at socket.io and node.js for our chat.

## Week 3

We finished the proposal and set goals for the upcoming week in the lab on Friday. I researched approaches to the AI component of our bot as our tutor suggested we think about what our algorithm would involve, and discussed this with the group. Over the week I will be doing the data scraping and representing in a useable format: but I need to know what format our AI will need to work with it.

I did some research on prebuilt solutions for analyzing the data we have. I found google cloud NLP which seems to do a decent job of extracting keywords from paragraphs and this could help us label topics. I wrote a small node program to scrape data from webcms3, it was challenging because the HTML tags generally aren't labeled with any informative classes or ids, but I was able to get table rows and paragraphs into a JSON format. I think using this with the google NLP API will help us to classify/categorize data and construct a useful dataset from this. I will look at storing this in a database.

## Week 4

Data processing module is almost fully functional. Simplified scraping approach to reduce load this week, focus on tagging data and NLP part. Scraper takes a list of files and stores HTML, Processing reads from HTML files (decoupled from scraper to reduce server work), tags data with headers, groups lists, and tables. NLP able to extract tags. There is an async bug preventing from saving updated objects once tags added. To fix this by Tuesday week 5 meeting. Happy with the progress this week and the base server/front end work from rest of team is looking quite good. Plans for wk 5: get data stored in MongoDB, work with Yi to improve extraction/data structures where possible. Upcoming: Could build the course setup module down the track, low priority compared to getting the base project working.

## Week 5

Scraping modules are now working fully: can scrape data from pages listed as well as scraping all forum contents by providing the root forum page: webcms3 follows a convention with forums posts making this possible.

I have fixed the async bugs in the code such that new tags being extracted are saved into a file in JSON format. I have refactored a lot so the code is simpler to read and modify. 

With cloud NLP we are running into quota issues that we will need to find a solution for: considering queueing/batching text to analyze, and capping rate of requests to meet rate limit.

Database import was my job this week and went a bit slower than I anticipated. I talked to Hayden and Zain about the Database and we are using MongoDB which is NoSQL. They worked on setting up the DB and dockerizing for an easy launch, and right at the end of the week my data import from JSON files is working. 

## Week 6

I started this week off building some basic database queries for all items in a collection, and for all items with a particular tag in a collection. I then spent some time tweaking the data extraction to make sure words from tables were separated by a space and running entity analysis on the forum data and updated page data. I have simplified the functions in data scraper and analysis further. 

I supplied lists of basic questions in 3 categories to be used in training dialogflow to identify intents.
I added in a query to find texts that match all tags in a list, and consulted with Yi about how we could match the intents from dialogflow to our database and get the best answers back. 

Our tutor has left so we have a new tutor this week. He has indicated that we need to make sure we document everything our project does to ensure the technical depth is shown.

## Week 7  
This week I started off with some alterations to the dataset: we have now added salience to every tag (default value for those extracted from headers) and also a theta value to every tag that will assist in marking the value of different responses, for training with Dialog flow. I started writing up some documentation of the data extraction to help with the final report later. 
I fixed a bug in the frontend where the name tag for comments didn't scroll with the comment.
I started writing code to introduce a task queue for analyzing with cloud NLP: this will enable us to queue up items to be processed and then put in the database, and to put in waits when the quota has been exceeded.  

## Week 8  

Targets:  
[x] task queue fully working and integrate to backend  
[x] finish login page  
[x] make frontend page for course setup  
[x] connect course setup to backend code  
[x] backend API code to dispatch setup  
[x] may generate backups for a few different courses we can test  
[ ] the json key files for Dialogflow and NLP dont' play well together: may want to combine to 1 account.  
[ ] hook in function to do NLP analysis on student questions: need question data structure and are we storing result in the db??  

I made a task queue to run the calls to google cloud NLP without hitting the quota. It works great but is a bit slow and I think can speed up with some tweaking. I finished integrating the data extraction code in with the backend. The db.js code now has a function to be used in new course setup, there will be a small amount of tweaking to make it work properly with new courses as the objects stored in filesystem under data_forum and data_page will need to be wiped before calling again.
I made some further updates to the data structures to include an intent and course code. 
I created functions to create the data objects in the required format: to help consistency.
I made a database backup and restore function and integrated this with init data so people won't have to run the task queue again during development unless we're actually changing the data in some way. Could tweak this to back up individual courses if we wanted.
I made a frontend login page and talked to Zain and Hayden about how to connect with the backend. It now posts to the backend and 'logs in' a user before redirecting to the home page. It still looks bad and I need to style it. I'm kind of bad at front end dev and it should be interesting.
I made a frontend course setup page and connected it to a backend API endpoint. It was a slightly more challenging one to work out how to render the components in view, as the form inputs needed to dynamically render more fields to expand the list size. Again it needs to be styled, it looks terrible but it works which is cool. There's a bug in the router I need to resolve before pushing to master. Have asked for help as I don't have a clue why the route to login also renders the course setup page HTML, but not the scripts that go with it, unless I take the new route out of the router. 


## Week 9

This week I am focusing on getting some better data into the database for retrieval. Goals:  
[x] fix insertion of grouped items to db: list of item _ids were showing as null.  
[x] filter out forum posts that have 0 responses to them.  
[x] fix intents on forum posts to content, assignment or outline (get this from headers).  
[x] write query to get list of items referenced by group  
[x] draw in more data source pages from webcms3  
[x] improve scraping to have less broken-down data, where possible  
[x] work with Yi to integrate new tf-idf keyword algorithm  
[x] fix data extraction for several-course setup (file structure issue)   

* I worked on the dataset bugfixes needed and consulted with the group about a couple of new requirements in the data.
* I worked on improving the data scraped from pages. It is still fragmented in parts but better than it was. 
* I made a query to find the DB items for a specified course and also created a backup/restore function for specific courses. 
* I got the frontend->API->webscraper path working end to end so new courses can now be set up from the frontend page on form submission. 
* I connected the quiz API to the NLP analysis function for new questions added to the database.

## Week 10

This week I worked on implementing the quiz questions in our bot.
* I built a basic page in the user interface Admin View for Quiz: admins can view the current quiz questions for that course (loads from database via an API call), and add more quiz questions (saves into database via API)
* Yi taught our dialogflow account to recognise quiz intents, so I created the fulfillment code for this (bot backend responds with the list of quiz questions requested).
* I created a flow of data in the front end, so that it stores the quiz questions in the $store.state and then loads them into the message list one by one.
* I created a component to display the quiz questions and then the answer when clicked, and this loads each time a quiz question is added to the bot messages in the chat window. So users can see questions one by one and ask for the next.
* I worked with Yi on integrating the new tf-idf algorithm into our existing code base, to be called once the basic data is scraped. I tested this and it works end-to-end, significantly faster than our old model (actually more than 5x as fast)
* I connected the new analysis with the API for adding quiz questions to the database, so now when new quiz items are added, it extracts keywords using the tf-idf and saves this to the DB. This will facilitate users asking for quiz by topic. 
* I spent some time just cleaning up the code and old backups as well. The data folder only has relevant stuff :)

Our team has made a lot of progress on getting better data into our system and retrieving more relevant data. I'm excited to see our final product all integrated. We spent some time practicing our presentation and running through what we wanted to show in our Demo. We will focus on our data extraction, learning algorithms and user interface and demo a working chat bot that learns from user input and also provides quizzes to help students study. 

## Week 11

This week we worked on the finishing touches of our project.
* I set up stats tracking in the backend so that it keeps track of how many user queries, requests for quizzing, unanswered queries and the frequency of keywords asked for in questions and quiz.
* I made an api endpoint to send the course stats to the website frontend.
* I set up the frontend to display stats with graphs in the admin panel using chart-js. 
* I made the responses filter out duplicate answers
* I helped get the code to send new keywords to dialogflow, into the course setup code and helped fix some bugs in it.
* I made diagrams to describe the data extraction process for the report and took some screenshots of the process
* I fixed a problem with quiz keywords where the keywords were reused from a previous analysis, not relevant to that question.
* I worked on testing the final product before and after deployment to aws.