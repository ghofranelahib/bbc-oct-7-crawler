This web crawler is specifically designed to collect raw txt files of articles from the bbc.com 
website based on keywords related to the 2023 Palestine-Israel War. 

After downloading the required libraries, just run the code. It'll create its own file directories. 
The crawler also avoids duplicates.

The crawler does its best to ignore page content that isn't the article, but you'll find one pesky 
text box that makes its way in. When I was collecting articles, that was "BBC Hampshire & Isle of 
Wight". When scraping, you can pause to see what that phrase is and add it in the unwanted_phrases.

While the existing keywords focus on the 2023 Palestine-Israel War, you can replace the keywords 
to run a different search. You'll be hard-pressed, however, to have this code work on other 
websites, as each website has its own way of listing its articles and thus requires a different 
way of scraping them.

ChatGPT assisted in the creation of this code.
