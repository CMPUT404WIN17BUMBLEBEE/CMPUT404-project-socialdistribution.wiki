# Description
Provide RESTful service to project social distribution.  
Contact Info: [shuming2@ualberta.ca](mailto:shuming2@ualberta.ca)  
Version: 1.0.0  
License: [Apache](https://www.apache.org/licenses/LICENSE-2.0
)


# BasePath:*/api*
## */*
**API Root**
----

* **URL**

  <_The URL Structure (path only, no root url)_>

* **Method:**
  
  `GET` 
  
*  **URL Params:**
None 

   **Required:**
    None 

* **Data Params**
    None

* **Success Response:**
  
  * **Code:** 200 <br />
    **Content:**  
    `{  
    "author": [url]]    
}`  
  Example  
  `{  
    "author": "http://127.0.0.1:8000/api/author/"  
    }`
 

## */posts*
### GET
Display all the public posts on the server

## */author/posts*
### GET
Display posts that are visible to the currently authenticated user

## */posts/{post_id}*
### GET
Access to a single post with id = {post_id}
### POST
Needed for FOAF calls
```
{
    "query":"getPost",
    "postid":"82cfd30f-0f3d-4628-9538-833f915172a2",
    "url":"http://127.0.0.1:8000/posts/82cfd30f-0f3d-4628-9538-833f915172a2",
    "author": {
        "id": "baecbb94-3dd7-4ad2-8297-81dbf6c89574",
        "url": "http://example.com/author/baecbb94-3dd7-4ad2-8297-81dbf6c89574",
        "host": "http://example.com",
        "displayName": "Hello World",
        "github": ""
    },
    "friends": [
        "http://127.0.0.1:8000/author/cc822799-216b-4a84-838f-20d5942a534a"
    ]
}
```

## */posts/{post_id}/comments*
### GET
Access to the comments in a post
### POST
Add comment to the current post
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

## */author/{author_id}/friends/*
### GET
Friends of the author with id={author_id}
### POST
Ask if anyone in the list is a friend of {author_id}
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

## */author/{author_id}/friends/{author_id2}*
### POST
Ask if {author_id} and {author_id2} are friends
```
{
    "query":"getPost",
    "postid":"82cfd30f-0f3d-4628-9538-833f915172a2",
    "url":"http://127.0.0.1:8000/posts/82cfd30f-0f3d-4628-9538-833f915172a2",
    "author": {
        "id": "baecbb94-3dd7-4ad2-8297-81dbf6c89574",
        "url": "http://example.com/author/baecbb94-3dd7-4ad2-8297-81dbf6c89574",
        "host": "http://example.com",
        "displayName": "Hello World",
        "github": ""
    },
    "friends": [
        "http://127.0.0.1:8000/author/cc822799-216b-4a84-838f-20d5942a534a"
    ]
}
```

## */friendrequest*
### POST
Make a friend request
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