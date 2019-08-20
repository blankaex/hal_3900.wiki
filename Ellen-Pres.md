Main parts worked on:
- data extraction
- quiz questions stuff (code is incomplete) (not sure if we're presenting this, would be part of chat demo)


# Data Extraction
Problem: Each time a course starts the lecturer and course admin have to set up the chat bot. If they start from nothing, the bot has no data to work with and will take a long time to train/ give generic responses without knowing any of the course content. 

Other problem: The structure of pages on webcms3 is difficult to process with a generic webscraping tool since most of the html has no labels or ids telling you what the text is about, but it does follow a general structure which is repeated in different courses. 

Ideal solution: Ideally, we would be able to query an API for this data directly and the API would be also used to generate the webcms3 pages. Because we want to onboard users with minimal hassle we are providing a simple interface with very low barrier to entry: ie. our server does the heavy lifting and they don't need to modify their systems for us.
 
Our Solution: We provide a simple interface where the course administrator inputs the course code, course name, forum and links to pages of content. The information goes to our data extraction module which then automatically processes the data and adds it to the database. The data extraction is smart enough to follow links from the forum to gather all forum posts into the data. Now, when users start chatting with the bot about that course, the bot has some data to work with. 

Process: 
1. User input to a simple user interface, which sets up the new course and dispatches to the server.
2. Input is sent to the server and starts the scraper module
3. Module scrapes HTML from the webpages listed, and also takes a link to the base page of the forum and follows links automatically (recursively but that's technical jargon) until it reaches the individual posts.
4. Our custom extraction algorithm uses the cheerio JS library to parse and process the HTML into a dataset. It does this by filtering the different structures within the page and extracting the relevant text.
5. The data is analyzed for keywords using tf-idf algo (Yi's part), which are then stored with the text and used to find relevant answers for the user.
6. The data is inserted into the database and can be used to formulate responses.
7. when the course is ready, it will appear and the user will be able to interact with it in the webpage.

Technology used:
- Frontend is Vue with typescript (typescript helps us to enforce data types on javascript which means the inputs we send to the backend aren't garbage it can't use)
- Server is Node.js. The data extraction makes use of asynchronous node to reduce the amount of time spent in blocking processes such as api calls and filesystem/http calls. The async is particularly important here because it would otherwise be a long time of the server being blocked from doing other things: instead of having to spawn a new process, node is able to handle the different processes running and allow this one to go in the background. 
- Cheerio library (js) provides tools for us to parse HTML into useable data.
- database is mongodb to allow insertion of unstructured data


Demo: 
- Will test how long the whole setup process takes with the new tagging method, may be a bit long to show in the demo but we can do a "Setup" then "here's one I prepared earlier" of the new course that's been set up.
