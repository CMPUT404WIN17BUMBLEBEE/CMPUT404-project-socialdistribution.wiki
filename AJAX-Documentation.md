# AJAX Documentation

## Getting Github Posts

AJAX was used to receive the newest Github posts of the current user and each of their friends, provided that they have Github accounts specified in their profiles.

### Overview
When the user visits their stream, an AJAX function is called that makes a request to 127.0.0.1:8000/createGithubPosts. CreateGithubPosts makes a request to Github, processes Github's response, and creates posts in the database with each user's recent Github activity. CreateGithubPosts then sends this information back as a json response to the ajax so that it may update the stream without refreshing the page. 

### The Method
_ajaxCheck.js_ - Uses jQuery to make a request to 127.0.0.1:8000/createGithubPosts. If it receives a response, it creates a button informing the user of new posts. It receives json information as a response that it uses to generate posts with HTML after the user clicks the button. It repeats the request every 5 minutes in order to keep the stream up to date. 
The jQuery accepts 200-level status codes of either 200 OK or 204 No Content. It may receive 204 if there have been either no new Github activity, or Github has exceeded its hourly request limit of 60. (In that case, wait an hour)


     $.ajax({  
        url: '/createGithubPosts',  
        type: 'get',   
        dataType: 'json',  
        statusCode: {  

	    200: function(data) {
	    receivedData = receivedData.concat(data);
	    if($("#incomingButton").length===0){ //checks if it has a button as a child
	   	    createButton();
	    }
	    setTimeout(function(){checkGithub()}, interval);
            },

	    204: function(data) {
	    setTimeout(function(){checkGithub()}, interval);
	    } 
   
     500: function(data) {
	    setTimeout(function(){checkGithub()}, interval);
	    }


_views.py ->createGithubPosts(request)_ - When a logged in user sends a request to 127.0.0.1:8000/createGithubPosts, this method is called. First, it makes a list of the user and their friends who have Githubs. It next performs a query for each of these users to find their most recent Github post in the database. This is so the function will discard Github activity older than the most recent post in the database.  
createGithubPosts then sends a request to Github's api for find user activity: `https://api.github.com/users/**github**/events` If the responses contain a message about exceeding the hourly rate limit, the function will return a status code of 204 No Content.  

    while(index<len(fgithubs)):
            resp = requests.get("https://api.github.com/users/" + fgithubs[index] + "/events") #gets newest to oldest events
	
	    jdata.append(resp.json())
	    if('documentation_url' in jdata[index]): #limit has been exceeded, wait 1 hour
	        print "Wait an hour -- Github request limit exceeded"
	        return HttpResponse(status=204)
	    index += 1

Otherwise, the responses are parsed for useful information to put in a post such as email, repo, commit message, user avatar, and event type. A post is then created in the database for the corresponding users, with visibility specified for friends only.  
If there are no posts to send (ie. The most recent Github Activity post in the database is the user's most recent Github activity), then a status code of 204 No Content is sent as a response. Otherwise, the posts are converted into json and sent as a response to the AJAX request.

    return HttpResponse(json.dumps(jtmp),content_type = "application/json")  

## Deleting a Post  
AJAX was used to allow the user to delete a post without needing to refresh the page.

### Overview
When the user clicks the delete button and clicks "yes" on the corresponding alert message, an AJAX DELETE request is sent to the page corresponding to the posts's id. With a response of a status code of 204 No Content, the deletion was successful and the post can be removed from the web page without refreshing.

### The Method
_ajaxCheck.js_ -Upon receiving user input to delete the post, an AJAX DELETE request is sent to the URI corresponding to the post's id. If the deletion is successful and no content is returned, the post is removed from the page.

    $.ajax({
        url: pID,
        type: 'delete', 
        dataType: 'json',
        statusCode: {
	    204: function(data) { //success!
	    	$(bigparent).fadeOut();
		},

	    500: function(data) {
	         console.log("Deleting a post -- something went wrong");
	    },

	    404: function(data) {
	         alert("Post not found");
	    },

	    }
       }); 
    }

_views.py -> post_action(request, post_id)_ - If this function receives a DELETE request, then it checks to see if the post exists using the post_id. If it does not, it returns a status code of 404. If it does, it deletes the post from the database and returns a status code of 204 No Content.

    if request.method == 'DELETE':

	    post = Post.objects.get(id = post_id)

	    if post == {} or post == {u'detail': u'Not found.'}:
	        return HttpResponse(status = 404)
	    else:
	        post.delete()
	        return HttpResponse(status = 204)

## Retrieving comments on a post
In order to post a comment on a post, it's important to see who has already left comments on it first. AJAX was used to get these comments without needing to travel to another page.

### Overview
When the user clicks on the Comment button on a post, an AJAX GET request is sent to a page corresponding to the post's ID. The response contains a JSON object of the post and the comments attached to it, if any.

### The Method
_ajaxCheck.js_ -After the user has clicked on the Comment button,Jquery is used to send an AJAX GET request to _postID_/action, where postID is the post's ID. If the response is successful (status code 200), then replacePost() is called, which displays the post's complete contents (in case it was shortened), and displays the comments.

    $.ajax({
        url: pID + "/action",
        type: 'get', 
        dataType: 'json',
        statusCode: {
	    200: function(data) { //success!
	    replacePost(bigparent,data);
	    },

	    500: function(data) {
	    console.log("Fetching Post +  Comments -- something went wrong");
	    },

	    404: function(data) {
	    alert("Post not found");
	    },

	    }
      }); 

_views.py -> post_action(request, post_id)_ -If this function receives a GET request, it first checks if the provided post_id exists. If it does not, it responds with a status code of 404 Not Found. Otherwise, it continues by checking if the currently logged in user is authorized to view the post. If the user is not authorized, then it responds with a status code of 403 Unauthorized. If the user is authorized, then the post and its comments are returned as a JSON object.

    if request.method == 'GET':

	        post = get_Post(post_id)
	        #Check that we did find a post, if not raise a 404
	        if post == {} or post == {u'detail': u'Not found.'}:
		    return HttpResponse(status=404)

	        if is_authorized_to_read_post(request.user.profile, post):
		    post['published'] = json.dumps(dateutil.parser.parse(post['published'] ).strftime('%B %d, %Y, %I:%M %p'))		
		
		    for comment in post['comments']:
		        comment['published'] = json.dumps(dateutil.parser.parse(comment['published'] ).strftime('%B %d, %Y, %I:%M %p'))
			
		
		    return HttpResponse(json.dumps(post),content_type = "application/json")
	        else:
		    return HttpResponse(status=403)



## Posting a Comment on a Post

### Overview

### The Method

## Deleting a Comment

### Overview

### The Method