# AJAX Documentation

## Getting Github Posts

AJAX was used to receive the newest Github posts of the current user and each of their friends, provided that they have Github accounts specified in their profiles.

### Overview
When the user visits their stream, an AJAX function is called that makes a request to 127.0.0.1:8000/createGithubPosts. CreateGithubPosts makes a request to Github, processes Github's response, and creates posts in the database with each user's recent Github activity. CreateGithubPosts then sends this information back as a json response to the ajax so that it may update the stream without refreshing the page. 

### The Method