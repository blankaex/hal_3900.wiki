# Week 1

Formed group, i helped set up the github as scrum master and we decided on which project to do (a education helper chat bot). We also decided on how to communicate (messenger group) and what to use to manage our project (github projects) We set a goal to do research on the bot and what tech stack we may wish to use. In addition we were all tasked with getting a better idea of the problem we wanted this bot to solve and some of the main epics/checkpoints we wanted the bot to have.

# Week 2

This week i was supposed to get a better idea on the teach stack and begin to organise the tasks we had. I set up a trello board and added tasks for the group to complete by next week, most of these revolved around the proposal, identifying epics and nailing down a tech stack.

I was able to research some areas such as dialog flow and node.js and discuss the viability of this with the team. In addition i formed a documents of the main features and direction i wished to take the bot, outlining things such as the frontend being capaple to display images and animations and also to allow for interactivity in the form of flash cards and activities. During the friday meeting i pitched these to the rest of the team and found we came up with many of the same ideas. We combined our differnt approaches into a hollistic set of epics we thought the bot should complete.

The main obsticle this week was our lack of a definite tech stack, we were still unsure and researching and hadn't made enough hard decisions to allow us to start coding. To rectify this we gave ourselfs a deadline to get a tech stack decided upon and also delgated everyone to go out and research.

Thus far we are more or less on track, although perhaps might be a bit late in deciding on our tech stack. since we are fleshing out our epics and milestones over the next week we will keep this in mind when assigning check points.

For next week we are aiming to have our proposal done, our tech stack and architecture nailed down, and to be ready to begin coding.

# Week 3

Planned this week was fleshing out all epics, getting our proposal done and deciding on a tech stack. We were able to finish all of the above tasks but due to the delay in getting all epics decided we were unable to assign any code tickets. This was primarily due to a lack of communication between members of the team for us to discuss our progress, we decided that 1 weekly meeting was insufficent so so prevent this from happening again we will be having 2 meetings, at the start and end of the week, every week.

We've assigned code tickets now and will check up start of next week on progress, we will be moving at a faster pace for the next week to make up for missed time.

By next week i've been assigned the task of coordinating the biweekly meetings (as scrum master) and also setting up the code base frontend. In addition i am to hook the frontend into the backend such that we may begin to have the bot respond to users with hard coded responses.

# Week 4

I completed my last weeks task of setting up the Frontend framework. I decided to go with typrscript and vuex to give us a good state management system as well as nice types. I wasn't able to hook the frontend into the backend as i needed clarifications from hayden. 

Bi weekly meetings are now set up and in everyones calendars, i will facilitate these meetings weekly. 

for next week i will 
* Get frontend working frontend up by friday
* Get backend interaction by friday
* Start dockerising

# Week 5

This week i was able to dockerise the application and deploy to a aws box as well as fiddle with some domains to get everything working on hal-3900.com. 
I was able to hook in the backend and frontend with a basic web socket. I also added in a loading animation to the frontend.
Lastly i was able to set up a database (mongodb) and deploy it live. 

For next week i want tp help ellen import data into the db, work with hayden to work on IR search engine and work on some frontend tickets. 

# Week 6

This week due to other assessments i didn't do too much but i was able to fix some bugs in the infrastructure that prohibited the app from working. 

For next week i want to hook dialog flow into backend and have dialog flow send the intent to the frontend.
In addition i want to work on some of the frontend tickets

# Week 7

This week was very busy so not too much code was written, just helped review some PR's and run scrum meetings. Also checked up on everyone elses project and to combat this set myself more realistic tickets with more direct goals. 

next week i want to work on getting the frontend to ask the user for feedback on a answer and send it to the backend to train the DB. In addition i also want to tweek the code in the backend to click together and start returning search results. I also want to start forming backend w/hayden for set up a new course / quizing. 

# Week 8

Was able to do various frontend bug fixes and adding the multiple features discussed last week. Also helped hayden to build more of the quiz functionality out. Also did a major refactoring of the frontend.

For next week i want to focus on improving the IR as much as possible and if there is time work on the frontend for making a new course and the login flow. 

# Week 9

Was able to build a course selection page and also set up admin login / fix various auth issues.

For next week want to help integrate tf-idf algothim into the backend and maybe see where my own NLP scripts can fit into this. 

# Week 10

Clicked in the new tf-idf algorithm with the backend and merged in the frontend. Also was able to experiment with NLP and improve the responses heavily. 

For next week i want to finish all the frontend tickets (relaunching the site on aws, setting up the site to work on mobile, bug fixes etc.) And also click in the NLP experimental stuff i worked on last week.

# Week 11

We ended up tweeking the dialog flow instance to work just as good as my NLP things so we ended up scrapping it. I was able to redeploy the site live however and also finish the rest of the high priority frontend tickets such as improved quizzing, adjustable training theta etc. 

In addition i worked on the backend to build up a user modal via quizzing information with optional feedback to help provide a more meaningful quizzing experience. 

The deadline of Wednesday was a major obstacle this week and the team and i ended up taking all our tickets and prioritising those most important, We ended up having to scrap a lot of the low priority items but we were able to get the major feature points we wanted such as course tracking and feature feedback.

I also set up a confidence threshold to allow some response which the bot is very sure are correct to bypass the feedback step entirely.

the project was a hard one but i had a lot of fun learning how to break up such a complex tasks into smaller items and also had a blast being the scrum master for this amazing team. I learnt a lot about working in a team and i think we produced something we are all proud of. 