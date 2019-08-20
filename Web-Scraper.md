# Inputs
The input object is formatted:  
{  
    `courseCode : "string_containing_course_code",`  
    `forum :      "url_to_base_forum_page",`  
    `outline :    [ {name, address}, {name, address}, ......... ],`  
    `assignment : [ {name, address}, {name, address}, ......... ],`  
    `content :    [ {name, address}, {name, address}, ......... ]`  
}  


# Extracting out data from the pages
## need to update docs
From index, run `scraper.scrapeSpecified(input_object) `  
* list: each page listed will be scraped for the html. The html is then processed using functions from the cheerio.js library to extract relevant data and format it into data points for our database. The text is stripped of excess whitespace and punctuation. Headers for paragraphs and tables are extracted as tags (keywords) for those data points. This process is highly customized to the page structure of webcms3, as the html is largely devoid of labels identifying what particular tables and paragraphs are for.
* forum: the links are extracted from each page recursively until we reach each of the main question pages. These pages make an API call to load the content, thus the final step in our code makes this same API call to retrieve the forum content. The final content is extracted and formatted into the forum type listed in our data structures. This is possible because the forums follow a predictable structure, but cannot be generalized to other website forums not on webcms3. If the page is hidden behind credentials, then a session cookie must be included in the myCookie variable in scrape.js 

The results of the data extraction modules are saved as json files under data_forum and data_page directories.

# Analyzing with Google Cloud NLP  
_this part is under construction_
Google Cloud NLP is subject to api call quotas to limit the rate any one user can make requests. Exceeding this quota results in errors. We have introduced a queue system (actually a stack) to ensure the data is all passed through analysis before being stored in the database. 

The results from step 1 are taken out and added to the stack. Items are then popped from the stack one at a time, and processed. A wait is put between each item to limit the rate of API calls. If the quota is exceeded, we increase the wait time by a fixed number of milliseconds, and try again.

After analysis and new tags added, each item is put in the database.