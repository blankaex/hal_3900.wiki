**Case 1: intent is recognized**  
see  https://dialogflow.com/docs/fulfillment/how-it-works  
* We get a JSON object to our webhook
* We could store this object for later use (gives user's question)
* The "intent" object gives the user's intent, and there is a confidence score
* intent contains a name and display-name field, I think display-name might be tag? Do we get more than one?
* Run a search query (to be implemented) that returns one or more db objects
* Format a response message (uses HTTP):
* * fulfillment text and optionally array of rich messages for the user.

**Case 2: intent is not recognised**  
* prompt the user to give more information
* look at slot filling vs. clarification vs. outright "I don't understand"