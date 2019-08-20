# Data Model
* Basically the same model as our original model. The subtype is absolutely the same as the original data model. 
* Only has 2 collections: block and forum.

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

all data is stored in block.json and forum.json in the data folder.

# Model
* Concatenate all texts from block and grouped (grouped data will be joined together with "\n") with questions of forum as corpus. Extract tags and corresponding sailence with tf-idf algo (scikit-learn library).
* When receive keywords form dialogflow, construct candidates array from the database. 
* Calculate the score for each candidate, and get the top 4 as the response.
* If the type of a response is "answer", simply return the text as the response.
  If the type of a response is "question", call function pick_answer() in ir.js to pick an answer.
* Return the final responses.

# Modification so far
* New dialogflow service, the key file named "DFServiceAccount_wordbag.json" in backend folder. 
  Entities list is from Google NLP tags extraction. 
  Intent only has Welcome, DefaultFallback and course.
* bot.js: change the key file path; modify the row (around row 44) for initializing searchTags, due to the property name is different.
* db.js: initData(): to insert data form block.json and forum.json.
         getDataPoints(): slightly modify the original version to find data relevant to searchTags.

# Need to fix
[√] The training function and pick_answer() did not be updated for new algo. 
* Processing of the question type response. (currently return the question text, need to return one answer of the question)
* Works well on outline and assignment, but not content. The model needs to be further trained.