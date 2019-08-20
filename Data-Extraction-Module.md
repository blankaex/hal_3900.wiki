# Setup
* Put private key json file in filesystem (todo)
* Set the Environment Variable:   `GOOGLE_APPLICATION_CREDENTIALS="/home/user/Downloads/[FILE_NAME].json"`

# To use
* install dependencies: npm install
* Select the parts you want to use in index.js file -> use scraper function for initial page data extraction, use analyze functions for additional tagging with google cloud NLP. 
* For analyzing, quota problem still exists for large data sets. Usually ok to do all forum in one go. Page-data go one at a time.
* run with `node index.js`

# Parts
* index.js : currently use to select scraping or analysis, will compose these together for final project
* scraper.js : takes files listed in pages_to_scrape.json and extracts data, then dispatches for processing  
             : takes forum root page and recursively scrapes, extracting final forum question pages to process
* process.js : takes html documents given and applies custom data extraction with the cheerio library. Strips unwanted chars and extra spaces from text. Extracts headers as the first tags given to data set. See data model wiki for specifics. Also used in processing intermediate pages for forum scrape (url extraction).
* analyze.js : processes data items with google cloud nlp to provide keyword tags and their salience score