## Due March 5th at 12pm

## Submission Instructions:
* Email Mor a link to your application, website, a PDF file, or any other format that can be easily opened and not require any specific app installed. Your submission should include an explanation of what is going on, not just the output. 

* This is an group (pair) submission. You can work in groups of two, and form whatever group you wish. Note: for assignments 2 and 3 you will be asked to pair up with a different person, so take that into account. 

* If you want, you can receive feedback on your idea **by Feb 27**. 

## Assignment Description

The goal of this assignment is to make you familiar with using social APIs in various ways. The emphasis is not on creating interactive applications (although that would give you extra points). The emphasis is also not on doing a lot of data analysis — that is part of Assignment 3. 

You are asked to create a social explorer service: A service that can summarize, compare, filter, rank, extend, or do other actions that enrich the information you get from social media services in an interesting way.

### Requirements
* Must get user credentials for at least 5 users from one or more services, and use those in your code or in your output in some clear way. Alternatively, you can create an interactive system that lets anyone authorize you with their credentials.
* Must perform some interesting augmentation, summarization or other actions for each user’s data. To give some examples for such actions:
    * Looking up all of a user’s friends photos and creating a list of how many photos from friends where taken in each geographic location.
    * Finding all the user’s own posts and ranking them by popularity (e.g. number of likes and comments)
    * Creating a table of who commented on a user’s posts and how many times in total (e.g. “Rachel commented on Mor’s posts 4002 times”)
    * Finding out how many people posted about topics a user cares about in the last hour.
    * Doing community detection on a user's twitter followers, and getting Pinterest images that best match each community. 
* In contrast to some of the examples above,  you are required to use:
    * two or more different APIs together (e.g. Pinterest and Twitter, Tumblr and Facebook)
    * At least three different API endpoints (e.g. user search from Twitter, timeline from Twitter, blogs endpoint from Tumblr).
    * Data at the scale of at least 5,000 objects across these different types (e.g. 500 Twitter users, 4000 tweets and 500 blogs).

Your code could be based on any of the platforms discussed in class: Twitter, Tumblr, Facebook, Pinterest, LinkedIn. Other platforms could be used with prior approval.

Be gentle: many platforms have limit on the number of API calls that can be made from a single server machine (especially Twitter). Your service should respect the limits. If you are building an interactive service, make sure it does not fail because of API limits.
 
## Allowed Reusable Materials
You are allowed to use any piece code from external sources (e.g. Github projects) in your work as long as you **significantly and originally modify it**. In other words, it is OK to do “cut and paste programming” for pieces of code such as getting and storing a user’s offline access token, and OAuth. It is required, though, to add your own original analysis to the data that is significant and performs a task that is significantly different than the code you borrowed from. Make sure to:
* Appropriately cite the original code (add a comment in all relevant code files, and include citations in your submission).
* May sure use rights for the code are appropriate (if you want to use the same code in your Social Media application).

## Some resources (in Python):
Twitter: https://github.com/tweepy/tweepy
Tumblr: https://github.com/tumblr/pytumblr 
FB:  https://github.com/pythonforfacebook/facebook-sdk
Instagram: https://github.com/Instagram/python-instagram
