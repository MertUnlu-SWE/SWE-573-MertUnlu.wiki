## Wikidata: Examination

## What is Wikidata?
After doing some research and experimenting, I learned that Wikidata is a free and open knowledge base that stores structured data. It’s similar to a database where different kinds of information are linked together. Wikidata focuses on connecting pieces of data and makes it easier to find related information. Using the API, you can search for items, retrieve details, or even make changes. It's similar to a tool that helps you ask questions to the database and get the information in a structured format such as JSON. I tried a few simple tests to understand how it works.

## Retrieving Data With ID
Each data in wikidata has a unique id which can be given to find the desired one. Below I did an example of finding "Michael Schumacher" using id
https://www.wikidata.org/w/api.php?action=wbgetentities&ids=Q9671&format=json