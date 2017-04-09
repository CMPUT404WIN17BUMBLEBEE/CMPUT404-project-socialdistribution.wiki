# Description
Provide RESTful service to project social distribution.  
Contact Info: [shuming2@ualberta.ca](mailto:shuming2@ualberta.ca)  
Version: 1.0.0  
License: [Apache](https://www.apache.org/licenses/LICENSE-2.0
)


### BasePath:  */api*
# Navigation  
[Display all posts](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#display-all-posts)  
[Display visible posts to user](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#display-visible-posts-to-user)  
[Display a specific post](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#display-a-specific-post)  
[Comment of a post](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#comment-of-a-post)  
[Friends of a friend](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#foaf)  
[Check if two authors are friends](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#check-friends)  
[Friend Request](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#friend-request)  
[Profile](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#profile)  

**Note: For all linked examples use username: wiki and password: wiki**

**Display all posts**
----

* **URL**  
`/api/posts/`
* **Method**
  
  `GET`
  
*  **URL Params:**  
    ```
    # No. of page
    page: [int] 
    # Page size 
    size: [int]
    ```  

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {  
        # Type of query
        "query": [string],
        # Number of posts  
        "count": [int],
        # Page size
        "size": [int], 
        # url of next post 
        "next": [url],
        # url of previous post 
        "previous": [url],
        "posts": [
            {
                # Title of a post
                "title": [string],
                # Where did you get this post from
                "source": [string],
                # Url of the original post
                "origin": [string],
                # Brief description of your post
                "description": [string],
                # The content type of post
                "contentType": [text/markdown, 
                                text/plain, 
                                application/base64, 
                                image/png;base64, 
                                image/jpeg;base64]
                # Actual content in the post
                "content": [string],
                "author": {
                    # ID of the author
                    "id": [uuid],
                    # url of author info
                    "url": [url],
                    # url of author's host
	                "host": [url],
	                "displayName": [string],
                    # github url of author
	                "github": [string]
	            },
                # categories this post fits into
	            "categories": [list of strings],
                # Number of comments in this post
	            "count": [int],
                # Page size
	            "size": [int],
                # url of next post
	            "next": [url],
	            "comments": [
                    {
                        "author": {
                            # ID of the author
                            "id": [uuid],
                            # url of author info
                            "url": [url],
                            # url of author's host
                            "host": [url],
                            "displayName": [string],
                            # github url of author
                            "github": [string]
                        },
                        # Actual content in the comment
                        "content": [string],
                        # ISO 8601 TIMESTAMP
                        "published": [datetime],
                        # ID of the comment
                        "id": [uuid]
                    }
                ],
	            # ISO 8601 TIMESTAMP
                "published": [datetime],
	            # ID of the post
                "id": [uuid],
	            "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
	            # list of author URIs who can read the PRIVATE message
                "visibleTo": [list of urls],
                # Use unlisted for image in timeline
	            "unlisted": [boolean]
	        }
        ]  
    }
    ```  
    ***Example:***  
    ```
    {
        "query": "posts",
        "count": 1,
        "size": 50,
        "posts": [
            {
                "title": "hi~~~",
                "source": "I donno",
                "origin": "I donno",
                "description": "I donno",
                "contentType": "text/plain",
                "content": "hi hello blahblahblah",
                "author": {
                    "id": "48115b8a-da8c-4dd4-90dc-acad67d84e98",
                    "url": "http://example.com/author/48115b8a-da8c-4dd4-90dc-acad67d84e98",
                    "host": "http://example.com",
                    "displayName": "Michael",
                    "github": "michael"
                },
                "categories": "[]",
                "count": 0,
                "size": 5,
                "next": "http://example.com/posts/0e857a49-5188-4d32-81b5-4a874caef760/comments",
                "comments": [],
                "published": "2017-03-25T21:36:29.822951Z",
                "id": "0e857a49-5188-4d32-81b5-4a874caef760",
                "visibility": "PUBLIC",
                "visibleTo": "[]",
                "unlisted": false
            }
        ]
    }   
    ```   
http://mysterious-taiga-11180.herokuapp.com/api/posts/

**Display visible posts to user**
----
* **Note**  
Display posts that are visible to the currently authenticated user  
* **URL**  
`/api/author/posts/`
* **Method**
  
  `GET`
  
*  **URL Params:**
    None

   **Required:**
    None 

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {  
        # Type of query
        "query": [string],  
        # Number of posts
        "count": [int],
        # Page size
        "size": [int],  
        # url of next post
        "next": [url],
        # url of previous post
        "previous": [url],
        "posts": [
            {
                # Title of a post
                "title": [string],
                # Where did you get this post from
                "source": [string],
                # Url of the original post
                "origin": [string],
                # Brief description of your post
                "description": [string],
                # The content type of post
                "contentType": [text/markdown, 
                                text/plain, 
                                application/base64, 
                                image/png;base64, 
                                image/jpeg;base64]
                # Actual content of the post
                "content": [string],
                "author": {
                    # ID of the author
                    "id": [uuid],
                    # url of author info
                    "url": [url],
                    # url of author's host
	                "host": [url],
	                "displayName": [string],
                    # github url of author
	                "github": [string]
	            },
	            # categories this post fits into
                "categories": [list of strings],
                # Number of comments in this post
	            "count": [int],
                # Page size
	            "size": [int],
                # url of next post
	            "next": [url],
	            "comments": [
                    {
                    "author": {
                        # ID of the author
                        "id": [uuid],
                        # url of author info
                        "url": [url],
                        # url of author's host
                        "host": [url],
                        "displayName": [string],
                        # github url of author
                        "github": [string]
                    },
                    # Actual content of the comment
                    "content": [string],
                    # ISO 8601 TIMESTAMP
                    "published": [datetime],
                    # ID of the comment
                    "id": [uuid]
                    }
                ],
	            # ISO 8601 TIMESTAMP
                "published": [datetime],
	            # ID of the post
                "id": [uuid],
	            "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
                # list of author URIs who can read the PRIVATE message
	            "visibleTo": [list of urls],
	            # Use unlisted for image in timeline
                "unlisted": [boolean]
	        }
        ]  
    }
    ```  
    ***Example:***  
    ```
    {
        "query": "posts",
        "count": 1,
        "size": 50,
        "posts": [
            {
                "title": "Hello World",
                "source": "1",
                "origin": "1",
                "description": "1",
                "contentType": "text/plain",
                "content": "Hello World",
                "author": {
                    "id": "a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
                    "url": "http://localhost:8000/api/author/a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
	                "host": "http://localhost:8000/",
	                "displayName": "ron",
	                "github": "http://github.com/ron"
	            },
	            "categories": "[]",
	            "count": 0,
	            "size": 5,
	            "next": "http://localhost:8000/api/posts/44778723-df63-45a0-b12d-ca8f658f5331/comments",
	            "comments": [
                        {
                            "author": {
                                "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                                "url": "http://localhost:8000/api/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                                "host": "http://localhost:8000/",
                                "displayName": "ginny",
                                "github": "http://github.com/ginny"
                            },
                            "content": "comment",
                            "published": "2017-03-25T18:02:25.879875Z",
                            "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
                        }
                    ],
	            "published": "2017-03-24T02:26:07.844436Z",
	            "id": "44778723-df63-45a0-b12d-ca8f658f5331",
	            "visibility": "PUBLIC",
	            "visibleTo": "[]",
	            "unlisted": false
            }
        ]
    }
    ```  
http://mysterious-taiga-11180.herokuapp.com/api/author/posts/

**Display a specific post**
----
* **Note**  
Needed for FOAF calls (POST)
* **URL**  
`/api/posts/{post_id}/`
* **Method**
  `GET`   
*  **URL Params**  
    `post_id`   
  
   **Required**  
    `post_id`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        # Title of a post
        "title": [string],
        # Where did you get this post from
        "source": [string],
        # Url of the original post
        "origin": [string],
        # Brief description of your post
        "description": [string],
        # The content type of post
        "contentType": [text/markdown, 
                        text/plain, 
                        application/base64, 
                        image/png;base64, 
                        image/jpeg;base64]
        # Actual content of the post
        "content": [string],
        "author": {
            # ID of the author
            "id": [uuid],
            # url of author info
            "url": [url],
            # url of author's host
            "host": [url],
            "displayName": [string],
            # github url of author
            "github": [string]
        },
        # categories this post fits into
        "categories": [list of strings],
        # Number of comments in this post
        "count": [int],
        # Page size
        "size": [int],
        # url of next post
        "next": [url],
        "comments": [
            {
                "author": {
                    # ID of the author
                    "id": [uuid],
                    # url of author info
                    "url": [url],
                    # url of author's host
                    "host": [url],
                    "displayName": [string],
                    # github url of author
                    "github": [string]
                },
                # Actual content of the comment
                "content": [string],
                # ISO 8601 TIMESTAMP
                "published": [datetime],
                # ID of the comment
                "id": [uuid]
            }
        ],
        # ISO 8601 TIMESTAMP
        "published": [datetime],
        # ID of the post
        "id": [uuid],
        "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
        # list of author URIs who can read the PRIVATE message
        "visibleTo": [list of urls],
        # Use unlisted for image in timeline
        "unlisted": [boolean]
    }
    ```  
    ***Example:***  
    ```
    {
        "title": "Hello World",
        "source": "1",
        "origin": "1",
        "description": "1",
        "contentType": "text/plain",
        "content": "Hello World",
        "author": {
            "id": "a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
            "url": "http://localhost:8000/api/author/a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
            "host": "http://localhost:8000",
            "displayName": "ron",
            "github": "ron"
        },
        "categories": "[]",
        "count": 1,
        "size": 5,
        "next": "http://localhost:8000/api/posts/44778723-df63-45a0-b12d-ca8f658f5331/comments",
        "comments": [
            {
                "author": {
                    "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "url": "http://localhost:8000/api/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://localhost:8000/",
                    "displayName": "ginny",
                    "github": "ginny"
                },
                "content": "comment",
                "published": "2017-03-25T18:02:25.879875Z",
                "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
            }
        ],
        "published": "2017-03-24T02:26:07.844436Z",
        "id": "44778723-df63-45a0-b12d-ca8f658f5331",
        "visibility": "PUBLIC",
        "visibleTo": "[]",
        "unlisted": false
    }
    ```  
http://mysterious-taiga-11180.herokuapp.com/api/posts/25c5006b-78d9-4f2b-9c0d-1052159c8b3d/

* **Method**
 `POST`
*  **URL Params**  
    `post_id`  
   **Required**  
    `post_id`  
* **Data Params**  
    ```    
        {
            # Title of a post
            "title": [string],
            # Where did you get this post from
            "source": [string],
            # Url of the original post
            "origin": [string],
            # Brief description of your post
            "description": [string],
            # The content type of post                
            "contentType": [text/markdown, text/plain, application/base64, image/png;base64, image/jpeg;base64],
            # Actual content of the post
            "content": [string],
            "author": {
                # ID of the author
                "id": [uuid],
                # url of author info
                "url": [url],
                # url of author's host
                "host": [url],                    
                "displayName": [string],
                # github url of author
                "github": [string]
            },
            # categories this post fits into
            "categories": [list of strings],
            # ID of the post
            "id": [uuid],
            "visibility": [FRIENDS, PRIVATE, SERVERONLY, PUBLIC],
            # list of author URIs who can read the PRIVATE message
            "visibleTo": [list of URIs],
            # Use unlisted for image in timeline
            "unlisted": [boolean]
        }
    ```
    * ##### Example
        ```    
            {
                "title": "A post title about a post about web dev",
                "source": "http://lastplaceigotthisfrom.com/post/yyyyy",
                "origin": "http://whereitcamefrom.com/post/zzzzz",
                "description": "Description blah blah",
                "contentType": "text/plain",
                "content": "",
                "author": {
                    "id": "48115b8a-da8c-4dd4-90dc-acad67d84e98",
                    "url": "http://localhost:8000/api/author/48115b8a-da8c-4dd4-90dc-acad67d84e98",
                    "host": "http://localhost:8000",
                    "displayName": "user1",
                    "github": "user1"
                },
                "categories": ["tutorial"]
                "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
                "visibility": "PUBLIC",
                "visibleTo": "",
                "unlisted": false
            }
        ```    
* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        # Type of query
        "query":[string],
        "postid":[uuid],
        "url":[url],
        "author": {
            # ID of the author
            "id": [uuid],
            # url of author info
            "url": [url],
            # url of author's host
            "host": [url],
            "displayName": [string],
            # github url of author
            "github": [string]
        },
        # Friends of the author
        "friends": [list of urls]
    }
    ```  
    ***Example:***  
    ```
    {  
        "query":"getPost",  
        "postid":"44778723-df63-45a0-b12d-ca8f658f5331",
        "url":"http://127.0.0.1:8000/posts/44778723-df63-45a0-b12d-ca8f658f5331",
        "author": {
            "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
            "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
            "host": "http://127.0.0.1:8000/",
            "displayName": "ginny",
            "github": "ginny"
        },
        "friends": [
            "http://127.0.0.1:8000/author/23668414-8f9e-40c7-a2a0-ae4bf1025390"
        ]
    }    
    ```  

**Comment of a post**
----
* **Note**  
Access to the comments in a post or add new comments  
* **URL**  
`/api/posts/{post_id}/comments/`
* **Method**
  `GET`
  
*  **URL Params**  
    ```
    post_id
    # No. of page
    page: [int]
    # Page size 
    size: [int]
    ```    
   **Required**  
    `post_id` 

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        # Type of query
        "query": [string],
        # Number of comments in this post
        "count": [int],
        # Page size
        "size": [int],
        # url of next post
        "next": [url],
        # url of previous post
        "previous": [url],
        "comments": [
            {
                "author": {
                    # ID of the author
                    "id": [uuid],
                    # url of author info
                    "url": [url],
                    # url of author's host
                    "host": [url],
                    "displayName": [string],
                    # github url of author
                    "github": [string]
                },
                # Actual content of the comment
                "content": [string],
                # ISO 8601 TIMESTAMP
                "published": [datetime],
                # ID of the comment
                "id": [uuid]
            }
        ]
    }
    ```  
    ***Example:***  
    ```
    {
        "query": "comments",
        "count": 1,
        "size": 50,
        "comments": [
            {
                "author": {
                    "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "url": "http://localhost:8000/api/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://localhost:8000/",
                    "displayName": "ginny",
                    "github": "ginny"
                },
                "content": "comment",
                "published": "2017-03-25T18:02:25.879875Z",
                "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
            }
        ]
    }
    ```  
http://mysterious-taiga-11180.herokuapp.com/api/posts/25c5006b-78d9-4f2b-9c0d-1052159c8b3d/comments/

* **Method**
    `POST`
  
*  **URL Params**  
    `post_id`   
   **Required**  
    `post_id` 

* **Data Params**  
    ```
    {
	    # Type of query
        "query": [string],
	    "post":[url],
	    "comment":{
	        "author":{
                # ID of the author
                "id":[uuid],
                # url of author's host
		        "host":[url],
		        "displayName":[string],
                # url of author info
                "url":[url],
                # github url of author
		        "github": [string]
	        },
        "comment":[string],
        # The content type of post
        "contentType":[text/markdown, text/plain, application/base64, image/png;base64, image/jpeg;base64],
        # ISO 8601 TIMESTAMP
        "published":[datetime],
        # ID of the comment
        "guid":[uuid]
	    }
    }
    ```
    ***Example***
    ```
    {
	    "query": "addComment",
	    "post":"http://whereitcamefrom.com/posts/zzzzz",
	    "comment":{
	        "author":{
                "id":"1d698d25ff008f7538453c120f581471",
		        "host":"http://localhost:8000/",
		        "displayName":"Greg Johnson",
                "url":"http://localhost:8000/author/1d698d25ff008f7538453c120f581471",
		        "github": "gjohnson"
	        },
        "comment":"Sick Olde English",
        "contentType":"text/markdown",
        "published":"2015-03-09T13:07:04+00:00",
        "guid":"de305d54-75b4-431b-adb2-eb6b9e546013"
	    }
    }
    ```

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
	    # Type of query
        "query": [string],
        "success":[boolean],
        "message":[string]
    }
    ```  
    ***Example:***  
    ```
    {
	    "query": "addComment",
        "success":true,
        "message":"Comment Added"
    }
    ```  

* **Failure Response:**
  
  * **Code:** 403 <br />
    **Content:**  
    
    ```
    {
	    "query": "addComment",
        "success":false,
        "message":"Comment not allowed"
    }
    ```

**FOAF**
----
* **Note**  
Friends of the author with id={author_id} (GET)  
Ask if anyone in the list is a friend of {author_id} (POST)
* **URL**  
`/api/author/{author_id}/friends/`
* **Method**
  `GET`
  
*  **URL Params**  
    `author_id` 

   **Required**  
    `author_id` 
 
* **Success Response:**
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
	    # Type of query
        "query":[string],
	    "author":[uuid],
	    "authors": [
            [list of urls]
  	    ]
    }
    ```  
    ***Example:***  
    ```
    {
	    "query":"friends",
	    "author":"baecbb94-3dd7-4ad2-8297-81dbf6c89574",
	    "authors": [
            "http://localhost:8000/api/author/506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee",
            "http://localhost:8000/api/author/cc822799-216b-4a84-838f-20d5942a534a"
  	    ]
    }
    ```  
https://mysterious-taiga-11180.herokuapp.com/api/author/384dfcf8-caa6-4fc6-af75-d688e7ed8d07/friends/

* **Method**
    `POST`
  
*  **URL Params**  
    `author_id` 

   **Required**  
    `author_id` 

* **Data Params**
    ```
    {
        # Type of query
        "query":[string],
	    "author":[uuid],
	    "authors": [
	        [list of urls],
  	    ]
    }
    ```  
    ***Example***  
    ```
    {
        "query":"friends",
	    "author":"baecbb94-3dd7-4ad2-8297-81dbf6c89574",
	    "authors": [
	        "http://localhost:8000/api/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		    "http://localhost:8000/api/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
  	    ]
    }
    ```
* **Success Response:**
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
	    # Type of query
        "query":[string],
	    "author":[uuid],
	    "authors": [
            [list of urls]
  	    ]
    }
    ```  
    ***Example:***  
    ```
    {
	    "query":"friends",
	    "author":"baecbb94-3dd7-4ad2-8297-81dbf6c89574",
	    "authors": [
            "http://localhost:8000/api/author/506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee",
            "http://localhost:8000/api/author/cc822799-216b-4a84-838f-20d5942a534a"
  	    ]
    }
    ```  
**Check Friends**
----

* **URL**  
`/api/author/{author_id}/friends/{author_id2}/`
* **Note**  
Ask if {author_id} and {author_id2} are friends  
* **Method**  
  `POST`  
*  **URL Params**  
    `author_id`  
    `author_id2`   
   **Required**  
    `author_id`  
    `author_id2`  
* **Data Params**
    ```
    {
        # Type of query
        "query":[string],
        "postid":[uuid],
        "url":[url],
        "author": {
            # ID of the author
            "id": [uuid],
            # url of author info
            "url": [url],
            # url of author's host
            "host": [url],
            "displayName": [string],
            # github url of author
            "github": [string]
        },
        # Friends of the author
        "friends": [list of url]
    }
    ```  
    ***Example:***  
    ```
    {
        "query":"getPost",
        "postid":"44778723-df63-45a0-b12d-ca8f658f5331",
        "url":"http://localhost:8000/api/posts/44778723-df63-45a0-b12d-ca8f658f5331",
        "author": {
            "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
            "url": "http://localhost:8000/api/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
            "host": "http://localhost:8000",
            "displayName": "ginny",
            "github": "ginny"
        },
        "friends": [
            "http://localhost:8000/api/author/23668414-8f9e-40c7-a2a0-ae4bf1025390"
        ]
    }  
    ``` 
* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        # Title of a post
        "title": [string],
        # Where did you get this post from
        "source": [string],
        # Url of the original post
        "origin": [string],
        # Brief description of your post
        "description": [string],
        # The content type of post
        "contentType": [text/markdown, 
                    text/plain, 
                    application/base64, 
                    image/png;base64, 
                    image/jpeg;base64]
        # Actual content of the post
        "content": [string],
        "author": {
            # ID of the author
            "id": [uuid],
            # url of author info
            "url": [url],
            # url of author's host
            "host": [url],
            "displayName": [string],
            # github url of author
            "github": [string]
        },
        # categories this post fits into
        "categories": [list of strings],
        # Number of comments in this post
        "count": [int],
        # Page size
        "size": [int],
        # url of next post
        "next": [url],
        "comments": [
            {
                "author": {
                    # ID of the author
                    "id": [uuid],
                    # url of author info
                    "url": [url],
                    # url of author's host
                    "host": [url],
                    "displayName": [string],
                    "github": [string]
                },
                # Actual content of the comment
                "content": [string],
                # ISO 8601 TIMESTAMP
                "published": [datetime],
                # ID of the comment
                "id": [uuid]
            }
        ],
        # ISO 8601 TIMESTAMP
        "published": [datetime],
        # ID of the post
        "id": [uuid],
        "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
        # list of author URIs who can read the PRIVATE message
        "visibleTo": [list of urls],
        # Use unlisted for image in timeline
        "unlisted": [boolean]
    }
    ```  
    ***Example:***  
    ```
    {
        "title": "Hello World",
        "source": "1",
        "origin": "1",
        "description": "1",
        "contentType": "text/plain",
        "content": "Hello World",
        "author": {
            "id": "a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
            "url": "http://localhost:8000/api/author/a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
            "host": "http://localhost:8000",
            "displayName": "ron",
            "github": "ron"
        },
        "categories": "[]",
        "count": 1,
        "size": 5,
        "next": "http://localhost:8000/api/posts/44778723-df63-45a0-b12d-ca8f658f5331/comments",
        "comments": [
            {
                "author": {
                    "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "url": "http://localhost:8000/api/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://localhost:8000/",
                    "displayName": "ginny",
                    "github": "ginny"
                },
                "content": "comment",
                "published": "2017-03-25T18:02:25.879875Z",
                "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
            }
        ],
        "published": "2017-03-24T02:26:07.844436Z",
        "id": "44778723-df63-45a0-b12d-ca8f658f5331",
        "visibility": "PUBLIC",
        "visibleTo": "[]",
        "unlisted": false
    }  
    ```  

**Friend Request**
----
* **Note**  
Make a friend request  
* **URL**  
`/api/friendrequest/`
* **Method**  
  `POST` 
   
* **Data Params**  
    ```
    {
        # Type of query
        "query": [string],
        "author": {
            # ID of the author
            "id": [uuid],
            # url of author info
            "url": [url],
            # url of author's host
            "host": [url],
            "displayName": [string],
        },
        "friend": {
            # ID of the friend
            "id": [uuid],
            # url of friend's info
            "url": [url],
            # url of friend's host
            "host": [url],
            "displayName": [string],
        }
    }
    ```
    ***Example***
    ```
    {
        "query": "friendrequest",
        "author": {
            "id": "506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee",
            "url": "http://localhost:8000/api/author/506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee",
            "host": "http://localhost:8000",
            "displayName": "author1",
        },
        "friend": {
            "id": "44778723-df63-45a0-b12d-ca8f658f5331",
            "url": "http://localhost:8000/api/author/44778723-df63-45a0-b12d-ca8f658f5331",
            "host": "http://localhost:8000",
            "displayName": "author2",
        }
    }
    ```

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        "detail": [string]
    }
    ```  
    ***Example:***  
    ```
    {
        "detail": "Method \"GET\" not allowed."
    }
    ```  

**Profile**
----
* **Note**  
Enables viewing of an author's profile by author_id  
* **URL**  
`/api/author/{author_id}/`
* **Method**
  
  `GET`| `PUT` | `PATCH` | `DELETE`  
  
*  **URL Params**  
    `author_id`  
    `format=[api, json]`  
   **Required**  
    `author_id` 

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        # ID of the author
        "id": [uuid],
        # url of author's host
        "host": [url],
        "displayName": [string],
        # url of author info
        "url": [url],
        # Friends of the author
        "friends": [list of urls],
        # github url of author
        "github": [string],
        "firstName": [string],
        "lastName": [string],
        "email": [string],
        "bio": [string]
    }
    ```  
    ***Example:***  
    ```
    {
        "id": "789980ed-be74-428c-be99-cfb2f6358831",
        "host": "http://localhost:8000",
        "displayName": "admin",
        "url": "http://localhost:8000/api/author/789980ed-be74-428c-be99-cfb2f6358831",
        "friends": [],
        "github": "admin",
        "firstName": "admin",
        "lastName": "admin",
        "email": "admin@ualberta.ca",
        "bio": ""
    }
    ```  
https://mysterious-taiga-11180.herokuapp.com/api/author/384dfcf8-caa6-4fc6-af75-d688e7ed8d07/
