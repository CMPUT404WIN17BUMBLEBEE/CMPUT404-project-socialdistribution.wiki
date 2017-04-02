# AJAX Documentation

## Getting Github Posts

AJAX was used to receive the newest Github posts of the current user and each of their friends, provided that they have Github accounts specified in their profiles.

### Overview
When the user visits their stream, an AJAX function is called that makes a request to 127.0.0.1:8000/createGithubPosts. CreateGithubPosts makes a request to Github, processes Github's response, and creates posts in the database with each user's recent Github activity. CreateGithubPosts then sends this information back as a json response to the ajax so that it may update the stream without refreshing the page. 

### The Method
_ajaxCheck.js_ - Uses jQuery to make a request to 127.0.0.1:8000/createGithubPosts. If it receives a response, it creates a button informing the user of new posts. It receives json information as a response that it uses to generate posts with HTML after the user clicks the button. It repeats the request every 5 minutes in order to keep the stream up to date. 
The jQuery accepts status codes of either 200 OK or 204 No Content. It may receive 204 if there have been either no new Github activity, or Github has exceeded its hourly request limit of 60. (In that case, wait an hour)
` $.ajax({
    url: '/createGithubPosts',
    type: 'get', 
    dataType: 'json',
    statusCode: {
	200: function(data) {
	console.log(data);
	console.log("success!");
        receivedData = receivedData.concat(data);
	console.log(receivedData);
	if(( !$.isArray(receivedData) || !receivedData.length )){ //no new github posts returned http://stackoverflow.com/a/16350718 Answered by Arun P Johny on Stack Overflow http://stackoverflow.com/users/114251/arun-p-johny
		console.log("no new github posts");
		setTimeout(function(){checkGithub()}, interval);
		return;
	}
	console.log($("#incomingButton").length);
	if($("#incomingButton").length===0){ //checks if it has a button as a child
		createButton();
	}
	setTimeout(function(){checkGithub()}, interval);
    },
	204: function(data) {
	console.log("nothing to see here");
	setTimeout(function(){checkGithub()}, interval);
	}

	}
}); `