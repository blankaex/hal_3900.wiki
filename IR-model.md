# Algorithm
## Text matching 
```
received entities: ki
the score of each entity of a candidate text: ksi = θi* wi * si
	si: salience of ki
	θi: importance factor
	(?)wi: an assigned weight according to the intent (?)
The final score of the candidate text is the sum of all ksi	
(?) should we only consider texts in datasets relevant to the intent?
	for example: for a query with the intent of outline, only consider texts from course outline pages as candidate texts 
```

## Learning
```
Ask the user to choose the best answer
	(?)only 1 or several?
increase θ of the keywords in the text 
	(?)by its salience?
	θi = θ(1+si)
```
