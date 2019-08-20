## Parts I wors on:
dialogflow: setting, API, fulfilment and updating.
word bag model: building, searching and training.

## Dialogflow
Dialogflow is the first step to process a query from our user. It will parse the query by its pre-trained NLP model and classify the query into different intents. In our project, we have 4 intents: default Welcome, default fallback, course and quiz, plus with small talk feature (some pre-set questions). Dialogflow will answer the query when the default Welcome, default fallback or small talk be matched, and process queries matched by quiz and course by fulfilment.

Fulfilment is a feature of dialogflow to further process queries. For queries matched with quiz and course, the dialogflow project is trained to ignore grammar words and only extract tags, which are in the entity type word_bag. The fulfilment is enabled by an online editor inside dialogflow, and make the project send those keywords array in JSON format to our backend.

Issues of API is mainly 2 parts. one is sending queries to dialogflow, the other is updating entities when setting up a new course. a key file of the project which has admin authority is using to access to the dialogflow project, and we enquire dialogflow through it.

## word bag model 
### build model

The model is built by tagged each data point and assign a sailence to each tag by tf-idf algorithm. the whole documentation library is consist of block data points, grouped data points and questions from the forum. After building the model, the data is going to insert into MongoDB with 2 collections. Meanwhile, a tag list is generated to update the entities of the dialogflow project.

The data model is as the following:

`forum : {`  // 
         `question : text,`  
         `answers : [answer, answer, answer ... ]`  
`}`  
    
`block : {`  
         `courseCode : text,`  
         `type : "answer" or "question", //if from pages- answer; if from forum- question`  
         `tags : [tag, tag, tag .... ],`  
         `text : text`  
`}` 

### searching

The searching algorithm is firstly getting all candidates which contain at least one keywords, secondly calculating the score for each candidate(sailence + theta), and then return the top 4 as final responses.

sailence is the tf-idf score of the data point towards the tag. theta is initialized as same value a the sailence, but will be changed through the training process. Theta is the key variable to implement self-learning for the bot.

It also includes an answer picking algorithm to pick an answer in forum collection when a response is a question, as a question in a post always has several answers. All answers have the same possibility to be picked to be provided to the user at the beginning, but high-quality answers will more likely to be picked after training. 

### training
Training happens when the user selects the best answer. The theta value of the best answer will be increased and other's theta value will be decreased. Thus, the best answer will more likely to be picked as one of the responses, meanwhile, another 3 answers will be dropped down and other answers in the database will have chance to be provided to our users.

If the best answer is from the forum, the theta value of the answer in forum collection also should be increased. Thus it will more likely to be picked as the answer to the specific question.

### Whole process and an example
See the picture.  