### We have some Swagger docs
http://{our_site_url}/docs
Some endpoints are duplicated to allow for trailing slashes to be handled

## Documentation is also here

URL : [`https://cmput404w19-web-project.herokuapp.com/posts/`](https://cmput404w19-web-project.herokuapp.com/posts/) <br />
METHOD : `GET` <br />
DESCRIPTION : Get all public posts <br />
<br />
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/`](https://cmput404w19-web-project.herokuapp.com/author/posts) <br />
METHOD : `GET` <br />
DESCRIPTION : Get posts for the current authenticated user <br />
METHOD : `POST` <br />
DESCRIPTION : Add post for the current authenticated user <br />
<br />
URL : [`https://cmput404w19-web-project.herokuapp.com/posts/{post_id}`]() <br />
METHOD : `GET` <br />
DESCRIPTION : Get specific post by ID <br />
PARAMETERS : `post_id` : a valid post UUID <br/>
<br />