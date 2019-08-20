collections: block, grouped, forum  

### Subtypes
`tag : {`  
      `name : text,`  
      `salience : float [ 0-1 ],`  
      `theta : (initialized as 1)`  
`}`  

`answer : {`  
        `text : text,`  
        `theta : (initialized as 1),`  
        `count : (initialized as 0)`  
`}`

### Main types
`forum : {`  
         `intent : text,`  
         `courseCode : text,`  
         `tags : [tag, tag, tag .... ],`  
         `question : text,`  
         `answers : [answer, answer, answer ... ]`  
`}`  
  
`grouped : {`  
         `intent : text,`  
         `courseCode : text,`  
         `tags : [tag, tag, tag .... ],`  
         `items : [block_id, block_id, block_id]`
`}`  

`block : {`  
         `intent : text,`  
         `courseCode : text,`  
         `tags : [tag, tag, tag .... ],`  
         `text : text`  
`}`  
