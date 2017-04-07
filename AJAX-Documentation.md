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
			
		        #remove quotations around comment and date
		        comment['published'] = comment['published'][1:-1]
		        comment['comment'] = comment['comment'][1:-1]
		        post["currentId"] = str(request.user.profile.id);
		    return HttpResponse(json.dumps(post),content_type = "application/json")
	        else:
		    return HttpResponse(status=403)



## Posting a Comment on a Post
Users can post comments on posts that other users can see.

### Overview
After the comments have been retrieved and shown to the user, a textbox is used to take in user input for the comment. The comment is sent to /posts/_###_/add_comment.html, where ### is the post id, where a function is called that adds the comment to the database. It then sends a response based on whether or not the post could be found, and if the user was allowed to see it.

### The Method
_ajaxCheck.js -> sendCommentToPost()_ - Takes the value in the textbox (only if it is not empty) and sends it in the body of a POST request using AJAX to /posts/_###_/add_comment.html, where ### is the post id. If the response has a status code of 201 CREATED, then the comment was successful and we can append the comment to the comment section of the post. If the status code is 404 NOT FOUND, then the post may have been deleted and the user is alerted to the post not being found. If the user was not permitted to see the post, then a status code of 403 UNAUTHORIZED is received and the user is alerted to their unauthorized status.

    $.ajax({
        url: pID + "/add_comment.html",//"/action",
        type: 'post', 
        contentType: 'application/json',
        data: text,
        statusCode: {
	    201: function(data) { //success!
	    appendComment(bigparent,data);
	    },

	    500: function(data) {
	    console.log("Posting a comment -- something went wrong");
	    },

	    404: function(data) {
	    alert("Post not found");
	    },

	    403: function(data) {
	    alert("Unauthorized");
	    },

	    }
      }); 

_views.py -> add_comment(request, post_id)_ - This function first checks to see if the post that the user is trying to comment on exists. If it does not, the response is sent with a status code of 404 NOT FOUND. Otherwise, the comment is added to the database of whichever server hosted the post by using a POST request to its API. Then the response from this request is used to determine the status code of the response to the AJAX request. If the API POST request was successful, then the response code to the AJAX request is 201 CREATED. The new comment is returned along with the id of the user making the comment so the javascript can append the new comment to the comment section. If the user is unauthenticated, or may be trying to access a post they are not permitted to see, a response with a status code of 403 UNAUTHORIZED is returned. 

    resp = requests.post(api_url, data=json.dumps(data), auth=(api_user.username, api_user.password), headers={'Content-Type':'application/json'})

		    newpost = get_Post(post_id) #get the version with the new comment in it

		    if newpost == {} or newpost == {u'detail': u'Not found.'}:
			    return HttpResponse(status=404)

		    newcomment = newpost["comments"][0]
		    newcomment['published'] = json.dumps(dateutil.parser.parse(newcomment['published'] ).strftime('%B %d, %Y, %I:%M %p'))
		    #remove quotations around comment and date
		    newcomment['published'] = newcomment['published'][1:-1]
		    newcomment['comment'] = newcomment['comment'][1:-1]
		    newcomment["currentId"] = str(request.user.profile.id);

		    if(resp.status_code == 200):
			    resp = JsonResponse(newcomment)
			    resp.status_code = 201
			    return resp
		    if(resp.status_code == 404):
			    return HttpResponse(status=404)
		    if(resp.status_code == 403):
			    return HttpResponse(status=403)
		    if(resp.status_code == 500):
			    return HttpResponse(status=500)

## Deleting a Comment
A user may delete their own comments from a post.

### Overview
Upon clicking the Delete button on their own comment, a user sends a DELETE request using JQuery and AJAX. After a successful response, the comment is removed from the comment section.

### The Method
_ajaxCheck.js -> deleteComment(element)_ - This function finds the comment id of the comment that the user is trying to delete and sends a DELETE request to posts/_###_/delete_comment/, where ### is the comment id. A response of 204 NO CONTENT means that the comment was successfully removed and commentDisappear(celement) is called to remove the comment from the comment section. If the response status code is 404 NOT FOUND, the user is alerted to the fact that the post may have been deleted. 

    function deleteComment(element){
    //delete your own comment!

    var celement = $(element).parent()[0];
    var cID = celement.id;

    $.ajax({
        url:  cID + "/delete_comment/",
        type: 'delete', 
            dataType: 'json',
        statusCode: {
	    204: function(data) { //success!
	    commentDisappear(celement);
	    },

	    500: function(data) {
	    console.log("Posting a comment -- something went wrong");
	    },

	    404: function(data) {
	    alert("Not found");
	    },

	    }
       }); 
    }
_views.py -> delete_comment(request, comment_id)_ - In this function, the comment is found in the database(since you can only delete your own comments, it will be your own host handling this) and then deleted. If the comment cannot be found, a response is sent with a status code of 404 NOT FOUND. If the comment is successfully deleted, then a response is sent with a status code of 204 NO CONTENT. 

    @login_required(login_url = '/login/')
    def delete_comment(request, comment_id):
	    if request.method == 'DELETE':
	    #delete a comment of your own
		    comment = Comment.objects.get(id = comment_id)

	    if comment == {} or comment == {u'detail': u'Not found.'}:
		    return HttpResponse(status = 404)

	    else:
		    comment.delete();
		    return HttpResponse(status = 204);
