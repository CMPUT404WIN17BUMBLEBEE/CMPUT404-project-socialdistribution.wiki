# Description
Provide RESTful service to project social distribution.  
Contact Info: [shuming2@ualberta.ca](mailto:shuming2@ualberta.ca)  
Version: 1.0.0  
License: [Apache](https://www.apache.org/licenses/LICENSE-2.0
)


# BasePath:  */api*
# Navigation  
[Display public posts](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#display-public-posts)  
[Display visible posts to user](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#display-visible-posts-to-user)  
[Display a specific post](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#display-a-specific-post)  
[Comment of a post](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#comment-of-a-post)  
[Friends of a friend](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#foaf)  
[Check FOAF](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#check-foaf)  
[Friend Request](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#friend-request)  
[Profile](https://github.com/CMPUT404WIN17BUMBLEBEE/CMPUT404-project-socialdistribution/wiki/API-Documentation#profile)  

**Display public posts**
----

* **URL**  
`/posts/`
* **Method**
  
  `GET` 
  
*  **URL Params:**
    None

   **Required:**
    None 

* **Data Params:**
    None

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {  
        "query": [string],  
        "count": [int],
        "size": [int],  
        "next": [url],
        "previous": [url],
        "posts": [
            {
                "title": [string],
                "source": [url],
                "origin": [url],
                "description": [string],
                "contentType": [text/markdown, 
                                text/plain, 
                                application/base64, 
                                image/png;base64, 
                                image/jpeg;base64]
                "content": [string],
                "author": {
                    "id": [uuid],
                    "url": [url],
	                "host": [url],
	                "displayName": [string],
	                "github": [url]
	            },
	            "categories": [list of strings],
	            "count": [int],
	            "size": [int],
	            "next": [url],
	            "comments": [
                    {
                    "author": {
                        "id": [uuid],
                        "url": [url],
                        "host": [url],
                        "displayName": [string],
                        "github": [url]
                    },
                    "content": [string],
                    "published": [datetime],
                    "id": [uuid]
                    }
                ],
	            "published": [datetime],
	            "id": [uuid],
	            "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
	            "visibleTo": [list of urls],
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
                    "url": "http://127.0.0.1:8000/author/a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
	                "host": "http://127.0.0.1:8000/",
	                "displayName": "ron",
	                "github": ""
	            },
	            "categories": "[]",
	            "count": 0,
	            "size": 5,
	            "next": "http://127.0.0.1:8000/posts/44778723-df63-45a0-b12d-ca8f658f5331/comments",
	            "comments": [
                        {
                            "author": {
                                "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                                "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                                "host": "http://127.0.0.1:8000/",
                                "displayName": "ginny",
                                "github": ""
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

**Display visible posts to user**
----
* **Note**  
Display posts that are visible to the currently authenticated user  
* **URL**  
`/author/posts/`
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
        "query": [string],  
        "count": [int],
        "size": [int],  
        "next": [url],
        "previous": [url],
        "posts": [
            {
                "title": [string],
                "source": [url],
                "origin": [url],
                "description": [string],
                "contentType": [text/markdown, 
                                text/plain, 
                                application/base64, 
                                image/png;base64, 
                                image/jpeg;base64]
                "content": [string],
                "author": {
                    "id": [uuid],
                    "url": [url],
	                "host": [url],
	                "displayName": [string],
	                "github": [url]
	            },
	            "categories": [list of strings],
	            "count": [int],
	            "size": [int],
	            "next": [url],
	            "comments": [
                    {
                    "author": {
                        "id": [uuid],
                        "url": [url],
                        "host": [url],
                        "displayName": [string],
                        "github": [url]
                    },
                    "content": [string],
                    "published": [datetime],
                    "id": [uuid]
                    }
                ],
	            "published": [datetime],
	            "id": [uuid],
	            "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
	            "visibleTo": [list of urls],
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
                    "url": "http://127.0.0.1:8000/author/a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
	                "host": "http://127.0.0.1:8000/",
	                "displayName": "ron",
	                "github": ""
	            },
	            "categories": "[]",
	            "count": 0,
	            "size": 5,
	            "next": "http://127.0.0.1:8000/posts/44778723-df63-45a0-b12d-ca8f658f5331/comments",
	            "comments": [
                        {
                            "author": {
                                "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                                "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                                "host": "http://127.0.0.1:8000/",
                                "displayName": "ginny",
                                "github": ""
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

**Display a specific post**
----
* **Note**  
Needed for FOAF calls (POST)
* **URL**  
`/posts/{post_id}/`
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
        "title": [string],
        "source": [url],
        "origin": [url],
        "description": [string],
        "contentType": [text/markdown, 
                        text/plain, 
                        application/base64, 
                        image/png;base64, 
                        image/jpeg;base64]
        "content": [string],
        "author": {
            "id": [uuid],
            "url": [url],
            "host": [url],
            "displayName": [string],
            "github": [url]
        },
        "categories": [list of strings],
        "count": [int],
        "size": [int],
        "next": [url],
        "comments": [
            {
            "author": {
                "id": [uuid],
                "url": [url],
                "host": [url],
                "displayName": [string],
                "github": [url]
            },
            "content": [string],
            "published": [datetime],
            "id": [uuid]
            }
        ],
        "published": [datetime],
        "id": [uuid],
        "visibility": [PUBLIC, FOAF, FRIENDS, PRIVATE, SERVERONLY]
        "visibleTo": [list of urls],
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
            "url": "http://127.0.0.1:8000/author/a87919c1-7ab7-4f7c-a98d-dc5b3fe377d9",
            "host": "http://127.0.0.1:8000/",
            "displayName": "ron",
            "github": ""
        },
        "categories": "[]",
        "count": 1,
        "size": 5,
        "next": "http://127.0.0.1:8000/posts/44778723-df63-45a0-b12d-ca8f658f5331/comments",
        "comments": [
            {
                "author": {
                    "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "ginny",
                    "github": ""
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
* **Method**
 `POST`
*  **URL Params**  
    `post_id`  
   **Required**  
    `post_id`

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        "query":[string],
        "postid":[uuid],
        "url":[url]],
        "author": {
            "id": [uuid],
            "url": [url],
            "host": [url],
            "displayName": [string],
            "github": [url]
        },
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
            "github": ""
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
`/posts/{post_id}/comments/`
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
        "query": [string],
        "count": [int],
        "size": [int],
        "next": [url],
        "previous": [url],
        "comments": [
            {
                "author": {
                    "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "ginny",
                    "github": ""
                },
                "content": "comment",
                "published": "2017-03-25T18:02:25.879875Z",
                "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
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
                    "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "ginny",
                    "github": ""
                },
                "content": "comment",
                "published": "2017-03-25T18:02:25.879875Z",
                "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
            }
        ]
    }
    ```  
* **Method**  
    `POST`
  
*  **URL Params**  
    `post_id`   
   **Required**  
    `post_id` 

* **Data Params**  
    ```
    
    ```
    ***Example***
    ```
    {
        "query": "comments",
        "count": 1,
        "size": 50,
        "comments": [
            {
                "author": {
                    "id": "3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "url": "http://127.0.0.1:8000/author/3f8f6af9-f4aa-4048-8a06-e76c592a955b",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "ginny",
                    "github": ""
                },
                "content": "comment",
                "published": "2017-03-25T18:02:25.879875Z",
                "id": "69cbd057-b37a-40b0-b2ff-4ef1d1dd3533"
            }
        ]
    }
    ```

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        "query": [string],
        "post":[url],
        "comment":{
            "author": {
                "id": [uuid],
                "url": [url],
                "host": [url],
                "displayName": [string],
                "github": ""
            },
            "comment":[string],
            "published":[datetime],
            "id":[uuid]
        }
    }
    ```  
  ***Example:***  
    ```
    {
        "query": "addComment",
        "post":"http://whereitcamefrom.com/posts/zzzzz",
        "comment":{
            "author": {
                "id": "baecbb94-3dd7-4ad2-8297-81dbf6c89574",
                "url": "http://example.com/author/baecbb94-3dd7-4ad2-8297-81dbf6c89574",
                "host": "http://example.com",
                "displayName": "Hello World",
                "github": ""
            },
            "comment":"Sick Olde English",
            "published":"2015-03-09T13:07:04+00:00",
            "id":"de305d54-75b4-431b-adb2-eb6b9e546013"
        }
    }
    ```  

**FOAF**
----
* **Note**  
Friends of the author with id={author_id} (GET)  
Ask if anyone in the list is a friend of {author_id} (POST)
* **URL**  
`/author/{author_id}/friends/`
* **Method**
  
  `GET` |  `POST`
  
*  **URL Params**  
`format="json" or "api"`   
`author_id` 

   **Required**  
    `author_id` 
 

* **Data Params**  
    ```
    ```
    ***Example***
    ```
    ```
* **Success Response:**
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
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
            "http://127.0.0.1:8000/author/506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee",
            "http://127.0.0.1:8000/author/cc822799-216b-4a84-838f-20d5942a534a"
  	    ]
    }
    ```  
**Check FOAF**
----

* **URL**  
`/author/{author_id}/friends/{author_id2}/`
* **Note**  
Ask if {author_id} and {author_id2} are friends  
* **Method**  
  `POST`  
*  **URL Params**  
`format="json" or "api"`   
`author_id`  
`author_id2`   
   **Required**  
    `author_id`  
`author_id2` 

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        "query":[string],
        "postid":[uuid],
        "url":[url],
        "author": {
            "id": [uuid],
            "url": [url],
            "host": [url],
            "displayName": [string],
            "github": [url]
        },
        "friends": [list of url]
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
        "github": ""
    },
    "friends": [
        "http://127.0.0.1:8000/author/23668414-8f9e-40c7-a2a0-ae4bf1025390"
    ]
}  
```  

**Friend Request**
----
* **Note**  
Make a friend request  
* **URL**  
`/friendrequest/`
* **Method**  
  `POST`
  
*  **URL Params**  
`format="json" or "api"`  
* **Data Params**  
    ```
    ```
    ***Example***
    ```
    ```

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        "query":[string],
        "author": {
        "id": [uuid],
        "host": [url],
        "displayName": [string],
        "url": [url]
        },
        "friend": {
            "id": [uuid],
            "host": [url],
            "displayName": [string],
            "url": [url]
        }
    }
    ```  
    ***Example:***  
    ```
    {
        "query":"friendrequest",
        "author": {
        "id": "506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee",
        "host": "http://127.0.0.1:8000",
        "displayName": "4",
        "url": "http://127.0.0.1:8000/author/506c567d-b6f2-4cd4-b7ce-7f3f18d7b0ee"
        },
        "friend": {
            "id": "baecbb94-3dd7-4ad2-8297-81dbf6c89574",
            "host": "http://example.com",
            "displayName": "Hello World",
            "url": "http://example.com/author/baecbb94-3dd7-4ad2-8297-81dbf6c89574"
        }
    }
    ```  

**Profile**
----
* **Note**  
Enables viewing of an author's profile by author_id  
* **URL**  
`/author/{author_id}/`
* **Method**
  
  `GET` 
  
*  **URL Params:**
`author_id` 

   **Required:**
`author_id` 

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    ```
    {
        "id": [uuid],
        "host": [url],
        "displayName": [string],
        "url": [url],
        "friends": [],
        "github": [url],
        "firstName": [string],
        "lastName": [string],
        "email": [string],
        "bio": [string]
    }
    ```  
    ***Example:***  
    ```
    {
        "id": "ebf0d11b-8b80-448b-8325-11179476a091",
        "host": "https://secret-crag-38714.herokuapp.com/",
        "displayName": "harry",
        "url": "https://secret-crag-38714.herokuapp.com/author/ebf0d11b-8b80-448b-8325-11179476a091",
        "friends": [
            {
                "id": "7f4843ce-8f2e-4bab-9398-616134e574c1",
                "url": "https://secret-crag-38714.herokuapp.com/author/7f4843ce-8f2e-4bab-9398-616134e574c1",
                "host": "https://secret-crag-38714.herokuapp.com/",
                "displayName": "ron",
                "github": ""
            }
        ],
        "github": "",
        "firstName": "",
        "lastName": "",
        "email": "",
        "bio": ""
    },
    ```  
