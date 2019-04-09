### We have some Swagger docs
http://{our_site_url}/docs
Some endpoints are duplicated to allow for trailing slashes to be handled
***

## Documentation is also here

URL : [`https://cmput404w19-web-project.herokuapp.com/posts/`](https://cmput404w19-web-project.herokuapp.com/posts/) <br />
METHOD : `GET` <br />
DESCRIPTION : Get all public posts <br />
***
URL : [`https://cmput404w19-web-project.herokuapp.com/author/posts/`](https://cmput404w19-web-project.herokuapp.com/author/author/posts) <br />
METHOD : `GET` <br />
DESCRIPTION : Get posts visible to the current authenticated user <br />
***
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}`]() <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}/comments`]() <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
<br />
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
URL : [`https://cmput404w19-web-project.herokuapp.com/author/{author_id}/`](https://cmput404w19-web-project.herokuapp.com/author/author/posts) <br />
METHOD : `GET` <br />
DESCRIPTION : Get profile for the given author ID <br />
PARAMETERS : `author_id` : a valid author UUID <br/>
***
URL : [`https://cmput404w19-web-project.herokuapp.com/author/{author_id}/friends`](https://cmput404w19-web-project.herokuapp.com/author/author/posts) <br />
METHOD : `GET` <br />
DESCRIPTION : Get friend list for the given author ID <br />
PARAMETERS : `author_id` : a valid author UUID <br/>
<br />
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
URL : [`https://cmput404w19-web-project.herokuapp.com/author/{author1_id}/friends/{author2_url}`]() <br />
METHOD : `GET` <br />
DESCRIPTION : Returns if author1 follows author2 on this server <br />
PARAMETERS : `author1_id` : a valid author UUID <br />
`author2_url` : a urlencoded url of an author to check<br />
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