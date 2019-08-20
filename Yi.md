### Week 1

This week we formed a group and decided our project topic, which is student tutor chatbot. And then we set up a Github group following the indications of the tutor, built a project with labels and proposal cards.
I did some research about the chatbot algorithm, as well as got some knowledge of how to implement a chatbot. 
I came up with some ideas of functions of our chatbot and create a raw-graph of it, preparing to discuss in lab 2 with my group members.


### Week 2

This week we mainly told about our proposal. During the lab, we discuss and finally decide the proposal content, and split our jobs. 
I was in charge of 2 epics part- Bot can answer administrative questions with the course and Bot can meaningfully quiz and interact with the student. 
I did some research to evaluate the feasibility and finish the 2 parts. Then upload it to Github.


### Week 3

This week our project has started to be implemented
We found there is 2 way to implement Chatbot, Information Retrieval, and Generative, we discussed it and decide to balance them and choose one after researches. 
I read some paper and technology blog, then summarized both the advantages and disadvantages of those 2 methods, as well as listed the main difference about it. 
After a mid-week meeting, we choose to implement Information retrieval based chatbot. 
Then, I started coding of the algorithm, while trying to come up with solutions to deal with the corpus problem- it is hard to get conversation data about the course.


### Week 4

A framework of LSTM for Information Retrieval has finished. I planned to train the model on the dataset from the forum. However, in practice, datasets and the structure of them provided by Ellem was different as I thought before, it was hard to form a training set. I discussed our algorithms with Ellen, combining the structure of our datasets. Finally, decided a structure with dialogflow and IR text-matching without adopting LSTM. 

Meanwhile, we also discussed API and programming languages. It is better to use JavaScript, but I have no experience with it. I spent some times to figure out the basic syntax of JavaScript. Also, Started work on dialogflow: Setting up team accounts and reading the doc.


### Week 5
I spent almost my whole week to figure out how dialogflow can do for our chatbot. its intents and entities features could do nlp for queries processing, but how to set entities and intents is the key problem. Ellen provided a tags list to me, thus I can raises ideas about that. 

Another issue is API. dialogflow need an entry which interacts with our website to receive queries, as well as an exit that sends requests in the form of JSON to backend through webhook(fulfillment). I worked on some issues of entry API, including generating a key file to set up authentication and some functions to operate with dialogflow such as detect intent.

I also did some researches for Information Retrieval algorithms, and then got a material of IR algorithm which was suitable for our case in my mind. We discussed it at the lab.

### Week 6
This week, Zain finished the rest of work for dialogflow API and our website could successfully connect with dialogflow! I dealt with many issues of dialogflow this week to let our dialogflow project be ready to respond. I processed data from our database to extract tags and classify them according to their resources and stored them into separate csv files. However, some tags repeated appear in different classifications. I firstly delete redundancy, then delete entries that invalid in dialogflow. Finally, I upload it to dialogflow to create entity types. Meanwhile, I also trained dialogflow and got some settings ready (thanks for phrases provided by Ellen), including the follow-up intent to ask feedback, and fallback intent in case of invalid input. I discussed some of my ideas about webhook and responses generation with Zain and Ellen, we slightly changed our program process to reduce redundancy and added a theta factor into our entries in the database for training.

### Week 7
This week I mainly had 2 parts of work. One was dialogflow fulfillment. As the process(query->backend->dialogflow->backend->dialogflow->backend) included some redundant work, we reduced it to query->backend->dialogflow->backend, which means dialogflow only returns tags to backend. I implemented the fulfillment to let dialogflow return an Array include all tags (entities) extracted. The fulfillment & webhook was based on firebase, which was easier to implement through Inline editor in dialogflow.
On the other hand, based on query functions, I wrote a basic IR function and a training function. The IR function calculates scores of candidates and returns top 4 of them. The training function increasing theta value of the corresponding tags. The IR function has been tested and added to the backend, but training function not yet due to I still have issues to connect to mongodb. 

### Week 8
This week I focused on complete the IR function and dealt with issues about forum data. I finished searching for Grouped data and forum data in the IR function, as well as wrote answer selection function and answer training function for forum data. Those 2 functions are written to deal with the problem that each forum post has several answers. They will select an answer and assign higher possibilities to answers that be chosen as the best answer by users.

### Week 9
As our current algorithm did not return meaningful responses and properties of scores assigned to each keyword by Google Cloud NLP is not very suitable for our algorithm, even sometimes miss important keywords, I build a new bags of words model aim to improve performance. The new keywords extraction is based on tf-idf formula, and I re-arrange the data model to fit the new algorithm. Meanwhile, I build a new dialogflow project used by the new model. The new dialogflow project combine all intents about the course into one single intent, as it is unlikely to distinguish the intent based on word bag model. The entities are still from the keywords list by Google Cloud NLP, as it extracted all meaningful keywords relevant to the course. After testing, the new model is actually working, I am going to work on improvement and integration in the following.

I also test and finish training function with both increasing for the best response and decreasing for the others. 

### Week 10
* update entities of dialogflow according to the new model.
* write a JavaScript function to allow the backend to automatically update entities of the dialogflow project when setting new courses with Ellen.
* set new intent and entity type of the dialogflow project to deal with quiz intent.
* write a JavaScript function (the previous one is a python function) to calculate tf-idf score for data points and build the bags of words model. The function will return processed data and a tag list. Then integrate the function to backend with Ellen.
* write down some analysis of my stuff for the report.



