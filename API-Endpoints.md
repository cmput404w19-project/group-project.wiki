### We have some Swagger docs
[https://cmput404w19-web-project.herokuapp.com/docs/](https://cmput404w19-web-project.herokuapp.com/docs/)<br/>
Some endpoints are duplicated to allow for trailing slashes to be handled, also there are some internal endpoints reflected there, this is more of a quick reference that can be used with the example below being more official
***

## Documentation is also here

URL : [`https://cmput404w19-web-project.herokuapp.com/posts/`](https://cmput404w19-web-project.herokuapp.com/posts/) <br />
METHOD : `GET` <br />
DESCRIPTION : Get all public posts <br />
EXAMPLE CURL : `curl -X --user username:password GET https://cmput404w19-web-project.herokuapp.com/posts/` where `username:password` are valid credentials for a user on this service<br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/author/posts/`](https://cmput404w19-web-project.herokuapp.com/author/author/posts) <br />
METHOD : `GET` <br />
DESCRIPTION : Get posts visible to the current authenticated user <br />
EXAMPLE CURL : `curl -X GET --user username:password https://cmput404w19-web-project.herokuapp.com/author/posts/` where `username:password` are valid credentials for a user on this service<br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}`](https://cmput404w19-web-project.herokuapp.com/posts/461f9e54-cb35-4a20-ab5c-8a19cdf54dfe) <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
EXAMPLE CURL : `curl -X GET --user username:password https://cmput404w19-web-project.herokuapp.com/posts/461f9e54-cb35-4a20-ab5c-8a19cdf54dfe` where `username:password` are valid credentials for a user on this service<br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}/comments`](https://cmput404w19-web-project.herokuapp.com/posts/461f9e54-cb35-4a20-ab5c-8a19cdf54dfe/comments) <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
EXAMPLE CURL : `curl -X GET --user username:password https://cmput404w19-web-project.herokuapp.com/posts/461f9e54-cb35-4a20-ab5c-8a19cdf54dfe/comments` where `username:password` are valid credentials for a user on this service<br/>

METHOD : `POST` <br />
DESCRIPTION : Add a comment to a specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
BODY : `application/json` encoded comment body <br/>
```
{
  "query": "addComment",
  "post": {
    "id": "de305d54-75b4-431b-adb2-eb6b9e546013",
    "contentType": "text/plain",
    "comment": "some cool comment",
    "published": "1973-03-09T13:07:04+00:00",
    "author": {
      "id": "{an_author_uri}",
      "email": "email@email.com",
      "bio": "a bio",
      "host": "{host_uri}",
      "firstName": "first",
      "lastName": "name",
      "displayName": "somedisplayname",
      "url": "{an_author_uri}",
      "github": "{github_url}"
    }
  }
}
```
***
URL : [`https://cmput404w19-web-project.herokuapp.com/author/{author_id}/`](https://cmput404w19-web-project.herokuapp.com/author/32155efb-b0a8-449a-b808-dfbc3b1b3a46) <br />
METHOD : `GET` <br />
DESCRIPTION : Get profile for the given author ID <br />
PARAMETERS : `author_id` : a valid author UUID <br/>
EXAMPLE CURL : `curl -X GET --user username:password https://cmput404w19-web-project.herokuapp.com/author/32155efb-b0a8-449a-b808-dfbc3b1b3a46` where `username:password` are valid credentials for a user on this service<br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/author/{author_id}/friends`](https://cmput404w19-web-project.herokuapp.com/author/32155efb-b0a8-449a-b808-dfbc3b1b3a46/friends) <br />
METHOD : `GET` <br />
DESCRIPTION : Get friend list for the given author ID <br />
PARAMETERS : `author_id` : a valid author UUID <br/>
EXAMPLE CURL : `curl -X GET --user username:password https://cmput404w19-web-project.herokuapp.com/author/32155efb-b0a8-449a-b808-dfbc3b1b3a46/friends` where `username:password` are valid credentials for a user on this service <br/>

METHOD : `POST` <br />
DESCRIPTION : Given a list of authors, check which are friends with author_id <br />
PARAMETERS : `author_id` : a valid author UUID <br/>
BODY : `application/json` encoded author list <br/> 
```
{
  "query": "friends",
  "author": "{author_id}",
  "authors": [
    "{author1_url}",
    "{author2_url}"
  ]
}
```
RESPONSE : A list of which provided authors are friends with author_id
```
{
  "query": "friends",
  "authors": [
    "{a_friend}"
  ]
}
```
***
URL : [`https://cmput404w19-web-project.herokuapp.com/author/{author1_id}/friends/{author2_url}`](https://cmput404w19-web-project.herokuapp.com/author/32155efb-b0a8-449a-b808-dfbc3b1b3a46/friends/https%3A%2F%2Fcmput404w19-web-project.herokuapp.com%2Fauthor%2Ff5e881bb-5ffb-498b-a1ce-9dff72fbde48) <br />
METHOD : `GET` <br />
DESCRIPTION : Returns if author1 follows author2 on this server <br />
PARAMETERS : `author1_id` : a valid author UUID <br />
`author2_url` : a urlencoded url of an author to check<br />
EXAMPLE CURL : `curl -X GET --user username:password https://cmput404w19-web-project.herokuapp.com/author/32155efb-b0a8-449a-b808-dfbc3b1b3a46/friends/https%3A%2F%2Fcmput404w19-web-project.herokuapp.com%2Fauthor%2Ff5e881bb-5ffb-498b-a1ce-9dff72fbde48` where `username:password` are valid credentials for a user on this service <br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/friendrequest`](https://cmput404w19-web-project.herokuapp.com/friendrequest) <br />
METHOD : `POST` <br />
DESCRIPTION : make a friend request <br />
BODY : `application/json` encoded author list <br/> 
```
{
  "query":"friendrequest",
    "author": {
      "id":"{author_url}",
      "host":"{author_host_url}",
      "displayName":"displayname"
      "url":"{author_url}"
    },
    "friend": {
      "id":"{friend_url}",
      "host":"{friend_host_url}",
      "displayName":"displayname"
      "url":"{friend_url}"
    }
}
```