### We have some Swagger docs
http://{our_site_url}/docs
Some endpoints are duplicated to allow for trailing slashes to be handled

## Documentation is also here

URL : [`https://cmput404w19-web-project.herokuapp.com/posts/`](https://cmput404w19-web-project.herokuapp.com/posts/) <br />
METHOD : `GET` <br />
DESCRIPTION : Get all public posts <br />
<br />
URL : [`https://cmput404w19-web-project.herokuapp.com/author/posts/`](https://cmput404w19-web-project.herokuapp.com/author/author/posts) <br />
METHOD : `GET` <br />
DESCRIPTION : Get posts visible to the current authenticated user <br />
<br />
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}`]() <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
<br />
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}/comments`]() <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>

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
<br />
<br/>
